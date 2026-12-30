# Orders at scale · A million rows and ten failure labs

| Build and measure | Break and recover | Operate |
|---|---|---|
| [01 Design](#01-design) · [02 Setup](#02-setup) | [07 Shard](#07-shard) · [08 Verify](#08-verify) | [12 Migration](#12-migration-and-rebalancing) |
| [03 Replication](#03-replication) · [04 Growth](#04-growth) | [09 Concurrent orders](#09-concurrent-orders) | [13 Failover and recovery](#13-failover-and-recovery) |
| [05 Index](#05-index) · [06 Partition](#06-partition) | [10 Redis failure](#10-redis-failure) | [14 Readiness](#14-readiness-checklist) |
| [Source files](#source-files) | [11 Load and monitoring](#11-load-and-monitoring) | [Optional ShardingSphere](#optional-shardingsphere) |

**Start here** · Build the project once. Follow the numbered sections in order. Run the ShardingSphere alternative last. Every experiment uses the same logical orders table. Spend the first pass on sections 1–8 and the second on failure drills.

| Checkpoint | Pass condition |
|---|---|
| Read scaling | Same customer history after indexing and sharding |
| Safe writes | One creation from 20 requests and one version increment from two cancellations |
| Failure isolation | An outage on the odd shard leaves the even shard readable |
| Recovery | Prove which transaction survived and which node may accept writes |

> This is a local engineering lab. Do not expose the demo endpoints or run the failure drills against a live database. Use a fresh folder and fresh volumes. The earlier schema lacks the version column.

## 01 Design

**One question throughout** · Customer 42 opens My Orders. Can we return their three newest paid orders as the business grows from 1,000 to 1,000,000 orders?

| Stage | What changes? | What proves it worked? |
|---|---|---|
| Grow | Java inserts more rows | The API still returns three correct orders |
| Index | MySQL can look up one customer’s paid orders in order | The plan stops after three matching entries |
| Partition | MySQL organizes one table into three ranges | A qualifying ID filter skips two partitions |
| Replicate | A second MySQL instance copies the source | Stop replay, observe lag, resume and catch up |
| Shard | Two independent servers take different customers | 500,000 rows on each, zero misplaced rows |

```mermaid
flowchart TD
    A["Before · Spring Boot"] --> P[("Source · 1,000,000 orders")]
    P -->|binary log| R[("Replica · 1,000,000 copies")]
    P -.->|one-time copy| X[("Shard 0 · 500,000 even")]
    P -.->|one-time copy| Y[("Shard 1 · 500,000 odd")]
    B["After · Spring Boot"] -->|customer 42| X
    B -->|customer 43| Y
```

There is **one logical table**, `orders`. Each server has its own physical copy or subset. The old source and replica remain available for comparison. They do not follow new writes on the shards.

**Is ShardingSphere a good idea?** For learning, start with the two-line Java routing rule. For several Spring services with many SQL statements, ShardingSphere-JDBC can centralize routing and merge supported cross-shard queries. Try it in the optional extension. At 1,000,000 rows this query already performs well with a single indexed database. Row count alone does not justify sharding.

## 02 Setup

Use Docker Desktop with Compose v2 and Windows CMD. Use a fresh project folder so earlier lab data stays separate. The containers use private MySQL ports. The API and monitoring ports are published only on localhost. Local lab passwords are included for repeatability.

```cmd
mkdir orders-growth-v3
cd orders-growth-v3
mkdir src\main\java\demo
```

Copy the [thirteen source files](#source-files) once. All subsequent labs use the same project. No stored procedure, recursive generator or join is needed.

| CMD window | Purpose |
|---|---|
| A | Compose, Java loader and cURL |
| B | Source MySQL client |
| C | Replica MySQL client |

### Step 1 · Start the source, replica and Redis

```cmd
set MODE=single
docker compose config --quiet
docker compose build api
docker compose up -d --wait source replica cache
docker compose ps
```

**Why start the replica before growth?** Both servers start with the same empty schema. We can capture the log position before the first order is inserted and avoid having to restore a snapshot later.

### Step 2 · Connect

Run the matching command in B and C from the project directory. Enter `RootLab42` when asked. Admin access here is for replication setup. Spring Boot uses the separate `learner` account.

| Window | CMD |
|---|---|
| B | `docker compose exec source mysql -uroot -p order_lab` |
| C | `docker compose exec replica mysql -uroot -p order_lab` |

Run in both clients.

```sql
SHOW TABLES;
SELECT COUNT(*) FROM orders;
```

**Checkpoint** · Each server must show one table and zero orders. If either has data, skip the empty-source setup and see [Recovery](#reset-and-rollback).

## 03 Replication

### Step 1 · Record where to start

On **source B**, before loading any rows, run the following.

```sql
CREATE USER 'stream'@'%' IDENTIFIED BY 'Stream42';
GRANT REPLICATION SLAVE ON *.* TO 'stream'@'%';
SHOW BINARY LOG STATUS;
```

Copy your `File` and `Position` values. The name `REPLICATION SLAVE` is MySQL’s privilege syntax. We call the two roles source and replica.

### Step 2 · Connect the replica

On **replica C**, replace the two example values below with the file and position from B. Keep quotes around the filename. Leave the position numeric.

```sql
CHANGE REPLICATION SOURCE TO
    SOURCE_HOST='source',
    SOURCE_PORT=3306,
    SOURCE_USER='stream',
    SOURCE_PASSWORD='Stream42',
    SOURCE_LOG_FILE='binlog.000002',
    SOURCE_LOG_POS=2052,
    SOURCE_SSL=1;

START REPLICA;
SET GLOBAL super_read_only=ON;
SHOW REPLICA STATUS\G
```

Repeat the last command after a few seconds. Check `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes` and empty `Last_IO_Error` and `Last_SQL_Error`. Reapply the runtime read-only setting after restarting this replica. For production, configure persistent read-only settings, certificate verification and managed secrets.

```mermaid
sequenceDiagram
    participant A as Java loader
    participant S as Source
    participant L as Replica relay log
    participant R as Replica table
    A->>S: Insert orders and commit
    S-->>A: Acknowledge local commit
    S->>L: Receiver copies binlog events
    L->>R: SQL thread applies events
    Note over L,R: Replay can lag behind receipt
```

This is asynchronous replication. The source does not wait for the replica to apply changes. The API still reads the source. Use replica reads for features that tolerate stale results, such as a historical report.

## 04 Growth

### Round 1 · 1,000 orders

In A run the loader, then start the API. Wait for `Started OrdersApp`.

```cmd
docker compose run --rm api grow 1000
docker compose up -d api
docker compose logs api
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
```

| id | amount | status |
|---:|---:|---|
| 942 | 19.42 | PAID |
| 642 | 16.42 | PAID |
| 342 | 13.42 | PAID |

The Java loop assigns customer IDs 1–100 repeatedly. Each customer rotates through PAID, PENDING and CANCELLED. Customer 42’s paid IDs are 42, 342, 642 and 942. Return the last three in descending order.

In B and C run `SELECT COUNT(*) FROM orders;`. Wait for both to show 1,000.

### Round 2 · Create replica lag at 10,000

Follow these steps in order. Only pause the SQL thread on the disposable replica.

| Step | Window | Command | Expected result |
|---|---|---|---|
| 1 | C | `STOP REPLICA SQL_THREAD;` | Replay paused |
| 2 | A | `docker compose run --rm api grow 10000` | 9,000 more rows |
| 3 | B | `SELECT COUNT(*) FROM orders;` | 10,000 |
| 4 | C | `SELECT COUNT(*) FROM orders;` | **1,000** |
| 5 | C | `SHOW REPLICA STATUS\G` | Receiver Yes, SQL No |
| 6 | C | `START REPLICA SQL_THREAD;` | Catch-up begins |
| 7 | C | `SELECT COUNT(*) FROM orders;` | Eventually 10,000 |

**What just happened?** The receiver could collect changes while the table remained stale. An order-history request on the replica could miss recent purchases during that interval.

### Round 3 · 100,000 orders

```cmd
docker compose run --rm api grow 100000
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
```

Check for IDs **99942, 99642, 99342**. Repeat the count on B and C. Wait for both to reach 100,000.

### Round 4 · 250,000 orders

```cmd
docker compose run --rm api grow 250000
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
curl.exe -sS http://127.0.0.1:8080/customers/43/orders
```

Both databases should reach 250,000. The next command adds another 750,000 orders.

| Target | Rows added | Newest paid ID for customer 42 |
|---:|---:|---:|
| 1,000 | 1,000 | 942 |
| 10,000 | 9,000 | 9942 |
| 100,000 | 90,000 | 99942 |
| 250,000 | 150,000 | 249942 |
| 1,000,000 | 750,000 | 999942 |

### Round 5 · One million orders

```cmd
docker compose run --rm api grow 1000000
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
curl.exe -sS http://127.0.0.1:8080/customers/43/orders
curl.exe -sS http://127.0.0.1:8080/reports/legacy-count
```

The report endpoint reads the replica using a separate read-only pool. Repeat after replay catches up. Expect 1000000. The customer endpoint still uses the source. Save both customer responses. After cutover this report describes only the original dataset.

**Loader rule** · The number is the final total. Run one loader at a time and keep IDs contiguous. The tool uses COUNT to determine where to resume. Never delete or manually insert rows during growth.

## 05 Index

### Step 1 · Measure before

In source B, run the same query the controller uses. The prefix `EXPLAIN ANALYZE` runs the SELECT and shows its actual work.

```sql
EXPLAIN ANALYZE
SELECT id, amount, status FROM orders
WHERE customer_id=42 AND status='PAID'
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

### Step 2 · Add one index

```sql
CREATE INDEX ix_recent
ON orders(customer_id, status, created_at DESC, id DESC);
```

Repeat step 1. This index groups records by customer and status, then stores matching entries newest first. The ID breaks timestamp ties.

| Local plan at 1,000,000 | Before | After |
|---|---:|---:|
| Access step | Table scan | Index lookup |
| Actual rows produced by access step | 1,000,000 | 3 |
| Separate sort | Yes | No |
| Returned | 3 | 3 |
| One measured SQL execution | 772 ms | 3.2 ms |

These are single instrumented SQL executions. Machine load and caching affect timings. The change in rows scanned is the strongest evidence here.

### Step 3 · Find expensive queries before changing settings

In B use this optional MySQL Performance Schema report after running both plans. It shows cumulative workload by statement shape. Run the normal SELECT too, without EXPLAIN, so its digest appears independently.

```sql
SELECT DIGEST_TEXT, COUNT_STAR, SUM_ROWS_EXAMINED, SUM_ROWS_SENT
FROM performance_schema.events_statements_summary_by_digest
WHERE SCHEMA_NAME='order_lab'
ORDER BY SUM_TIMER_WAIT DESC LIMIT 5;
```

Look for high total time and a large gap between examined and returned rows. Compare interval changes rather than assuming old cumulative totals reflect the current index. For a slow-log exercise on this disposable source, first record the original settings.

```sql
SHOW VARIABLES LIKE 'slow_query_log%';
SHOW VARIABLES LIKE 'long_query_time';
SET GLOBAL slow_query_log=ON;
SET SESSION long_query_time=0.05;
SELECT SLEEP(0.1);
```

Inspect the configured slow log inside the source container. The sleep is a controlled marker. It does not simulate table access. Restore the original global logging setting and session threshold. Avoid logging sensitive query values in shared environments.

### Step 4 · Measure the API too

Use this in A before and after creating the index. Run three warm-ups and compare the median of the next 11 successful calls. cURL prints seconds. Multiply by 1,000 for milliseconds.

```cmd
curl.exe -sS -o NUL -w "%{http_code}  %{time_total}\n" http://127.0.0.1:8080/customers/42/orders
```

**Earlier API baseline** · These are the original guide’s local HTTP medians with the same seed values and SELECT. They were measured separately before the routing code was added. To reproduce at every size, repeat the plan and HTTP comparisons during each growth round, then `DROP INDEX ix_recent ON orders;` before growing again. Keep it after the final round.

| Rows | Primary key only | With ix_recent | Same three orders? |
|---:|---:|---:|---|
| 1,000 | 12.80 ms | 15.44 ms | Yes |
| 10,000 | 22.23 ms | 11.73 ms | Yes |
| 100,000 | 50.83 ms | 10.32 ms | Yes |
| 250,000 | 96.31 ms | 11.10 ms | Yes |

```mermaid
xychart-beta
    title "Median API latency · tall bars show the unindexed cost"
    x-axis ["1K", "10K", "100K", "250K"]
    y-axis "Milliseconds" 0 --> 105
    bar [12.80, 22.23, 50.83, 96.31]
    line [15.44, 11.73, 10.32, 11.10]
```

Bars show the primary-key-only baseline. The line shows the indexed query.

## 06 Partition

**First predict** · Will dividing the table by ID improve a query that only filters customer and status?

### Step 1 · Split one physical table into three ID ranges

Run once in source B. Wait for the rebuild to complete. Replication also sends this DDL to C. Leave the replica alone while it catches up.

```sql
ALTER TABLE orders
PARTITION BY RANGE (id) (
    PARTITION p1 VALUES LESS THAN (100001),
    PARTITION p2 VALUES LESS THAN (200001),
    PARTITION p3 VALUES LESS THAN MAXVALUE
);
```

| Partition | Seeded IDs | Rows |
|---|---|---:|
| p1 | 1–100,000 | 100,000 |
| p2 | 100,001–200,000 | 100,000 |
| p3 | 200,001–1,000,000 | 800,000 |

### Step 2 · Look at the partitions column

```sql
EXPLAIN SELECT id, amount, status FROM orders
WHERE customer_id=42 AND status='PAID'
ORDER BY created_at DESC, id DESC LIMIT 3;

EXPLAIN SELECT id, amount, status FROM orders
WHERE id>200000 AND customer_id=42 AND status='PAID'
ORDER BY created_at DESC, id DESC LIMIT 3;
```

| Observed plan | Partitions | Index |
|---|---|---|
| Original API | p1, p2, p3 | ix_recent |
| Recent ID range | p3 only | ix_recent |

**Conclusion** · Pruning helps only when the query gives MySQL enough information to eliminate partitions. The second query excludes older orders. Keep the original API unchanged. Both queries still run on one MySQL instance.


## 07 Shard

**Now change the storage location.** Keep every order for one customer on the same server. Use `customer_id % 2` because the main query always knows the customer.

```mermaid
flowchart TD
    G["GET customer orders"] --> K{"Customer ID mod 2"}
    K -->|0| A[("shard0 · even customers")]
    K -->|1| B[("shard1 · odd customers")]
    A --> C["Customer 42 · latest paid orders"]
    B --> D["Customer 43 · latest paid orders"]
```

### Step 1 · Start two more independent MySQL servers

Run in A. Keep the source still. Do not run any more growth commands. If memory is tight, pause the existing replica with `docker compose stop replica` after it has caught up.

```cmd
docker compose up -d --wait shard0 shard1
docker compose ps
```

Open each shard client, one at a time. Use `Learn42` and type `exit` between sessions.

| Server | CMD |
|---|---|
| Even | `docker compose exec shard0 mysql -ulearner -p order_lab` |
| Odd | `docker compose exec shard1 mysql -ulearner -p order_lab` |

Run this on **each shard**, once. Each starts with the same empty schema, so neither inherits the source’s later indexes or partitions.

```sql
SELECT COUNT(*) FROM orders;
CREATE INDEX ix_recent ON orders(customer_id,status,created_at DESC,id DESC);
```

Expect zero rows before copying.

### Step 2 · Interrupt and resume a real copy

Before copying, stop the API with `docker compose stop api`. No other writers may use the source or targets. Keep the two new target tables empty. The SQL clients may stay connected.

```cmd
docker compose run --rm -e PAUSE_COPY=yes api copy
```

This command deliberately exits with an exception after the first page commits. Inspect `SELECT COUNT(*) FROM orders;` on shard0. Expect **2,000**. Shard1 is still empty. Resume without the flag.

```cmd
docker compose run --rm api copy
```

```text
SHARD0 rows = 500000
SHARD1 rows = 500000
```

The copier reads pages of 2,000 rows ordered by ID. Every page commits as a unit. The largest committed ID in each destination is the resume point, so earlier pages are skipped. The single-writer rule and frozen source are essential. A missing earlier row, out-of-order manual insert or concurrent update breaks this assumption. For a live migration use section 12.

### Step 3 · Check placement before switching traffic

| Where | SQL | Expected |
|---|---|---:|
| Source | `SELECT COUNT(*) FROM orders;` | 1,000,000 |
| shard0 | `SELECT COUNT(*) FROM orders;` | 500,000 |
| shard1 | `SELECT COUNT(*) FROM orders;` | 500,000 |
| shard0 | `SELECT COUNT(*) FROM orders WHERE MOD(customer_id,2)=1;` | 0 |
| shard1 | `SELECT COUNT(*) FROM orders WHERE MOD(customer_id,2)=0;` | 0 |

Stop if any check fails. Counts and routing detect several mistakes but cannot prove every value matches. For a live migration also reconcile checksums and changes made during the copy.

### Step 4 · Switch the API

In CMD window A, set the variable in the same shell where you run Compose. Wait for the app to restart.

```cmd
set MODE=sharded
docker compose up -d --force-recreate api
docker compose logs api
```

## 08 Verify

### Step 1 · Compare the same two customers

```cmd
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
curl.exe -sS http://127.0.0.1:8080/customers/43/orders
```

| Customer | Before | After | Observed paid order IDs in both |
|---|---|---|---|
| 42 | source | shard0 | 999942, 999642, 999342 |
| 43 | source | shard1 | 999943, 999643, 999343 |

### Step 2 · Simulate one shard failing

Optional drill for the manual router. In A stop only shard1.

```cmd
docker compose stop shard1
curl.exe -i http://127.0.0.1:8080/customers/42/orders
curl.exe -i http://127.0.0.1:8080/customers/43/orders
docker compose start shard1
```

Expected behavior · Customer 42 still works. In the local outage check the even customer returned 200 and the odd customer returned 503. Retry after shard1 is healthy. Verify both endpoints before continuing. Never route an unavailable customer to the other shard. It holds different data.

### Read your result

| Local check | Observed |
|---|---|
| Customer 42 after stopping the odd shard | 200 with the three latest paid orders |
| Customer 43 during that outage | 503 |
| Cache unavailable during a status read | 200 from MySQL, with two failed cache operations recorded |

### What changes in production?

| Issue | Practical next step |
|---|---|
| New orders | Resolve the shard before INSERT. Use globally unique IDs or a deliberate per-shard ID scheme |
| One customer is extremely busy | Monitor load per shard. Equal row counts do not guarantee equal traffic |
| Add shard 2 | Do not just change modulo 2 to modulo 3. Migrate stable buckets and update a routing directory |
| Lookup by order ID only | Include the customer ID or maintain an order-to-shard lookup |
| Replica needed after migration | Configure one or more replicas per shard. The old source replica does not protect the new shards |
| No write downtime permitted | Snapshot, capture subsequent changes, catch up, reconcile, fence writes and switch ownership |

## 09 Concurrent orders

**Run after the manual shard switch.** This API is for an isolated development machine. It trusts caller-supplied IDs, has no authentication and deliberately uses a single table. Keep the ports bound to localhost.

### A · Submit one order 20 times

Imagine a client times out before it receives the success response. It retries the same order. The order ID is the idempotency key in this exercise. We reserve IDs above 1,000,000. The last two digits map to the customer, with 00 reserved for customer 100. This prevents a caller routing the same ID to different shards through this endpoint.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant S as Shard 0
    A->>S: Insert order 1000042
    B->>S: Insert same primary key
    S-->>A: Created · 201
    S-->>B: Duplicate key
    B->>S: Compare customer and amount
    S-->>B: Same payload · replay 200
```

Create `race.js` from the source section. Run it **once on a fresh fixture**. The first client to reach MySQL wins.

```cmd
docker compose run --rm load run /race.js
```

| Requests | Result | Meaning |
|---|---|---|
| 1 | 201 Created | Inserted once |
| 19 | 200 Replay | Same intent, no duplicate |
| 0 | Other | Any unexpected status needs investigation |

A second run on the same row returns 20 replays and fails the first-run thresholds by design.

In shard0 verify the durable result. Even if response delivery fails, the database count must be one.

```sql
SELECT id, customer_id, amount, status, version
FROM orders WHERE id=1000042;
```

| id | customer_id | amount | status | version |
|---:|---:|---:|---|---:|
| 1000042 | 42 | 50.00 | PAID | 0 |

Try an altered payload. Expect HTTP 409. The original amount must remain 50.00.

```cmd
curl.exe -i -X POST "http://127.0.0.1:8080/order/42/1000042?cents=6000"
```

**Why this works** · The primary key arbitrates concurrent inserts. A preliminary SELECT followed by INSERT alone leaves a race. In a real checkout system, scope an idempotency key to the authenticated client, persist the request fingerprint and original result, and deduplicate downstream payments too.

### B · Warm the Redis cache

```cmd
curl.exe -i http://127.0.0.1:8080/order/42/1000042
curl.exe -i http://127.0.0.1:8080/order/42/1000042
```

The first response should be `X-Cache: MISS`. The next should be `HIT` within 30 seconds. Both return PAID. Use `?fresh=true` to bypass Redis on the authoritative read.

### C · Two agents try to cancel the same order

Open two CMD windows and send this command in both. Even sequential requests with the original version demonstrate the stale edit.

```cmd
curl.exe -i -X POST "http://127.0.0.1:8080/order/42/1000042/cancel?version=0"
```

| Attempt | SQL effect | Response |
|---|---|---|
| First winner | PAID → CANCELLED, version 0 → 1 | 200 |
| Stale attempt | No matching row | 409 |

Run the SELECT again. Only one version increment is allowed. The status predicate also guards against invalid state transitions. A real retry-friendly cancellation API may return a prior result for a duplicate operation key.

### D · See the pessimistic alternative

Use two separate shard0 clients. Only run this after C. All changes below are rolled back.

| Step | Client A | Client B |
|---|---|---|
| 1 | `START TRANSACTION; SELECT id FROM orders WHERE id=1000042 FOR UPDATE;` | — |
| 2 | — | `START TRANSACTION; SELECT id FROM orders WHERE id=1000042 FOR UPDATE;` waits |
| 3 | `ROLLBACK;` | Obtains the lock |
| 4 | — | `ROLLBACK;` |

Use a short locking transaction when conflicts are frequent. Never hold the lock while waiting for an external payment provider. For multiple orders acquire row locks in ascending ID order to reduce deadlocks.

## 10 Redis failure

```mermaid
flowchart TD
    G["GET order status"] --> Q{"Fresh read required?"}
    Q -->|Yes| M["Read customer shard"]
    Q -->|No| R{"Redis result"}
    R -->|Hit| H["Return cached status"]
    R -->|Miss or error| M
    M --> C["Return status and try cache fill on ordinary reads"]
    U["Successful cancellation"] --> D["Delete cached status"]
```

### Step 1 · Test invalidation

```cmd
curl.exe -i http://127.0.0.1:8080/order/42/1000042
curl.exe -i http://127.0.0.1:8080/order/42/1000042?fresh=true
```

Both should return CANCELLED. The first read after a successful invalidation misses. The second explicitly bypasses Redis.

### Step 2 · Stop the cache

```cmd
docker compose stop cache
curl.exe -i http://127.0.0.1:8080/order/42/1000042
curl.exe -sS http://127.0.0.1:8080/metrics
docker compose start cache
```

The demo catches Redis failures and queries MySQL. A failed GET and a failed refill can increment the error counter twice for one HTTP call. Check response latency as well as status.

### Step 3 · Reproduce stale data without changing MySQL

With Redis running and the manual API in sharded mode, put an intentionally stale value in this lab key.

```cmd
docker compose exec cache redis-cli SET orders:sharded:42:1000042 PAID EX 30
curl.exe -sS http://127.0.0.1:8080/order/42/1000042
curl.exe -sS http://127.0.0.1:8080/order/42/1000042?fresh=true
docker compose exec cache redis-cli DEL orders:sharded:42:1000042
```

| Ordinary read | Fresh read | Explanation |
|---|---|---|
| PAID | CANCELLED | Cache contains an older value |

**Production gaps to address** · A reader can repopulate stale data after a concurrent invalidation. The sample TTL only bounds ordinary cache lifetime. Use a version-aware cache strategy or durable invalidation and require a fresh read for critical decisions. Add bounded fallback concurrency so an outage cannot overload the database.

| Failure exercise | Reproduce | Repair to evaluate |
|---|---|---|
| Stampede | Expire one hot key, request it concurrently | Coalesce concurrent misses per key |
| Penetration | Repeat requests for a missing ID | Short negative TTL with invalidation on creation |
| Avalanche | Expire many hot keys simultaneously | Jitter expiry and limit refill traffic |

## 11 Load and monitoring

### Step 1 · Launch Prometheus and Grafana

Use the same project folder and the source files at the end. Use the manual router throughout. On a new Grafana installation configure the initial administrator password when prompted. Run the tests on an idle machine first.

```cmd
docker compose up -d prometheus grafana
curl.exe -sS http://127.0.0.1:8080/metrics
```

1. Open [Prometheus targets](http://127.0.0.1:9090/targets). Confirm the orders job is UP.
2. Open [Grafana](http://127.0.0.1:3000), sign in with the initial local admin credentials and change the password.
3. Add a Prometheus data source with URL `http://prometheus:9090`. Save and test.
4. Create a dashboard, add a time-series panel for each expression below, and use a five-minute time range with a five-second refresh.

| Panel | PromQL | Interpretation |
|---|---|---|
| Service reachable | `up{job="orders"}` | Zero means a scrape failed |
| Borrowed connections | `orders_active` | Compare each pool with the limit of four |
| Waiting threads | `orders_waiting` | Sustained nonzero values suggest pool pressure |
| Cache errors | `increase(orders_cache_errors_total[2m])` | Redis operations failing |
| Cache hit fraction | `rate(orders_cache_hits_total[2m]) / (rate(orders_cache_hits_total[2m]) + rate(orders_cache_misses_total[2m]))` | Undefined without ordinary status requests |

The first pool is the source in single mode and shard0 in sharded mode. The second is shard1. Pools appear after first use. These custom counters reset on restart. The recent-orders benchmark bypasses Redis. Generate cache traffic separately with section 10. A five-second scrape can miss short spikes.

### Step 2 · Benchmark the same endpoint under three traffic shapes

Run one command at a time. Use the manual sharded mode. Customer 42’s extra test order must be cancelled before these checks. All three profiles verify the newest paid ID and the response size.

```cmd
docker compose run --rm load run /load.js
docker compose run --rm load run -e HOT=yes /load.js
docker compose run --rm load run -e SPIKE=yes /load.js
```

| Test | Shape | Question |
|---|---|---|
| Balanced | Eight VUs, alternating 42 and 43 | How do two active pools perform? |
| Hot shard | Eight VUs, about 90% for 42 | Does one pool become the bottleneck? |
| Spike | 4 → 40 → 4 VUs | Do waits and errors settle afterwards? |

| Local run | Checks passed | RPS | p95 | HTTP errors |
|---|---:|---:|---:|---:|
| Balanced | 5,731 | 572.9 | 36.10 ms | 0 |
| Hot shard | 6,191 | 618.9 | 27.13 ms | 0 |
| Spike | 9,946 | 662.7 | 101.16 ms | 0 |

**Interpret the result** · The hot profile did not slow this run down. Two frequently read customers fit comfortably in memory. Repeat with a larger working set before claiming that skew is harmless. The spike had higher throughput and nearly three times the baseline p95. The spike p95 covers the entire run. Inspect time-series data for recovery.

Read `checks` first, then `http_req_failed`, `http_req_duration` p95 and `http_reqs` per second. Example thresholds are p95 below 250 ms, failures below 1% and 100% correct bodies. A threshold breach makes k6 exit nonzero. These are short diagnostic runs on a closed workload. They cannot establish production capacity. Repeat with representative traffic, more customers and longer phases.

### Step 3 · Make pool pressure visible

Optional lab. In CMD first create a disposable order with `curl.exe -i -X POST "http://127.0.0.1:8080/order/42/1000142?cents=6000"`. In a shard0 client open a transaction holding a row lock on this order. Use this isolated exercise instead of increasing the pool blindly.

```sql
START TRANSACTION;
SELECT id FROM orders WHERE id=1000142 FOR UPDATE;
```

In another CMD, run the supplied `pool.js` against the lab. Its requests attempt cancellation with **version 0** on the locked row. The controller’s JDBC socket timeout is three seconds and the four-connection pool waits at most 1.5 seconds to borrow. Keep the lock held until the run ends. Check the API logs and `orders_waiting`. Pool timeouts can produce 503s.

```cmd
docker compose run --rm load run /pool.js
```

**Observed** · Under the intentional lock, all 72 HTTP calls failed in the local run. This is a failure injection result, not a normal load test.

**Release and verify** · In the SQL client run `ROLLBACK;` immediately after the exercise. A client timeout does not guarantee that its server-side update failed. Inspect `SELECT status,version FROM orders WHERE id=1000142;` after the requests finish. Remove only the test fixture with `DELETE FROM orders WHERE id=1000142 AND customer_id=42;`. Do not reset the seeded orders.

**Better repair** · Shorten transactions, bound waiting time, measure database saturation and add admission control. Increasing every pool can exhaust MySQL. Four application instances with two four-connection shard pools can use 32 shard connections, plus report connections and administration.


## 12 Migration and rebalancing

### Check the real cost of a new shard

**Prediction** · What happens if you replace `customer % 2` with `customer % 3` without migrating?

| Customer | Old destination | New destination | Outcome |
|---:|---|---|---|
| 42 | 0 | 0 | Still found |
| 43 | 1 | 1 | Still found |
| 44 | 0 | 2 | Missing on the new server |
| 45 | 1 | 0 | Missing on an existing server |

The two original smoke tests would both pass. Add tests for 44 and 45 to catch this mistake. Customer 44’s newest seeded order is 999944. Customer 45’s is 999945.

### Move one stable bucket

**Design exercise** · Divide customer IDs into 100 logical buckets with `customer_id % 100`. Initially map even buckets to shard0 and odd buckets to shard1. This preserves current routing. Only change the directory entry for the bucket being moved.

```mermaid
flowchart TD
    A["Customer 44"] --> B["Bucket 44"]
    B --> V{"Routing epoch"}
    V -->|Before| X["Shard 0 owns writes"]
    X -->|Snapshot and replay| Y["Shard 2 shadow copy"]
    Y --> C{"Caught up and verified?"}
    C -->|No| X
    C -->|Yes| F["Fence old owner and drain final events"]
    F --> D["Publish new epoch · shard 2 owns writes"]
```

A hot bucket can move to another server. One extremely hot customer still needs separate treatment, such as caching or a workload-specific split. Row count and traffic skew are different problems.

### Online migration runbook

The Java copier in section 7 is deliberately offline. Here is how a write-active migration would differ.

| Gate | Action | Stop if |
|---|---|---|
| 1 · Snapshot | Pair a consistent snapshot with its binlog watermark. Retain the log and start buffering changes | Snapshot and position do not match |
| 2 · Copy | Copy immutable snapshot pages into clean staging targets | A page fails validation |
| 3 · Catch up | Replay inserts, updates and deletes in source order using CDC, with durable offsets and duplicate handling | Missing log range or repeated apply errors |
| 4 · Shadow | Read both stores for a sample. Compare IDs, values, versions and per-bucket totals at the same watermark | Any unexplained difference |
| 5 · Cutover | Fence old writes, finish in-flight transactions, record the final position and drain through it. Reconcile again, then switch ownership | Old clients can still write |
| 6 · Rollback window | Keep old data and a tested reverse replication or reconciliation path | Acknowledged target writes would be lost |

**Failure rehearsal** · Suppose a snapshot contains version 0, a cancellation writes version 1 during copying, and CDC delivers the cancellation twice. Apply the first version 1 update, ignore the replay, and reject any later version 0 snapshot overwrite. Deletes need a durable marker or equivalent ordered handling to prevent resurrection.

A binlog reader such as Debezium can capture changes. This document does not deploy a CDC cluster. The transaction log offset is distinct from the Java copier’s last committed order ID.

## 13 Failover and recovery

### A · Controlled promotion on the original pair

Do this last, on the disposable source and replica only. This exercise promotes the original replica for an isolated check. It does **not** make it a replacement for the two active shards. The current API has no automated failover. If the replica was paused, run `docker compose start replica` and reconnect its admin client before starting. Never stop the production writer for this demonstration.

1. Ensure the replica is running. Stop application and loader writes. In the source admin client, fence writers and capture the final binary log position.

```sql
SET GLOBAL super_read_only=ON;
SHOW BINARY LOG STATUS;
```

2. In the replica admin client run `SHOW REPLICA STATUS\G`. Confirm no errors, both threads running, and that `Relay_Source_Log_File` and `Exec_Source_Log_Pos` match the frozen source file and position. Also verify the source and replica counts and recent sample IDs. If the file or position does not match, stop here.
3. In CMD stop the **old source**. Only proceed after confirming it cannot accept writes.

```cmd
docker compose stop source
docker compose ps -a
```

4. On the replica stop replay and enable writes. Keep the old source fenced. Never promote merely because one network probe timed out.

```sql
STOP REPLICA;
SET GLOBAL super_read_only=OFF;
SET GLOBAL read_only=OFF;
START TRANSACTION;
UPDATE orders SET amount=amount+1 WHERE id=42;
SELECT amount FROM orders WHERE id=42;
ROLLBACK;
```

5. Confirm that the write was accepted and the rollback restored the previous amount. In a real switchover, route the writer endpoint to the new primary and rebuild or rejoin the old one as a follower before permitting it to serve. For this isolated drill no application traffic is redirected.

**Return the lab to its prior state** · Only if the test rolled back and no client committed a change on the promoted node, set `SET GLOBAL super_read_only=ON;` on the replica. Restart the old source with `docker compose start source`. Verify its role and startup settings, then run `START REPLICA;` on the replica. Check both replication threads. Any committed divergence requires a rebuild or reconciliation instead.

**Observed promotion check** · With the old source stopped, the promoted server accepted a test update to order 42. The amount changed from 10.42 to 11.42 and rolled back to 10.42.

### B · Backup restore without touching the live table

Use a fresh CMD window in the project directory. Keep source schema changes paused during the export. This backs up the **original source**, not writes made solely to the shards. Take a separate backup for every active shard.

```cmd
docker compose exec -T source mysqldump -uroot -pRootLab42 --single-transaction --source-data=2 --set-gtid-purged=OFF --databases order_lab > lab-backup.sql
findstr /C:"CHANGE REPLICATION SOURCE" lab-backup.sql
docker compose up -d restore
docker compose logs restore
```

Wait for the independent restore server to finish initialization. Confirm the dump command succeeded and the file is nonempty. The following import is deliberately aimed at the empty **restore** instance.

```cmd
docker compose exec -T restore mysql -uroot -pRootLab42 < lab-backup.sql
docker compose exec restore mysql -uroot -p order_lab
```

```sql
SELECT COUNT(*) FROM orders;
SELECT id, customer_id, amount FROM orders WHERE id=999942;
```

Expect one million rows and customer 42 with amount 109.42. Verify more than a count in production. Compare checksums by range, test representative reads, and run application smoke tests against the isolated restore.

### C · Point-in-time recovery exercise

**Scenario** · A backup finishes at 09:00. A legitimate order arrives at 09:10. An accidental deletion commits at 09:20. A backup-only restore would lose the 09:10 order.

| Input | Obtain from |
|---|---|
| Start position | Commented source coordinates in the dump |
| End position | Beginning of the unwanted transaction, confirmed with `mysqlbinlog` |
| Events | Archived source binary logs covering the entire range |

Use these example coordinates **only as a template**. Replace the filename and both positions. The example assumes both boundaries lie in the same file. Inspect the event stream first. Keep exact transaction boundaries.

```cmd
docker compose exec -T source mysqlbinlog --base64-output=DECODE-ROWS -vv /var/lib/mysql/binlog.000002 > inspect.txt
docker compose exec -T source mysqlbinlog --start-position=2052 --stop-position=4900 /var/lib/mysql/binlog.000002 > replay.sql
docker compose exec -T restore mysql -uroot -pRootLab42 < replay.sql
```

Use the ordinary replay output for import. The decoded inspection output is for humans. With multiple files include all intervening logs in order. Never replay a server-wide stream into a live application instance. This procedure assumes an isolated lab source with only the intended application workload.

**Recovery scorecard** · RPO is the acceptable amount of lost data. RTO is the acceptable time to restore service. Record the last recovered transaction, wall-clock restore time and whether the business checks passed. Replication alone propagates accidental deletes.

### D · Protect each shard

| Current lab | Production requirement |
|---|---|
| Old source → old replica | Separate backup and promotion plan for this pair |
| shard0 and shard1 each have one copy | Give each shard its own replica in a different failure domain |
| Manual decision to promote | Use a tested failover controller with quorum and fencing |
| One workstation | Simulate node, network and zone loss separately |

To practice per-shard replication, repeat section 3 for each **empty** pair before section 7’s copy. Use unique server IDs, the shard’s own binlog coordinates and its service hostname. If a shard already has data, seed its replica from a consistent backup first. Do not start replication at today’s position on an empty follower.

## 14 Readiness checklist

| Failure | Pass condition | Evidence to retain |
|---|---|---|
| Duplicate submission | Exactly one durable row | HTTP counts and SQL result |
| Concurrent cancellation | One successful version change | Final status and version |
| Replica lag | Stale report becomes current after replay | Both counts and log positions |
| Interrupted copy | Resume without duplicating a committed page | Counts, ownership, range checksums |
| Shard failure | Healthy shard still serves its customers | Per-shard HTTP responses and timeouts |
| Cache outage | Correct data with bounded database pressure | Cache errors, pool waits and p95 |
| Rebalancing | No lost writes during owner change | Routing epoch and reconciliation report |
| Accidental delete | Recovery meets measured RPO and RTO | Restore log and business checks |

**Release blockers** · The sample intentionally omits authentication, tenant authorization, secret management, production TLS verification, automatic failover, durable idempotency records, continuous change capture and a hardened network boundary. Its generic database error handler maps database failures to 503 for demonstration. A production service must distinguish transient and permanent failures and enforce a bounded retry policy.

**Retain the simplest architecture that meets your measured goals.** The one-million-row query already benefits from an index. The sharding exercises teach failure modes and data ownership. They do not prove this workload needs multiple writers.


## Optional ShardingSphere

### Should you adopt it?

| Question | Manual Java router | ShardingSphere-JDBC |
|---|---|---|
| Where does routing live? | `OrderRouter.forCustomer` | YAML rules interpreted by the JDBC driver |
| What does the application see? | Two physical connection pools | One logical JDBC connection interface |
| Customer lookup | Choose a pool explicitly | Driver extracts the equality predicate |
| Query without customer ID | Developer must choose how to handle it | Can route to several shards and merge supported results |
| Who moves existing data? | Our copy tool | Still needs a migration plan |

**Recommendation** · Keep the manual router for this first lab. Try the driver next on the same two populated shards. The driver becomes useful when repeated routing code and multi-shard queries justify the additional dependency and SQL compatibility tests.

### Optional extension · Replace the router

This is a separate configuration exercise based on the 5.5.2 driver documentation. The verified lab above uses manual routing. Make a copy of the original `pom.xml` and `OrderRouter.java` before trying the extension. Keep both shards running. The adapter exposes no per-pool metrics. Limit this exercise to the two read endpoints. The write and migration paths have not been validated with this driver.

**1. Add this dependency** inside the existing `dependencies` element.

```xml
<dependency>
    <groupId>org.apache.shardingsphere</groupId>
    <artifactId>shardingsphere-jdbc</artifactId>
    <version>5.5.2</version>
</dependency>
```

**2. Create `src/main/resources/sharding.yaml`**. These passwords are local samples. Each physical server has one table named `orders`. Only the database is sharded.

```yaml
dataSources:
  ds_0:
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource
    driverClassName: com.mysql.cj.jdbc.Driver
    jdbcUrl: jdbc:mysql://shard0:3306/order_lab
    username: learner
    password: Learn42
  ds_1:
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource
    driverClassName: com.mysql.cj.jdbc.Driver
    jdbcUrl: jdbc:mysql://shard1:3306/order_lab
    username: learner
    password: Learn42

rules:
  - !SHARDING
    tables:
      orders:
        actualDataNodes: 'ds_$->{0..1}.orders'
        databaseStrategy:
          standard:
            shardingColumn: customer_id
            shardingAlgorithmName: by_customer
    shardingAlgorithms:
      by_customer:
        type: INLINE
        props:
          algorithm-expression: 'ds_$->{customer_id % 2}'

props:
  sql-show: true
```

**3. Replace `OrderRouter.java`** with this adapter. The existing controller keeps its SQL including the customer predicate. That bound SQL parameter now decides the route. The adapter returns the same logical template for both customers.

```java
package demo;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.stereotype.Component;

@Component
class OrderRouter {
    private final JdbcTemplate db;

    OrderRouter() {
        DriverManagerDataSource ds = new DriverManagerDataSource();
        ds.setDriverClassName("org.apache.shardingsphere.driver.ShardingSphereDriver");
        ds.setUrl("jdbc:shardingsphere:classpath:sharding.yaml");
        db = new JdbcTemplate(ds);
    }

    String metrics() { return ""; }

    JdbcTemplate forCustomer(int id) {
        return db;
    }
}
```

**4. Rebuild only the API and inspect routing.**

```cmd
docker compose up -d --build --force-recreate api
docker compose logs api
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
curl.exe -sS http://127.0.0.1:8080/customers/43/orders
docker compose logs api
```

Wait for startup before running cURL. Check the actual SQL logs for `ds_0` on 42 and `ds_1` on 43, then compare the bodies with section 8. Disable SQL logging outside this exercise. Test driver compatibility with your dependency versions, packaged JAR, SQL dialect and transaction boundaries before adopting it.

**Important** · This adapter always uses the shards. It ignores `MODE`. To return to the manual version, restore both files, remove `sharding.yaml` and rebuild the API.

## Reset and rollback

**Do not switch blindly to the old source.** The new order created in section 9 lives only on shard0. Before a production rollback, stop new writes, reconcile shard changes back to the source, verify the final watermark and only then return ownership. For a clean practice rerun, use the reset below.

| Problem | Recovery |
|---|---|
| Replica stays empty | Inspect `Last_IO_Error` and `Last_SQL_Error`. Verify the source hostname, file and position |
| Replica started after rows existed | Restore a consistent snapshot with its matching binlog coordinates. Starting at the current position misses history |
| Copy stopped halfway | Keep the source authoritative. Clear only the disposable target tables after verifying their identity, then copy both again |
| Index already exists | Inspect `SHOW INDEX FROM orders;` before repeating the DDL |
| API mode resets in a new CMD window | Run `set MODE=sharded` again before recreating the manual API |

**Pause** · `docker compose stop` keeps the containers and their data. Resume with `docker compose start`. The lab uses the MySQL image’s anonymous data volumes, so avoid removing containers when you want to resume.

**Start over** · Only in the dedicated lab folder, `docker compose --profile tools down -v` removes these containers and their attached anonymous volumes. This discards the lab data.

## Source files

The following thirteen files form one project. Use the same names and paths. In Windows CMD create the Java folder with `mkdir src\main\java\demo`. Place all other files beside `pom.xml`. The two optional ShardingSphere changes above are excluded from this baseline.

### 1 · `schema.sql`

```sql
USE order_lab;

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id INT NOT NULL,
    status VARCHAR(12) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    created_at DATETIME NOT NULL,
    version INT NOT NULL DEFAULT 0
);
```

### 2 · `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.3</version>
        <relativePath/>
    </parent>
    <groupId>demo</groupId>
    <artifactId>orders</artifactId>
    <version>1.0</version>
    <properties><java.version>21</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>redis.clients</groupId>
            <artifactId>jedis</artifactId>
            <version>5.1.2</version>
        </dependency>
    </dependencies>
    <build><plugins><plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin></plugins></build>
</project>
```

### 3 · `src/main/java/demo/OrderTool.java`

```java
package demo;

import java.math.BigDecimal;
import java.sql.*;
import java.time.LocalDateTime;

class OrderTool {
    static final String INSERT =
        "INSERT INTO orders (id,customer_id,status,amount,created_at,version) VALUES (?,?,?,?,?,?)";

    static Connection open(String name) throws SQLException {
        return DriverManager.getConnection(System.getenv(name),
                "learner", System.getenv("DB_PASSWORD"));
    }

    static void run(String[] args) throws SQLException {
        try (Connection source = open("SOURCE")) {
            if ("grow".equals(args[0])) {
                grow(source, Integer.parseInt(args[1]));
            } else if ("copy".equals(args[0])) {
                copy(source, "SHARD0", 0);
                copy(source, "SHARD1", 1);
            } else {
                throw new IllegalArgumentException("Use grow or copy");
            }
        }
    }

    static int count(Connection db) throws SQLException {
        try (Statement s = db.createStatement();
             ResultSet rs = s.executeQuery("SELECT COUNT(*) FROM orders")) {
            rs.next();
            return rs.getInt(1);
        }
    }

    static void grow(Connection db, int target) throws SQLException {
        int current = count(db);
        if (target < current || target > 1000000) {
            throw new IllegalArgumentException("Invalid target");
        }
        String[] states = {"PAID", "PENDING", "CANCELLED"};
        LocalDateTime start = LocalDateTime.of(2026, 1, 1, 0, 0);
        try (PreparedStatement p = db.prepareStatement(INSERT)) {
            for (int id = current + 1; id <= target; id++) {
                p.setInt(1, id);
                p.setInt(2, 1 + (id - 1) % 100);
                p.setString(3, states[((id - 1) / 100) % 3]);
                p.setBigDecimal(4, BigDecimal.valueOf(1000 + id % 10000, 2));
                p.setObject(5, start.plusMinutes(id));
                p.setInt(6, 0);
                p.addBatch();
                if (id % 1000 == 0 || id == target) p.executeBatch();
            }
        }
        System.out.println("SOURCE rows = " + count(db));
    }

    // Resume only from a contiguous, ordered copy of a frozen source.
    static void copy(Connection source, String name, int parity) throws SQLException {
        String sql = "SELECT * FROM orders WHERE id > ? AND MOD(customer_id,2)=? ORDER BY id LIMIT 2000";
        try (Connection target = open(name);
             PreparedStatement read = source.prepareStatement(sql);
             PreparedStatement write = target.prepareStatement(INSERT)) {
            long cursor;
            try (Statement s = target.createStatement();
                 ResultSet rs = s.executeQuery("SELECT MAX(id) FROM orders")) {
                rs.next();
                cursor = rs.getLong(1);
            }
            target.setAutoCommit(false);
            while (true) {
                read.setLong(1, cursor);
                read.setInt(2, parity);
                int rows = 0;
                try (ResultSet rs = read.executeQuery()) {
                    while (rs.next()) {
                        cursor = rs.getLong("id");
                        write.setLong(1, cursor);
                        write.setInt(2, rs.getInt("customer_id"));
                        write.setString(3, rs.getString("status"));
                        write.setBigDecimal(4, rs.getBigDecimal("amount"));
                        write.setObject(5, rs.getObject("created_at", LocalDateTime.class));
                        write.setInt(6, rs.getInt("version"));
                        write.addBatch();
                        rows++;
                    }
                }
                if (rows == 0) break;
                write.executeBatch();
                target.commit();
                if ("yes".equals(System.getenv("PAUSE_COPY"))) {
                    throw new IllegalStateException("Lab stop after one committed page");
                }
            }
            System.out.println(name + " rows = " + count(target));
        }
    }
}
```

### 4 · `src/main/java/demo/OrderRouter.java`

```java
package demo;

import com.zaxxer.hikari.HikariDataSource;
import jakarta.annotation.PreDestroy;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;

@Component
class OrderRouter {
    private final boolean sharded = "sharded".equals(System.getenv("MODE"));
    private final HikariDataSource first;
    private final HikariDataSource second;

    OrderRouter() {
        first = pool(sharded ? "SHARD0" : "SOURCE");
        second = sharded ? pool("SHARD1") : null;
    }

    private HikariDataSource pool(String name) {
        HikariDataSource pool = new HikariDataSource();
        pool.setJdbcUrl(System.getenv(name));
        pool.setUsername("learner");
        pool.setPassword(System.getenv("DB_PASSWORD"));
        pool.setMaximumPoolSize(4);
        pool.setConnectionTimeout(1500);
        pool.setInitializationFailTimeout(-1);
        pool.addDataSourceProperty("connectTimeout", "1500");
        pool.addDataSourceProperty("socketTimeout", "3000");
        return pool;
    }

    JdbcTemplate forCustomer(int id) {
        if (sharded && id % 2 != 0) return new JdbcTemplate(second);
        return new JdbcTemplate(first);
    }

    String metrics() {
        return stats(first, "first") + stats(second, "second");
    }

    private String stats(HikariDataSource ds, String pool) {
        if (ds == null || ds.getHikariPoolMXBean() == null) return "";
        var bean = ds.getHikariPoolMXBean();
        String label = "{pool=\"" + pool + "\"} ";
        return "orders_active" + label + bean.getActiveConnections() +
            "\norders_waiting" + label + bean.getThreadsAwaitingConnection() + "\n";
    }

    @PreDestroy
    void close() {
        first.close();
        if (second != null) second.close();
    }
}
```

### 5 · `src/main/java/demo/OrdersApp.java`

```java
package demo;

import java.util.List;
import java.util.Map;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication(exclude = org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration.class)
public class OrdersApp {
    public static void main(String[] args) throws Exception {
        if (args.length > 0 && !args[0].startsWith("--")) {
            OrderTool.run(args);
            return;
        }
        SpringApplication.run(OrdersApp.class, args);
    }
}

@RestController
class OrdersController {
    private final OrderRouter router;

    OrdersController(OrderRouter router) {
        this.router = router;
    }

    @GetMapping("/customers/{id}/orders")
    public List<Map<String,Object>> recent(@PathVariable("id") int id) {
        JdbcTemplate db = router.forCustomer(id);
        return db.queryForList("""
            SELECT id, amount, status FROM orders
            WHERE customer_id = ? AND status = 'PAID'
            ORDER BY created_at DESC, id DESC
            LIMIT 3
            """, id);
    }
}
```

### 6 · `src/main/java/demo/OrderApi.java`

```java
package demo;

import java.util.concurrent.atomic.LongAdder;
import jakarta.annotation.PreDestroy;
import org.springframework.dao.DataAccessException;
import org.springframework.dao.DuplicateKeyException;
import org.springframework.http.ResponseEntity;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.*;
import redis.clients.jedis.JedisPooled;
import redis.clients.jedis.exceptions.JedisException;

@RestController
class OrderApi {
    private final OrderRouter router;
    private final JedisPooled cache = new JedisPooled(
            System.getenv().getOrDefault("CACHE_HOST", "localhost"), 6379);
    private final LongAdder hits = new LongAdder();
    private final LongAdder misses = new LongAdder();
    private final LongAdder failures = new LongAdder();

    OrderApi(OrderRouter router) {
        this.router = router;
    }

    private String key(int customer, long id) {
        return "orders:" + System.getenv("MODE") + ":" + customer + ":" + id;
    }

    @PostMapping("/order/{customer}/{id}")
    public ResponseEntity<String> create(@PathVariable("customer") int customer,
            @PathVariable("id") long id, @RequestParam("cents") int cents) {
        if (customer < 1 || customer > 100 || id <= 1000000 ||
                1 + (id - 1) % 100 != customer || cents < 1) {
            return ResponseEntity.badRequest().body("Invalid input");
        }
        JdbcTemplate db = router.forCustomer(customer);
        try {
            db.update("INSERT INTO orders (id,customer_id,status,amount,created_at) " +
                      "VALUES (?,?,'PAID',?,UTC_TIMESTAMP())",
                      id, customer, java.math.BigDecimal.valueOf(cents, 2));
            return ResponseEntity.status(201).body("Created");
        } catch (DuplicateKeyException duplicate) {
            Integer same = db.queryForObject("SELECT COUNT(*) FROM orders " +
                "WHERE id=? AND customer_id=? AND amount=?", Integer.class,
                id, customer, java.math.BigDecimal.valueOf(cents, 2));
            if (same == 1) return ResponseEntity.ok("Replay");
            return ResponseEntity.status(409).body("Different payload");
        }
    }

    @GetMapping("/order/{customer}/{id}")
    public ResponseEntity<String> status(@PathVariable("customer") int customer,
            @PathVariable("id") long id, @RequestParam(value="fresh", defaultValue="false") boolean fresh) {
        String key = key(customer, id);
        if (!fresh) {
            try {
                String value = cache.get(key);
                if (value != null) {
                    hits.increment();
                    return ResponseEntity.ok().header("X-Cache","HIT").body(value);
                }
            } catch (JedisException unavailable) {
                failures.increment();
            }
            misses.increment();
        }
        var rows = router.forCustomer(customer).queryForList(
            "SELECT status FROM orders WHERE customer_id=? AND id=?", String.class, customer, id);
        if (rows.isEmpty()) return ResponseEntity.notFound().build();
        if (!fresh) {
            try {
                cache.setex(key, 30, rows.get(0));
            } catch (JedisException unavailable) {
                failures.increment();
            }
        }
        return ResponseEntity.ok().header("X-Cache", fresh ? "BYPASS" : "MISS").body(rows.get(0));
    }

    @PostMapping("/order/{customer}/{id}/cancel")
    public ResponseEntity<String> cancel(@PathVariable("customer") int customer,
            @PathVariable("id") long id, @RequestParam("version") int version) {
        int changed = router.forCustomer(customer).update(
            "UPDATE orders SET status='CANCELLED',version=version+1 " +
            "WHERE customer_id=? AND id=? AND version=? AND status='PAID'",
            customer, id, version);
        if (changed == 0) return ResponseEntity.status(409).body("Refresh order");
        try {
            cache.del(key(customer,id));
        } catch (JedisException unavailable) {
            failures.increment();
        }
        return ResponseEntity.ok("Cancelled");
    }

    @GetMapping(value="/metrics", produces="text/plain;version=0.0.4")
    public String metrics() {
        return "orders_cache_hits_total " + hits.sum() +
            "\norders_cache_misses_total " + misses.sum() +
            "\norders_cache_errors_total " + failures.sum() + "\n" + router.metrics();
    }

    @PreDestroy
    void close() { cache.close(); }
}

@RestControllerAdvice
class DatabaseErrors {
    @ExceptionHandler(DataAccessException.class)
    ResponseEntity<String> databaseError() {
        return ResponseEntity.status(503).body("Database request failed");
    }
}
```

### 7 · `src/main/java/demo/Extra.java`

```java
package demo;

import com.zaxxer.hikari.HikariDataSource;
import jakarta.annotation.PreDestroy;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.web.bind.annotation.*;

@RestController
class Extra {
    private final HikariDataSource replica = new HikariDataSource();

    Extra() {
        replica.setJdbcUrl(System.getenv("REPLICA"));
        replica.setUsername("learner");
        replica.setPassword(System.getenv("DB_PASSWORD"));
        replica.setReadOnly(true);
        replica.setMaximumPoolSize(2);
        replica.setConnectionTimeout(1500);
        replica.setInitializationFailTimeout(-1);
    }

    @GetMapping("/reports/legacy-count")
    long report() {
        return new JdbcTemplate(replica).queryForObject("SELECT COUNT(*) FROM orders", Long.class);
    }

    @PreDestroy
    void close() { replica.close(); }
}
```

### 8 · `Dockerfile`

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /work
COPY pom.xml .
COPY src ./src
RUN mvn -B clean package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /work/target/orders-1.0.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 9 · `compose.yaml`

```yaml
x-mysql: &mysql
  image: mysql:8.4
  environment:
    MYSQL_ROOT_PASSWORD: RootLab42
    MYSQL_DATABASE: order_lab
    MYSQL_USER: learner
    MYSQL_PASSWORD: Learn42
  volumes:
    - ./schema.sql:/docker-entrypoint-initdb.d/01-orders.sql:ro
  healthcheck:
    test: ["CMD", "mysql", "--protocol=TCP", "-h127.0.0.1", "-ulearner", "-pLearn42", "order_lab", "-e", "SELECT id FROM orders LIMIT 1"]
    interval: 5s
    timeout: 4s
    retries: 40

services:
  source:
    <<: *mysql
    command: ["--server-id=1", "--log-bin=binlog"]
  replica:
    <<: *mysql
    command: ["--server-id=2", "--relay-log=relay"]
  shard0:
    <<: *mysql
    command: ["--server-id=3"]
  shard1:
    <<: *mysql
    command: ["--server-id=4"]
  api:
    build: .
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      SOURCE: jdbc:mysql://source:3306/order_lab?rewriteBatchedStatements=true
      REPLICA: jdbc:mysql://replica:3306/order_lab
      SHARD0: jdbc:mysql://shard0:3306/order_lab?rewriteBatchedStatements=true
      SHARD1: jdbc:mysql://shard1:3306/order_lab?rewriteBatchedStatements=true
      DB_PASSWORD: Learn42
      MODE: ${MODE:-single}
      CACHE_HOST: cache
  restore:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: RootLab42
    profiles: [tools]
  cache:
    image: redis:7-alpine
  load:
    image: grafana/k6:1.6.1
    volumes:
      - ./load.js:/load.js:ro
      - ./race.js:/race.js:ro
      - ./pool.js:/pool.js:ro
    profiles: [tools]
  prometheus:
    image: prom/prometheus:v3.5.0
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
  grafana:
    image: grafana/grafana:12.1.0
    ports:
      - "127.0.0.1:3000:3000"
```

### 10 · `load.js`

```javascript
import http from 'k6/http';
import { check } from 'k6';

const hot = __ENV.HOT === 'yes';
const burst = __ENV.SPIKE === 'yes';
const base = __ENV.BASE || 'http://api:8080';
export const options = {
    stages: burst ? [
        { duration: '3s', target: 4 },
        { duration: '1s', target: 40 },
        { duration: '6s', target: 40 },
        { duration: '1s', target: 4 },
        { duration: '4s', target: 4 }
    ] : [{ duration: '2s', target: 8 }, { duration: '8s', target: 8 }],
    thresholds: {
        http_req_duration: ['p(95)<250'],
        http_req_failed: ['rate<0.01'],
        checks: ['rate==1']
    }
};
export default function () {
    const id = hot ? (__ITER % 10 === 0 ? 43 : 42) : (__ITER % 2 === 0 ? 42 : 43);
    const res = http.get(base + '/customers/' + id + '/orders', {timeout:'5s'});
    const expected = id === 42 ? 999942 : 999943;
    check(res, { 'correct newest order': r => r.status === 200 && r.json().length === 3 && r.json()[0].id === expected });
}
```

### 11 · `pool.js`

```javascript
import http from 'k6/http';
export const options = { vus: 12, duration: '12s' };
export default function () {
    http.post('http://api:8080/order/42/1000142/cancel?version=0');
}
```

### 12 · `race.js`

```javascript
import http from 'k6/http';
import { Counter } from 'k6/metrics';
const created = new Counter('created');
const replay = new Counter('replays');
export const options = {
    scenarios: { duplicate: { executor: 'per-vu-iterations', vus: 20, iterations: 1 } },
    thresholds: { created: ['count==1'], replays: ['count==19'] }
};
export default function () {
    const r = http.post('http://api:8080/order/42/1000042?cents=5000');
    created.add(r.status === 201 ? 1 : 0);
    replay.add(r.status === 200 && r.body === 'Replay' ? 1 : 0);
}
```

### 13 · `prometheus.yml`

```yaml
global:
  scrape_interval: 5s
scrape_configs:
  - job_name: orders
    metrics_path: /metrics
    static_configs:
      - targets: ["api:8080"]
```

Return to [Setup](#02-setup).

### Verification scope

| Tested with local processes | Included for your own environment |
|---|---|
| Java 21, Spring Boot 3.4.3, four MySQL 8.4 instances, Redis and k6 | Maven build, Docker Compose launch, browser dashboards |
| One million rows, replica lag, index and partition plans | Online CDC, stable-bucket rebalancing, per-shard replica setup |
| Interrupted copy at 2,000 rows, resume, counts, parity and customer reads | ShardingSphere driver integration and production fencing |
| Duplicate writes, stale cancellation, cache hit, invalidation and Redis outage | Stampede mitigation and durable invalidation |
| Shard outage, balanced, skewed and spike traffic, locked-row pool pressure | Backup restore and point-in-time recovery commands |
| Fenced source, matched positions, stopped source, promoted replica and rolled back test write | Automatic failover, routing switch and rejoin |

Recorded numbers are local observations, not availability guarantees. I ran native processes with local ports and classpath dependencies. The Compose file uses internal service names. The Maven XML, Compose configuration and monitoring YAML were checked structurally. The optional driver was not executed.


**References** · [MySQL file-position replication](https://dev.mysql.com/doc/refman/8.4/en/replication-howto.html) · [Partition pruning](https://dev.mysql.com/doc/refman/8.4/en/partitioning-pruning.html) · [ShardingSphere JDBC driver](https://shardingsphere.apache.org/document/5.5.2/en/user-manual/shardingsphere-jdbc/yaml-config/jdbc-driver/) · [Sharding rules](https://shardingsphere.apache.org/document/5.5.2/en/user-manual/shardingsphere-jdbc/yaml-config/rules/sharding/)


[MySQL failover](https://dev.mysql.com/doc/refman/8.4/en/replication-solutions-switch.html) · [Binary log recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery-binlog.html) · [Debezium MySQL](https://debezium.io/documentation/reference/stable/connectors/mysql.html) · [Prometheus](https://prometheus.io/docs/prometheus/latest/getting_started/) · [Grafana](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/)
