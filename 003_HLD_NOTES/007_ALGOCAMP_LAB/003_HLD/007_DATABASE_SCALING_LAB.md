# Scaling one MySQL table with Spring Boot

**Build a customer order history API.** Start with an empty table. Grow to one million orders, measure the query and see what breaks when data moves across servers.

| Build | Scale | Operate |
|---|---|---|
| [01 Design](#01-design) | [05 Partition](#05-partition) | [09 Concurrent orders](#09-concurrent-orders) |
| [02 First API](#02-setup) · [Tests](#integration-tests) | [06 Replication](#06-replication) | [10 Redis](#10-redis-failure) |
| [03 Growth](#03-growth) | [07 Shard](#07-shard) | [11 Load](#load-test) · [Stress](#stress-test) · [Spike](#spike-test) |
| [04 Index](#04-index) | [08 Verify](#08-verify) | [12 Migration](#12-migration-and-rebalancing) · [CDC lab](#cdc-lab) · [13 Recovery](#13-failover-and-recovery) · [14 Readiness](#14-readiness-checklist) |

[Optional ShardingSphere](#optional-shardingsphere) · [Reset](#reset-and-rollback) · [Interview recap](#interview-recap) · [Verification](#verification)

**Start here** · Follow sections 1–11 in order. Open each file when you reach it. Run the check before continuing. Sections 12–14 cover operational decisions and recovery.

**Choose your next change from the evidence.** The lab tries each technique so you can compare them. In a real service, stop when your measured goals are met.

| Problem | Measure first | Experiment | Cost to watch |
|---|---|---|---|
| History gets slower | Rows examined and p95 | Composite index | Extra work on writes |
| Range queries scan old data | Partitions touched | Partition by ID | Rebuild and skew |
| Reports compete with checkout | Writer load and read freshness | Read replica | Stale reads |
| One writer is saturated | Writes and wait time by customer | Shard by customer | Migration and recovery |
| Repeated status lookups | Cache hits and database requests | Redis | Stale results and fallback load |

> Fresh local lab only. Use a new folder for this Flyway edition. Keep the existing lab intact. Never run failure drills on live data.

## 01 Design

**One question throughout** · Customer 42 opens My Orders. Can we return their three newest paid orders as the business grows from 1,000 to 1,000,000 orders?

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

| Compare | Before | After | Evidence |
|---|---|---|---|
| Index | Full scan | Three matching entries | Actual plan |
| Partition | Three partitions | One with an ID filter | Different query semantics |
| Replica | Source handles report | Replica handles report | Paused replay shows lag |
| Shard | One million rows on one writer | 500K per shard | Counts, parity and IDs |
| Redis | First read misses | Repeat hits | X-Cache and database state |

**When to stop scaling** · If the indexed query meets your latency target and the server has capacity, keep one writer. Each later lab explores a different bottleneck.

## 02 Setup

Install Docker Desktop with Compose v2. Docker builds the Java 21 project with Maven. Start with a new directory.

```cmd
mkdir orders-flyway-lab
cd orders-flyway-lab
mkdir src\main\java\demo
mkdir src\main\resources
mkdir src\main\resources\db\migration
mkdir src\test\java\demo
set MODE=single
```

### Start one database

Use Docker Desktop with Linux containers. For the integration tests, also install JDK 21 and Maven 3.9 on the host. Window A runs CMD commands. Open windows B and C for SQL when requested.

<details>
<summary>Create · compose.yaml</summary>

```yaml
x-mysql: &mysql
  image: mysql:8.4
  environment:
    MYSQL_ROOT_PASSWORD: RootLab42
    MYSQL_DATABASE: order_lab
    MYSQL_USER: learner
    MYSQL_PASSWORD: Learn42
  healthcheck:
    test: ["CMD", "mysql", "--protocol=TCP", "-h127.0.0.1", "-ulearner", "-pLearn42", "order_lab", "-e", "SELECT 1"]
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

</details>

Compose lists later services so you can start them individually. Start only MySQL now.

```cmd
docker compose config --quiet
docker compose up -d --wait source
docker compose exec source mysql -ulearner -pLearn42 order_lab -e "SELECT 1"
```

**Check** · MySQL returns 1. The schema is still empty.

### Create the first migration

Save the SQL as `src/main/resources/db/migration/V1__create_orders.sql`. The two underscores matter. Flyway keeps its own history table alongside the single business table.

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id INT NOT NULL,
    status VARCHAR(12) NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    created_at DATETIME NOT NULL,
    version INT NOT NULL DEFAULT 0
);
```

```mermaid
flowchart TD
    A["Migration command"] --> B{"Applied already?"}
    B -->|No| C["Run SQL and record version"]
    B -->|Yes| D["Check history"]
    C --> E["Start API and validate mapping"]
    D --> E
```

Keep applied migrations unchanged. Add each new file only when the guide introduces it. The API validates the schema on startup. A separate command migrates one named writer at a time.

### First API

| Layer | Job |
|---|---|
| Entity | Map one row to a Java class |
| Repository | Ask for the latest three paid orders |
| Controller | Send only ID, amount and status to the client |

**1. Configure the app.** Hibernate validates the schema. Lombok generates getters and constructors during compilation.

<details>
<summary>Create · pom.xml</summary>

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
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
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
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-mysql</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>mysql</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build><plugins><plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin></plugins></build>
</project>
```

</details>

<details>
<summary>Create · Dockerfile</summary>

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /work
COPY pom.xml .
COPY src ./src
RUN mvn -B -DskipTests clean package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /work/target/orders-1.0.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

</details>

<details>
<summary>Create · src/main/resources/application.properties</summary>

```properties
spring.datasource.url=${SOURCE}
spring.datasource.username=learner
spring.datasource.password=${DB_PASSWORD}
spring.datasource.hikari.maximum-pool-size=4
spring.datasource.hikari.connection-timeout=1500
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false
spring.flyway.enabled=false
```

</details>

<details>
<summary>Create · src/main/java/demo/Migrations.java</summary>

```java
package demo;

import java.util.Set;
import org.flywaydb.core.Flyway;

final class Migrations {
    static boolean run(String[] args) {
        if (args.length == 0 || !args[0].equals("migrate")) return false;
        if (args.length != 3 || !Set.of("SOURCE", "SHARD0", "SHARD1").contains(args[1])) {
            throw new IllegalArgumentException("Expected migrate DATABASE VERSION");
        }
        Flyway.configure()
            .dataSource(System.getenv(args[1]), "learner", System.getenv("DB_PASSWORD"))
            .target(args[2])
            .load().migrate();
        return true;
    }
}
```

</details>

<details>
<summary>Create · src/main/java/demo/OrdersApp.java</summary>

```java
package demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrdersApp {
    public static void main(String[] args) throws Exception {
        if (Migrations.run(args)) return;
        SpringApplication.run(OrdersApp.class, args);
    }
}
```

</details>

**2. Map the row.** The ID comes from the caller. Leave `version` null for new Java objects. Spring Data uses the nullable version to recognize a new entity. Hibernate sets the initial version on insert.

**Create** `src/main/java/demo/PurchaseOrder.java`

```java
package demo;

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;
import java.time.*;

@Entity
@Table(name = "orders")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class PurchaseOrder {
    @Id private Long id;
    @Column(name = "customer_id") private int customerId;
    private String status;
    private BigDecimal amount;
    @Column(name = "created_at") private LocalDateTime createdAt;
    @Version private Integer version;

    PurchaseOrder(long id, int customerId, BigDecimal amount) {
        this.id = id;
        this.customerId = customerId;
        this.amount = amount;
        this.status = "PAID";
        this.createdAt = LocalDateTime.now(ZoneOffset.UTC);
    }

    void cancel() {
        status = "CANCELLED";
    }
}
```

**3. Add the query.** Read the method name in parts.

| Part | SQL meaning |
|---|---|
| `findTop3` | Limit the result to three |
| `ByCustomerIdAndStatus` | Match both fields |
| `OrderByCreatedAtDescIdDesc` | Newest first, larger ID wins ties |

**Create** `src/main/java/demo/OrderRepository.java`

```java
package demo;

import java.util.*;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<PurchaseOrder, Long> {
    List<PurchaseOrder> findTop3ByCustomerIdAndStatusOrderByCreatedAtDescIdDesc(
            int customerId, String status);

    Optional<PurchaseOrder> findByIdAndCustomerId(long id, int customerId);
}
```

**4. Expose the endpoint.** The response class keeps the database version and customer ID out of the list response.

<details>
<summary>Create · src/main/java/demo/OrdersController.java</summary>

```java
package demo;

import java.math.BigDecimal;
import java.util.*;
import lombok.*;
import org.springframework.web.bind.annotation.*;

@Getter
class OrderView {
    private final Long id;
    private final BigDecimal amount;
    private final String status;

    OrderView(PurchaseOrder order) {
        id = order.getId();
        amount = order.getAmount();
        status = order.getStatus();
    }
}

@RestController
@RequiredArgsConstructor
class OrdersController {
    private final OrderRepository orders;

    @GetMapping("/customers/{id}/orders")
    public List<OrderView> recent(@PathVariable("id") int id) {
        var result = new ArrayList<OrderView>();
        for (var order : orders.findTop3ByCustomerIdAndStatusOrderByCreatedAtDescIdDesc(id, "PAID")) {
            result.add(new OrderView(order));
        }
        return result;
    }
}
```

</details>

```cmd

docker compose build api
docker compose run --rm api migrate SOURCE 1
docker compose run --rm api migrate SOURCE 1
docker compose up -d api
docker compose logs api
```

Wait for `Started OrdersApp`. Repeat the log command if needed.

**5. Check empty, insert, read and clean up.** Use CMD window A.

```cmd
curl.exe -i http://127.0.0.1:8080/customers/42/orders
docker compose exec source mysql -ulearner -pLearn42 order_lab -e "INSERT INTO orders VALUES (42,42,'PAID',10.42,'2026-01-01 00:42:00',0)"
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
curl.exe -sS http://127.0.0.1:8080/customers/43/orders
```

| Request | Expected body |
|---|---|
| 42 before insert | `[]` |
| 42 after insert | `[{"id":42,"amount":10.42,"status":"PAID"}]` |
| 43 after insert | `[]` |

**Check** · The second migration run should apply zero changes. Remove the single practice row before generating data.

```cmd
docker compose exec source mysql -ulearner -pLearn42 order_lab -e "DELETE FROM orders WHERE id=42 AND customer_id=42"
```

Open B in the same folder. Run `docker compose exec source mysql -uroot -p order_lab` and enter `RootLab42`.

```sql
SELECT COUNT(*) FROM orders;
SELECT version, success FROM flyway_schema_history;
```

Expect zero orders and a successful version 1. If Hibernate reports a missing table, verify the migration target and database before restarting the API.

### Integration tests

Run these tests against disposable MySQL in Docker. Spring loads the JPA repository and Flyway migrations in the test context. Each test rolls back its changes.

<details>
<summary>Create · src/test/java/demo/OrderRepositoryTest.java</summary>

```java
package demo;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.test.context.DynamicPropertyRegistry;
import org.springframework.test.context.DynamicPropertySource;
import org.testcontainers.containers.MySQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
@DataJpaTest(properties = "spring.flyway.enabled=true")
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
class OrderRepositoryTest {
    @Container
    static final MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.4");

    @DynamicPropertySource
    static void database(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", mysql::getJdbcUrl);
        r.add("spring.datasource.username", mysql::getUsername);
        r.add("spring.datasource.password", mysql::getPassword);
    }

    @Autowired OrderRepository orders;
    @Autowired JdbcTemplate db;

    @Test
    void latestThreePaidOrdersBelongToOneCustomer() {
        for (int id = 1; id <= 6; id++) {
            db.update("INSERT INTO orders (id,customer_id,status,amount,created_at) VALUES (?,?,?,?,?)",
                id, id == 6 ? 43 : 42, id == 5 ? "PENDING" : "PAID",
                BigDecimal.TEN, LocalDateTime.of(2026, 1, 1, 0, 0));
        }
        var result = orders.findTop3ByCustomerIdAndStatusOrderByCreatedAtDescIdDesc(42, "PAID");
        assertThat(result).extracting(PurchaseOrder::getId).containsExactly(4L, 3L, 2L);
    }

    @Test
    void cancellationIncrementsVersion() {
        var order = orders.saveAndFlush(new PurchaseOrder(42L, 42, BigDecimal.TEN));
        assertThat(order.getVersion()).isZero();
        order.cancel();
        orders.flush();
        assertThat(order.getVersion()).isEqualTo(1);
        assertThat(db.queryForObject("SELECT status FROM orders WHERE id=42", String.class))
            .isEqualTo("CANCELLED");
    }
}
```

</details>

Run in A on the host. The Docker image build skips test execution because Testcontainers needs access to a Docker daemon.

```cmd
mvn -Dtest=OrderRepositoryTest test
```

| Check | Expected |
|---|---|
| Same timestamp, mixed customers and states | Paid IDs 4, 3, 2 in that order |
| Cancel a managed order | Version 0 becomes 1 and status becomes CANCELLED |

**Break and recover** · Temporarily change `4L` to `1L` in the assertion. Confirm the test fails. Restore `4L` and rerun. Repeat both tests after V2 and V3.

<details>
<summary>Interview · Why use Flyway and Hibernate validation together?</summary>

Flyway records and applies schema changes. Hibernate checks whether the mappings fit the resulting schema. Neither guarantees a fast execution plan.

</details>

## 03 Growth

**Add a command-line loader.** The HTTP API uses JPA. The offline tool uses JDBC batches for inserts and for the frozen copy in section 7. Add the tool and replace the main class.

<details>
<summary>Create · src/main/java/demo/OrderTool.java</summary>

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

</details>

**Replace** `src/main/java/demo/OrdersApp.java`

```java
package demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrdersApp {
    public static void main(String[] args) throws Exception {
        if (Migrations.run(args)) return;
        if (args.length > 0 && !args[0].startsWith("--")) {
            OrderTool.run(args);
            return;
        }
        SpringApplication.run(OrdersApp.class, args);
    }
}
```

Run `docker compose build api` in A. With no arguments the image starts the API. With `grow` it fills the table and exits.

### Round 1 · 1,000 orders

After each growth command and API startup, record the median of five warm HTTP calls. Run this command once to warm up, then five more times. Multiply seconds by 1,000 to get milliseconds.

```cmd
curl.exe -sS -o NUL -w "%{http_code}  %{time_total}\n" http://127.0.0.1:8080/customers/42/orders
```

| Rows | 1K | 10K | 100K | 250K | 1M |
|---|---|---|---|---|---|
| Median ms | | | | | |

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

Run `SELECT COUNT(*) FROM orders;` in B. Expect 1,000.

### Round 2 · 10,000 orders

```cmd
docker compose run --rm api grow 10000
docker compose run --rm api grow 10000
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
```

**Check** · Both runs end at 10,000. The second run adds zero rows. The newest paid ID is 9942.

### Round 3 · 100,000 orders

```cmd
docker compose run --rm api grow 100000
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
```

Check for IDs **99942, 99642, 99342**. Confirm 100,000 in B.

### Round 4 · 250,000 orders

```cmd
docker compose run --rm api grow 250000
curl.exe -sS http://127.0.0.1:8080/customers/42/orders
curl.exe -sS http://127.0.0.1:8080/customers/43/orders
```

The source should reach 250,000. The next command adds another 750,000 orders.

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
```

Save both responses. The newest IDs should be 999942 and 999943. Compare them again after the shard switch.

**Loader rule** · The number is the final total. Run one loader at a time and keep IDs contiguous. The tool uses COUNT to determine where to resume. Never delete or manually insert rows during growth.

<details>
<summary>Interview · Does one million rows mean we need shards?</summary>

Measure query plans, throughput, latency and resource limits first. One indexed writer can be enough.

</details>

## 04 Index

```mermaid
flowchart TD
    Q["Paid orders for 42"] --> A["Before · scan and sort"]
    Q --> B["After · seek customer and status"]
    A --> C["Return three rows"]
    B --> D["Read three ordered entries"]
    D --> C
```

### Step 1 · Measure before

Take the HTTP baseline in step 4 now, before you create the index.

In source B, run the equivalent entity query. The prefix `EXPLAIN ANALYZE` runs the SELECT and shows its actual work.

```sql
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE customer_id=42 AND status='PAID'
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

### Step 2 · Add one index

Save `src/main/resources/db/migration/V2__recent_index.sql`. Run the migration through the API image in A. Keep the SQL file out of the interactive client.

```sql
CREATE INDEX ix_recent
ON orders(customer_id, status, created_at DESC, id DESC);
```

```cmd
mvn -Dtest=OrderRepositoryTest test
docker compose build api
docker compose run --rm api migrate SOURCE 2
```

Repeat step 1. This index groups records by customer and status, then stores matching entries newest first. The ID breaks timestamp ties.

| Local plan at 1,000,000 | Before | After |
|---|---:|---:|
| Access step | Table scan | Index lookup |
| Actual rows produced by access step | 1,000,000 | 3 |
| Separate sort | Yes | No |
| Returned | 3 | 3 |
| Earlier three-column SQL run | 772 ms | 3.2 ms |

These are single instrumented SQL executions. Machine load and caching affect timings. The change in rows scanned is the strongest evidence here.

<details>
<summary>Step 3 · Find expensive queries before changing settings</summary>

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

</details>

### Step 4 · Measure the API too

Use this in A before and after creating the index. Run three warm-ups and compare the median of the next 11 successful calls. cURL prints seconds. Multiply by 1,000 for milliseconds.

```cmd
curl.exe -sS -o NUL -w "%{http_code}  %{time_total}\n" http://127.0.0.1:8080/customers/42/orders
```

| Record your run | Before index | After index |
|---|---|---|
| Access step and rows examined | | |
| Median HTTP time in ms | | |
| Same three IDs in order? | | |

**Break and recover** · Add `IGNORE INDEX (ix_recent)` immediately after `FROM orders` in the plan query. Compare rows examined. Remove the hint and rerun. No index needs to be dropped.

<details>
<summary>Interview · Why does the index end with ID?</summary>

Two rows may share a timestamp. The ID gives a deterministic order, including when a page ends in a tie.

</details>

## 05 Partition

**First predict** · Will dividing the table by ID improve a query that only filters customer and status?

### Step 1 · Split one physical table into three ID ranges

Save `src/main/resources/db/migration/V3__partition_orders.sql`. This operation can rebuild a large table. Check space and plan for locking before applying similar DDL elsewhere.

```sql
ALTER TABLE orders
PARTITION BY RANGE (id) (
    PARTITION p1 VALUES LESS THAN (100001),
    PARTITION p2 VALUES LESS THAN (200001),
    PARTITION p3 VALUES LESS THAN MAXVALUE
);
```

```cmd
mvn -Dtest=OrderRepositoryTest test
docker compose build api
docker compose run --rm api migrate SOURCE 3
```

```mermaid
flowchart TD
    Q{"Which ID range?"} -->|Unrestricted| A["Read p1, p2 and p3"]
    Q -->|Above 200000| B["Read p3 only"]
    A --> C["One MySQL server"]
    B --> C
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

<details>
<summary>Interview · Can we add the ID condition to make every request faster?</summary>

Only if the product allows old orders to disappear. A narrower query changes the answer for customers with older purchases.

</details>

## 06 Replication

**Problem** · A report scans a million rows. Move it off the writer if the business can tolerate delayed results.

### Seed the replica

1. Stop all writes and schema changes. Keep them paused through the snapshot and replica setup. In B create the replication account once.

```sql
CREATE USER 'stream'@'%' IDENTIFIED BY 'Stream42';
GRANT REPLICATION SLAVE ON *.* TO 'stream'@'%';
```

2. In A start a fresh replica and take a snapshot. Keep the two commented coordinates from the dump. They identify the first event to replay.

```cmd
docker compose up -d --wait replica
docker compose exec -T source mysqldump -uroot -pRootLab42 --single-transaction --source-data=2 --set-gtid-purged=OFF --databases order_lab > seed.sql
findstr /C:"CHANGE REPLICATION SOURCE" seed.sql
```

3. Stop if the dump failed or the coordinates are missing. Import only into the new, empty replica.

```cmd
docker compose exec -T replica mysql -uroot -pRootLab42 < seed.sql
```

4. Open CMD window C and run `docker compose exec replica mysql -uroot -p order_lab`. Enter `RootLab42`. Verify `SELECT COUNT(*) FROM orders;` returns 1,000,000 on both servers.

### Step 2 · Connect the replica

On **replica C**, replace the two example values below with the file and position from the commented line in seed.sql. Keep quotes around the filename. Leave the position numeric.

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
    participant A as Writer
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

### Route the report to the replica

Keep the existing repository. The request filter selects the database **before** Hibernate asks for a connection. It clears the selection when the request ends.

| Request | Single mode | Sharded mode in section 7 |
|---|---|---|
| Customer 42 | Source | Shard 0 |
| Customer 43 | Source | Shard 1 |
| Legacy count | Replica | Original replica |

<details>
<summary>Create · src/main/java/demo/OrderRouter.java</summary>

```java
package demo;

import java.util.*;
import com.zaxxer.hikari.HikariDataSource;
import jakarta.annotation.PreDestroy;
import org.springframework.jdbc.datasource.lookup.AbstractRoutingDataSource;
import org.springframework.stereotype.Component;

@Component
class OrderRouter extends AbstractRoutingDataSource {
    private final HikariDataSource first;
    private final HikariDataSource second;
    private final HikariDataSource replica = pool("REPLICA");
    private final ThreadLocal<String> route = new ThreadLocal<>();

    OrderRouter() {
        boolean sharded = "sharded".equals(System.getenv("MODE"));
        first = pool(sharded ? "SHARD0" : "SOURCE");
        second = sharded ? pool("SHARD1") : null;
        replica.setReadOnly(true);
        Map<Object, Object> targets = new HashMap<>();
        targets.put("report", replica);
        if (sharded) targets.put("odd", second);
        setTargetDataSources(targets);
        setDefaultTargetDataSource(first);
        setLenientFallback(false);
    }

    void select(String path) {
        if (path.equals("/reports/legacy-count")) route.set("report");
        if (second != null && path.matches("/(customers|order)/[0-9]+/.*")) {
            String id = path.split("/")[2];
            if (Character.digit(id.charAt(id.length() - 1), 10) % 2 == 1) route.set("odd");
        }
    }

    protected Object determineCurrentLookupKey() { return route.get(); }
    void clear() { route.remove(); }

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
        replica.close();
        if (second != null) second.close();
    }
}
```

</details>

<details>
<summary>Create · src/main/java/demo/OrderRouteFilter.java</summary>

```java
package demo;

import jakarta.servlet.*;
import jakarta.servlet.http.*;
import java.io.IOException;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import org.springframework.web.bind.annotation.*;

@Component
@RequiredArgsConstructor
class OrderRouteFilter extends OncePerRequestFilter {
    private final OrderRouter router;

    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain chain) throws IOException, ServletException {
        try {
            router.select(request.getRequestURI());
            chain.doFilter(request, response);
        } finally {
            router.clear();
        }
    }
}

@RestController
@RequiredArgsConstructor
class Reports {
    private final OrderRepository orders;

    @GetMapping("/reports/legacy-count")
    public long count() { return orders.count(); }
}
```

</details>

<details>
<summary>Create · src/main/java/demo/DatabaseErrors.java</summary>

```java
package demo;

import org.springframework.dao.*;
import org.springframework.transaction.CannotCreateTransactionException;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
class DatabaseErrors {
    @ExceptionHandler(OptimisticLockingFailureException.class)
    ResponseEntity<String> stale() {
        return ResponseEntity.status(409).body("Refresh order");
    }

    @ExceptionHandler({DataAccessException.class, CannotCreateTransactionException.class})
    ResponseEntity<String> databaseError() {
        return ResponseEntity.status(503).body("Database request failed");
    }
}
```

</details>

```cmd
docker compose up -d --build api
docker compose logs api
```

Wait for `Started OrdersApp`. Repeat the log command if needed.

```cmd
curl.exe -sS http://127.0.0.1:8080/reports/legacy-count
```

**Check** · Expect `1000000`. The router now creates the pools. Check the schema on every server because startup validation only checks the default connection.

> Use the exact numeric paths shown here. This synchronous lab reads the URL to choose a shard. In production, validate the customer against the authenticated identity, reject missing routing keys and propagate routing explicitly across async work.

### Pause replay and recover

Use only this temporary ID. Keep all other writers paused. In A use `curl.exe -sS http://127.0.0.1:8080/reports/legacy-count` for each report check.

| Step | Window | Action | Expected |
|---|---|---|---|
| 1 | C | `STOP REPLICA SQL_THREAD;` | Apply thread stops |
| 2 | B | `INSERT INTO orders VALUES (1000001,1,'PAID',10.00,UTC_TIMESTAMP(),0);` | Source gains one row |
| 3 | B | `SELECT COUNT(*) FROM orders;` | 1,000,001 |
| 4 | A | Read report | 1,000,000 |
| 5 | C | `START REPLICA SQL_THREAD;` | Replay resumes |
| 6 | A | Poll report | Eventually 1,000,001 |
| 7 | B | `DELETE FROM orders WHERE id=1000001 AND customer_id=1;` | Fixture removed |
| 8 | B and C | `SELECT COUNT(*) FROM orders;` | Both back to 1,000,000 |

**Stop if counts differ.** Check `SHOW REPLICA STATUS\G` in C. Resume replay if still paused. Wait for the delete to apply before copying to shards.

<details>
<summary>Interview · Why can the report be stale when the receiver is healthy?</summary>

Receipt and replay are separate. A customer who just paid should read from the current writer if immediate visibility is required.

</details>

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
docker compose run --rm api migrate SHARD0 2
docker compose run --rm api migrate SHARD1 2
docker compose ps
```

Open each shard client, one at a time. Use `Learn42` and type `exit` between sessions.

| Server | CMD |
|---|---|
| Even | `docker compose exec shard0 mysql -ulearner -p order_lab` |
| Odd | `docker compose exec shard1 mysql -ulearner -p order_lab` |

Both shards deliberately stop at V2. They need the table and index, while V3 was an experiment on the original source only. Keep the two migration targets explicit on future deployments.

Run on both shards.

```sql
SELECT COUNT(*) FROM orders;
SHOW INDEX FROM orders;
```

**Check** · Zero rows, primary key and `ix_recent` on each.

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

**Check** · Expect 200 for customer 42 and a database error for 43, typically 503 after the pool timeout. Retry both after shard1 is healthy. Sending 43 to the other shard would return the wrong history.

### What changes in production?

| Issue | Practical next step |
|---|---|
| New orders | Resolve the shard before INSERT. Use globally unique IDs or a deliberate per-shard ID scheme |
| One customer is extremely busy | Monitor load per shard. Equal row counts do not guarantee equal traffic |
| Add shard 2 | Do not just change modulo 2 to modulo 3. Migrate stable buckets and update a routing directory |
| Lookup by order ID only | Include the customer ID or maintain an order-to-shard lookup |
| Replica needed after migration | Configure one or more replicas per shard. The old source replica does not protect the new shards |
| No write downtime permitted | Snapshot, capture subsequent changes, catch up, reconcile, fence writes and switch ownership |

<details>
<summary>Interview · Why not use the other shard during an outage?</summary>

The other shard owns different customers. Redirecting writes can split one customer across servers. Use a promoted replica of the affected shard instead.

</details>

## 09 Concurrent orders

In every new CMD session from here on, run `set MODE=sharded` before rebuilding the API. Confirm both customers again after each restart.

**Run after the manual shard switch.** This API is for an isolated development machine. It trusts caller-supplied IDs, has no authentication and deliberately uses a single table. Keep the ports bound to localhost.

### Add the create endpoint

`saveAndFlush` runs in the repository transaction. If an insert fails, the controller can read the winning row in a separate call. Keep the controller outside that failed transaction.

**Create** `src/main/java/demo/CreateOrder.java`

```java
package demo;

import java.math.BigDecimal;
import lombok.RequiredArgsConstructor;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequiredArgsConstructor
class CreateOrder {
    private final OrderRepository orders;

    @PostMapping("/order/{customer}/{id}")
    public ResponseEntity<String> create(@PathVariable("customer") int customer,
            @PathVariable("id") long id, @RequestParam("cents") int cents) {
        if (customer < 1 || customer > 100 || id <= 1000000 ||
                1 + (id - 1) % 100 != customer || cents < 1) {
            return ResponseEntity.badRequest().body("Invalid input");
        }
        var amount = BigDecimal.valueOf(cents, 2);
        try {
            orders.saveAndFlush(new PurchaseOrder(id, customer, amount));
            return ResponseEntity.status(201).body("Created");
        } catch (DataIntegrityViolationException duplicate) {
            var saved = orders.findByIdAndCustomerId(id, customer).orElse(null);
            if (saved == null) throw duplicate;
            if (saved.getAmount().compareTo(amount) == 0) return ResponseEntity.ok("Replay");
            return ResponseEntity.status(409).body("Different payload");
        }
    }
}
```

```cmd
docker compose up -d --build api
docker compose logs api
```

Wait for `Started OrdersApp`. Repeat the log command if needed.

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

<details>
<summary>Create · race.js</summary>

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

</details>

<details>
<summary>Create · load.js</summary>

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

const profile = __ENV.PROFILE || 'load';
const base = __ENV.BASE || 'http://api:8080';
const profiles = {
    load:   [[5, 8], [20, 8], [5, 0]],
    stress: [[5, 8], [10, 16], [10, 32], [10, 48], [5, 0]],
    spike:  [[5, 4], [1, 60], [5, 60], [1, 4], [12, 4], [3, 0]]
};
export const options = {
    stages: profiles[profile].map(([seconds, target]) => ({duration: seconds + 's', target})),
    thresholds: {
        http_req_duration: ['p(95)<250'],
        http_req_failed: ['rate<0.01'],
        checks: ['rate==1']
    }
};

export default function () {
    const random = () => 1 + Math.floor(Math.random() * 100);
    const customer = __ENV.HOT === 'yes' && Math.random() < 0.9 ? 42 : random();
    const list = Math.random() < 0.7;
    const block = Math.floor(Math.random() * 10000);
    const id = block * 100 + customer;
    const path = list ? '/customers/' + customer + '/orders' : '/order/' + customer + '/' + id;
    const res = http.get(base + path, {
        timeout: '5s', tags: { name: list ? 'history' : 'status' }
    });
    let valid = false;
    if (res.status === 200) {
        if (list) {
            const rows = res.json();
            valid = rows.length === 3 && rows.every((row, i) =>
                row.id === 999900 + customer - i * 300 && row.status === 'PAID');
        } else {
            valid = res.body === ['PAID', 'PENDING', 'CANCELLED'][block % 3];
        }
    }
    check(res, { 'correct response': () => valid });
    sleep(0.1 + Math.random() * 0.2);
}
```

</details>

<details>
<summary>Create · pool.js</summary>

```javascript
import http from 'k6/http';
export const options = { vus: 12, duration: '12s' };
export default function () {
    http.post('http://api:8080/order/42/1000142/cancel?version=0');
}
```

</details>

Save all three scripts now because the k6 container mounts them together. Run the race once with a fresh order ID.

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

### Add cancellation and cached reads

| Step | What happens |
|---|---|
| Read | Find the order by both ID and customer |
| Change | Reject stale versions and invalid states |
| Commit | Hibernate checks the old version and increments it |
| After commit | The controller removes the Redis entry |

**Create** `src/main/java/demo/OrderCommands.java`

```java
package demo;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
class OrderCommands {
    private final OrderRepository orders;

    @Transactional
    public boolean cancel(int customer, long id, int version) {
        var order = orders.findByIdAndCustomerId(id, customer).orElse(null);
        if (order == null || order.getVersion() != version ||
                !"PAID".equals(order.getStatus())) return false;
        order.cancel();
        return true;
    }
}
```

<details>
<summary>Create · src/main/java/demo/OrderApi.java</summary>

```java
package demo;

import java.util.concurrent.atomic.LongAdder;
import jakarta.annotation.PreDestroy;
import lombok.RequiredArgsConstructor;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import redis.clients.jedis.JedisPooled;
import redis.clients.jedis.exceptions.JedisException;

@RestController
@RequiredArgsConstructor
class OrderApi {
    private final OrderRepository orders;
    private final OrderCommands commands;
    private final OrderRouter router;
    private final JedisPooled cache = new JedisPooled(
            System.getenv().getOrDefault("CACHE_HOST", "localhost"), 6379);
    private final LongAdder hits = new LongAdder();
    private final LongAdder misses = new LongAdder();
    private final LongAdder failures = new LongAdder();

    private String key(int customer, long id) {
        return "orders:" + System.getenv("MODE") + ":" + customer + ":" + id;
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
        var order = orders.findByIdAndCustomerId(id, customer).orElse(null);
        if (order == null) return ResponseEntity.notFound().build();
        if (!fresh) {
            try {
                cache.setex(key, 30, order.getStatus());
            } catch (JedisException unavailable) {
                failures.increment();
            }
        }
        return ResponseEntity.ok().header("X-Cache", fresh ? "BYPASS" : "MISS").body(order.getStatus());
    }

    @PostMapping("/order/{customer}/{id}/cancel")
    public ResponseEntity<String> cancel(@PathVariable("customer") int customer,
            @PathVariable("id") long id, @RequestParam("version") int version) {
        if (!commands.cancel(customer, id, version))
            return ResponseEntity.status(409).body("Refresh order");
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
```

</details>

```cmd
set MODE=sharded
docker compose up -d --wait cache
```

```cmd
docker compose up -d --build api
docker compose logs api
```

Wait for `Started OrdersApp`. Repeat the log command if needed.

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
| Stale attempt | Version or state check fails | 409 |

Run the SELECT again. Only one version increment is allowed. The Java status check also guards against invalid state transitions. A real retry-friendly cancellation API may return a prior result for a duplicate operation key.

### D · See the pessimistic alternative

Use two separate shard0 clients. Only run this after C. All changes below are rolled back.

| Step | Client A | Client B |
|---|---|---|
| 1 | `START TRANSACTION; SELECT id FROM orders WHERE id=1000042 FOR UPDATE;` | — |
| 2 | — | `START TRANSACTION; SELECT id FROM orders WHERE id=1000042 FOR UPDATE;` waits |
| 3 | `ROLLBACK;` | Obtains the lock |
| 4 | — | `ROLLBACK;` |

Use a short locking transaction when conflicts are frequent. Never hold the lock while waiting for an external payment provider. For multiple orders acquire row locks in ascending ID order to reduce deadlocks.

<details>
<summary>Interview · What prevents two simultaneous cancellations?</summary>

The service checks the transition and version. If both transactions read version zero, only one update can match it at commit. The loser must reload.

</details>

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

<details>
<summary>Interview · Why can a deleted cache entry become stale again?</summary>

A delayed reader can put an old value back after invalidation. Check versions or bypass Redis for decisions that require fresh state.

</details>

## 11 Load and monitoring

Use the three profiles separately. For a quick run, watch `curl.exe -sS http://127.0.0.1:8080/metrics` in another window. Open the dashboard setup if you want to graph the connection pools.

<details>
<summary>Optional · Prometheus and Grafana setup</summary>

<details>
<summary>Create · prometheus.yml</summary>

```yaml
global:
  scrape_interval: 5s
scrape_configs:
  - job_name: orders
    metrics_path: /metrics
    static_configs:
      - targets: ["api:8080"]
```

</details>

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

The first pool serves shard0 and the second serves shard1. History reads always hit MySQL. Status reads use Redis. A five-second scrape can miss short spikes.

</details>

### Prepare the workload

Run section 9 first, including cancellation. Remove the fake Redis value from section 10. Keep both shards and Redis healthy. Each virtual user waits 100–300 ms between requests.

```mermaid
flowchart TD
    K["k6 · 100 customers"] -->|70%| H["Three paid orders"]
    K -->|30%| S["Random seeded order"]
    S --> R{"Cache hit?"}
    R -->|Yes| V["Validate status"]
    R -->|No| M["Read customer shard"]
    H --> M
    M --> T["Check response"]
```

The test verifies all three IDs and their paid status or the exact expected state of one random order. It samples a million order IDs across 100 customers. This is a read-only workload.

### Load test

1. Establish normal traffic. Ramp to eight users over five seconds, hold for 20 seconds and ramp down.
2. Run the first command. Record throughput, p95 and errors.
3. Run the second command to send roughly 90% of requests to customer 42. Compare pool waits.

```cmd
docker compose run --rm load run -e PROFILE=load /load.js
docker compose run --rm load run -e PROFILE=load -e HOT=yes /load.js
```

**Check** · Look for wrong responses first. A hot shard can be overloaded while the other pool is idle.

### Stress test

1. Start from idle. Keep the dashboard visible.
2. Increase users from 8 to 16, 32 and 48 before ramping down.
3. Watch whether requests per second flatten as p95 and pool waits rise.

```cmd
docker compose run --rm load run -e PROFILE=stress /load.js
```

**Recover** · Let the queues drain. Rerun the load test. If the run stayed within targets, you have a tested range and still need a longer test to find saturation.

### Spike test

1. Observe four users for five seconds including ramp-up.
2. Jump to 60 in one second, hold for five, then drop to four.
3. Watch the next 12 seconds before the final ramp-down. Check when pool waits and latency return to baseline.

```cmd
docker compose run --rm load run -e PROFILE=spike /load.js
```

**Recover** · Check both customer endpoints and rerun the load test. Use time-series samples to measure recovery. The summary percentile covers the entire run.

### Compare your results

Local example using the same API with native MySQL and Redis. All runs used the existing million-row fixture. The sample targets are 100% correct checks, under 1% failed HTTP calls and p95 under 250 ms.

| Profile | Correct checks | HTTP failures | Requests/s | p95 |
|---|---:|---:|---:|---:|
| Load | 901 / 901 | 0 | 29.96 | 58.86 ms |
| Stress | 3,942 / 3,942 | 0 | 98.48 | 95.78 ms |
| Spike | 1,753 / 1,753 | 0 | 64.74 | 202.06 ms |
| Your hot customer run | | | | |

**What changed?** · The spike p95 was 3.4 times the load p95. All 6,596 checks passed. The stress run did not establish the maximum sustainable rate.

**Read the numbers** · p95 is the time within which 95% of requests finished. Requests per second is throughput. These short tests use a fixed number of users who wait for responses. Slow responses can reduce offered traffic. Use longer runs and representative traffic before sizing production.

<details>
<summary>Interview · Can throughput rise while the service gets slower?</summary>

Yes. More concurrent work can increase completions per second while individual requests wait longer. Check p95, correctness and queue depth together.

</details>

<details>
<summary>Extra drill · Make pool pressure visible</summary>

Optional lab. In CMD first create a disposable order with `curl.exe -i -X POST "http://127.0.0.1:8080/order/42/1000142?cents=6000"`. In a shard0 client open a transaction holding a row lock on this order. Use this isolated exercise instead of increasing the pool blindly.

```sql
START TRANSACTION;
SELECT id FROM orders WHERE id=1000142 FOR UPDATE;
```

In another CMD, run the supplied `pool.js` against the lab. Its requests attempt cancellation with **version 0** on the locked row. The shard pool’s JDBC socket timeout is three seconds and the four-connection pool waits at most 1.5 seconds to borrow. Keep the lock held until the run ends. Check the API logs and `orders_waiting`. Pool timeouts can produce 503s.

```cmd
docker compose run --rm load run /pool.js
```

**Release and verify** · In the SQL client run `ROLLBACK;` immediately after the exercise. A client timeout does not guarantee that its server-side update failed. Inspect `SELECT status,version FROM orders WHERE id=1000142;` after the requests finish. Remove only the test fixture with `DELETE FROM orders WHERE id=1000142 AND customer_id=42;`. Do not reset the seeded orders.

**Better repair** · Shorten transactions, bound waiting time, measure database saturation and add admission control. Increasing every pool can exhaust MySQL. Four application instances with two four-connection shard pools can use 32 shard connections, plus report connections and administration.

</details>

## 12 Migration and rebalancing

Choose the [CDC lab](#cdc-lab) to practice an online copy. Open the design notes for stable buckets and migration trade-offs.

<details>
<summary>Advanced · Online migration, stable buckets and CDC</summary>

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

A binlog reader such as Debezium can capture changes. The following lab runs Debezium with a single Kafka broker. The transaction log offset is distinct from the Java copier’s last committed order ID.

</details>

### CDC lab
 
**Change Data Capture (CDC)** reads committed inserts, updates and deletes from the MySQL binary log. Debezium publishes each row change to Kafka. A separate Spring Boot app applies it to the correct shard.

**Goal** · Keep accepting orders while Debezium copies existing rows and streams new changes. Use a short write pause for the final switch. The source remains authoritative until the handoff.

```mermaid
flowchart TD
    A["Orders API · single mode"] --> M[("Source MySQL")]
    M -->|Initial rows| D["Debezium on Kafka Connect"]
    M -->|Binlog changes| D
    D --> K["Kafka · one partition"]
    K --> J["Spring Boot consumer"]
    J -->|Even customer| E[("Shard 0")]
    J -->|Odd customer| O[("Shard 1")]
    B["API after cutover"] -.-> E
    B -.-> O
```

| Event | Row to use | Target action |
|---|---|---|
| `r` snapshot | `after` | Insert existing order |
| `c` insert | `after` | Add new order |
| `u` update | `after` | Replace mutable fields |
| `d` delete | `before` | Delete from original shard |

**Lab boundaries** · One broker, one topic partition and one consumer. IDs and customer ownership stay fixed. Only `orders` is captured. Each target has one additional bookkeeping row. Keep the demo credentials, plaintext Kafka and Connect REST interface inside this disposable lab.

| Checkpoint | Expected evidence |
|---|---|
| Snapshot | 500 orders per shard |
| Consumer outage | Source changes while targets lag |
| Replay | Deleted row stays absent |
| Cutover | Marker present and both exports match |
| Rollback | Original writer restored before new target writes |

#### 1 · Isolate the experiment

Finish sections 2–11 using the manual router. In the project folder run `docker compose stop` to free port 8080. Keep the original containers. This section uses a **new Compose project** named `orderscdc`. Use the wrapper for all its operations.

Create `cdc.cmd` in the same folder as `compose.yaml`.

```cmd
@docker compose -p orderscdc -f compose.yaml -f cdc.yaml %*
```

<details>
<summary>Create · cdc.yaml</summary>

```yaml
services:
  source:
    command: ["--server-id=1","--log-bin=binlog","--binlog-format=ROW","--binlog-row-image=FULL"]
  kafka:
    image: apache/kafka:3.9.1
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_NUM_PARTITIONS: 1
  connect:
    image: quay.io/debezium/connect:3.2
    ports: ["127.0.0.1:8083:8083"]
    environment:
      BOOTSTRAP_SERVERS: kafka:9092
      GROUP_ID: orders-connect
      CONFIG_STORAGE_TOPIC: lab-config
      OFFSET_STORAGE_TOPIC: lab-offset
      STATUS_STORAGE_TOPIC: lab-status
      CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_STATUS_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_REST_ADVERTISED_HOST_NAME: connect
  sync:
    build: ./sync
    environment:
      SHARD0: jdbc:mysql://shard0:3306/order_lab
      SHARD1: jdbc:mysql://shard1:3306/order_lab
      DB_PASSWORD: Learn42
      SPRING_KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      SPRING_KAFKA_CONSUMER_AUTO_OFFSET_RESET: earliest
      SPRING_KAFKA_CONSUMER_ENABLE_AUTO_COMMIT: "false"
      SPRING_KAFKA_LISTENER_ACK_MODE: record
```

</details>
<details>
<summary>Create · orders.json</summary>

```json
{
  "name": "orders-source",
  "config": {
    "connector.class": "io.debezium.connector.mysql.MySqlConnector",
    "tasks.max": "1",
    "database.hostname": "source",
    "database.port": "3306",
    "database.user": "capture",
    "database.password": "Capture42demo",
    "database.server.id": "555",
    "database.ssl.mode": "required",
    "database.connectionTimeZone": "UTC",
    "topic.prefix": "shop",
    "database.include.list": "order_lab",
    "table.include.list": "order_lab[.]orders",
    "snapshot.mode": "initial",
    "schema.history.internal.kafka.bootstrap.servers": "kafka:9092",
    "schema.history.internal.kafka.topic": "shop-schema-history",
    "include.schema.changes": "false",
    "tombstones.on.delete": "false",
    "decimal.handling.mode": "string",
    "key.converter": "org.apache.kafka.connect.json.JsonConverter",
    "key.converter.schemas.enable": "false",
    "value.converter": "org.apache.kafka.connect.json.JsonConverter",
    "value.converter.schemas.enable": "false"
  }
}
```

</details>
<details>
<summary>Create · progress.sql</summary>

```sql
CREATE TABLE cdc_progress (id INT PRIMARY KEY, last_offset BIGINT NOT NULL);
INSERT INTO cdc_progress VALUES (1,-1);
```

</details>

Use Windows CMD. Use a fresh project name in the wrapper if an older orderscdc project already exists. The new project reuses the API source and migrations. Do not run section 7’s offline copy here.

```cmd
set MODE=single
mkdir sync\src\main\java\sync
cdc.cmd config --quiet
cdc.cmd up -d --wait source shard0 shard1 cache
cdc.cmd build api
cdc.cmd run --rm api migrate SOURCE 2
cdc.cmd run --rm api migrate SHARD0 2
cdc.cmd run --rm api migrate SHARD1 2
cdc.cmd exec -T shard0 mysql -ulearner -pLearn42 order_lab < progress.sql
cdc.cmd exec -T shard1 mysql -ulearner -pLearn42 order_lab < progress.sql
cdc.cmd run --rm api grow 1000
cdc.cmd up -d api
cdc.cmd logs api
```

Wait for `Started OrdersApp`. Check `curl.exe -sS http://127.0.0.1:8080/customers/42/orders`. Expect IDs 942, 642 and 342. Each shard should still be empty.

Open a second CMD in this folder. Run `cdc.cmd exec source mysql -uroot -p order_lab` with `RootLab42`. Keep this SQL session open.

```sql
SELECT @@log_bin, @@binlog_format, @@binlog_row_image;
CREATE USER 'capture'@'%' IDENTIFIED BY 'Capture42demo';
GRANT SELECT, RELOAD, SHOW DATABASES, REPLICATION SLAVE, REPLICATION CLIENT
ON *.* TO 'capture'@'%';
GRANT LOCK TABLES ON order_lab.* TO 'capture'@'%';
```

**Check** · Expect `1`, `ROW` and `FULL`. The delete event needs the old customer ID. The global snapshot privileges are for this isolated server only.

#### 2 · Start Kafka and capture the snapshot

```cmd
cdc.cmd up -d kafka
cdc.cmd exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --list
```

Wait until the list command succeeds. Then create one partition explicitly and start Kafka Connect.

```cmd
cdc.cmd exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --create --topic shop.order_lab.orders --partitions 1 --replication-factor 1
cdc.cmd up -d connect
curl.exe -fsS http://127.0.0.1:8083/connector-plugins
```

Retry the GET until `MySqlConnector` appears. Register the connector **once**.

```cmd
curl.exe -i -X POST -H "Content-Type: application/json" --data-binary "@orders.json" http://127.0.0.1:8083/connectors
curl.exe -fsS http://127.0.0.1:8083/connectors/orders-source/status
cdc.cmd exec kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka:9092 --topic shop.order_lab.orders --from-beginning --max-messages 1 --timeout-ms 30000
```

**Check** · Expect HTTP 201, then both connector and task `RUNNING`. Inspect one event for `op` equal to `r` and an `after` object. Debezium records a consistent starting point and then follows the binlog. Snapshot setup may briefly lock the source. Keep the source available and retain binlogs through catch-up.

#### 3 · Build the Spring Boot consumer

Create the following files in the separate `sync` project. It uses Java 21 and Spring Kafka. JDBC keeps the target change and its Kafka offset in one local transaction.

<details>
<summary>Create · sync/pom.xml</summary>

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
    <artifactId>sync</artifactId>
    <version>1.0</version>
    <properties><java.version>21</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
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

</details>
<details>
<summary>Create · sync/Dockerfile</summary>

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /work
COPY pom.xml .
COPY src ./src
RUN mvn -B clean package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /work/target/sync-1.0.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

</details>
<details>
<summary>Create · sync/src/main/java/sync/SyncApp.java</summary>

```java
package sync;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
import org.springframework.context.annotation.Bean;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.util.backoff.FixedBackOff;

@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
public class SyncApp {
    public static void main(String[] args) {
        SpringApplication.run(SyncApp.class, args);
    }

    private final OrderWriter writer = new OrderWriter(db("SHARD0"), db("SHARD1"));

    private static DriverManagerDataSource db(String name) {
        return new DriverManagerDataSource(System.getenv(name), "learner",
            System.getenv("DB_PASSWORD"));
    }

    @Bean
    DefaultErrorHandler retry() {
        var handler = new DefaultErrorHandler(
            new FixedBackOff(2000L, FixedBackOff.UNLIMITED_ATTEMPTS));
        handler.setClassifications(java.util.Map.of(Exception.class, true), true);
        return handler;
    }

    @KafkaListener(topics = "shop.order_lab.orders", groupId = "orders-copy")
    public void consume(ConsumerRecord<String, String> record) throws Exception {
        writer.apply(record.partition(), record.offset(), record.value());
    }
}
```

</details>
<details>
<summary>Create · sync/src/main/java/sync/OrderWriter.java</summary>

```java
package sync;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.time.*;
import java.util.Set;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.datasource.DataSourceTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;
import javax.sql.DataSource;

final class OrderWriter {
    private final ObjectMapper json = new ObjectMapper();
    private final DataSource[] shards;

    OrderWriter(DataSource even, DataSource odd) {
        this.shards = new DataSource[]{even, odd};
    }

    void apply(int partition, long offset, String value) throws Exception {
        if (partition != 0) throw new IllegalStateException("Expected one partition");
        JsonNode event = json.readTree(value);
        String op = event.required("op").asText();
        if (!Set.of("r", "c", "u", "d").contains(op)) {
            throw new IllegalArgumentException("Unexpected operation " + op);
        }
        JsonNode row = event.required(op.equals("d") ? "before" : "after");
        int customer = row.required("customer_id").asInt();
        long id = row.required("id").asLong();
        if (customer <= 0 || id <= 0) throw new IllegalArgumentException("Invalid key");
        if (op.equals("u") && event.required("before").required("customer_id").asInt() != customer) {
            throw new IllegalStateException("Changing ownership requires a move");
        }

        DataSource target = shards[customer % 2];
        JdbcTemplate db = new JdbcTemplate(target);
        var tx = new TransactionTemplate(new DataSourceTransactionManager(target));
        tx.executeWithoutResult(status -> {
            long last = db.queryForObject(
                "SELECT last_offset FROM cdc_progress WHERE id=1 FOR UPDATE", Long.class);
            if (offset <= last) return;

            if (op.equals("d")) {
                db.update("DELETE FROM orders WHERE id=? AND customer_id=?", id, customer);
            } else {
                var created = LocalDateTime.ofInstant(
                    Instant.ofEpochMilli(row.required("created_at").asLong()), ZoneOffset.UTC);
                db.update("""
                    INSERT INTO orders (id,customer_id,status,amount,created_at,version)
                    VALUES (?,?,?,?,?,?) AS incoming
                    ON DUPLICATE KEY UPDATE status=incoming.status, amount=incoming.amount,
                        created_at=incoming.created_at, version=incoming.version
                    """, id, customer, row.required("status").asText(),
                    new java.math.BigDecimal(row.required("amount").asText()),
                    created, row.required("version").asInt());
            }
            db.update("UPDATE cdc_progress SET last_offset=? WHERE id=1", offset);
        });
    }
}
```

</details>

```cmd
cdc.cmd up -d --build sync
cdc.cmd logs --tail 30 sync
cdc.cmd exec shard0 mysql -ulearner -pLearn42 order_lab -e "SELECT COUNT(*) FROM orders"
cdc.cmd exec shard1 mysql -ulearner -pLearn42 order_lab -e "SELECT COUNT(*) FROM orders"
```

**Check** · Poll until both counts reach 500. The writer opens a connection per record for clarity. Use connection pools and benchmark batching before scaling this exercise up.

| Failure point | Recovery |
|---|---|
| Before database commit | Both data and progress roll back. Retry the event. |
| After database commit, before Kafka acknowledgment | The same offset is delivered again. Skip it on the target. |
| Invalid event or unavailable shard | The listener retries. Inspect logs and fix the cause. One blocked record stops the partition. |

The progress row is specific to this one topic and partition. Each shard sees gaps corresponding to the other shard. Never reuse these offsets after recreating a topic. For multiple partitions track topic, partition and stream generation separately. Kafka offset checks cannot identify an upstream duplicate republished at a new offset. Production replay needs source ordering, durable delete handling and reconciliation.

#### 4 · Create, update and delete while streaming

In CMD submit two orders. The API still writes only to the source.

```cmd
curl.exe -i -X POST "http://127.0.0.1:8080/order/42/1000042?cents=5000"
curl.exe -i -X POST "http://127.0.0.1:8080/order/43/1000043?cents=6000"
cdc.cmd exec shard0 mysql -ulearner -pLearn42 order_lab -e "SELECT id,status,amount FROM orders WHERE id=1000042"
cdc.cmd exec shard1 mysql -ulearner -pLearn42 order_lab -e "SELECT id,status,amount FROM orders WHERE id=1000043"
```

Expect two 201 responses. Poll until the even shard shows PAID 50.00 and the odd shard shows PAID 60.00.

**Break** · Stop only the consumer. Kafka Connect continues capturing writes.

```cmd
cdc.cmd stop sync
curl.exe -i -X POST "http://127.0.0.1:8080/order/42/1000042/cancel?version=0"
```

In the source SQL session delete only the second practice order.

```sql
DELETE FROM orders WHERE id=1000043 AND customer_id=43;
SELECT id,status,version FROM orders WHERE id IN (1000042,1000043);
```

**Measure** · Run this in CMD. Wait for `LAG` to rise. With the consumer offline the group can have no active members.

```cmd
cdc.cmd exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:9092 --describe --group orders-copy
```

**Recover** · Restart the consumer, repeat the lag command and check both shards.

```cmd
cdc.cmd start sync
cdc.cmd exec shard0 mysql -ulearner -pLearn42 order_lab -e "SELECT id,status,version FROM orders WHERE id=1000042"
cdc.cmd exec shard1 mysql -ulearner -pLearn42 order_lab -e "SELECT COUNT(*) FROM orders WHERE id=1000043"
```

| State | Order 1000042 on shard0 | Order 1000043 on shard1 |
|---|---|---|
| Consumer stopped | PAID, version 0 | Present |
| Caught up | CANCELLED, version 1 | Absent |

#### 5 · Replay duplicates deliberately

Wait for zero lag. Stop the consumer and wait for the group to become inactive. Reset **only the disposable consumer group**. Keep the connector offsets and target progress intact.

```cmd
cdc.cmd stop sync
cdc.cmd exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:9092 --group orders-copy --topic shop.order_lab.orders --reset-offsets --to-earliest --execute
cdc.cmd start sync
```

Wait for zero lag again. Repeat the two SQL checks above. The cancelled order must stay cancelled and the deleted order must stay absent. Check `SELECT last_offset FROM cdc_progress;` on both shards. Their values may differ.

#### 6 · Fence writes and compare every row

1. Stop the API with `cdc.cmd stop api`. Close other writers and finish in-flight requests. In the source admin session enable read-only mode for the application. Insert one final marker as root, then block administrative writes too.

```sql
SET GLOBAL read_only=ON;
INSERT INTO orders VALUES (1000044,44,'PAID',7.00,UTC_TIMESTAMP(),0);
SET GLOBAL super_read_only=ON;
SELECT @@read_only, @@super_read_only;
SHOW BINARY LOG STATUS;
```

2. Check both flags are 1. Wait until the marker reaches shard0, both Connect states are healthy and the consumer group shows zero lag. Zero lag alone cannot prove that Connect has read the source.

```cmd
cdc.cmd exec shard0 mysql -ulearner -pLearn42 order_lab -e "SELECT id FROM orders WHERE id=1000044"
curl.exe -fsS http://127.0.0.1:8083/connectors/orders-source/status
cdc.cmd exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:9092 --describe --group orders-copy
```

3. Compare sorted exports in CMD. Check that all four exports succeed and contain rows before trusting the file comparisons.

```cmd
cdc.cmd exec -T source mysql -ulearner -pLearn42 -BN order_lab -e "SELECT * FROM orders WHERE MOD(customer_id,2)=0 ORDER BY id" > expected0.tsv
cdc.cmd exec -T source mysql -ulearner -pLearn42 -BN order_lab -e "SELECT * FROM orders WHERE MOD(customer_id,2)=1 ORDER BY id" > expected1.tsv
cdc.cmd exec -T shard0 mysql -ulearner -pLearn42 -BN order_lab -e "SELECT * FROM orders ORDER BY id" > actual0.tsv
cdc.cmd exec -T shard1 mysql -ulearner -pLearn42 -BN order_lab -e "SELECT * FROM orders ORDER BY id" > actual1.tsv
find /c /v "" actual0.tsv
find /c /v "" actual1.tsv
fc /b expected0.tsv actual0.tsv
fc /b expected1.tsv actual1.tsv
```

**Gate** · Expect 502 even rows and 500 odd rows, with both comparisons identical. Any mismatch blocks the switch. Keep writes paused and diagnose the first differing row. Never reset a shard’s progress to hide a difference.

#### 7 · Switch reads and rehearse rollback

After the gate passes, stop replication and protect both shards from writes during the rehearsal. Use CMD.

```cmd
cdc.cmd stop sync connect
cdc.cmd exec shard0 mysql -uroot -pRootLab42 -e "SET GLOBAL super_read_only=ON"
cdc.cmd exec shard1 mysql -uroot -pRootLab42 -e "SET GLOBAL super_read_only=ON"
set MODE=sharded
cdc.cmd up -d --force-recreate api
cdc.cmd logs api
```

After startup run the following checks. Fresh reads bypass Redis.

```cmd
curl.exe -i "http://127.0.0.1:8080/order/42/1000042?fresh=true"
curl.exe -i "http://127.0.0.1:8080/order/43/1000043?fresh=true"
curl.exe -i "http://127.0.0.1:8080/order/44/1000044?fresh=true"
```

Expect CANCELLED, HTTP 404 and PAID respectively. The legacy report endpoint is outside this isolated project.

**Choose one branch.** Practice rollback first if you want to test both. The read-only flags are runtime settings. Recheck them after any database restart.

<details>
<summary>A · Roll back before accepting shard writes</summary>

```cmd
cdc.cmd stop api
set MODE=single
cdc.cmd up -d --force-recreate api
cdc.cmd logs api
```

Repeat the three fresh reads. Only after they match and both shards remain fenced, reopen the source.

```cmd
cdc.cmd exec source mysql -uroot -pRootLab42 -e "SET GLOBAL super_read_only=OFF; SET GLOBAL read_only=OFF"
```

For another attempt without new writes, stop the API, fence the source again with `SET GLOBAL super_read_only=ON;`, repeat the comparisons, then repeat step 7. If source data changed, restart capture and the consumer with writable staging targets and repeat reconciliation with a new marker before switching.

</details>

<details>
<summary>B · Commit the switch and prove target ownership</summary>

Only continue from successful sharded read checks. Keep the source fenced and both sync services stopped. Reopen the targets.

```cmd
cdc.cmd exec shard0 mysql -uroot -pRootLab42 -e "SET GLOBAL super_read_only=OFF; SET GLOBAL read_only=OFF"
cdc.cmd exec shard1 mysql -uroot -pRootLab42 -e "SET GLOBAL super_read_only=OFF; SET GLOBAL read_only=OFF"
curl.exe -i -X POST "http://127.0.0.1:8080/order/43/1000143?cents=7500"
cdc.cmd exec shard1 mysql -ulearner -pLearn42 order_lab -e "SELECT id,amount FROM orders WHERE id=1000143"
cdc.cmd exec source mysql -ulearner -pLearn42 order_lab -e "SELECT COUNT(*) FROM orders WHERE id=1000143"
```

Expect HTTP 201, amount 75.00 on shard1 and zero source rows. **Rollback now requires reconciliation.** Freeze new writes, capture every target insert, update and delete since cutover, replay them back safely, and verify both full comparisons before restoring source ownership. This lab has no reverse stream.

</details>

#### 8 · Return to the original project

Run `cdc.cmd stop` to preserve the isolated experiment. To discard only its disposable data use `cdc.cmd down -v` instead. Keep the same Compose project and Kafka storage together on resume. This demo has no broker redundancy.

```cmd
set MODE=sharded
docker compose start
```

**Interview** · Why use CDC instead of the offline copier? CDC keeps the source available during most of the migration. You pay for log retention, connector operation, replay safety, reconciliation and a controlled write handoff.

[Debezium MySQL events](https://debezium.io/documentation/reference/3.2/connectors/mysql.html) · [Kafka Docker](https://kafka.apache.org/39/getting-started/docker/) · [Spring Kafka error handling](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html)

## 13 Failover and recovery

Open one drill at a time. Return the original pair to its previous roles before the next drill.

<details>
<summary>A · Controlled promotion on the original pair</summary>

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

</details>

<details>
<summary>B · Backup restore without touching the live table</summary>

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

</details>

<details>
<summary>C · Point-in-time recovery exercise</summary>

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

</details>

<details>
<summary>D · Protect each shard</summary>

| Current lab | Production requirement |
|---|---|
| Old source → old replica | Separate backup and promotion plan for this pair |
| shard0 and shard1 each have one copy | Give each shard its own replica in a different failure domain |
| Manual decision to promote | Use a tested failover controller with quorum and fencing |
| One workstation | Simulate node, network and zone loss separately |

To practice per-shard replication, use the snapshot procedure in section 6 for each shard and a dedicated fresh replica. Use unique server IDs, the shard’s own binlog coordinates and its service hostname. If a shard already has data, seed its replica from a consistent backup first. Do not start replication at today’s position on an empty follower.

</details>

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
| Where does routing live? | `OrderRouter.select` | YAML rules interpreted by the JDBC driver |
| What does the application see? | Two physical connection pools | One logical JDBC connection interface |
| Customer lookup | Choose a pool explicitly | Driver extracts the equality predicate |
| Query without customer ID | Developer must choose how to handle it | Can route to several shards and merge supported results |
| Who moves existing data? | Our copy tool | Still needs a migration plan |

**Recommendation** · Keep the manual router for this first lab. Try the driver next on the same two populated shards. The driver becomes useful when repeated routing code and multi-shard queries justify the additional dependency and SQL compatibility tests.

<details>
<summary>Optional extension · Replace the router</summary>

This is a separate configuration exercise based on the 5.5.2 driver documentation. The verified lab above uses manual routing. Make a copy of the original `pom.xml` and `OrderRouter.java` before trying the extension. Keep both shards running. The adapter exposes no per-pool metrics. Limit this exercise to the two customer-history requests for 42 and 43. The write and migration paths have not been validated with this driver.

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

**3. Replace `OrderRouter.java`** for this isolated read experiment. The driver uses the customer predicate in Hibernate’s SQL. The existing filter methods become empty so the rest of the lab compiles.

```java
package demo;

import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.stereotype.Component;

@Component
class OrderRouter extends DriverManagerDataSource {
    OrderRouter() {
        setDriverClassName("org.apache.shardingsphere.driver.ShardingSphereDriver");
        setUrl("jdbc:shardingsphere:classpath:sharding.yaml");
    }

    void select(String path) {}
    void clear() {}
    String metrics() { return ""; }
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

</details>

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

## Interview recap

| Question | Short answer |
|---|---|
| Why keep a single writer when an index solves the issue? | Each new owner adds routing, migration and recovery work. |
| How do you know a copy is complete? | Compare ownership, range checksums, final replay position and business reads. |
| How do you prove recovery? | Measure time to restore service and identify the newest surviving write. |
| What if Redis fails under peak traffic? | Bound concurrent fallback reads and shed excess load before MySQL saturates. |

## Verification

| Scope | Evidence |
|---|---|
| Local process runs | Existing Spring Boot and JPA endpoints on MySQL 8.4 with Redis, duplicate submissions, stale cancellation and the three mixed k6 profiles |
| Earlier database exercises | Million-row growth, SQL plans, replay lag, interrupted copy and controlled promotion |
| Reviewed without Docker | Compose, Maven configuration, Flyway commands, Testcontainers test source and snapshot-based replica setup |
| CDC writer tested locally | Sample Debezium JSON applied to two MySQL 8.4 instances. Verified snapshot and insert routing, updates, rollback after an invalid write, deletion and replay of older offsets |
| CDC still to verify with Docker | Kafka broker, Debezium snapshot and live events, Spring Kafka listener, full cutover and rollback |
| Further exercises | Hot-customer benchmark, dashboards, restore and optional ShardingSphere |

The local runs used pre-seeded databases. The new Docker workflow, schema migration commands and integration tests still need an end-to-end run on a Docker host.

[Spring Boot database initialization](https://docs.spring.io/spring-boot/3.4/how-to/data-initialization.html) · [Flyway target](https://documentation.red-gate.com/fd/flyway-target-setting-277579044.html) · [Testcontainers MySQL](https://java.testcontainers.org/modules/databases/mysql/)

**Further reading** · [Spring Data JPA entity state](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html) · [Spring routing data source](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/datasource/lookup/AbstractRoutingDataSource.html)

**References** · [MySQL file-position replication](https://dev.mysql.com/doc/refman/8.4/en/replication-howto.html) · [Partition pruning](https://dev.mysql.com/doc/refman/8.4/en/partitioning-pruning.html) · [ShardingSphere JDBC driver](https://shardingsphere.apache.org/document/5.5.2/en/user-manual/shardingsphere-jdbc/yaml-config/jdbc-driver/) · [Sharding rules](https://shardingsphere.apache.org/document/5.5.2/en/user-manual/shardingsphere-jdbc/yaml-config/rules/sharding/)

[MySQL failover](https://dev.mysql.com/doc/refman/8.4/en/replication-solutions-switch.html) · [Binary log recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery-binlog.html) · [Debezium MySQL](https://debezium.io/documentation/reference/stable/connectors/mysql.html) · [Prometheus](https://prometheus.io/docs/prometheus/latest/getting_started/) · [Grafana](https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/)

