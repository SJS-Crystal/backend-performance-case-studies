# Deleting 923M rows across 20 tables: deletion from 5 h 21 m to 63 min, rollback from 57 h to 6 h 40 m

**Stack:** Rails rake tasks, Aurora MySQL 8.0, multi-threaded Ruby

**Role:** Designed and PoC'd the copy-and-swap approach and the bulk-load tuning on a production RDS clone. Built the rollback and verification tasks and ran the rehearsals.

## Problem

The business decided to purge expired part-time job postings:

- Scope: **923616214 rows** across `jobs`, `job_details`, page views and 17 child tables of `job_details`
- Delete condition: closed, syndicated postings that ended more than 120 days ago
- It had to run inside a maintenance window, with a rollback path
- Rehearsal 1 on a production-sized DB: delete **5 h 21 m**, pre-check **2 h 27 m** (one `COUNT ... JOIN` alone took 1 h 10 m), whole window **~9.5 h**
- Rollback if done outside maintenance: **57 h**

## Root cause

- Row-by-row `DELETE` of most of a table is the most expensive way to shrink it. Every deleted row writes undo log, updates every secondary index, and holds locks. The table also does not shrink on disk afterwards
- Verification counted rows with expensive joins on the live tables
- Rollback re-inserted rows from backup tables, which is just as slow in the other direction

## Solution: copy what you keep, then swap atomically

```
1. del_jobs / del_job_details   ← tables holding only the IDs to delete (PK only)
2. X_tmp                        ← INSERT ... SELECT the rows to KEEP
                                   (LEFT JOIN del_* ... WHERE del.id IS NULL)
3. RENAME TABLE X TO X_backup_yyyymmdd, X_tmp TO X;     -- atomic, one statement
4. Rollback inside the window starts with a rename back instead of re-inserting rows
```

```sql
INSERT INTO job_details_tmp
SELECT jd.* FROM job_details jd
LEFT JOIN del_job_details d ON d.id = jd.id
WHERE d.id IS NULL
  AND jd.id >= ? AND jd.id < ?;     -- one ID range (batch) per statement
```

**Verification.** Rake tasks check `before − deleted = after` per table and run in parallel. They count the small ID tables (`del_jobs`, `del_job_details`) instead of joining the live tables against them. The old pre-check spent 1 h 10 m on a single `COUNT(*) … INNER JOIN` over `job_details`.

## Making the bulk copy fast

I proved this sequence with a PoC on a production RDS clone. The rule: never let threads fight over the same lock.

**1. One thread per table by default.** Threads working on different tables never contend. The rake task copies in 10000-row ID ranges with a pool of 3 threads. For comparison, running the copy as a single `INSERT ... SELECT` statement took 1 h 4 m.

**2. When one table is big enough to need several threads:**

- **Drop the secondary indexes first, re-add them after.** Otherwise every inserted row updates every index B-tree, and concurrent inserts contend on the same index pages. In the PoC this cut insert time by about 30–40%
- **Switch `innodb_autoinc_lock_mode` to 2 (interleaved) for the load.**
  - Our cluster parameter group pins it to 1, to keep 5.7 behaviour. In mode 1, a bulk `INSERT ... SELECT` holds a table-level AUTO-INC lock until the statement ends, so parallel inserts into one table run one at a time
  - Mode 2 removes that lock. It is safe here because every copied row already carries its `id`, so no new values need to be generated
  - When rows don't have ids yet, mode 2 would interleave generated values across threads. The fix is to assign ids outside the database before inserting, so the load still runs lock-free
  - It is a static parameter, so changing it means a parameter-group change and a reboot
- **Insert with multiple threads per table**, each thread on its own ID range. Batch size and thread count have to be benchmarked per table
- **Switch `innodb_autoinc_lock_mode` back to 1** after the load

**3. Re-add the secondary indexes in one statement, not in parallel.** Separate `ALTER TABLE … ADD INDEX` statements on the same table get serialized by the table's metadata lock, so running them "in parallel" is no faster than running them one after another. Instead:

```sql
SET SESSION innodb_ddl_threads     = 30;           -- parallel threads for the sort and build phases
SET SESSION innodb_ddl_buffer_size = 2147483648;   -- 2 GB sort buffer, shared by the DDL threads

ALTER TABLE jobs
  ADD INDEX idx_a (...),
  ADD INDEX idx_b (...),
  ADD INDEX idx_c (...),
  ...;                                             -- one table scan feeds every index
```

- One `ALTER` lets InnoDB scan the clustered index once and build all indexes from that single pass
- `innodb_ddl_threads` and `innodb_ddl_buffer_size` (MySQL 8.0.27+) parallelize the sort and build phases inside the statement. The buffer is divided among the threads, so raising the thread count without raising the buffer shrinks each thread's share
- Benchmark both values against the instance's vCPU and RAM: more threads than cores, or buffers that push the instance into swap, make it slower

## Results

Rehearsals on a production-sized MySQL 8.0 clone:

| Step | Rehearsal 1 | Optimized |
|---|---|---|
| Deletion | 5 h 21 m | **63 min** |
| Prepare + pre-check | 2 h 27 m | **17 min** |
| Post-check | 73 min | **2 min** |
| Full rehearsal inside the window: delete + checks + rollback | 9 h 29 m | **4 h 18 m** |
| Rollback after the window closed (live writes exist, so rows are restored from the backup tables instead of renamed back) | 57 h 11 m | **6 h 40 m** |

Where the rollback-after-the-window time went:

| Step | Rehearsal 1 | Optimized |
|---|---|---|
| Restore and verify data | 34 h 47 m | **3 h 20 m** |
| `OPTIMIZE TABLE` on 20 tables | 18 h 52 m | **not needed** |

The copy-based approach writes freshly built, compact tables, so the defragmenting `OPTIMIZE` pass disappears from the plan.

In production, a daily batch now removes newly expired rows. One run deleted 3488 jobs with their child rows in 2 min 26 s.

## Database detail worth knowing

**`RENAME TABLE` takes the triggers with it.** `jobs` is kept in sync with `job_details` by triggers. Triggers belong to the table object, so after `RENAME TABLE job_details TO job_details_backup`, they followed the backup table, and the new live table had no triggers. Sync silently stopped. The staging and production procedures recreate and verify the triggers right after the swap. On dev that step was skipped, and fields went empty in emails. I led the emergency fix: back up the trigger definitions, re-sync the data, recreate the triggers, verify.
