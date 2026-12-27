# Rate limiting with Spring Boot and Redis

[01 Flow](#01-flow) · [02 Run](#02-run) · [03 Test with curl](#03-test-with-curl) · [04 Code](#04-code) · [05 Trade-offs](#05-trade-offs) · [06 Algorithms](#06-algorithms)

## 01 Flow

**One user gets three requests in ten seconds.** The first request starts the timer.

```mermaid
flowchart TD
    A["GET /api/users"] --> B["UserController reads X-User-Id"]
    B --> C["RateLimiterService increments users:alice"]
    C --> D{"First request or missing timer?"}
    D -->|Yes| E["Set expiry to 10 seconds"]
    D -->|No| F{"Count at most 3?"}
    E --> F
    F -->|Yes| G["200 · Asha, Ravi"]
    F -->|No| H["429 · Too many requests"]
    style G fill:#c4f3dc,color:#143629
    style H fill:#ffd2ca,color:#571911
```

| Time | Redis key | Count after increment | Result |
|---|---|---:|---|
| 0 s | `users:alice` | 1 | 200 · start timer |
| 1 s | `users:alice` | 2 | 200 |
| 2 s | `users:alice` | 3 | 200 |
| 3 s | `users:alice` | 4 | 429 |
| 4 s | `users:bob` | 1 | 200 · separate timer |
| 11 s | `users:alice` | 1 | 200 · new window |

Redis counts **attempts**. A rejected request increases the count and leaves the running timer alone.

## 02 Run

Extract the ZIP. Open Windows CMD in `rate-limiter` beside `pom.xml`. Use JDK 21, Maven and a local Redis server on port 6379.

**Start Redis** if you need one and have Docker installed.

```cmd
docker run --name rate-demo -d -p 127.0.0.1:6379:6379 redis:7-alpine
```

**Start Spring Boot** and leave this window open.

```cmd
mvn spring-boot:run
```

## 03 Test with curl

Open a second CMD window. **Run this same command four times within ten seconds.** Press ↑ and Enter to repeat.

```cmd
curl.exe -i -H "X-User-Id: alice" http://127.0.0.1:8080/api/users
```

**Actual responses** with unrelated headers omitted.

| Call | HTTP | Body |
|---|---:|---|
| 1 | 200 | `Asha, Ravi` |
| 2 | 200 | `Asha, Ravi` |
| 3 | 200 | `Asha, Ravi` |
| 4 | 429 | `Too many requests` |

**Try Bob immediately.** His counter starts at one.

```cmd
curl.exe -i -H "X-User-Id: bob" http://127.0.0.1:8080/api/users
```

```http
HTTP/1.1 200

Asha, Ravi
```

**Wait 11 seconds and try Alice again.**

```cmd
curl.exe -i -H "X-User-Id: alice" http://127.0.0.1:8080/api/users
```

```http
HTTP/1.1 200

Asha, Ravi
```

## 04 Code

**Read the service first.** Redis `INCR` creates a missing counter at 1. A TTL of `-1` means the key exists without an expiry.

```mermaid
classDiagram
    UserController --> RateLimiterService : asks for permission
    RateLimiterService --> StringRedisTemplate : updates counter
    class UserController {
        users(user)
    }
    class RateLimiterService {
        allow(user) boolean
    }
    class StringRedisTemplate {
        opsForValue()
        getExpire(key)
        expire(key, duration)
    }
```

### 1 · `src/main/java/demo/RateLimiterService.java`

```java
package demo;

import java.time.Duration;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

@Service
public class RateLimiterService {
    private final StringRedisTemplate redis;

    public RateLimiterService(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public boolean allow(String user) {
        String key = "users:" + user;
        long count = redis.opsForValue().increment(key);

        // Start the timer or repair a missing expiry.
        if (count == 1 || redis.getExpire(key) == -1) {
            redis.expire(key, Duration.ofSeconds(10));
        }
        return count <= 3;
    }
}
```

### 2 · `src/main/java/demo/UserController.java`

```java
package demo;

import org.springframework.dao.DataAccessException;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
public class UserController {
    private final RateLimiterService limiter;

    public UserController(RateLimiterService limiter) {
        this.limiter = limiter;
    }

    @GetMapping("/api/users")
    public ResponseEntity<String> users(@RequestHeader("X-User-Id") String user) {
        if (user.isBlank()) {
            return ResponseEntity.badRequest().body("Missing user");
        }
        if (!limiter.allow(user)) {
            return ResponseEntity.status(429).body("Too many requests");
        }
        return ResponseEntity.ok("Asha, Ravi");
    }

    @ExceptionHandler(DataAccessException.class)
    public ResponseEntity<String> unavailable() {
        return ResponseEntity.status(503).body("Redis unavailable");
    }
}
```

### 3 · `src/main/java/demo/Application.java`

```java
package demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### 4 · `src/main/resources/application.properties`

```properties
server.address=127.0.0.1
spring.data.redis.timeout=1s
spring.data.redis.connect-timeout=1s
```

### 5 · `pom.xml`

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
    <artifactId>rate-limiter</artifactId>
    <version>1.0</version>
    <properties><java.version>21</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-redis</artifactId>
        </dependency>
    </dependencies>
    <build><plugins><plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin></plugins></build>
</project>
```

## 05 Trade-offs

| Question | Answer |
|---|---|
| Two servers receive requests together? | Both use the same Redis key. Each increment is atomic. In a 20-call test across two servers, 3 succeeded and 17 returned 429. |
| What if the app stops between increment and expiry? | The next request repairs a missing timer. These operations are separate, so concurrent repairs can shift the reset time. |
| Redis stops? | The endpoint returned 503 with `Redis unavailable` in the outage test. |
| Can users change their identity? | Yes. The header is for local practice. Use the authenticated user ID in a real app. |

**Test setup** · Compiled directly with Java 21 and Spring Boot 3.4.3. Tested with local Redis 6.2.14 and cURL. The Maven and Docker launch steps are provided for reproduction.

## 06 Algorithms

| Strategy | Picture | Best fit | Trade-off |
|---|---|---|---|
| Fixed window | 3 passes per interval | Simple API limits | Bursts near reset |
| Sliding log | Count timestamps in the last 10 s | Strict rolling limit | Stores timestamps |
| Token bucket | Spend tokens, refill over time | Short bursts with a sustained rate | Track balance and refill time |
| Leaky bucket queue | Queue arrivals, drain at a steady rate | Protect a slow worker | Queue adds latency and can fill |
| Usage quota | 1,000 calls per month | Subscription plan | Needs a short-term limit to control spikes |

**Token bucket dry run** · Capacity 3, refill one token per second.

| Time | Tokens before | Incoming | Admitted | Left |
|---|---:|---:|---:|---:|
| 0 s | 3 | 4 | 3 | 0 |
| 1 s | 1 | 1 | 1 | 0 |
| 5 s | 3 | 2 | 2 | 1 |

**Why choose a fixed window here?** One expiring counter per active user is easy to inspect. Choose a sliding log if every rolling 10-second period must contain at most three admissions.

