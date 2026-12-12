# 001 · ACID and transaction isolation

[Trace](#trace) · [Design](#design) · [Build](#build) · [Run](#run) · [Experiment](#experiment) · [Review](#review)

## Trace

**What happens if the bank crashes after debiting A? Can a statement change while you are reading it?**

Move **25 RON** from A to B. C stays at zero.

```mermaid
flowchart TD
    A["A 100 · B 50"] --> B["Debit 25 and flush"]
    B --> C{"What happens next?"}
    C -->|Failure| D["Rollback · A 100 · B 50"]:::stop
    C -->|Credit and receipt| E["Commit · A 75 · B 75"]:::good
    class B wait
    classDef good fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef stop fill:#fee2e2,stroke:#be123c,color:#881337
    classDef wait fill:#fef3c7,stroke:#b45309,color:#78350f
```

**Flush sends SQL. Commit makes the transfer permanent.** If the application fails between debit and credit, rollback also undoes a flushed debit.

### What changes between two reads?

| Symptom | First read | Another transaction | Second read |
|---|---|---|---|
| Dirty read | 20 | Rolls back an uncommitted debit | 100 |
| Non-repeatable read | 100 | Commits a debit of 80 | 20 |
| Phantom read | Row 2 | Inserts matching row 3 and commits | Rows 2 and 3 |

**Predict the result.** A statement reader runs the same range query twice inside one transaction. Between reads, another session tries to insert row 3.

```mermaid
flowchart TD
    A["Read 1 · row 2"] --> B{"InnoDB isolation"}
    B -->|READ COMMITTED| C["Insert succeeds"]
    B -->|REPEATABLE READ| D["Insert succeeds"]
    B -->|SERIALIZABLE| E["Insert waits"]
    C --> F["Read 2 · rows 2 and 3"]
    D --> G["Read 2 · row 2 from snapshot"]
    E --> H["Read 2 · row 2 then commit"]
    H --> I["Insert proceeds"]
```

**Watch the writer.** The last two readers see the same rows. Only the serializable reader in this exercise makes the insert wait. Use ordinary SELECTs inside an explicit transaction for this comparison.

<details>
<summary>ACID guarantees and the isolation matrix</summary>

### Four guarantees in this transfer

| Property | Meaning | What enforces it here |
|---|---|---|
| Atomicity | Debit, credit and receipt succeed or fail together | One transaction and rollback on a runtime exception |
| Consistency | Every committed transfer preserves the business rules | Positive amount, nonnegative balance, distinct valid accounts, matching debit and credit |
| Isolation | Concurrent work has controlled visibility | InnoDB isolation level and explicit row locks |
| Durability | A committed transfer survives normal restart | InnoDB redo logging, durable flush settings and persistent storage |

The database cannot infer that the two balance changes must cancel. The service supplies that rule. A crash before commit can undo a flushed debit. After commit, a lost HTTP response can leave the caller uncertain, so reconcile by request ID.

### Isolation at a glance

| InnoDB level | Dirty read | Non-repeatable read | Phantom on two ordinary SELECTs |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | Prevented | Possible | Possible |
| REPEATABLE READ | Prevented | Prevented in a consistent snapshot | Hidden by the same snapshot |
| SERIALIZABLE | Prevented | Prevented | Prevented |


The SQL standard permits phantoms at REPEATABLE READ. InnoDB normally uses the snapshot established by the first consistent read for subsequent plain reads at that level. Locking reads and writes can see newer data. At READ COMMITTED each consistent read gets a fresh snapshot. At SERIALIZABLE inside an explicit multi-statement transaction, ordinary reads act as shared locking reads. An indexed range can then block inserts into its gaps. A standalone autocommit SELECT cannot hold that protection across requests.

The Java transfer uses SERIALIZABLE plus explicit write locks to avoid shared-to-exclusive upgrades. The separate SQL exercise isolates the effect of the level alone.

</details>

## Design

<details>
<summary>Follow the transaction in time</summary>

```mermaid
sequenceDiagram
    participant T as Teller 1
    participant D as MySQL
    T->>D: Lock both accounts
    T->>D: Flush debit of 25
    alt Failure injected
        T->>D: Roll back
        D-->>T: A 100 and B 50
    else Success
        T->>D: Credit B and insert receipt
        T->>D: Commit
        D-->>T: A 75 and B 75
    end
```

</details>

<details>
<summary>See class dependencies</summary>

```mermaid
classDiagram
    TransferController ..> Transfer : validates
    TransferController --> TransferService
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

### Gradle

<details>
<summary>01 · settings.gradle</summary>

`settings.gradle`

Each folder is a separate Gradle build. Open this folder in IntelliJ and choose JDK 21 as the Gradle JVM.

```groovy
rootProject.name = 'bank-1'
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
name: banklab1
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: bank
      MYSQL_USER: lab
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: localroot
    ports:
      - "127.0.0.1:3311:3306"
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
      - "127.0.0.1:8081:8080"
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

</details>

<details>
<summary>05 · application.yml</summary>

`src/main/resources/application.yml`

Docker overrides the host defaults. Flyway creates the tables and Hibernate verifies the mapping. Disabled TLS and fault injection belong only in this isolated lab.

```yaml
server:
  port: ${SERVER_PORT:8081}
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3311}/bank?sslMode=DISABLED&allowPublicKeyRetrieval=true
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

    @Transactional(isolation = Isolation.SERIALIZABLE)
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
<summary>12 · TransferController.java</summary>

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

</details>

<details>
<summary>13 · check.sh</summary>

`check.sh`

This integration smoke test uses the real API and MySQL. The duplicate request deliberately fails after the updates. Its rollback must leave exactly one receipt.

```bash
#!/usr/bin/env bash
set -eu
base=http://localhost:8081/transfers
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
curl -i http://localhost:8081/transfers -H 'Content-Type: application/json' \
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

**IntelliJ option.** Stop the Compose apps with `docker compose down`, run `docker compose up -d mysql`, wait for health and run BankApplication in IntelliJ. Local MySQL uses port 3311. With Gradle 8.14.3 installed you can also run `gradle bootRun`. Use the full Compose setup for the experiments below.

</details>

## Experiment


**Reset only this disposable project.** The next command permanently deletes this lab's MySQL volume. Use a fresh lab for each independent experiment. A normal `docker compose down` preserves data.

<details>
<summary>1. Fail between debit and credit</summary>

```bash
docker compose down -v
LAB_FAIL=true docker compose up -d --build
docker compose logs -f app
```

After startup leave logs with Ctrl+C. Repeat the manual POST. Expect 409 with Simulated failure. Check the tables again. SQL logs show an UPDATE, yet A still holds 100 and there is no receipt. Reset the switch with `LAB_FAIL=false docker compose up -d app`. Wait for startup, then run `bash check.sh`. Restart MySQL with `docker compose restart mysql`, wait for health and verify the committed 75 / 75 / 0. This checks persistence across a restart. It cannot certify power-loss durability or disaster recovery.

</details>

<details>
<summary>2. Open two independent database sessions</summary>

For the SQL labs use dedicated scratch tables so the banking records remain intact. In two terminals run the following command separately.

```bash
docker compose exec mysql mysql -ulab -plabpass bank
```

In B, once, create the tables. Keep autocommit enabled outside the explicit transactions. Use distinct sessions and run each numbered step in order.

```sql
CREATE TABLE probe (id INT PRIMARY KEY, balance INT) ENGINE=InnoDB;
INSERT INTO probe VALUES (1,100);
CREATE TABLE statement_probe (id INT PRIMARY KEY, amount INT, INDEX ix_amount(amount)) ENGINE=InnoDB;
INSERT INTO statement_probe VALUES (1,5),(2,50);
SELECT CONNECTION_ID(), @@transaction_isolation, @@autocommit;
```

</details>

<details>
<summary>3. Dirty read</summary>

| Step | A | B |
|---|---|---|
| 1 | `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;` | |
| 2 | `START TRANSACTION;` | |
| 3 | | `START TRANSACTION; UPDATE probe SET balance=20 WHERE id=1;` |
| 4 | `SELECT balance FROM probe WHERE id=1;` → 20 | |
| 5 | | `ROLLBACK;` |
| 6 | `SELECT balance FROM probe WHERE id=1; COMMIT;` → 100 | |

Repeat with READ COMMITTED. A sees 100 both times because B never committed.

</details>

<details>
<summary>4. Non-repeatable read</summary>

| Step | A | B |
|---|---|---|
| 1 | | `UPDATE probe SET balance=100 WHERE id=1;` |
| 2 | `SET TRANSACTION ISOLATION LEVEL READ COMMITTED; START TRANSACTION;` | |
| 3 | `SELECT balance FROM probe WHERE id=1;` → 100 | |
| 4 | | `UPDATE probe SET balance=20 WHERE id=1;` |
| 5 | `SELECT balance FROM probe WHERE id=1; COMMIT;` → 20 | |

Repeat from step 1 with REPEATABLE READ. B commits, but A still reads 100. A new transaction sees 20. With SERIALIZABLE, B waits at step 4. Continue in A before the lock timeout, then B finishes.

</details>

<details>
<summary>5. Phantom read and SERIALIZABLE</summary>

| Step | A | B |
|---|---|---|
| 1 | | `DELETE FROM statement_probe WHERE id=3;` |
| 2 | `SET TRANSACTION ISOLATION LEVEL READ COMMITTED; START TRANSACTION;` | |
| 3 | `SELECT id FROM statement_probe WHERE amount >= 10 ORDER BY id;` → 2 | |
| 4 | | `INSERT INTO statement_probe VALUES (3,25);` |
| 5 | `SELECT id FROM statement_probe WHERE amount >= 10 ORDER BY id;` | |
| 6 | `COMMIT;` | |

Repeat **from step 1** replacing the level in step 2. SET TRANSACTION applies to the next transaction only. If B waits, leave its terminal alone and finish steps 5 and 6 immediately in A.

| Level | A at step 5 | B at step 4 |
|---|---|---|
| READ COMMITTED | 2 and 3 | Completes |
| REPEATABLE READ | 2 | Completes, snapshot hides 3 |
| SERIALIZABLE | 2 | Waits until A commits |

```mermaid
sequenceDiagram
    participant A as Statement reader
    participant D as InnoDB
    participant B as Writer
    A->>D: SERIALIZABLE range read
    D-->>A: Row 2 and shared range locks
    B->>D: Insert row 3
    Note over B,D: Insert waits
    A->>D: Read again then commit
    D-->>B: Insert completes
```

The optimizer may scan more rows than expected on this small table. Check `EXPLAIN SELECT id FROM statement_probe WHERE amount >= 10;`. Broader scans can increase the locked region. Choose SERIALIZABLE when the invariant requires it and measure contention. For a known account, a targeted locking read is often enough.

Clean up in B after both sessions finish with `DROP TABLE statement_probe, probe;`. For a Java variant, change the annotation to `Isolation.REPEATABLE_READ` or `Isolation.READ_COMMITTED` and rebuild. The explicit write locks remain, so use the SQL exercises to observe ordinary reads without those locks.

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
