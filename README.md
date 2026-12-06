# self-introduction
Senior Software Engineer with 7+ years of experience designing, developing and optimizing Ruby on Rails applications. 
Strong backend expertise in system design, SQL tuning, large-scale data migrations and production troubleshooting, with hands-on full-stack development using React and TypeScript. 
Experienced in backend team leadership, automated testing, mentoring and delivery with international engineering teams.

# Selected optimize performance case studies

Each one is written as **problem → root cause → solution → measured result** (From production work on a large job-board platform (Rails · Aurora MySQL · OpenSearch · Sidekiq · Redis · ECS Fargate · CDK))

| # | Case study | Headline result |
|---|---|---|
| 1 | [OpenSearch write-throughput: stop hitting the EBS ceiling](case-studies/01-opensearch-write-throughput.md) | Writes per node −39%, page-view batch −56%, peak burst 659 → 194 MiB/s, no hardware upgrade |
| 2 | [Fan-out/fan-in CSV import on Sidekiq](case-studies/02-parallel-csv-import.md) | Max rows per file 200 → 1000 and 13% faster under load (median 538 → 470 s), found by profiling that 69% of the time was CPU-bound Ruby |
| 3 | [Passing load tests for the MySQL 5.7 → 8.0 upgrade on a 19.8M-row table](case-studies/03-mysql8-upgrade-load-test.md) | Worst query 630 s → 1.34 s. `LIKE '%keyword%'` filtered inside the index via Index Condition Pushdown: a heavy search 65.5 s → 8.1 s, RDS CPU 93% → 38% |
| 4 | [Removing a join to an 82 GB table](case-studies/04-rds-cpu-like-search.md) | Avg RDS CPU 83.9% → 22.7%, worst query 85 → 1.9 min at CPU 100% |
| 5 | [Deleting 923M rows across 20 tables](case-studies/05-billion-row-cleanup.md) | Deletion 5 h 21 m → 63 min, rollback 57 h → 6 h 40 m, via copy-and-swap, `innodb_autoinc_lock_mode` and single-statement parallel index builds |
| 6 | [Idempotent order submission with a Redis idempotency key](case-studies/06-double-submit-lock.md) | Atomic `SET NX EX`, TTL (20 s) set from 12 months of production latency |
| 7 | [Profiling a 20 s frontend freeze on a 500-row admin list](case-studies/07-frontend-profiling-checkbox-render.md) | Chrome profiling found an O(n²) checkbox plugin taking ~80% of script time. Page 42 s → 13 s at 6× CPU slowdown, popup 26 s → 0.5 s |

## Toolbox

Ruby on Rails · Sidekiq · RSpec · jQuery / Chrome DevTools Performance · MySQL / Aurora (EXPLAIN, composite and descending indexes, Index Condition Pushdown, optimizer hints, triggers, bulk loading, online DDL) · OpenSearch / Elasticsearch · Redis · AWS (ECS Fargate, RDS, OpenSearch Service, CloudWatch, Step Functions, S3, CloudFront, CDK) · Gatling · Docker

## How I work

- Measure first: CloudWatch, EXPLAIN, replaying real production queries, load tests on production-sized clones
- Weigh alternatives with numbers, including cost, and write down why each was rejected
- Ship in reversible steps, with a rehearsed rollback
