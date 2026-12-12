# 004 · Distributed locking with Redis

[Use case](#use-case) · [Design](#design) · [Build](#build) · [Run](#run) · [Experiment](#experiment) · [Review](#review)

## Use case

**Can two application instances reject overlapping transfers early and still protect balances if a Redis lease expires?**

A starts with 100 RON, B with 50 and C with 0. Transfer 25 from A to B. The only valid committed result for this request is **75 / 75 / 0**, with one transfer receipt. A failure leaves **100 / 50 / 0** and no receipt. Total funds must stay at 150. A correct total alone cannot prove that the right accounts were charged.

| Account | Before | After debit, inside transaction | After credit | After rollback instead |
|---|---:|---:|---:|---:|
| A · 1 | 100 | 75 | 75 | 100 |
| B · 2 | 50 | 50 | 75 | 50 |
| C · 3 | 0 | 0 | 0 | 0 |

### Two JVMs and one shared gate

Each JVM has its own memory. A Java synchronized block only coordinates threads in one JVM. Both instances use Redis keys for the individual accounts so 1 → 2 and 1 → 3 contend on account 1. A key for the pair alone would miss this overlap.

1. Acquire the lower ID with the equivalent of `SET bank:account:1 token NX PX 15000`.
2. Acquire the higher ID. If busy, release the first and return 409.
3. Execute a separate transactional Spring bean. MySQL locks both rows and rechecks funds.
4. After commit or rollback, release in reverse order only if the stored token still matches.

The 15-second lease limits stale locks after a crash. It can expire during a pause, network delay or failover. A UUID proves ownership for release and cannot fence off a stale writer. MySQL remains responsible for money safety. For a single MySQL database the row locks alone are usually simpler. Add this gate when rejecting work early across instances is useful.

## Design

```mermaid
classDiagram
    TransferController ..> Transfer : validates
    TransferController --> RedisGate
    RedisGate --> StringRedisTemplate : leases
    RedisGate --> TransferService : calls proxy
    TransferService --> Accounts : loads
    Accounts ..> Account : manages
    TransferService --> Account : debit and credit
    TransferService --> JdbcTemplate : inserts receipt
```

```mermaid
erDiagram
    ACCOUNTS ||--o{ TRANSFERS : sends
    ACCOUNTS ||--o{ TRANSFERS : receives
    ACCOUNTS {
        bigint id PK
        decimal balance
        varchar label
    }
    TRANSFERS {
        varchar request_id PK
        bigint src FK
        bigint dst FK
        decimal amount
    }
```

```mermaid
sequenceDiagram
    participant T as Teller 1
    participant U as Teller 2
    participant R as Redis
    participant D as MySQL
    T->>R: Acquire accounts 1 and 2
    T->>D: Lock rows and check funds
    U->>R: Try account 1
    R-->>U: Busy
    T->>D: Commit transfer
    T->>R: Compare token and delete
```

## Build

Start with an empty folder named `004_Redis_Locking`. The ZIP already contains every file below. To practice from scratch, create each path in order. Alternatively use Spring Initializr with Gradle Groovy, Java 21, group bank, then replace the generated files with these and remove any extra main class. No other lab is required.

Use Docker Desktop with Compose v2 and Bash (Git Bash on Windows). Run commands from this project's root. The first build downloads images and dependencies. Read Mermaid blocks in GitHub or a compatible Markdown preview.

### Step 1 · settings.gradle

`settings.gradle`

Each folder is a separate Gradle build. Open this folder in IntelliJ and choose JDK 21 as the Gradle JVM.

```groovy
rootProject.name = 'bank-4'
```

### Step 2 · build.gradle

`build.gradle`

The Boot dependency platform aligns library versions. JPA includes JDBC. Flyway needs its MySQL module in addition to the driver.

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.16'
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }
}

repositories { mavenCentral() }

dependencies {
    implementation platform(org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES)
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.flywaydb:flyway-core'
    runtimeOnly 'org.flywaydb:flyway-mysql'
    runtimeOnly 'com.mysql:mysql-connector-j'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
}

tasks.named('bootJar') { archiveFileName = 'bank.jar' }
```

### Step 3 · Dockerfile

`Dockerfile`

Gradle builds one executable JAR. The runtime only needs Java 21. Docker users can skip installing Gradle locally.

```dockerfile
FROM gradle:8.14.3-jdk21 AS build
WORKDIR /home/gradle
COPY --chown=gradle:gradle build.gradle settings.gradle ./
COPY --chown=gradle:gradle src ./src
RUN gradle --no-daemon bootJar

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /home/gradle/build/libs/bank.jar app.jar
USER 10001
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Step 4 · compose.yaml

`compose.yaml`

Each lab has its own volume and loopback ports. Credentials are disposable local examples. The app waits for infrastructure health checks.

```yaml
name: banklab4
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: bank
      MYSQL_USER: lab
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: localroot
    ports:
      - "127.0.0.1:3314:3306"
    volumes:
      - data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysql -h127.0.0.1 -ulab -plabpass bank -e 'SELECT 1'"]
      interval: 3s
      timeout: 3s
      retries: 40
  redis:
    image: redis:7.4-alpine
    ports:
      - "127.0.0.1:6384:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 2s
      timeout: 2s
      retries: 20
  app:
    build: .
    ports:
      - "127.0.0.1:8084:8080"
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      SERVER_PORT: 8080
      LAB_DELAY_MS: ${LAB_DELAY_MS:-0}
      LAB_FAIL: ${LAB_FAIL:-false}
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
  peer:
    build: .
    ports:
      - "127.0.0.1:8094:8080"
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      REDIS_HOST: redis
      REDIS_PORT: 6379
      SERVER_PORT: 8080
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
volumes:
  data:
```

### Step 5 · application.yml

`src/main/resources/application.yml`

Docker overrides the host defaults. Flyway creates the tables and Hibernate verifies the mapping. Disabled TLS and fault injection belong only in this isolated lab.

```yaml
server:
  port: ${SERVER_PORT:8084}
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3314}/bank?sslMode=DISABLED&allowPublicKeyRetrieval=true
    username: lab
    password: labpass
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    show-sql: true
  flyway:
    enabled: true
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6384}
      timeout: 2s
      connect-timeout: 2s
lab:
  delay-ms: ${LAB_DELAY_MS:0}
  fail: ${LAB_FAIL:false}
```

### Step 6 · V1__bank.sql

`src/main/resources/db/migration/V1__bank.sql`

All amounts are RON. A unique request ID prevents a second committed debit with the same key. The database checks individual rows. The service must conserve the total across rows.

```sql
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY,
    balance DECIMAL(19,2) NOT NULL CHECK (balance >= 0),
    label VARCHAR(30) NOT NULL
) ENGINE=InnoDB;

CREATE TABLE transfers (
    request_id VARCHAR(64) CHARACTER SET ascii COLLATE ascii_bin PRIMARY KEY,
    src BIGINT NOT NULL,
    dst BIGINT NOT NULL,
    amount DECIMAL(19,2) NOT NULL CHECK (amount > 0),
    CHECK (src <> dst),
    FOREIGN KEY (src) REFERENCES accounts(id),
    FOREIGN KEY (dst) REFERENCES accounts(id),
    INDEX ix_src_amount (src, amount)
) ENGINE=InnoDB;

INSERT INTO accounts(id, balance, label) VALUES
    (1, 100.00, 'A'), (2, 50.00, 'B'), (3, 0.00, 'C');
```

### Step 7 · BankApplication.java

`src/main/java/bank/BankApplication.java`

Keep all classes in bank so component scanning finds them.

```java
package bank;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BankApplication {
    public static void main(String[] args) {
        SpringApplication.run(BankApplication.class, args);
    }
}
```

### Step 8 · Transfer.java

`src/main/java/bank/Transfer.java`

The controller validates the JSON before the service starts. BigDecimal prevents binary floating point rounding in the balance calculation.

```java
package bank;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

public record Transfer(
    @NotNull @Pattern(regexp = "[A-Za-z0-9_-]{1,64}") String requestId,
    @Positive long source,
    @Positive long target,
    @NotNull @DecimalMin("0.01") @Digits(integer = 17, fraction = 2) BigDecimal amount
) {}
```

### Step 9 · Account.java

`src/main/java/bank/Account.java`

Only the columns used by this entity are mapped. A managed entity is tracked until commit. Account enforces the debit rule after the service locks the row.

```java
package bank;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "accounts")
public class Account {
    @Id
    private Long id;
    private BigDecimal balance;

    protected Account() {}

    void debit(BigDecimal amount) {
        if (balance.compareTo(amount) < 0) {
            throw new IllegalStateException("Insufficient funds");
        }
        balance = balance.subtract(amount);
    }

    void credit(BigDecimal amount) {
        balance = balance.add(amount);
    }
}
```

### Step 10 · Accounts.java

`src/main/java/bank/Accounts.java`

The redeclared lookup asks Hibernate for an exclusive row lock. Execute it inside the same transaction as the update.

```java
package bank;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.Lock;

public interface Accounts extends JpaRepository<Account, Long> {
    @Override
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<Account> findById(Long id);
}
```

### Step 11 · TransferService.java

`src/main/java/bank/TransferService.java`

The Spring proxy opens a transaction before send and commits after the method returns. JpaTransactionManager shares the same datasource connection with JdbcTemplate. Flush sends SQL without committing. A runtime exception rolls back both balances and the receipt. The delay widens the race window for this exercise only.

```java
package bank;

import java.util.NoSuchElementException;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.*;

@Service
public class TransferService {
    private final Accounts accounts;
    private final JdbcTemplate jdbc;

    @Value("${lab.delay-ms}")
    private long delay;

    @Value("${lab.fail}")
    private boolean fail;

    public TransferService(Accounts accounts, JdbcTemplate jdbc) {
        this.accounts = accounts;
        this.jdbc = jdbc;
    }

    @Transactional(isolation = Isolation.READ_COMMITTED)
    public void send(Transfer t) {
        long a = t.source(), b = t.target();
        if (a == b) throw new IllegalArgumentException("Same account");

        Account low = load(Math.min(a, b));
        Account high = load(Math.max(a, b));
        Account from = a < b ? low : high;
        Account to = a < b ? high : low;

        if (delay > 0) {
            try {
                Thread.sleep(delay);
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                throw new IllegalStateException("Interrupted", ex);
            }
        }

        from.debit(t.amount());
        if (fail) {
            accounts.flush();
            throw new IllegalStateException("Simulated failure");
        }
        to.credit(t.amount());
        accounts.flush();
        jdbc.update("INSERT INTO transfers(request_id, src, dst, amount) VALUES (?,?,?,?)",
                t.requestId(), a, b, t.amount());
    }

    private Account load(long id) {
        return accounts.findById(id).orElseThrow(NoSuchElementException::new);
    }
}
```

### Step 12 · RedisGate.java

`src/main/java/bank/RedisGate.java`

The gate runs outside the database transaction. A second acquisition failure still releases the first key. The separate service bean finishes commit or rollback before control returns to the gate. The Lua script compares and deletes atomically.

```java
package bank;

import java.time.Duration;
import java.util.List;
import java.util.UUID;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Service;

@Service
public class RedisGate {
    private static final Logger log = LoggerFactory.getLogger(RedisGate.class);
    private static final DefaultRedisScript<Long> RELEASE = new DefaultRedisScript<>(
        "if redis.call('get',KEYS[1]) == ARGV[1] then " +
        "return redis.call('del',KEYS[1]) else return 0 end", Long.class);

    private final StringRedisTemplate redis;
    private final TransferService service;

    public RedisGate(StringRedisTemplate redis, TransferService service) {
        this.redis = redis;
        this.service = service;
    }

    public void send(Transfer t) {
        long a = t.source(), b = t.target();
        if (a == b) throw new IllegalArgumentException("Same account");
        String first = "bank:account:" + Math.min(a, b);
        String second = "bank:account:" + Math.max(a, b);
        String token = UUID.randomUUID().toString();
        acquire(first, token);
        try {
            acquire(second, token);
            try {
                service.send(t);
            } finally {
                release(second, token);
            }
        } finally {
            release(first, token);
        }
    }

    private void acquire(String key, String token) {
        if (!Boolean.TRUE.equals(redis.opsForValue()
                .setIfAbsent(key, token, Duration.ofSeconds(15)))) {
            throw new IllegalStateException("Account busy");
        }
    }

    private void release(String key, String token) {
        try {
            Long count = redis.execute(RELEASE, List.of(key), token);
            if (!Long.valueOf(1).equals(count)) log.warn("Lease lost for {}", key);
        } catch (RuntimeException ex) {
            log.warn("Release failed, relying on TTL for {}", key, ex);
        }
    }
}
```

### Step 13 · TransferController.java

`src/main/java/bank/TransferController.java`

The controller sees a successful return only after commit. This teaching API groups several failures under 409. A real API needs distinct error codes and replay semantics.

```java
package bank;

import jakarta.validation.Valid;
import java.util.NoSuchElementException;
import org.springframework.dao.*;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/transfers")
public class TransferController {
    private final RedisGate handler;

    public TransferController(RedisGate handler) {
        this.handler = handler;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Transfer send(@Valid @RequestBody Transfer request) {
        handler.send(request);
        return request;
    }

    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public String invalid() { return "Invalid transfer"; }

    @ExceptionHandler(NoSuchElementException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public String missing() { return "Unknown account"; }

    @ExceptionHandler({IllegalStateException.class, ConcurrencyFailureException.class,
                       DataIntegrityViolationException.class})
    @ResponseStatus(HttpStatus.CONFLICT)
    public String conflict(RuntimeException ex) {
        return ex instanceof IllegalStateException ? ex.getMessage() : "Write conflict";
    }

    @ExceptionHandler(DataAccessResourceFailureException.class)
    @ResponseStatus(HttpStatus.SERVICE_UNAVAILABLE)
    public String unavailable() { return "Storage unavailable"; }
}
```

### Step 14 · check.sh

`check.sh`

This integration smoke test uses the real API and MySQL. The duplicate request deliberately fails after the updates. Its rollback must leave exactly one receipt.

```bash
#!/usr/bin/env bash
set -eu
base=http://localhost:8084/transfers
sql() {
    docker compose exec -T mysql mysql -ulab -plabpass -N -B bank -e "$1"
}
post() {
    curl -sS -o /dev/null -w '%{http_code}' -H 'Content-Type: application/json'         -d "{\"requestId\":\"$1\",\"source\":1,\"target\":2,\"amount\":$2}" "$base"
}
state() {
    sql "SELECT CONCAT((SELECT balance FROM accounts WHERE id=1), '/', (SELECT balance FROM accounts WHERE id=2), '/', (SELECT SUM(balance) FROM accounts), '/', (SELECT COUNT(*) FROM transfers));"
}
test "$(state)" = "100.00/50.00/150.00/0" || { echo "Use a fresh lab"; exit 1; }
test "$(post demo 25)" = 201
test "$(post demo 25)" = 409
test "$(post bad 0)" = 400
test "$(post rich 90)" = 409
test "$(state)" = "75.00/75.00/150.00/1"
echo "PASS balances, duplicate rollback, validation and insufficient funds"
```

## Run

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f app
```

Wait for `Started BankApplication` and press Ctrl+C to leave the logs. On a new database run `bash check.sh` **or** perform the manual request below. The automated test consumes the same initial state.

```bash
curl -i http://localhost:8084/transfers -H 'Content-Type: application/json' \
  -d '{"requestId":"demo","source":1,"target":2,"amount":25.00}'
docker compose exec mysql mysql -ulab -plabpass bank
```

Expect HTTP 201 and the submitted fields. At the MySQL prompt check the result.

```sql
SELECT * FROM accounts ORDER BY id;
SELECT * FROM transfers;
SELECT SUM(balance) AS total FROM accounts;
exit
```

Expected balances are 75, 75 and 0, with total 150. Sending the same body again should return 409 and leave the balances unchanged. The duplicate check happens at insert time. This is duplicate prevention, not a stored response replay.

**IntelliJ option.** Stop the Compose apps with `docker compose down`, run `docker compose up -d mysql redis`, wait for health and run BankApplication in IntelliJ. Local MySQL uses port 3314. With Gradle 8.14.3 installed you can also run `gradle bootRun`. Use the full Compose setup for the experiments below.

## Experiment

**Reset only this disposable project.** The next command permanently deletes this lab's MySQL volume. Use a fresh lab for each independent experiment. A normal `docker compose down` preserves data.

### Race two tellers

```bash
docker compose down -v
LAB_DELAY_MS=5000 docker compose up -d --build
docker compose logs -f app peer
```

Wait for startup on both instances, leave the logs and paste this block into Bash. The delay occurs after loading both accounts. The first request runs in the background.

```bash
curl -sS -i http://localhost:8084/transfers -H 'Content-Type: application/json' \
  -d '{"requestId":"r1","source":1,"target":2,"amount":80}' &
first=$!
sleep 1
curl -sS -i http://localhost:8094/transfers -H 'Content-Type: application/json' \
  -d '{"requestId":"r2","source":1,"target":3,"amount":80}'
wait "$first"
docker compose exec mysql mysql -ulab -plabpass bank -e 'SELECT * FROM accounts; SELECT * FROM transfers; SELECT SUM(balance) FROM accounts;'
```

Teller 1 on 8084 holds both leases. Teller 2 on 8094 should return 409 Account busy before the first finishes. During the delay use another terminal to inspect the remaining milliseconds with `docker compose exec redis redis-cli PTTL bank:account:1`. After release expect -2 for a missing key.

**Force expiry.** Reset the disposable volume and repeat startup with `LAB_DELAY_MS=20000`. In the race block replace `sleep 1` with `sleep 16`. The peer can now acquire Redis leases while the first transaction is still open. It waits on MySQL, then sees 20 and rejects the debit. The first owner's Lua release must leave the new owner's token alone. The lease-lost warning is expected.

**Redis outage.** Run `docker compose stop redis` and submit a fresh ID. Acquisition should fail before entering the service. Expect a 5xx response and no new transfer. Restore with `docker compose start redis`. An outage during release is different because the database may already have committed. Verify the receipt before any retry. This single Redis node provides no failover guarantee.

### Check the outcome

With r1 winning, expect **20 / 130 / 0**. If r2 wins, expect **20 / 50 / 80**. Both cases require one 201, one refusal, exactly one receipt and a total of 150. Timing is illustrative. For deterministic CI use a synchronization barrier at the read boundary for optimistic tests and a lock-acquired signal for blocking tests. Never put a two-party barrier after both pessimistic lock requests.

Restore normal behavior with `LAB_DELAY_MS=0 docker compose up -d app`. For a rollback drill on a fresh lab set `LAB_FAIL=true docker compose up -d app`, wait for startup and submit the manual POST. The forced exception after flush must leave all three accounts unchanged. Restore with `LAB_FAIL=false docker compose up -d app`.

## Review

| Interview question | Short answer |
|---|---|
| Does flush make money movement permanent? | No. Commit is the boundary. |
| Why use a separate service bean? | An external call passes through Spring's transaction proxy. Self-invocation normally bypasses it. |
| Can a duplicate key prevent every retry problem? | It prevents another committed receipt and rolls back that debit. It does not replay the original response or detect a different payload early. |
| What if the transfer fails after commit? | Query the receipt by request ID before retrying. Never assume a network timeout means rollback. |

**Before real deployment** remove the delay and failure switches, externalize secrets, enable verified TLS, authenticate callers and authorize each debit. Add immutable double-entry postings, currency rules, reconciliation, durable idempotency records with payload comparison, audit logging, alerts and tested recovery. Keep external calls outside row locks. Avoid logging sensitive values. This lab omits these controls.

**Testing checklist.** Unit test exact-balance debit, insufficient funds and decimal addition. In a real MySQL integration test verify rollback after flush, simultaneous requests and duplicate IDs. Compare individual balances and receipts as well as the sum. The included shell check covers the basic API path. The concurrent and failure drills are manual.

**Troubleshooting.** If the API refuses a connection, inspect `docker compose logs app mysql`. For an occupied port stop the competing process or adjust the host mapping and test URLs. If Flyway reports a checksum mismatch, restore the original migration and add V2. Stop with `docker compose down`.

### Primary references

- [MySQL InnoDB isolation levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [Spring transactional proxies](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Data JPA locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)
- [Spring Boot 3.5 requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html)
- [Redis lease ownership and expiry](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
