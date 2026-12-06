# Making a 19.8M-row `jobs` table pass load tests for the Aurora MySQL 5.7 → 8.0 upgrade

**Stack:** Rails, Aurora MySQL 5.7/8.0, Gatling, AWS ECS, CloudFront, CloudWatch
**Role:** Backend lead for the load-test track. I wrote the Gatling scenarios, the root-cause analysis, the index design and the code.

## Problem

The MySQL 8.0 upgrade could only ship after a production-like load test passed. In round 1, the admin and client job-list pages pushed **RDS CPU to 100% at the minimum traffic level (70 req/min)**:

- Responses took over 60 s
- Requests failed with 460/502/504

## Context: schema and data distribution

Simplified schema of the tables behind the job-list pages (`utf8mb4`):

```sql
CREATE TABLE orders (
  id                    INT PRIMARY KEY,
  status                INT,
  client_company_id     INT,
  publishing_company_id INT,
  ...
);

CREATE TABLE order_details (
  id       INT PRIMARY KEY,
  order_id INT,                       -- → orders.id
  plan_id  INT,
  ...
);

CREATE TABLE jobs (
  id                   INT PRIMARY KEY,
  order_detail_id      INT,           -- → order_details.id
  client_company_id    INT,
  publisher_kind       INT,           -- 0 = own postings, 1 = syndicated part-time postings
  status               INT,           -- 5 = closed
  publish_status       INT,
  published_on         DATE,
  writer_admin_user_id INT,
  sales_admin_user_id  INT,
  title                VARCHAR(255),  -- copied from job_details by trigger
  company_name         TEXT,          -- copied from job_details by trigger
  ...
);

-- job_details: 1:1 with jobs, ~300 columns, 82 GB (wide TEXT columns)
```

Data distribution measured on production (round 1):

| Slice | Rows | Share |
|---|---|---|
| `jobs` total | 19798088 | 100% |
| `status = 5` (closed) | 19195312 | **97%** |
| Not closed | 602776 | 3% |
| `publisher_kind = 0` | 2297499 | 12% |
| `publisher_kind = 1` | 17948194 | 88% |

Almost every row is a closed job, but users care about the 3% that are open. That one fact drove most of the index design.

## The queries under optimization

The admin search page generates queries like this (real production query, search keyword anonymized):

```sql
SELECT jobs.* FROM jobs
INNER JOIN order_details ON order_details.id = jobs.order_detail_id
INNER JOIN orders        ON orders.id        = order_details.order_id
WHERE orders.status NOT IN (0)
  AND jobs.title LIKE '%title_keyword%'
  AND jobs.status IN (1, 2, 3, 4, 5, 9)
  AND orders.status IN (4, 5, 6)
  AND jobs.publisher_kind = 0
ORDER BY jobs.published_on DESC, jobs.id DESC
LIMIT 50 OFFSET 0;
```

Here the user explicitly included closed jobs (`status` 5). Each search also runs a `COUNT(*)` with the same joins and filters for pagination.

## Root cause

- **Default filter includes closed jobs.** `status IN (…, 5, …)` keeps 97% of the table in play. One admin query examined 1.8M rows and took **630 s**
- **Optimizer change in 8.0.** `prefer_ordering_index` (on by default in 8.0, absent in our 5.7.12) makes the optimizer prefer an index that matches `ORDER BY published_on DESC, id DESC`, even when that index filters poorly. It then walks millions of index entries looking for 50 matches
- **Biased test scenario.** MySQL 8.0 removed the Query Cache. The old scenario repeated identical URLs on static data, so it favored 5.7. I checked the Query Cache hit rate on production: **0.0002%**, essentially zero. I used this to get the scenario corrected. Example: one `COUNT(*)` ran in 0.2 ms on 5.7 from the cache, but 1.44 s uncached. 8.0 with the fixes ran it in 0.65 s
- **Inflated request count.** CloudFront retried failed requests up to 3 times, so 430 req/min showed up as 1290

## Options weighed

| Option | Verdict |
|---|---|
| Split open jobs into a separate table | Lowest risk long-term, too slow to deliver |
| Delete old part-time job data (the client's suggestion) | PoC showed CPU **still at 100%**. Deleting would cascade into **39 dependent tables**, 17 of them over 7M rows |
| Move search to OpenSearch | Cost and timeline too high |
| **Index and query work on the existing schema** | **Chosen** |

## Step 1: drop closed jobs from the default filter, hint the optimizer, rebuild indexes

1. **Default filter** becomes `status IN (1, 2, 3, 4, 9)`. Users can still search closed jobs explicitly
2. **Per-query optimizer hint** instead of a session setting:

   ```sql
   SELECT /*+ SET_VAR(optimizer_switch='prefer_ordering_index=off') */ jobs.* FROM jobs ...
   ```

   I rejected `SET SESSION optimizer_switch=...` around the search. Connections are pooled and shared, so any other query on that connection between "off" and "on" would silently run with the changed optimizer. `SET_VAR` scopes the change to one statement

3. **Composite indexes designed from the filters and the sort:**

   ```sql
   ALTER TABLE jobs ADD INDEX (publisher_kind, status, published_on DESC, order_detail_id, id DESC);
   ALTER TABLE jobs ADD INDEX (client_company_id, status, published_on DESC, order_detail_id, id DESC);
   ALTER TABLE jobs ADD INDEX (writer_admin_user_id, publisher_kind, order_detail_id);
   ALTER TABLE jobs ADD INDEX (sales_admin_user_id, publisher_kind, publish_status, published_on, order_detail_id);
   -- … 9 added in total
   ```

   How the column order was chosen:

   - **Equality and `IN` columns first** (`publisher_kind`, `status`). Every query on the page has them, and now that `status` excludes 5, the range shrinks from 97% of the table to 3%
   - **Then the sort columns, in the same direction as `ORDER BY`** (`published_on DESC, … id DESC`). MySQL 8 supports descending index keys, so the index delivers rows already sorted. `LIMIT 50` stops after 50 matches, with no filesort
   - **Then the join key** (`order_detail_id`). The join to `order_details` can be resolved from the index entry without fetching the wide `jobs` row first

4. **Dropped 5 redundant indexes**, e.g. `index_jobs_on_status` (a handful of distinct values, never selective on its own) and `index_jobs_on_plan_id` (a prefix of `index_jobs_on_plan_id_and_published_on`). Fewer overlapping candidates gives the optimizer fewer chances to pick wrong, and each write maintains fewer indexes

**Step 1 result** on the queries that had driven CPU to 100%:

- Max response time **630 s → 1.34 s**
- Max RDS CPU **100% → 40.46%**

## Step 2: remove the joins, then let `LIKE '%keyword%'` filter inside the index

Step 1 fixed the sort. The free-text search was still expensive. `LIKE '%keyword%'` has a leading wildcard, so no B-tree can seek on it.

**2a. Denormalize to remove two joins.** Every list query joined `order_details` → `orders` only to read `orders.status` and `orders.publishing_company_id`. I copied both onto `jobs` as `order_status` and `order_publishing_company_id`, kept in sync by DB triggers. The query above becomes single-table:

```sql
SELECT /*+ SET_VAR(optimizer_switch='prefer_ordering_index=off') */ jobs.* FROM jobs
WHERE jobs.title LIKE '%title_keyword%'
  AND jobs.status IN (1, 2, 3, 4, 5, 9)
  AND jobs.order_status IN (4, 5, 6)
  AND jobs.publisher_kind = 0
ORDER BY jobs.published_on DESC, jobs.id DESC
LIMIT 50 OFFSET 0;
```

**2b. Index Condition Pushdown for the `LIKE` columns.** The index cannot *seek* on `'%keyword%'`, but InnoDB can *evaluate* the predicate on the secondary index entry before it looks up the full row in the clustered index. That only works if `title` and `company_name` are **in the index**:

```sql
CREATE INDEX index_jobs_on_ccid_po_id_os_title_company_name
  ON jobs (client_company_id, published_on DESC, id DESC, order_status, title, company_name);

CREATE INDEX index_jobs_on_pk_status_os_title_company_name
  ON jobs (publisher_kind, status, order_status, title, company_name);
```

- Seek columns first (`client_company_id`, or `publisher_kind, status`)
- Then the sort columns (first index), so `LIMIT` can stop early
- The filter-only columns last (`order_status`, `title`, `company_name`). They are never seeked, only checked through ICP

**Why `company_name` had to change type.** It was `TEXT`, which cannot be fully indexed, and InnoDB caps an index key at 3072 bytes. I measured the data first: the longest `company_name` in production was **75 characters**. So I changed it to `VARCHAR(255)` in both `jobs` and `job_details`. Byte budget under utf8mb4: 255 × 4 = 1020 bytes each for `title` and `company_name`, plus about 15 bytes for the INT and DATE columns. About 2.05 KB in total, safely under 3072.

**What the plan looks like** (EXPLAIN FORMAT=JSON, two real queries from the same search page):

| | Optimizer picks an index without the LIKE columns | Optimizer picks the ICP index |
|---|---|---|
| Query | `company_name LIKE '%company_keyword%'`, admin search | `client_company_id = ? AND title LIKE '%title_keyword%' AND company_name LIKE '%company_keyword%'` |
| `key` | `index_jobs_on_pubkind_pubon_desc_id_desc` | `index_jobs_on_ccid_po_id_os_title_company_name` |
| Where the `LIKE` is evaluated | `attached_condition`, after fetching each full row | **`index_condition`**, on the index entry |
| `rows_examined_per_scan` | **2743944** | **24482** |
| `filtered` | 2.50% | 1.11% |

In the first plan, MySQL fetches about 2.7M full `jobs` rows from the clustered index (random I/O on a wide table) and throws away 97.5% of them. In the second, the `LIKE` runs on the compact index entries, and only matching rows are fetched. The two are different queries, so the row counts are not a before/after pair; the point is where the `LIKE` gets evaluated. Plans like the first one are what 2c targets.

**2c. `USE INDEX` only where the optimizer still chose wrong.** Of 6874 real queries on these pages, 52 picked a bad index after the change. I pinned the index for those query shapes only (e.g. client pages → `index_jobs_on_ccid_po_id_os_title_company_name`), not globally.

**2d. Async pagination.** The `COUNT(*)` for page numbers loads after the list renders, so it no longer sits on the critical path of the request.

**2e. ECS scaling.** The management service went from 6/12 to 12/24 tasks (min/max) for the load test.

**Step 2 result:**

- The heavy SQL behind the failing URLs got **20–99% faster, 84% on average**, compared with step 1 alone
- Example: the admin search with `LIMIT 50 OFFSET 20900`, run at 20 queries/min:

  | | Before (5.7) | After (8.0 + step 2) |
  |---|---|---|
  | Response time | 65.5 s | **8.1 s** |
  | RDS CPU | 93% | **38%** |

## Final load test (round 3)

Same Gatling scenario, 3 runs each, MySQL 5.7 baseline vs 8.0 with all fixes:

- RDS never reached 100%, and there were zero 460/502/504 errors
- The client signed off: **"PASSED"**

| Page (median p95) | 5.7 | 8.0 + fixes |
|---|---|---|
| Admin order list | 880 ms | **631 ms** |
| Client order list | 1145 ms | **1100 ms** |
| Client job lists (4 variants) | 220–293 ms | 211–325 ms |
| Admin job list (heaviest) | 1529 ms | 1804 ms (+275 ms) |

Most pages were faster or within ~30 ms of 5.7. Only the heaviest admin list was 275 ms slower. Round 1 had been at > 60 s with errors.

## What I'd highlight

- Index column order derived from the real filters, the `ORDER BY` and the data distribution (97% closed)
- Index Condition Pushdown to make `LIKE '%keyword%'` cheap without full-text search, including the `TEXT → VARCHAR(255)` change, sized from real data against the 3072-byte key limit
- Scoped optimizer control (`SET_VAR` hint and targeted `USE INDEX`) instead of global switches
- Pushed back on a client-proposed fix (delete data) and on a biased test scenario, both with measurements
