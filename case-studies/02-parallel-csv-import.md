# Fan-out/fan-in CSV import on Sidekiq: 5× larger files, 13% faster

**Stack:** Rails, Sidekiq, Redis, Aurora MySQL, AWS ECS Fargate, S3, CDK

**Role:** Owner — investigation, design, PoC, implementation, load test

## Problem

Sales staff bulk-create job postings by uploading a CSV. Each row has about 300 columns and writes to about 17 tables. Each row also calls a geocoding API and copies up to 4 images between S3 buckets.

- The system allowed at most **200 rows per file**
- The business wanted 500, later 1000, with **no increase in response time**
- Production baseline for a single 200-row upload: median 1 min 30 s. Under concurrent load (see Results), queueing pushed it to about 9 min

## Root cause

I profiled the logs of one 200-row upload in a non-production run (203 s in total) to see where the time went:

| Component | Time | Share | Verdict |
|---|---|---|---|
| Ruby runtime (parsing, validation, building records) | 139.3 s | 68.7% | **Bottleneck. CPU-bound** |
| SQL | 47.7 s | 23.5% | No slow query, no N+1 |
| Geocoding API (194 calls, 66.8 ms each) | 13 s | 6.4% | Caching duplicate addresses would save only ~3.7 s |
| S3 copies | 2.9 s | 1.4% | Not worth optimizing |

I also tried the usual micro-optimizations: reading the CSV 2 times instead of 4, and caching S3 and API results. Neither made a measurable difference.

So the cause was structural:

- The whole file ran inside **one Sidekiq job**, row by row, and that work was CPU-bound
- **All Sidekiq jobs in the system** shared a single ECS task (10 threads). This was also why the Sidekiq CPU alarm kept firing

The fix had to be parallelism, not tuning.

## Solution

**Fan-out/fan-in** design:

```
JobUploadJob (parent)
  ├─ validate file-level rules (header, row count, single company, no duplicate job IDs)
  ├─ split into N chunks of 100 rows → enqueue ChunkJob on a dedicated :csv queue
  │      payload: job_upload_id, chunk_index, row_offset, row_count, S3 path
  │
ChunkJob × N  (pulled by any free thread on any task)
  └─ process rows; transaction and rollback stay per row, as before
  │
Finalizer
  └─ merge results and errors, update job_uploads
```

Design decisions:

- **Race condition.** Two chunks could write the same job if a job ID appeared on two rows. Before, the later row silently overwrote the earlier one. Now the file is rejected up front when a job ID is duplicated
- **Connection budget.** Pool size is about 520 + 10 × tasks, well under the DB max of 4000
- **Worst-case scheduling.** With 4 tasks, the chance that all 5 chunks of one upload land on the same task is about 0.4%. Even then, that upload is no slower than before the change
- **Infrastructure.** Sidekiq ECS tasks went 1 → 8 on prod and 1 → 2 on dev/stg, a fixed count chosen against the client's cost cap of 16. Throughput went from 10 to 80 threads

## Results

Load test on a staging DB restored from production: 12 uploads per minute, 3 runs per configuration, upload time = completed_at − started_at.

| Configuration | Upload time, median (avg) | Sidekiq CPU | RDS CPU | Verdict |
|---|---|---|---|---|
| Before: 200 rows, 1 task | 538 s (474 s) | 44% | 4% | baseline |
| After: 500 rows, 2 tasks | 845 s (945 s) | 27% | 5% | fail |
| After: 500 rows, 3 tasks | 481 s (487 s) | 32% | 7% | fail |
| After: 500 rows, 4 tasks | 383 s (372 s) | 30% | 9% | pass |
| After: 1000 rows, 5 tasks | 679 s (675 s) | 30% | 12% | fail |
| **After: 1000 rows, 6 tasks** | **470 s (441 s)** | 38% | 16% | **pass** |

- **5× the rows per file, 13% faster** (median 538 s → 470 s). That is about 5.7× more rows processed per second
- The load test gave the minimum task count; production runs 8 tasks (80 threads), within the client's cost cap of 16
- Projected production RDS peak: 69% (3-month max) → ~75%, under the 80% alarm

## Follow-ups after release

- **Upload rejected at 5 MB.** The first real 1000-row upload hit nginx `client_max_body_size 2560K`. Raising it to 10M then triggered response-time alarms, because `client_body_buffer_size 64k` spilled the body to a temp file on disk. I raised both limits only for the upload route, so the rest of the app keeps the small defaults, and added a client-side size check. End-to-end time went from 22 s to 8–9 s:

  ```nginx
  location <csv-upload-route> {
    client_max_body_size    10M;
    client_body_buffer_size 10M;   # keep the body in memory instead of a temp file
    ...
  }
  ```

- **Deadlock RCA.** A rare production deadlock in the image-name bulk update dated back to 2023 code. The cause was S3 copy threads finishing out of order, so rows were locked in random ID order. My proposed fix: sort by primary key before the bulk write and use smaller batches
- **Side benefit.** With 8× the Sidekiq capacity, a partner-feed crawl could safely move from every 30 min to every 20 min. I moved it down stepwise to 20 min, with no alarms and stable ECS/RDS CPU and memory
