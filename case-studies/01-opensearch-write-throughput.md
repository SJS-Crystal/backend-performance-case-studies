# Cutting OpenSearch disk writes by 34–39% so nightly reindex batches stop hitting the EBS throughput ceiling

**Stack:** Rails, OpenSearch (Elasticsearch API), AWS EBS gp3, Step Functions batches, CloudWatch

**Role:** Owner — investigation, PoC, cost analysis, implementation

## Problem

Two nightly batches rebuild the job-search index from scratch: one publishes jobs, the other refreshes page-view counts. Production ran 2 data nodes with gp3 volumes provisioned at 593 MiB/s, which is already the ceiling for that instance family.

- The `ThroughputThrottle` alarm fired 8–10 times a week on both nodes
- Peak write measured 631 MiB/s and 623 MiB/s, above the ceiling
- A 2024 fix (3rd master node, max EBS throughput) had not stopped the alarms

In the dev cluster (1 × t3.small), the same batches failed with `429` circuit-breaker rejections and `execution expired` timeouts. The batch size had to drop from 500 to 200–250 jobs to finish at all.

## Root cause

I measured where the bytes came from. Each rebuild wrote **about 1.8–2.0 GB per node**, for three reasons:

1. **1 primary + 1 replica**: both nodes indexed the full dataset at the same time
2. **`refresh_interval: 1s`**: about 150 tiny segments per node per build, then ~14 merges per node that rewrote ~1000 MB more. That is more than half of all writes
3. **`store: true` in the mapping**: every field was written twice (`_source` plus stored field), but the app only reads `_source`

## Solution

| # | Change | Targets |
|---|---|---|
| 1 | Build the new index with `number_of_shards: 2, number_of_replicas: 0`, bulk import, then set `replicas: 1`, wait for **green**, and only then swap the alias. The replica is copied from finished segments, so it skips indexing and merging | cause 1 |
| 2 | During the build, set `refresh_interval: 30s` (segments per node: ~150 → ~13) and raise the number of segments allowed before a merge from 10 to 1000, so no merge runs during the build. Restore both before the alias switch | cause 2 |
| 3 | Drop stored fields and keep `_source` only | cause 3 |
| 4 | Rails side: aggregate page views in SQL instead of loading rows into Ruby, remove duplicate queries and repeated Redis reads, copy images in parallel | batch time |

The build sequence for changes 1–3 (simplified):

```http
PUT /published-job-20261101          # new index, alias still points to the old one
{ "settings": { "number_of_shards": 2, "number_of_replicas": 0, "refresh_interval": "30s" },
  "mappings": { ... no "store": true ... } }

POST /_bulk                           # import: each node writes only its own primary shard

PUT /published-job-20261101/_settings
{ "number_of_replicas": 1, "refresh_interval": "1s" }   # and restore the merge policy

GET /_cluster/health/published-job-20261101?wait_for_status=green   # replica copied from finished segments

POST /_aliases                        # atomic switch
{ "actions": [ { "remove": { "index": "published-job-*", "alias": "published-job" } },
               { "add":    { "index": "published-job-20261101", "alias": "published-job" } } ] }
```

To pick the refresh interval, I benchmarked five values on the same test build:

| refresh_interval | Write time | Total writes (2 nodes) |
|---|---|---|
| 1s | 184 s | 2666 MB |
| 10s | 175 s | 2365 MB |
| 15s | 173 s | 2218 MB |
| **30s** | **170 s** | **2208 MB** |
| 60s | 174 s | 2295 MB |

30 s gave both the lowest total writes and the shortest write time. Going higher stopped helping.

**Alternatives rejected, with numbers:**

- **Bigger instances.** Every size from r5.large to r5.4xlarge has the same 593 MiB/s cap. The first size with a higher cap (r5.12xlarge, 1187 MiB/s) costs 3928 USD per node per month
- **More data nodes** (+654 USD/month). With a single primary shard, extra nodes do not spread the write load
- **Update only changed documents.** About 90% of jobs change every day, so the saving is small
- **Sleep between bulk requests.** This spreads the writes out but makes the batch slower, which the business did not accept

For dev, the root cause was memory: a t3.small node has 2 GB RAM, so it spent its time in GC (timeouts) and its circuit breaker rejected bulk requests (429). I moved it to a 3-node t3.medium cluster: more heap per node, and the cluster keeps working if one node restarts. I evaluated m5.large first and downsized to t3.medium to keep the increase at 213.18 USD/month.

## Results

Measured on a staging cluster built from a production RDS snapshot, so the data size matches production:

| Metric | Before | After | Change |
|---|---|---|---|
| Publish batch duration | 22.9 min | 16.3 min | **−29%** |
| Page-view batch duration | 7.3 min | 3.2 min | **−56%** |
| Writes per node, publish batch | 1976 MB | 1205 MB | −39% |
| Writes per node, page-view batch | 1865 MB | 1227 MB | −34% |
| Peak micro-burst write, publish batch | 599 MiB/s | 389 MiB/s | under the 593 MiB/s cap |
| Peak micro-burst write, page-view batch | 659 MiB/s | 194 MiB/s | under the 593 MiB/s cap |

In dev, the PoC took 429 errors from 3 to 0 and timeouts from 2 to 0.

## What I'd highlight

- Measured the root cause per source of writes instead of buying bigger hardware
- Rejected each scaling option with a cost figure
- Benchmarked tuning parameters instead of guessing them
