# 004 · A simple Redis lock for bank transfers

[Trace](#trace) · [Design](#design) · [Build](#build) · [Run](#run) · [Experiment](#experiment) · [Review](#review)

## Trace

**Two apps try to spend 80 RON from the same 100 RON account.** App 1 sends money from A to B. App 2 tries to send money from A to C while App 1 is working.

```mermaid
flowchart TD
    A["Transfer request"] --> B{"Can we lock the source account?"}
    B -->|No| C["409 · Account busy"]:::busy
    B -->|Yes| D["Call TransferService"]
    D --> E["MySQL commits or rolls back"]
    E --> F["Release the Redis lock"]:::done
    classDef busy fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef done fill:#dcfce7,stroke:#15803d,color:#14532d
```

### The whole idea in one method

This is the method inside RedisGate. Step 13 includes the full class.

```java
public void send(Transfer transfer) {
    Lock lock = locks.obtain("account:" + transfer.getSource());

    if (!lock.tryLock()) {
        throw new IllegalStateException("Account busy");
    }

    try {
        service.send(transfer);
    } finally {
        release(lock);
    }
}
```

| Call | What it does |
|---|---|
| `obtain(...)` | Gets a lock object for the sender. No lock is held yet. |
| `tryLock()` | Attempts once. If another caller owns it, return 409 without waiting for release. |
| `service.send(...)` | Spring starts the database transaction and finishes it before returning to the gate. |
| `finally` | Always attempts release after successful acquisition, even if the transfer fails. |

### Dry run

| Step | App 1 · port 8084 | App 2 · port 8094 |
|---|---|---|
| 1 | Locks sender A | — |
| 2 | Checks A and B in MySQL | Tries to lock sender A |
| 3 | Still working | Gets 409 before touching MySQL |
| 4 | Commits A = 20, B = 130 | C stays at 0 |
| 5 | Releases A | A new attempt now sees insufficient funds |

**Scope.** Redis checks the sender only. A → B and A → C compete for the same key. A → B and B → A use different keys. MySQL still locks both rows in ascending ID order and checks the balance. This also protects funds if the Redis lease expires.

## Design

<details>
<summary>Follow the transaction in time</summary>

```mermaid
sequenceDiagram
    participant T as Teller 1
    participant U as Teller 2
    participant R as Redis
    participant D as MySQL
    T->>R: Try sender 1 and succeed
    T->>D: Lock rows and check funds
    U->>R: Try account 1
    R-->>U: Busy
    T->>D: Commit transfer
    T->>R: Release sender 1
```

</details>

<details>
<summary>See class dependencies</summary>

```mermaid
classDiagram
    TransferController ..> Transfer : validates
    TransferController --> RedisGate
    RedisGate --> RedisLockRegistry : sender lock
    RedisGate --> TransferService : calls proxy
    TransferService --> Accounts : loads
    Accounts ..> Account : manages
    TransferService --> Account : debit and credit
    TransferService --> JdbcTemplate : inserts receipt
```

</details>

<details>
<summary>See database relationships</summary>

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

</details>

## Build

**Using the ZIP?** Open this project folder in IntelliJ with JDK 21 and [run it](#run). For a from-scratch build, create an empty folder and expand the steps in order. Each step includes the relative path and complete file.

Use Docker Compose v2 and Bash from the project root. Preview this guide on GitHub for collapsible sections and Mermaid diagrams.

**Already built the previous Redis lab?** Add the Spring Integration dependency in step 02, create RedisConfig in step 12 and replace RedisGate in step 13. Keep the existing controller and transactional service. Rebuild both apps.

### Gradle

<details>
<summary>01 · settings.gradle</summary>

`settings.gradle`

Each folder is a separate Gradle build. Open this folder in IntelliJ and choose JDK 21 as the Gradle JVM.

```groovy
rootProject.name = 'bank-4'
```

</details>

<details>
<summary>02 · build.gradle</summary>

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
    implementation 'org.springframework.integration:spring-integration-redis'
}

tasks.named('bootJar') { archiveFileName = 'bank.jar' }
```

</details>

### Containers and database

<details>
<summary>03 · Dockerfile</summary>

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

</details>

<details>
<summary>04 · compose.yaml</summary>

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

</details>

<details>
<summary>05 · application.yml</summary>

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

</details>

<details>
<summary>06 · V1__bank.sql</summary>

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

</details>

### Application and domain

<details>
<summary>07 · BankApplication.java</summary>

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

</details>

<details>
<summary>08 · Transfer.java</summary>

`src/main/java/bank/Transfer.java`

The controller validates the JSON before the service starts. BigDecimal prevents binary floating point rounding in the balance calculation.

```java
package bank;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

public class Transfer {
    @NotNull
    @Pattern(regexp = "[A-Za-z0-9_-]{1,64}")
    private String requestId;

    @Positive
    private long source;

    @Positive
    private long target;

    @NotNull
    @DecimalMin("0.01")
    @Digits(integer = 17, fraction = 2)
    private BigDecimal amount;

    public Transfer() {}

    public String getRequestId() { return requestId; }
    public void setRequestId(String requestId) { this.requestId = requestId; }

    public long getSource() { return source; }
    public void setSource(long source) { this.source = source; }

    public long getTarget() { return target; }
    public void setTarget(long target) { this.target = target; }

    public BigDecimal getAmount() { return amount; }
    public void setAmount(BigDecimal amount) { this.amount = amount; }
}
```

</details>

<details>
<summary>09 · Account.java</summary>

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

</details>

<details>
<summary>10 · Accounts.java</summary>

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

</details>

### Transfer flow and tests

<details>
<summary>11 · TransferService.java</summary>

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
        long a = t.getSource(), b = t.getTarget();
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

        from.debit(t.getAmount());
        if (fail) {
            accounts.flush();
            throw new IllegalStateException("Simulated failure");
        }
        to.credit(t.getAmount());
        accounts.flush();
        jdbc.update("INSERT INTO transfers(request_id, src, dst, amount) VALUES (?,?,?,?)",
                t.getRequestId(), a, b, t.getAmount());
    }

    private Account load(long id) {
        return accounts.findById(id).orElseThrow(NoSuchElementException::new);
    }
}
```

</details>

<details>
<summary>12 · RedisConfig.java</summary>

`src/main/java/bank/RedisConfig.java`

Both apps connect to the same Redis server and use the same prefix. Spring Boot provides the connection factory. The lease lasts 15,000 milliseconds. This lab uses a fixed lease without renewal.

```java
package bank;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.integration.redis.util.RedisLockRegistry;

@Configuration
public class RedisConfig {
    @Bean
    public RedisLockRegistry redisLockRegistry(RedisConnectionFactory connection) {
        return new RedisLockRegistry(connection, "bank", 15_000L);
    }
}
```

</details>

<details>
<summary>13 · RedisGate.java</summary>

`src/main/java/bank/RedisGate.java`

Keep the transaction on TransferService. Spring Integration manages lock ownership and release. A release problem after commit must be logged separately so it does not turn a committed payment into a reported failure.

```java
package bank;

import java.util.concurrent.locks.Lock;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.integration.redis.util.RedisLockRegistry;
import org.springframework.stereotype.Service;

@Service
public class RedisGate {
    private static final Logger log = LoggerFactory.getLogger(RedisGate.class);

    private final RedisLockRegistry locks;
    private final TransferService service;

    public RedisGate(RedisLockRegistry locks, TransferService service) {
        this.locks = locks;
        this.service = service;
    }

    public void send(Transfer transfer) {
        Lock lock = locks.obtain("account:" + transfer.getSource());

        if (!lock.tryLock()) {
            throw new IllegalStateException("Account busy");
        }

        try {
            service.send(transfer);
        } finally {
            release(lock);
        }
    }

    private void release(Lock lock) {
        try {
            lock.unlock();
        } catch (RuntimeException ex) {
            log.error("Redis unlock failed. Check the transfer receipt before retrying.", ex);
        }
    }
}
```

</details>

<details>
<summary>14 · TransferController.java</summary>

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

</details>

<details>
<summary>15 · check.sh</summary>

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

</details>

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

Expected balances are 75, 75 and 0, with total 150. Sending the same body again should return 409 and leave the balances unchanged. The duplicate check happens at insert time. The API rejects duplicates without replaying the original response.

<details>
<summary>Run locally in IntelliJ</summary>

**IntelliJ option.** Stop the Compose apps with `docker compose down`, run `docker compose up -d mysql redis`, wait for health and run BankApplication in IntelliJ. Local MySQL uses port 3314. With Gradle 8.14.3 installed you can also run `gradle bootRun`. Use the full Compose setup for the experiments below.

</details>

## Experiment


**Reset only this disposable project.** The next command permanently deletes this lab's MySQL volume. Use a fresh lab for each independent experiment. A normal `docker compose down` preserves data.

<details>
<summary>Race two tellers</summary>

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

Teller 1 on 8084 holds the sender lease. Teller 2 on 8094 should return 409 Account busy before the first finishes. During the delay use another terminal to inspect the remaining milliseconds with `docker compose exec redis redis-cli PTTL bank:account:1`. After release expect -2 for a missing key.

**Force expiry.** Reset the disposable volume and repeat startup with `LAB_DELAY_MS=20000`. In the race block replace `sleep 1` with `sleep 16`. The peer can now acquire the sender lease while the first transaction is still open. It waits on MySQL, then sees 20 and rejects the debit. The first app may log an unlock error because its lease expired. Check the receipt before retrying.

**Redis outage.** Run `docker compose stop redis` and submit a fresh ID. Acquisition should fail before entering the service. Expect a 5xx response and no new transfer. Restore with `docker compose start redis`. An outage during release is different because the database may already have committed. Verify the receipt before any retry. This single Redis node provides no failover guarantee.

</details>

<details>
<summary>Check the outcome</summary>

With r1 winning, expect **20 / 130 / 0**. If r2 wins, expect **20 / 50 / 80**. Both cases require one 201, one refusal, exactly one receipt and a total of 150. Timing is illustrative. For deterministic CI use a synchronization barrier at the read boundary for optimistic tests and a lock-acquired signal for blocking tests. Never put a two-party barrier after both pessimistic lock requests.

Restore normal behavior with `LAB_DELAY_MS=0 docker compose up -d app`. For a rollback drill on a fresh lab set `LAB_FAIL=true docker compose up -d app`, wait for startup and submit the manual POST. The forced exception after flush must leave all three accounts unchanged. Restore with `LAB_FAIL=false docker compose up -d app`.

</details>

## Review


| Interview question | Short answer |
|---|---|
| Does flush make money movement permanent? | No. Commit is the boundary. |
| Why use a separate service bean? | An external call passes through Spring's transaction proxy. Self-invocation normally bypasses it. |
| Can a duplicate key prevent every retry problem? | It prevents another committed receipt and rolls back that debit. It does not replay the original response or detect a different payload early. |
| What if the transfer fails after commit? | Query the receipt by request ID before retrying. Never assume a network timeout means rollback. |

<details>
<summary>Deployment, testing and troubleshooting</summary>

**Before real deployment** remove the delay and failure switches, externalize secrets, enable verified TLS, authenticate callers and authorize each debit. Add immutable double-entry postings, currency rules, reconciliation, durable idempotency records with payload comparison, audit logging, alerts and tested recovery. Keep external calls outside row locks. Avoid logging sensitive values. This lab omits these controls.

**Testing checklist.** Unit test exact-balance debit, insufficient funds and decimal addition. In a real MySQL integration test verify rollback after flush, simultaneous requests and duplicate IDs. Compare individual balances and receipts as well as the sum. The included shell check covers the basic API path. The concurrent and failure drills are manual.

**Troubleshooting.** If the API refuses a connection, inspect `docker compose logs app mysql`. For an occupied port stop the competing process or adjust the host mapping and test URLs. If Flyway reports a checksum mismatch, restore the original migration and add V2. Stop with `docker compose down`.

</details>

### Primary references

- [MySQL InnoDB isolation levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [Spring transactional proxies](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Data JPA locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)
- [Spring Boot 3.5 requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html)
- [Redis lease ownership and expiry](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/)
- [Spring Integration Redis lock registry](https://docs.spring.io/spring-integration/reference/redis.html)
