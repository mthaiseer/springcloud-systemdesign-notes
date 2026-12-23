# 007 · Digital wallet with ShardingSphere and Saga

## Tools and features at a glance

| Course component | Purpose |
|---|---|
| Spring Boot, Spring MVC, Lombok | Users, wallets and transfer endpoints |
| Spring Data JPA, Jakarta Persistence | Five entities and five repositories |
| ShardingSphere JDBC, HikariCP | One logical datasource over two MySQL schemas |
| INLINE and SNOWFLAKE | Route by ID and configure distributed key generation |
| BigDecimal, pessimistic write locks | Balance changes in the Saga steps |
| SagaContext, Jackson, Map | Carry transfer details between steps |
| SagaStepFactory, SagaOrchestratorImpl | Choose steps, record progress and attempt compensation |
| **Local lab additions** | **Purpose** |
| Java 21 · Gradle 8.14.3 | Compile at each layer and package the API |
| Docker Compose · MySQL 8.4 | One server, two schemas and one persistent volume |
| Windows CMD · curl.exe · MySQL client inside Docker | Inspect HTTP results and actual shard rows |
| kind · kubectl | Run the same image in a separate local Kubernetes cluster |

[1 Setup](#1-setup) · [2 Model](#2-model) · [3 Repositories](#3-repositories) · [4 DTOs](#4-dtos) · [5 Services](#5-services) · [6 Saga](#6-saga) · [7 Controllers](#7-controllers) · [8 Local API](#8-local-api) · [9 Docker](#9-docker) · [10 Kubernetes](#10-kubernetes) · [11 Troubleshooting](#11-troubleshooting)

**Verification** · The lab copy compiled in seven stages using the Java 21 compiler. The Compose and Kubernetes files passed YAML parsing. Gradle, live MySQL, HTTP and container results below are expected outcomes for local verification.

All 36 Java files below come from the supplied course source. Only the two database passwords are masked. The diagrams and reading checks explain the existing code.

## 1 Setup

### A · Create the lab folder

Use Windows Command Prompt in the project root. Install JDK 21, Gradle 8.14.3 and Docker Desktop with Linux containers. Install kind and kubectl for Step 10. Run commands one line at a time.

```bat
java -version
gradle -v
docker version
docker compose version
curl.exe --version
mkdir WalletLab
cd WalletLab
```

```text
WalletLab/
+-- settings.gradle
+-- build.gradle
+-- compose.yaml
+-- init.sql
+-- src/                 course files
+-- Dockerfile           Step 9
+-- compose.api.yaml     Step 9
+-- k8s-db.yaml          Step 10
+-- k8s-api.yaml         Step 10
```

### B · Add a separate lab build

The paste did not include a build or tests. The versions below are lab choices. Use a fresh folder so these files leave your course project intact.

**`settings.gradle`**

```groovy
rootProject.name = 'wallet-lab'
```

**What `-Plab` changes** · Gradle copies the Java files into `build/labJava` and applies the following compatibility edits there. The course files in `src` stay unchanged. Without this flag the original imports still cause compilation errors.

| File | Change in the generated copy |
|---|---|
| SagaInstance | Map JSON with Hibernate’s JDBC type annotation |
| UserController | Use Lombok’s logging annotation |
| TransactionRepository and TransactionService | Point both imports at the course status enum |
| SagaStepRepository | Qualify the enum name in JPQL |
| Three Saga step services | Match Spring bean names to the factory’s uppercase lookup keys |

**`build.gradle`**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.4.6'
}

repositories { mavenCentral() }
java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }

dependencies {
    implementation platform('org.springframework.boot:spring-boot-dependencies:3.4.6')
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.apache.shardingsphere:shardingsphere-jdbc:5.5.2'
    runtimeOnly 'com.mysql:mysql-connector-j'
    compileOnly 'org.projectlombok:lombok:1.18.42'
    annotationProcessor 'org.projectlombok:lombok:1.18.42'
}

tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}
tasks.named('bootJar') { archiveFileName = 'wallet.jar' }

if (project.hasProperty('lab')) {
    def generated = layout.buildDirectory.dir('labJava')
    def names = [
        'DebitSourceWalletStep.java': 'DEBIT_SOURCE_WALLET_STEP',
        'CreditDestinationWalletStep.java': 'CREDIT_DESTINATION_WALLET_STEP',
        'UpdateTransactionStatus.java': 'UPDATE_TRANSACTION_STATUS_STEP'
    ]
    def prepare = tasks.register('prepareLab', Sync) {
        from 'src/main/java'
        into generated
        filteringCharset = 'UTF-8'
        filter { String line ->
            line.replace('org.apache.calcite.model.JsonType', 'org.hibernate.type.SqlTypes')
                .replace('com.fasterxml.jackson.annotation.JsonSubTypes.Type', 'org.hibernate.annotations.JdbcTypeCode')
                .replace('@Type(JsonType.class)', '@JdbcTypeCode(SqlTypes.JSON)')
                .replace('groovy.util.logging.Slf4j', 'lombok.extern.slf4j.Slf4j')
                .replace('org.springframework.transaction.TransactionStatus', 'com.example.shardedsagawallet.entities.TransactionStatus')
                .replace('s.status = StepStatus.COMPLETED', 's.status = com.example.shardedsagawallet.entities.StepStatus.COMPLETED')
        }
        names.each { fileName, key ->
            filesMatching("**/" + fileName) {
                filter { String line -> line.trim() == '@Service' ? '@Service("' + key + '")' : line }
            }
        }
    }
    sourceSets.main.java.setSrcDirs([generated])
    tasks.named('compileJava') { dependsOn prepare }
    def host = project.hasProperty('containerDb') ? 'mysql' : 'localhost'
    tasks.named('processResources') {
        inputs.property('dbHost', host)
        filesMatching('sharding.yml') {
            filter { String line ->
                line.replace('localhost:3306', host + ':3306')
                    .replace('username: root', 'username: walletlab')
                    .replace('<redacted>', 'localDemo42')
            }
        }
    }
}
```

```bat
gradle wrapper --gradle-version 8.14.3
gradlew.bat -Plab tasks --all | findstr /I "prepareLab bootJar bootRun"
```

**Pass** · All three task names appear. The demo credentials end up in the lab JAR. Keep it local and use only fictitious funds.

### C · Create the two schemas

```text
CMD or Spring Boot
        |
 localhost:3306
        |
 +------v----------------------+
 | mysql:8.4                   |
 |   shardwallet1  even keys   |
 |   shardwallet2  odd keys    |
 +-----------------------------+
```

**`init.sql`** · Run once on first initialization. Create physical tables before ShardingSphere reads metadata. IDs 100 and 101 provide predictable routing for the first transfer.

```sql
CREATE DATABASE shardwallet1;
CREATE DATABASE shardwallet2;
CREATE USER 'walletlab'@'%' IDENTIFIED BY 'localDemo42';
GRANT SELECT, INSERT, UPDATE, DELETE ON shardwallet1.* TO 'walletlab'@'%';
GRANT SELECT, INSERT, UPDATE, DELETE ON shardwallet2.* TO 'walletlab'@'%';

USE shardwallet1;
CREATE TABLE `user` (
    id BIGINT PRIMARY KEY, name VARCHAR(255), email VARCHAR(255)
);
CREATE TABLE wallet (
    id BIGINT PRIMARY KEY, user_id BIGINT NOT NULL,
    is_active BOOLEAN NOT NULL, balance DECIMAL(19,2) NOT NULL,
    INDEX by_owner (user_id)
);
CREATE TABLE `transaction` (
    id BIGINT PRIMARY KEY, from_wallet_id BIGINT NOT NULL,
    to_wallet_id BIGINT NOT NULL, amount DECIMAL(19,2) NOT NULL,
    status VARCHAR(32), transaction_type VARCHAR(32),
    description VARCHAR(255), saga_instance_id BIGINT
);
CREATE TABLE saga_instance (
    id BIGINT PRIMARY KEY, status VARCHAR(32) NOT NULL,
    context JSON, current_step VARCHAR(128)
);
CREATE TABLE saga_step (
    id BIGINT PRIMARY KEY, saga_instance_id BIGINT NOT NULL,
    step_name VARCHAR(128) NOT NULL, status SMALLINT NOT NULL,
    error_message VARCHAR(255), step_data JSON,
    INDEX by_saga (saga_instance_id)
);
CREATE TABLE shardwallet2.`user` LIKE shardwallet1.`user`;
CREATE TABLE shardwallet2.wallet LIKE shardwallet1.wallet;
CREATE TABLE shardwallet2.`transaction` LIKE shardwallet1.`transaction`;
CREATE TABLE shardwallet2.saga_instance LIKE shardwallet1.saga_instance;
CREATE TABLE shardwallet2.saga_step LIKE shardwallet1.saga_step;
INSERT INTO shardwallet1.`user` VALUES (100,'Alice','alice@example.test');
INSERT INTO shardwallet2.`user` VALUES (101,'Bob','bob@example.test');
```

**`compose.yaml`**

```yaml
name: walletlab
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: disposableRoot42
    ports:
      - "127.0.0.1:3306:3306"
    volumes:
      - data:/var/lib/mysql
      - ./init.sql:/docker-entrypoint-initdb.d/01-init.sql:ro
    healthcheck:
      test: ["CMD", "mysql", "-h127.0.0.1", "-uwalletlab", "-plocalDemo42", "-e", "SELECT id FROM shardwallet2.user WHERE id=101"]
      interval: 5s
      timeout: 4s
      retries: 36
volumes:
  data:
```

```bat
docker compose config --quiet
docker compose up -d --wait mysql
docker compose ps
set "DB=docker compose exec -T mysql mysql -uwalletlab -plocalDemo42"
%DB% -e "SHOW TABLES FROM shardwallet1; SHOW TABLES FROM shardwallet2;"
%DB% -e "SELECT * FROM shardwallet1.user UNION ALL SELECT * FROM shardwallet2.user;"
```

**Pass** · MySQL is healthy, each schema has five tables, and the query returns Alice and Bob. Keep this CMD window open. The `DB` variable lasts only in the current window.

### D · Add the course files

Create the files below in order. The lab uses a runtime override of `ddl-auto=none` because the SQL above already created both sets of tables.

```text
src/main/
+-- resources/
|   +-- application.properties
|   +-- sharding.yml
+-- java/com/example/shardedsagawallet/
    +-- ShardedsagawalletApplication.java
    +-- entities/
    +-- repositories/
    +-- dtos/
    +-- services/
    |   +-- saga/
    |       +-- steps/
    +-- config/
    +-- controllers/
```

### Connect through one JDBC driver

```text
           +--------------------------+
           | Spring Data JPA          |
           +--------------------------+
                        |
           +--------------------------+
           | ShardingSphereDriver     |
           | reads sharding.yml       |
           +--------------------------+
                 /             \
     +----------------+    +----------------+
     | shardwallet1   |    | shardwallet2   |
     | even keys      |    | odd keys       |
     +----------------+    +----------------+
            MySQL on localhost:3306
```

Both URLs point to the same MySQL server. The schema name changes. Hibernate is configured with `ddl-auto=update`.

**`src/main/resources/application.properties`**

```properties
spring.application.name=shardedsagawallet

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

spring.datasource.url=jdbc:shardingsphere:classpath:sharding.yml
spring.datasource.driver-class-name=org.apache.shardingsphere.driver.ShardingSphereDriver
```

### Configure both shards

Keep both `<redacted>` markers in the source for this lab. The Gradle task below substitutes disposable credentials in the build output.

**`src/main/resources/sharding.yml`**

```yaml
dataSources:
  shardwallet1:
    jdbcUrl: jdbc:mysql://localhost:3306/shardwallet1
    username: root
    password: "<redacted>"
    driverClassName: com.mysql.cj.jdbc.Driver
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource

  shardwallet2:
    jdbcUrl: jdbc:mysql://localhost:3306/shardwallet2
    username: root
    password: "<redacted>"
    driverClassName: com.mysql.cj.jdbc.Driver
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource


rules:
  - !SHARDING
    defaultDatabaseStrategy:
      standard: 
        shardingColumn: id 
        shardingAlgorithmName: db-inline
    tables:
      user: 
        actualDataNodes: shardwallet${1..2}.user
        databaseStrategy:
          standard:
            shardingColumn: id
            shardingAlgorithmName: db-inline
        keyGenerateStrategy:
          column: id
          keyGeneratorName: snowflakestrategy
      wallet:
        actualDataNodes: shardwallet${1..2}.wallet
        databaseStrategy:
          standard:
            shardingColumn: user_id
            shardingAlgorithmName: db-inline-user-id
        keyGenerateStrategy:
          column: id
          keyGeneratorName: snowflakestrategy
      transaction:
        actualDataNodes: shardwallet${1..2}.transaction
        databaseStrategy:
          standard:
            shardingColumn: id
            shardingAlgorithmName: db-inline
        keyGenerateStrategy:
          column: id
          keyGeneratorName: snowflakestrategy
      saga_instance:
        actualDataNodes: shardwallet${1..2}.saga_instance
        databaseStrategy:
          standard:
            shardingColumn: id
            shardingAlgorithmName: db-inline
        keyGenerateStrategy:
          column: id
          keyGeneratorName: snowflakestrategy
      saga_step:
        actualDataNodes: shardwallet${1..2}.saga_step
        databaseStrategy:
          standard:
            shardingColumn: id
            shardingAlgorithmName: db-inline
        keyGenerateStrategy:
          column: id
          keyGeneratorName: snowflakestrategy
    
    shardingAlgorithms:
      db-inline:
        type: INLINE
        props:
          algorithm-expression: shardwallet${id % 2 + 1}
      db-inline-user-id:
        type: INLINE
        props:
          algorithm-expression: shardwallet${user_id % 2 + 1}

    keyGenerators:
      snowflakestrategy:
        type: SNOWFLAKE
```

### Check the routing key

| Logical table | Routing column | Example key | Target |
|---|---|---:|---|
| user | id | 100 | shardwallet1 |
| wallet | user_id | 101 | shardwallet2 |
| transaction | id | 303 | shardwallet2 |
| saga_instance | id | 404 | shardwallet1 |
| saga_step | id | 505 | shardwallet2 |

For positive keys, the remainder after division by two selects the shard. The wallet uses its owner's ID. Each Saga step uses its own ID, so steps for one Saga may reside on different shards. These IDs are illustrative.

### 01 · ShardedsagawalletApplication

The root package contains the application entry point.

```text
+------------------------------+
| ShardedsagawalletApplication |
+------------------------------+
               |
             starts
               v
     +-------------------+
     | SpringApplication |
     +-------------------+
```

**`src/main/java/com/example/shardedsagawallet/ShardedsagawalletApplication.java`**

```java
package com.example.shardedsagawallet;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ShardedsagawalletApplication {

	public static void main(String[] args) {
		SpringApplication.run(ShardedsagawalletApplication.class, args);
	}

}
```

### Check 1 · Application entry point

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Continue to the next layer.

## 2 Model

Read `1` as exactly one and `0..*` as zero or more. The diagrams show logical links through scalar IDs. The source declares no JPA relationship annotations for these links.

### 02 · User

Start with the owner. Its ID is the routing key.

```text
+----------------+
|      User      |
+----------------+
| - Long id      |
| - String name  |
| - String email |
+----------------+
        |
     maps to
        v
     +------+
     | user |
     +------+
```

**`src/main/java/com/example/shardedsagawallet/entities/User.java`**

```java
package com.example.shardedsagawallet.entities;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Table(name = "user")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;

}
```

### 03 · Wallet

Several rows can share a user ID. The service later reads the first match.

```text
+--------------------------+
|          Wallet          |
+--------------------------+
| - Long id                |
| - Long userId            |
| - Boolean isActive       |
| - BigDecimal balance     |
| + hasSufficientBalance() |
| + debit()                |
| + credit()               |
+--------------------------+
             |
      userId refers to
             v
          +------+
          | User |
          +------+
```

```text
[User] 1 ------ 0..* [Wallet]   via userId
```

**`src/main/java/com/example/shardedsagawallet/entities/Wallet.java`**

```java
package com.example.shardedsagawallet.entities;

import java.math.BigDecimal;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Table(name = "wallet")
public class Wallet {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "user_id", nullable = false)
    private Long userId;

    @Column(name = "is_active", nullable = false)
    private Boolean isActive;

    @Column(name = "balance", nullable = false)
    private BigDecimal balance = BigDecimal.ZERO;

    public boolean hasSufficientBalance(BigDecimal amount) {
        return balance.compareTo(amount) >= 0;
    }

    public void debit(BigDecimal amount) {
        if (!hasSufficientBalance(amount)) {
            throw new IllegalArgumentException("Insufficient balance");
        }
        balance = balance.subtract(amount);
    }

    public void credit(BigDecimal amount) {
        balance = balance.add(amount);
    }
}
```

### 04 · TransactionStatus

Track the business result separately from Saga progress.

```text
  +-------------------+
  | TransactionStatus |
  +-------------------+
  | PENDING           |
  | SUCCESS           |
  | FAILED            |
  | CANCELLED         |
  +-------------------+
            |
  stored as a string in
            v
  +--------------------+
  | transaction.status |
  +--------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/TransactionStatus.java`**

```java
package com.example.shardedsagawallet.entities;

public enum TransactionStatus {
    PENDING,
    SUCCESS,
    FAILED,
    CANCELLED
}
```

### 05 · TransactionType

The transfer service selects TRANSFER.

```text
      +-----------------+
      | TransactionType |
      +-----------------+
      | TRANSFER        |
      | DEPOSIT         |
      | WITHDRAWAL      |
      +-----------------+
               |
     stored as a string in
               v
+------------------------------+
| transaction.transaction_type |
+------------------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/TransactionType.java`**

```java
package com.example.shardedsagawallet.entities;

public enum TransactionType {
    TRANSFER,
    DEPOSIT,
    WITHDRAWAL
}
```

### 06 · Transaction

One transfer records a sender and a destination. The DTO comments and the actual wallet queries treat both values as user IDs.

```text
     +----------------------------+
     |        Transaction         |
     +----------------------------+
     | - Long id                  |
     | - Long fromWalletId        |
     | - Long toWalletId          |
     | - BigDecimal amount        |
     | - TransactionStatus status |
     | - TransactionType type     |
     | - String description       |
     | - Long sagaInstanceId      |
     +----------------------------+
                   |
                  uses
                   v
+-------------------------------------+
| TransactionStatus + TransactionType |
+-------------------------------------+
```

```text
[User] 1 ------ 0..* [Wallet]   via userId
                       | 1 as sender     | 1 as recipient
                       |                 |
                       | 0..*            | 0..*
                     +---------------------------+
                     | Transaction               |
                     | fromWalletId, toWalletId  |
                     +---------------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/Transaction.java`**

```java
package com.example.shardedsagawallet.entities;

import java.math.BigDecimal;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Table(name = "transaction")
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class Transaction {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "from_wallet_id", nullable = false)
    private Long fromWalletId;

    @Column(name = "to_wallet_id", nullable = false)
    private Long toWalletId;

    @Column(name = "amount", nullable = false)
    private BigDecimal amount;

    @Enumerated(EnumType.STRING)
    @Column(name = "status")
    private TransactionStatus status = TransactionStatus.PENDING;

    @Enumerated(EnumType.STRING)
    @Column(name = "transaction_type")
    private TransactionType type = TransactionType.TRANSFER;

    @Column(name = "description")
    private String description;

    @Column(name = "saga_instance_id")
    private Long sagaInstanceId;
    
}
```

### 07 · SagaStatus

Follow the coordinator through execution or compensation.

```text
    +--------------+
    |  SagaStatus  |
    +--------------+
    | STARTED      |
    | RUNNING      |
    | COMPLETED    |
    | FAILED       |
    | COMPENSATING |
    | COMPENSATED  |
    +--------------+
           |
       describes
           v
+----------------------+
| saga_instance.status |
+----------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/SagaStatus.java`**

```java
package com.example.shardedsagawallet.entities;

public enum SagaStatus {
    STARTED,
    RUNNING,
    COMPLETED,
    FAILED,
    COMPENSATING,
    COMPENSATED,
}
```

### 08 · SagaInstance

The service creates a transaction first and links it later. The intended flow pairs one transaction with one Saga. The repository permits multiple matches.

```text
   +----------------------+
   |     SagaInstance     |
   +----------------------+
   | - Long id            |
   | - SagaStatus status  |
   | - String context     |
   | - String currentStep |
   | + markAsStarted()    |
   | + markAsRunning()    |
   | + markAsCompleted()  |
   +----------------------+
              |
            stores
              v
+---------------------------+
| SagaStatus + context JSON |
+---------------------------+
```

```text
[User] 1 ------ 0..* [Wallet]   via userId
                       | 1 as sender     | 1 as recipient
                       |                 |
                       | 0..*            | 0..*
                     +---------------------------+
                     | Transaction               |
                     | fromWalletId, toWalletId  |
                     +---------------------------+
                                  | 0..*
                                  | 0..1 via sagaInstanceId
                     +---------------------------+
                     | SagaInstance              |
                     | status, context, step     |
                     +---------------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/SagaInstance.java`**

```java
package com.example.shardedsagawallet.entities;

import org.apache.calcite.model.JsonType;

import com.fasterxml.jackson.annotation.JsonSubTypes.Type;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Table(name = "saga_instance")
public class SagaInstance {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private SagaStatus status = SagaStatus.STARTED;

    @Type(JsonType.class)
    @Column(name = "context", columnDefinition = "json")
    private String context;

    @Column(name = "current_step")
    private String currentStep;

    public void markAsStarted() {
        this.status = SagaStatus.STARTED;
    }

    public void markAsRunning() {
        this.status = SagaStatus.RUNNING;
    }

    public void markAsCompleted() {
        this.status = SagaStatus.COMPLETED;
    }

    public void markAsFailed() {
        this.status = SagaStatus.FAILED;
    }

    public void markAsCompensating() {
        this.status = SagaStatus.COMPENSATING;
    }

    public void markAsCompensated() {
        this.status = SagaStatus.COMPENSATED;
    }
}
```

### 09 · StepStatus

Each execution step has its own lifecycle.

```text
  +--------------+
  |  StepStatus  |
  +--------------+
  | PENDING      |
  | RUNNING      |
  | COMPLETED    |
  | FAILED       |
  | COMPENSATING |
  | COMPENSATED  |
  | SKIPPED      |
  +--------------+
         |
     describes
         v
+------------------+
| saga_step.status |
+------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/StepStatus.java`**

```java
package com.example.shardedsagawallet.entities;

public enum StepStatus {
    PENDING,
    RUNNING,
    COMPLETED,
    FAILED,
    COMPENSATING,
    COMPENSATED,
    SKIPPED,
}
```

### 10 · SagaStep

One Saga may have several step rows. The step name identifies which handler ran.

```text
 +-----------------------+
 |        SagaStep       |
 +-----------------------+
 | - Long id             |
 | - Long sagaInstanceId |
 | - String stepName     |
 | - StepStatus status   |
 | - String errorMessage |
 | - String stepData     |
 | + markAsCompensated() |
 | + markAsFailed()      |
 | + markAsPending()     |
 +-----------------------+
             |
  sagaInstanceId refers to
             v
      +--------------+
      | SagaInstance |
      +--------------+
```

```text
[User] 1 ------ 0..* [Wallet]   via userId
                       | 1 as sender     | 1 as recipient
                       |                 |
                       | 0..*            | 0..*
                     +---------------------------+
                     | Transaction               |
                     | fromWalletId, toWalletId  |
                     +---------------------------+
                                  | 0..*
                                  | 0..1 via sagaInstanceId
                     +---------------------------+
                     | SagaInstance              |
                     | status, context, step     |
                     +---------------------------+
                                  | 1
                                  | 0..* via sagaInstanceId
                     +---------------------------+
                     | SagaStep                  |
                     | stepName, status          |
                     +---------------------------+
```

**`src/main/java/com/example/shardedsagawallet/entities/SagaStep.java`**

```java
package com.example.shardedsagawallet.entities;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
@Table(name = "saga_step")
public class SagaStep {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "saga_instance_id", nullable = false)
    private Long sagaInstanceId;
    
    @Column(name = "step_name", nullable = false)
    private String stepName;

    @Column(name = "status", nullable = false)
    private StepStatus status;

    @Column(name = "error_message", nullable = true)
    private String errorMessage;

    // json step data
    @Column(name = "step_data", columnDefinition = "json")
    private String stepData;

    public void markAsCompensated() {
        this.status = StepStatus.COMPENSATED;
    }

    public void markAsFailed() {
        this.status = StepStatus.FAILED;
    }

    public void markAsPending() {
        this.status = StepStatus.PENDING;
    }

    public void markAsRunning() {
        this.status = StepStatus.RUNNING;
    }

    public void markAsCompleted() {
        this.status = StepStatus.COMPLETED;
    }

    public void markAsCompensating() {
        this.status = StepStatus.COMPENSATING;
    }

}
```

### Check 2 · Five entities and four enums

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Continue to the next layer.

## 3 Repositories

Each interface extends `JpaRepository`. Follow the query field to identify the routing key.

### 11 · UserRepository

Find users by name or inherited ID lookup.

```text
+------------------------------------+
|           UserRepository           |
+------------------------------------+
| + findByNameContainingIgnoreCase() |
+------------------------------------+
                  |
               manages
                  v
               +------+
               | User |
               +------+
```

**`src/main/java/com/example/shardedsagawallet/repositories/UserRepository.java`**

```java
package com.example.shardedsagawallet.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.shardedsagawallet.entities.User;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    
    List<User> findByNameContainingIgnoreCase(String name);
}
```

### 12 · WalletRepository

Despite its name, findByIdWithLock filters by userId. The bulk update also targets userId.

```text
+---------------------------+
|      WalletRepository     |
+---------------------------+
| + findByUserId()          |
| + findByIdWithLock()      |
| + updateBalanceByUserId() |
+---------------------------+
              |
           manages
              v
          +--------+
          | Wallet |
          +--------+
```

**`src/main/java/com/example/shardedsagawallet/repositories/WalletRepository.java`**

```java
package com.example.shardedsagawallet.repositories;

import java.util.List;
import java.util.Optional;
import java.math.*;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import com.example.shardedsagawallet.entities.Wallet;

import jakarta.persistence.LockModeType;

@Repository
public interface WalletRepository extends JpaRepository<Wallet, Long> {
    
    List<Wallet> findByUserId(Long userId);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT w FROM Wallet w WHERE w.userId = :id")
    Optional<Wallet> findByIdWithLock(@Param("id")  Long id);

    @Modifying
    @Query("UPDATE Wallet w SET w.balance = :balance WHERE w.userId = :userId")
    void updateBalanceByUserId(@Param("userId") Long userId, @Param("balance") BigDecimal balance);

}
```

### 13 · TransactionRepository

Find incoming, outgoing or combined history.

```text
+------------------------+
| TransactionRepository  |
+------------------------+
| + findByFromWalletId() |
| + findByToWalletId()   |
| + findByWalletId()     |
+------------------------+
            |
         manages
            v
     +-------------+
     | Transaction |
     +-------------+
```

**`src/main/java/com/example/shardedsagawallet/repositories/TransactionRepository.java`**

```java
package com.example.shardedsagawallet.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.TransactionStatus;

import com.example.shardedsagawallet.entities.Transaction;

@Repository
public interface TransactionRepository extends JpaRepository<Transaction, Long> {

    List<Transaction> findByFromWalletId(Long fromWalletId); // all the debit transactions

    List<Transaction> findByToWalletId(Long toWalletId); // all the credit transactions

    @Query("SELECT t FROM Transaction t WHERE t.fromWalletId = :walletId OR t.toWalletId = :walletId")
    List<Transaction> findByWalletId(@Param("walletId") Long walletId); // all the transactions for a wallet

    List<Transaction> findByStatus(TransactionStatus status);

    List<Transaction> findBySagaInstanceId(Long sagaInstanceId);
    
}
```

### 14 · SagaInstanceRepository

Use inherited CRUD methods to persist the coordinator.

```text
+------------------------+
| SagaInstanceRepository |
+------------------------+
            |
         manages
            v
     +--------------+
     | SagaInstance |
     +--------------+
```

**`src/main/java/com/example/shardedsagawallet/repositories/SagaInstanceRepository.java`**

```java
package com.example.shardedsagawallet.repositories;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.shardedsagawallet.entities.SagaInstance;

@Repository
public interface SagaInstanceRepository extends JpaRepository<SagaInstance, Long> {
    
}
```

### 15 · SagaStepRepository

Locate pending or completed steps by Saga ID. The completed-step query has no explicit order.

```text
+----------------------------------------------+
|              SagaStepRepository              |
+----------------------------------------------+
| + findBySagaInstanceId()                     |
| + findBySagaInstanceIdAndStatus()            |
| + findBySagaInstanceIdAndStepNameAndStatus() |
+----------------------------------------------+
                       |
                    manages
                       v
                  +----------+
                  | SagaStep |
                  +----------+
```

**`src/main/java/com/example/shardedsagawallet/repositories/SagaStepRepository.java`**

```java
package com.example.shardedsagawallet.repositories;

import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import com.example.shardedsagawallet.entities.SagaStep;
import com.example.shardedsagawallet.entities.StepStatus;

@Repository
public interface SagaStepRepository extends JpaRepository<SagaStep, Long> {

    List<SagaStep> findBySagaInstanceId(Long sagaInstanceId);

    List<SagaStep> findBySagaInstanceIdAndStatus(Long sagaInstanceId, StepStatus status);

    Optional<SagaStep> findBySagaInstanceIdAndStepNameAndStatus(Long sagaInstanceId, String stepName, StepStatus status);

    @Query("SELECT s FROM SagaStep s WHERE s.sagaInstanceId = :sagaInstanceId AND s.status = StepStatus.COMPLETED")
    List<SagaStep> findCompletedStepsBySagaInstanceId( @Param("sagaInstanceId") Long sagaInstanceId );
}
```

### Check 3 · Five repository interfaces

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Continue to the next layer.

## 4 DTOs

### 16 · CreateWalletRequestDTO

Pass the owner ID.

```text
+------------------------+
| CreateWalletRequestDTO |
+------------------------+
| - Long userId          |
+------------------------+
            |
         used by
            v
   +------------------+
   | WalletController |
   +------------------+
```

**`src/main/java/com/example/shardedsagawallet/dtos/CreateWalletRequestDTO.java`**

```java
package com.example.shardedsagawallet.dtos;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.NoArgsConstructor;
import lombok.Data;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class CreateWalletRequestDTO {
    private Long userId;
}
```

### 17 · CreditWalletRequestDTO

Supply the amount to add.

```text
+------------------------+
| CreditWalletRequestDTO |
+------------------------+
| - BigDecimal amount    |
+------------------------+
            |
         used by
            v
   +------------------+
   | WalletController |
   +------------------+
```

**`src/main/java/com/example/shardedsagawallet/dtos/CreditWalletRequestDTO.java`**

```java
package com.example.shardedsagawallet.dtos;
import java.math.BigDecimal;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.NoArgsConstructor;
import lombok.Data;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class CreditWalletRequestDTO {
    private BigDecimal amount;
}
```

### 18 · DebitWalletRequestDTO

Supply the amount to subtract.

```text
+-----------------------+
| DebitWalletRequestDTO |
+-----------------------+
| - BigDecimal amount   |
+-----------------------+
            |
         used by
            v
   +------------------+
   | WalletController |
   +------------------+
```

**`src/main/java/com/example/shardedsagawallet/dtos/DebitWalletRequestDTO.java`**

```java
package com.example.shardedsagawallet.dtos;
import java.math.BigDecimal;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.NoArgsConstructor;
import lombok.Data;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class DebitWalletRequestDTO {
    private BigDecimal amount;
}
```

### 19 · TransferRequestDTO

Follow the ID comments carefully. Include a description because the later Map.entry call rejects null values.

```text
 +----------------------+
 |  TransferRequestDTO  |
 +----------------------+
 | - Long fromWalletId  |
 | - Long toWalletId    |
 | - BigDecimal amount  |
 | - String description |
 +----------------------+
            |
         used by
            v
+-----------------------+
| TransactionController |
+-----------------------+
```

**`src/main/java/com/example/shardedsagawallet/dtos/TransferRequestDTO.java`**

```java
package com.example.shardedsagawallet.dtos;
import java.math.BigDecimal;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.NoArgsConstructor;
import lombok.Data;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class TransferRequestDTO {
    private Long fromWalletId; // fromUserId
    private Long toWalletId; // toUserId
    private BigDecimal amount;
    private String description;
}
```

### 20 · TransferResponseDTO

The response carries the Saga ID. It does not report the final balance or status.

```text
+-----------------------+
|  TransferResponseDTO  |
+-----------------------+
| - Long sagaInstanceId |
+-----------------------+
            |
         used by
            v
+-----------------------+
| TransactionController |
+-----------------------+
```

**`src/main/java/com/example/shardedsagawallet/dtos/TransferResponseDTO.java`**

```java
package com.example.shardedsagawallet.dtos;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.NoArgsConstructor;
import lombok.Data;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class TransferResponseDTO {
    private Long sagaInstanceId;
}
```

### Check 4 · Five DTOs

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Continue to the next layer.

## 5 Services

### 21 · UserService

Create a user and retrieve it by ID or name.

```text
+---------------------------------+
|           UserService           |
+---------------------------------+
| - UserRepository userRepository |
| + createUser()                  |
| + getUserById()                 |
| + getUsersByName()              |
+---------------------------------+
                 |
               calls
                 v
         +----------------+
         | UserRepository |
         +----------------+
```

**`src/main/java/com/example/shardedsagawallet/services/UserService.java`**

```java
package com.example.shardedsagawallet.services;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.shardedsagawallet.entities.User;
import com.example.shardedsagawallet.repositories.UserRepository;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;

    public User createUser(User user) {
        log.info("Creating user: {}", user.getEmail());
        User newUser = userRepository.save(user);
        log.info("User created with id {} in database shardwallet{}", newUser.getId(), (newUser.getId() % 2 + 1));
        return newUser;
    }

    public User getUserById(Long id) {
        return userRepository.findById(id).orElseThrow(() -> new RuntimeException("User not found"));
    }

    public List<User> getUsersByName(String name) {
        return userRepository.findByNameContainingIgnoreCase(name);
    }
}
```

### 22 · WalletService

Opening a wallet sets zero balance and activates it. Trace the difference between getWalletById and getWalletByUserId.

```text
+-------------------------------------+
|            WalletService            |
+-------------------------------------+
| - WalletRepository walletRepository |
| + createWallet()                    |
| + getWalletById()                   |
| + getWalletsByUserId()              |
+-------------------------------------+
                   |
                 calls
                   v
          +------------------+
          | WalletRepository |
          +------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/WalletService.java`**

```java
package com.example.shardedsagawallet.services;

import java.math.BigDecimal;
import java.util.List;

import org.springframework.stereotype.Service;

import com.example.shardedsagawallet.entities.Wallet;
import com.example.shardedsagawallet.repositories.WalletRepository;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
@RequiredArgsConstructor
public class WalletService {

    private final WalletRepository walletRepository;

    public Wallet createWallet(Long userId) {
        log.info("Creating wallet for user {}", userId);
        Wallet wallet = Wallet.builder()
            .userId(userId)
            .isActive(true)
            .balance(BigDecimal.ZERO)
            .build();
        wallet = walletRepository.save(wallet);
        log.info("Wallet created with id {}", wallet.getId());
        return wallet;
    }

    public Wallet getWalletById(Long id) {
        log.info("Getting wallet by id {}", id);
        return walletRepository.findById(id).orElseThrow(() -> new RuntimeException("Wallet not found"));
    }

    public List<Wallet> getWalletsByUserId(Long userId) {
        return walletRepository.findByUserId(userId);
    }

    @Transactional
    public void debit(Long userId, BigDecimal amount) {
        log.info("Debiting {} from wallet {}", amount, userId);
        Wallet wallet = getWalletByUserId(userId);
        walletRepository.updateBalanceByUserId(userId, wallet.getBalance().subtract(amount));
        log.info("Debit successful for wallet {}", wallet.getId());
    }

    public Wallet getWalletByUserId(Long userId) {
        log.info("Getting wallet by user id {}", userId);
        return walletRepository.findByUserId(userId).get(0);
    }

    @Transactional
    public void credit(Long userId, BigDecimal amount) {
        log.info("Crediting {} to wallet {}", amount, userId);
        Wallet wallet = getWalletByUserId(userId);
        walletRepository.updateBalanceByUserId(userId, wallet.getBalance().add(amount));
        log.info("Credit successful for wallet {}", wallet.getId());
    }
    
    public BigDecimal getWalletBalance(Long walletId) {
        log.info("Getting balance for wallet {}", walletId);
        BigDecimal balance = getWalletById(walletId).getBalance();
        log.info("Balance for wallet {} is {}", walletId, balance);
        return balance;
    }
    
}
```

### 23 · TransactionService

Create a PENDING transfer, then link it to a Saga.

```text
+-----------------------------------------------+
|               TransactionService              |
+-----------------------------------------------+
| - TransactionRepository transactionRepository |
| + createTransaction()                         |
| + getTransactionById()                        |
| + getTransactionByWalletId()                  |
+-----------------------------------------------+
                        |
                      calls
                        v
            +-----------------------+
            | TransactionRepository |
            +-----------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/TransactionService.java`**

```java
package com.example.shardedsagawallet.services;

import java.math.BigDecimal;
import java.util.List;

import org.springframework.stereotype.Service;
import org.springframework.transaction.TransactionStatus;

import com.example.shardedsagawallet.entities.Transaction;
import com.example.shardedsagawallet.repositories.TransactionRepository;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
@RequiredArgsConstructor
public class TransactionService {

    private final TransactionRepository transactionRepository;

    @Transactional
    public Transaction createTransaction(Long fromWalletId, Long toWalletId, BigDecimal amount, String description) {
        log.info("Creating transaction from wallet {} to wallet {} with amount {} and description {}", fromWalletId, toWalletId, amount, description);

        Transaction transaction = Transaction.builder()
            .fromWalletId(fromWalletId)
            .toWalletId(toWalletId)
            .amount(amount)
            .description(description)
            .status(com.example.shardedsagawallet.entities.TransactionStatus.PENDING)
            .type(com.example.shardedsagawallet.entities.TransactionType.TRANSFER)
            .build();
        Transaction savedTransaction = transactionRepository.save(transaction);
        log.info("Transaction created with id {}", savedTransaction.getId());
        return savedTransaction;
    }

    public Transaction getTransactionById(Long id) {
        return transactionRepository.findById(id).orElseThrow(() -> new RuntimeException("Transaction not found"));
    }

    public List<Transaction> getTransactionByWalletId(Long walletId) {
        return transactionRepository.findByWalletId(walletId);
    }

    public List<Transaction> getTransactionByFromWalletId(Long fromWalletId) {
        return transactionRepository.findByFromWalletId(fromWalletId);
    }

    public List<Transaction> getTransactionByToWalletId(Long toWalletId) {
        return transactionRepository.findByToWalletId(toWalletId);
    }

    public List<Transaction> getTransactionBySagaInstanceId(Long sagaInstanceId) {
        return transactionRepository.findBySagaInstanceId(sagaInstanceId);
    }

    public List<Transaction> getTransactionByStatus(TransactionStatus status) {
        return transactionRepository.findByStatus(status);
    }

    public void updateTransactionWithSagaInstanceId(Long transactionId, Long sagaInstanceId) {
        Transaction transaction = getTransactionById(transactionId);
        transaction.setSagaInstanceId(sagaInstanceId);
        transactionRepository.save(transaction);
        log.info("Transaction updated with saga instance id {}", sagaInstanceId);
    }

}
```

### Check 5 · User, wallet and transaction services

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Continue to the next layer.

## 6 Saga

```text
TransferSagaService
    +-- TransactionService --> PENDING transfer
    +-- SagaContext ---------> transfer inputs
    +-- SagaOrchestratorImpl
        +-- SagaInstanceRepository
        +-- SagaStepRepository
        +-- SagaStepFactory
            +-- 1 DebitSourceWalletStep
            +-- 2 CreditDestinationWalletStep
            +-- 3 UpdateTransactionStatus
```

### 24 · SagaContext

Read the transaction ID, user IDs and amount from the map.

```text
+----------------------------+
|        SagaContext         |
+----------------------------+
| - Map<String, Object> data |
| + put()                    |
| + get()                    |
| + getLong()                |
+----------------------------+
              |
            wraps
              v
   +---------------------+
   | Map<String, Object> |
   +---------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/SagaContext.java`**

```java
package com.example.shardedsagawallet.services.saga;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;

import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@Builder
public class SagaContext {
    
    private Map<String, Object> data;
    
    public SagaContext(Map<String, Object> data) {
        this.data = data != null ? data : new HashMap<>();
    }

    public void put(String key, Object value) {
        data.put(key, value);
    }

    public Object get(String key) {
        return data.get(key);
    }

    public Long getLong(String key) {
        Object value = get(key);
        if ( value instanceof Number) {
            return ((Number) value).longValue();
        }
        return null;
    }

    public BigDecimal getBigDecimal(String key) {
        Object value = get(key);
        if ( value instanceof Number) {
            return BigDecimal.valueOf(((Number) value).doubleValue());
        }
        return null;
    }

    public String getString(String key) {
        Object value = get(key);
        if ( value instanceof String) {
            return (String) value;
        }
        return null;
    }
}
```

### 25 · SagaStepInterface

Every step provides execution, compensation and a lookup name.

```text
+-------------------+
| SagaStepInterface |
+-------------------+
| + execute()       |
| + compensate()    |
| + getStepName()   |
+-------------------+
          |
       receives
          v
   +-------------+
   | SagaContext |
   +-------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/SagaStepInterface.java`**

```java
package com.example.shardedsagawallet.services.saga;

public interface SagaStepInterface {

    boolean execute(SagaContext context);

    boolean compensate(SagaContext context);

    String getStepName();
} 
```

### 26 · SagaOrchestrator

Read the lifecycle contract before the implementation.

```text
+------------------+
| SagaOrchestrator |
+------------------+
         |
    coordinates
         v
  +--------------+
  | SagaInstance |
  +--------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/SagaOrchestrator.java`**

```java
package com.example.shardedsagawallet.services.saga;

import com.example.shardedsagawallet.entities.SagaInstance;

public interface SagaOrchestrator {

   Long startSaga(SagaContext context);
   
   boolean executeStep(Long sagaInstanceId, String stepName);

   boolean compensateStep(Long sagaInstanceId, String stepName);

   SagaInstance getSagaInstance(Long sagaInstanceId);

   void compensateSaga(Long sagaInstanceId);

   void failSaga(Long sagaInstanceId);

   void completeSaga(Long sagaInstanceId);
    
} 
```

### 27 · SagaStepFactory

The static list determines the forward order. The map resolves the handler.

```text
+----------------------------------------------+
|               SagaStepFactory                |
+----------------------------------------------+
| - Map<String, SagaStepInterface> sagaStepMap |
| + getSagaStep()                              |
+----------------------------------------------+
                       |
                  selects one
                       v
             +-------------------+
             | SagaStepInterface |
             +-------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/steps/SagaStepFactory.java`**

```java
package com.example.shardedsagawallet.services.saga.steps;

import java.util.List;
import java.util.Map;

import org.springframework.stereotype.Component;

import com.example.shardedsagawallet.services.saga.SagaStepInterface;

import lombok.RequiredArgsConstructor;

@Component
@RequiredArgsConstructor
public class SagaStepFactory {

    private final Map<String, SagaStepInterface> sagaStepMap;

    public static enum SagaStepType {
        DEBIT_SOURCE_WALLET_STEP,
        CREDIT_DESTINATION_WALLET_STEP,
        UPDATE_TRANSACTION_STATUS_STEP
    }

    public static final List<SagaStepType> TransferMoneySagaSteps = List.of(
        SagaStepFactory.SagaStepType.DEBIT_SOURCE_WALLET_STEP,
        SagaStepFactory.SagaStepType.CREDIT_DESTINATION_WALLET_STEP,
        SagaStepFactory.SagaStepType.UPDATE_TRANSACTION_STATUS_STEP
    );


    public SagaStepInterface getSagaStep(String stepName) {
        return sagaStepMap.get(stepName);
    }
    
}
```

### 28 · DebitSourceWalletStep

Lock the sender by user ID and subtract the amount. Compensation adds it back.

```text
 +-------------------------------------+
 |        DebitSourceWalletStep        |
 +-------------------------------------+
 | - WalletRepository walletRepository |
 | + execute()                         |
 | + compensate()                      |
 | + getStepName()                     |
 +-------------------------------------+
                    |
  implements SagaStepInterface and uses
                    v
           +------------------+
           | WalletRepository |
           +------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/steps/DebitSourceWalletStep.java`**

```java
package com.example.shardedsagawallet.services.saga.steps;

import java.math.BigDecimal;

import org.springframework.stereotype.Service;

import com.example.shardedsagawallet.entities.Wallet;
import com.example.shardedsagawallet.repositories.WalletRepository;
import com.example.shardedsagawallet.services.saga.SagaContext;
import com.example.shardedsagawallet.services.saga.SagaStepInterface;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory.SagaStepType;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
public class DebitSourceWalletStep implements SagaStepInterface {

    private final WalletRepository walletRepository;
    
    @Override
    @Transactional
    public boolean execute(SagaContext context) {
        Long fromWalletId = context.getLong("fromWalletId");
        BigDecimal amount = context.getBigDecimal("amount");

        log.info("Debiting source wallet {} with amount {}", fromWalletId, amount);

        Wallet wallet = walletRepository.findByIdWithLock(fromWalletId)
        .orElseThrow(() -> new RuntimeException("Wallet not found"));

        log.info("Wallet fetched with balance {}", wallet.getBalance());
        context.put("originalSourceWalletBalance", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database

        walletRepository.updateBalanceByUserId(fromWalletId, wallet.getBalance().subtract(amount));

        log.info("Wallet saved with balance {}", wallet.getBalance());
        context.put("sourceWalletBalanceAfterDebit", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database

        log.info("Debit source wallet step executed successfully");

        
        return true;
    }

    @Override
    @Transactional
    public boolean compensate(SagaContext context) {
        Long fromWalletId = context.getLong("fromWalletId");
        BigDecimal amount = context.getBigDecimal("amount");

        log.info("Compensating source wallet {} with amount {}", fromWalletId, amount);

        Wallet wallet = walletRepository.findByIdWithLock(fromWalletId)
        .orElseThrow(() -> new RuntimeException("Wallet not found"));

        log.info("Wallet fetched with balance {}", wallet.getBalance());
        context.put("sourceWalletBalanceBeforeCreditCompensation", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database


        walletRepository.updateBalanceByUserId(fromWalletId, wallet.getBalance().add(amount));
        log.info("Wallet saved with balance {}", wallet.getBalance());
        context.put("sourceWalletBalanceAfterCreditCompensation", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database

        log.info("Compensating source wallet step executed successfully");

        
        return true;
    }

    @Override
    public String getStepName() {
        return SagaStepType.DEBIT_SOURCE_WALLET_STEP.toString();
    }
}
```

### 29 · CreditDestinationWalletStep

Lock the recipient by user ID and add the amount. Compensation subtracts it.

```text
 +-------------------------------------+
 |     CreditDestinationWalletStep     |
 +-------------------------------------+
 | - WalletRepository walletRepository |
 | + execute()                         |
 | + compensate()                      |
 | + getStepName()                     |
 +-------------------------------------+
                    |
  implements SagaStepInterface and uses
                    v
           +------------------+
           | WalletRepository |
           +------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/steps/CreditDestinationWalletStep.java`**

```java
package com.example.shardedsagawallet.services.saga.steps;

import java.math.BigDecimal;

import org.springframework.stereotype.Service;

import com.example.shardedsagawallet.entities.Wallet;
import com.example.shardedsagawallet.repositories.WalletRepository;
import com.example.shardedsagawallet.services.saga.SagaContext;
import com.example.shardedsagawallet.services.saga.SagaStepInterface;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory.SagaStepType;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
public class CreditDestinationWalletStep implements SagaStepInterface {
    
    private final WalletRepository walletRepository;

    @Override
    @Transactional
    public boolean execute(SagaContext context) {
        // Step 1: Get the destination wallet id from the context
        Long toWalletId = context.getLong("toWalletId");
        BigDecimal amount = context.getBigDecimal("amount");

        log.info("Crediting destination wallet {} with amount {}", toWalletId, amount);

        // Step 2: Fetch the destination wallet from the database with a lock
        Wallet wallet = walletRepository.findByIdWithLock(toWalletId)
        .orElseThrow(() -> new RuntimeException("Wallet not found"));

        log.info("Wallet fetched with balance {}", wallet.getBalance());
        context.put("originalToWalletBalance", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database
        
        // Step 3: Credit the destination wallet
        walletRepository.updateBalanceByUserId(toWalletId, wallet.getBalance().add(amount));
        log.info("Wallet saved with balance {}", wallet.getBalance());
        context.put("toWalletBalanceAfterCredit", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database

        log.info("Credit destination wallet step executed successfully");
        return true;
    }

    @Override
    @Transactional
    public boolean compensate(SagaContext context) {
        // Step 1: Get the destination wallet id from the context
        Long toWalletId = context.getLong("toWalletId");
        BigDecimal amount = context.getBigDecimal("amount");

        log.info("Compensation credit of destination wallet {} with amount {}", toWalletId, amount);

        // Step 2: Fetch the destination wallet from the database with a lock
        Wallet wallet = walletRepository.findByIdWithLock(toWalletId)
        .orElseThrow(() -> new RuntimeException("Wallet not found"));

        log.info("Wallet fetched with balance {}", wallet.getBalance());
        
        // Step 3: Credit the destination wallet
        
        walletRepository.updateBalanceByUserId(toWalletId, wallet.getBalance().subtract(amount));
        log.info("Wallet saved with balance {}", wallet.getBalance());
        context.put("toWalletBalanceAfterCreditCompensation", wallet.getBalance());
        // TODO: Once the context is updated in memory, we need to update the context in the database

        log.info("Credit compensation of destination wallet step executed successfully");
        return true;
    }

    @Override
    public String getStepName() {
        return SagaStepType.CREDIT_DESTINATION_WALLET_STEP.toString();
    }
}
```

### 30 · UpdateTransactionStatus

Set SUCCESS. Compensation expects the previous status in the context.

```text
+-----------------------------------------------+
|            UpdateTransactionStatus            |
+-----------------------------------------------+
| - TransactionRepository transactionRepository |
| + execute()                                   |
| + compensate()                                |
| + getStepName()                               |
+-----------------------------------------------+
                        |
      implements SagaStepInterface and uses
                        v
            +-----------------------+
            | TransactionRepository |
            +-----------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/steps/UpdateTransactionStatus.java`**

```java
package com.example.shardedsagawallet.services.saga.steps;

import org.springframework.stereotype.Service;

import com.example.shardedsagawallet.entities.Transaction;
import com.example.shardedsagawallet.entities.TransactionStatus;
import com.example.shardedsagawallet.repositories.TransactionRepository;
import com.example.shardedsagawallet.services.saga.SagaContext;
import com.example.shardedsagawallet.services.saga.SagaStepInterface;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory.SagaStepType;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;


@Service
@RequiredArgsConstructor
@Slf4j
public class UpdateTransactionStatus implements SagaStepInterface {
    

    private final TransactionRepository transactionRepository;
    
    @Override
    public boolean execute(SagaContext context) {
        Long transactionId = context.getLong("transactionId");

        log.info("Updating transaction status for transaction {}", transactionId);

        Transaction transaction = transactionRepository.findById(transactionId)
        .orElseThrow(() -> new RuntimeException("Transaction not found"));

        context.put("originalTransactionStatus", transaction.getStatus());

        transaction.setStatus(TransactionStatus.SUCCESS);
        transactionRepository.save(transaction);

        log.info("Transaction status updated for transaction {}", transactionId);

        context.put("transactionStatusAfterUpdate", transaction.getStatus());

        log.info("Update transaction status step executed successfully");


        
        return true;
    }

    @Override
    public boolean compensate(SagaContext context) {
        Long transactionId = context.getLong("transactionId");

        TransactionStatus originalTransactionStatus = TransactionStatus.valueOf(context.getString("originalTransactionStatus"));

        log.info("Compensating transaction status for transaction {}", transactionId);

        Transaction transaction = transactionRepository.findById(transactionId)
        .orElseThrow(() -> new RuntimeException("Transaction not found"));

        transaction.setStatus(originalTransactionStatus);
        transactionRepository.save(transaction);

        log.info("Transaction status compensated for transaction {}", transactionId);

        return true;
    }

    @Override
    public String getStepName() {
        return SagaStepType.UPDATE_TRANSACTION_STATUS_STEP.toString();
    }
    
    
}
```

### 31 · SagaConfiguration

Follow the three enum names into the map bean.

```text
     +-------------------+
     | SagaConfiguration |
     +-------------------+
     | + sagaStepMap()   |
     +-------------------+
               |
  registers three handlers in
               v
        +-------------+
        | sagaStepMap |
        +-------------+
```

**`src/main/java/com/example/shardedsagawallet/config/SagaConfiguration.java`**

```java
package com.example.shardedsagawallet.config;

import java.util.HashMap;
import java.util.Map;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.example.shardedsagawallet.services.saga.SagaStepInterface;
import com.example.shardedsagawallet.services.saga.steps.CreditDestinationWalletStep;
import com.example.shardedsagawallet.services.saga.steps.DebitSourceWalletStep;
import com.example.shardedsagawallet.services.saga.steps.UpdateTransactionStatus;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory.SagaStepType;

@Configuration
public class SagaConfiguration {

    @Bean
    public Map<String, SagaStepInterface> sagaStepMap(
        DebitSourceWalletStep debitSourceWalletStep,
        CreditDestinationWalletStep creditDestinationWalletStep,
        UpdateTransactionStatus updateTransactionStatus
    ) {
        Map<String, SagaStepInterface> map = new HashMap<>();
        map.put(SagaStepType.DEBIT_SOURCE_WALLET_STEP.toString(), debitSourceWalletStep);
        map.put(SagaStepType.CREDIT_DESTINATION_WALLET_STEP.toString(), creditDestinationWalletStep);
        map.put(SagaStepType.UPDATE_TRANSACTION_STATUS_STEP.toString(), updateTransactionStatus);
        return map;
    }
    
}
```

### 32 · SagaOrchestratorImpl

Trace startSaga, executeStep and completeSaga. Follow failSaga into compensateSaga for the failure path.

```text
+-------------------------------------------------+
|               SagaOrchestratorImpl              |
+-------------------------------------------------+
| - ObjectMapper objectMapper                     |
| - SagaInstanceRepository sagaInstanceRepository |
| - SagaStepRepository sagaStepRepository         |
| - SagaStepFactory sagaStepFactory               |
| + startSaga()                                   |
| + executeStep()                                 |
| + compensateStep()                              |
+-------------------------------------------------+
                         |
                     implements
                         v
                +------------------+
                | SagaOrchestrator |
                +------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/saga/SagaOrchestratorImpl.java`**

```java
package com.example.shardedsagawallet.services.saga;

import java.util.List;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.example.shardedsagawallet.entities.SagaInstance;
import com.example.shardedsagawallet.entities.SagaStatus;
import com.example.shardedsagawallet.entities.SagaStep;
import com.example.shardedsagawallet.entities.StepStatus;
import com.example.shardedsagawallet.repositories.SagaInstanceRepository;
import com.example.shardedsagawallet.repositories.SagaStepRepository;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory;
import com.fasterxml.jackson.databind.ObjectMapper;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
public class SagaOrchestratorImpl implements SagaOrchestrator {

    private final ObjectMapper objectMapper;
    private final SagaInstanceRepository sagaInstanceRepository;
    private final SagaStepRepository sagaStepRepository;
    private final SagaStepFactory sagaStepFactory;

    @Override
    @Transactional
    public Long startSaga(SagaContext context) {
        try {
            String contextJson = objectMapper.writeValueAsString(context); // convert the context to a json as a string
            SagaInstance sagaInstance = SagaInstance
            .builder()
            .context(contextJson)
            .status(SagaStatus.STARTED)
            .build();

            sagaInstance = sagaInstanceRepository.save(sagaInstance);

            log.info("Started saga with id {}", sagaInstance.getId());

            return sagaInstance.getId();

        } catch (Exception e) {
            log.error("Error starting saga", e);
            throw new RuntimeException("Error starting saga", e);
        }

    }

    @Override
    @Transactional
    public boolean executeStep(Long sagaInstanceId, String stepName) {
        SagaInstance sagaInstance = sagaInstanceRepository.findById(sagaInstanceId).orElseThrow(() -> new RuntimeException("Saga instance not found"));

        SagaStepInterface step = sagaStepFactory.getSagaStep(stepName);
        if(step == null) {
            log.error("Saga step not found for step name {}", stepName);
            throw new RuntimeException("Saga step not found");
        }

        SagaStep sagaStepDB = sagaStepRepository
        .findBySagaInstanceIdAndStepNameAndStatus(sagaInstanceId, stepName, StepStatus.PENDING)
        .orElse(
            SagaStep.builder().sagaInstanceId(sagaInstanceId).stepName(stepName).status(StepStatus.PENDING).build()
        );

        if(sagaStepDB.getId() == null) {
            sagaStepDB = sagaStepRepository.save(sagaStepDB);
        }
        
        try {
            SagaContext sagaContext = objectMapper.readValue(sagaInstance.getContext(), SagaContext.class); 
            sagaStepDB.markAsRunning();
            sagaStepRepository.save(sagaStepDB); // updating the status to running in db
            
            boolean success = step.execute(sagaContext);

            if(success) {
                sagaStepDB.markAsCompleted();
                sagaStepRepository.save(sagaStepDB); // updating the status to completed in db

                sagaInstance.setCurrentStep(stepName); // step we just completed
                sagaInstance.markAsRunning();
                sagaInstanceRepository.save(sagaInstance); // updating the status to running in db

                log.info("Step {} executed successfully", stepName);
                return true;
            } else {
                sagaStepDB.markAsFailed();
                sagaStepRepository.save(sagaStepDB); // updating the status to failed in db
                log.error("Step {} failed", stepName);
                return false;
            }

        } catch (Exception e) {
            sagaStepDB.markAsFailed();
            sagaStepRepository.save(sagaStepDB);
            log.error("Failed to execute step {}", stepName);
            return false;
        }
    }

    @Override
    @Transactional
    public boolean compensateStep(Long sagaInstanceId, String stepName) {
        SagaInstance sagaInstance = sagaInstanceRepository.findById(sagaInstanceId).orElseThrow(() -> new RuntimeException("Saga instance not found"));

        SagaStepInterface step = sagaStepFactory.getSagaStep(stepName);
        if(step == null) {
            log.error("Saga step not found for step name {}", stepName);
            throw new RuntimeException("Saga step not found");
        }

        SagaStep sagaStepDB = sagaStepRepository
        .findBySagaInstanceIdAndStepNameAndStatus(sagaInstanceId, stepName, StepStatus.COMPLETED)
        .orElse(
            null // no such step found in the db
        );

        if(sagaStepDB.getId() == null) {
            log.info("Step {} not found in the db for saga instance {}, so it is already compensated or not executed", stepName, sagaInstanceId);
            return true;
        }
        
        try {
            SagaContext sagaContext = objectMapper.readValue(sagaInstance.getContext(), SagaContext.class); 
            sagaStepDB.markAsCompensating();
            sagaStepRepository.save(sagaStepDB); // updating the status to running in db
            
            boolean success = step.compensate(sagaContext);

            if(success) {
                sagaStepDB.markAsCompensated();
                sagaStepRepository.save(sagaStepDB); // updating the status to completed in db
                log.info("Step {} compensated successfully", stepName);
                return true;
            } else {
                sagaStepDB.markAsFailed();
                sagaStepRepository.save(sagaStepDB); // updating the status to failed in db
                log.error("Step {} failed", stepName);
                return false;
            }

        } catch (Exception e) {
            sagaStepDB.markAsFailed();
            sagaStepRepository.save(sagaStepDB);
            log.error("Failed to execute step {}", stepName);
            return false;
        }
    }

    @Override
    public SagaInstance getSagaInstance(Long sagaInstanceId) {
        return sagaInstanceRepository.findById(sagaInstanceId).orElseThrow(() -> new RuntimeException("Saga instance not found"));
    }

    @Override
    @Transactional
    public void compensateSaga(Long sagaInstanceId) {
        SagaInstance sagaInstance = sagaInstanceRepository.findById(sagaInstanceId).orElseThrow(() -> new RuntimeException("Saga instance not found"));

        // mark the saga status as compensating in db
        sagaInstance.markAsCompensating();
        sagaInstanceRepository.save(sagaInstance);

        // get all the completed steps
        List<SagaStep> completedSteps = sagaStepRepository.findCompletedStepsBySagaInstanceId(sagaInstanceId);

        boolean allCompensated = true;
        for(SagaStep completedStep : completedSteps) {
            boolean compensated = this.compensateStep(sagaInstanceId, completedStep.getStepName());
            if(!compensated) {
                allCompensated = false;
            }
        }
        // Todo: make the compensations go in parallel

        if(allCompensated) {
            sagaInstance.markAsCompensated();
            sagaInstanceRepository.save(sagaInstance);
            log.info("Saga {} compensated successfully", sagaInstanceId);
        } else {
            log.error("Saga {} compensation failed", sagaInstanceId);
        }


    }

    @Override
    @Transactional
    public void failSaga(Long sagaInstanceId) { 
        SagaInstance sagaInstance = sagaInstanceRepository.findById(sagaInstanceId).orElseThrow(() -> new RuntimeException("Saga instance not found"));
        sagaInstance.markAsFailed();
        sagaInstanceRepository.save(sagaInstance);

        compensateSaga(sagaInstanceId);

        log.info("Saga {} failed", sagaInstanceId);
    }

    @Override
    @Transactional
    public void completeSaga(Long sagaInstanceId){
        SagaInstance sagaInstance = sagaInstanceRepository.findById(sagaInstanceId).orElseThrow(() -> new RuntimeException("Saga instance not found"));
        sagaInstance.markAsCompleted();
        sagaInstanceRepository.save(sagaInstance);
    }

}
```

### 33 · TransferSagaService

Create the transaction, build the context, start the Saga and iterate through the three handlers.

```text
+-----------------------------------------+
|           TransferSagaService           |
+-----------------------------------------+
| - TransactionService transactionService |
| - SagaOrchestrator sagaOrchestrator     |
| + initiateTransfer()                    |
| + executeTransferSaga()                 |
+-----------------------------------------+
                     |
                   calls
                     v
 +---------------------------------------+
 | TransactionService + SagaOrchestrator |
 +---------------------------------------+
```

**`src/main/java/com/example/shardedsagawallet/services/TransferSagaService.java`**

```java
package com.example.shardedsagawallet.services;

import java.math.BigDecimal;
import java.util.List;
import java.util.Map;

import org.springframework.stereotype.Service;

import com.example.shardedsagawallet.entities.Transaction;
import com.example.shardedsagawallet.services.saga.SagaContext;
import com.example.shardedsagawallet.services.saga.SagaOrchestrator;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory;
import com.example.shardedsagawallet.services.saga.steps.SagaStepFactory.*;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
@RequiredArgsConstructor
public class TransferSagaService {
    
    private final TransactionService transactionService;
    private final SagaOrchestrator sagaOrchestrator;


    @Transactional
    public Long initiateTransfer(
        Long fromWalletId,
        Long toWalletId,
        BigDecimal amount,
        String description
    ) {
        log.info("Initiating transfer from wallet {} to wallet {} with amount {} and description {}", fromWalletId, toWalletId, amount, description);

        Transaction transaction = transactionService.createTransaction(fromWalletId, toWalletId, amount, description);

        SagaContext sagaContext = SagaContext.builder()
            .data(Map.ofEntries(
                Map.entry("transactionId", transaction.getId()),
                Map.entry("fromWalletId", fromWalletId),
                Map.entry("toWalletId", toWalletId),
                Map.entry("amount", amount),
                Map.entry("description", description)
            ))
            .build();

        log.info("Saga context created with id {}", sagaContext.get("description"));

        Long sagaInstanceId = sagaOrchestrator.startSaga(sagaContext);
        log.info("Saga instance created with id {}", sagaInstanceId);

        transactionService.updateTransactionWithSagaInstanceId(transaction.getId(), sagaInstanceId);

        executeTransferSaga(sagaInstanceId);

        return sagaInstanceId;
    }

    public void executeTransferSaga(Long sagaInstanceId) {
        log.info("Executing transfer saga with id {}", sagaInstanceId);


        try {
            for(SagaStepType step : SagaStepFactory.TransferMoneySagaSteps) {
                boolean success  = sagaOrchestrator.executeStep(sagaInstanceId, step.toString() );
                if(!success) {
                    log.error("Failed to execute step {}", step.toString());
                    sagaOrchestrator.failSaga(sagaInstanceId);
                    return;
                }

            }
            sagaOrchestrator.completeSaga(sagaInstanceId);
            log.info("Transfer saga completed with id {}", sagaInstanceId);
        } catch (Exception e) {
            log.error("Failed to execute transfer saga with id {}", sagaInstanceId, e);
            sagaOrchestrator.failSaga(sagaInstanceId);
            
        }
    }
}
```

### Check 6 · Saga dependencies and transfer service

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Continue to the next layer.

## 7 Controllers

### 34 · UserController

Create and look up users.

```text
+---------------------------+
|       UserController      |
+---------------------------+
| - UserService userService |
| + createUser()            |
| + getUserById()           |
| + getUsersByName()        |
+---------------------------+
              |
            calls
              v
       +-------------+
       | UserService |
       +-------------+
```

**`src/main/java/com/example/shardedsagawallet/controllers/UserController.java`**

```java
package com.example.shardedsagawallet.controllers;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import com.example.shardedsagawallet.entities.User;
import com.example.shardedsagawallet.services.UserService;

import groovy.util.logging.Slf4j;
import lombok.RequiredArgsConstructor;

import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;


@RestController
@RequiredArgsConstructor
@Slf4j
@RequestMapping("/users")
public class UserController {
    private final UserService userService;

    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User newUser = userService.createUser(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(newUser);
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        User user = userService.getUserById(id);
        return ResponseEntity.ok(user);
    }

    @GetMapping("/name")
    public ResponseEntity<List<User>> getUsersByName(@RequestParam String name) {
        List<User> users = userService.getUsersByName(name);
        return ResponseEntity.ok(users);
    }
}
```

### 35 · WalletController

Read by wallet ID. Credit and debit by user ID.

```text
+-------------------------------+
|        WalletController       |
+-------------------------------+
| - WalletService walletService |
| + createWallet()              |
| + getWalletById()             |
| + getWalletBalance()          |
+-------------------------------+
                |
              calls
                v
        +---------------+
        | WalletService |
        +---------------+
```

**`src/main/java/com/example/shardedsagawallet/controllers/WalletController.java`**

```java
package com.example.shardedsagawallet.controllers;

import java.math.BigDecimal;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.shardedsagawallet.dtos.CreateWalletRequestDTO;
import com.example.shardedsagawallet.dtos.CreditWalletRequestDTO;
import com.example.shardedsagawallet.dtos.DebitWalletRequestDTO;
import com.example.shardedsagawallet.entities.Wallet;
import com.example.shardedsagawallet.services.WalletService;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;


@RestController
@RequiredArgsConstructor
@RequestMapping("/wallets")
@Slf4j
public class WalletController {
    private final WalletService walletService;

    @PostMapping
    public ResponseEntity<Wallet> createWallet(@RequestBody CreateWalletRequestDTO request) {
        try {
            Wallet newWallet = walletService.createWallet(request.getUserId());
            return ResponseEntity.status(HttpStatus.CREATED).body(newWallet);
        } catch (Exception e) {
            log.error("Error creating wallet", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(null);
        }
    }

    @GetMapping("/{id}")
    public ResponseEntity<Wallet> getWalletById(@PathVariable Long id) {
        Wallet wallet = walletService.getWalletById(id);
        return ResponseEntity.ok(wallet);
    }

    @GetMapping("/{id}/balance")
    public ResponseEntity<BigDecimal> getWalletBalance(@PathVariable Long id) {
        BigDecimal balance = walletService.getWalletBalance(id);
        return ResponseEntity.ok(balance);
    }

    @PostMapping("/{userId}/debit")
    public ResponseEntity<Wallet> debitWallet(@PathVariable Long userId, @RequestBody DebitWalletRequestDTO request) {
        walletService.debit(userId, request.getAmount());
        Wallet wallet = walletService.getWalletByUserId(userId);
        return ResponseEntity.ok(wallet);
    }
    
    @PostMapping("/{userId}/credit")
    public ResponseEntity<Wallet> creditWallet(@PathVariable Long userId, @RequestBody CreditWalletRequestDTO request) {
        walletService.credit(userId, request.getAmount());
        Wallet wallet = walletService.getWalletByUserId(userId);
        return ResponseEntity.ok(wallet);
    }
    
    
}
```

### 36 · TransactionController

Submit the transfer and return its Saga ID.

```text
+-------------------------------------------+
|           TransactionController           |
+-------------------------------------------+
| - TransferSagaService transferSagaService |
| + createTransaction()                     |
+-------------------------------------------+
                      |
                    calls
                      v
           +---------------------+
           | TransferSagaService |
           +---------------------+
```

**`src/main/java/com/example/shardedsagawallet/controllers/TransactionController.java`**

```java
package com.example.shardedsagawallet.controllers;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.shardedsagawallet.dtos.TransferRequestDTO;
import com.example.shardedsagawallet.dtos.TransferResponseDTO;
import com.example.shardedsagawallet.services.TransactionService;
import com.example.shardedsagawallet.services.TransferSagaService;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;


import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;


@RestController
@RequiredArgsConstructor
@Slf4j
@RequestMapping("/transactions")
public class TransactionController {

    private final TransferSagaService transferSagaService;

    @PostMapping
    public ResponseEntity<TransferResponseDTO> createTransaction(@RequestBody TransferRequestDTO transferRequestDTO) {

       try {
            Long sagaInstanceId = transferSagaService.initiateTransfer(
                transferRequestDTO.getFromWalletId(), 
                transferRequestDTO.getToWalletId(), 
                transferRequestDTO.getAmount(), 
                transferRequestDTO.getDescription());

            return ResponseEntity.status(HttpStatus.CREATED).body(
                TransferResponseDTO.builder()
                    .sagaInstanceId(sagaInstanceId)
                    .build()
            );
       } catch (Exception e) {
            log.error("Error creating transaction", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(null);
       }
    }
    
}
```

### Check 7 · All three controllers

```bat
gradlew.bat -Plab classes
```

**Pass** · `BUILD SUCCESSFUL`. This checks compilation. Start the API in Step 8.

## 8 Local API

### What to check in the original course source

- **Compilation** · `SagaInstance` imports Jackson’s `JsonSubTypes.Type` and Calcite’s `JsonType`. The supplied `@Type(JsonType.class)` is incompatible with that annotation. The original source is preserved here.
- **Balance safety** · The debit step subtracts directly. It bypasses `Wallet.hasSufficientBalance`. The bulk update can affect several wallets belonging to one user.
- **Transaction boundaries** · `initiateTransfer` has an outer `@Transactional`. The annotations alone do not establish an independent commit for each step.
- **Compensation** · The completed-step query has no reverse ordering. The orchestrator reloads the stored context without persisting the step’s later map changes. A missing completed step can also cause a null dereference.
- **Result** · The controller returns a Saga ID when the service returns normally. Check the persisted transaction, Saga and step statuses before treating a transfer as successful.


### A · Run locally

Open a second CMD in `WalletLab` for the server. Keep the first CMD for requests. The following checkpoints are manual integration and end-to-end checks. The course paste contains no JUnit suite.

```bat
gradlew.bat -Plab bootRun --args="--spring.jpa.hibernate.ddl-auto=none --server.address=127.0.0.1"
```

Wait for the application startup message. In the first CMD set the database command again if needed.

```bat
set "DB=docker compose exec -T mysql mysql -uwalletlab -plocalDemo42"
set "API=http://127.0.0.1:8080"
```

### B · Verify users

For each environment, use its own `DB` and `API` values. Start here after switching environments.

```bat
curl.exe -i %API%/users/100
curl.exe -i %API%/users/101
%DB% -e "SELECT id,user_id,balance FROM shardwallet1.wallet UNION ALL SELECT id,user_id,balance FROM shardwallet2.wallet;"
```

**Pass** · HTTP 200 for Alice and Bob. A fresh lab has zero wallets. If you see existing wallets for these users, skip creation and funding. Check their balances before any further transfer.

### C · Create wallets once

```bat
curl.exe -i -H "Content-Type: application/json" -d "{\"userId\":100}" %API%/wallets
curl.exe -i -H "Content-Type: application/json" -d "{\"userId\":101}" %API%/wallets
%DB% -e "SELECT id,user_id,balance FROM shardwallet1.wallet; SELECT id,user_id,balance FROM shardwallet2.wallet;"
```

**Pass** · Two HTTP 201 responses. The first schema contains the wallet for user 100 and the second contains the wallet for 101. Both balances are zero. Copy the full generated **wallet IDs** from the SQL result when prompted. Keep them as text to avoid rounding large Snowflake IDs.

```bat
set /p WA=Wallet ID for Alice:
set /p WB=Wallet ID for Bob:
curl.exe -i %API%/wallets/%WA%/balance
curl.exe -i %API%/wallets/%WB%/balance
```

### D · Fund each wallet once

```bat
curl.exe -i -H "Content-Type: application/json" -d "{\"amount\":100.00}" %API%/wallets/100/credit
curl.exe -i -H "Content-Type: application/json" -d "{\"amount\":20.00}" %API%/wallets/101/credit
curl.exe -sS %API%/wallets/%WA%/balance
curl.exe -sS %API%/wallets/%WB%/balance
```

**Pass** · Alice has 100.00 and Bob has 20.00. The credit route takes a user ID. The balance route takes a wallet ID.

### E · Transfer across schemas

```text
Alice (user 100)           Bob (user 101)
shardwallet1               shardwallet2
   100.00                      20.00
     | debit 25.00               |
    75.00 ---------------------> | credit 25.00
                               45.00
           transaction -> SUCCESS
           Saga        -> COMPLETED
```

Despite their names, `fromWalletId` and `toWalletId` reach queries on `userId`. Send the user IDs. Submit once. The course has no idempotency key.

```bat
curl.exe -i -H "Content-Type: application/json" -d "{\"fromWalletId\":100,\"toWalletId\":101,\"amount\":25.00,\"description\":\"Lunch\"}" %API%/transactions
```

Expected HTTP 201 with a numeric `sagaInstanceId`. Copy that entire number at the prompt.

```bat
set /p SID=Saga ID:
curl.exe -sS %API%/wallets/%WA%/balance
curl.exe -sS %API%/wallets/%WB%/balance
```

### F · Verify the committed result

The coordinator, transaction and step rows each route by their own primary key. Search both schemas. Enter only the numeric Saga ID.

```bat
%DB% -e "SELECT user_id,balance FROM shardwallet1.wallet WHERE user_id=100 UNION ALL SELECT user_id,balance FROM shardwallet2.wallet WHERE user_id=101;"
%DB% -e "SELECT id,status,amount FROM shardwallet1.transaction WHERE saga_instance_id=%SID% UNION ALL SELECT id,status,amount FROM shardwallet2.transaction WHERE saga_instance_id=%SID%;"
%DB% -e "SELECT id,status,current_step FROM shardwallet1.saga_instance WHERE id=%SID% UNION ALL SELECT id,status,current_step FROM shardwallet2.saga_instance WHERE id=%SID%;"
%DB% -e "SELECT step_name,status FROM shardwallet1.saga_step WHERE saga_instance_id=%SID% UNION ALL SELECT step_name,status FROM shardwallet2.saga_step WHERE saga_instance_id=%SID%;"
```

| Check | Expected after one successful transfer |
|---|---|
| Wallets | 75.00 + 45.00 = 120.00 |
| Transaction | One SUCCESS row for 25.00 |
| Saga | One COMPLETED row |
| Steps | DEBIT_SOURCE_WALLET_STEP, CREDIT_DESTINATION_WALLET_STEP and UPDATE_TRANSACTION_STATUS_STEP each have ordinal 2 |

`SagaStep.status` uses the enum ordinal. `SagaInstance.status` uses its string name. If a request times out, inspect both schemas before deciding what to do. Blind retries can duplicate transfers.

### G · Reject malformed input without moving funds

```bat
curl.exe -i -H "Content-Type: application/json" -d "{\"amount\":\"invalid\"}" %API%/wallets/100/credit
curl.exe -sS %API%/wallets/%WA%/balance
```

**Pass** · Expect HTTP 400 and Alice still at 75.00. This checks request parsing. It does not exercise compensation.

## 9 Docker

### A · Build for container networking

Stop the host API with Ctrl+C. Keep the existing Compose MySQL running. The `-PcontainerDb` flag changes both JDBC hosts in the packaged resource to `mysql:3306`. The schemas and algorithms remain the same.

```bat
gradlew.bat -Plab -PcontainerDb clean bootJar
findstr /C:"jdbc:mysql://mysql:3306" build\resources\main\sharding.yml
jar tf build\libs\wallet.jar | findstr /I "sharding.yml shardingsphere-jdbc mysql-connector"
```

**Pass** · Two JDBC URLs and the packaged YAML, driver and connector are present.

**`Dockerfile`**

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/wallet.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

**`compose.api.yaml`**

```yaml
services:
  api:
    image: wallet-course:lab
    build: .
    environment:
      SPRING_JPA_HIBERNATE_DDL_AUTO: "none"
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      mysql:
        condition: service_healthy
```

### B · Run the container and inspect the same data

```bat
set "DC=docker compose -f compose.yaml -f compose.api.yaml"
%DC% config --quiet
%DC% up -d --build
%DC% ps
%DC% logs --tail=80 api
curl.exe -i %API%/users/100
curl.exe -sS %API%/wallets/%WA%/balance
curl.exe -sS %API%/wallets/%WB%/balance
```

**Pass** · After startup, Alice and Bob still have 75.00 and 45.00. Docker reused the same volume. Do not initialize those wallets again.

### C · Transfer back and restart

```bat
curl.exe -i -H "Content-Type: application/json" -d "{\"fromWalletId\":101,\"toWalletId\":100,\"amount\":5.00,\"description\":\"Return\"}" %API%/transactions
set /p SID=New Saga ID:
%DC% restart api
%DC% logs --tail=60 api
```

Wait for startup. Run the four SQL checks from Step 8 F with the new ID. Expect Alice 80.00, Bob 40.00, SUCCESS for 5.00 and all three steps completed. Then stop Compose, preserving its volume.

```bat
%DC% down
docker image inspect wallet-course:lab --format "{{.Id}}"
```

## 10 Kubernetes

### A · Create an isolated local cluster

```text
CMD localhost:8080
       | port-forward
       v
  Service wallet --> Deployment wallet (1 pod)
                              |
                        Service mysql
                              |
                     Deployment mysql (1 pod)
                              |
                     PVC + both schemas
```

Use a fresh kind cluster. Its database starts empty except for the two seeded users. The Compose volume remains separate.

```bat
kind version
kubectl version --client
kind create cluster --name wallet-course
kind load docker-image wallet-course:lab --name wallet-course
set "K=kubectl --context kind-wallet-course"
%K% get nodes
%K% get storageclass
%K% create configmap wallet-init --from-file=01-init.sql=init.sql
```

**Pass** · The node is Ready, a default storage class exists and the init ConfigMap was created. Keep the `K` variable scoped to this cluster.

### B · Deploy MySQL first

**`k8s-db.yaml`**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wallet-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  selector: {app: mysql}
  ports:
    - port: 3306
      targetPort: 3306
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  strategy: {type: Recreate}
  selector:
    matchLabels: {app: mysql}
  template:
    metadata:
      labels: {app: mysql}
    spec:
      containers:
        - name: mysql
          image: mysql:8.4
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: disposableRoot42
          volumeMounts:
            - {name: data, mountPath: /var/lib/mysql}
            - {name: init, mountPath: /docker-entrypoint-initdb.d, readOnly: true}
          readinessProbe:
            exec:
              command: ["mysql", "-h127.0.0.1", "-uwalletlab", "-plocalDemo42", "-e", "SELECT id FROM shardwallet2.user WHERE id=101"]
            periodSeconds: 5
            timeoutSeconds: 4
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: wallet-data
        - name: init
          configMap:
            name: wallet-init
```

```bat
%K% apply -f k8s-db.yaml
%K% rollout status deployment/mysql --timeout=300s
%K% get pvc
set "DB=kubectl --context kind-wallet-course exec deployment/mysql -- mysql -uwalletlab -plocalDemo42"
%DB% -e "SHOW TABLES FROM shardwallet1; SHOW TABLES FROM shardwallet2;"
```

**Pass** · The volume is Bound and both schemas show five tables.

### C · Deploy the same API image

**`k8s-api.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wallet
spec:
  replicas: 1
  strategy: {type: Recreate}
  selector:
    matchLabels: {app: wallet}
  template:
    metadata:
      labels: {app: wallet}
    spec:
      containers:
        - name: wallet
          image: wallet-course:lab
          imagePullPolicy: Never
          env:
            - name: SPRING_JPA_HIBERNATE_DDL_AUTO
              value: "none"
          readinessProbe:
            httpGet:
              path: /users/100
              port: 8080
            periodSeconds: 5
            timeoutSeconds: 4
---
apiVersion: v1
kind: Service
metadata:
  name: wallet
spec:
  selector: {app: wallet}
  ports:
    - port: 8080
      targetPort: 8080
```

```bat
%K% apply -f k8s-api.yaml
%K% rollout status deployment/wallet --timeout=240s
%K% get pods,svc
%K% logs deployment/wallet --tail=60
```

**Pass** · Both workloads are Ready. In the second CMD window run the following command and leave it open.

```bat
kubectl --context kind-wallet-course port-forward service/wallet 8080:8080
```

### D · Repeat the transfer in Kubernetes

Back in the first CMD, retain the Kubernetes `DB` variable from Step 10 B.

```bat
set "API=http://127.0.0.1:8080"
curl.exe -i %API%/users/100
%DB% -e "SELECT COUNT(*) FROM shardwallet1.wallet; SELECT COUNT(*) FROM shardwallet2.wallet;"
```

**Pass** · HTTP 200 and two zero counts on a fresh cluster. Repeat **Step 8 B through G** with these variables. Capture new wallet IDs and the new Saga ID. Expect 75.00 and 45.00 and three completed steps.

### E · Restart the API pod

```bat
%K% rollout restart deployment/wallet
%K% rollout status deployment/wallet --timeout=240s
%K% get pods
```

The old port-forward may close. Run it again in the second CMD. In the first window check persistence.

```bat
curl.exe -sS %API%/wallets/%WA%/balance
curl.exe -sS %API%/wallets/%WB%/balance
%DB% -e "SELECT status FROM shardwallet1.saga_instance WHERE id=%SID% UNION ALL SELECT status FROM shardwallet2.saga_instance WHERE id=%SID%;"
```

**Pass** · The balances still read 75.00 and 45.00 and the Saga remains COMPLETED. This verifies persistence across an API restart. Recovery of a partially completed Saga is a separate concern.

### F · Observe a missing recipient on the disposable cluster

Run this last, with the two test wallets only. Confirm that user 999 has no wallet and Alice has 75.00. Stop if either check differs.

```bat
%DB% -e "SELECT COUNT(*) FROM shardwallet2.wallet WHERE user_id=999;"
curl.exe -sS %API%/wallets/%WA%/balance
curl.exe -i -H "Content-Type: application/json" -d "{\"fromWalletId\":100,\"toWalletId\":999,\"amount\":1.00,\"description\":\"Missing recipient\"}" %API%/transactions
%K% logs deployment/wallet --tail=100
curl.exe -sS %API%/wallets/%WA%/balance
%DB% -e "SELECT id,status,current_step FROM shardwallet1.saga_instance UNION ALL SELECT id,status,current_step FROM shardwallet2.saga_instance;"
```

**Check** · Alice should still have 75.00. A lower balance is a failed safety check. If a new Saga ID exists, use Step 8 F to inspect its rows. A reversal requires evidence of the completed debit and compensating action. HTTP 500 and no new rows may indicate rollback of the outer transaction. An unchanged balance alone cannot prove compensation.

## 11 Troubleshooting

| Symptom | First check |
|---|---|
| Port 3306 occupied | Free the host port before starting Compose. Keep the course URL consistent. |
| Access denied or missing tables | Inspect `docker compose logs mysql` or `%K% logs deployment/mysql`. The init SQL runs only on a fresh data directory. |
| API cannot reach MySQL | Verify localhost for the host run and mysql for both container runs. Rebuild with the correct flag. |
| No matching Saga step | Check generated service names in `build/labJava` against the factory keys. |
| HTTP 201 but wrong balance | Inspect all four Step 8 F queries and the API logs. Do not submit a second payment to fix an unknown outcome. |
| Image unavailable in kind | Repeat `kind load docker-image wallet-course:lab --name wallet-course`. |
| Pod stuck or restarting | Run `%K% describe deployment wallet` and `%K% logs deployment/wallet --previous`. |

**Optional cleanup** · Stop port-forwarding with Ctrl+C. This command deletes the dedicated kind cluster and its lab data. The Compose volume is independent.

```bat
kind delete cluster --name wallet-course
```
