# 003 · Pessimistic locking

[Use case](#use-case) · [Design](#design) · [Build](#build) · [Run](#run) · [Experiment](#experiment) · [Review](#review)

## Use case

**How can the second teller wait and check the new balance before approving a payment?**

A starts with 100 RON, B with 50 and C with 0. Transfer 25 from A to B. The only valid committed result for this request is **75 / 75 / 0**, with one transfer receipt. A failure leaves **100 / 50 / 0** and no receipt. Total funds must stay at 150. A correct total alone cannot prove that the right accounts were charged.

| Account | Before | After debit, inside transaction | After credit | After rollback instead |
|---|---:|---:|---:|---:|
| A · 1 | 100 | 75 | 75 | 100 |
| B · 2 | 50 | 50 | 75 | 50 |
| C · 3 | 0 | 0 | 0 | 0 |

### Why the second teller waits

A plain read can give two tellers the same old balance. The repository requests the equivalent of the following lookup inside a transaction.

```sql
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
```

The second locking read waits for the first transaction to finish. It then sees 20 RON and refuses the 80 RON debit. A normal snapshot reader may still see an older committed balance. Both directions acquire the lower ID first, so A → B and B → A request locks in the same order. This reduces deadlocks. Other indexes, foreign keys and other code paths can still introduce cycles.

## Design

```mermaid
classDiagram
    TransferController ..> Transfer : validates
    TransferController --> TransferService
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
    participant D as MySQL
    T->>D: Lock A then B
    U->>D: Request lock on A
    Note over U,D: Second teller waits
    T->>D: Commit A at 20 and release
    D-->>U: A now holds 20
    U->>D: Reject 80 and roll back
```

## Build

Start with an empty folder named `003_Pessimistic_Locking`. The ZIP already contains every file below. To practice from scratch, create each path in order. Alternatively use Spring Initializr with Gradle Groovy, Java 21, group bank, then replace the generated files with these and remove any extra main class. No other lab is required.

Use Docker Desktop with Compose v2 and Bash (Git Bash on Windows). Run commands from this project's root. The first build downloads images and dependencies. Read Mermaid blocks in GitHub or a compatible Markdown preview.

### Step 1 · settings.gradle

`settings.gradle`

Each folder is a separate Gradle build. Open this folder in IntelliJ and choose JDK 21 as the Gradle JVM.

```groovy
rootProject.name = 'bank-3'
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
name: banklab3
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: bank
      MYSQL_USER: lab
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: localroot
    ports:
      - "127.0.0.1:3313:3306"
    volumes:
      - data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysql -h127.0.0.1 -ulab -plabpass bank -e 'SELECT 1'"]
      interval: 3s
      timeout: 3s
      retries: 40
  app:
    build: .
    ports:
      - "127.0.0.1:8083:8080"
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      SERVER_PORT: 8080
      LAB_DELAY_MS: ${LAB_DELAY_MS:-0}
      LAB_FAIL: ${LAB_FAIL:-false}
    depends_on:
      mysql:
        condition: service_healthy
volumes:
  data:
```

### Step 5 · application.yml

`src/main/resources/application.yml`

Docker overrides the host defaults. Flyway creates the tables and Hibernate verifies the mapping. Disabled TLS and fault injection belong only in this isolated lab.

```yaml
server:
  port: ${SERVER_PORT:8083}
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3313}/bank?sslMode=DISABLED&allowPublicKeyRetrieval=true
    username: lab
    password: labpass
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
    show-sql: true
  flyway:
    enabled: true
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

### Step 12 · TransferController.java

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
    private final TransferService handler;

    public TransferController(TransferService handler) {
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

### Step 13 · check.sh

`check.sh`

This integration smoke test uses the real API and MySQL. The duplicate request deliberately fails after the updates. Its rollback must leave exactly one receipt.

```bash
#!/usr/bin/env bash
set -eu
base=http://localhost:8083/transfers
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
curl -i http://localhost:8083/transfers -H 'Content-Type: application/json' \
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

**IntelliJ option.** Stop the Compose apps with `docker compose down`, run `docker compose up -d mysql`, wait for health and run BankApplication in IntelliJ. Local MySQL uses port 3313. With Gradle 8.14.3 installed you can also run `gradle bootRun`. Use the full Compose setup for the experiments below.

## Experiment

**Reset only this disposable project.** The next command permanently deletes this lab's MySQL volume. Use a fresh lab for each independent experiment. A normal `docker compose down` preserves data.

### Race two tellers

```bash
docker compose down -v
LAB_DELAY_MS=5000 docker compose up -d --build
docker compose logs -f app
```

Wait for startup, leave the logs and paste this block into Bash. The delay occurs after loading both accounts. The first request runs in the background.

```bash
curl -sS -i http://localhost:8083/transfers -H 'Content-Type: application/json' \
  -d '{"requestId":"r1","source":1,"target":2,"amount":80}' &
first=$!
sleep 1
curl -sS -i http://localhost:8083/transfers -H 'Content-Type: application/json' \
  -d '{"requestId":"r2","source":1,"target":3,"amount":80}'
wait "$first"
docker compose exec mysql mysql -ulab -plabpass bank -e 'SELECT * FROM accounts; SELECT * FROM transfers; SELECT SUM(balance) FROM accounts;'
```

Teller 2 waits for the first lock to clear, then loads A at 20. The lab delay also runs for teller 2, so the pair takes roughly ten seconds. Expect 201 followed by 409 with Insufficient funds.

**See the lock directly.** Open two MySQL prompts as shown in Run.

| Step | A | B |
|---|---|---|
| 1 | `START TRANSACTION; SELECT * FROM accounts WHERE id=1 FOR UPDATE;` | |
| 2 | | `START TRANSACTION; SELECT * FROM accounts WHERE id=1 FOR UPDATE;` |
| 3 | `ROLLBACK;` | Query resumes |
| 4 | | `ROLLBACK;` |

Repeat with `SET SESSION innodb_lock_wait_timeout=3;` in B before step 2. Hold A for five seconds. B should get error 1205. Roll back both sessions explicitly. A lock timeout can roll back just the failed statement. In Spring, propagate the failure out of the service so the entire transaction rolls back. Retry deadlock victims only in a fresh transaction with bounded backoff.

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
