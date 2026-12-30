# Database scaling · A booking app from one server to two countries

| Decide | Build | Distribute | Accelerate |
|---|---|---|---|
| [01 Choose a database](#01-choose-a-database) | [03 MySQL index](#03-mysql-index) | [06 Replication models](#06-replication-models) | [09 Redis caching](#09-redis-caching) |
| [02 Scaling decisions](#02-scaling-decisions) | [04 Partitioning](#04-partitioning) | [07 Synchronization](#07-synchronization) | [10 Nearby shops](#10-nearby-shops) |
| [Lab setup](#lab-setup) | [05 Country sharding](#05-country-sharding) | [08 MongoDB oplog](#08-mongodb-oplog) | [11 Revision](#11-revision) |

**The product** · A customer finds a nearby barber, checks the price and books a time. A shop owner opens tomorrow’s calendar. The business expands from Romania to Germany.

**Start small** · Use one MySQL database with a `shop_id` on tenant-owned data. Keep each booking and its slot allocation in one transaction. Add other components when a measurement justifies them. The MongoDB lab is a separate replication exercise.

## 01 Choose a database

```mermaid
flowchart TD
    Q{"What operation dominates?"} -->|Reserve a slot| S["MySQL or PostgreSQL"]
    Q -->|Read flexible catalogs| D["Document database"]
    Q -->|Repeated nearby searches| G["Spatial index or Redis GEO"]
    Q -->|Aggregate years of visits| A["Columnar analytics store"]
    S --> T["Transactions and constraints"]
    D --> M["Read one shop document"]
    G --> N["Return nearby candidates"]
    A --> R["Scan selected columns"]
```

| Use case | First candidate | Why | Check before choosing |
|---|---|---|---|
| Booking, billing, inventory | MySQL / PostgreSQL | Multi-row transactions and constraints | Can related changes stay together? |
| Different service menus per shop | MySQL JSON or MongoDB | Flexible nested fields | Can each document stay bounded? |
| Session, cached menu, nearby shortlist | Redis | Fast key and location lookups | What happens when keys disappear? |
| Search by spelling, relevance, filters | Elasticsearch / OpenSearch | Inverted index and ranking | How stale can search results be? |
| Very high event writes by device and day | Cassandra | Partition-oriented writes and reads | Can queries specify a good partition key? |
| Revenue by country over years | ClickHouse or a warehouse | Aggregation across many rows | How often must reports refresh? |

**Decision drill** · Two users see the same open slot. A stale search result is tolerable. Two confirmed appointments for the same barber and time are not. Recheck availability on the write path. For fixed slots, a unique key on `(shop_id, barber_id, slot_start)` in an active-slot table can arbitrate the race. Variable-length appointments need overlap protection too.

## 02 Scaling decisions

| Symptom | First experiment | Measure |
|---|---|---|
| One calendar query is slow | Add a matching composite index | Actual rows read and p95 |
| Large notes travel with every row | Select fewer columns, then consider a vertical split | Bytes read and latency |
| Historical data dominates | Partition by date or archive cold rows | Partitions touched |
| Repeated identical reads | Cache popular keys | Hit rate and stale reads |
| Read-heavy reports affect bookings | Read replica | Replica lag and primary load |
| CPU or memory pressure on one node | Scale up after fixing expensive queries | Headroom and cost |
| Writes exceed one tuned machine | Split by a stable routing key | Writes and storage per shard |

```mermaid
flowchart TD
    S["One MySQL instance"] --> V["Scale up · more CPU, RAM or IOPS"]
    S --> P["Partition · organize data locally"]
    S --> R["Replicate · copy the same rows"]
    S --> H["Shard · distribute different rows"]
    R --> A["Read capacity and failover"]
    H --> B["Write and storage capacity"]
```

**Capacity exercise** · 1,000 reads/s plus 100 writes/s. If 80% of reads can use cache and 75% of those hit, Redis serves 600 reads/s. MySQL still handles 400 reads/s and 100 writes/s. Plan for 1,000 reads/s again after a cache flush.

## Lab setup

Use Windows CMD with Docker Desktop. Sections 3–5 build on each other. Section 8 runs independently. Sections 9–10 share Redis. All sample credentials are disposable. Run these commands on a private development machine.

```cmd
docker run --name mysql-ro -p 127.0.0.1:3307:3306 -e MYSQL_ROOT_PASSWORD=RootLab42 -e MYSQL_DATABASE=booking -e MYSQL_USER=learner -e MYSQL_PASSWORD=Learn42 -d mysql:8.4
docker logs mysql-ro
docker exec -it mysql-ro mysql -ulearner -p booking
```

Wait for MySQL to accept connections, then enter `Learn42`. Run SQL blocks at the `mysql>` prompt. Use `exit` to return to CMD. The examples assume fresh tables. Here **RO means Romania**, and **DE means Germany**.

## 03 MySQL index

### Step 1 · Generate 10,000 rows

Each of 1,000 shops gets one visit per day for ten days. The four digit tables generate 0000 through 9999.

```sql
CREATE TABLE visits (
    id INT PRIMARY KEY,
    shop_id INT NOT NULL,
    visit_day DATE NOT NULL,
    notes VARCHAR(120) NOT NULL
) ENGINE=InnoDB;

INSERT INTO visits
WITH RECURSIVE d(n) AS (
    SELECT 0 UNION ALL SELECT n+1 FROM d WHERE n<9
)
SELECT k+1, MOD(k,1000)+1,
       DATE_ADD('2026-01-01', INTERVAL (k DIV 1000) DAY), REPEAT('x',100)
FROM (SELECT a.n+10*b.n+100*c.n+1000*e.n AS k
      FROM d a CROSS JOIN d b CROSS JOIN d c CROSS JOIN d e) nums;

SELECT COUNT(*) AS total FROM visits;
```

### Step 2 · Inspect the original query

```sql
EXPLAIN ANALYZE SELECT * FROM visits
WHERE shop_id=42 AND visit_day >= '2026-01-08';
```

### Step 3 · Add the index and repeat

```sql
CREATE INDEX ix_shop_day ON visits(shop_id, visit_day);
ANALYZE TABLE visits;
EXPLAIN ANALYZE SELECT * FROM visits
WHERE shop_id=42 AND visit_day >= '2026-01-08';
```

| Local run | Access path | Actual rows at access step | Results |
|---|---|---:|---:|
| Before | Table scan then filter | 10,000 | 3 |
| After | Index range scan | 3 | 3 |

**Why this order?** The B-tree groups one shop’s visits together and sorts that group by day. Seek to `(42, Jan 8)` and scan through Jan 10. An index starting with the date can bring many shops into the range. Reordering the SQL conditions does not reorder the B-tree.

| Query | Fit for `(shop_id, visit_day)` |
|---|---|
| One shop, date range | Strong |
| One shop, all dates | Uses the leftmost prefix |
| All shops on one date | Check the plan. Consider a date-first index for frequent global reports |

Indexes cost storage and extra write work. `EXPLAIN ANALYZE` actually executes the query. Use it here with the lab SELECT.

## 04 Partitioning

**Same MySQL instance.** Both approaches still share its CPU, disk and failure domain. The following tables are independent copies for comparison. Later writes do not automatically synchronize them.

### Lab A · Vertical partitioning by columns

**Problem** · The calendar needs three small fields. Notes are only opened on the detail page.

```mermaid
erDiagram
    VISIT_CORE ||--o| VISIT_DETAIL : extends
    VISIT_CORE {
        int id PK
        int shop_id
        date visit_day
    }
    VISIT_DETAIL {
        int visit_id PK,FK
        varchar notes
    }
```

**Step 1** · Create two ordinary tables. The shared primary key permits at most one details row. This is a schema design technique. MySQL’s `PARTITION BY` routes rows.

```sql
CREATE TABLE visit_core (
    id INT PRIMARY KEY, shop_id INT NOT NULL, visit_day DATE NOT NULL
) ENGINE=InnoDB;
CREATE TABLE visit_detail (
    visit_id INT PRIMARY KEY, notes VARCHAR(120) NOT NULL,
    FOREIGN KEY (visit_id) REFERENCES visit_core(id)
) ENGINE=InnoDB;

START TRANSACTION;
INSERT INTO visit_core SELECT id,shop_id,visit_day FROM visits;
INSERT INTO visit_detail SELECT id,notes FROM visits;
COMMIT;

SELECT id,shop_id,visit_day FROM visit_core WHERE id=42;
SELECT c.id, LENGTH(d.notes) AS bytes_of_notes
FROM visit_core c JOIN visit_detail d ON d.visit_id=c.id
WHERE c.id=42;
```

**Step 2** · Check both reads.

| Query | Result |
|---|---|
| Calendar reads core only | 42 · shop 42 · 2026-01-01 |
| Detail joins on the shared ID | 42 · 100 bytes of notes |

**Step 3** · Decide whether the extra join pays off. Try a narrow SELECT first. Long, rarely used data can justify a split. This tiny example demonstrates the mapping only.

### Lab B · Horizontal partitioning by rows

```mermaid
flowchart TD
    T["visit_history · one logical table"] --> A["p_early · Jan 1–5"]
    T --> B["p_late · Jan 6–10"]
    T --> C["p_future · Jan 11 onward"]
    Q["Query · Jan 8"] -->|pruning| B
    style B fill:#bcead9,color:#14372b
```

**Step 1** · Create a range-partitioned table, copy the rows and inspect the `partitions` column in the two plans.

```sql
CREATE TABLE visit_history (
    id INT NOT NULL, shop_id INT NOT NULL, visit_day DATE NOT NULL,
    notes VARCHAR(120) NOT NULL,
    PRIMARY KEY (id,visit_day),
    INDEX ix_shop_day (shop_id,visit_day)
) ENGINE=InnoDB
PARTITION BY RANGE COLUMNS(visit_day) (
    PARTITION p_early VALUES LESS THAN ('2026-01-06'),
    PARTITION p_late VALUES LESS THAN ('2026-01-11'),
    PARTITION p_future VALUES LESS THAN (MAXVALUE)
);

INSERT INTO visit_history SELECT * FROM visits;
SELECT COUNT(*) FROM visit_history PARTITION (p_early);
SELECT COUNT(*) FROM visit_history PARTITION (p_late);
EXPLAIN SELECT * FROM visit_history
WHERE shop_id=42 AND visit_day='2026-01-08';
EXPLAIN SELECT * FROM visit_history WHERE shop_id=42;
```

**Step 2** · Compare the output. `LESS THAN` excludes its upper boundary. The first partition also accepts earlier dates.

| Check | Local result |
|---|---|
| Early / late rows | 5,000 / 5,000 |
| Shop 42 and Jan 8 | `p_late` only |
| Shop 42 without a date | `p_early,p_late,p_future` |

**Step 3** · Predict Jan 6. It belongs to `p_late`. Pruning skips partitions. An index finds rows inside the selected partitions.

> **MySQL 8.4 constraints** · Every unique key must contain the partitioning column. The pair `(id,visit_day)` permits the same ID on different days. Partitioned InnoDB tables do not support foreign keys. Keep the vertical split and this exercise separate.

## 05 Country sharding

### Step 1 · Pick the routing rule

```mermaid
flowchart TD
    A["Booking lookup"] --> D{"Shop home country"}
    D -->|RO| R["MySQL RO · port 3307"]
    D -->|DE| G["MySQL DE · port 3308"]
    D -->|Unknown| E["400 · reject"]
    R --> X["1 · City Cut"]
    G --> Y["1 · Berlin Cut"]
```

Both servers can own booking 1. Its public identity here is `(country,id)`. Use the shop’s stable home shard, even when the customer is traveling. In production, resolve the shard from a trusted tenant directory and authorize the shop independently.

### Step 2 · Start Germany and seed both servers

Keep Romania running. In CMD start Germany. Docker maps separate host ports to port 3306 inside each container.

```cmd
docker run --name mysql-de -p 127.0.0.1:3308:3306 -e MYSQL_ROOT_PASSWORD=RootLab42 -e MYSQL_DATABASE=booking -e MYSQL_USER=learner -e MYSQL_PASSWORD=Learn42 -d mysql:8.4
docker logs mysql-de
```

Open each client in a separate window. Enter `Learn42` in each.

| Window | Command |
|---|---|
| RO | `docker exec -it mysql-ro mysql -ulearner -p booking` |
| DE | `docker exec -it mysql-de mysql -ulearner -p booking` |

**Run this DDL once in each window.**

```sql
CREATE TABLE bookings (
    id BIGINT PRIMARY KEY,
    shop VARCHAR(60) NOT NULL,
    status VARCHAR(16) NOT NULL
) ENGINE=InnoDB;
```

| Window | Run only the matching statement |
|---|---|
| RO | `INSERT INTO bookings VALUES (1,'City Cut','BOOKED');` |
| DE | `INSERT INTO bookings VALUES (1,'Berlin Cut','BOOKED');` |

Run `SELECT * FROM bookings;` in each. Same ID, different shops. These are independent writes. No replication has been configured.

### Step 3 · Build the Spring Boot router

Use Java 21 and Maven 3.9. The demo has two connection pools and a read-only HTTP endpoint. Country selects a pool from a fixed list. The query uses a bound parameter.

```cmd
mkdir booking-router
cd booking-router
mkdir src\main\java\demo
```

**Create `pom.xml`**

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
    <artifactId>booking-router</artifactId>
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
    </dependencies>
    <build><plugins><plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin></plugins></build>
</project>
```

**Create `src/main/java/demo/Lab.java`**

```java
package demo;

import com.zaxxer.hikari.HikariDataSource;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;
import java.util.*;

@SpringBootApplication
public class Lab {
    public static void main(String[] args) {
        SpringApplication.run(Lab.class, args);
    }

    private HikariDataSource pool(int port) {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:mysql://127.0.0.1:" + port + "/booking");
        ds.setUsername("learner");
        ds.setPassword(System.getenv("LAB_PASSWORD"));
        ds.setMaximumPoolSize(4);
        return ds;
    }

    @Bean
    HikariDataSource ro() { return pool(3307); }

    @Bean
    HikariDataSource de() { return pool(3308); }
}

@RestController
class BookingController {
    private final JdbcTemplate ro;
    private final JdbcTemplate de;

    BookingController(@Qualifier("ro") HikariDataSource roPool,
                      @Qualifier("de") HikariDataSource dePool) {
        ro = new JdbcTemplate(roPool);
        de = new JdbcTemplate(dePool);
    }

    private JdbcTemplate shard(String country) {
        if ("RO".equals(country)) return ro;
        if ("DE".equals(country)) return de;
        throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Unknown country");
    }

    @GetMapping("/bookings/{country}/{id}")
    public Map<String,Object> find(@PathVariable("country") String country,
                                   @PathVariable("id") long id) {
        List<Map<String,Object>> rows = shard(country).queryForList(
            "SELECT id, shop, status FROM bookings WHERE id = ?", id);
        if (rows.isEmpty()) throw new ResponseStatusException(HttpStatus.NOT_FOUND);
        return rows.get(0);
    }
}
```

### Step 4 · Run and verify with cURL

In the project directory set the lab password for this CMD session and start Spring Boot.

```cmd
set LAB_PASSWORD=Learn42
mvn spring-boot:run -Dspring-boot.run.arguments=--server.address=127.0.0.1
```

Open another CMD window.

```cmd
curl.exe -i http://127.0.0.1:8080/bookings/RO/1
curl.exe -i http://127.0.0.1:8080/bookings/DE/1
curl.exe -i http://127.0.0.1:8080/bookings/FR/1
curl.exe -i http://127.0.0.1:8080/bookings/RO/99
```

| Request | Observed HTTP | Result |
|---|---:|---|
| RO/1 | 200 | `{"id":1,"shop":"City Cut","status":"BOOKED"}` |
| DE/1 | 200 | `{"id":1,"shop":"Berlin Cut","status":"BOOKED"}` |
| FR/1 | 400 | Unsupported country |
| RO/99 | 404 | No matching booking |

### Step 5 · Reason about failure

| Problem | Design response |
|---|---|
| RO is offline | Surface an availability error. DE has unrelated data. The demo leaves database errors to Spring’s default handler |
| RO handles 90% of traffic | Subdivide RO by a stable shop bucket and maintain a routing map |
| Global daily revenue | Aggregate per shard and combine partial totals or use a reporting store |
| One transaction touches both shards | Prefer colocating related data. Independent local commits can partially succeed |
| Need failover | Replicate each shard independently |

Two servers on the same laptop demonstrate routing. They still share the laptop’s failure domain.


## 06 Replication models

**Sharding decides where a row belongs. Replication decides which nodes hold copies of that row.** A country shard can have its own primary and replicas.

### A · Single leader (master–slave)

```mermaid
flowchart LR
    W["Booking writes"] --> P["Primary"]
    P -->|changes| S1["Replica A"]
    P -->|changes| S2["Replica B"]
    R["Reports"] --> S2
    R --> S1
```

One writer orders changes. Replicas replay them. A customer who reads immediately from a lagging replica might miss a confirmed booking. Route that confirmation to the primary or use a suitable consistency guarantee.

### B · Multiple leaders (multi-master)

```mermaid
flowchart LR
    X["Region A client"] --> A["Writer A"]
    Y["Region B client"] --> B["Writer B"]
    A -->|changes| B
    B -->|changes| A
    A -.-> C["Same slot conflict"]
    B -.-> C
```

Both writers can accept changes to the same logical dataset. In asynchronous systems two regions could each confirm the last slot. Define single ownership per resource or coordinate conflicting writes. Some systems certify transactions and abort conflicts. Last-write-wins can discard a real booking.

### C · Leaderless (masterless)

```mermaid
flowchart TD
    C["Client"] --> K["Any coordinator"]
    K --> A["Replica A"]
    K --> B["Replica B"]
    K --> D["Replica C"]
    A --> OK["Two acknowledgments"]
    B --> OK
    D -.-> L["Catch up later"]
```

Example with a fixed set of three replicas. The coordinator waits for **W = 2** write acknowledgments and reads from **R = 2** replicas. Since 2 + 2 > 3, those sets overlap. Concurrent writes still need a reconciliation rule. Quorum overlap alone does not provide serializable booking transactions.

| Model | What happens when a node fails? | Typical example |
|---|---|---|
| Single leader | Promote or elect an eligible replica | MongoDB replica set |
| Multiple leaders | Other writers may continue under the system’s quorum rules | MySQL Group Replication in multi-primary mode |
| Leaderless | Requests continue if enough replicas respond | Cassandra-style tunable consistency |

## 07 Synchronization

### Step 1 · Bootstrap and catch up

```mermaid
sequenceDiagram
    participant P as Source
    participant L as Change log
    participant R as Replica
    P->>R: Consistent snapshot and position 120
    P->>L: Record changes 121 and 122
    R->>L: Request changes after 120
    L-->>R: Send 121 and 122
    R->>R: Apply changes and save progress
    Note over P,R: New changes continue during the copy
```

Positions 120–122 are illustrative. A consistent initial copy and its matching log position prevent missing changes. If a follower falls behind the retained log, it needs an archive or a fresh initial sync.

### Step 2 · Separate the transport from the log

| Mechanism | What moves | How progress is tracked |
|---|---|---|
| Snapshot / file copy | A consistent base backup or snapshot | Backup’s recorded log position |
| PostgreSQL file shipping | Completed write-ahead log (WAL) segment files | WAL segment and log sequence number (LSN) |
| PostgreSQL streaming replication | WAL records as they become available | Received, flushed and replayed LSNs |
| MySQL binlog replication | Source binary log events copied to replica relay logs and applied | Binlog filename + position, or GTIDs |
| MongoDB replica set | Operations from a sync source’s `local.oplog.rs` | Operation time and replica progress |

**File shipping and WAL can work together.** WAL records changes before the corresponding dirty data pages must reach disk. PostgreSQL can ship WAL files or stream records. MySQL InnoDB redo supports crash recovery. Standard MySQL source-to-replica replication uses the binary log.

**MySQL inspection** · As a local administrator on `mysql-ro`, run `docker exec -it mysql-ro mysql -uroot -p booking` and enter `RootLab42`.

```sql
SHOW BINARY LOG STATUS;
SHOW BINARY LOGS;
```

Look for `File` and `Position`. A position is an offset in that file. The two country servers are still separate shards. These statements only inspect the source log.

### Step 3 · Decide when to acknowledge a write

| Policy | When the client hears success | Cost or risk |
|---|---|---|
| Asynchronous | After the local commit under its durability settings | Recent writes can be absent after failover |
| MySQL semisynchronous | Normally after a configured replica acknowledgment of receipt and logging | Apply can lag. A timeout can trigger asynchronous fallback |
| Synchronous or majority policy | When the configured number of nodes reach the required stage | More network waiting. Writes can stop without enough nodes |

**Received, durable and visible are different milestones.** A replica can have a log entry before a query on that replica sees the change. Replication also propagates accidental deletes. Keep separate backups and test restores.

## 08 MongoDB oplog

**Goal** · Create three data-bearing members, write a booking, inspect the operation log, read a secondary and elect a new primary. Use this isolated local lab only. No MongoDB ports are published to the host. The three members share one host and have no authentication.

### Step 1 · Create the network and members in CMD

```cmd
docker network create booking-net
docker run -d --name m1 --network booking-net mongo:7.0 --replSet rs0 --bind_ip_all --oplogSize 64
docker run -d --name m2 --network booking-net mongo:7.0 --replSet rs0 --bind_ip_all --oplogSize 64
docker run -d --name m3 --network booking-net mongo:7.0 --replSet rs0 --bind_ip_all --oplogSize 64
docker exec m1 mongosh --quiet --eval "db.adminCommand({ping:1})"
docker exec m2 mongosh --quiet --eval "db.adminCommand({ping:1})"
docker exec m3 mongosh --quiet --eval "db.adminCommand({ping:1})"
```

Wait for all three pings to show `ok: 1`. The small oplog is for demonstration.

### Step 2 · Initialize once

```cmd
docker exec -it m1 mongosh
```

Run inside **mongosh**. Hosts resolve through the Docker network.

```javascript
rs.initiate({
    _id: "rs0",
    members: [
        { _id: 0, host: "m1:27017" },
        { _id: 1, host: "m2:27017" },
        { _id: 2, host: "m3:27017" }
    ]
})
```

After the election, repeat this status check until one member is primary and two are secondary.

```javascript
rs.status().members.map(m => [m.name, m.stateStr])
db.hello().primary
```

Type `exit`. From CMD, connect with the replica set name so the driver discovers the primary. Do not assume m1 won.

```cmd
docker exec -it m1 mongosh "mongodb://m1:27017,m2:27017,m3:27017/lab?replicaSet=rs0"
```

### Step 3 · Insert, then update

```javascript
db.events.insertOne(
    { _id: 101, shop: 42, state: "HELD" },
    { writeConcern: { w: "majority", wtimeout: 5000 } }
)
db.events.updateOne(
    { _id: 101 },
    { $set: { state: "BOOKED" } },
    { writeConcern: { w: "majority", wtimeout: 5000 } }
)
db.events.findOne({ _id: 101 })
```

Expect one matched and modified document. On a rerun, use a fresh ID or inspect the existing record. Majority acknowledgment does not require every secondary to have applied the write.

### Step 4 · Read the oplog

```javascript
const oplog = db.getSiblingDB("local").getCollection("oplog.rs")
const filter = { ns: "lab.events", op: { $in: ["i","u"] } }
const fields = { ts: 1, op: 1, ns: 1, o: 1, o2: 1 }
oplog.find(filter, fields).sort({ $natural: -1 }).limit(2).toArray()
```

Paste the chained expression together. Most recent appears first.

| Local observation | Operation | What to inspect |
|---|---|---|
| Newest | `u` | `o2._id` identifies 101. The change in `o` set state to BOOKED |
| Previous | `i` | `o` contains the inserted document in HELD state |

`ts` orders operations. `ns` identifies database and collection. The exact update representation can vary. The oplog is a capped internal collection. Read it for diagnosis and use change streams for application subscriptions.

### Step 5 · Verify a secondary

From CMD choose a member currently listed as SECONDARY. Substitute its name for `m2` if necessary.

```cmd
docker exec -it m2 mongosh "mongodb://m2:27017/lab?directConnection=true&readPreference=secondary"
```

```javascript
db.hello().secondary
db.events.findOne({ _id: 101 })
```

Expected after catch-up · `true` and `{ _id: 101, shop: 42, state: 'BOOKED' }`. Repeat the oplog inspection there. In the local run, **all three members** showed BOOKED and both operations.

### Step 6 · Controlled failover

Only on this disposable set. Return to the replica-set connection from step 2. Record the current primary, then request a 30-second step-down.

```javascript
db.hello().primary
rs.stepDown(30)
```

A temporary disconnect is possible. Reconnect with the three-host URI, wait for the election and run these checks.

```javascript
db.hello().primary
db.events.findOne({ _id: 101 })
```

**Local result** · Member 3 stepped down. Member 1 became primary and returned booking 101 in state BOOKED. Your election winner can differ.

| Symptom | Check |
|---|---|
| No primary | Confirm a majority is reachable and the three hostnames resolve |
| Read fails on secondary | Check its current role and read preference |
| Follower cannot catch up | Inspect `rs.printReplicationInfo()` and the lag. A missing log range can require initial sync |


## 09 Redis caching

**Use case** · Cache a shop’s public display name. MySQL remains authoritative. Never confirm a booking solely from a cached availability result.

### Step 1 · Create the source record

In the Romania MySQL client run the following.

```sql
CREATE TABLE shops (id BIGINT PRIMARY KEY, name VARCHAR(60) NOT NULL);
INSERT INTO shops VALUES (42,'City Cut');
SELECT name FROM shops WHERE id=42;
```

In another CMD window start the cache. Use this same Redis session for the location exercise.

```cmd
docker run --name booking-cache -d redis:7-alpine
docker exec -it booking-cache redis-cli
```

### Step 2 · Lazy loading or cache-aside

```mermaid
sequenceDiagram
    participant App
    participant Redis
    participant MySQL
    App->>Redis: GET shop name
    alt Cache hit
        Redis-->>App: City Cut
    else Cache miss
        Redis-->>App: nil
        App->>MySQL: Read shop 42
        MySQL-->>App: City Cut
        App->>Redis: SET with 60 second expiry
    end
```

Run the Redis commands in order. At the miss, run the SELECT from step 1 in the MySQL window. You are acting as the application.

```redis
DEL shop:RO:42:name
GET shop:RO:42:name
SET shop:RO:42:name "City Cut" EX 60
GET shop:RO:42:name
TTL shop:RO:42:name
```

| Checkpoint | Result | Database reads for this request |
|---|---|---:|
| First GET | nil → load MySQL | 1 |
| Second GET within 60 s | City Cut | 0 |
| First GET after expiry | nil → reload | 1 |

### Step 3 · Eager loading or prewarming

Populate likely hot keys **before** the next reader arrives. Simulate a morning warm-up. Clear the lab key, read shop 42 from MySQL, then set the key before serving traffic.

```redis
DEL shop:RO:42:name
SET shop:RO:42:name "City Cut" EX 60
GET shop:RO:42:name
```

| Strategy | Who fills the cache? | Risk |
|---|---|---|
| Lazy | First reader after a miss | Many simultaneous misses can overload MySQL |
| Eager | Startup job or scheduled refresh | Unused keys and excess refresh traffic |
| Write-through | Write path updates cache as part of the write workflow | Coordinating partial failures |

Eager loading describes **when reads are prepared**. Write-through describes **how writes update the cache**. A system can combine them.

### Step 4 · See a stale value and repair it

Before expiry, change the name in MySQL with autocommit enabled.

```sql
UPDATE shops SET name='City Studio' WHERE id=42;
SELECT name FROM shops WHERE id=42;
```

In Redis, check the old value, invalidate after the database commit, then refill from the new SELECT result.

```redis
GET shop:RO:42:name
DEL shop:RO:42:name
GET shop:RO:42:name
SET shop:RO:42:name "City Studio" EX 60
GET shop:RO:42:name
```

Expected progression · **City Cut → nil → City Studio**. If the TTL already elapsed, the first GET also returns nil.

| Production issue | Mitigation |
|---|---|
| Many misses for the same key | Let one request refill while others wait briefly |
| Thousands of keys expire together | Randomize expiry slightly |
| Commit succeeds but invalidation fails | Retry invalidation using a durable event or outbox |
| Older read refills after a newer write | Use version-aware cache updates for sensitive values |
| Redis unavailable | Limit fallback concurrency and protect MySQL |

## 10 Nearby shops

**Question** · Which shops are within 2 km of a customer in Bucharest? Coordinates are illustrative. Redis takes **longitude first, latitude second**.

```mermaid
flowchart TD
    C["Customer · 26.1025, 44.4268"] --> G["GEOSEARCH within 2 km"]
    G --> A["RO:42 · about 0 km"]
    G --> B["RO:43 · about 0.79 km"]
    G -.-> X["RO:44 · outside radius"]
    A --> D["Check live slots in MySQL"]
    B --> D
    style X fill:#ffddce,color:#582516
```

### Step 1 · Index locations

```redis
GEOADD shops:RO 26.1025 44.4268 RO:42 26.1125 44.4268 RO:43 26.2025 44.4268 RO:44
```

A fresh key returns 3. Using the same member again changes its coordinates.

### Step 2 · Search nearest first

```redis
GEOSEARCH shops:RO FROMLONLAT 26.1025 44.4268 BYRADIUS 2 km ASC WITHDIST
```

| Observed member | Distance in km | Decision |
|---|---:|---|
| RO:42 | 0.0001 | Include |
| RO:43 | 0.7942 | Include |
| RO:44 | Outside the radius | Absent from result |

Coordinates are encoded with finite precision. A shop at the query point can have a tiny nonzero distance. This is geographic distance, not road travel time.

### Step 3 · Measure, remove and repeat

```redis
GEODIST shops:RO RO:42 RO:43 km
ZREM shops:RO RO:43
GEOSEARCH shops:RO FROMLONLAT 26.1025 44.4268 BYRADIUS 2 km ASC WITHDIST
```

The local distance was **0.7943 km**. Removal returned **1**. The repeated search should now return only `RO:42`. Redis GEO uses a sorted set, so `ZREM` removes a member.

**Design exercise** · A customer near a border may have a closer shop in another country. A single country key misses it. Search neighboring areas and merge by distance, or build a regional location index. Check final slot availability on the shop’s home shard.

## 11 Revision

| If you remember one question | Use it to decide |
|---|---|
| Am I reading too many rows? | Index and inspect the actual plan |
| Am I reading unnecessary fields? | Projection or vertical split |
| Can a date filter eliminate whole groups of rows? | Horizontal partitioning |
| Does each server hold different rows? | Sharding |
| Do several servers hold copies of the same rows? | Replication |
| Can stale data change a booking decision? | Revalidate on the authoritative write path |
| Can I rebuild this data after losing Redis? | Keep the source of truth durable |

### Cleanup

Exit interactive clients and stop Spring Boot with Ctrl+C. To pause the lab, use `docker stop mysql-ro mysql-de m1 m2 m3 booking-cache`. Use `docker start` with the same names to resume. Do not initialize the replica set again.

**Only to discard this lab and its anonymous volumes**, run the following in CMD.

```cmd
docker rm -f -v mysql-ro mysql-de m1 m2 m3 booking-cache
docker network rm booking-net
```

### Verification and further reading

| Checked locally | Scope |
|---|---|
| MySQL 8.4.13 | 10,000 rows, before and after plans, vertical join, partition counts and pruning |
| Java 21 and Spring Boot 3.4.3 | Two independent MySQL processes and four cURL checks |
| MongoDB 7.0.50 | Three local members, majority write, oplog contents, secondary reads and step-down |
| Redis 6.2.14 | GET, SET, expiry configuration, deletion, GEOADD, GEOSEARCH, GEODIST and ZREM |

The local tests used native processes, a MongoDB driver and locally available Java dependencies. Docker, Maven and interactive shell instructions reproduce the setup. The guide uses Redis 7 in Docker. PostgreSQL WAL, MySQL replication, multi-primary and leaderless designs are conceptual comparisons.

- MySQL · [Partitioning restrictions](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations.html) · [Unique keys](https://dev.mysql.com/doc/refman/8.4/en/partitioning-limitations-partitioning-keys-unique-keys.html) · [Binary log replication](https://dev.mysql.com/doc/refman/8.4/en/replication-howto.html)
- PostgreSQL · [File shipping and streaming replication](https://www.postgresql.org/docs/current/warm-standby.html)
- MongoDB · [Replica set lab](https://www.mongodb.com/docs/manual/tutorial/deploy-replica-set-for-testing/) · [Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
- Redis · [GEOSEARCH](https://redis.io/docs/latest/commands/geosearch/) · [GEOADD](https://redis.io/docs/latest/commands/geoadd/)

