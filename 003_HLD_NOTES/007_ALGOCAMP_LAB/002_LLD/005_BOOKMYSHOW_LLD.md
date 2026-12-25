# BookMyShow · Build the original booking flow in Java 21

## Table of contents

- [Requirements](#requirements) · [Business flow](#business-flow) · [Setup](#setup)
- [01 Shared model](#01-shared-model)
- [02 Entities](#02-entities)
- [03 Repositories](#03-repositories)
- [04 Request DTOs](#04-request-dtos)
- [05 Redis and cache](#05-redis-and-cache)
- [06 Services](#06-services)
- [07 Controllers](#07-controllers)
- [08 Application](#08-application)
- [09 Local data and JSON](#09-local-data-and-json)
- [10 Postman](#10-postman)
- [11 Debug the original design](#11-debug-the-original-design)

## Requirements

A customer chooses two seats for a movie, temporarily blocks them and confirms a ticket. Follow one booking through the controller, service, Redis and relational database.

| Action | Original API behaviour |
|---|---|
| Browse movies | Fetch all movies or one movie by ID |
| Select seats | Return a boolean. Redis entries live for two minutes. |
| Confirm | Return an optional ticket. The original implementation leaves the amount at zero. |
| Try a sold seat | The block call returns false. |
| Competing customers | The intended rule is one owner. The supplied implementation does not enforce it. |

**Source** · [singhsanket143/LLD-BookMyShow](https://github.com/singhsanket143/LLD-BookMyShow/tree/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3) at `60e2b2b7df00ab160bd0b7cf6ed6f557394761c3`. The following 30 numbered Java files are the original application sources, including the original method names and comments. Each heading links to its GitHub file. The lab adds a separate JSON configuration, an H2 profile and deterministic data. The Postman requests use the original API.

## Business flow

```mermaid
flowchart TD
    A[Choose show 10 and seats A1 A2] --> B[POST block with 1 and 2]
    B --> C[Find ShowSeat rows 101 and 102]
    C --> D{Already booked or same user key exists?}
    D -->|Yes| E[Return false]
    D -->|No| F[Write Redis keys and return true]
    F --> G[POST confirm with 101 and 102]
    G --> H{User keys present?}
    H -->|No| I[Empty result]
    H -->|Yes| J[Save ticket and update ShowSeat rows]
```

**The important ID change** · The JSON field is named `seatId` for both calls. In the block call it means a physical Seat ID. In the confirm call it means a ShowSeat row ID. The example deliberately uses different numbers so you can see the difference.

| Show | Chair | Block with Seat.id | Confirm with ShowSeat.id |
|---|---|---:|---:|
| 10 · 18:00 | A1 | 1 | 101 |
| 10 · 18:00 | A2 | 2 | 102 |
| 10 · 18:00 | A3 | 3 | 103 |
| 20 · 21:00 | A1 | 1 | 201 |
| 20 · 21:00 | A2 | 2 | 202 |
| 20 · 21:00 | A3 | 3 | 203 |

The original block response contains no ID mapping. In this lab the mapping comes from the SQL fixture. No hold token is sent.

## Setup

**For a bottom-up build** · Use the original Gradle wrapper and build files in an empty study folder. In Windows Command Prompt run the following from a fresh parent directory.

```cmd
git clone https://github.com/singhsanket143/LLD-BookMyShow.git BmsSource
git -C BmsSource checkout --detach 60e2b2b7df00ab160bd0b7cf6ed6f557394761c3
mkdir BmsStudy
cd BmsStudy
copy ..\BmsSource\build.gradle .
copy ..\BmsSource\settings.gradle .
copy ..\BmsSource\gradlew.bat .
xcopy ..\BmsSource\gradle gradle /E /I
mkdir src\main\java\com\example\bms
mkdir src\main\resources
```

Open **BmsStudy** as a Gradle project in IntelliJ. Select JDK 21 for the project and Gradle JVM. Keep the existing Lombok annotation processor, MySQL driver, Jedis and Redis dependencies. Add one line inside the existing `dependencies` block for the local demo.

```groovy
runtimeOnly 'com.h2database:h2'
```

All numbered source paths start under `src/main/java/com/example/bms/`. Build with `gradlew.bat compileJava` at each checkpoint. If you already have the exact checkout, skip retyping the 30 files. Add the H2 dependency, then follow sections 09 and 10 using a separate study copy.

**Keep Redis isolated.** The original configuration connects to localhost port 6379. The original clear operation deletes every key in the selected database and the debug code prints keys and values. Use an empty, disposable Redis instance. The Postman collection never calls the clear operation.

## 01 Shared model

The base class supplies ID generation and audit timestamps. The enums supply the vocabulary for the remaining entities.

### 01 · [models/BaseModel.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/BaseModel.java)

All entities inherit these fields. The application enables JPA auditing in section 08.

```java
package com.example.bms.models;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.util.Date;


@Getter
@Setter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public class BaseModel {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // Auto increment
    private long id;

    @CreatedDate
    @Column(nullable = false, updatable = false)
    @Temporal(TemporalType.TIMESTAMP)
    private Date createdAt;

    @LastModifiedDate
    @Column(nullable = false)
    @Temporal(TemporalType.TIMESTAMP)
    private Date updatedAt;

}
```

### 02 · [models/SeatType.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/SeatType.java)

This describes the chair category, independent of availability.

```java
package com.example.bms.models;

public enum SeatType {
    NORMAL, PREMIUM, VIP, RECLINER
}
```

### 03 · [models/ShowSeatStatus.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/ShowSeatStatus.java)

The fixture uses 0 for AVAILABLE. The original bulk update writes 1 for BOOKED. Preserve the ordinal order.

```java
package com.example.bms.models;

public enum ShowSeatStatus {
    AVAILABLE, BOOKED, BLOCKED, LOCKED
}
```

### 04 · [models/TicketStatus.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/TicketStatus.java)

The booking service creates tickets directly in BOOKED status.

```java
package com.example.bms.models;

public enum TicketStatus {
    BOOKED, CANCELLED, PENDING
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 4.

## 02 Entities

### Venue and schedule

```mermaid
classDiagram
    City "1" --> "0..*" Theatre
    Theatre "1" --> "0..*" Auditorium
    Auditorium "1" --> "0..*" Seat
    Auditorium "1" --> "0..*" Show
    Movie "1" --> "0..*" Show
```

**Implementation order** · Create files 05–13 in order and compile them together. The original bidirectional associations reference classes that appear later. The many-to-one side stores the foreign key. The collection on the reverse side uses mappedBy.

### 05 · [models/City.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/City.java)

Start with the city and its theatres.

```java
package com.example.bms.models;

import jakarta.persistence.Entity;
import jakarta.persistence.OneToMany;
import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Getter
@Setter
@Entity
public class City extends BaseModel{

    private String name;

    @OneToMany(mappedBy = "city")
    private List<Theatre> theatres;

}
```

### 06 · [models/Theatre.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/Theatre.java)

Each theatre belongs to a city and contains auditoriums.

```java
package com.example.bms.models;


import jakarta.persistence.Entity;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Entity
@Getter
@Setter
public class Theatre extends BaseModel {

        private String name;
        private String address;

        @ManyToOne
        private City city;

        @OneToMany(mappedBy = "theatre")
        private List<Auditorium> auditoriums;
}
```

### 07 · [models/Auditorium.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/Auditorium.java)

One room has a physical seating plan and many scheduled shows.

```java
package com.example.bms.models;

import jakarta.persistence.Entity;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Entity
@Getter
@Setter
public class Auditorium extends BaseModel{

    private String name;

    private int capacity;

    @ManyToOne
    private Theatre theatre;

    @OneToMany(mappedBy = "auditorium")
    private List<Seat> seats;


    @OneToMany(mappedBy = "auditorium")
    private List<Show> shows;


}
```

### 08 · [models/Seat.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/Seat.java)

A1 is one physical chair in a room. Its ID stays the same across performances.

```java
package com.example.bms.models;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.ManyToOne;
import lombok.Getter;
import lombok.Setter;

@Entity
@Getter
@Setter
public class Seat extends BaseModel{

    private String seatNumber;

    private int rowValue;

    private int columnValue;

    @Enumerated(EnumType.ORDINAL)
    private SeatType seatType;

    @ManyToOne
    private Auditorium auditorium;
}
```

### 09 · [models/Movie.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/Movie.java)

A movie may have several performances.

```java
package com.example.bms.models;

import jakarta.persistence.Entity;
import jakarta.persistence.OneToMany;
import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Entity
@Getter
@Setter
public class Movie extends BaseModel {

    private String name;
    private String poster;

    @OneToMany(mappedBy = "movie")
    private List<Show> shows;
}
```

### 10 · [models/Show.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/Show.java)

This is one performance in one room. Its entity name is shows.

```java
package com.example.bms.models;

import jakarta.persistence.Entity;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.OneToMany;
import lombok.Getter;
import lombok.Setter;

import java.util.Date;
import java.util.List;

@Entity(name = "shows")
@Getter
@Setter
public class Show extends BaseModel{

    @ManyToOne
    private Movie movie;

    private Date startTime;
    private Date endTime;

    @ManyToOne
    private Auditorium auditorium;

    @OneToMany(mappedBy = "show")
    private List<ShowSeat> showSeats;
}
```

### Inventory and purchase

```mermaid
classDiagram
    Show "1" --> "0..*" ShowSeat
    Seat "1" <-- "0..*" ShowSeat
    User "1" --> "0..*" Ticket
    Show "1" <-- "0..*" Ticket
    Ticket "0..1" <-- "0..*" ShowSeat : assigned to
```

A1 at 18:00 and A1 at 21:00 share one Seat and have two separate ShowSeat rows. Before sale the ticket reference is empty. A completed two-seat booking assigns both rows to one ticket.

### 11 · [models/User.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/User.java)

The user is the ticket owner. The demo has Anu and Ravi.

```java
package com.example.bms.models;

import jakarta.persistence.Entity;
import jakarta.persistence.OneToMany;
import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Entity
@Getter
@Setter
public class User extends BaseModel{

        private String name;

        private String email;

        @OneToMany(mappedBy = "user")
        private List<Ticket> tickets;
}
```

### 12 · [models/ShowSeat.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/ShowSeat.java)

The inventory row joins a show to a physical seat and stores the sale status.

```java
package com.example.bms.models;


import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.ManyToOne;
import lombok.Getter;
import lombok.Setter;

import java.util.Optional;

@Entity
@Getter
@Setter
public class ShowSeat extends BaseModel{

    @ManyToOne
    private Show show;

    @ManyToOne
    private Seat seat;

    @Enumerated(EnumType.ORDINAL)
    private ShowSeatStatus status;

    @ManyToOne
    private Ticket ticket;


}
```

### 13 · [models/Ticket.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/models/Ticket.java)

The purchase stores its user and show. Each associated inventory row owns the ticket foreign key.

```java
package com.example.bms.models;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Entity
@Getter
@Setter
public class Ticket extends BaseModel{

    private int amount;

    @ManyToOne
    private User user;

    @ManyToOne
    private Show show;

    @OneToMany(mappedBy = "ticket")
    private List<ShowSeat> showSeat;

    @Enumerated(EnumType.ORDINAL)
    private TicketStatus status;
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 13.

## 03 Repositories

```mermaid
flowchart TD
    B[RedisBookingService] --> S[ShowSeatRepository]
    B --> T[TicketRepository]
    B --> U[UserRepository]
    B --> H[ShowRepository]
    S --> R[show_seat]
    T --> Q[ticket]
```

### 14 · [repositories/MovieRepository.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/repositories/MovieRepository.java)

MovieServiceImpl uses inherited findAll and findById.

```java
package com.example.bms.repositories;

import com.example.bms.models.Movie;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface MovieRepository extends JpaRepository<Movie, Long> {

}
```

### 15 · [repositories/UserRepository.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/repositories/UserRepository.java)

Confirmation loads the user.

```java
package com.example.bms.repositories;

import com.example.bms.models.Movie;
import com.example.bms.models.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {

}
```

### 16 · [repositories/ShowRepository.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/repositories/ShowRepository.java)

Confirmation loads the requested show.

```java
package com.example.bms.repositories;

import com.example.bms.models.Show;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import java.util.Optional;

@Repository
public interface ShowRepository extends JpaRepository<Show, Long> {

    Optional<Show> findById(long id);
}
```

### 17 · [repositories/TicketRepository.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/repositories/TicketRepository.java)

Saving a ticket creates its database ID.

```java
package com.example.bms.repositories;

import com.example.bms.models.Movie;
import com.example.bms.models.Ticket;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface TicketRepository extends JpaRepository<Ticket, Long> {

}
```

### 18 · [repositories/ShowSeatRepository.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/repositories/ShowSeatRepository.java)

Read the WHERE clauses carefully. One method filters by the associated seat ID. The update filters by the inventory row ID.

```java
package com.example.bms.repositories;

import com.example.bms.models.ShowSeat;
import com.example.bms.models.Ticket;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface ShowSeatRepository extends JpaRepository<ShowSeat, Long> {

    List<ShowSeat> findAllByShowId(long showId);

    List<ShowSeat> findAllByShowIdAndSeatIdIn(Long showId, List<Long> seatIds);

    @Modifying
    @Query("UPDATE ShowSeat s SET s.ticket = :ticket, s.status = 1 WHERE s.id IN :ids")
    int bookShowSeatsBulk(@Param("ids") List<Long> ids, @Param("ticket") Ticket ticket);
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 18.

## 04 Request DTOs

The original controller accepts two independent DTO classes with the same three fields. Keep both. The singular property seatId holds a list.

### 19 · [dto/BlockSeatsRequestDto.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/dto/BlockSeatsRequestDto.java)

For show 10 use seatId [1, 2].

```java
package com.example.bms.dto;

import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Getter
@Setter
public class BlockSeatsRequestDto {
    private long showId;
    private long userId;
    private List<Long> seatId;

}
```

### 20 · [dto/BookSeatRequestDto.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/dto/BookSeatRequestDto.java)

For the same selection use seatId [101, 102].

```java
package com.example.bms.dto;

import lombok.Getter;
import lombok.Setter;

import java.util.List;

@Getter
@Setter
public class BookSeatRequestDto {
    private long showId;
    private long userId;
    private List<Long> seatId;
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 20.

## 05 Redis and cache

```mermaid
classDiagram
    CacheService <|.. RedisService
    RedisBookingService --> "1" CacheService : calls
    RedisService --> "1" StringRedisTemplate
    RedisConfig ..> JedisConnectionFactory : creates
```

### 21 · [configuration/RedisConfig.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/configuration/RedisConfig.java)

The repository fixes the Redis host and port in Java. Keep that configuration for this exercise.

```java
package com.example.bms.configuration;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.jedis.JedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        JedisConnectionFactory jedisConnectionFactory = new JedisConnectionFactory();
        jedisConnectionFactory.setHostName("localhost");
        jedisConnectionFactory.setPort(6379);
        return jedisConnectionFactory;
    }

    @Bean
    public RedisTemplate<String, String> redisTemplate() {
        RedisTemplate<String, String> redisTemplate = new RedisTemplate<>();
        redisTemplate.setConnectionFactory(redisConnectionFactory());
        redisTemplate.setKeySerializer(new StringRedisSerializer());
        redisTemplate.setValueSerializer(new StringRedisSerializer());
        return redisTemplate;
    }


}
```

### 22 · [services/CacheService.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/services/CacheService.java)

Read set and get first. Do not use deleteAll on a shared database.

```java
package com.example.bms.services;

import org.springframework.stereotype.Service;

@Service
public interface CacheService {

    void set(String key, Object value);

    Object get(String key);

    void delete(String key);

    void getAllKeysAndValues();

    void deleteAll();
}
```

### 23 · [services/RedisService.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/services/RedisService.java)

The expiry is two minutes. Notice that get and set are independent calls.

```java
package com.example.bms.services;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.util.concurrent.TimeUnit;

@Service
public class RedisService implements CacheService {

    private final StringRedisTemplate stringRedisTemplate;

    public RedisService(StringRedisTemplate stringRedisTemplate) {
        this.stringRedisTemplate = stringRedisTemplate;
    }

    @Override
    public void set(String key, Object value) {
        stringRedisTemplate.opsForValue().set(key, value.toString(), 2, TimeUnit.MINUTES);
    }

    @Override
    public Object get(String key) {
        return stringRedisTemplate.opsForValue().get(key);
    }

    @Override
    public void delete(String key) {
        stringRedisTemplate.delete(key);
    }

    @Override
    public void getAllKeysAndValues() {
        stringRedisTemplate.keys("*").forEach(key -> {
            System.out.println("Key: " + key + " Value: " + stringRedisTemplate.opsForValue().get(key));
        });
    }

    @Override
    public void deleteAll() {
        stringRedisTemplate.delete(stringRedisTemplate.keys("*"));
    }
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 23.

## 06 Services

### Movie lookup

### 24 · [services/MovieService.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/services/MovieService.java)

Define the operations offered to the movie controller.

```java
package com.example.bms.services;

import com.example.bms.models.Movie;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public interface MovieService {

    public List<Movie> findAllMovies();

    public Optional<Movie> findMovieById(long id);

}
```

### 25 · [services/MovieServiceImpl.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/services/MovieServiceImpl.java)

Follow the call from the service to MovieRepository.

```java
package com.example.bms.services;

import com.example.bms.models.Movie;
import com.example.bms.repositories.MovieRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class MovieServiceImpl implements MovieService {

    public MovieRepository movieRepository;

    public MovieServiceImpl(MovieRepository movieRepository) {
        this.movieRepository = movieRepository;
    }

    @Override
    public List<Movie> findAllMovies() {
        return this.movieRepository.findAll();
    }

    @Override
    public Optional<Movie> findMovieById(long id) {
        return this.movieRepository.findById(id);
    }
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 25.

### Booking

```mermaid
sequenceDiagram
    participant P as Postman
    participant C as BookingController
    participant B as RedisBookingService
    participant D as SQL
    participant R as Redis
    P->>C: Block seats 1 and 2
    C->>B: blockSeats
    B->>D: Resolve rows 101 and 102
    B->>R: Read then write user-specific keys
    B-->>C: true
    C-->>P: true
    P->>C: Confirm rows 101 and 102
    C->>B: bookTicket
    B->>R: Check both user keys
    B->>D: Save ticket and update inventory
    C-->>P: Ticket JSON
```

### 26 · [services/BookingService.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/services/BookingService.java)

The existing contract returns boolean and Optional<Ticket>. There is no separate payment endpoint.

```java
package com.example.bms.services;

import com.example.bms.models.Ticket;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public interface BookingService {

    boolean blockSeats(long showId, List<Long> seatIds, long userId);

    Optional<Ticket> bookTicket(long showId, List<Long> seatIds, long userId);

    void clearAllSeatLocks();
}
```

### 27 · [services/RedisBookingService.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/services/RedisBookingService.java)

Read blockSeats first, then bookTicket, then createTicketAndBookSeat. The last call is internal to the same instance.

```java
package com.example.bms.services;

import com.example.bms.models.*;
import com.example.bms.repositories.ShowRepository;
import com.example.bms.repositories.ShowSeatRepository;
import com.example.bms.repositories.TicketRepository;
import com.example.bms.repositories.UserRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Isolation;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Optional;

@Service
public class RedisBookingService implements BookingService{

    private final CacheService cacheService;
    private final ShowSeatRepository showSeatRepository;
    private final TicketRepository ticketRepository;
    private final ShowRepository showRepository;
    private final UserRepository userRepository;

    public RedisBookingService(
            RedisService cacheService,
            ShowSeatRepository showSeatRepository,
            TicketRepository ticketRepository,
            ShowRepository showRepository,
            UserRepository userRepository

    ) {
        this.cacheService = cacheService;
        this.showSeatRepository = showSeatRepository;
        this.ticketRepository = ticketRepository;
        this.showRepository = showRepository;
        this.userRepository = userRepository;

    }

    @Override
    public boolean blockSeats(long showId, List<Long> seatIds, long userId) {

        System.out.println("Printing cache after logic");
        cacheService.getAllKeysAndValues();

        // 1. We will first of all check if the seats are available or not
        // a. Check if the seats are not booked already

        List<ShowSeat> showSeats = showSeatRepository.findAllByShowIdAndSeatIdIn(showId, seatIds);

        System.out.println("Printing showSeats");
        showSeats.forEach(showSeat -> {
            System.out.println(showSeat.getId() + " " + showSeat.getStatus());
        });

        for(ShowSeat seat: showSeats) {
            if(seat.getStatus().equals(ShowSeatStatus.BOOKED)) {
                return false;
            }
        }

        // b. Check if the seats are not locked already
        for(ShowSeat seat: showSeats) {
            String status = (String) cacheService.get("seatId-"+seat.getId()+"-userId-"+userId);

            // if status is not null and the user who has locked the seat is the same user then continue

            if(status != null) {
                return false;
            }
        }


        // 2. If all the seats are available then we will block the seats in redis - seatId - userId
        for(ShowSeat seat: showSeats) {
            cacheService.set("seatId-"+seat.getId()+"-userId-"+userId, "LOCKED");
        }

        System.out.println("Printing cache after logic");
        cacheService.getAllKeysAndValues();

        return true;
    }

    @Override
    @Transactional
    public Optional<Ticket> bookTicket(long showId, List<Long> showSeatIds, long userId) {
        // 1. In redis check if the user has lock for all the seats that they are trying to book

        for(Long seatId: showSeatIds) {
            String status = (String) cacheService.get("seatId-"+seatId+"-userId-"+userId);
            System.out.println("status: "+status + " seatId: "+seatId + " userId: "+userId);
            if(status == null) {
                return Optional.empty();
            }
        }

        System.out.println("All seats available");

        User user = userRepository.findById(userId).get();
        Show show = showRepository.findById(showId).get();

        // Create a new ticket

        // Go to all the rows of show_Seats and update the status to booked and update ticket id in one query

        Ticket t = createTicketAndBookSeat(show, user, showSeatIds);


        System.out.println("ticket created");
        return Optional.of(t);
    }

    @Transactional(isolation = Isolation.SERIALIZABLE)
    public Ticket createTicketAndBookSeat(Show show, User user, List<Long> seatIds) {

        Ticket ticket = new Ticket();
//        ticket.setAmount(100L);
        ticket.setUser(user);
        ticket.setShow(show);
        ticket.setStatus(TicketStatus.BOOKED);

        ticket = ticketRepository.save(ticket);

        showSeatRepository.bookShowSeatsBulk(seatIds, ticket);

        return ticket;

    }

    @Override
    public void clearAllSeatLocks() {
        cacheService.deleteAll();
    }
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 27.

## 07 Controllers

| Method | Route | Successful result |
|---|---|---|
| GET | /api/v1/movies | Movie list |
| GET | /api/v1/movies/1 | Movie 1 |
| POST | /api/v1/bookings/block | true or false |
| POST | /api/v1/bookings/confirm | Ticket or empty result |

The original controller also exposes a global reset route. Leave it unused.

### 28 · [controllers/MovieController.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/controllers/MovieController.java)

Maps the two movie reads to the service.

```java
package com.example.bms.controllers;

import com.example.bms.models.Movie;
import com.example.bms.services.MovieService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/api/v1/movies")
public class MovieController {

    private final MovieService movieService;

    public MovieController(MovieService movieService) {
        this.movieService = movieService;
    }

    @GetMapping
    public List<Movie> getAllMovies() {
        return movieService.findAllMovies();
    }

    @GetMapping("/{id}")
    public Movie getMovieById(@PathVariable long id) {
        return movieService.findMovieById(id).orElse(null);
    }
}
```

### 29 · [controllers/BookingController.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/controllers/BookingController.java)

Passes showId, seatId and userId directly to BookingService. An unsuccessful block can still return HTTP 200.

```java
package com.example.bms.controllers;


import com.example.bms.dto.BlockSeatsRequestDto;
import com.example.bms.dto.BookSeatRequestDto;
import com.example.bms.models.Ticket;
import com.example.bms.services.BookingService;
import org.springframework.web.bind.annotation.*;

import java.util.Optional;

@RestController
@RequestMapping("/api/v1/bookings")
public class BookingController {

    private BookingService bookingService;

    public BookingController(BookingService bookingService) {
        this.bookingService = bookingService;
    }

    @PostMapping("/block")
    public boolean blockSeats(@RequestBody BlockSeatsRequestDto blockSeatsRequestDto) {
        return bookingService.blockSeats(blockSeatsRequestDto.getShowId(), blockSeatsRequestDto.getSeatId(), blockSeatsRequestDto.getUserId());
    }

    @DeleteMapping
    public void clearAllSeatLocks() {
        bookingService.clearAllSeatLocks();
    }

    @PostMapping("/confirm")
    public Optional<Ticket> confirmBooking(@RequestBody BookSeatRequestDto bookSeatRequestDto) {
        return bookingService.bookTicket(
                bookSeatRequestDto.getShowId(),
                bookSeatRequestDto.getSeatId(),
                bookSeatRequestDto.getUserId()
        );
    }
}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 29.

## 08 Application

### 30 · [BmsApplication.java](https://github.com/singhsanket143/LLD-BookMyShow/blob/60e2b2b7df00ab160bd0b7cf6ed6f557394761c3/src/main/java/com/example/bms/BmsApplication.java)

This is the complete original main class. It starts Spring and enables audit fields. Add the lab configuration before starting it.

```java
package com.example.bms;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@SpringBootApplication
@EnableJpaAuditing
public class BmsApplication {

	public static void main(String[] args) {
		SpringApplication.run(BmsApplication.class, args);
	}

}
```

**Build checkpoint** · Run `gradlew.bat compileJava` after file 30.

## 09 Local data and JSON

**Lab additions begin here.** Leave all 30 Java files above intact. The launch profile uses an in-memory H2 database in MySQL compatibility mode. This lets you verify the mappings without the repository’s local MySQL credentials. Skip the root seed.sql. It contains unrelated schema changes and assumes different IDs.

**Create or replace `src/main/resources/application.properties` in the study copy** · Keep just the application name.


```properties
spring.application.name=BMS
```

**Create `src/main/resources/application-lab.properties`**

```properties
spring.datasource.url=jdbc:h2:mem:cinema;MODE=MySQL;NON_KEYWORDS=USER;DB_CLOSE_DELAY=-1
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.defer-datasource-initialization=true
spring.sql.init.mode=always
spring.sql.init.data-locations=classpath:lab.sql
server.address=127.0.0.1
```

**Create `src/main/resources/lab.sql`**

```sql
INSERT INTO city(id,name,created_at,updated_at) VALUES (1,'Bucharest',NOW(),NOW());
INSERT INTO theatre(id,city_id,name,created_at,updated_at) VALUES (1,1,'Central',NOW(),NOW());
INSERT INTO auditorium(id,theatre_id,name,capacity,created_at,updated_at) VALUES (1,1,'Screen 1',3,NOW(),NOW());
INSERT INTO movie(id,name,created_at,updated_at) VALUES (1,'Night Train',NOW(),NOW());
INSERT INTO shows(id,auditorium_id,movie_id,start_time,end_time,created_at,updated_at) VALUES
(10,1,1,'2030-01-01 18:00:00','2030-01-01 20:00:00',NOW(),NOW()),
(20,1,1,'2030-01-01 21:00:00','2030-01-01 23:00:00',NOW(),NOW());
INSERT INTO seat(id,auditorium_id,seat_number,row_value,column_value,seat_type,created_at,updated_at) VALUES
(1,1,'A1',1,1,0,NOW(),NOW()),(2,1,'A2',1,2,0,NOW(),NOW()),(3,1,'A3',1,3,0,NOW(),NOW());
INSERT INTO show_seat(id,show_id,seat_id,status,created_at,updated_at) VALUES
(101,10,1,0,NOW(),NOW()),(102,10,2,0,NOW(),NOW()),(103,10,3,0,NOW(),NOW()),
(201,20,1,0,NOW(),NOW()),(202,20,2,0,NOW(),NOW()),(203,20,3,0,NOW(),NOW());
INSERT INTO user(id,name,email,created_at,updated_at) VALUES
(1,'Anu','anu@example.org',NOW(),NOW()),(2,'Ravi','ravi@example.org',NOW(),NOW());
```

**Create `configuration/LabJsonConfig.java`** · This additional class runs only under the lab profile. The original entities point back to each other. These Jackson views omit the back references when rendering movies and tickets, without changing persistence, service logic or controller signatures.


```java
package com.example.bms.configuration;

import com.example.bms.models.Movie;
import com.example.bms.models.Ticket;
import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import org.springframework.boot.autoconfigure.jackson.Jackson2ObjectMapperBuilderCustomizer;
import org.springframework.context.annotation.*;

@Configuration
@Profile("lab")
public class LabJsonConfig {
    @JsonIgnoreProperties("shows")
    abstract static class MovieView {}

    @JsonIgnoreProperties({"user", "show", "showSeat"})
    abstract static class TicketView {}

    @Bean
    Jackson2ObjectMapperBuilderCustomizer labViews() {
        return builder -> builder.mixIn(Movie.class, MovieView.class)
                                 .mixIn(Ticket.class, TicketView.class);
    }
}
```

### Start the lab

Use an unused local port 6379. If another Redis instance is already listening there, stop here and use an isolated machine or environment. Run in Windows Command Prompt from BmsStudy.

```cmd
docker run --name bms-study-redis --rm -d -p 127.0.0.1:6379:6379 redis:7-alpine
docker exec bms-study-redis redis-cli PING
gradlew.bat bootRun --args="--spring.profiles.active=lab"
```

Wait for PONG and then the Spring startup message. Keep the application running. The server listens on localhost port 8080.

## 10 Postman

1. Open Postman and select **Import**. Choose **BookMyShow.postman_collection.json**.
2. Open the collection’s **Variables** tab. The default `baseUrl` is `http://127.0.0.1:8080/api/v1`. No separate environment is needed.
3. Choose **Run collection**. Keep the listed order, one iteration and zero delay. Run all ten requests on a fresh lab.
4. Open **Test Results** for requests 03, 05, 06 and 10. Check the response bodies as well as HTTP status.

### First follow one booking by hand

Use a fresh lab if you already ran the collection. Choose **Body → raw → JSON** and send the following two requests less than 120 seconds apart.

**A · POST `{{baseUrl}}/bookings/block`**

```json
{"showId": 10, "userId": 1, "seatId": [1, 2]}
```

The response is `true`. In another terminal inspect the two-minute hold before confirmation.

```cmd
docker exec bms-study-redis redis-cli GET seatId-101-userId-1
docker exec bms-study-redis redis-cli TTL seatId-101-userId-1
```

Expect LOCKED and a positive remaining lifetime. The Redis key uses the **inventory** ID 101.

**B · POST `{{baseUrl}}/bookings/confirm`**

```json
{"showId": 10, "userId": 1, "seatId": [101, 102]}
```

**Example response** · The timestamps and generated ID vary. The amount is zero because the original service never sets a price.

```json
{
    "id": 1,
    "createdAt": "2026-12-25T11:51:18.019+00:00",
    "updatedAt": "2026-12-25T11:51:18.019+00:00",
    "amount": 0,
    "status": "BOOKED"
}
```

### Collection results

| # | What the collection sends | Expected original response |
|---|---|---|
| 01 | List movies | Includes Night Train |
| 02 | Get movie 1 | ID 1 |
| 03 | Anu blocks A1 and A2 | true |
| 04 | Anu repeats the block | false |
| 05 | Ravi confirms without a hold | No ticket |
| 06 | Anu confirms 101 and 102 | BOOKED |
| 07 | Ravi tries sold A1 | false |
| 08 | Anu selects A1 at 21:00 | true |
| 09 | Anu blocks A3 at 21:00 | true |
| 10 | Ravi blocks the same A3 at 21:00 | **true · known defect** |

**Verified** · Newman ran this Postman collection against the Spring Boot application. All 10 requests and 20 assertions passed. The last assertion deliberately checks that the original defect is reproducible. It does not certify exclusive seat ownership. The last two calls are sequential, so no simultaneous threads are needed to demonstrate the issue.

**Reset between runs** · Stop the Spring app with Ctrl+C. Stop only the disposable container you created with `docker stop bms-study-redis`. Its --rm flag removes it. Repeat the startup commands. This recreates both the in-memory SQL data and the dedicated Redis instance.

## 11 Debug the original design

### Follow the data in IntelliJ

| Breakpoint | What to inspect |
|---|---|
| BookingController.blockSeats | Request contains 1 and 2. |
| RedisBookingService.blockSeats after repository lookup | Inventory IDs are 101 and 102. |
| RedisService.set | Each key holds LOCKED for two minutes. |
| RedisBookingService.bookTicket | Confirm uses the inventory IDs supplied by the caller. |
| createTicketAndBookSeat after ticketRepository.save | The generated ticket ID is available. |
| ShowSeatRepository.bookShowSeatsBulk | The update matches inventory IDs and assigns ticket and status. |

### Why requests 09 and 10 both succeed

```mermaid
flowchart TD
    A[Anu selects show 20 A3] --> X[Inventory row 203]
    B[Ravi selects show 20 A3] --> X
    X --> K1[seatId-203-userId-1]
    X --> K2[seatId-203-userId-2]
    K1 --> T1[true for Anu]
    K2 --> T2[true for Ravi]
```

**Exercise** · In a copy of the collection, change the last assertion to expect false. Run from a clean lab. The failing assertion expresses the intended business rule. The original source remains unchanged.

| Remaining risk | Design question for the next iteration |
|---|---|
| Separate keys for different customers | How can all buyers compete on one key per show and seat? |
| Separate reads and writes | How can you claim the whole group atomically? |
| Only some requested IDs exist | Where should you compare the requested and returned sets? |
| Expired or reused hold | How could a fresh attempt ID prevent an old confirmation? |
| Two confirmations | How would you make the SQL update conditional, check the affected count and roll back a partial result? |
| Internal call to the SERIALIZABLE method | Which public method enters the Spring proxy? The inner self-call does not start a separate transaction. |
| No payment integration | Where would you authorize payment and reconcile a late success? |

**Verification boundary** · The staged Java sources were compiled with Java 21. The HTTP run used Spring Boot 3.4.3, a local H2 database and a real disposable Redis 6.2.14 server with Jedis. The Gradle wrapper, Docker Redis 7 instructions and desktop Postman UI were not used for that run. MySQL was not tested. No external payment was made.
