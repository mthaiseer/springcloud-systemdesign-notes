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

[1 Setup](#1-setup) · [2 Model](#2-model) · [3 Repositories](#3-repositories) · [4 DTOs](#4-dtos) · [5 Services](#5-services) · [6 Saga](#6-saga) · [7 Controllers](#7-controllers) · [8 Walkthrough](#8-walkthrough)

All 36 Java files below come from the supplied course source. Only the two database passwords are masked. The diagrams and reading checks explain the existing code.

## 1 Setup

Use the original course build. The paste contains no build file, dependency versions, wrapper, database creation script or tests. The two schemas must already exist and the configured account needs access to both.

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

Restore your local database password at both `<redacted>` markers before running the course project.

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

## 8 Walkthrough

### Trace one request

| Order | Existing endpoint | What to follow |
|---|---|---|
| 1 | `POST /users` | Create two users and record their generated IDs |
| 2 | `POST /wallets` | Open one wallet per user and record each wallet ID |
| 3 | `POST /wallets/{userId}/credit` | Fund the sender with 100 and recipient with 20 |
| 4 | `POST /transactions` | Use the two user IDs in the transfer fields, amount 25 and a description |
| 5 | `GET /wallets/{id}/balance` | Read both resulting balances using wallet IDs |

For a cross-shard example, choose an even sender user ID and an odd recipient user ID. The following numbers illustrate the intended successful path.

| Step | Sender on shardwallet1 | Recipient on shardwallet2 | Transfer |
|---|---:|---:|---|
| Created | 100 | 20 | PENDING |
| Debit | 75 | 20 | PENDING |
| Credit | 75 | 45 | PENDING |
| Update status | 75 | 45 | SUCCESS |

### What to check in the unchanged source

- **Compilation** · `SagaInstance` imports Jackson’s `JsonSubTypes.Type` and Calcite’s `JsonType`. The supplied `@Type(JsonType.class)` is incompatible with that annotation. The original source is preserved here.
- **Balance safety** · The debit step subtracts directly. It bypasses `Wallet.hasSufficientBalance`. The bulk update can affect several wallets belonging to one user.
- **Transaction boundaries** · `initiateTransfer` has an outer `@Transactional`. The annotations alone do not establish an independent commit for each step.
- **Compensation** · The completed-step query has no reverse ordering. The orchestrator reloads the stored context without persisting the step’s later map changes. A missing completed step can also cause a null dereference.
- **Result** · The controller returns a Saga ID when the service returns normally. Check the persisted transaction, Saga and step statuses before treating a transfer as successful.

These are reading checks for the original course project. No execution results are claimed.
