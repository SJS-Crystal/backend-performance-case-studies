# Removing a join to an 82 GB table: RDS CPU on heavy searches from 83.9% to 22.7%

**Stack:** Rails, Aurora MySQL 5.7, DB triggers, rake tasks

**Role:** Owner — root-cause report, 3 PRs, trigger work, PoC and test reports

## Problem

Searching job listings by job title or company name pushed **production RDS CPU to 100%**, on both the admin list and the client list. The reported query (real production query, columns trimmed, search keywords anonymized):

```sql
SELECT ... FROM jobs
JOIN job_details ON job_details.job_id = jobs.id
WHERE ...
  AND job_details.title        LIKE '%title_keyword%'
  AND job_details.company_name LIKE '%company_keyword%'
```

Table sizes: `jobs` is 7.3 GB (~19M rows), `job_details` is **82 GB** (about 300 columns, many of them `TEXT`).

## Root cause

- `LIKE '%x%'` has a leading wildcard, so it cannot seek on a B-tree index
- The two filtered columns lived in `job_details`, so every search joined and scanned the 82 GB table row by row, together with `jobs`
- Rows that wide mean every row read is expensive I/O, and many concurrent searches kept the CPU pinned

## Solution

1. **Denormalize the two search columns.** Add `title` and `company_name` to `jobs`, so the search never touches `job_details`:

   ```sql
   -- after
   SELECT jobs.* FROM jobs
   INNER JOIN order_details ON order_details.id = jobs.order_detail_id
   INNER JOIN orders        ON orders.id        = order_details.order_id
   WHERE orders.status NOT IN (0)
     AND jobs.company_name LIKE '%company_keyword%'
     AND jobs.publisher_kind = 0
   ORDER BY jobs.published_on DESC, jobs.id DESC
   LIMIT 50;
   ```

2. **Keep them in sync in the database**, not in Rails callbacks, so every writer is covered (Rails, batches, manual SQL). Use `AFTER INSERT / UPDATE / DELETE` triggers on `job_details` (simplified):

   ```sql
   CREATE TRIGGER after_job_details_update AFTER UPDATE ON job_details
   FOR EACH ROW
     UPDATE jobs SET title = NEW.title, company_name = NEW.company_name
     WHERE jobs.id = NEW.job_id;
   ```

3. **Backfill** the existing ~19M rows with a rake task, then run a verify task that compares the two tables
4. **Switch the queries** to the new columns
5. **Fix the index regression.** The new query shape made MySQL pick a worse index for 23 client-side queries. Every client query filters by `client_company_id`, so I pinned `USE INDEX (index_jobs_on_client_company_id)` on exactly that path, not globally

**RDS configuration detail.** Creating the triggers failed silently on the first environment. With binary logging on, MySQL refuses to create triggers for a user without `SUPER` unless `log_bin_trust_function_creators = 1`. On RDS you cannot grant `SUPER`, so the release procedure turns the flag on in the parameter group, creates the triggers, verifies them, and turns it back off.

## How it was measured

On an RDS clone of production:

- **Replay test.** Re-ran the latest 1000 production queries before and after
- **Stress test.** Took the 50 slowest queries and ran them at fixed rates (1 req/s, then 1 req/5 s) while measuring RDS CPU and how long CPU stayed at 100%
- **Index check.** Replayed **2620 real client queries** from 3 months of production to validate the `USE INDEX` change

## Results

| | Before | After |
|---|---|---|
| Replay test, 1000 queries | – | 977 faster |
| Avg RDS CPU, 50 heaviest queries (1 req/5 s) | 83.9% | **22.7%** (none reached 100%) |
| Time CPU stayed at 100% (1 req/s) | – | 3–20× shorter (worst query: **85 min → 1.9 min**) |
| `USE INDEX` on 2620 real queries | – | 2611 faster, the 9 slower ones still ≤ 0.96 s |

## What came next

A week after release, an alarm showed that the query above still scans about 19M rows: `LIKE '%x%'` on `jobs` alone is still a full scan. The fix removed the 82 GB join but not the scan itself. I wrote the analysis, and it led to the index work in [03-mysql8-upgrade-load-test.md](03-mysql8-upgrade-load-test.md): putting `title` and `company_name` into composite indexes so the `LIKE` is evaluated through Index Condition Pushdown.
