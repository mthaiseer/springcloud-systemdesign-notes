# URL shortener · Quick estimation tables

## 1. Cache and database

| Same-region estimate | Redis / ElastiCache | SQL database |
|---|---:|---:|
| Read latency | ≈1 ms | 5–30 ms |
| Write latency | 1–2 ms | 5–30 ms |
| Throughput | ≈100K requests/s per node | 50K reads/s or 20K writes/s |

## 2. When to consider sharding

| System | Example capacity in notes | Review sharding around |
|---|---|---|
| Cache | 500 GB–1 TB RAM | 500 GB–1 TB of hot data |
| SQL database | RDS 64 TB · Aurora 128 TB | 50–100 TB of stored data |

These screenshot figures are interview estimates. Check actual node limits, memory, throughput and latency before sharding.

## 3. URL shortener · Requests per second

**Daily creates** = 10⁶ users × 50% × 2 links = **10⁶ writes/day**.

Assume 10 redirects per creation and a 5× peak. Round one day to 10⁵ seconds for quick math.

| Operation | Average per second | Peak per second |
|---|---:|---:|
| Write · create a link | 10⁶ ÷ 10⁵ = **10** | **50** |
| Read · open a link | 10⁷ ÷ 10⁵ = **100** | **500** |
| **Total** | **110** | **550** |

Using the full 86,400 seconds per day gives about **637 requests/s** at peak.

## 4. URL shortener · Storage

| Field | Average size |
|---|---:|
| Original URL | 100 B |
| Short code | 10 B |
| **Total** | **110 B ≈ 10² B** |

| Period | Quick calculation | Raw storage |
|---|---|---:|
| Day | 10⁶ × 10² B = 10⁸ B | **0.1 GB** |
| Year | 365 × 0.1 GB = 36.5 GB | **≈40 GB** |
| 10 years | 10 × 40 GB | **≈400 GB** |

At 110 B per link, the ten-year total is **401.5 GB**. This assumes steady creation volume and excludes indexes, replicas and click logs.

**Decision** · Start with one indexed SQL database. The estimated 400 GB alone gives no reason to shard.
