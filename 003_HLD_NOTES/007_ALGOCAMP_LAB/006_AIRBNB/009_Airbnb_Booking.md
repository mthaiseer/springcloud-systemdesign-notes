# 009 · Airbnb booking with Spring Boot, MySQL and Redis

[1 Setup](#1-setup) · [2 Entities](#2-entities) · [3 Repositories](#3-repositories) · [4 Booking rules](#4-booking-rules) · [5 Events](#5-events) · [6 API](#6-api) · [7 Postman](#7-postman) · [8 Docker](#8-docker) · [9 Kubernetes](#9-kubernetes) · [10 Review](#10-review)

## Tools and features at a glance

| Tool | What you will build or inspect |
|---|---|
| Java 21 · Spring Boot 4.0.2 · Gradle Groovy | One booking API with background event handling |
| Spring Data JPA · MySQL 8.4 | Listings, guests, bookings and availability |
| Redis 7.4 | Two-minute booking lock, cached booking JSON and a FIFO event queue |
| Jackson 3 · Lombok | Map JSON, build objects and generate accessors |
| Postman Desktop | Create, confirm and cancel using the returned ID and key |
| Docker Compose · kind · kubectl | Run locally, then in containers, then on local Kubernetes |

**Course source** · All 30 Java files are reproduced in dependency order. The original properties are shown with the database password masked. The build, seed data, environment overrides, deployment files and Postman tests are lab additions. The supplied source contains no GET endpoint, payment flow or geospatial search.

**What was tested** · All six Postman requests passed against the course Java running on Spring Boot with Redis 7.4 and H2 in MySQL mode. Redis showed CONFIRMED, CANCELLED and CONFIRMED for the three scenarios. The live MySQL, Gradle, Docker and Kubernetes steps below are local verification instructions.

### Use case

Mira books Garden Studio in Bucharest. The price is 120 per night. June 10 to June 12 costs **2 × 120 = 240**. Then she confirms. A second booking on different dates lets her try cancellation.

```text
Postman                        Spring Boot                         Data
 POST  ---------------------> BookingService -----------------> MySQL
                               |    |
                               |    +-------------------------> Redis lock
                               +------------------------------> booking JSON

 PUT   ---------------------> BookingService --> Redis list: saga:events
                                                  |
                             scheduled consumer <-+
                                       |
                                event processor
                                /             \
                      booking handler     availability handler
                              |                    |
                        status + cache         calendar rows
```

The POST creates a pending booking. The PUT queues a request. Inspect MySQL and Redis after the handlers finish. A 200 response on its own does not prove confirmation.

## 1 Setup

Use Windows CMD. Install JDK 21, Gradle 8.14.3, Docker Desktop with Linux containers and Postman Desktop. Steps 1–8 work without Kubernetes. Install kind and kubectl before Step 9.

```bat
java -version
gradle -v
docker version
docker compose version
mkdir AirbnbBookingSpring
cd AirbnbBookingSpring
```

```text
AirbnbBookingSpring/
+-- settings.gradle
+-- build.gradle
+-- compose.yaml
+-- compose.api.yaml
+-- Dockerfile
+-- k8s/
|   +-- data.yaml
|   +-- api.yaml
+-- src/main/
    +-- java/com/example/AirbnbBookingSpring/
    |   +-- AirbnbBookingSpringApplication.java
    |   +-- configurations/
    |   +-- models/
    |   |   +-- readModels/
    |   +-- repositories/
    |   |   +-- reads/
    |   |   +-- writes/
    |   +-- dtos/
    |   +-- services/
    |   |   +-- concurrency/
    |   |   +-- handlers/
    |   +-- saga/
    |   +-- controllers/
    +-- resources/
        +-- application.properties
        +-- application-lab.properties
        +-- data.sql
```

### A · Add the build

Keep the capital letters in `com.example.AirbnbBookingSpring` and `readModels`. The paste has no build file. These versions support the supplied `tools.jackson` imports.

**`settings.gradle`**

```groovy
rootProject.name = 'airbnb-booking'
```

**`build.gradle`**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.2'
}

java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
repositories { mavenCentral() }

dependencies {
    def bom = platform('org.springframework.boot:spring-boot-dependencies:4.0.2')
    implementation bom
    annotationProcessor bom
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    runtimeOnly 'com.mysql:mysql-connector-j'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}

tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}
tasks.named('bootJar') { archiveFileName = 'booking.jar' }
```

```bat
gradle wrapper --gradle-version 8.14.3
gradlew.bat --version
```

### B · Start MySQL and Redis

These credentials are disposable examples. Use a fresh project folder and fictional bookings.

**`compose.yaml`**

```yaml
name: airbnbcourse
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: airbnbspringdemo
      MYSQL_USER: booking
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: labroot
    ports:
      - "127.0.0.1:3310:3306"
    volumes:
      - db:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysql", "-h127.0.0.1", "-ubooking", "-plabpass", "airbnbspringdemo", "-e", "SELECT 1"]
      interval: 5s
      timeout: 4s
      retries: 36
  redis:
    image: redis:7.4
    ports:
      - "127.0.0.1:6380:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 15
volumes:
  db:
```

```bat
docker compose config --quiet
docker compose up -d --wait
docker compose ps
docker compose exec -T redis redis-cli PING
docker compose exec -T mysql mysql -ubooking -plabpass airbnbspringdemo -e "SELECT DATABASE();" 
```

**Pass** · Both services are healthy. Expect `PONG` and `airbnbspringdemo`.

### C · Connect the course project

Save the masked course configuration as shown. Always activate the lab profile for this walkthrough. Its separate settings override the password and ports.

**`src/main/resources/application.properties`**

```properties
spring.application.name=AirbnbBookingSpring

spring.datasource.url=jdbc:mysql://localhost:3306/airbnbspringdemo
spring.datasource.username=root
spring.datasource.password=<redacted>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver


#Redis config
spring.data.redis.host=localhost
spring.data.redis.port=6379


server.port=3000
```

**`src/main/resources/application-lab.properties`**

```properties
spring.datasource.url=jdbc:mysql://${DB_HOST:127.0.0.1}:${DB_PORT:3310}/airbnbspringdemo?sslMode=DISABLED&allowPublicKeyRetrieval=true
spring.datasource.username=booking
spring.datasource.password=${DB_PASSWORD:labpass}
spring.data.redis.host=${REDIS_HOST:127.0.0.1}
spring.data.redis.port=${REDIS_PORT:6380}
spring.data.redis.repositories.enabled=false
spring.jpa.open-in-view=false
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
```

The application uses RedisTemplate directly. Disabling Redis repository discovery leaves that template available. Deferred initialization runs the seed SQL after Hibernate creates the tables. Add the seed after completing the model.

### 01 · AirbnbBookingSpringApplication

The root class starts the web app. Scheduling enables the event consumer added later.

```text
+--------------------------------+
| AirbnbBookingSpringApplication |
+--------------------------------+
| + main(String[] args)          |
+--------------------------------+
    |
    +-- starts SpringApplication
    +-- enables scheduled work
```

**`src/main/java/com/example/AirbnbBookingSpring/AirbnbBookingSpringApplication.java`**

```java
package com.example.AirbnbBookingSpring;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableScheduling
public class AirbnbBookingSpringApplication {

	public static void main(String[] args) {
		SpringApplication.run(AirbnbBookingSpringApplication.class, args);
	}

}
```

**Compile checkpoint 1** · The application entry point compiles. Wait until Step 6 to start the API.

```bat
gradlew.bat classes
```

## 2 Entities

Each diagram keeps the earlier relationships visible. `1` means one, `0..1` means optional and `0..*` means any number. The IDs express logical relationships. The course has no JPA association annotations or database foreign keys for these links.

### 02 · User

Mira is guest 7. The service stores her ID without checking this row.

```text
+-------------------+
|        User       |
+-------------------+
| - Long id         |
| - String name     |
| - String email    |
| - String password |
+-------------------+
    |
    +-- maps to MySQL user
```

**`src/main/java/com/example/AirbnbBookingSpring/models/User.java`**

```java
package com.example.AirbnbBookingSpring.models;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Data
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;

    private String password;
    
}
```

### 03 · Airbnb

Garden Studio is listing 1. Its pricePerNight is 120. The listing has no owner field.

```text
+----------------------+
|        Airbnb        |
+----------------------+
| - Long id            |
| - String name        |
| - String description |
| - String location    |
| - Long pricePerNight |
+----------------------+
    |
    +-- maps to MySQL airbnb
```

```text
[User 7]                  [Airbnb 1]   (independent so far)
```

**`src/main/java/com/example/AirbnbBookingSpring/models/Airbnb.java`**

```java
package com.example.AirbnbBookingSpring.models;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Data
public class Airbnb {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String description;

    private String location;

    @Column(nullable = false)
    private Long pricePerNight;
}
```

### 04 · Booking

One guest can make multiple bookings. One listing can receive multiple bookings. Each booking contains both IDs.

```text
+-------------------------------+
|            Booking            |
+-------------------------------+
| - Long id                     |
| - Long userId                 |
| - Long airbnbId               |
| - double totalPrice           |
| - BookingStatus bookingStatus |
| - String idempotencyKey       |
| - LocalDate checkInDate       |
| - LocalDate checkOutDate      |
+-------------------------------+
    |
    +-- userId refers to User
    +-- airbnbId refers to Airbnb
```

```text
+----------------+                      +------------------+
| User           |                      | Airbnb           |
| id = 7         |                      | id = 1           |
+----------------+                      +------------------+
         | 1                                     | 1
         | userId                       airbnbId |
         | 0..*                             0..* |
     +------------------------------------------------+
     | Booking                                        |
     | userId, airbnbId, dates, status, totalPrice    |
     +------------------------------------------------+
```

**`src/main/java/com/example/AirbnbBookingSpring/models/Booking.java`**

```java
package com.example.AirbnbBookingSpring.models;
import java.time.LocalDate;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Data
public class Booking {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private Long userId;

    @Column(nullable = false)
    private Long airbnbId;

    @Column(nullable = false)
    private double totalPrice;


    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    @Builder.Default
    private BookingStatus bookingStatus = BookingStatus.PENDING;

    @Column(unique = true)
    private String idempotencyKey;

    private LocalDate checkInDate;

    private LocalDate checkOutDate;



    public enum BookingStatus {
        PENDING, CONFIRMED, CANCELLED;
    }

}
```

### 05 · Availability

Each row represents one listing date. A free row has a null bookingId. The listing at the bottom repeats the same Airbnb for readability.

```text
+-------------------+
|    Availability   |
+-------------------+
| - Long id         |
| - String airbnbId |
| - LocalDate date  |
| - Long bookingId  |
+-------------------+
    |
    +-- airbnbId refers to Airbnb
    +-- bookingId optionally refers to Booking
```

```text
+----------------+                      +------------------+
| User           |                      | Airbnb           |
| id = 7         |                      | id = 1           |
+----------------+                      +------------------+
         | 1                                     | 1
         | userId                       airbnbId |
         | 0..*                             0..* |
     +------------------------------------------------+
     | Booking                                        |
     | userId, airbnbId, dates, status, totalPrice    |
     +------------------------------------------------+
               | 0..1
               | bookingId is nullable
               | 0..*
     +-------------------------+            +------------+
     | Availability            | 0..* --- 1 | Airbnb     |
     | airbnbId, date          |            | same id 1  |
     +-------------------------+            +------------+
```

**`src/main/java/com/example/AirbnbBookingSpring/models/Availability.java`**

```java
package com.example.AirbnbBookingSpring.models;

import java.time.LocalDate;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Entity
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Data
public class Availability {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String airbnbId;

    @Column(nullable = false)
    private LocalDate date;
    
    private Long bookingId; // null if available
}
```

**Compile checkpoint 2** · Four entity classes and the nested BookingStatus enum now compile.

```bat
gradlew.bat classes
```

### Seed one guest, one listing and nine dates

The course has no listing creation API. The following fixture supplies everything the three Postman scenarios need. Stable primary keys and INSERT IGNORE preserve existing rows on restart.

**`src/main/resources/data.sql`**

```sql
INSERT IGNORE INTO `user` (id, name, email)
VALUES (7, 'Mira', 'mira@example.test');

INSERT IGNORE INTO airbnb (id, name, description, location, price_per_night)
VALUES (1, 'Garden Studio', 'One bedroom', 'Bucharest', 120);

INSERT IGNORE INTO availability (id, airbnb_id, `date`, booking_id) VALUES
    (10, 1, '2035-06-10', NULL),
    (11, 1, '2035-06-11', NULL),
    (12, 1, '2035-06-12', NULL),
    (15, 1, '2035-06-15', NULL),
    (16, 1, '2035-06-16', NULL),
    (17, 1, '2035-06-17', NULL),
    (20, 1, '2035-06-20', NULL),
    (21, 1, '2035-06-21', NULL),
    (22, 1, '2035-06-22', NULL);
```

| Scenario | Check-in → checkout | Charged nights | Calendar rows matched |
|---|---|---:|---:|
| A · Confirm | June 10 → 12, 2035 | 2 | 3 |
| B · Cancel | June 15 → 17, 2035 | 2 | 3 |
| C · Docker | June 20 → 22, 2035 | 2 | 3 |

**Why three rows?** `ChronoUnit.DAYS.between` prices two nights. The supplied repository uses inclusive `BETWEEN`, so it also touches the checkout date. The fixture makes this visible.

## 3 Repositories

### 06 · UserWriteRepository

Lookup by email is available even though the booking flow does not call it.

```text
+---------------------+
| UserWriteRepository |
+---------------------+
| + findByEmail()     |
+---------------------+
    |
    +-- extends JpaRepository<User, Long>
    +-- manages User
```

**`src/main/java/com/example/AirbnbBookingSpring/repositories/writes/UserWriteRepository.java`**

```java
package com.example.AirbnbBookingSpring.repositories.writes;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.AirbnbBookingSpring.models.User;

@Repository
public interface UserWriteRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);
    
}
```

### 07 · AirbnbWriteRepository

The first booking lookup loads the nightly price.

```text
+-----------------------+
| AirbnbWriteRepository |
+-----------------------+
| + findById()          |
+-----------------------+
    |
    +-- extends JpaRepository<Airbnb, Long>
    +-- manages Airbnb
```

**`src/main/java/com/example/AirbnbBookingSpring/repositories/writes/AirbnbWriteRepository.java`**

```java
package com.example.AirbnbBookingSpring.repositories.writes;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.AirbnbBookingSpring.models.Airbnb;

@Repository
public interface AirbnbWriteRepository extends JpaRepository<Airbnb, Long> {
    
    Optional<Airbnb> findById(Long id);
}
```

### 08 · BookingWriteRepository

Find the booking by ID or by the unique idempotency key.

```text
+--------------------------+
|  BookingWriteRepository  |
+--------------------------+
| + findById()             |
| + findByAirbnbId()       |
| + findByIdempotencyKey() |
+--------------------------+
    |
    +-- extends JpaRepository<Booking, Long>
    +-- manages Booking
```

**`src/main/java/com/example/AirbnbBookingSpring/repositories/writes/BookingWriteRepository.java`**

```java
package com.example.AirbnbBookingSpring.repositories.writes;

import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import com.example.AirbnbBookingSpring.models.Booking;

import jakarta.persistence.LockModeType;

@Repository
public interface BookingWriteRepository extends JpaRepository<Booking, Long> {

    Optional<Booking> findById(Long id);
    
    List<Booking> findByAirbnbId(String airbnbId);

    Optional<Booking> findByIdempotencyKey(String idempotencyKey);

    // @Lock(LockModeType.PESSIMISTIC_WRITE)
    // @Query("SELECT b FROM Booking b WHERE b.id = :id")
    // Optional<Booking> findByIdWithLock( @Param("id") Long id);

}
```

### 09 · AvailabilityWriteRepository

Count occupied rows, read the date range and update matching rows after an event.

```text
+----------------------------------+
|   AvailabilityWriteRepository    |
+----------------------------------+
| + findByBookingId()              |
| + findByAirbnbId()               |
| + findByAirbnbIdAndDateBetween() |
+----------------------------------+
    |
    +-- extends JpaRepository<Availability, Long>
    +-- manages Availability
```

**`src/main/java/com/example/AirbnbBookingSpring/repositories/writes/AvailabilityWriteRepository.java`**

```java
package com.example.AirbnbBookingSpring.repositories.writes;

import java.time.LocalDate;
import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import com.example.AirbnbBookingSpring.models.Availability;

@Repository
public interface AvailabilityWriteRepository extends JpaRepository<Availability, Long> {
    
    List<Availability> findByBookingId(Long bookingId);

    List<Availability> findByAirbnbId(Long airbnbId);

    // SELECT * FROM availability WHERE airbnb_id = airbnbdId AND date BETWEEN startDate AND endDate;
    List<Availability> findByAirbnbIdAndDateBetween(Long airbnbId, LocalDate startDate, LocalDate endDate);


    // SELECT COUNT(*) FROM availability WHERE airbnb_id = airbnbdId AND date BETWEEN startDate AND endDate AND booking_id IS NOT NULL;
    Long countByAirbnbIdAndDateBetweenAndBookingIdIsNotNull(Long airbnbId, LocalDate startDate, LocalDate endDate);

    // UPDATE availability SET booking_id = bookingId where airbnb_id = airbnbId and date BETWEEN startDate AND endDate;
    @Modifying
    @Query("UPDATE Availability a SET a.bookingId = :bookingId WHERE a.airbnbId = :airbnbId AND a.date BETWEEN :startDate AND :endDate")
    void updateBookingIdByAirbnbIdAndDateBetween(Long bookingId, Long airbnbId, LocalDate startDate, LocalDate endDate);
    
}
```

**Compile checkpoint 3** · The MySQL repository interfaces compile. Startup will also validate the queries.

```bat
gradlew.bat classes
```

### 10 · AvailabilityReadModel

The read model exposes availability as a Boolean and stores the date as text.

```text
+-----------------------+
| AvailabilityReadModel |
+-----------------------+
| - Long id             |
| - Long airbnbId       |
| - String date         |
| - Long bookingId      |
| - Boolean isAvailable |
+-----------------------+
    |
    +-- represents Availability
```

**`src/main/java/com/example/AirbnbBookingSpring/models/readModels/AvailabilityReadModel.java`**

```java
package com.example.AirbnbBookingSpring.models.readModels;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;


@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AvailabilityReadModel {
    
    private Long id;

    private Long airbnbId;

    private String date;

    private Long bookingId;

    private Boolean isAvailable;
}
```

### 11 · AirbnbReadModel

The listing read model can carry a list of calendar entries.

```text
+--------------------------------------------+
|              AirbnbReadModel               |
+--------------------------------------------+
| - Long id                                  |
| - String name                              |
| - String description                       |
| - String location                          |
| - Long pricePerNight                       |
| - List<AvailabilityReadModel> availability |
+--------------------------------------------+
    |
    +-- 1 AirbnbReadModel contains 0..* AvailabilityReadModel
```

**`src/main/java/com/example/AirbnbBookingSpring/models/readModels/AirbnbReadModel.java`**

```java
package com.example.AirbnbBookingSpring.models.readModels;

import java.util.List;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;


@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class AirbnbReadModel {

    private Long id;

    private String name;

    private String description;

    private String location;

    private Long pricePerNight;

    private List<AvailabilityReadModel> availability;
    
}
```

### 12 · BookingReadModel

This is the JSON shape actually written by the booking flow.

```text
+--------------------------+
|     BookingReadModel     |
+--------------------------+
| - Long id                |
| - Long airbnbId          |
| - Long userId            |
| - double totalPrice      |
| - String bookingStatus   |
| - String idempotencyKey  |
| - LocalDate checkInDate  |
| - LocalDate checkOutDate |
+--------------------------+
    |
    +-- one snapshot per cached booking ID
```

**`src/main/java/com/example/AirbnbBookingSpring/models/readModels/BookingReadModel.java`**

```java
package com.example.AirbnbBookingSpring.models.readModels;

import java.time.LocalDate;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;


@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class BookingReadModel {

    private Long id;

    private Long airbnbId;

    private Long userId;

    private double totalPrice;

    private String bookingStatus;

    private String idempotencyKey;

    private LocalDate checkInDate;

    private LocalDate checkOutDate;
    
}
```

### 13 · RedisConfig

The same string-based Redis template carries lock values, JSON and queue entries.

```text
+-------------------+
|    RedisConfig    |
+-------------------+
| + redisTemplate() |
+-------------------+
    |
    +-- creates RedisTemplate<String, String>
```

**`src/main/java/com/example/AirbnbBookingSpring/configurations/RedisConfig.java`**

```java
package com.example.AirbnbBookingSpring.configurations;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, String> redisTemplate(RedisConnectionFactory redisConnectionFactory) {

        RedisTemplate<String, String> template = new RedisTemplate<>();
        template.setConnectionFactory(redisConnectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new StringRedisSerializer());
        return template;
    }
    
}
```

### 14 · RedisReadRepository

The idempotency lookup scans booking keys. Its listing and calendar reads are not exposed as HTTP endpoints.

```text
+-----------------------------------------------+
|              RedisReadRepository              |
+-----------------------------------------------+
| - RedisTemplate<String, String> redisTemplate |
| - ObjectMapper objectMapper                   |
| + findAirbnbById()                            |
| + findAllAirbnbs()                            |
| + findBookingById()                           |
+-----------------------------------------------+
    |
    +-- reads AirbnbReadModel, AvailabilityReadModel and BookingReadModel
```

**`src/main/java/com/example/AirbnbBookingSpring/repositories/reads/RedisReadRepository.java`**

```java
package com.example.AirbnbBookingSpring.repositories.reads;

import java.util.List;
import java.util.Set;
import java.util.stream.Collectors;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Repository;

import com.example.AirbnbBookingSpring.models.readModels.AirbnbReadModel;
import com.example.AirbnbBookingSpring.models.readModels.AvailabilityReadModel;
import com.example.AirbnbBookingSpring.models.readModels.BookingReadModel;

import lombok.RequiredArgsConstructor;
import tools.jackson.core.JacksonException;
import tools.jackson.databind.ObjectMapper;

@Repository
@RequiredArgsConstructor
public class RedisReadRepository {

    public static final String AIRBNB_KEY_PREFIX = "airbnb:";
    public static final String BOOKING_KEY_PREFIX = "booking:";
    public static final String AVAILABILITY_KEY_PREFIX = "availability:";
    
    private final RedisTemplate<String, String> redisTemplate;
    private final ObjectMapper objectMapper;


    public AirbnbReadModel findAirbnbById(Long id) {
        String key = AIRBNB_KEY_PREFIX + id;

        String value = redisTemplate.opsForValue().get(key);

        if (value == null) {
            return null;
        }

        try {
            return objectMapper.readValue(value, AirbnbReadModel.class);
        } catch (JacksonException e) {
            throw new RuntimeException("Failed to parse Airbnb read model from Redis", e);
        }
       
    }

    public List<AirbnbReadModel> findAllAirbnbs() {
        Set<String> keys = redisTemplate.keys(AIRBNB_KEY_PREFIX + "*");

        if (keys.isEmpty() || keys == null) {
            return List.of(); // empty list
        }

        return keys.stream()
        .map(key -> {
            String value = redisTemplate.opsForValue().get(key);
            if (value == null) {
                return null;
            }
            try {
                return objectMapper.readValue(value, AirbnbReadModel.class);
            } catch (JacksonException e) {
                throw new RuntimeException("Failed to parse Airbnb read model from Redis", e);
            }
        })
        .filter(airbnb -> airbnb != null)
        .collect(Collectors.toList());
    }

    public BookingReadModel findBookingById(Long id) {
        String key = BOOKING_KEY_PREFIX + id;

        String value = redisTemplate.opsForValue().get(key);

        if (value == null) {
            return null;
        }

        try {
            return objectMapper.readValue(value, BookingReadModel.class);
        } catch (JacksonException e) {
            throw new RuntimeException("Failed to parse Airbnb read model from Redis", e);
        }
       
    }

    public AvailabilityReadModel findAvailabilityById(Long id) {
        String key = AVAILABILITY_KEY_PREFIX + id;

        String value = redisTemplate.opsForValue().get(key);

        if (value == null) {
            return null;
        }

        try {
            return objectMapper.readValue(value, AvailabilityReadModel.class);
        } catch (JacksonException e) {
            throw new RuntimeException("Failed to parse Availability read model from Redis", e);
        }
    }

    public BookingReadModel findBookingByIdempotencyKey(String idempotencyKey) {

        Set<String> keys = redisTemplate.keys(BOOKING_KEY_PREFIX + "*");

        if(keys == null || keys.isEmpty()) {
            return null;
        }

        return keys.stream()
        .map(key -> {
            String value = redisTemplate.opsForValue().get(key);
            if( value != null) {
                try {
                    BookingReadModel bookingReadModel = objectMapper.readValue(value, BookingReadModel.class);
                    if (idempotencyKey.equals(bookingReadModel.getIdempotencyKey())) {
                        return bookingReadModel;
                    }
                } catch (JacksonException e) {
                    throw new RuntimeException("Failed to parse Booking read model from Redis", e);
                }
            }
            return null;
        })
        .filter(booking -> booking != null)
        .findFirst()
        .orElse(null);
    }

}
```

### 15 · RedisWriteRepository

Convert the saved booking into a snapshot and write JSON to booking:<id>.

```text
+-----------------------------------------------+
|              RedisWriteRepository             |
+-----------------------------------------------+
| - ObjectMapper objectMapper                   |
| - RedisTemplate<String, String> redisTemplate |
| + writeBookingReadModel()                     |
+-----------------------------------------------+
    |
    +-- Booking -> BookingReadModel -> Redis
    +-- uses RedisReadRepository key prefix
```

**`src/main/java/com/example/AirbnbBookingSpring/repositories/reads/RedisWriteRepository.java`**

```java
package com.example.AirbnbBookingSpring.repositories.reads;

import com.example.AirbnbBookingSpring.models.Booking;
import com.example.AirbnbBookingSpring.models.readModels.BookingReadModel;

import lombok.RequiredArgsConstructor;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Repository;

import tools.jackson.databind.ObjectMapper;

@Repository
@RequiredArgsConstructor
public class RedisWriteRepository {
    
    private final ObjectMapper objectMapper;
    private final RedisTemplate<String, String> redisTemplate;

    public void writeBookingReadModel(Booking booking) {
        BookingReadModel bookingReadModel = BookingReadModel.builder()
            .id(booking.getId())
            .airbnbId(booking.getAirbnbId())
            .userId(booking.getUserId())
            .totalPrice(booking.getTotalPrice())
            .bookingStatus(booking.getBookingStatus().name())
            .idempotencyKey(booking.getIdempotencyKey())
            .checkInDate(booking.getCheckInDate())
            .checkOutDate(booking.getCheckOutDate())
            .build();

        saveBookingReadModel(bookingReadModel);
    }

    private void saveBookingReadModel(BookingReadModel bookingReadModel) {
        String key = RedisReadRepository.BOOKING_KEY_PREFIX + bookingReadModel.getId();
        String value = objectMapper.writeValueAsString(bookingReadModel);
        redisTemplate.opsForValue().set(key, value);
    }

}
```

**Compile checkpoint 4** · Both persistence layers compile.

```bat
gradlew.bat classes
```

## 4 Booking rules

### 16 · CreateBookingRequest

POST supplies the guest, listing and dates. The server calculates the price.

```text
+--------------------------+
|   CreateBookingRequest   |
+--------------------------+
| - Long airbnbId          |
| - LocalDate checkInDate  |
| - LocalDate checkOutDate |
| - Long userId            |
+--------------------------+
    |
    +-- input to createBooking
```

**`src/main/java/com/example/AirbnbBookingSpring/dtos/CreateBookingRequest.java`**

```java
package com.example.AirbnbBookingSpring.dtos;

import java.time.LocalDate;

import jakarta.validation.constraints.NotNull;
import lombok.Data;

@Data
public class CreateBookingRequest {
    
    @NotNull(message = "Airbnb ID is required")
    private Long airbnbId;

    @NotNull(message = "Check-in date is required")
    private LocalDate checkInDate;

    @NotNull(message = "Check-out date is required")
    private LocalDate checkOutDate;

    @NotNull(message = "User ID is required")
    private Long userId;
}
```

### 17 · UpdateBookingRequest

PUT supplies the ID, key and target status. The service actually selects the booking by key.

```text
+---------------------------------------+
|          UpdateBookingRequest         |
+---------------------------------------+
| - Long id                             |
| - String idempotencyKey               |
| - Booking.BookingStatus bookingStatus |
+---------------------------------------+
    |
    +-- uses Booking.BookingStatus
```

**`src/main/java/com/example/AirbnbBookingSpring/dtos/UpdateBookingRequest.java`**

```java
package com.example.AirbnbBookingSpring.dtos;

import com.example.AirbnbBookingSpring.models.Booking;

import jakarta.validation.constraints.NotNull;
import lombok.Data;

@Data
public class UpdateBookingRequest {
    
    @NotNull(message = "Booking ID is required")
    private Long id;

    @NotNull(message = "Idempotency key is required")
    private String idempotencyKey;

    @NotNull(message = "Booking status is required")
    private Booking.BookingStatus bookingStatus;

}
```

### 18 · IIdempotencyService

Define the lookup contract before its implementation.

```text
+---------------------------------+
|       IIdempotencyService       |
+---------------------------------+
| + isIdempotencyKeyUsed()        |
| + findBookingByIdempotencyKey() |
+---------------------------------+
    |
    +-- returns Optional<Booking>
```

**`src/main/java/com/example/AirbnbBookingSpring/services/IIdempotencyService.java`**

```java
package com.example.AirbnbBookingSpring.services;

import java.util.Optional;

import com.example.AirbnbBookingSpring.models.Booking;

public interface IIdempotencyService {
    
    boolean isIdempotencyKeyUsed(String idempotencyKey);

    Optional<Booking> findBookingByIdempotencyKey(String idempotencyKey);
}
```

### 19 · IdempotencyService

Read Redis first. If it has no matching snapshot, query MySQL.

```text
+-------------------------------------------------+
|                IdempotencyService               |
+-------------------------------------------------+
| - RedisReadRepository redisReadRepository       |
| - BookingWriteRepository bookingWriteRepository |
| + isIdempotencyKeyUsed()                        |
| + findBookingByIdempotencyKey()                 |
+-------------------------------------------------+
    |
    +-- implements IIdempotencyService
    +-- RedisReadRepository then BookingWriteRepository
```

**`src/main/java/com/example/AirbnbBookingSpring/services/IdempotencyService.java`**

```java
package com.example.AirbnbBookingSpring.services;

import java.util.Optional;

import org.springframework.stereotype.Service;

import com.example.AirbnbBookingSpring.models.Booking;
import com.example.AirbnbBookingSpring.models.readModels.BookingReadModel;
import com.example.AirbnbBookingSpring.repositories.reads.RedisReadRepository;
import com.example.AirbnbBookingSpring.repositories.writes.BookingWriteRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class IdempotencyService implements IIdempotencyService {

    private final RedisReadRepository redisReadRepository;
    private final BookingWriteRepository bookingWriteRepository;
    
    @Override
    public boolean isIdempotencyKeyUsed(String idempotencyKey) {
        return this.findBookingByIdempotencyKey(idempotencyKey).isPresent();
    }

    @Override
    public Optional<Booking> findBookingByIdempotencyKey(String idempotencyKey) {

        BookingReadModel bookingReadModel = redisReadRepository.findBookingByIdempotencyKey(idempotencyKey);

        if(bookingReadModel != null) {
            // TODO: move it to a mapper/adapter
            Booking booking = Booking.builder()
            .id(bookingReadModel.getId())
            .airbnbId(bookingReadModel.getAirbnbId())
            .userId(bookingReadModel.getUserId())
            .totalPrice(bookingReadModel.getTotalPrice())
            .bookingStatus(Booking.BookingStatus.valueOf(bookingReadModel.getBookingStatus()))
            .idempotencyKey(bookingReadModel.getIdempotencyKey())
            .checkInDate(bookingReadModel.getCheckInDate())
            .checkOutDate(bookingReadModel.getCheckOutDate())
            .build();

            return Optional.of(booking);
        }
        
        return bookingWriteRepository.findByIdempotencyKey(idempotencyKey);
    }
}
```

### 20 · ConcurrencyControlStrategy

This interface separates locking from the booking service.

```text
+------------------------------+
|  ConcurrencyControlStrategy  |
+------------------------------+
| + releaseLock()              |
| + lockAndCheckAvailability() |
+------------------------------+
    |
    +-- returns a list of Availability rows
```

**`src/main/java/com/example/AirbnbBookingSpring/services/concurrency/ConcurrencyControlStrategy.java`**

```java
 package com.example.AirbnbBookingSpring.services.concurrency;

import java.time.LocalDate;
import java.util.List;

import com.example.AirbnbBookingSpring.models.Availability;

public interface ConcurrencyControlStrategy {

    void releaseLock(Long airbnbId, LocalDate checkInDate, LocalDate checkOutDate);

    List<Availability>lockAndCheckAvailability(Long airbnbId, LocalDate checkInDate, LocalDate checkOutDate, Long userId);
}

// TODO: Implement other strategies like optimistic locking, pessimistic locking, etc.
```

### 21 · RedisLockStrategy

The lock key includes the whole date range. Only identical ranges compete for this exact Redis key.

```text
+-----------------------------------------------------------+
|                     RedisLockStrategy                     |
+-----------------------------------------------------------+
| - static final String LOCK_KEY_PREFIX                     |
| - static final Duration LOCK_TIMEOUT                      |
| - RedisTemplate<String, String> redisTemplate             |
| - AvailabilityWriteRepository availabilityWriteRepository |
| + releaseLock()                                           |
| + lockAndCheckAvailability()                              |
+-----------------------------------------------------------+
    |
    +-- implements ConcurrencyControlStrategy
    +-- checks MySQL and sets a Redis key
```

```text
Listing 1, June 10 to 12
    |
    +-- occupied rows? ---- yes --> reject
    |
    +-- SET if absent ----- no ---> reject duplicate range
    |
    +-- lock held for up to 120 seconds --> read rows
```

**`src/main/java/com/example/AirbnbBookingSpring/services/concurrency/RedisLockStrategy.java`**

```java
package com.example.AirbnbBookingSpring.services.concurrency;

import java.time.Duration;
import java.time.LocalDate;
import java.util.List;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import com.example.AirbnbBookingSpring.models.Availability;
import com.example.AirbnbBookingSpring.repositories.writes.AvailabilityWriteRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class RedisLockStrategy implements ConcurrencyControlStrategy {

    private static final String LOCK_KEY_PREFIX = "lock:availability:";
    private static final Duration LOCK_TIMEOUT = Duration.ofMinutes(2); // TODO: Make this configurable

    private final RedisTemplate<String, String> redisTemplate;
    private final AvailabilityWriteRepository availabilityWriteRepository;
    
    @Override
    public void releaseLock(Long airbnbId, LocalDate checkInDate, LocalDate checkOutDate) {
        String lockKey = generateLockKey(airbnbId, checkInDate, checkOutDate);
        redisTemplate.delete(lockKey);
    }

    @Override
    public List<Availability> lockAndCheckAvailability(Long airbnbId, LocalDate checkInDate, LocalDate checkOutDate, Long userId) {
        Long bookedSlots = availabilityWriteRepository.countByAirbnbIdAndDateBetweenAndBookingIdIsNotNull(airbnbId, checkInDate, checkOutDate);

        if(bookedSlots > 0) {
            throw new RuntimeException("Airbnb is not available for all the given dates. Please try again with different dates.");
        }

        String lockKey = generateLockKey(airbnbId, checkInDate, checkOutDate);
        boolean locked = redisTemplate.opsForValue().setIfAbsent(lockKey, userId.toString(), LOCK_TIMEOUT);

        if(!locked) {
            throw new IllegalStateException("Failed to acquire booking for the given dates. Please try again.");
        }

        try {
            return availabilityWriteRepository.findByAirbnbIdAndDateBetween(airbnbId, checkInDate, checkOutDate);
        } catch (Exception e) {
            releaseLock(airbnbId, checkInDate, checkOutDate);
            throw e;
        }


    }

    private String generateLockKey(Long airbnbId, LocalDate checkInDate, LocalDate checkOutDate) {
        return LOCK_KEY_PREFIX + airbnbId + ":" + checkInDate + ":" + checkOutDate;
    }
}
```

### 22 · IBookingService

The public contract has two operations.

```text
+-------------------+
|  IBookingService  |
+-------------------+
| + createBooking() |
| + updateBooking() |
+-------------------+
    |
    +-- CreateBookingRequest -> Booking
    +-- UpdateBookingRequest -> Booking
```

**`src/main/java/com/example/AirbnbBookingSpring/services/IBookingService.java`**

```java
package com.example.AirbnbBookingSpring.services;

import com.example.AirbnbBookingSpring.dtos.CreateBookingRequest;
import com.example.AirbnbBookingSpring.dtos.UpdateBookingRequest;
import com.example.AirbnbBookingSpring.models.Booking;

public interface IBookingService {
    
    Booking createBooking(CreateBookingRequest createBookingRequest);

    Booking updateBooking(UpdateBookingRequest updateBookingRequest);
}
```

**Compile checkpoint 5** · The request DTOs, service contracts and lock strategy compile.

```bat
gradlew.bat classes
```

## 5 Events

### 23 · SagaEvent

The envelope carries an event type, payload, timestamp and status. Follow bookingId throughout the flow because the publisher creates a fresh sagaId per event.

```text
+-------------------------------+
|           SagaEvent           |
+-------------------------------+
| - String sagaId               |
| - String eventType            |
| - String step                 |
| - Map<String, Object> payload |
| - LocalDateTime timestamp     |
| - String status               |
+-------------------------------+
    |
    +-- payload contains bookingId, airbnbId and dates
```

**`src/main/java/com/example/AirbnbBookingSpring/saga/SagaEvent.java`**

```java
package com.example.AirbnbBookingSpring.saga;

import java.io.Serializable;
import java.time.LocalDateTime;
import java.util.Map;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class SagaEvent implements Serializable {
    
    private String sagaId;

    private String eventType;

    private String step;

    private Map<String, Object> payload;

    private LocalDateTime timestamp;

    private String status;

    public enum SagaStatus {
        PENDING, COMPLETED, FAILED, COMPENSATING;
    }
}
```

### 24 · SagaEventPublisher

Serialize the event and append it to the Redis list.

```text
+-----------------------------------------------+
|               SagaEventPublisher              |
+-----------------------------------------------+
| - static final String SAGA_QUEUE              |
| - RedisTemplate<String, String> redisTemplate |
| - ObjectMapper objectMapper                   |
| + publishEvent()                              |
+-----------------------------------------------+
    |
    +-- SagaEvent -> rightPush -> saga:events
```

**`src/main/java/com/example/AirbnbBookingSpring/saga/SagaEventPublisher.java`**

```java
package com.example.AirbnbBookingSpring.saga;

import java.time.LocalDateTime;
import java.util.Map;
import java.util.UUID;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Component;

import lombok.RequiredArgsConstructor;
import tools.jackson.databind.ObjectMapper;

@Component
@RequiredArgsConstructor
public class SagaEventPublisher { // violates a SOLID principle: TODO
    
    private static final String SAGA_QUEUE = "saga:events";

    private final RedisTemplate<String, String> redisTemplate;
    private final ObjectMapper objectMapper;


    public void publishEvent(String eventType, String step, Map<String, Object> payload) {
        SagaEvent sagaEvent = SagaEvent.builder()
            .sagaId(UUID.randomUUID().toString())
            .eventType(eventType)
            .step(step)
            .payload(payload)
            .timestamp(LocalDateTime.now())
            .status(SagaEvent.SagaStatus.PENDING.name())
            .build();

        try {
            String eventJson = objectMapper.writeValueAsString(sagaEvent);
            redisTemplate.opsForList().rightPush(SAGA_QUEUE, eventJson);
        } catch (Exception e) {
            throw new RuntimeException("Failed to publish saga event", e);
        }
    }
    
}
```

### 25 · BookingEventHandler

Handle a requested transition, update the booking and cache, then publish the outcome.

```text
+-------------------------------------------------+
|               BookingEventHandler               |
+-------------------------------------------------+
| - BookingWriteRepository bookingWriteRepository |
| - SagaEventPublisher sagaEventPublisher         |
| - RedisWriteRepository redisWriteRepository     |
| + handleBookingConfirmRequested()               |
| + handleBookingCancelRequested()                |
+-------------------------------------------------+
    |
    +-- writes Booking and BookingReadModel
    +-- publishes CONFIRMED or CANCELLED events
```

**`src/main/java/com/example/AirbnbBookingSpring/services/handlers/BookingEventHandler.java`**

```java
package com.example.AirbnbBookingSpring.services.handlers;

import java.time.LocalDate;
import java.util.Map;

import org.springframework.stereotype.Service;

import com.example.AirbnbBookingSpring.models.Booking;
import com.example.AirbnbBookingSpring.repositories.reads.RedisWriteRepository;
import com.example.AirbnbBookingSpring.repositories.writes.BookingWriteRepository;
import com.example.AirbnbBookingSpring.saga.SagaEvent;
import com.example.AirbnbBookingSpring.saga.SagaEventPublisher;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class BookingEventHandler {
    
    private final BookingWriteRepository bookingWriteRepository;
    private final SagaEventPublisher sagaEventPublisher;
    private final RedisWriteRepository redisWriteRepository;


    @Transactional
    public void handleBookingConfirmRequested(SagaEvent sagaEvent) {
        try {
            Map<String, Object> payload = sagaEvent.getPayload();
            Long bookingId = Long.valueOf(payload.get("bookingId").toString());
            Long airbnbId = Long.valueOf(payload.get("airbnbId").toString());
            LocalDate checkInDate = LocalDate.parse(payload.get("checkInDate").toString());
            LocalDate checkOutDate = LocalDate.parse(payload.get("checkOutDate").toString());


            Booking booking = bookingWriteRepository.findById(bookingId).orElseThrow(() -> new RuntimeException("Booking not found")); // READ

            booking.setBookingStatus(Booking.BookingStatus.CONFIRMED);
            bookingWriteRepository.save(booking);
            // update it to redis
            redisWriteRepository.writeBookingReadModel(booking);

            sagaEventPublisher.publishEvent("BOOKING_CONFIRMED","CONFIRM_BOOKING", 
                Map.of("bookingId", bookingId, "airbnbId", airbnbId, "checkInDate", checkInDate.toString(), "checkOutDate", checkOutDate.toString())
            );
        } catch (Exception e) {
            Map<String, Object> payload = sagaEvent.getPayload();
            sagaEventPublisher.publishEvent("BOOKING_COMPENSATED", "COMPENSATE_BOOKING", payload);
            throw new RuntimeException("Failed to confirm booking", e);
        }
        
    }

    @Transactional
    public void handleBookingCancelRequested(SagaEvent sagaEvent) {
        try {
            Map<String, Object> payload = sagaEvent.getPayload();
            Long bookingId = Long.valueOf(payload.get("bookingId").toString());
            Long airbnbId = Long.valueOf(payload.get("airbnbId").toString());
            LocalDate checkInDate = LocalDate.parse(payload.get("checkInDate").toString());
            LocalDate checkOutDate = LocalDate.parse(payload.get("checkOutDate").toString());

            Booking booking = bookingWriteRepository.findById(bookingId).orElseThrow(() -> new RuntimeException("Booking not found"));
            booking.setBookingStatus(Booking.BookingStatus.CANCELLED);
            bookingWriteRepository.save(booking);
            redisWriteRepository.writeBookingReadModel(booking);

            sagaEventPublisher.publishEvent("BOOKING_CANCELLED","CANCEL_BOOKING", 
                Map.of("bookingId", bookingId, "airbnbId", airbnbId, "checkInDate", checkInDate.toString(), "checkOutDate", checkOutDate.toString())
            );

        } catch (Exception e) {
            Map<String, Object> payload = sagaEvent.getPayload();
            sagaEventPublisher.publishEvent("BOOKING_COMPENSATED", "COMPENSATE_BOOKING", payload);
            // TODO: handle compensation -> add the current booking status also
            throw new RuntimeException("Failed to cancel booking", e);
        }
    }
}
```

### 26 · AvailabilityEventHandler

Confirmation assigns the booking ID to date rows. Cancellation clears the range.

```text
+-----------------------------------------------------------+
|                  AvailabilityEventHandler                 |
+-----------------------------------------------------------+
| - AvailabilityWriteRepository availabilityWriteRepository |
| - SagaEventPublisher sagaEventPublisher                   |
| + handleBookingConfirmed()                                |
| + handleBookingCancelled()                                |
+-----------------------------------------------------------+
    |
    +-- writes Availability
    +-- can request cancellation on conflict
```

**`src/main/java/com/example/AirbnbBookingSpring/services/handlers/AvailabilityEventHandler.java`**

```java
package com.example.AirbnbBookingSpring.services.handlers;

import java.time.LocalDate;
import java.util.Map;

import org.springframework.stereotype.Service;

import com.example.AirbnbBookingSpring.repositories.writes.AvailabilityWriteRepository;
import com.example.AirbnbBookingSpring.saga.SagaEvent;
import com.example.AirbnbBookingSpring.saga.SagaEventPublisher;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@RequiredArgsConstructor
@Slf4j
public class AvailabilityEventHandler {
    
    private final AvailabilityWriteRepository availabilityWriteRepository;
    private final SagaEventPublisher sagaEventPublisher;

    @Transactional
    public void handleBookingConfirmed(SagaEvent sagaEvent) {
        try {
            Map<String, Object> payload = sagaEvent.getPayload();
            Long bookingId = Long.valueOf(payload.get("bookingId").toString());
            Long airbnbId = Long.valueOf(payload.get("airbnbId").toString());
            LocalDate checkInDate = LocalDate.parse(payload.get("checkInDate").toString());
            LocalDate checkOutDate = LocalDate.parse(payload.get("checkOutDate").toString());

            Long count = availabilityWriteRepository.countByAirbnbIdAndDateBetweenAndBookingIdIsNotNull(airbnbId, checkInDate, checkOutDate);
            log.info("Count of bookings for Airbnb {}: {}", airbnbId, count);
            if(count > 0) {
                sagaEventPublisher.publishEvent("BOOKING_CANCEL_REQUESTED", "CANCEL_BOOKING", payload);
                throw new RuntimeException("Airbnb is not available for the given dates. Please try again with different dates.");
            }
            log.info("Updating availability for Airbnb {}: {}", airbnbId, checkInDate, checkOutDate);
            availabilityWriteRepository.updateBookingIdByAirbnbIdAndDateBetween(bookingId, airbnbId, checkInDate, checkOutDate);
            log.info("Availability updated for Airbnb {}: {}", airbnbId, checkInDate, checkOutDate);
        } catch (Exception e) {
            Map<String, Object> payload = sagaEvent.getPayload();
            sagaEventPublisher.publishEvent("BOOKING_COMPENSATED", "COMPENSATE_BOOKING", payload);
            throw new RuntimeException("Failed to confirm booking", e);
        }
    }

    @Transactional
    public void handleBookingCancelled(SagaEvent sagaEvent) {
        try {
            Map<String, Object> payload = sagaEvent.getPayload();
            Long bookingId = Long.valueOf(payload.get("bookingId").toString());
            Long airbnbId = Long.valueOf(payload.get("airbnbId").toString());
            LocalDate checkInDate = LocalDate.parse(payload.get("checkInDate").toString());
            LocalDate checkOutDate = LocalDate.parse(payload.get("checkOutDate").toString());

            availabilityWriteRepository.updateBookingIdByAirbnbIdAndDateBetween(null, airbnbId, checkInDate, checkOutDate);

        } catch (Exception e) {
            Map<String, Object> payload = sagaEvent.getPayload();
            sagaEventPublisher.publishEvent("BOOKING_COMPENSATED", "COMPENSATE_BOOKING", payload);
            throw new RuntimeException("Failed to cancel booking", e);
        }
    }
}
```

### 27 · SagaEventProcessor

The switch selects a handler for each event type.

```text
+-----------------------------------------------------+
|                  SagaEventProcessor                 |
+-----------------------------------------------------+
| - BookingEventHandler bookingEventHandler           |
| - AvailabilityEventHandler availabilityEventHandler |
| + processEvent()                                    |
+-----------------------------------------------------+
    |
    +-- dispatches to two handlers
```

```text
BOOKING_CONFIRM_REQUESTED --> BookingEventHandler
BOOKING_CONFIRMED         --> AvailabilityEventHandler
BOOKING_CANCEL_REQUESTED  --> BookingEventHandler
BOOKING_CANCELLED         --> AvailabilityEventHandler
BOOKING_COMPENSATED       --> log only
```

**`src/main/java/com/example/AirbnbBookingSpring/saga/SagaEventProcessor.java`**

```java
package com.example.AirbnbBookingSpring.saga;

import org.springframework.stereotype.Component;

import com.example.AirbnbBookingSpring.services.handlers.AvailabilityEventHandler;
import com.example.AirbnbBookingSpring.services.handlers.BookingEventHandler;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Component
@RequiredArgsConstructor
@Slf4j
public class SagaEventProcessor {

    private final BookingEventHandler bookingEventHandler;
    private final AvailabilityEventHandler availabilityEventHandler;

    public void processEvent(SagaEvent sagaEvent) {
        switch (sagaEvent.getEventType()) {
            case "BOOKING_CREATED":
                // no action
                break;
            case "BOOKING_CONFIRM_REQUESTED":
                bookingEventHandler.handleBookingConfirmRequested(sagaEvent);
                break;
            case "BOOKING_CONFIRMED":
                availabilityEventHandler.handleBookingConfirmed(sagaEvent);
                log.info("Booking confirmed for booking id: {}", sagaEvent.getPayload().get("bookingId"));
                break;
            case "BOOKING_CANCEL_REQUESTED":
                bookingEventHandler.handleBookingCancelRequested(sagaEvent);
                break;
            case "BOOKING_CANCELLED":
                availabilityEventHandler.handleBookingCancelled(sagaEvent);
                log.info("Booking cancelled for booking id: {}", sagaEvent.getPayload().get("bookingId"));
                break;
            case "BOOKING_COMPENSATED":
                log.info("Booking compensated for booking id: {}", sagaEvent.getPayload().get("bookingId"));
                break;
            default:
                break;
        }
    }
}
```

### 28 · SagaEventConsumer

A scheduled task pops one event with a one-second blocking timeout. After the method returns, the next poll waits 500 ms.

```text
+-----------------------------------------------+
|               SagaEventConsumer               |
+-----------------------------------------------+
| - String SAGA_QUEUE                           |
| - RedisTemplate<String, String> redisTemplate |
| - ObjectMapper objectMapper                   |
| - SagaEventProcessor sagaEventProcessor       |
| + consumeEvents()                             |
+-----------------------------------------------+
    |
    +-- saga:events -> leftPop -> SagaEventProcessor
```

**`src/main/java/com/example/AirbnbBookingSpring/saga/SagaEventConsumer.java`**

```java
package com.example.AirbnbBookingSpring.saga;

import java.util.concurrent.TimeUnit;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import tools.jackson.databind.ObjectMapper;

@Component
@RequiredArgsConstructor
@Slf4j
public class SagaEventConsumer {
    private final String SAGA_QUEUE = "saga:events"; // TODO: Make this configurable: https://github.com/singhsanket143/AirbnbSpring/issues/12

    private final RedisTemplate<String, String> redisTemplate;
    private final ObjectMapper objectMapper;
    private final SagaEventProcessor sagaEventProcessor;


    @Scheduled(fixedDelay = 500) // poll events every 500ms
    public void consumeEvents() {
        try {
            String eventJson = redisTemplate.opsForList().leftPop(SAGA_QUEUE, 1, TimeUnit.SECONDS);
            log.info("Event JSON: {}", eventJson);
            if(eventJson != null && !eventJson.isEmpty()) {
                SagaEvent sagaEvent = objectMapper.readValue(eventJson, SagaEvent.class);
                log.info("Processing saga event: {}", sagaEvent.getSagaId());
                sagaEventProcessor.processEvent(sagaEvent);
                log.info("Saga event processed successfully for saga id: {}", sagaEvent.getSagaId());
            }
        } catch (Exception e) {
            log.error("Error processing saga event: {}", e.getMessage());
            throw new RuntimeException("Failed to process saga event", e);
        }
    }
}
```

**Compile checkpoint 6** · The Redis event chain compiles.

```bat
gradlew.bat classes
```

## 6 API

### 29 · BookingService

The POST saves a pending booking. The PUT accepts a pending booking and publishes an event for the requested outcome.

```text
+-----------------------------------------------------------+
|                       BookingService                      |
+-----------------------------------------------------------+
| - BookingWriteRepository bookingWriteRepository           |
| - AvailabilityWriteRepository availabilityWriteRepository |
| - AirbnbWriteRepository airbnbWriteRepository             |
| - ConcurrencyControlStrategy concurrencyControlStrategy   |
| - RedisWriteRepository redisWriteRepository               |
| - IdempotencyService idempotencyService                   |
| - SagaEventPublisher sagaEventPublisher                   |
| + createBooking()                                         |
| + updateBooking()                                         |
+-----------------------------------------------------------+
    |
    +-- implements IBookingService
    +-- coordinates SQL, Redis and SagaEventPublisher
```

```text
POST /api/v1/bookings
    +-- AirbnbWriteRepository --> nightly price
    +-- RedisLockStrategy -----> date lock
    +-- BookingWriteRepository -> PENDING
    +-- RedisWriteRepository --> booking:<id>

PUT /api/v1/bookings
    +-- IdempotencyService ----> find by key
    +-- SagaEventPublisher ----> queue
    +-- return original PENDING object
```

**`src/main/java/com/example/AirbnbBookingSpring/services/BookingService.java`**

```java
package com.example.AirbnbBookingSpring.services;

import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.List;
import java.util.Map;
import java.util.UUID;

import org.springframework.stereotype.Service;

import com.example.AirbnbBookingSpring.dtos.CreateBookingRequest;
import com.example.AirbnbBookingSpring.dtos.UpdateBookingRequest;
import com.example.AirbnbBookingSpring.models.Airbnb;
import com.example.AirbnbBookingSpring.models.Availability;
import com.example.AirbnbBookingSpring.models.Booking;
import com.example.AirbnbBookingSpring.models.Booking.BookingStatus;
import com.example.AirbnbBookingSpring.repositories.reads.RedisWriteRepository;
import com.example.AirbnbBookingSpring.repositories.writes.AirbnbWriteRepository;
import com.example.AirbnbBookingSpring.repositories.writes.AvailabilityWriteRepository;
import com.example.AirbnbBookingSpring.repositories.writes.BookingWriteRepository;
import com.example.AirbnbBookingSpring.saga.SagaEventPublisher;
import com.example.AirbnbBookingSpring.services.concurrency.ConcurrencyControlStrategy;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
@RequiredArgsConstructor
public class BookingService implements IBookingService {

    private final BookingWriteRepository bookingWriteRepository;
    private final AvailabilityWriteRepository availabilityWriteRepository;
    private final AirbnbWriteRepository airbnbWriteRepository;
    private final ConcurrencyControlStrategy concurrencyControlStrategy;
    private final RedisWriteRepository redisWriteRepository;
    private final IdempotencyService idempotencyService;
    private final SagaEventPublisher sagaEventPublisher;


    @Override
    @Transactional
    public Booking createBooking(CreateBookingRequest createBookingRequest) {
        
        Airbnb airbnb = airbnbWriteRepository.findById(createBookingRequest.getAirbnbId()).orElseThrow(() -> new RuntimeException("Airbnb not found"));

        if(createBookingRequest.getCheckInDate().isAfter(createBookingRequest.getCheckOutDate())) {
            throw new RuntimeException("Check-in date must be before check-out date");
        }

        if(createBookingRequest.getCheckInDate().isBefore(LocalDate.now())) {
            throw new RuntimeException("Check-in date must be today or in the future");
        }

        List<Availability> availabilities = concurrencyControlStrategy.lockAndCheckAvailability(
            airbnb.getId(), 
            createBookingRequest.getCheckInDate(), 
            createBookingRequest.getCheckOutDate(), 
            createBookingRequest.getUserId());

        long nights = ChronoUnit.DAYS.between(createBookingRequest.getCheckInDate(), createBookingRequest.getCheckOutDate());

        double pricePerNight = airbnb.getPricePerNight();

        double totalPrice = pricePerNight * nights;

        String idempotencyKey = UUID.randomUUID().toString();

        log.info("Creating booking for Airbnb {} with check-in date {} and check-out date {} and total price {} and idempotency key {}", 
        airbnb.getId(), createBookingRequest.getCheckInDate(), createBookingRequest.getCheckOutDate(), totalPrice, idempotencyKey);

        Booking booking = Booking.builder()
            .airbnbId(airbnb.getId())
            .userId(createBookingRequest.getUserId())
            .totalPrice(totalPrice)
            .idempotencyKey(idempotencyKey)
            .bookingStatus(Booking.BookingStatus.PENDING)
            .checkInDate(createBookingRequest.getCheckInDate())
            .checkOutDate(createBookingRequest.getCheckOutDate())
            .build();

        booking = bookingWriteRepository.save(booking);

        redisWriteRepository.writeBookingReadModel(booking);

        return booking;

       
    }

    @Override
    @Transactional
    public Booking updateBooking(UpdateBookingRequest updateBookingRequest) {
        log.info("Updating booking for idempotency key {}", updateBookingRequest.getIdempotencyKey());
        Booking booking = idempotencyService.findBookingByIdempotencyKey(updateBookingRequest.getIdempotencyKey())
            .orElseThrow(() -> new RuntimeException("Booking not found"));
        log.info("Booking found for idempotency key {}", updateBookingRequest.getIdempotencyKey());
        log.info("Booking status: {}", booking.getBookingStatus());
        if(booking.getBookingStatus() != Booking.BookingStatus.PENDING) {
            throw new RuntimeException("Booking is not pending");
        }

        if(updateBookingRequest.getBookingStatus() == BookingStatus.CONFIRMED) { // TODO: This also violates a SOLID principle, please resolve: https://github.com/singhsanket143/AirbnbSpring/issues/13
            sagaEventPublisher.publishEvent("BOOKING_CONFIRM_REQUESTED", "CONFIRM_BOOKING", Map.of("bookingId", booking.getId(), "airbnbId", booking.getAirbnbId(), "checkInDate", booking.getCheckInDate(), "checkOutDate", booking.getCheckOutDate()));
        } else if(updateBookingRequest.getBookingStatus() == BookingStatus.CANCELLED) {
            sagaEventPublisher.publishEvent("BOOKING_CANCEL_REQUESTED", "CANCEL_BOOKING", Map.of("bookingId", booking.getId(), "airbnbId", booking.getAirbnbId(), "checkInDate", booking.getCheckInDate(), "checkOutDate", booking.getCheckOutDate()));
        }

        return booking;

    }
}
```

### 30 · BookingController

Both endpoints use the same path. Choose POST or PUT in Postman.

```text
+---------------------------------+
|        BookingController        |
+---------------------------------+
| - BookingService bookingService |
| + createBooking()               |
| + updateBooking()               |
+---------------------------------+
    |
    +-- calls BookingService
    +-- returns ResponseEntity<Booking>
```

**`src/main/java/com/example/AirbnbBookingSpring/controllers/BookingController.java`**

```java
package com.example.AirbnbBookingSpring.controllers;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.AirbnbBookingSpring.dtos.CreateBookingRequest;
import com.example.AirbnbBookingSpring.dtos.UpdateBookingRequest;
import com.example.AirbnbBookingSpring.models.Booking;
import com.example.AirbnbBookingSpring.services.BookingService;

@RestController
@RequestMapping("/api/v1/bookings")
public class BookingController {

    private final BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @PostMapping
    public ResponseEntity<Booking> createBooking(@RequestBody CreateBookingRequest createBookingRequest) {
        return ResponseEntity.ok(bookingService.createBooking(createBookingRequest));
    }

    @PutMapping
    public ResponseEntity<Booking> updateBooking(@RequestBody UpdateBookingRequest updateBookingRequest) {
        return ResponseEntity.ok(bookingService.updateBooking(updateBookingRequest));
    }
    
}
```

**Compile checkpoint 7** · All 30 course Java files are in place. Start the server now.

```bat
gradlew.bat classes
```

In CMD 1 start the application from the project root.

```bat
gradlew.bat bootRun --args="--spring.profiles.active=lab --server.address=127.0.0.1"
```

In CMD 2 open the same folder and set these command shortcuts. Repeat the two `set` lines if you reopen the window.

```bat
set "DB=docker compose exec -T mysql mysql -ubooking -plabpass airbnbspringdemo"
set "R=docker compose exec -T redis redis-cli"
%DB% -e "SHOW TABLES; SELECT id,name,price_per_night FROM airbnb; SELECT COUNT(*) FROM availability;"
%R% PING
```

**Pass** · Look for listing 1 at 120, nine calendar rows and PONG. If you see a startup exception, inspect the first cause before sending a request.

## 7 Postman

### A · Import the collection

1. Open **Postman Desktop → Import** and select `Airbnb_Booking.postman_collection.json`.
2. Open **Airbnb booking lab → Variables**. Use the `baseUrl` for the current stage with no trailing slash. Avoid an active environment that overrides the collection variables.
3. Run only the indicated folder, one request at a time. The POST test script saves `bookingId` and `bookingKey` for the next PUT. Finish the pair before starting another folder.

| Stage | baseUrl | Folder |
|---|---|---|
| Local Java process | `http://127.0.0.1:3000` | A Confirm, then B Cancel |
| Docker API | `http://127.0.0.1:3001` | C Docker |
| Kubernetes | `http://127.0.0.1:3002` | A Confirm and B Cancel on the fresh cluster |

### B · Create a pending booking

Open **A Confirm → 1 Create pending stay** and click **Send**.

**POST** `{{baseUrl}}/api/v1/bookings`

```json
{
  "airbnbId": 1,
  "userId": 7,
  "checkInDate": "2035-06-10",
  "checkOutDate": "2035-06-12"
}
```

**Expected HTTP 200** · Example response, with the key shortened. Use the actual ID and key captured by Postman.

```json
{
  "id": 1,
  "userId": 7,
  "airbnbId": 1,
  "totalPrice": 240.0,
  "bookingStatus": "PENDING",
  "idempotencyKey": "generated-uuid",
  "checkInDate": "2035-06-10",
  "checkOutDate": "2035-06-12"
}
```

Copy the numeric ID from the response when prompted. Inspect the lock within two minutes.

```bat
set /p BID=Booking ID:
%DB% -e "SELECT id,booking_status,total_price FROM booking WHERE id=%BID%;"
%R% GET booking:%BID%
%R% TTL lock:availability:1:2035-06-10:2035-06-12
```

**Pass** · SQL and Redis show PENDING and 240. A positive TTL counts down in seconds. `-2` means the lock is already gone.

### C · Request confirmation

Open **A Confirm → 2 Request CONFIRMED**. The saved ID and key fill the existing body. Click **Send** once.

**PUT** `{{baseUrl}}/api/v1/bookings`

```text
{
  "id": {{bookingId}},
  "idempotencyKey": "{{bookingKey}}",
  "bookingStatus": "CONFIRMED"
}
```

**Expected HTTP 200** · The returned object is still PENDING. Wait a few seconds. Check both the booking and the calendar before calling the confirmation complete.

```bat
%DB% -e "SELECT id,booking_status,total_price FROM booking WHERE id=%BID%; SELECT date,booking_id FROM availability WHERE airbnb_id='1' AND date BETWEEN '2035-06-10' AND '2035-06-12' ORDER BY date;"
%R% GET booking:%BID%
%R% LLEN saga:events
```

**Pass** · MySQL and Redis show CONFIRMED. All three calendar rows point to the booking ID. The queue usually drains to 0. An empty queue alone is insufficient because the consumer removes events before handling them.

### D · Cancel a separate pending booking

Open **B Cancel**. Send its POST for June 15–17. Enter the new ID below. Send **2 Request CANCELLED** in Postman and wait for processing. The course service only accepts changes to pending bookings.

```bat
set /p BID=New booking ID:
```

```bat
%DB% -e "SELECT id,booking_status,total_price FROM booking WHERE id=%BID%; SELECT date,booking_id FROM availability WHERE airbnb_id='1' AND date BETWEEN '2035-06-15' AND '2035-06-17' ORDER BY date;"
%R% GET booking:%BID%
%R% LLEN saga:events
```

**Pass** · MySQL and Redis show CANCELLED. June 15–17 have null booking IDs. The confirmed stay from June 10–12 remains unchanged.

### E · Check the occupied-range rejection

After confirmation has finished, send the original **A Confirm** POST again. Do not send the PUT. The course throws a runtime exception for occupied dates. Expect an error, normally HTTP 500. Check the original booking count.

```bat
%DB% -e "SELECT COUNT(*) FROM booking WHERE airbnb_id=1 AND check_in_date='2035-06-10';" 
```

**Pass** · The count stays at one on a fresh lab. Do not repeat a successful POST just to recover the key. It generates a new UUID for every creation.

## 8 Docker

### A · Package the API

Stop the local Java server with Ctrl+C. Leave Compose MySQL and Redis running.

```bat
gradlew.bat clean bootJar
dir build\libs\booking.jar
```

**`Dockerfile`**

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/booking.jar app.jar
USER 10001
EXPOSE 3000
ENTRYPOINT ["java","-jar","app.jar"]
```

### B · Add the API to the existing network

```text
Postman :3001 --> api:3000
                   +-- mysql:3306
                   +-- redis:6379
```

**`compose.api.yaml`**

```yaml
services:
  api:
    image: airbnb-booking:lab
    build: .
    ports:
      - "127.0.0.1:3001:3000"
    environment:
      SPRING_PROFILES_ACTIVE: lab
      DB_HOST: mysql
      DB_PORT: "3306"
      REDIS_HOST: redis
      REDIS_PORT: "6379"
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
```

```bat
set "DC=docker compose -f compose.yaml -f compose.api.yaml"
%DC% config --quiet
%DC% up -d --build
%DC% ps
%DC% logs --tail=60 api
```

**Pass** · Wait for `Started AirbnbBookingSpringApplication`. The API container uses service names to reach the original MySQL volume and Redis. Check the previous bookings before creating another one.

```bat
%DB% -e "SELECT id,booking_status FROM booking ORDER BY id;"
```

### C · Test the container

Set Postman `baseUrl` to `http://127.0.0.1:3001`. Open **C Docker**. Send POST for June 20–22 and PUT to confirm. Wait a few seconds and check the new ID.

```bat
set /p BID=Docker booking ID:
```

```bat
%DB% -e "SELECT id,booking_status,total_price FROM booking WHERE id=%BID%; SELECT date,booking_id FROM availability WHERE airbnb_id='1' AND date BETWEEN '2035-06-20' AND '2035-06-22' ORDER BY date;"
%R% GET booking:%BID%
%R% LLEN saga:events
```

**Pass** · The third booking shows CONFIRMED, price 240 and three linked calendar rows. Stop Compose when you finish. The MySQL volume remains. This lab does not depend on Redis data surviving recreation.

```bat
%DC% down
docker image inspect airbnb-booking:lab --format "{{.Id}}"
```

## 9 Kubernetes

### A · Create one local cluster

Use a new kind cluster with its own MySQL volume. Keep the application at one replica because the source runs a scheduled queue consumer inside every instance.

```text
Postman :3002
      |
  port-forward --> booking Service --> booking pod
                                        |       |
                          mysql Service +       + redis Service
                                 |                     |
                             MySQL pod             Redis pod
                                 |
                           Persistent volume
```

```bat
kind version
kubectl version --client
kind create cluster --name stay-lab
kind load docker-image airbnb-booking:lab --name stay-lab
kubectl --context kind-stay-lab create namespace stays
set "K=kubectl --context kind-stay-lab -n stays"
%K% get storageclass
%K% create secret generic stay-db --from-literal=password=labpass --from-literal=root-password=labroot
```

**Check** · A default storage class is present and the Secret is created. If you reopen CMD, repeat the `set "K=..."` line.

### B · Deploy MySQL and Redis

**`k8s/data.yaml`**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: stay-data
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
          readinessProbe:
            tcpSocket: {port: 3306}
            periodSeconds: 4
            timeoutSeconds: 3
          env:
            - {name: MYSQL_DATABASE, value: airbnbspringdemo}
            - {name: MYSQL_USER, value: booking}
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef: {name: stay-db, key: password}
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef: {name: stay-db, key: root-password}
          volumeMounts:
            - {name: data, mountPath: /var/lib/mysql}
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: stay-data
---
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector: {app: redis}
  ports:
    - port: 6379
      targetPort: 6379
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
spec:
  replicas: 1
  strategy: {type: Recreate}
  selector:
    matchLabels: {app: redis}
  template:
    metadata:
      labels: {app: redis}
    spec:
      containers:
        - name: redis
          image: redis:7.4
          readinessProbe:
            tcpSocket: {port: 6379}
            periodSeconds: 4
            timeoutSeconds: 3
```

```bat
%K% apply -f k8s\data.yaml
%K% rollout status deployment/mysql --timeout=300s
%K% rollout status deployment/redis --timeout=180s
%K% get pods,pvc,svc
set "DB=kubectl --context kind-stay-lab -n stays exec deployment/mysql -- mysql -ubooking -plabpass airbnbspringdemo"
set "R=kubectl --context kind-stay-lab -n stays exec deployment/redis -- redis-cli"
%DB% -e "SELECT DATABASE();"
%R% PING
```

**Pass** · Both deployments are Ready. The claim is Bound. The database and Redis checks succeed. The new DB and R shortcuts now point to Kubernetes.

### C · Deploy the same image

**`k8s/api.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: booking
spec:
  selector: {app: booking}
  ports:
    - port: 3000
      targetPort: 3000
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: booking
spec:
  replicas: 1
  strategy: {type: Recreate}
  selector:
    matchLabels: {app: booking}
  template:
    metadata:
      labels: {app: booking}
    spec:
      containers:
        - name: booking
          image: airbnb-booking:lab
          readinessProbe:
            tcpSocket: {port: 3000}
            periodSeconds: 4
            timeoutSeconds: 3
          imagePullPolicy: Never
          env:
            - {name: SPRING_PROFILES_ACTIVE, value: lab}
            - {name: DB_HOST, value: mysql}
            - {name: DB_PORT, value: "3306"}
            - {name: REDIS_HOST, value: redis}
            - {name: REDIS_PORT, value: "6379"}
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef: {name: stay-db, key: password}
```

```bat
%K% apply -f k8s\api.yaml
%K% rollout status deployment/booking --timeout=240s
%K% logs deployment/booking --tail=40
%DB% -e "SELECT name,price_per_night FROM airbnb; SELECT COUNT(*) FROM availability;" 
```

**Pass** · Garden Studio and nine rows are present. In another CMD window leave the following command running.

```bat
kubectl --context kind-stay-lab -n stays port-forward service/booking 3002:3000
```

### D · Verify the cluster from Postman

Set `baseUrl` to `http://127.0.0.1:3002`. On the fresh cluster run **A Confirm**, then **B Cancel**. Wait for the handlers and run the following in the CMD window with your Kubernetes shortcuts.

```bat
%DB% -e "SELECT id,booking_status,total_price FROM booking ORDER BY id; SELECT date,booking_id FROM availability ORDER BY date;"
%R% LLEN saga:events
%K% logs deployment/booking --tail=50
```

**Pass** · One confirmed stay, one cancelled stay and only the June 10–12 rows occupied. To check cache consistency, enter the confirmed ID.

```bat
set /p BID=Confirmed booking ID:
%R% GET booking:%BID%
```

### E · Restart the API

Wait until the queue drains and both database results are correct. Restart only the API and check the saved rows.

```bat
%K% rollout restart deployment/booking
%K% rollout status deployment/booking --timeout=240s
%DB% -e "SELECT id,booking_status FROM booking ORDER BY id;" 
```

**Pass** · Both bookings remain. Restart port-forwarding if the old session closed. This checks persistence after an API restart. Redis is ephemeral in this exercise.

**Optional cleanup** · Stop the port-forward with Ctrl+C. The following deletes this disposable cluster, including its MySQL volume. The separate Compose data remains.

```bat
kind delete cluster --name stay-lab
```

## 10 Review

### Debug by symptom

| Symptom | Check |
|---|---|
| Connection refused | Check the selected baseUrl, application logs and Kubernetes port-forward |
| MySQL access denied | Confirm the lab profile is active and the existing volume was initialized with the demo credentials |
| PUT body has no ID | Send the folder’s POST first. Verify both collection variables were saved |
| Duplicate stay rejected | Use the next unused folder. An existing booking or a live two-minute lock can block the same range |
| HTTP 200 but no final update | Check the application log, booking status, calendar rows and cached JSON. The list may already be empty |
| Query type error on a different Hibernate release | Compare Availability.airbnbId (String) with its repository parameters (Long). BookingWriteRepository also declares a String listing finder for a Long field |
| Date rejected in a later year | Move both the seed dates and Postman request dates into the future together |

### What the original implementation guarantees

| Question | Answer from the source |
|---|---|
| Can two overlapping windows share nights? | Yes. A lock on June 10–12 is a different key from June 11–13. The count and write are separate operations. |
| Is checkout exclusive? | Pricing excludes checkout. Both availability queries include it. |
| Does POST deduplicate retries? | No. Each successful POST generates a fresh UUID. PUT finds the booking by this key and requires PENDING. |
| Can PUT cancel an already confirmed stay? | No. Use a separate pending booking for the cancellation lab. |
| Does the service check every date exists? | No. The fetched list is not checked against the number of nights. |
| Is compensation guaranteed? | No. The compensated event is logged. A cancellation clears the whole date range without checking which booking owns each row. |
| What if a consumer crashes? | A popped event can be lost. Database writes and Redis operations have no shared atomic commit. |

Use this as a course implementation for studying asynchronous bookings. Real reservations need ownership checks, safe per-night allocation, durable event delivery and tested recovery before deployment with real guests.
