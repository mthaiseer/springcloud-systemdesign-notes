# 006 · Build a reactive Q&A app

**Mira asks how Redis works. Alex answers.** Can a second reader get the cached question while both views are still counted?

<a id="map"></a>

## Your build map

**Start with [01](#p1).** Pause after any passing checkpoint. Each row gives you one result to demonstrate.

| Stage | Build | Proof |
|---|---|---|
| 01 | [WebFlux in two classes](#p1) | One value and a list |
| 02 | [Ask and read](#p2) | 201 and a saved ID |
| 03 | [Answer and discuss](#p3) | One answer, two comments |
| 04 | [Browse and filter](#p4) | A second page |
| 05 | [Cache a question](#p5) | A live Redis key |
| 06 | [Count views](#p6) | Two Mongo increments |
| 07 | [Search the index](#p7) | A fresh search hit |
| 08 | [Open the React app](#p8) | Ask in the browser |
| 09 | [Prove the behavior](#p9) | Green tests and PASS |
| 10 | [Deploy to AKS](#p10) | Private endpoint responds |
| 11 | [Scale and recover](#p11) | Observe a replica change |
| 12 | [Measure performance](#p12) | Compare hits and misses |

**01–04** Core API  /  **05–07** Distributed features  /  **08–09** UI and tests  /  **10–12** Operations

[Review and troubleshooting](#extras) · [Original course files](#course)

Open one panel at a time in a Markdown preview. Read the box, type the class, then compare. **Replace** means overwrite the earlier version at the same path. Diagrams show selected members. `-` is private, `+` public and `~` package access.

Use synthetic data only. This lab has no sign-in or ownership checks. Cloud steps are optional and billable.

<details>
<summary>What must the app do? · acceptance checks</summary>

| Actor | Action | Observable result |
|---|---|---|
| Mira | Ask a question tagged redis | HTTP 201 and a generated ID |
| Alex | Search the phrase or select the tag | The new question appears |
| Reader | Open the detail page twice | Two published events, one cached DTO |
| Alex | Write and edit an answer | The question’s answer count becomes 1 |
| Mira | Comment, reply, vote | A thread under the answer and positive vote count 1 |
| Operator | Generate CPU load | The HPA can increase app replicas from 2 to 6 |

</details>

<details>
<summary>Preview · final architecture</summary>

```text
                  +---------------------------+
                  | React browser or cURL     |
                  +-------------+-------------+
                                | HTTP
                  +-------------v-------------+
                  | Spring WebFlux API        |
                  | questions / answers / Q&A |
                  +-------------+-------------+
                                |
         +----------------------+----------------------+
         |                      |                      |
 +-------v--------+    +--------v--------+    +--------v--------+
 | MongoDB        |    | Redis           |    | Elasticsearch   |
 | source of truth|    | DTOs, 60s TTL   |    | question search |
 +-------^--------+    +-----------------+    +-----------------+
         | atomic $inc
 +-------+--------+     view-count-topic      +-----------------+
 | Kafka consumer | <------------------------ | Kafka producer  |
 +----------------+                           +--------^--------+
                                                       | detail GET
                                                [WebFlux API]
```

**One application, several responsibilities.** The producer and listener run inside each Spring instance. The React bundle shares the API origin. The search index is a projection. Redis holds a disposable copy. MongoDB remains authoritative.

| Return type | Meaning here | Example |
|---|---|---|
| Mono | Zero or one asynchronous result | One detail response |
| Flux | Zero or more asynchronous results | Answer list |
| Mono of Void | Completion or error | Delete an answer |
| map | Synchronous conversion | Entity to response DTO |
| flatMap | Chain another asynchronous operation | Save an answer after loading its question |

The supplied Elasticsearch repository is synchronous. Keep that familiar interface and move calls to boundedElastic. This protects the HTTP event loop while still using a blocking worker. Kafka send can wait for metadata, so its future is created on a worker too. The listener returns a Mono. Spring Kafka tracks completion rather than a detached subscription.

</details>

<a id="p1"></a>

## 01 · WebFlux in two classes

**First win** · Return one value with `Mono` and multiple values with `Flux`. No containers yet.

```text
GET /lab/one   --> Mono<String>  --> ready
GET /lab/many  --> Flux<Integer> --> [1,2,3]
```

Use JDK 21, Gradle 8.14.3 and Bash. Create an empty Groovy Gradle project. Remove sample code and tests. Set both IntelliJ SDK and Gradle JVM to 21. Enable Lombok annotation processing.

```bash
export JAVA_TOOL_OPTIONS="-Duser.timezone=UTC"
gradle wrapper --gradle-version 8.14.3   # if the wrapper is missing
./gradlew --version
```

Keep UTC in both shells and IntelliJ for consistent timestamps. Use LF line endings for `gradlew`. Run everything from the project root. Add Docker Compose v2, curl and jq by stage 02. Allow 6 GB or more for the full container stack.

<details>
<summary>Add · settings.gradle</summary>

`settings.gradle`

```groovy
rootProject.name = 'quora-lab'
```

</details>

<details>
<summary>Add · build.gradle</summary>

`build.gradle`

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.16'
    id 'io.spring.dependency-management' version '1.1.7'
}
java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }
}
repositories { mavenCentral() }
configurations { nrAgent }
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    nrAgent('com.newrelic.agent.java:newrelic-agent:9.5.0') { transitive = false }
}
tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}
tasks.named('bootJar') { archiveFileName = 'quora.jar' }
tasks.named('test') { useJUnitPlatform() }
tasks.register('copyAgent', Copy) {
    from configurations.nrAgent
    into layout.buildDirectory.dir('nr')
    rename { 'newrelic.jar' }
}
```

</details>

<details>
<summary>Add · QuoraAppApplication.java · stage 1</summary>

`src/main/java/com/example/demo/QuoraAppApplication.java`

```text
+------------------------------+
|     QuoraAppApplication      |
+------------------------------+
| + main(String[] args) : void |
+------------------------------+
               |
             starts
               |
               v
   +------------------------+
   |   SpringApplication    |
   +------------------------+
   | + run(...)             |
   +------------------------+
```

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class QuoraAppApplication {

	public static void main(String[] args) {
		SpringApplication.run(QuoraAppApplication.class, args);
	}

}
```

</details>

<details>
<summary>Add · ProbeController.java · stage 1</summary>

`src/main/java/com/example/demo/controllers/ProbeController.java`

```text
+--------------------------+
|     ProbeController      |
+--------------------------+
| + one() : Mono<String>   |
| + many() : Flux<Integer> |
+--------------------------+
             |
       discovered by
             |
             v
 +------------------------+
 |  QuoraAppApplication   |
 +------------------------+
 | + main(String[] args)  |
 +------------------------+
```

```java
package com.example.demo.controllers;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@RestController
public class ProbeController {
    @GetMapping("/lab/one")
    public Mono<String> one() {
        return Mono.just("ready");
    }

    @GetMapping(value = "/lab/many", produces = "application/json")
    public Flux<Integer> many() {
        return Flux.just(1, 2, 3);
    }
}
```

</details>

**Terminal A** · Start Spring. For stages 02–07, stop it with Ctrl+C before editing and restart after each group of files.

```bash
./gradlew bootRun
```

**Terminal B** · Keep this shell open for all requests so IDs survive restarts.

```bash
curl -i localhost:8080/lab/one
curl -i localhost:8080/lab/many
```

- [ ] **Pass** · Both return 200. Look for `ready` and `[1,2,3]`.

**If stuck** · A 404 often means the controller sits outside `com.example.demo`.

**Try from memory** · Change `Flux.just` to `Flux.range(4, 3)`. Predict the JSON.

[Map](#map) · [Next · Ask and read](#p2)

---

<a id="p2"></a>

## 02 · Ask and read

**Mira asks a question.** Save it and read it back from MongoDB. Remove `ProbeController.java` now.

```text
POST  -> RequestDTO -> Question -> MongoDB
                           |           |
GET   <- ResponseDTO <- Adapter <------+
```

Save these two files once. Compose describes the whole stack. Start **only MongoDB** today. The other connection settings become useful as you add starters.

<details>
<summary>Add · compose.yaml</summary>

`compose.yaml`

```yaml
name: quora006
services:
  mongo:
    image: mongo:7
    ports:
    - 127.0.0.1:27017:27017
    healthcheck:
      test:
      - CMD-SHELL
      - mongosh --quiet --eval 'db.adminCommand({ping:1}).ok' | grep -q 1
      interval: 5s
      timeout: 5s
      retries: 45
    volumes:
    - mongo-data:/data/db
  redis:
    image: redis:7-alpine
    ports:
    - 127.0.0.1:6379:6379
    healthcheck:
      test:
      - CMD-SHELL
      - redis-cli ping | grep PONG
      interval: 5s
      timeout: 5s
      retries: 45
  kafka:
    image: apache/kafka:3.9.1
    ports:
    - 127.0.0.1:9092:29092
    healthcheck:
      test:
      - CMD-SHELL
      - /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --list
      interval: 5s
      timeout: 5s
      retries: 45
    environment:
      KAFKA_NODE_ID: '1'
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: INTERNAL://:9092,CONTROLLER://:9093,HOST://:29092
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka:9092,HOST://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,INTERNAL:PLAINTEXT,HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: '1'
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: '1'
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: '1'
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: '0'
      KAFKA_NUM_PARTITIONS: '6'
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
  elastic:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.18.3
    ports:
    - 127.0.0.1:9200:9200
    healthcheck:
      test:
      - CMD-SHELL
      - curl -fsS http://localhost:9200/_cluster/health | grep -Eq "yellow|green"
      interval: 5s
      timeout: 5s
      retries: 45
    environment:
      discovery.type: single-node
      xpack.security.enabled: 'false'
      ES_JAVA_OPTS: -Xms512m -Xmx512m
    volumes:
    - es-data:/usr/share/elasticsearch/data
  app:
    profiles:
    - app
    build: .
    ports:
    - 127.0.0.1:8080:8080
    depends_on:
      mongo:
        condition: service_healthy
      redis:
        condition: service_healthy
      kafka:
        condition: service_healthy
      elastic:
        condition: service_healthy
    environment:
      MONGODB_HOST: mongo
      REDIS_HOST: redis
      ELASTICSEARCH_URIS: http://elastic:9200
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      JAVA_TOOL_OPTIONS: -Duser.timezone=UTC
volumes:
  mongo-data: {}
  es-data: {}
```

</details>

<details>
<summary>Add · src/main/resources/application.yml</summary>

`src/main/resources/application.yml`

```yaml
spring:
  application:
    name: QuoraApp
  data:
    mongodb:
      host: ${MONGODB_HOST:localhost}
      port: ${MONGODB_PORT:27017}
      database: ${MONGODB_DATABASE:quora_db}
      auto-index-creation: true
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      timeout: 1s
      connect-timeout: 1s
      repositories:
        enabled: false
  elasticsearch:
    uris: ${ELASTICSEARCH_URIS:http://localhost:9200}
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:9092}
    consumer:
      group-id: ${KAFKA_CONSUMER_GROUP_ID:view-count-consumer}

server:
  port: ${SERVER_PORT:8080}

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

</details>

**1 · Add inside `dependencies { }` and reload Gradle.**

```groovy
    implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
```

```bash
docker compose up -d --wait mongo
```

**2 · Enable timestamps and define the document.** Spring fills `createdAt` on insert.

<details>
<summary>Replace · QuoraAppApplication.java · adapted</summary>

`src/main/java/com/example/demo/QuoraAppApplication.java`

```text
+------------------------------+
|     QuoraAppApplication      |
+------------------------------+
| + main(String[] args) : void |
+------------------------------+
               |
             starts
               |
               v
   +------------------------+
   |   SpringApplication    |
   +------------------------+
   | + run(...)             |
   +------------------------+
```

Enable reactive auditing to fill createdAt and updatedAt. Fresh questions start at zero views.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@org.springframework.data.mongodb.config.EnableReactiveMongoAuditing
public class QuoraAppApplication {

	public static void main(String[] args) {
		SpringApplication.run(QuoraAppApplication.class, args);
	}

}
```

</details>

<details>
<summary>Add · Question.java · adapted</summary>

`src/main/java/com/example/demo/models/Question.java`

```text
+----------------------------+
|          Question          |
+----------------------------+
| - String id                |
| - String title             |
| - String content           |
| - Integer views            |
| - LocalDateTime createdAt  |
| - LocalDateTime updatedAt  |
| - List<String> tags        |
+----------------------------+
| + getId() : String         |
| + getTitle() : String      |
| + getContent() : String    |
+----------------------------+
              |
          1 to many
              |
              v
  +------------------------+
  |         Answer         |
  +------------------------+
  | - String id            |
  | - String content       |
  +------------------------+
  | + getId()              |
  +------------------------+
```

Store the tags in the same document. No additional join is needed for a small tag list.

```java
package com.example.demo.models;

import java.time.LocalDateTime;

import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.Id;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.mongodb.core.mapping.Document;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "questions")
public class Question {
    
    @Id
    private String id;

    @NotBlank(message = "Title is required")
    @Size(min = 10, max = 100, message = "Title must be between 10 and 100 characters")
    private String title;

    @NotBlank(message = "Content is required")
    @Size(min = 10, max = 1000, message = "Content must be between 10 and 1000 characters")
    private String content;

    private Integer views;
 
    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
    private java.util.List<String> tags;
}
```

</details>

**3 · Separate input from output.** A client supplies the title. The server supplies the ID.

<details>
<summary>Add · QuestionRequestDTO.java · adapted</summary>

`src/main/java/com/example/demo/dto/QuestionRequestDTO.java`

```text
 +--------------------------+
 |    QuestionRequestDTO    |
 +--------------------------+
 | - String title           |
 | - String content         |
 +--------------------------+
 | + getTitle() : String    |
 | + getContent() : String  |
 +--------------------------+
              |
           input to
              |
              v
+----------------------------+
|      QuestionService       |
+----------------------------+
| - QuestionCache cache      |
| - AnswerRepository answers |
+----------------------------+
| + createQuestion(...)      |
+----------------------------+
```

Title length is 10 to 100. Content length is 10 to 1000. Use at most five short tags.

```java
package com.example.demo.dto;

import jakarta.validation.constraints.*;
import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class QuestionRequestDTO {
    
    @NotBlank(message = "Title is required")
    @Size(min = 10, max = 100, message = "Title must be between 10 and 100 characters")
    private String title;

    @NotBlank(message = "Content is required")
    @Size(min = 10, max = 1000, message = "Content must be between 10 and 1000 characters")
    private String content;

    @Size(max = 5)
    private java.util.List<@NotBlank @Size(max = 30) String> tags;
}
```

</details>

<details>
<summary>Add · QuestionResponseDTO.java · adapted</summary>

`src/main/java/com/example/demo/dto/QuestionResponseDTO.java`

```text
 +----------------------------+
 |    QuestionResponseDTO     |
 +----------------------------+
 | - String id                |
 | - String title             |
 | - String content           |
 | - LocalDateTime createdAt  |
 | - List<String> tags        |
 +----------------------------+
 | + getId() : String         |
 | + getTitle() : String      |
 | + getContent() : String    |
 +----------------------------+
               |
            built by
               |
               v
+------------------------------+
|       QuestionAdapter        |
+------------------------------+
| + toQuestionResponseDTO(...) |
+------------------------------+
```

Keep frequently changing views out of this cached DTO.

```java
package com.example.demo.dto;

import java.time.LocalDateTime;

import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class QuestionResponseDTO {

    private String id;

    private String title;

    private String content;

    private LocalDateTime createdAt;    
    private java.util.List<String> tags;
}
```

</details>

<details>
<summary>Add · QuestionAdapter.java · adapted</summary>

`src/main/java/com/example/demo/adapter/QuestionAdapter.java`

```text
  +----------------------------------------------------+
  |                  QuestionAdapter                   |
  +----------------------------------------------------+
  | + toQuestionResponseDTO(...) : QuestionResponseDTO |
  +----------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
           reads                          returns
             v                               v
+------------------------+      +------------------------+
|        Question        |      |  QuestionResponseDTO   |
+------------------------+      +------------------------+
| - String id            |      | - String id            |
| - String title         |      | - String title         |
+------------------------+      +------------------------+
| + getId()              |      | + getId()              |
+------------------------+      +------------------------+
```

Copy tags along with title, content, ID and creation time.

```java
package com.example.demo.adapter;

import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;

public class QuestionAdapter {
    
    public static QuestionResponseDTO toQuestionResponseDTO(Question question) {
        return QuestionResponseDTO.builder()
            .id(question.getId())
            .title(question.getTitle())
            .tags(question.getTags())
            .content(question.getContent())
            .createdAt(question.getCreatedAt())
            .build();
    }
}
```

</details>

**4 · Wire persistence to HTTP.** Use inherited `save` and `findById` now. The other queries wait until stage 04.

<details>
<summary>Add · QuestionRepository.java · adapted</summary>

`src/main/java/com/example/demo/repositories/QuestionRepository.java`

```text
+------------------------------------------------------------------------+
|                           QuestionRepository                           |
+------------------------------------------------------------------------+
| + findByTitleOrContentContainingIgnoreCase(...) : Flux<Question>       |
| + findByCreatedAtGreaterThanOrderByCreatedAtAsc(...) : Flux<Question>  |
| + findByOrderByCreatedAtAsc(...) : Flux<Question>                      |
| + findByTags(...) : Flux<Question>                                     |
+------------------------------------------------------------------------+
                                     |
              +----------------------+-----------------------+
              |                                              |
           extends                                        stores
              v                                              v
+--------------------------+                    +------------------------+
| ReactiveMongoRepository  |                    |        Question        |
+--------------------------+                    +------------------------+
| + findById(id)           |                    | - String id            |
+--------------------------+                    | - String title         |
                                                +------------------------+
                                                | + getId()              |
                                                +------------------------+
```

Use page size on the first request too. Exact tag lookup matches one element of a Mongo array.

```java
package com.example.demo.repositories;

import org.springframework.data.domain.Pageable;
import org.springframework.data.mongodb.repository.Query;
import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import org.springframework.stereotype.Repository;

import com.example.demo.models.Question;

import reactor.core.publisher.Flux;

import java.time.LocalDateTime;


@Repository
public interface QuestionRepository extends ReactiveMongoRepository<Question, String> {

    @Query("{ '$or': [ { 'title': { $regex: ?0, $options: 'i'} }, { 'content' : { $regex: ?0, $options: 'i' } } ] }")
    Flux<Question> findByTitleOrContentContainingIgnoreCase(String searchTerm, Pageable pageable);

    Flux<Question> findByCreatedAtGreaterThanOrderByCreatedAtAsc(LocalDateTime cursor, Pageable pageable);

    Flux<Question> findByOrderByCreatedAtAsc(Pageable pageable);
    @Query("{ 'tags': ?0 }")
    Flux<Question> findByTags(String tag, Pageable pageable);
}
```

</details>

<details>
<summary>Add · QuestionService.java · stage 2</summary>

`src/main/java/com/example/demo/services/QuestionService.java`

```text
+----------------------------------------------------+
|                  QuestionService                   |
+----------------------------------------------------+
| - QuestionRepository questionRepository            |
+----------------------------------------------------+
| + createQuestion(...) : Mono<QuestionResponseDTO>  |
| + getQuestionById(...) : Mono<QuestionResponseDTO> |
+----------------------------------------------------+
                          |
                        reads
                          |
                          v
              +------------------------+
              |   QuestionRepository   |
              +------------------------+
              | + findByTags(...)      |
              +------------------------+
```

```java
package com.example.demo.services;

import org.springframework.web.server.ResponseStatusException;
import org.springframework.http.HttpStatus;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;
import com.example.demo.repositories.QuestionRepository;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
public class QuestionService {

    private final QuestionRepository questionRepository;

    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO body) {
        var tags = body.getTags() == null ? List.<String>of() : body.getTags();
        Question question = Question.builder()
                .title(body.getTitle()).content(body.getContent())
                .tags(tags).views(0).build();

        return questionRepository.save(question)
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Mono<QuestionResponseDTO> getQuestionById(String id) {
        return questionRepository.findById(id)
                .map(QuestionAdapter::toQuestionResponseDTO)
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)));
    }
}
```

</details>

<details>
<summary>Add · QuestionController.java · stage 2</summary>

`src/main/java/com/example/demo/controllers/QuestionController.java`

```text
+----------------------------------------------------+
|                 QuestionController                 |
+----------------------------------------------------+
| - QuestionService questionService                  |
+----------------------------------------------------+
| + createQuestion(...) : Mono<QuestionResponseDTO>  |
| + getQuestionById(...) : Mono<QuestionResponseDTO> |
+----------------------------------------------------+
                          |
                        calls
                          |
                          v
              +------------------------+
              |    QuestionService     |
              +------------------------+
              | + createQuestion(...)  |
              +------------------------+
```

```java
package com.example.demo.controllers;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.services.QuestionService;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;


import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestParam;



@RequiredArgsConstructor
@RestController
@RequestMapping("/api/questions")
public class QuestionController {

    private final QuestionService questionService;
    
    @PostMapping
    @org.springframework.web.bind.annotation.ResponseStatus(org.springframework.http.HttpStatus.CREATED)
    public Mono<QuestionResponseDTO> createQuestion(@jakarta.validation.Valid @RequestBody QuestionRequestDTO questionRequestDTO) {
        return questionService.createQuestion(questionRequestDTO);
    }
    
    @GetMapping("/{id}")
    public Mono<QuestionResponseDTO> getQuestionById(@PathVariable String id) {
        return questionService.getQuestionById(id);
    }
}
```

</details>

**5 · Restart Spring in A. In B, save the ID as `Q`.**

```bash
API=http://127.0.0.1:8080/api
JSON='Content-Type: application/json'
Q=$(curl -fsS "$API/questions" -H "$JSON" \
  -d '{"title":"How does Redis caching work?","content":"Explain the cache miss path for a beginner.","tags":["redis","cache"]}' | jq -er .id)
echo "$Q"
curl -i "$API/questions/$Q"
curl -i "$API/questions" -H "$JSON" -d '{"title":"short"}' 
```

`POST` returns 201. The following GET should resemble this excerpt.

```json
{"id":"...","title":"How does Redis caching work?","tags":["redis","cache"]}
```

- [ ] **Pass** · GET returns 200 with the saved ID and a timestamp. Short input returns 400.

**If stuck** · Check `docker compose ps mongo` and the port 27017. If you lose terminal B, restore API, JSON and the actual ID or repeat the POST.

**Try from memory** · Which class keeps `views` out of the response?

[Map](#map) · [Next · Answer and discuss](#p3)

---

<a id="p3"></a>

## 03 · Answer and discuss

**Alex answers. Mira replies.** Build the answer path first. Then add the thread.

```text
Question Q
   +-- Answer A       questionId = Q
         +-- Comment C      answerId = A
         |     +-- Reply    parentId = C
         +-- Like           targetId = A, targetType = ANSWER
```

<details>
<summary>See all collections and relationships</summary>

```text
+-----------------------+         +-----------------------+
| Question              | 1     * | Answer                |
+-----------------------+---------+-----------------------+
| _id, title, content   |         | _id, questionId       |
| tags[], views         |         | content, createdAt    |
+-----------------------+         +-----------+-----------+
       | same ID                               | 1
       v                                       | *
+-----------------------+         +-----------v-----------+
| Elasticsearch         |         | Comment               |
| questions/_doc/{id}   |         | answerId, parentId    |--+
| title, content        |         | content               |  |
+-----------------------+         +-----------^-----------+  |
                                              +-- reply -----+

Like(targetType, targetId) --> QUESTION, ANSWER or COMMENT
Redis question:{id}        --> serialized QuestionResponseDTO
```

| Structure | Sample reference | Lookup |
|---|---|---|
| questions | Q1 has tags redis and cache | ascending createdAt, tags |
| answers | A1.questionId = Q1 | questionId plus createdAt |
| comments | C1.answerId = A1, C2.parentId = C1 | answerId plus parentId |
| likes | ANSWER, A1, true | target type, ID and polarity |
| view-count-topic | key Q1, targetType question | one group, six partitions |

These are manual ID references. MongoDB does not check the parent for you. The reply path checks that both comments belong to the same answer. The cache excludes the hot counter, so an increment does not require rewriting cached content.

**Migration choice.** This project has no relational database. Use the versioned Mongo shell script in stage 04 for indexes. A SQL Flyway setup would serve no table here. If you add a relational service later, give it its own Flyway history. Spring Data creates the questions search index in this lab. Use explicit versioned mappings and an alias switch for production reindexing.

</details>

**3A · Add answer CRUD**

<details>
<summary>Add · Answer.java · course</summary>

`src/main/java/com/example/demo/models/Answer.java`

```text
+----------------------------+
|           Answer           |
+----------------------------+
| - String id                |
| - String content           |
| - String questionId        |
| - LocalDateTime createdAt  |
| - LocalDateTime updatedAt  |
+----------------------------+
| + getId() : String         |
| + getContent() : String    |
| + getQuestionId() : String |
+----------------------------+
              |
         belongs to 1
              |
              v
  +------------------------+
  |        Question        |
  +------------------------+
  | - String id            |
  | - String title         |
  +------------------------+
  | + getId()              |
  +------------------------+
```

The questionId stores the reference. MongoDB does not create a foreign key.

```java
package com.example.demo.models;

import java.time.LocalDateTime;

import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.Id;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "answers")
public class Answer {

    @Id
    private String id;

    @NotBlank(message = "Content is required")
    @Size(min = 10, max = 1000, message = "Content must be between 10 and 1000 characters")
    private String content;

    @Indexed
    private String questionId;


    @CreatedDate
    @Indexed
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

</details>

<details>
<summary>Add · AnswerRequestDTO.java · course</summary>

`src/main/java/com/example/demo/dto/AnswerRequestDTO.java`

```text
  +----------------------------+
  |      AnswerRequestDTO      |
  +----------------------------+
  | - String content           |
  | - String questionId        |
  +----------------------------+
  | + getContent() : String    |
  | + getQuestionId() : String |
  +----------------------------+
                |
             input to
                |
                v
+--------------------------------+
|         AnswerService          |
+--------------------------------+
| - QuestionRepository questions |
+--------------------------------+
| + createAnswer(...)            |
+--------------------------------+
```

Send the question ID and at least ten characters of content.

```java
package com.example.demo.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class AnswerRequestDTO {
    
    @NotBlank(message = "Content is required")
    @Size(min = 10, max = 1000, message = "Content must be between 10 and 1000 characters")
    private String content;

    @NotBlank(message = "Question ID is required")
    private String questionId;
}
```

</details>

<details>
<summary>Add · AnswerResponseDTO.java · course</summary>

`src/main/java/com/example/demo/dto/AnswerResponseDTO.java`

```text
+----------------------------+
|     AnswerResponseDTO      |
+----------------------------+
| - String id                |
| - String content           |
| - String questionId        |
| - LocalDateTime createdAt  |
| - LocalDateTime updatedAt  |
+----------------------------+
| + getId() : String         |
| + getContent() : String    |
| + getQuestionId() : String |
+----------------------------+
              |
          maps from
              |
              v
  +------------------------+
  |         Answer         |
  +------------------------+
  | - String id            |
  | - String content       |
  +------------------------+
  | + getId()              |
  +------------------------+
```

Return IDs and timestamps without embedding the parent.

```java
package com.example.demo.dto;

import java.time.LocalDateTime;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class AnswerResponseDTO {
    private String id;

    private String content;

    private String questionId;

    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;
}
```

</details>

<details>
<summary>Add · AnswerRepository.java · course</summary>

`src/main/java/com/example/demo/repositories/AnswerRepository.java`

```text
+------------------------------------------------------------+
|                      AnswerRepository                      |
+------------------------------------------------------------+
| + findByQuestionId(...) : Flux<Answer>                     |
| + countByQuestionId(...) : Mono<Long>                      |
| + findByQuestionIdOrderByCreatedAtDesc(...) : Flux<Answer> |
| + findByQuestionIdOrderByCreatedAtAsc(...) : Flux<Answer>  |
+------------------------------------------------------------+
                               |
              +----------------+-----------------+
              |                                  |
           extends                            stores
              v                                  v
+--------------------------+        +------------------------+
| ReactiveMongoRepository  |        |         Answer         |
+--------------------------+        +------------------------+
| + findById(id)           |        | - String id            |
+--------------------------+        | - String content       |
                                    +------------------------+
                                    | + getId()              |
                                    +------------------------+
```

The derived methods implement answer lists, counts and chronological ordering.

```java
package com.example.demo.repositories;

import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import org.springframework.stereotype.Repository;

import com.example.demo.models.Answer;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Repository
public interface AnswerRepository extends ReactiveMongoRepository<Answer, String> {
    
    Flux<Answer> findByQuestionId(String questionId);
    
    Mono<Long> countByQuestionId(String questionId);
    
    Flux<Answer> findByQuestionIdOrderByCreatedAtDesc(String questionId);
    
    Flux<Answer> findByQuestionIdOrderByCreatedAtAsc(String questionId);
}
```

</details>

<details>
<summary>Add · IAnswerService.java · course</summary>

`src/main/java/com/example/demo/services/IAnswerService.java`

```text
    +------------------------------------------------+
    |                 IAnswerService                 |
    +------------------------------------------------+
    | + createAnswer(...) : Mono<AnswerResponseDTO>  |
    | + getAnswerById(...) : Mono<AnswerResponseDTO> |
    | + updateAnswer(...) : Mono<AnswerResponseDTO>  |
    | + deleteAnswer(...) : Mono<Void>               |
    | + getAllAnswers() : Flux<AnswerResponseDTO>    |
    +------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
           input                          output
             v                               v
+------------------------+      +------------------------+
|    AnswerRequestDTO    |      |   AnswerResponseDTO    |
+------------------------+      +------------------------+
| - String content       |      | - String id            |
| - String questionId    |      | - String content       |
+------------------------+      +------------------------+
| + getContent()         |      | + getId()              |
+------------------------+      +------------------------+
```

Mono for one answer or count. Flux for many answers.

```java
package com.example.demo.services;

import com.example.demo.dto.AnswerRequestDTO;
import com.example.demo.dto.AnswerResponseDTO;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

public interface IAnswerService {
    
    public Mono<AnswerResponseDTO> createAnswer(AnswerRequestDTO answerRequestDTO);

    public Mono<AnswerResponseDTO> getAnswerById(String id);

    public Mono<AnswerResponseDTO> updateAnswer(String id, AnswerRequestDTO answerRequestDTO);

    public Mono<Void> deleteAnswer(String id);

    public Flux<AnswerResponseDTO> getAllAnswers();

    public Flux<AnswerResponseDTO> getAnswersByQuestionId(String questionId);

    public Mono<Long> getAnswerCountByQuestionId(String questionId);

    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOrderByCreatedAtDesc(String questionId);

    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOrderByCreatedAtAsc(String questionId);
}
```

</details>

<details>
<summary>Add · AnswerService.java · adapted</summary>

`src/main/java/com/example/demo/services/AnswerService.java`

```text
     +------------------------------------------------+
     |                 AnswerService                  |
     +------------------------------------------------+
     | - AnswerRepository answerRepository            |
     | - QuestionRepository questions                 |
     +------------------------------------------------+
     | + createAnswer(...) : Mono<AnswerResponseDTO>  |
     | + getAnswerById(...) : Mono<AnswerResponseDTO> |
     | + updateAnswer(...) : Mono<AnswerResponseDTO>  |
     | + deleteAnswer(...) : Mono<Void>               |
     | + getAllAnswers() : Flux<AnswerResponseDTO>    |
     +------------------------------------------------+
                              |
             +----------------+---------------+
             |                                |
        implements                          uses
             v                                v
+------------------------+      +--------------------------+
|     IAnswerService     |      |     AnswerRepository     |
+------------------------+      +--------------------------+
| + createAnswer(...)    |      | + findByQuestionId(...)  |
+------------------------+      +--------------------------+
```

Check the parent before saving. For delete, check existence before flatMap because a successful Mono of Void also completes empty. A PUT cannot move an answer to another question.

```java
package com.example.demo.services;

import com.example.demo.repositories.QuestionRepository;
import org.springframework.web.server.ResponseStatusException;
import org.springframework.http.HttpStatus;


import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.example.demo.dto.AnswerRequestDTO;
import com.example.demo.dto.AnswerResponseDTO;
import com.example.demo.models.Answer;
import com.example.demo.repositories.AnswerRepository;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
public class AnswerService implements IAnswerService {

    @Autowired
    private AnswerRepository answerRepository;

    @Autowired
    private QuestionRepository questions;

    @Override
    public Mono<AnswerResponseDTO> createAnswer(AnswerRequestDTO answerRequestDTO) {
        Answer answer = Answer.builder()
                .content(answerRequestDTO.getContent())
                .questionId(answerRequestDTO.getQuestionId())
                .build();
        
        return questions.findById(answer.getQuestionId())
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                .flatMap(question -> answerRepository.save(answer))
                .map(this::mapToResponseDTO);
    }

    @Override
    public Mono<AnswerResponseDTO> getAnswerById(String id) {
        return answerRepository.findById(id)
                .map(this::mapToResponseDTO)
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)));
    }

    public Mono<AnswerResponseDTO> updateAnswer(String id, AnswerRequestDTO answerRequestDTO) {
        return answerRepository.findById(id)
                .flatMap(existingAnswer -> {
                    if (!existingAnswer.getQuestionId().equals(answerRequestDTO.getQuestionId())) {
                        return Mono.<Answer>error(new ResponseStatusException(HttpStatus.CONFLICT));
                    }
                    existingAnswer.setContent(answerRequestDTO.getContent());
                    return answerRepository.save(existingAnswer);
                })
                .map(this::mapToResponseDTO)
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)));
    }

    public Mono<Void> deleteAnswer(String id) {
        return answerRepository.findById(id)
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                .flatMap(answerRepository::delete);
    }

    public Flux<AnswerResponseDTO> getAllAnswers() {
        return answerRepository.findAll()
                .map(this::mapToResponseDTO);
    }

    public Flux<AnswerResponseDTO> getAnswersByQuestionId(String questionId) {
        return answerRepository.findByQuestionId(questionId)
                .map(this::mapToResponseDTO);
    }

    public Mono<Long> getAnswerCountByQuestionId(String questionId) {
        return answerRepository.countByQuestionId(questionId);
    }

    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOrderByCreatedAtDesc(String questionId) {
        return answerRepository.findByQuestionIdOrderByCreatedAtDesc(questionId)
                .map(this::mapToResponseDTO);
    }

    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOrderByCreatedAtAsc(String questionId) {
        return answerRepository.findByQuestionIdOrderByCreatedAtAsc(questionId)
                .map(this::mapToResponseDTO);
    }

    private AnswerResponseDTO mapToResponseDTO(Answer answer) {
        return AnswerResponseDTO.builder()
                .id(answer.getId())
                .content(answer.getContent())
                .questionId(answer.getQuestionId())
                .createdAt(answer.getCreatedAt())
                .updatedAt(answer.getUpdatedAt())
                .build();
    }
}
```

</details>

<details>
<summary>Add · AnswerController.java · adapted</summary>

`src/main/java/com/example/demo/controllers/AnswerController.java`

```text
+----------------------------------------------------------------+
|                        AnswerController                        |
+----------------------------------------------------------------+
| - AnswerService answerService                                  |
+----------------------------------------------------------------+
| + createAnswer(...) : Mono<ResponseEntity<AnswerResponseDTO>>  |
| + getAnswerById(...) : Mono<ResponseEntity<AnswerResponseDTO>> |
| + updateAnswer(...) : Mono<ResponseEntity<AnswerResponseDTO>>  |
| + deleteAnswer(...) : Mono<ResponseEntity<Void>>               |
| + getAllAnswers() : Flux<AnswerResponseDTO>                    |
+----------------------------------------------------------------+
                                |
                            delegates
                                |
                                v
                +--------------------------------+
                |         AnswerService          |
                +--------------------------------+
                | - QuestionRepository questions |
                +--------------------------------+
                | + createAnswer(...)            |
                +--------------------------------+
```

Let WebFlux distinguish validation, missing data and server errors. Avoid mapping every database outage to an HTTP 404.

```java
package com.example.demo.controllers;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.demo.dto.AnswerRequestDTO;
import com.example.demo.dto.AnswerResponseDTO;
import com.example.demo.services.AnswerService;

import jakarta.validation.Valid;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@RestController
@RequestMapping("/api/answers")
public class AnswerController {

    @Autowired
    private AnswerService answerService;

    @PostMapping
    public Mono<ResponseEntity<AnswerResponseDTO>> createAnswer(@Valid @RequestBody AnswerRequestDTO answerRequestDTO) {
        return answerService.createAnswer(answerRequestDTO)
                .map(answer -> ResponseEntity.status(HttpStatus.CREATED).body(answer));
    }

    @GetMapping("/{id}")
    public Mono<ResponseEntity<AnswerResponseDTO>> getAnswerById(@PathVariable String id) {
        return answerService.getAnswerById(id)
                .map(answer -> ResponseEntity.ok(answer));
    }

    @PutMapping("/{id}")
    public Mono<ResponseEntity<AnswerResponseDTO>> updateAnswer(@PathVariable String id, 
                                                               @Valid @RequestBody AnswerRequestDTO answerRequestDTO) {
        return answerService.updateAnswer(id, answerRequestDTO)
                .map(answer -> ResponseEntity.ok(answer));
    }

    @DeleteMapping("/{id}")
    public Mono<ResponseEntity<Void>> deleteAnswer(@PathVariable String id) {
        return answerService.deleteAnswer(id)
                .then(Mono.just(ResponseEntity.noContent().<Void>build()));
    }

    @GetMapping
    public Flux<AnswerResponseDTO> getAllAnswers() {
        return answerService.getAllAnswers();
    }

    @GetMapping("/question/{questionId}")
    public Flux<AnswerResponseDTO> getAnswersByQuestionId(@PathVariable String questionId) {
        return answerService.getAnswersByQuestionId(questionId);
    }

    @GetMapping("/question/{questionId}/count")
    public Mono<ResponseEntity<Long>> getAnswerCountByQuestionId(@PathVariable String questionId) {
        return answerService.getAnswerCountByQuestionId(questionId)
                .map(count -> ResponseEntity.ok(count));
    }

    @GetMapping("/question/{questionId}/latest")
    public Flux<AnswerResponseDTO> getAnswersByQuestionIdLatestFirst(@PathVariable String questionId) {
        return answerService.getAnswersByQuestionIdOrderByCreatedAtDesc(questionId);
    }

    @GetMapping("/question/{questionId}/oldest")
    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOldestFirst(@PathVariable String questionId) {
        return answerService.getAnswersByQuestionIdOrderByCreatedAtAsc(questionId);
    }
}
```

</details>

Restart Spring. Keep `A` for the next request.

```bash
A=$(curl -fsS "$API/answers" -H "$JSON" \
  -d "$(jq -nc --arg q "$Q" '{questionId:$q,content:"Read Redis first, then load MongoDB on a miss."}')" | jq -er .id)
curl -i "$API/answers/$A"
curl -i -X PUT "$API/answers/$A" -H "$JSON" \
  -d "$(jq -nc --arg q "$Q" '{questionId:$q,content:"Read Redis, then cache the MongoDB result for 60 seconds."}')"
curl -sS "$API/answers/question/$Q/latest"
curl -sS "$API/answers/question/$Q/oldest"
curl -sS "$API/answers/question/$Q/count"
curl -sS "$API/answers/question/$Q"
curl -sS "$API/answers"
```

Expect 201, then 200 and count 1 on a fresh question. An attempted move to another question ID returns 409. GET /answers is unbounded, so keep the lab dataset small.

**3B · Attach a comment and a vote**

`ILikeService` is retained for comparison. The discussion controller uses repositories directly. Restart after the last file.

<details>
<summary>Add · Comment.java · new</summary>

`src/main/java/com/example/demo/models/Comment.java`

```text
               +--------------------------+
               |         Comment          |
               +--------------------------+
               | - String id              |
               | - String answerId        |
               | - String parentId        |
               | - String content         |
               +--------------------------+
               | + getId() : String       |
               | + getAnswerId() : String |
               | + getParentId() : String |
               +--------------------------+
                             |
             +---------------+---------------+
             |                               |
       belongs to 1                   optional parent
             v                               v
+------------------------+      +------------------------+
|         Answer         |      |        Comment         |
+------------------------+      +------------------------+
| - String id            |      | - String id            |
| - String content       |      | - String answerId      |
+------------------------+      +------------------------+
| + getId()              |      | + getId()              |
+------------------------+      +------------------------+
```

A top-level comment has no parentId. Replies point to a comment under the same answer.

```java
package com.example.demo.models;

import lombok.Data;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

@Data
@Document("comments")
public class Comment {
    @Id private String id;
    private String answerId;
    private String parentId;
    private String content;
}
```

</details>

<details>
<summary>Add · Like.java · course</summary>

`src/main/java/com/example/demo/models/Like.java`

```text
              +----------------------------+
              |            Like            |
              +----------------------------+
              | - String id                |
              | - String targetId          |
              | - String targetType        |
              | - Boolean isLike           |
              | - LocalDateTime createdAt  |
              +----------------------------+
              | + getId() : String         |
              | + getTargetId() : String   |
              | + getTargetType() : String |
              +----------------------------+
                             |
             +---------------+---------------+
             |                               |
      example target                  example target
             v                               v
+------------------------+      +------------------------+
|         Answer         |      |        Comment         |
+------------------------+      +------------------------+
| - String id            |      | - String id            |
| - String content       |      | - String answerId      |
+------------------------+      +------------------------+
| + getId()              |      | + getId()              |
+------------------------+      +------------------------+
```

Exactly one target type and ID per vote. QUESTION is the third supported target.

```java
package com.example.demo.models;

import java.time.LocalDateTime;

import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "likes")
public class Like {

    @Id
    private String id;

    private String targetId;

    // TODO: Add enum for targetType
    private String targetType; // QUESTION, ANSWER

    private Boolean isLike; 

    @CreatedDate
    private LocalDateTime createdAt;

}

// web

// mobile
```

</details>

<details>
<summary>Add · LikeRequestDTO.java · course</summary>

`src/main/java/com/example/demo/dto/LikeRequestDTO.java`

```text
 +----------------------------+
 |       LikeRequestDTO       |
 +----------------------------+
 | - String targetId          |
 | - String targetType        |
 | - Boolean isLike           |
 +----------------------------+
 | + getTargetId() : String   |
 | + getTargetType() : String |
 | + getIsLike() : Boolean    |
 +----------------------------+
               |
            used by
               |
               v
+------------------------------+
|     DiscussionController     |
+------------------------------+
| - CommentRepository comments |
| - AnswerRepository answers   |
+------------------------------+
| + comment(...)               |
+------------------------------+
```

Send targetId, targetType and isLike. Boolean allows missing values to fail validation.

```java
package com.example.demo.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class LikeRequestDTO {
    
    @NotBlank(message = "Target ID is required")
    private String targetId;

    @NotBlank(message = "Target Type is required")
    private String targetType;

    @NotNull(message = "Is Like is required")
    private Boolean isLike;
}
```

</details>

<details>
<summary>Add · LikeResponseDTO.java · course</summary>

`src/main/java/com/example/demo/dto/LikeResponseDTO.java`

```text
+----------------------------+
|      LikeResponseDTO       |
+----------------------------+
| - String id                |
| - String targetId          |
| - String targetType        |
| - Boolean isLike           |
| - LocalDateTime createdAt  |
+----------------------------+
| + getId() : String         |
| + getTargetId() : String   |
| + getTargetType() : String |
+----------------------------+
              |
         contract of
              |
              v
  +------------------------+
  |      ILikeService      |
  +------------------------+
  | + createLike(...)      |
  +------------------------+
```

The original interface references this DTO. The added lab endpoint returns a Like directly.

```java
package com.example.demo.dto;

import java.time.LocalDateTime;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class LikeResponseDTO {
    
    private String id;

    private String targetId;

    private String targetType;

    private Boolean isLike;

    private LocalDateTime createdAt;
}
```

</details>

<details>
<summary>Add · CommentRepository.java · new</summary>

`src/main/java/com/example/demo/repositories/CommentRepository.java`

```text
         +----------------------------------------+
         |           CommentRepository            |
         +----------------------------------------+
         | + findByAnswerId(...) : Flux<Comment>  |
         +----------------------------------------+
                              |
              +---------------+----------------+
              |                                |
           extends                          stores
              v                                v
+--------------------------+      +------------------------+
| ReactiveMongoRepository  |      |        Comment         |
+--------------------------+      +------------------------+
| + findById(id)           |      | - String id            |
+--------------------------+      | - String answerId      |
                                  +------------------------+
                                  | + getId()              |
                                  +------------------------+
```

Fetch a flat thread by answerId. Build a tree in the client from parentId.

```java
package com.example.demo.repositories;

import com.example.demo.models.Comment;
import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import reactor.core.publisher.Flux;

public interface CommentRepository extends ReactiveMongoRepository<Comment, String> {
    Flux<Comment> findByAnswerId(String answerId);
}
```

</details>

<details>
<summary>Add · LikeRepository.java · adapted</summary>

`src/main/java/com/example/demo/repositories/LikeRepository.java`

```text
+------------------------------------------------------------+
|                       LikeRepository                       |
+------------------------------------------------------------+
| + countByTargetIdAndTargetTypeAndIsLike(...) : Mono<Long>  |
+------------------------------------------------------------+
                               |
              +----------------+-----------------+
              |                                  |
           extends                            stores
              v                                  v
+--------------------------+        +------------------------+
| ReactiveMongoRepository  |        |          Like          |
+--------------------------+        +------------------------+
| + findById(id)           |        | - String id            |
+--------------------------+        | - String targetId      |
                                    +------------------------+
                                    | + getId()              |
                                    +------------------------+
```

Count one polarity for one target with an explicit query.

```java
package com.example.demo.repositories;

import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import org.springframework.stereotype.Repository;

import com.example.demo.models.Like;

@Repository
public interface LikeRepository extends ReactiveMongoRepository<Like, String> {
    
    @org.springframework.data.mongodb.repository.Query(value = "{ 'targetId': ?0, 'targetType': ?1, 'isLike': ?2 }", count = true)
    reactor.core.publisher.Mono<Long> countByTargetIdAndTargetTypeAndIsLike(
            String targetId, String targetType, Boolean isLike);
}
```

</details>

<details>
<summary>Add · ILikeService.java · course</summary>

`src/main/java/com/example/demo/services/ILikeService.java`

```text
+----------------------------------------------------------------------+
|                             ILikeService                             |
+----------------------------------------------------------------------+
| + createLike(...) : Mono<LikeResponseDTO>                            |
| + countLikesByTargetIdAndTargetType(...) : Mono<LikeResponseDTO>     |
| + countDisLikesByTargetIdAndTargetType(...) : Mono<LikeResponseDTO>  |
| + toggleLike(...) : Mono<LikeResponseDTO>                            |
+----------------------------------------------------------------------+
                                    |
             +----------------------+----------------------+
             |                                             |
           input                                        output
             v                                             v
+------------------------+                    +------------------------+
|     LikeRequestDTO     |                    |    LikeResponseDTO     |
+------------------------+                    +------------------------+
| - String targetId      |                    | - String id            |
| - String targetType    |                    | - String targetId      |
+------------------------+                    +------------------------+
| + getTargetId()        |                    | + getId()              |
+------------------------+                    +------------------------+
```

Keep this original design exercise as an unused interface. A real toggle requires actor identity and a unique key across actor, target type and target ID.

```java
package com.example.demo.services;

import com.example.demo.dto.LikeRequestDTO;
import com.example.demo.dto.LikeResponseDTO;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

public interface ILikeService {
    
    Mono<LikeResponseDTO> createLike(LikeRequestDTO likeRequestDTO);
    Mono<LikeResponseDTO> countLikesByTargetIdAndTargetType(String targetId, String targetType);
    Mono<LikeResponseDTO> countDisLikesByTargetIdAndTargetType(String targetId, String targetType);
    Mono<LikeResponseDTO> toggleLike(String targetId, String targetType, Boolean isLike);

}
```

</details>

<details>
<summary>Add · DiscussionController.java · new</summary>

`src/main/java/com/example/demo/controllers/DiscussionController.java`

```text
            +--------------------------------+
            |      DiscussionController      |
            +--------------------------------+
            | - CommentRepository comments   |
            | - AnswerRepository answers     |
            | - QuestionRepository questions |
            | - LikeRepository likes         |
            +--------------------------------+
            | + comment(...) : Mono<Comment> |
            | + thread(...) : Flux<Comment>  |
            | + vote(...) : Mono<Like>       |
            | + count(...) : Mono<Long>      |
            +--------------------------------+
                             |
             +---------------+---------------+
             |                               |
          threads                          votes
             v                               v
+------------------------+      +------------------------+
|   CommentRepository    |      |     LikeRepository     |
+------------------------+      +------------------------+
| + findByAnswerId(...)  |      | interface              |
+------------------------+      +------------------------+
```

Validate the target and save the reaction. The small lab groups these endpoints. Move the rules into dedicated services as they grow.

```java
package com.example.demo.controllers;

import com.example.demo.dto.LikeRequestDTO;
import com.example.demo.models.Comment;
import com.example.demo.models.Like;
import com.example.demo.repositories.*;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.server.ResponseStatusException;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class DiscussionController {
    private final CommentRepository comments;
    private final AnswerRepository answers;
    private final QuestionRepository questions;
    private final LikeRepository likes;

    @PostMapping("/comments")
    @ResponseStatus(HttpStatus.CREATED)
    public Mono<Comment> comment(@RequestBody Comment body) {
        if (body.getAnswerId() == null || body.getContent() == null
                || body.getContent().isBlank() || body.getContent().length() > 1000) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        body.setId(null);
        Mono<Boolean> parentOk = body.getParentId() == null ? Mono.just(true)
                : comments.findById(body.getParentId())
                    .map(parent -> body.getAnswerId().equals(parent.getAnswerId()))
                    .defaultIfEmpty(false);
        return answers.existsById(body.getAnswerId()).zipWith(parentOk)
                .filter(pair -> pair.getT1() && pair.getT2())
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                .flatMap(pair -> comments.save(body));
    }

    @GetMapping("/comments/{answerId}")
    public Flux<Comment> thread(@PathVariable String answerId) {
        return comments.findByAnswerId(answerId);
    }

    @PostMapping("/likes")
    @ResponseStatus(HttpStatus.CREATED)
    public Mono<Like> vote(@Valid @RequestBody LikeRequestDTO body) {
        String id = body.getTargetId();
        Mono<Boolean> found = switch (body.getTargetType()) {
            case "QUESTION" -> questions.existsById(id);
            case "ANSWER" -> answers.existsById(id);
            case "COMMENT" -> comments.existsById(id);
            default -> throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        };
        return found.filter(Boolean::booleanValue)
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                .flatMap(ok -> likes.save(Like.builder().targetId(id)
                        .targetType(body.getTargetType()).isLike(body.getIsLike()).build()));
    }

    @GetMapping("/likes/{type}/{id}")
    public Mono<Long> count(@PathVariable String type, @PathVariable String id,
                            @RequestParam boolean positive) {
        return likes.countByTargetIdAndTargetTypeAndIsLike(id, type, positive);
    }
}
```

</details>

```bash
C=$(curl -fsS "$API/comments" -H "$JSON" \
  -d "$(jq -nc --arg a "$A" '{answerId:$a,content:"What happens after expiry?"}')" | jq -er .id)
curl -i "$API/comments" -H "$JSON" \
  -d "$(jq -nc --arg a "$A" --arg c "$C" '{answerId:$a,parentId:$c,content:"The next read loads MongoDB again."}')"
curl -sS "$API/comments/$A"
curl -i "$API/likes" -H "$JSON" \
  -d "$(jq -nc --arg a "$A" '{targetType:"ANSWER",targetId:$a,isLike:true}')"
curl -i "$API/likes/ANSWER/$A?positive=true"
```

Expect two comments linked by parentId, one 201 vote and count 1. Repeat with positive=false for the negative count. Two identical vote POSTs count twice.

- [ ] **Pass** · One answer, two linked comments and one positive vote.

**If stuck** · Check `echo "$Q $A $C"`. A reply must point to a comment on the same answer.

**Try from memory** · How would you limit votes to one per user?

[Map](#map) · [Next · Browse and filter](#p4)

---

<a id="p4"></a>

## 04 · Browse and filter

**Browse one question at a time.** Search text, filter tags and continue after the last timestamp.

```text
oldest                              newest
[  Q at 10:00  ]     |     [  Q2 at 10:01  ]
                cursor        createdAt > cursor
```

**1 · Create the indexes.** This Mongo-only lab uses a versioned mongosh script. No relational Flyway migration is needed. Rerun it on a fresh database.

<details>
<summary>Add · db/V001_indexes.js</summary>

`db/V001_indexes.js`

```javascript
const store = db.getSiblingDB("quora_db");
store.questions.createIndex({createdAt:1, _id:1});
store.questions.createIndex({tags:1});
store.answers.createIndex({questionId:1, createdAt:-1});
store.comments.createIndex({answerId:1, parentId:1});
store.likes.createIndex({targetType:1, targetId:1, isLike:1});
store.schema_versions.updateOne({_id:"V001"}, {$setOnInsert:{appliedAt:new Date()}}, {upsert:true});
```

</details>

```bash
docker compose exec -T mongo mongosh --quiet < db/V001_indexes.js
```

**2 · Add cursor parsing and list routes.** The controller accepts a timestamp. The service validates it before querying Mongo.

<details>
<summary>Add · CursorUtils.java · course</summary>

`src/main/java/com/example/demo/utils/CursorUtils.java`

```text
+------------------------------------+
|            CursorUtils             |
+------------------------------------+
| + isValidCursor(...) : boolean     |
| + parseCursor(...) : LocalDateTime |
+------------------------------------+
                  |
                parses
                  |
                  v
      +------------------------+
      |     LocalDateTime      |
      +------------------------+
      | + parse(...)           |
      +------------------------+
```

Use the last createdAt timestamp from the previous page. The timestamp-only limitation is demonstrated later.

```java
package com.example.demo.utils;

import java.time.LocalDateTime;

public class CursorUtils {

    public static boolean isValidCursor(String cursor) {
        if(cursor == null || cursor.isEmpty()) {
            return false;
        }

        try {
            LocalDateTime.parse(cursor);
            return true;
        } catch (Exception e) {
            return false;
        }
    }

    public static LocalDateTime parseCursor(String cursor) {
        if(!isValidCursor(cursor)) {
            throw new IllegalArgumentException("Invalid cursor");
        }

        return LocalDateTime.parse(cursor);
    }
    
}
```

</details>

<details>
<summary>Replace · QuestionService.java · stage 4</summary>

`src/main/java/com/example/demo/services/QuestionService.java`

```text
+----------------------------------------------------+
|                  QuestionService                   |
+----------------------------------------------------+
| - QuestionRepository questionRepository            |
+----------------------------------------------------+
| + createQuestion(...) : Mono<QuestionResponseDTO>  |
| + getQuestionById(...) : Mono<QuestionResponseDTO> |
| - page(...) : PageRequest                          |
| + getAllQuestions(...) : Flux<QuestionResponseDTO> |
| + searchQuestions(...) : Flux<QuestionResponseDTO> |
+----------------------------------------------------+
                          |
                        reads
                          |
                          v
              +------------------------+
              |   QuestionRepository   |
              +------------------------+
              | + findByTags(...)      |
              +------------------------+
```

```java
package com.example.demo.services;

import org.springframework.web.server.ResponseStatusException;
import org.springframework.http.HttpStatus;

import java.util.List;

import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.utils.CursorUtils;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
public class QuestionService {

    private final QuestionRepository questionRepository;

    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO body) {
        var tags = body.getTags() == null ? List.<String>of() : body.getTags();
        Question question = Question.builder()
                .title(body.getTitle()).content(body.getContent())
                .tags(tags).views(0).build();

        return questionRepository.save(question)
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Mono<QuestionResponseDTO> getQuestionById(String id) {
        return questionRepository.findById(id)
                .map(QuestionAdapter::toQuestionResponseDTO)
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)));
    }

    private PageRequest page(int number, int size) {
        if (number < 0 || size < 1 || size > 50) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid page or size");
        }
        return PageRequest.of(number, size);
    }

    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size) {
        Pageable limit = page(0, size);
        if (cursor == null || cursor.isBlank()) {
            return questionRepository.findByOrderByCreatedAtAsc(limit)
                    .map(QuestionAdapter::toQuestionResponseDTO);
        }
        if (!CursorUtils.isValidCursor(cursor)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid cursor");
        }
        return questionRepository.findByCreatedAtGreaterThanOrderByCreatedAtAsc(
                CursorUtils.parseCursor(cursor), limit).map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Flux<QuestionResponseDTO> searchQuestions(String term, int number, int size) {
        if (term.isBlank() || term.length() > 80) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        return questionRepository.findByTitleOrContentContainingIgnoreCase(
                java.util.regex.Pattern.quote(term), page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Flux<QuestionResponseDTO> byTag(String tag, int number, int size) {
        return questionRepository.findByTags(tag, page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }
}
```

</details>

<details>
<summary>Replace · QuestionController.java · stage 4</summary>

`src/main/java/com/example/demo/controllers/QuestionController.java`

```text
+------------------------------------------------------+
|                  QuestionController                  |
+------------------------------------------------------+
| - QuestionService questionService                    |
+------------------------------------------------------+
| + createQuestion(...) : Mono<QuestionResponseDTO>    |
| + getQuestionById(...) : Mono<QuestionResponseDTO>   |
| + getAllQuestions(...) : Flux<QuestionResponseDTO>   |
| + searchQuestions(...) : Flux<QuestionResponseDTO>   |
| + getQuestionsByTag(...) : Flux<QuestionResponseDTO> |
+------------------------------------------------------+
                           |
                         calls
                           |
                           v
               +------------------------+
               |    QuestionService     |
               +------------------------+
               | + createQuestion(...)  |
               +------------------------+
```

```java
package com.example.demo.controllers;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.services.QuestionService;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;


import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestParam;



@RequiredArgsConstructor
@RestController
@RequestMapping("/api/questions")
public class QuestionController {

    private final QuestionService questionService;
    
    @PostMapping
    @org.springframework.web.bind.annotation.ResponseStatus(org.springframework.http.HttpStatus.CREATED)
    public Mono<QuestionResponseDTO> createQuestion(@jakarta.validation.Valid @RequestBody QuestionRequestDTO questionRequestDTO) {
        return questionService.createQuestion(questionRequestDTO);
    }
    
    @GetMapping("/{id}")
    public Mono<QuestionResponseDTO> getQuestionById(@PathVariable String id) {
        return questionService.getQuestionById(id);
    }

    @GetMapping()
    public Flux<QuestionResponseDTO> getAllQuestions(
        @RequestParam(required = false) String cursor,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.getAllQuestions(cursor, size);
    }

    @GetMapping("/search")
    public Flux<QuestionResponseDTO> searchQuestions(
        @RequestParam String query,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.searchQuestions(query, page, size);
    }
    
    @GetMapping("/tag/{tag}")
    public Flux<QuestionResponseDTO> getQuestionsByTag(@PathVariable String tag,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.byTag(tag, page, size);
    }
}
```

</details>

**3 · Restart and fetch two pages.**

```bash
curl -fsS "$API/questions" -H "$JSON" \
  -d '{"title":"How do cursors work?","content":"Show a second page please.","tags":["mongo"]}'
FIRST=$(curl -fsS "$API/questions?size=1")
echo "$FIRST" | jq
CURSOR=$(echo "$FIRST" | jq -er '.[0].createdAt')
curl -fsSG "$API/questions" --data-urlencode "cursor=$CURSOR" --data-urlencode size=1
curl -fsS "$API/questions/tag/redis"
curl -fsS "$API/questions/search?query=Redis"
curl -i "$API/questions?cursor=invalid"
```

- [ ] **Pass** · The next page has a different ID. The invalid cursor returns 400.

**If stuck** · Use `createdAt` exactly as returned. A timestamp tie can skip a row.

**Try from memory** · Design a cursor with both timestamp and ID.

[Map](#map) · [Next · Cache a question](#p5)

---

<a id="p5"></a>

## 05 · Cache a question

**Two readers, one database lookup.** Cache the response for 60 seconds.

```text
GET Q --> Redis ---- hit ----------------> DTO
            |
           miss --> Mongo --> save 60s --> DTO
```

**1 · Add inside `dependencies { }` and reload Gradle.**

```groovy
    implementation 'org.springframework.boot:spring-boot-starter-data-redis-reactive'
```

```bash
docker compose up -d --wait redis
```

**2 · Wrap the detail lookup.** `Mono.defer` delays Mongo access until a miss. A failed cache read also takes that branch.

<details>
<summary>Add · QuestionCache.java · new</summary>

`src/main/java/com/example/demo/services/QuestionCache.java`

```text
          +------------------------------------------+
          |              QuestionCache               |
          +------------------------------------------+
          | - ReactiveStringRedisTemplate redis      |
          | - ObjectMapper json                      |
          +------------------------------------------+
          | + read(...) : Mono<QuestionResponseDTO>  |
          | + store(...) : Mono<QuestionResponseDTO> |
          | + evict(...) : Mono<Void>                |
          +------------------------------------------+
                                |
                +---------------+------------------+
                |                                  |
              uses                              stores
                v                                  v
+------------------------------+      +------------------------+
| ReactiveStringRedisTemplate  |      |  QuestionResponseDTO   |
+------------------------------+      +------------------------+
| + opsForValue()              |      | - String id            |
+------------------------------+      | - String title         |
                                      +------------------------+
                                      | + getId()              |
                                      +------------------------+
```

On cache timeout, read MongoDB. Malformed JSON also falls back. A write failure does not hide a successful read.

```java
package com.example.demo.services;

import com.example.demo.dto.QuestionResponseDTO;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.time.Duration;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.ReactiveStringRedisTemplate;
import org.springframework.stereotype.Service;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
@Slf4j
public class QuestionCache {
    private final ReactiveStringRedisTemplate redis;
    private final ObjectMapper json;

    public Mono<QuestionResponseDTO> read(String id) {
        return redis.opsForValue().get("question:" + id)
                .flatMap(raw -> Mono.fromCallable(() -> json.readValue(raw, QuestionResponseDTO.class)))
                .timeout(Duration.ofMillis(300))
                .doOnError(e -> log.warn("Question cache unavailable"))
                .onErrorResume(e -> Mono.empty());
    }

    public Mono<QuestionResponseDTO> store(QuestionResponseDTO dto) {
        return Mono.fromCallable(() -> json.writeValueAsString(dto))
                .flatMap(raw -> redis.opsForValue().set("question:" + dto.getId(), raw, Duration.ofSeconds(60)))
                .timeout(Duration.ofMillis(300))
                .thenReturn(dto)
                .onErrorReturn(dto);
    }

    public Mono<Void> evict(String id) {
        return redis.delete("question:" + id).timeout(Duration.ofMillis(300)).then();
    }
}
```

</details>

<details>
<summary>Replace · QuestionService.java · stage 5</summary>

`src/main/java/com/example/demo/services/QuestionService.java`

```text
  +----------------------------------------------------+
  |                  QuestionService                   |
  +----------------------------------------------------+
  | - QuestionRepository questionRepository            |
  | - QuestionCache cache                              |
  +----------------------------------------------------+
  | + createQuestion(...) : Mono<QuestionResponseDTO>  |
  | + getQuestionById(...) : Mono<QuestionResponseDTO> |
  | - page(...) : PageRequest                          |
  | + getAllQuestions(...) : Flux<QuestionResponseDTO> |
  | + searchQuestions(...) : Flux<QuestionResponseDTO> |
  +----------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
           reads                          caches
             v                               v
+------------------------+      +------------------------+
|   QuestionRepository   |      |     QuestionCache      |
+------------------------+      +------------------------+
| + findByTags(...)      |      | - ObjectMapper json    |
+------------------------+      +------------------------+
                                | + read(...)            |
                                +------------------------+
```

```java
package com.example.demo.services;

import org.springframework.web.server.ResponseStatusException;
import org.springframework.http.HttpStatus;

import java.util.List;

import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.utils.CursorUtils;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
public class QuestionService {

    private final QuestionRepository questionRepository;

    private final QuestionCache cache;

    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO body) {
        var tags = body.getTags() == null ? List.<String>of() : body.getTags();
        Question question = Question.builder()
                .title(body.getTitle()).content(body.getContent())
                .tags(tags).views(0).build();

        return questionRepository.save(question)
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Mono<QuestionResponseDTO> getQuestionById(String id) {
        return cache.read(id)
                .switchIfEmpty(Mono.defer(() -> questionRepository.findById(id)
                        .map(QuestionAdapter::toQuestionResponseDTO)
                        .flatMap(cache::store)))
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)));
    }

    private PageRequest page(int number, int size) {
        if (number < 0 || size < 1 || size > 50) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid page or size");
        }
        return PageRequest.of(number, size);
    }

    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size) {
        Pageable limit = page(0, size);
        if (cursor == null || cursor.isBlank()) {
            return questionRepository.findByOrderByCreatedAtAsc(limit)
                    .map(QuestionAdapter::toQuestionResponseDTO);
        }
        if (!CursorUtils.isValidCursor(cursor)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid cursor");
        }
        return questionRepository.findByCreatedAtGreaterThanOrderByCreatedAtAsc(
                CursorUtils.parseCursor(cursor), limit).map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Flux<QuestionResponseDTO> searchQuestions(String term, int number, int size) {
        if (term.isBlank() || term.length() > 80) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        return questionRepository.findByTitleOrContentContainingIgnoreCase(
                java.util.regex.Pattern.quote(term), page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Flux<QuestionResponseDTO> byTag(String tag, int number, int size) {
        return questionRepository.findByTags(tag, page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }
}
```

</details>

**Focus** · Trace `cache.read` → `switchIfEmpty` → `cache.store`. Only the first call needs all three.

**3 · Restart and compare the two reads.**

```bash
for i in 1 2; do
  curl -fsS "$API/questions/$Q" | jq .id
  docker compose exec -T redis redis-cli TTL "question:$Q"
done
docker compose exec -T redis redis-cli INFO stats | grep keyspace
```

- [ ] **Pass** · Same ID twice. TTL is positive and the hit counter increases on the repeat.

**If stuck** · TTL -2 means missing. Check Redis, repeat immediately and look for cache warnings.

**Try from memory** · Wait 61 seconds. Predict which branch the next read takes.

[Map](#map) · [Next · Count views](#p6)

---

<a id="p6"></a>

## 06 · Count views

**Count every successful detail lookup.** Publish after the hit and miss branches join.

```text
Redis hit ---+
             +--> publish --> broker ACK --> HTTP 200
Mongo read --+        |
                      v
                    Kafka --> listener --> Mongo $inc
```

**1 · Add inside `dependencies { }` and reload Gradle.**

```groovy
    implementation 'org.springframework.kafka:spring-kafka'
```

```bash
docker compose up -d --wait kafka
```

**2 · Wire the event.** The response waits for the send acknowledgement. The consumer updates the counter separately.

<details>
<summary>Add · ViewCountEvent.java · course</summary>

`src/main/java/com/example/demo/events/ViewCountEvent.java`

```text
               +----------------------------------+
               |          ViewCountEvent          |
               +----------------------------------+
               | - String targetId                |
               | - String targetType              |
               | - LocalDateTime timestamp        |
               +----------------------------------+
               | + getTargetId() : String         |
               | + getTargetType() : String       |
               | + getTimestamp() : LocalDateTime |
               +----------------------------------+
                                 |
             +-------------------+---------------+
             |                                   |
        created for                         handled by
             v                                   v
+------------------------+      +--------------------------------+
|        Question        |      |       KafkaEventConsumer       |
+------------------------+      +--------------------------------+
| - String id            |      | - ReactiveMongoTemplate mongo  |
| - String title         |      +--------------------------------+
+------------------------+      | + handleViewCountEvent(...)    |
| + getId()              |      +--------------------------------+
+------------------------+
```

The target ID is also the Kafka key. A timestamp is not an event ID.

```java
package com.example.demo.events;

import java.time.LocalDateTime;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class ViewCountEvent {
    
    private String targetId;
    private String targetType;
    private LocalDateTime timestamp;

}
```

</details>

<details>
<summary>Add · KafkaConfig.java · adapted</summary>

`src/main/java/com/example/demo/config/KafkaConfig.java`

```text
              +----------------------------+
              |        KafkaConfig         |
              +----------------------------+
              | - String bootstrapServer   |
              | - String groupId           |
              | + String TOPIC_NAME        |
              +----------------------------+
              | + viewsTopic() : NewTopic  |
              +----------------------------+
                             |
             +---------------+---------------+
             |                               |
          creates                       serializes
             v                               v
+------------------------+      +------------------------+
|     KafkaTemplate      |      |     ViewCountEvent     |
+------------------------+      +------------------------+
| + send(...)            |      | - String targetId      |
+------------------------+      | - String targetType    |
                                +------------------------+
                                | + getTargetId()        |
                                +------------------------+
```

Create six partitions and one consumer thread per app instance. The course setting of three threads per pod would leave many idle when scaling to six pods. Replication factor one is for a single-broker lab.

```java
package com.example.demo.config;

import java.util.HashMap;
import java.util.Map;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.DefaultKafkaConsumerFactory;
import org.springframework.kafka.core.ProducerFactory;
import org.springframework.kafka.support.serializer.JsonDeserializer;
import org.springframework.kafka.support.serializer.JsonSerializer;

@Configuration
@EnableKafka
public class KafkaConfig {


    @Value("${spring.kafka.bootstrap-servers:localhost:9092}")
    private String bootstrapServer;

    @Value("${spring.kafka.consumer.group-id:view-count-consumer}")
    private String groupId;

    public static final String TOPIC_NAME = "view-count-topic";
    

    @Bean
    public ProducerFactory<String, Object> producerFactory() { // producer factory is used to create a producer
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServer);
        configProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        System.out.println("Producer factory created with config: " + configProps);
        return new DefaultKafkaProducerFactory<>(configProps);

    }

    @Bean
    public ConsumerFactory<String, Object> consumerFactory() {
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServer);
        configProps.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        configProps.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        configProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        configProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        configProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        configProps.put(JsonDeserializer.TRUSTED_PACKAGES, "com.example.demo.events");

        return new DefaultKafkaConsumerFactory<>(configProps);
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }


    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, Object> factory = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.setConcurrency(1);
        return factory;
    }

    @Bean
    public org.apache.kafka.clients.admin.NewTopic viewsTopic() {
        return new org.apache.kafka.clients.admin.NewTopic(TOPIC_NAME, 6, (short) 1);
    }
}
```

</details>

<details>
<summary>Add · KafkaEventProducer.java · adapted</summary>

`src/main/java/com/example/demo/producers/KafkaEventProducer.java`

```text
    +------------------------------------------------+
    |               KafkaEventProducer               |
    +------------------------------------------------+
    | - KafkaTemplate<String, Object> kafkaTemplate  |
    +------------------------------------------------+
    | + publishViewCountEvent(...) : Mono<Void>      |
    +------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
           uses                          publishes
             v                               v
+------------------------+      +------------------------+
|     KafkaTemplate      |      |     ViewCountEvent     |
+------------------------+      +------------------------+
| + send(...)            |      | - String targetId      |
+------------------------+      | - String targetType    |
                                +------------------------+
                                | + getTargetId()        |
                                +------------------------+
```

Compose the send future into the response. A Kafka failure now fails the detail request. Discuss whether analytics should block reads before shipping this policy.

```java
package com.example.demo.producers;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

import com.example.demo.config.KafkaConfig;
import com.example.demo.events.ViewCountEvent;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class KafkaEventProducer {
    
    private final KafkaTemplate<String, Object> kafkaTemplate;

    public reactor.core.publisher.Mono<Void> publishViewCountEvent(ViewCountEvent event) {
        return reactor.core.publisher.Mono.fromFuture(() ->
                kafkaTemplate.send(KafkaConfig.TOPIC_NAME, event.getTargetId(), event))
                .subscribeOn(reactor.core.scheduler.Schedulers.boundedElastic())
                .then();
    }
}
```

</details>

<details>
<summary>Add · KafkaEventConsumer.java · adapted</summary>

`src/main/java/com/example/demo/consumers/KafkaEventConsumer.java`

```text
       +------------------------------------------+
       |            KafkaEventConsumer            |
       +------------------------------------------+
       | - ReactiveMongoTemplate mongo            |
       +------------------------------------------+
       | + handleViewCountEvent(...) : Mono<Void> |
       +------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
         receives                         updates
             v                               v
+------------------------+      +------------------------+
|     ViewCountEvent     |      | ReactiveMongoTemplate  |
+------------------------+      +------------------------+
| - String targetId      |      | + updateFirst(...)     |
| - String targetType    |      +------------------------+
+------------------------+
| + getTargetId()        |
+------------------------+
```

Atomic increment avoids lost updates. A new counter starts at zero, then becomes one. Unlike manual subscribe, the returned Mono lets the listener container observe completion. Retries can still double-count.

```java
package com.example.demo.consumers;

import org.springframework.data.mongodb.core.ReactiveMongoTemplate;
import org.springframework.data.mongodb.core.query.Criteria;
import org.springframework.data.mongodb.core.query.Query;
import org.springframework.data.mongodb.core.query.Update;
import reactor.core.publisher.Mono;
import com.example.demo.models.Question;


import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

import com.example.demo.config.KafkaConfig;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.repositories.QuestionRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class KafkaEventConsumer {
    
    private final ReactiveMongoTemplate mongo;

    @KafkaListener(topics = KafkaConfig.TOPIC_NAME,
            groupId = "${spring.kafka.consumer.group-id}")
    public Mono<Void> handleViewCountEvent(ViewCountEvent event) {
        Query query = Query.query(Criteria.where("id").is(event.getTargetId()));
        return mongo.updateFirst(query, new Update().inc("views", 1), Question.class)
                .then();
    }
}
```

</details>

<details>
<summary>Replace · QuestionService.java · stage 6</summary>

`src/main/java/com/example/demo/services/QuestionService.java`

```text
     +----------------------------------------------------+
     |                  QuestionService                   |
     +----------------------------------------------------+
     | - QuestionRepository questionRepository            |
     | - QuestionCache cache                              |
     | - KafkaEventProducer kafkaEventProducer            |
     +----------------------------------------------------+
     | + createQuestion(...) : Mono<QuestionResponseDTO>  |
     | + getQuestionById(...) : Mono<QuestionResponseDTO> |
     | - page(...) : PageRequest                          |
     | + getAllQuestions(...) : Flux<QuestionResponseDTO> |
     | + searchQuestions(...) : Flux<QuestionResponseDTO> |
     +----------------------------------------------------+
                                |
             +------------------+---------------+
             |                                  |
           reads                            publishes
             v                                  v
+------------------------+      +------------------------------+
|   QuestionRepository   |      |      KafkaEventProducer      |
+------------------------+      +------------------------------+
| + findByTags(...)      |      | + publishViewCountEvent(...) |
+------------------------+      +------------------------------+
```

```java
package com.example.demo.services;

import org.springframework.web.server.ResponseStatusException;
import org.springframework.http.HttpStatus;

import java.time.LocalDateTime;
import java.util.List;

import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.models.Question;
import com.example.demo.producers.KafkaEventProducer;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.utils.CursorUtils;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
public class QuestionService {

    private final QuestionRepository questionRepository;

    private final QuestionCache cache;
    private final KafkaEventProducer kafkaEventProducer;

    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO body) {
        var tags = body.getTags() == null ? List.<String>of() : body.getTags();
        Question question = Question.builder()
                .title(body.getTitle()).content(body.getContent())
                .tags(tags).views(0).build();

        return questionRepository.save(question)
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Mono<QuestionResponseDTO> getQuestionById(String id) {
        return cache.read(id)
                .switchIfEmpty(Mono.defer(() -> questionRepository.findById(id)
                        .map(QuestionAdapter::toQuestionResponseDTO)
                        .flatMap(cache::store)))
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                .flatMap(dto -> kafkaEventProducer.publishViewCountEvent(
                        new ViewCountEvent(id, "question", LocalDateTime.now()))
                        .thenReturn(dto));
    }

    private PageRequest page(int number, int size) {
        if (number < 0 || size < 1 || size > 50) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid page or size");
        }
        return PageRequest.of(number, size);
    }

    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size) {
        Pageable limit = page(0, size);
        if (cursor == null || cursor.isBlank()) {
            return questionRepository.findByOrderByCreatedAtAsc(limit)
                    .map(QuestionAdapter::toQuestionResponseDTO);
        }
        if (!CursorUtils.isValidCursor(cursor)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid cursor");
        }
        return questionRepository.findByCreatedAtGreaterThanOrderByCreatedAtAsc(
                CursorUtils.parseCursor(cursor), limit).map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Flux<QuestionResponseDTO> searchQuestions(String term, int number, int size) {
        if (term.isBlank() || term.length() > 80) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        return questionRepository.findByTitleOrContentContainingIgnoreCase(
                java.util.regex.Pattern.quote(term), page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    public Flux<QuestionResponseDTO> byTag(String tag, int number, int size) {
        return questionRepository.findByTags(tag, page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }
}
```

</details>

**Focus** · In `getQuestionById`, follow `.flatMap(dto -> ...)` to `.thenReturn(dto)`. A send failure interrupts the read.

**3 · Restart. Measure before and after.**

```bash
showViews() {
  docker compose exec -T mongo mongosh quora_db --quiet --eval \
    "db.questions.findOne({_id:ObjectId('$Q')},{views:1})"
}
showViews
curl -fsS "$API/questions/$Q" | jq .id
curl -fsS "$API/questions/$Q" | jq .id
showViews
```

- [ ] **Pass** · Run `showViews` again after delivery. Expect +2 without retries or other readers.

**If stuck** · The API omits views. Inspect Mongo and the listener logs. A delayed update can be normal.

**Try from memory** · Why can a replay count twice even with atomic `$inc`?

[Map](#map) · [Next · Search the index](#p7)

---

<a id="p7"></a>

## 07 · Search the index

**Find a new question by keyword.** Existing Mongo documents need a separate backfill.

```text
POST --> Mongo saved --> index by ID --> 201
            |                 |
         /search        /elasticsearch
```

**1 · Add inside `dependencies { }` and reload Gradle.**

```groovy
    implementation 'org.springframework.boot:spring-boot-starter-data-elasticsearch'
```

```bash
docker compose up -d --wait elastic
```

<details>
<summary>Compare · final · build.gradle</summary>

`build.gradle`

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.16'
    id 'io.spring.dependency-management' version '1.1.7'
}
java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }
}
repositories { mavenCentral() }
configurations { nrAgent }
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis-reactive'
    implementation 'org.springframework.boot:spring-boot-starter-data-elasticsearch'
    implementation 'org.springframework.kafka:spring-kafka'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    nrAgent('com.newrelic.agent.java:newrelic-agent:9.5.0') { transitive = false }
}
tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}
tasks.named('bootJar') { archiveFileName = 'quora.jar' }
tasks.named('test') { useJUnitPlatform() }
tasks.register('copyAgent', Copy) {
    from configurations.nrAgent
    into layout.buildDirectory.dir('nr')
    rename { 'newrelic.jar' }
}
```

</details>

**2 · Map the search document.** The repository blocks. The service moves the call to `boundedElastic`.

<details>
<summary>Add · QuestionElasticDocument.java · course</summary>

`src/main/java/com/example/demo/models/QuestionElasticDocument.java`

```text
+--------------------------+
| QuestionElasticDocument  |
+--------------------------+
| - String id              |
| - String title           |
| - String content         |
+--------------------------+
| + getId() : String       |
| + getTitle() : String    |
| + getContent() : String  |
+--------------------------+
             |
           copies
             |
             v
 +------------------------+
 |        Question        |
 +------------------------+
 | - String id            |
 | - String title         |
 +------------------------+
 | + getId()              |
 +------------------------+
```

Use the Mongo ID as the search document ID so reindexing can replace a document.

```java
package com.example.demo.models;

import org.springframework.data.annotation.Id;
import org.springframework.data.elasticsearch.annotations.Document;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(indexName = "questions")
public class QuestionElasticDocument {
    
    @Id
    private String id;

    private String title;

    private String content;
}
```

</details>

<details>
<summary>Add · QuestionDocumentRepository.java · course</summary>

`src/main/java/com/example/demo/repositories/QuestionDocumentRepository.java`

```text
     +--------------------------------------------------+
     |            QuestionDocumentRepository            |
     +--------------------------------------------------+
     | + findByTitleContainingOrContentContaining(...)  |
     +--------------------------------------------------+
                               |
              +----------------+----------------+
              |                                 |
           extends                           stores
              v                                 v
+--------------------------+      +--------------------------+
| ElasticsearchRepository  |      | QuestionElasticDocument  |
+--------------------------+      +--------------------------+
| + save(document)         |      | - String id              |
+--------------------------+      | - String title           |
                                  +--------------------------+
                                  | + getId()                |
                                  +--------------------------+
```

This course repository returns a blocking List. Only invoke it on a worker. Containing search is a teaching example and needs result limits for large indexes.

```java
package com.example.demo.repositories;

import java.util.List;

import org.springframework.data.elasticsearch.repository.ElasticsearchRepository;

import com.example.demo.models.QuestionElasticDocument;

public interface QuestionDocumentRepository extends ElasticsearchRepository<QuestionElasticDocument, String> {
    
    List<QuestionElasticDocument> findByTitleContainingOrContentContaining(String title, String content);
}
```

</details>

<details>
<summary>Add · IQuestionIndexService.java · course</summary>

`src/main/java/com/example/demo/services/IQuestionIndexService.java`

```text
+------------------------------------+
|       IQuestionIndexService        |
+------------------------------------+
| + createQuestionIndex(...) : void  |
+------------------------------------+
                  |
               indexes
                  |
                  v
      +------------------------+
      |        Question        |
      +------------------------+
      | - String id            |
      | - String title         |
      +------------------------+
      | + getId()              |
      +------------------------+
```

The original interface deliberately keeps its synchronous method.

```java
package com.example.demo.services;

import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;

public interface IQuestionIndexService {
    

    void createQuestionIndex(Question question) ;
}
```

</details>

<details>
<summary>Add · QuestionIndexService.java · course</summary>

`src/main/java/com/example/demo/services/QuestionIndexService.java`

```text
   +----------------------------------------------------------+
   |                   QuestionIndexService                   |
   +----------------------------------------------------------+
   | - QuestionDocumentRepository questionDocumentRepository  |
   +----------------------------------------------------------+
   | + createQuestionIndex(...) : void                        |
   +----------------------------------------------------------+
                                 |
               +-----------------+-----------------+
               |                                   |
          implements                             uses
               v                                   v
+----------------------------+      +----------------------------+
|   IQuestionIndexService    |      | QuestionDocumentRepository |
+----------------------------+      +----------------------------+
| + createQuestionIndex(...) |      | interface                  |
+----------------------------+      +----------------------------+
```

Build a small document containing ID, title and content. The caller chooses the execution thread.

```java
package com.example.demo.services;

import org.springframework.stereotype.Service;

import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;
import com.example.demo.repositories.QuestionDocumentRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class QuestionIndexService implements IQuestionIndexService {
    
    private final QuestionDocumentRepository questionDocumentRepository;

    @Override
    public void createQuestionIndex(Question question) {
        QuestionElasticDocument document = QuestionElasticDocument.builder()
            .id(question.getId())
            .title(question.getTitle())
            .content(question.getContent())
            .build();

        questionDocumentRepository.save(document);
    }
}
```

</details>

**3 · Finish the question API.** Introduce its full interface now that every dependency exists. Keep the original question for a delete-conflict test.

<details>
<summary>Add · IQuestionService.java · adapted</summary>

`src/main/java/com/example/demo/services/IQuestionService.java`

```text
   +----------------------------------------------------+
   |                  IQuestionService                  |
   +----------------------------------------------------+
   | + createQuestion(...) : Mono<QuestionResponseDTO>  |
   | + searchQuestions(...) : Flux<QuestionResponseDTO> |
   | + getAllQuestions(...) : Flux<QuestionResponseDTO> |
   | + getQuestionById(...) : Mono<QuestionResponseDTO> |
   | + searchQuestionsByElasticsearch(...)              |
   +----------------------------------------------------+
                              |
             +----------------+---------------+
             |                                |
          returns                         searches
             v                                v
+------------------------+      +--------------------------+
|  QuestionResponseDTO   |      | QuestionElasticDocument  |
+------------------------+      +--------------------------+
| - String id            |      | - String id              |
| - String title         |      | - String title           |
+------------------------+      +--------------------------+
| + getId()              |      | + getId()                |
+------------------------+      +--------------------------+
```

Expose reactive search, tag filtering and question removal. The page number is zero-based.

```java
package com.example.demo.services;

import java.util.List;

import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

public interface IQuestionService {
    
    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO questionRequestDTO);

    public Flux<QuestionResponseDTO> searchQuestions(String searchTerm, int offset, int page);

    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size);

    public Mono<QuestionResponseDTO> getQuestionById(String id);

    public Mono<List<QuestionElasticDocument>> searchQuestionsByElasticsearch(String query);
    Flux<QuestionResponseDTO> byTag(String tag, int page, int size);
    Mono<Void> delete(String id);
}
```

</details>

<details>
<summary>Replace · QuestionService.java · adapted</summary>

`src/main/java/com/example/demo/services/QuestionService.java`

```text
  +----------------------------------------------------------+
  |                     QuestionService                      |
  +----------------------------------------------------------+
  | - QuestionRepository questionRepository                  |
  | - KafkaEventProducer kafkaEventProducer                  |
  | - IQuestionIndexService questionIndexService             |
  | - QuestionDocumentRepository questionDocumentRepository  |
  | - QuestionCache cache                                    |
  | - AnswerRepository answers                               |
  +----------------------------------------------------------+
  | + createQuestion(...) : Mono<QuestionResponseDTO>        |
  | + getQuestionById(...) : Mono<QuestionResponseDTO>       |
  | - page(...) : PageRequest                                |
  | + getAllQuestions(...) : Flux<QuestionResponseDTO>       |
  | + searchQuestions(...) : Flux<QuestionResponseDTO>       |
  +----------------------------------------------------------+
                                |
             +------------------+---------------+
             |                                  |
         persists                           publishes
             v                                  v
+------------------------+      +------------------------------+
|   QuestionRepository   |      |      KafkaEventProducer      |
+------------------------+      +------------------------------+
| + findByTags(...)      |      | + publishViewCountEvent(...) |
+------------------------+      +------------------------------+
```

Follow createQuestion first, then getQuestionById. The deferred fallback avoids even invoking Mongo on a cache hit. The remaining fields in the box show search, caching and answer checks.

```java
package com.example.demo.services;

import reactor.core.scheduler.Schedulers;
import org.springframework.web.server.ResponseStatusException;
import org.springframework.http.HttpStatus;
import com.example.demo.repositories.AnswerRepository;


import java.time.LocalDateTime;
import java.util.List;

import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;
import com.example.demo.producers.KafkaEventProducer;
import com.example.demo.repositories.QuestionDocumentRepository;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.utils.CursorUtils;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
public class QuestionService implements IQuestionService {

    private final QuestionRepository questionRepository;

    private final KafkaEventProducer kafkaEventProducer;

    private final IQuestionIndexService questionIndexService;

    private final QuestionDocumentRepository questionDocumentRepository;
    
    private final QuestionCache cache;
    private final AnswerRepository answers;

    @Override
    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO body) {
        var tags = body.getTags() == null ? List.<String>of() : body.getTags();
        Question question = Question.builder()
                .title(body.getTitle()).content(body.getContent())
                .tags(tags).views(0).build();

        return questionRepository.save(question)
                .flatMap(saved -> Mono.fromRunnable(() -> questionIndexService.createQuestionIndex(saved))
                        .subscribeOn(Schedulers.boundedElastic())
                        .thenReturn(QuestionAdapter.toQuestionResponseDTO(saved)));
    }

    @Override
    public Mono<QuestionResponseDTO> getQuestionById(String id) {
        return cache.read(id)
                .switchIfEmpty(Mono.defer(() -> questionRepository.findById(id)
                        .map(QuestionAdapter::toQuestionResponseDTO)
                        .flatMap(cache::store)))
                .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                .flatMap(dto -> kafkaEventProducer.publishViewCountEvent(
                        new ViewCountEvent(id, "question", LocalDateTime.now()))
                        .thenReturn(dto));
    }

    private PageRequest page(int number, int size) {
        if (number < 0 || size < 1 || size > 50) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid page or size");
        }
        return PageRequest.of(number, size);
    }

    @Override
    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size) {
        Pageable limit = page(0, size);
        if (cursor == null || cursor.isBlank()) {
            return questionRepository.findByOrderByCreatedAtAsc(limit)
                    .map(QuestionAdapter::toQuestionResponseDTO);
        }
        if (!CursorUtils.isValidCursor(cursor)) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Invalid cursor");
        }
        return questionRepository.findByCreatedAtGreaterThanOrderByCreatedAtAsc(
                CursorUtils.parseCursor(cursor), limit).map(QuestionAdapter::toQuestionResponseDTO);
    }

    @Override
    public Flux<QuestionResponseDTO> searchQuestions(String term, int number, int size) {
        if (term.isBlank() || term.length() > 80) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        return questionRepository.findByTitleOrContentContainingIgnoreCase(
                java.util.regex.Pattern.quote(term), page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    @Override
    public Mono<List<QuestionElasticDocument>> searchQuestionsByElasticsearch(String query) {
        if (!query.matches("[a-zA-Z0-9 ]{1,80}") || query.isBlank()) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST);
        }
        return Mono.fromCallable(() -> questionDocumentRepository
                .findByTitleContainingOrContentContaining(query, query))
                .subscribeOn(Schedulers.boundedElastic());
    }

    @Override
    public Flux<QuestionResponseDTO> byTag(String tag, int number, int size) {
        return questionRepository.findByTags(tag, page(number, size))
                .map(QuestionAdapter::toQuestionResponseDTO);
    }

    @Override
    public Mono<Void> delete(String id) {
        return answers.countByQuestionId(id).flatMap(count -> {
            if (count > 0) return Mono.error(new ResponseStatusException(HttpStatus.CONFLICT));
            return questionRepository.findById(id)
                    .switchIfEmpty(Mono.error(new ResponseStatusException(HttpStatus.NOT_FOUND)))
                    .flatMap(question -> Mono.fromRunnable(() -> questionDocumentRepository.deleteById(id))
                            .subscribeOn(Schedulers.boundedElastic())
                            .then(questionRepository.delete(question)))
                    .then(cache.evict(id));
        });
    }
}
```

</details>

<details>
<summary>Replace · QuestionController.java · adapted</summary>

`src/main/java/com/example/demo/controllers/QuestionController.java`

```text
+----------------------------------------------------+
|                 QuestionController                 |
+----------------------------------------------------+
| - IQuestionService questionService                 |
+----------------------------------------------------+
| + createQuestion(...) : Mono<QuestionResponseDTO>  |
| + getQuestionById(...) : Mono<QuestionResponseDTO> |
| + getAllQuestions(...) : Flux<QuestionResponseDTO> |
| + deleteQuestionById(...) : Mono<Void>             |
| + searchQuestions(...) : Flux<QuestionResponseDTO> |
+----------------------------------------------------+
                          |
                      delegates
                          |
                          v
              +------------------------+
              |    IQuestionService    |
              +------------------------+
              | + createQuestion(...)  |
              +------------------------+
```

Activate request validation, return 201 for creation and 204 for deletion. Missing IDs return 404. A question with answers returns 409 on deletion.

```java
package com.example.demo.controllers;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.QuestionElasticDocument;
import com.example.demo.services.IQuestionService;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;

import java.util.List;

import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestParam;



@RequiredArgsConstructor
@RestController
@RequestMapping("/api/questions")
public class QuestionController {

    private final IQuestionService questionService;
    
    @PostMapping
    @org.springframework.web.bind.annotation.ResponseStatus(org.springframework.http.HttpStatus.CREATED)
    public Mono<QuestionResponseDTO> createQuestion(@jakarta.validation.Valid @RequestBody QuestionRequestDTO questionRequestDTO) {
        return questionService.createQuestion(questionRequestDTO);
    }
    
    @GetMapping("/{id}")
    public Mono<QuestionResponseDTO> getQuestionById(@PathVariable String id) {
        return questionService.getQuestionById(id);
    }

    @GetMapping()
    public Flux<QuestionResponseDTO> getAllQuestions(
        @RequestParam(required = false) String cursor,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.getAllQuestions(cursor, size);
    }

    @org.springframework.web.bind.annotation.ResponseStatus(org.springframework.http.HttpStatus.NO_CONTENT)
    @DeleteMapping("/{id}")
    public Mono<Void> deleteQuestionById(@PathVariable String id) {
        return questionService.delete(id);
    }

    @GetMapping("/search")
    public Flux<QuestionResponseDTO> searchQuestions(
        @RequestParam String query,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.searchQuestions(query, page, size);
    }
    
    @GetMapping("/tag/{tag}")
    public Flux<QuestionResponseDTO> getQuestionsByTag(@PathVariable String tag,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.byTag(tag, page, size);
    }


    @GetMapping("/elasticsearch")
    public Mono<List<QuestionElasticDocument>> searchQuestionsByElasticsearch(@RequestParam String query) {
        return questionService.searchQuestionsByElasticsearch(query);
    }

    
    
    
}
```

</details>

**Focus** · In `createQuestion`, compare the earlier `.map(...)` with the new `.flatMap(...)`. The second version waits for indexing before returning the saved DTO.

**4 · Restart and create a fresh document.**

```bash
TERM_ID=Stream$(date +%s)
NEW_ID=$(curl -fsS "$API/questions" -H "$JSON" \
  -d "$(jq -nc --arg t "$TERM_ID" '{title:$t,content:"Find this indexed question."}')" | jq -er .id)
echo "$NEW_ID"
curl -fsS "$API/questions/elasticsearch?query=$TERM_ID" | jq
curl -i -X DELETE "$API/questions/$Q"
```

<details>
<summary>Trace the final create, read and delete paths</summary>

```text
WRITE
POST /api/questions
  -> validate DTO -> save Q1 in MongoDB (views = 0)
  -> index Q1 on boundedElastic -> map DTO -> 201

READ
GET /api/questions/Q1
  -> Redis GET question:Q1
     | hit  -> cached DTO ------------------+
     | miss -> Mongo -> write DTO (60 s) ---+
                                             |
  Kafka broker acknowledges send <-----------+
  -> 200 response               -> listener increments Mongo views
```

| Time | Redis | Kafka | Mongo views |
|---|---|---|---:|
| After create | Empty | No event | 0 |
| First GET | Miss, then fill | Send Q1 | 0 or 1 |
| Second GET | Usually a hit | Send Q1 again | 0 to 2 before catch-up |
| Listener caught up | DTO remains unchanged | Two processed events | 2 without redelivery |

**Search** · A Mongo literal search filters title and content. Elasticsearch serves a separate document. A write failure after Mongo save can leave the question present but missing from search. An inverted index maps analyzed terms to documents. The course Containing query can use wildcard matching, which behaves differently from a relevance-ranked match query.

**Pagination** · Fetch two questions, copy createdAt from the last one and send it as cursor. Strictly greater skips rows that share that exact timestamp. Upgrade to ordered (createdAt, _id) with a compound predicate before using this for a high-write feed.

</details>

- [ ] **Pass** · The search returns the new ID after refresh. Deleting the answered question returns 409.

**If stuck** · Retry the search after refresh. If indexing failed, inspect Mongo before resending POST.

**Try from memory** · How would you repair a failed index write without creating another question?

[Map](#map) · [Next · Open the React app](#p8)

---

<a id="p8"></a>

## 08 · Open the React app

**Use the app in a browser.** Stop host Spring first. Keep the backing services running.

```text
React source --> npm build --> Spring static folder
                                      |
Browser :8080 <------ Docker <--------+
```

Use Node 22. Create the three UI files in order.

```text
+-------------------------------+
| App                           |
+-------------------------------+
| - questions, selected, replies |
+-------------------------------+
| + load()   + open()   + ask() |
+---------------+---------------+
                |
       +--------+--------+
       v                 v
+--------------+   +----------------+
| questions    |   | answers        |
| POST / GET   |   | POST / GET     |
+--------------+   +----------------+
```

<details>
<summary>Add · ui/package.json</summary>

`ui/package.json`

```json
{
  "private": true,
  "scripts": {
    "build": "esbuild app.js --bundle --minify --outfile=../src/main/resources/static/app.js"
  },
  "dependencies": {"react": "18.3.1", "react-dom": "18.3.1"},
  "devDependencies": {"esbuild": "0.25.5"}
}
```

</details>

<details>
<summary>Add · src/main/resources/static/index.html</summary>

`src/main/resources/static/index.html`

```html
<!doctype html>
<html lang="en"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ask · Reactor lab</title>
<style>
body{font:17px/1.5 system-ui;max-width:680px;margin:3rem auto;padding:0 1rem;color:#17283a}
input,textarea,button{font:inherit;padding:.6rem;margin:.3rem 0;border:1px solid #aebcc6;border-radius:6px}
input,textarea{width:100%;box-sizing:border-box}button{background:#145a59;color:white;cursor:pointer}
article{border-top:1px solid #ccd6dc;padding:1rem 0}article button{background:white;color:#145a59}
</style></head>
<body><main id="root"></main><script src="/app.js"></script></body></html>
```

</details>

<details>
<summary>Add · ui/app.js</summary>

`ui/app.js`

```javascript
import React, { useEffect, useState } from "react";
import { createRoot } from "react-dom/client";
const h = React.createElement;

async function api(path, body) {
    const res = await fetch("/api/" + path, body ? {
        method: "POST", headers: {"Content-Type":"application/json"},
        body: JSON.stringify(body)
    } : {});
    if (!res.ok) throw new Error("HTTP " + res.status);
    return res.json();
}

function App() {
    const [questions, list] = useState([]);
    const [selected, select] = useState(null);
    const [replies, show] = useState([]);
    const [error, fail] = useState("");
    const run = fn => { fail(""); fn().catch(e => fail(e.message)); };
    async function load() { list(await api("questions?size=50")); }
    useEffect(() => { run(load); }, []);

    async function open(id) {
        const [q, a] = await Promise.all([api("questions/" + id),
            api("answers/question/" + id + "/latest")]);
        select(q);
        show(a);
    }

    async function ask(form) {
        const q = await api("questions", Object.fromEntries(new FormData(form)));
        list(old => [q, ...old]);
        form.reset();
        await open(q.id);
    }

    async function reply(form) {
        const content = new FormData(form).get("content");
        const a = await api("answers", {content, questionId:selected.id});
        show(old => [a, ...old]);
        form.reset();
    }

    const submit = fn => e => {
        e.preventDefault();
        const form = e.currentTarget;
        run(() => fn(form));
    };
    const field = text => h("textarea", {name:"content", placeholder:text,
        "aria-label":text, required:true, minLength:10, maxLength:1000});

    return h("div", null, h("h1", null, "Ask the community"),
        h("form", {onSubmit:submit(ask)},
            h("input", {name:"title", required:true, minLength:10, maxLength:100,
                placeholder:"Question title", "aria-label":"Question title"}),
            field("Add context"), h("button", null, "Post question")),
        h("p", {role:"alert"}, error),
        selected && h("section", null, h("h2", null, selected.title),
            h("p", null, selected.content),
            h("form", {onSubmit:submit(reply)}, field("Your answer"),
                h("button", null, "Post answer")),
            replies.map(a => h("p", {key:a.id}, a.content))),
        h("h2", null, "Questions"),
        questions.map(q => h("article", {key:q.id},
            h("button", {onClick:() => run(() => open(q.id))}, q.title))));
}
createRoot(document.getElementById("root")).render(h(App));
```

</details>

```bash
(cd ui && npm install && npm run build)
./gradlew bootJar
```

Commit the generated package-lock.json and use npm ci on repeat builds. The Dockerfile copies src, so rebuild the frontend before building or pushing an image. The UI shows the first 50 questions and the newly posted item in memory.

<details>
<summary>Add · Dockerfile</summary>

`Dockerfile`

```dockerfile
# Build stage
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY gradlew .
COPY gradle gradle
COPY build.gradle settings.gradle ./
COPY src src
RUN chmod +x gradlew && ./gradlew bootJar --no-daemon

# Runtime stage
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

</details>

<details>
<summary>Add · .dockerignore</summary>

`.dockerignore`

```text
.git
.gradle
build
ui/node_modules
.env
newrelic
*.log
```

</details>

```bash
docker compose --profile app up -d --build app
docker compose logs --tail=30 app
curl -fsS http://127.0.0.1:8080/actuator/health/readiness
```

After `UP`, open [the local client](http://127.0.0.1:8080/). Ask a question, open it and submit an answer.

<details>
<summary>Replay the full API with cURL · creates a new set of IDs</summary>

Use one Bash session. IDs are captured from responses. Keep the synthetic question for the failure drills.

### A. Create, open twice and search

```bash
API=http://127.0.0.1:8080/api
JSON='Content-Type: application/json'
Q=$(curl -fsS "$API/questions" -H "$JSON" \
  -d '{"title":"How does Redis caching work?","content":"Explain the cache miss path for a beginner.","tags":["redis","cache"]}' | jq -er .id)
echo "$Q"
curl -i "$API/questions/$Q"
curl -i "$API/questions/$Q"
curl -sS "$API/questions?size=2"
curl -sS "$API/questions/tag/redis"
curl -sS "$API/questions/search?query=Redis&page=0&size=10"
curl -sS "$API/questions/elasticsearch?query=redis"
```

POST returns 201. Each detail GET returns 200. The search and tag responses are arrays. Look for the captured ID. Example detail fields follow.

```json
{"id":"example-id","title":"How does Redis caching work?","content":"Explain the cache miss path for a beginner.","createdAt":"2026-12-13T10:00:00","tags":["redis","cache"]}
```

```bash
CURSOR=$(curl -fsS "$API/questions?size=2" | jq -er '.[-1].createdAt')
curl -G "$API/questions" --data-urlencode "cursor=$CURSOR" --data-urlencode "size=2"
docker compose exec -T redis redis-cli TTL "question:$Q"
docker compose exec -T mongo mongosh quora_db --quiet --eval \
  "db.questions.findOne({_id:ObjectId('$Q')},{views:1})"
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server kafka:9092 --describe --group view-count-consumer
```

Within a minute the TTL should be positive. Check views after the consumer catches up, typically 2 if only those GETs ran. A TTL of -2 means the key is absent. Use the actual generated hexadecimal ID for ObjectId. The count is stored in Mongo, not the detail JSON.

### B. Answer and edit

```bash
A=$(curl -fsS "$API/answers" -H "$JSON" \
  -d "$(jq -nc --arg q "$Q" '{questionId:$q,content:"Read Redis first, then load MongoDB on a miss."}')" | jq -er .id)
curl -i "$API/answers/$A"
curl -i -X PUT "$API/answers/$A" -H "$JSON" \
  -d "$(jq -nc --arg q "$Q" '{questionId:$q,content:"Read Redis, then cache the MongoDB result for 60 seconds."}')"
curl -sS "$API/answers/question/$Q/latest"
curl -sS "$API/answers/question/$Q/oldest"
curl -sS "$API/answers/question/$Q/count"
curl -sS "$API/answers/question/$Q"
curl -sS "$API/answers"
```

Expect 201, then 200 and count 1 on a fresh question. An attempted move to another question ID returns 409. GET /answers is unbounded, so keep the lab dataset small.

### C. Comment, reply and vote

```bash
C=$(curl -fsS "$API/comments" -H "$JSON" \
  -d "$(jq -nc --arg a "$A" '{answerId:$a,content:"What happens after expiry?"}')" | jq -er .id)
curl -i "$API/comments" -H "$JSON" \
  -d "$(jq -nc --arg a "$A" --arg c "$C" '{answerId:$a,parentId:$c,content:"The next read loads MongoDB again."}')"
curl -sS "$API/comments/$A"
curl -i "$API/likes" -H "$JSON" \
  -d "$(jq -nc --arg a "$A" '{targetType:"ANSWER",targetId:$a,isLike:true}')"
curl -i "$API/likes/ANSWER/$A?positive=true"
```

Expect two comments linked by parentId, one 201 vote and count 1. Repeat with positive=false for the negative count. Two identical vote POSTs count twice.

### D. Failure checks

```bash
curl -i "$API/questions" -H "$JSON" -d '{"title":"short","content":"too short"}'
curl -i "$API/questions?cursor=invalid"
curl -i "$API/questions/does-not-exist"
curl -i -X DELETE "$API/questions/$Q"
```

Expect 400, 400, 404 and 409 in order. The delete is rejected because the question has an answer. Avoid deleting the sample answer with comments until you implement a cleanup policy.

</details>

- [ ] **Pass** · The new answer appears when you reopen the question.

**If stuck** · A missing app.js usually means the UI build ran after Docker built the image. Rebuild in order.

**Try from memory** · Find the browser request that triggers a view event.

[Map](#map) · [Next · Prove the behavior](#p9)

---

<a id="p9"></a>

## 09 · Prove the behavior

**Check three boundaries.** Use a disposable local stack.

```text
Unit          StepVerifier -> real service -> mocks
Integration   WebTestClient -> Spring on random port -> real stores
E2E           Python -> existing HTTP server -> Kafka -> Mongo
                                          +--> Redis and search
```

**1 · Unit** · Mock the collaborators and verify the reactive result.

<details>
<summary>Add · QuestionServiceTest.java · new</summary>

`src/test/java/com/example/demo/services/QuestionServiceTest.java`

```text
         +------------------------------------------+
         |           QuestionServiceTest            |
         +------------------------------------------+
         | ~ QuestionRepository questions           |
         | ~ KafkaEventProducer producer            |
         | ~ IQuestionIndexService index            |
         | ~ QuestionDocumentRepository documents   |
         | ~ QuestionCache cache                    |
         | ~ AnswerRepository answers               |
         | ~ QuestionService service                |
         +------------------------------------------+
         | ~ cacheHitStillPublishesOneView() : void |
         | ~ missingQuestionDoesNotPublish() : void |
         +------------------------------------------+
                               |
               +---------------+-----------------+
               |                                 |
             tests                           verifies
               v                                 v
+----------------------------+      +------------------------+
|      QuestionService       |      |      StepVerifier      |
+----------------------------+      +------------------------+
| - QuestionCache cache      |      | + create(...)          |
| - AnswerRepository answers |      +------------------------+
+----------------------------+
| + createQuestion(...)      |
+----------------------------+
```

Arrange the cached DTO, subscribe with StepVerifier and verify exactly one producer invocation. A missing question must not publish.

```java
package com.example.demo.services;

import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.producers.KafkaEventProducer;
import com.example.demo.repositories.*;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import reactor.core.publisher.Mono;
import reactor.test.StepVerifier;
import static org.mockito.Mockito.*;
import static org.mockito.ArgumentMatchers.any;

@ExtendWith(MockitoExtension.class)
class QuestionServiceTest {
    @Mock QuestionRepository questions;
    @Mock KafkaEventProducer producer;
    @Mock IQuestionIndexService index;
    @Mock QuestionDocumentRepository documents;
    @Mock QuestionCache cache;
    @Mock AnswerRepository answers;
    @InjectMocks QuestionService service;

    @Test
    void cacheHitStillPublishesOneView() {
        var dto = QuestionResponseDTO.builder().id("q1").title("Reactive Mongo").build();
        when(cache.read("q1")).thenReturn(Mono.just(dto));
        when(producer.publishViewCountEvent(any(ViewCountEvent.class))).thenReturn(Mono.empty());

        StepVerifier.create(service.getQuestionById("q1")).expectNext(dto).verifyComplete();
        verifyNoInteractions(questions);
        verify(producer).publishViewCountEvent(any(ViewCountEvent.class));
    }

    @Test
    void missingQuestionDoesNotPublish() {
        when(cache.read("missing")).thenReturn(Mono.empty());
        when(questions.findById("missing")).thenReturn(Mono.empty());

        StepVerifier.create(service.getQuestionById("missing"))
                .expectErrorMatches(e -> e instanceof org.springframework.web.server.ResponseStatusException ex
                        && ex.getStatusCode().value() == 404)
                .verify();
        verifyNoInteractions(producer);
    }
}
```

</details>

```bash
./gradlew test --tests '*QuestionServiceTest'
```

**2 · Integration** · Start real Spring on a random port. Stop the app container to avoid competing Kafka listeners.

<details>
<summary>Add · QuoraAppApplicationTests.java · course</summary>

`src/test/java/com/example/demo/QuoraAppApplicationTests.java`

```text
+--------------------------+
| QuoraAppApplicationTests |
+--------------------------+
| ~ contextLoads() : void  |
+--------------------------+
             |
           boots
             |
             v
 +------------------------+
 |  QuoraAppApplication   |
 +------------------------+
 | + main(String[] args)  |
 +------------------------+
```

The pasted context test checks wiring only. It does not assert an HTTP result.

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class QuoraAppApplicationTests {

	@Test
	void contextLoads() {
	}

}
```

</details>

<details>
<summary>Add · QuestionIntegrationTest.java · new</summary>

`src/test/java/com/example/demo/integration/QuestionIntegrationTest.java`

```text
+----------------------------------------------------------+
|                 QuestionIntegrationTest                  |
+----------------------------------------------------------+
| ~ WebTestClient http                                     |
| ~ QuestionRepository mongo                               |
| ~ QuestionDocumentRepository index                       |
+----------------------------------------------------------+
| ~ postWritesBothStoresAndRejectsAnInvalidTitle() : void  |
+----------------------------------------------------------+
                              |
             +----------------+----------------+
             |                                 |
           calls                            queries
             v                                 v
+------------------------+        +------------------------+
|     WebTestClient      |        |   QuestionRepository   |
+------------------------+        +------------------------+
| + post()               |        | + findByTags(...)      |
+------------------------+        +------------------------+
```

Check 400 before a successful 201. Compare the stored Mongo title and Elasticsearch document by ID. The blocking call here runs in the JUnit thread.

```java
package com.example.demo.integration;

import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.repositories.QuestionDocumentRepository;
import java.time.Duration;
import java.util.Map;
import java.util.UUID;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.web.reactive.server.WebTestClient;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class QuestionIntegrationTest {
    @Autowired WebTestClient http;
    @Autowired QuestionRepository mongo;
    @Autowired QuestionDocumentRepository index;

    @Test
    void postWritesBothStoresAndRejectsAnInvalidTitle() {
        String title = "Integration " + UUID.randomUUID();
        var client = http.mutate().responseTimeout(Duration.ofSeconds(30)).build();
        client.post().uri("/api/questions")
                .bodyValue(Map.of("title", "x", "content", "long enough content"))
                .exchange().expectStatus().isBadRequest();

        var body = client.post().uri("/api/questions")
                .bodyValue(Map.of("title", title, "content", "Testing both databases"))
                .exchange().expectStatus().isCreated()
                .expectBody(QuestionResponseDTO.class).returnResult().getResponseBody();
        assertNotNull(body);
        String id = body.getId();
        try {
            var stored = mongo.findById(id).block(Duration.ofSeconds(5));
            assertNotNull(stored);
            assertEquals(title, stored.getTitle());
            assertEquals(title, index.findById(id).orElseThrow().getTitle());
        } finally {
            client.delete().uri("/api/questions/{id}", id).exchange().expectStatus().isNoContent();
        }
    }
}
```

</details>

Run in this order. The test report is build/reports/tests/test/index.html.

```bash
docker compose --profile app stop app
docker compose up -d --wait
./gradlew test --tests '*QuoraAppApplicationTests' --tests '*QuestionIntegrationTest' --rerun-tasks
docker compose --profile app up -d --build app
```

**3 · E2E** · Wait for readiness. Python 3 checks the live app and polls the stores. Keep assertions enabled.

<details>
<summary>Add · scripts/e2e.py</summary>

`scripts/e2e.py`

```python
import json, subprocess, time, uuid
from urllib.request import Request, urlopen
from urllib.error import HTTPError

base = "http://127.0.0.1:8080/api"

def call(method, path, body=None, expected=200):
    payload = None if body is None else json.dumps(body).encode()
    req = Request(base + path, method=method, data=payload,
                  headers={"Content-Type": "application/json"})
    try:
        with urlopen(req, timeout=35) as res:
            status, data = res.status, res.read()
    except HTTPError as ex:
        status, data = ex.code, ex.read()
    assert status == expected, (method, path, status, data[:400])
    return json.loads(data) if data else None

def docker(*args):
    return subprocess.check_output(["docker", "compose", "exec", "-T", *args],
                                   text=True, timeout=12).strip()

def eventually(check):
    deadline = time.monotonic() + 45
    while time.monotonic() < deadline:
        if check():
            return
        time.sleep(0.5)
    raise AssertionError("Timed out waiting for a side effect")

term = "cache" + uuid.uuid4().hex[:12]
q = call("POST", "/questions", {"title":term, "content":"Explain redis caching",
                                "tags":["redis"]}, 201)["id"]
path = "/questions/" + q
for _ in range(2):
    assert call("GET", path)["title"] == term
assert int(docker("redis", "redis-cli", "TTL", "question:" + q)) > 0
query = "db.questions.findOne({_id:ObjectId('" + q + "')}).views"
eventually(lambda: int(docker("mongo","mongosh","quora_db","--quiet","--eval",query)) >= 2)
eventually(lambda: any(doc["id"] == q for doc in call("GET", "/questions/elasticsearch?query=" + term)))
a = call("POST", "/answers", {"questionId":q,"content":"Use a short cache TTL."}, 201)["id"]
assert call("GET", "/answers/question/" + q + "/count") == 1
call("DELETE", path, expected=409)
call("DELETE", "/answers/" + a, expected=204)
call("GET", "/answers/" + a, expected=404)
call("DELETE", path, expected=204)
call("GET", path, expected=404)
print("PASS", term)
```

</details>

```bash
python3 scripts/e2e.py
```

- [ ] **Pass** · Gradle succeeds and the script prints `PASS` with a unique term.

**If stuck** · Inspect `build/reports/tests/test/index.html`. If only E2E fails, verify the container is ready.

**Try from memory** · Break the cache write. Which test detects the missing key?

[Map](#map) · [Next · Deploy to AKS](#p10)

---

<a id="p10"></a>

## 10 · Deploy to AKS

**Optional cloud lab** · Use Azure CLI and kubectl. These commands create paid resources and publish an image. Stay local by jumping to [12](#p12).

```text
Docker build --> ACR / quora-app:version
                           |
                   AKS kubelet pulls
                           v
port-forward --> ClusterIP Service --> Deployment --> 2 to 6 pods
                                            ^               |
                                            |               v
                                            +--- HPA <-- CPU metrics
Each pod --> mongodb-service, redis-service, kafka-service,
             elasticsearch-service
```

Use a separate cloud shell with access to the project and Docker. Check the subscription, registry and Kubernetes context before each change. Keep local IDs separate.

<details>
<summary>Prepare ACR and AKS</summary>

Cloud resources incur charges. Use an isolated, approved lab subscription. Use a fresh resource group for this exercise. Commands assume Linux amd64 nodes, a running Docker engine and permissions for the registry, cluster and role assignments. Use an existing cluster if available. The course uses an external load balancer. This version uses a private ClusterIP and port forwarding. The single-node backing services are unauthenticated lab examples and must not be exposed publicly.

```bash
az login
az account show --query '{name:name,id:id}' -o table
RG=quora006-lab
REGION=westeurope
AKS=quora006-aks
ACR=quora006$(date +%s)
TAG=v$(date +%Y%m%d%H%M%S)
az group create -n "$RG" -l "$REGION"
az acr create -g "$RG" -n "$ACR" --sku Basic --role-assignment-mode rbac
az acr login --name "$ACR"
LOGIN=$(az acr show -n "$ACR" --query loginServer -o tsv)
IMAGE="$LOGIN/quora-app:$TAG"
docker buildx build --platform linux/amd64 -t "$IMAGE" --push .
az acr repository show-tags -n "$ACR" --repository quora-app -o table
```

These commands publish your Docker image. Build the React bundle first and verify .dockerignore. The image includes built frontend assets and application code. Keep secrets outside the build context.

```bash
# New lab cluster only. Skip creation when using an existing cluster.
az aks create -g "$RG" -n "$AKS" --node-count 2 --node-vm-size Standard_D4s_v5 --generate-ssh-keys
ACR_ID=$(az acr show -n "$ACR" --query id -o tsv)
az aks update -g "$RG" -n "$AKS" --attach-acr "$ACR_ID"
az aks get-credentials -g "$RG" -n "$AKS"
kubectl config current-context
kubectl get nodes
kubectl get storageclass
kubectl top nodes
```

Check the context before applying anything. Allow role assignment propagation. For an existing ABAC registry skip attach-acr. Grant the AKS kubelet identity Container Registry Repository Reader on the appropriate registry or repository through your Azure administrator. Never place registry admin passwords inside YAML.

</details>

<details>
<summary>Create the namespace and dependencies</summary>

The pasted 01 to 04 steps teach individual pods, Services, ReplicaSets and Deployments using a sample image. Keep them separate from this deployment. A Deployment owns ReplicaSets and a ReplicaSet owns pods. The application uses 00 and 05 through 09 only.

**`k8s/00-namespace/namespace.yaml`**

Isolate the lab under quora.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: quora 
  labels:
    app.kubernetes.io/part-of: quora-platform
```

</details>

**`k8s/05-redis/redis.yaml`**

One disposable Redis pod.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: quora
  labels:
    app: redis
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 200m
              memory: 128Mi
          readinessProbe:
            exec:
              command:
                - redis-cli
                - ping
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            exec:
              command:
                - redis-cli
                - ping
            initialDelaySeconds: 15
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: redis-service
  namespace: quora
  labels:
    app: redis
spec:
  selector:
    app: redis
  ports:
    - name: redis
      port: 6379
      targetPort: 6379
```

</details>

**`k8s/07-mongo/mongo.yaml`**

The 5 Gi claim needs a default storage class. A Pending claim can indicate missing storage provisioning.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
  namespace: quora
  labels:
    app: mongodb
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
  namespace: quora
  labels:
    app: mongodb
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongodb
  template:
    metadata:
      labels:
        app: mongodb
    spec:
      containers:
        - name: mongodb
          image: mongo:7
          ports:
            - containerPort: 27017
          env:
            - name: MONGO_INITDB_DATABASE
              value: quora_db
          volumeMounts:
            - name: mongodb-data
              mountPath: /data/db
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          readinessProbe:
            exec:
              command:
                - mongosh
                - --eval
                - db.adminCommand('ping')
            initialDelaySeconds: 10
            periodSeconds: 10
          livenessProbe:
            exec:
              command:
                - mongosh
                - --eval
                - db.adminCommand('ping')
            initialDelaySeconds: 30
            periodSeconds: 20
      volumes:
        - name: mongodb-data
          persistentVolumeClaim:
            claimName: mongodb-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb-service
  namespace: quora
  labels:
    app: mongodb
spec:
  selector:
    app: mongodb
  ports:
    - name: mongo
      port: 27017
      targetPort: 27017
```

</details>

**`k8s/06-kafka/kafka.yaml`**

Use the same Apache Kafka image as Compose and advertise the cluster DNS name. This replaces the legacy course image.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kafka
  namespace: quora
  labels:
    app: kafka
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kafka
  template:
    metadata:
      labels:
        app: kafka
    spec:
      containers:
      - name: kafka
        image: apache/kafka:3.9.1
        ports:
        - containerPort: 9092
        - containerPort: 9093
        env:
        - name: KAFKA_NODE_ID
          value: '1'
        - name: KAFKA_PROCESS_ROLES
          value: broker,controller
        - name: KAFKA_LISTENERS
          value: INTERNAL://:9092,CONTROLLER://:9093
        - name: KAFKA_ADVERTISED_LISTENERS
          value: INTERNAL://kafka-service:9092
        - name: KAFKA_CONTROLLER_LISTENER_NAMES
          value: CONTROLLER
        - name: KAFKA_LISTENER_SECURITY_PROTOCOL_MAP
          value: CONTROLLER:PLAINTEXT,INTERNAL:PLAINTEXT
        - name: KAFKA_INTER_BROKER_LISTENER_NAME
          value: INTERNAL
        - name: KAFKA_CONTROLLER_QUORUM_VOTERS
          value: 1@localhost:9093
        - name: KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR
          value: '1'
        - name: KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR
          value: '1'
        - name: KAFKA_TRANSACTION_STATE_LOG_MIN_ISR
          value: '1'
        - name: KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS
          value: '0'
        - name: KAFKA_NUM_PARTITIONS
          value: '6'
        - name: CLUSTER_ID
          value: MkU3OEVBNTcwNTJENDM2Qk
        resources:
          requests:
            cpu: 250m
            memory: 768Mi
          limits:
            cpu: '1'
            memory: 1536Mi
        readinessProbe:
          tcpSocket:
            port: 9092
          initialDelaySeconds: 30
          periodSeconds: 10
        livenessProbe:
          tcpSocket:
            port: 9092
          initialDelaySeconds: 60
          periodSeconds: 20
      enableServiceLinks: false
  strategy:
    type: Recreate
---
apiVersion: v1
kind: Service
metadata:
  name: kafka-service
  namespace: quora
  labels:
    app: kafka
spec:
  selector:
    app: kafka
  ports:
  - name: kafka
    port: 9092
    targetPort: 9092
```

</details>

<details>
<summary>Course manifest · comparison only</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kafka
  namespace: quora
  labels:
    app: kafka
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kafka
  template:
    metadata:
      labels:
        app: kafka
    spec:
      containers:
        - name: kafka
          # bitnami/kafka was removed from Docker Hub; use bitnamilegacy or apache/kafka
          image: bitnamilegacy/kafka:3.7.1
          ports:
            - containerPort: 9092
          env:
            - name: KAFKA_CFG_NODE_ID
              value: "0"
            - name: KAFKA_CFG_PROCESS_ROLES
              value: controller,broker
            - name: KAFKA_CFG_CONTROLLER_QUORUM_VOTERS
              value: 0@127.0.0.1:9093
            - name: KAFKA_CFG_LISTENERS
              value: PLAINTEXT://:9092,CONTROLLER://:9093
            - name: KAFKA_CFG_ADVERTISED_LISTENERS
              value: PLAINTEXT://kafka-service:9092
            - name: KAFKA_CFG_LISTENER_SECURITY_PROTOCOL_MAP
              value: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
            - name: KAFKA_CFG_CONTROLLER_LISTENER_NAMES
              value: CONTROLLER
            - name: KAFKA_CFG_INTER_BROKER_LISTENER_NAME
              value: PLAINTEXT
            - name: KAFKA_CFG_AUTO_CREATE_TOPICS_ENABLE
              value: "true"
            - name: ALLOW_PLAINTEXT_LISTENER
              value: "yes"
          resources:
            requests:
              cpu: 200m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          readinessProbe:
            tcpSocket:
              port: 9092
            initialDelaySeconds: 30
            periodSeconds: 10
          livenessProbe:
            tcpSocket:
              port: 9092
            initialDelaySeconds: 60
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: kafka-service
  namespace: quora
  labels:
    app: kafka
spec:
  selector:
    app: kafka
  ports:
    - name: kafka
      port: 9092
      targetPort: 9092
```

</details>

**`k8s/08-elasticsearch/elasticsearch.yaml`**

One unsecured node. For bootstrap failures inspect logs and confirm host virtual memory settings with your platform administrator.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
  namespace: quora
  labels:
    app: elasticsearch
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
        - name: elasticsearch
          image: docker.elastic.co/elasticsearch/elasticsearch:8.18.3
          ports:
            - containerPort: 9200
          env:
            - name: discovery.type
              value: single-node
            - name: xpack.security.enabled
              value: "false"
            - name: ES_JAVA_OPTS
              value: "-Xms512m -Xmx512m"
          resources:
            requests:
              cpu: 200m
              memory: 768Mi
            limits:
              cpu: "1"
              memory: 1536Mi
          readinessProbe:
            httpGet:
              path: /_cluster/health
              port: 9200
            initialDelaySeconds: 30
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /_cluster/health
              port: 9200
            initialDelaySeconds: 60
            periodSeconds: 20
---
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch-service
  namespace: quora
  labels:
    app: elasticsearch
spec:
  selector:
    app: elasticsearch
  ports:
    - name: http
      port: 9200
      targetPort: 9200
```

</details>

```bash
kubectl apply -f k8s/00-namespace/namespace.yaml
kubectl apply -f k8s/05-redis/redis.yaml
kubectl apply -f k8s/06-kafka/kafka.yaml
kubectl apply -f k8s/07-mongo/mongo.yaml
kubectl apply -f k8s/08-elasticsearch/elasticsearch.yaml
kubectl -n quora get pods,svc,pvc
for name in redis kafka mongodb elasticsearch; do
  kubectl -n quora rollout status deployment/"$name" --timeout=6m || break
done
kubectl -n quora exec -i deployment/mongodb -- mongosh --quiet < db/V001_indexes.js
```

Wait for all four rollouts. MongoDB has a persistent volume. Redis, Kafka and Elasticsearch in the course lab can lose state when pods are replaced. Rebuild the search projection from MongoDB after index loss.

</details>

<details>
<summary>Deploy the application and autoscaler</summary>

**`k8s/09-app/app.yaml`**

Keep the placeholder until the shell substitution step. Configure Redis explicitly. Startup checks liveness so a downstream outage does not trigger a restart loop.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: quora-app-config
  namespace: quora
  labels:
    app: quora-app
data:
  MONGODB_HOST: mongodb-service
  MONGODB_PORT: '27017'
  MONGODB_DATABASE: quora_db
  ELASTICSEARCH_URIS: http://elasticsearch-service:9200
  KAFKA_BOOTSTRAP_SERVERS: kafka-service:9092
  KAFKA_CONSUMER_GROUP_ID: view-count-consumer
  SERVER_PORT: '8080'
  REDIS_HOST: redis-service
  REDIS_PORT: '6379'
  JAVA_TOOL_OPTIONS: -Duser.timezone=UTC
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: quora-app
  namespace: quora
  labels:
    app: quora-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: quora-app
  template:
    metadata:
      labels:
        app: quora-app
    spec:
      containers:
      - name: quora-app
        image: IMAGE_PLACEHOLDER
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080
        envFrom:
        - configMapRef:
            name: quora-app-config
        resources:
          requests:
            cpu: 250m
            memory: 512Mi
          limits:
            cpu: '1'
            memory: 1Gi
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          initialDelaySeconds: 45
          periodSeconds: 10
          failureThreshold: 6
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 20
        startupProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          initialDelaySeconds: 20
          periodSeconds: 10
          failureThreshold: 30
---
apiVersion: v1
kind: Service
metadata:
  name: quora-app-service
  namespace: quora
  labels:
    app: quora-app
spec:
  type: ClusterIP
  selector:
    app: quora-app
  ports:
  - name: http
    port: 80
    targetPort: 8080
```

</details>

<details>
<summary>Course manifest · comparison only</summary>

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: quora-app-config
  namespace: quora
  labels:
    app: quora-app
data:
  MONGODB_HOST: mongodb-service
  MONGODB_PORT: "27017"
  MONGODB_DATABASE: quora_db
  ELASTICSEARCH_URIS: http://elasticsearch-service:9200
  KAFKA_BOOTSTRAP_SERVERS: kafka-service:9092
  KAFKA_CONSUMER_GROUP_ID: view-count-consumer
  SERVER_PORT: "8080"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: quora-app
  namespace: quora
  labels:
    app: quora-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: quora-app
  template:
    metadata:
      labels:
        app: quora-app
    spec:
      containers:
        - name: quora-app
          # Replace with your Azure Container Registry image before deploying.
          image: demoquoraacr.azurecr.io/quora-app:v2
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 8080
          envFrom:
            - configMapRef:
                name: quora-app-config
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 45
            periodSeconds: 10
            failureThreshold: 6
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 20
          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 10
            failureThreshold: 30
---
apiVersion: v1
kind: Service
metadata:
  name: quora-app-service
  namespace: quora
  labels:
    app: quora-app
spec:
  type: LoadBalancer
  selector:
    app: quora-app
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

</details>

**`k8s/09-app/hpa.yaml`**

The course uses autoscaling/v2, 2 to 6 replicas, 40 percent average CPU utilization and 60-second stabilization windows.

<details>
<summary>Manifest to apply</summary>

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: quora-app-hpa
  namespace: quora
  labels:
    app: quora-app
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: quora-app
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 40
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 60
```

</details>

```bash
test -n "$IMAGE" && sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" k8s/09-app/app.yaml | kubectl apply -f -
kubectl -n quora rollout status deployment/quora-app --timeout=7m
kubectl apply -f k8s/09-app/hpa.yaml
kubectl -n quora get deployment,svc,hpa
kubectl -n quora logs deployment/quora-app --tail=40
kubectl -n quora port-forward svc/quora-app-service 8081:80
```

In a second terminal run `curl -fsS http://127.0.0.1:8081/actuator/health/readiness`. Repeat the API walkthrough with API set to http://127.0.0.1:8081/api. The local Docker inspection commands target Compose only. For cluster diagnostics use kubectl exec in the namespace.

</details>

- [ ] **Pass** · The cluster readiness endpoint on port 8081 returns UP.

**If stuck** · Inspect `kubectl -n quora get pods`. For image pull failures, check the tag and kubelet permissions.

**Try from memory** · Why does the browser need port forwarding here?

[Map](#map) · [Next · Scale and recover](#p11)

---

<a id="p11"></a>

## 11 · Scale and recover

**Observe scaling.** Record the real readings before and after the load. Stop the port forward first if you need your shell.

```text
2 pods x 80% CPU / 40% target = 4 desired
                       |
             limits and stabilization
                       v
                 actual replicas
```

At 250m CPU requested per app pod, 40 percent targets 100m average CPU per pod. With two pods at 80 percent utilization the simplified recommendation is ceil(2 × 80 / 40) = 4. Metrics, tolerance, stabilization and scheduler capacity affect the result. HPA does not scale the databases or Elastic cluster.

```bash
kubectl -n quora top pods
kubectl -n quora get hpa -w
```

In another terminal use this bounded load only in your own disposable namespace. The request targets the app’s static page, avoiding writes to MongoDB and Kafka. Use the Service inside the cluster because port forwarding selects one pod.

```bash
kubectl -n quora run hpa-demo --image=busybox:1.36 --restart=Never -- \
  sh -c 'for i in 1 2 3 4; do (end=$(($(date +%s)+150)); while [ "$(date +%s)" -lt "$end" ]; do wget -qO /dev/null http://quora-app-service/ || break; done) & done; wait'
kubectl -n quora describe hpa quora-app-hpa
kubectl -n quora get pods
```

After the run delete only the generator with `kubectl -n quora delete pod hpa-demo`. Watch scale-down after stabilization. If targets say unknown, check the metrics API and CPU requests. If CPU stays below target, the test did not demonstrate scale-out. Capture actual readings rather than assuming six replicas.

<details>
<summary>Optional · release a second version and practice rollback</summary>

Publish a new immutable image tag first. Set NEXT_IMAGE to its complete ACR reference.

```bash
kubectl -n quora set image deployment/quora-app quora-app="${NEXT_IMAGE:?set NEXT_IMAGE first}"
kubectl -n quora rollout status deployment/quora-app
kubectl -n quora rollout history deployment/quora-app
```

Only for a failed release with a previous revision, run the following separately.

```bash
kubectl -n quora rollout undo deployment/quora-app
```

Rollback changes the pod template. It does not restore lost data or revert the schema. Keep image versions compatible with both schemas.

</details>

**Cost check** · If you skip cloud monitoring, review `az resource list -g "$RG" -o table` now. Remove only your dedicated lab resources when finished. Stopping port forwarding leaves Azure billing active.

- [ ] **Pass** · Record CPU and replicas before, during and after load. Only mark scale-out proven if replicas increased.

**If stuck** · Unknown utilization points to missing metrics or requests.

**Try from memory** · How can the API scale while Mongo latency increases?

[Map](#map) · [Next · Measure performance](#p12)

---

<a id="p12"></a>

## 12 · Measure performance

**Back on local Compose** · Compare two reads of one question. The optional agent sends telemetry externally.

```text
HTTP -> WebFlux -> Redis or Mongo -> Kafka send
              |                         |
         APM latency               consumer lag
              |                         |
          New Relic               Mongo updates
              |
  SQL-free lab: measure search, cache and event delays separately
```

Use the local shell with `Q` from stage 02. If necessary, restore the stack with `docker compose --profile app up -d --build app` and use the cURL panel in stage 08.

<details>
<summary>Optional · connect the local JVM to New Relic and run NRQL</summary>

New Relic is optional. Attaching the agent sends telemetry to an external account. Use synthetic data, an approved ingest license key and no credentials in your image. Keep the four local services running. Stop the containerized API before starting the host JAR.

```bash
docker compose --profile app stop app
./gradlew bootJar copyAgent
```

**`newrelic/newrelic.yml`**

```yaml
common: &defaults
  app_name: Quora-Reactive-Lab
  agent_enabled: true
  log_level: info
  application_logging:
    forwarding:
      enabled: false
production:
  <<: *defaults
```

```bash
(
  read -rsp 'New Relic ingest license key: ' NEW_RELIC_LICENSE_KEY
  echo
  export NEW_RELIC_LICENSE_KEY
  export NEW_RELIC_APP_NAME=Quora-Reactive-Lab
  java -Duser.timezone=UTC -javaagent:build/nr/newrelic.jar \
    -Dnewrelic.config.file=newrelic/newrelic.yml \
    -Dnewrelic.environment=production -jar build/libs/quora.jar
)
```

In a second terminal generate traffic with `python3 scripts/e2e.py`. Verify the agent connection in its logs and look up Quora-Reactive-Lab in APM. Run this query after ingestion.

```sql
SELECT count(*), percentile(duration, 50, 95, 99), percentage(count(*), WHERE error IS true)
FROM Transaction WHERE appName = 'Quora-Reactive-Lab'
FACET name SINCE 30 minutes ago LIMIT 15
```

Transaction duration is in seconds. A handful of E2E calls only verifies data arrival. For a useful latency comparison, use equal workloads, a warm-up period and enough samples. Depending on instrumentation, message consumption may appear as separate transactions. Confirm Kafka lag using the CLI independently.

</details>

<details>
<summary>Optional · instrument AKS before cloud cleanup</summary>

Create a second Dockerfile named `Dockerfile.nr` by copying the stage 08 Dockerfile. In the builder stage add `RUN ./gradlew copyAgent --no-daemon` immediately after bootJar. In the final stage before USER add the following lines. Remove the `newrelic` directory exclusion from .dockerignore and allow only the key-free YAML from the local agent panel. Exclude all other files from that directory.

```text
newrelic/*
!newrelic/newrelic.yml
```

```dockerfile
COPY --from=builder /app/build/nr/newrelic.jar /app/newrelic.jar
COPY newrelic/newrelic.yml /app/newrelic.yml
ENV NEW_RELIC_LOG_FILE_NAME=STDOUT
```

Keep the original entrypoint. Supply the JVM options through the Deployment after publishing the instrumented image. This example creates a namespaced secret from stdin. Use a managed secrets provider for shared clusters.

```bash
NR_IMAGE="$LOGIN/quora-app:nr-$(date +%s)"
docker buildx build --platform linux/amd64 -f Dockerfile.nr -t "$NR_IMAGE" --push .
(
  read -rsp 'New Relic ingest license key: ' KEY
  echo
  printf '%s' "$KEY" | kubectl -n quora create secret generic quora-nr \
    --from-file=NEW_RELIC_LICENSE_KEY=/dev/stdin
)
kubectl -n quora set image deployment/quora-app quora-app="$NR_IMAGE"
kubectl -n quora rollout status deployment/quora-app
kubectl -n quora set env deployment/quora-app --from=secret/quora-nr
kubectl -n quora set env deployment/quora-app \
  NEW_RELIC_APP_NAME=Quora-Reactive-AKS \
  JAVA_TOOL_OPTIONS="-Duser.timezone=UTC -javaagent:/app/newrelic.jar -Dnewrelic.config.file=/app/newrelic.yml"
kubectl -n quora rollout status deployment/quora-app
```

Use Dockerfile.nr as the filename for the second build. The secret command assumes a new secret. Update the source manifest or an overlay to retain the changes on future applies. Change the NRQL appName to Quora-Reactive-AKS. Recheck CPU and memory requests after instrumentation.

</details>

Wait 61 seconds without reading Q. Run the metrics commands below before and after this pair.

```bash
for i in 1 2; do
  curl -fsS -o /dev/null -w 'HTTP %{http_code} in %{time_total}s\n' \
    "http://127.0.0.1:8080/api/questions/$Q"
done
```

```bash
curl -fsS http://127.0.0.1:8080/actuator/prometheus | grep 'http_server_requests_seconds' | head
docker compose exec -T redis redis-cli INFO stats | grep keyspace
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server kafka:9092 --describe --group view-count-consumer
```

| Experiment | Compare | Interpretation |
|---|---|---|
| Open an uncached ID, then repeat within 60 seconds | HTTP latency and Redis hit/miss deltas | Hits still wait for Kafka. Server-wide cache counters include other clients. |
| Search the same word in both stores | p95, number of matching documents and index freshness | Different search semantics can produce different counts |
| Create load in AKS | CPU requests, actual CPU, ready replicas and p95 | A saturated database may stay slow as the API scales |
| Inspect the asynchronous stage | Consumer group lag and Mongo views | HTTP 200 confirms publishing, not completion of the increment |

- [ ] **Pass** · See a miss followed by a hit and check that consumer lag settles. Two timings alone cannot establish p95.

**If stuck** · Check that only one API owns 8080 and that Q still exists locally.

**Try from memory** · What could make the second request slower despite a hit?

[Map](#map) · [Review](#extras)

---

<a id="extras"></a>

## Review and troubleshooting

<details>
<summary>Failure drills · diagnose, recover and harden</summary>

Run failure drills only in your own disposable Compose stack. Restore each component before the next drill. The predictions below are checks to perform, not measured outcomes.

| Failure | Reproduce and inspect | Recovery or improvement |
|---|---|---|
| Redis unavailable | Stop redis, open an existing question once. A cache timeout should fall back to Mongo. | Restart redis. Confirm the next request repopulates the key. Delete operations can still fail at eviction. |
| Kafka unavailable | Stop kafka, GET a known ID with a client timeout. The client can time out before the broker send finishes. | Restart kafka. Inspect send failures, delivery timeout and lag. Decide whether to decouple view analytics. |
| Search write fails | Stop elastic, POST a uniquely titled question, inspect Mongo and then restore search. | The document may already exist in Mongo. Reindex its ID before accepting repeated writes. |
| Replayed event | Deliver the same view payload twice in a test topic | Atomic increment prevents lost updates, not duplicates. Add eventId and store deduplication and increment atomically in a transaction on a Mongo replica set. |
| Two identical createdAt values | Insert two fixtures with one timestamp, use size 1 | Resume with a compound cursor and matching index, comparing timestamp and then ID |
| Delete races with answer creation | Send both operations concurrently against an isolated fixture | The current count check is not atomic. Serialize writes per question or use a conditional parent state plus transactions. Define comment and vote cleanup. |
| Failed image pull | Inspect pod events with kubectl describe | Check registry hostname, exact tag, platform, kubelet role and propagation |
| Pod starts but data disappears | Replace a lab broker or search pod | Use persistent, replicated backing stores and tested restore procedures before production |

**Redis drill in Bash**

```bash
# Q must be a live ID from the walkthrough
docker compose stop redis
curl -i --max-time 10 "http://127.0.0.1:8080/api/questions/$Q"
docker compose start redis
docker compose exec -T redis redis-cli ping
```

**Next implementation challenge** · Move indexing off the request path. Store the question and a pending-index marker in one Mongo document. A worker claims pending work with a lease, upserts Elasticsearch using the question ID, then clears the marker only if the stored version still matches. Include retries, a terminal failure state and an index rebuild command. Version overwrites and deletions as well as creates.

Before real exposure, add authenticated users, resource authorization, request limits, database authentication, TLS, restricted management endpoints, network policies, bounded query results, backups and recovery checks. A ClusterIP alone does not isolate a workload from other tenants.



</details>

**Stop the lab.** `docker compose --profile app down` preserves the named Mongo and search volumes. Stop port forwarding with Ctrl+C. Azure resources continue to incur charges. Review `az resource list -g "$RG" -o table` and remove only resources created specifically for this lab. Do not delete a shared cluster, registry or resource group.

<details>
<summary>Interview prompts and independent rebuild</summary>

| Question | Short answer |
|---|---|
| Why does WebFlux help? | A small set of event-loop threads can coordinate many pending I/O operations. Blocking those threads delays unrelated requests. |
| Why does delete need switchIfEmpty before flatMap? | A successful Mono of Void emits no value. Checking afterward confuses success with an absent record. |
| Why avoid subscribe inside the listener? | The listener could return before the write finishes and lose its failure signal. |
| Why does a cache hit publish an event? | A view measures a reader opening a question, regardless of which store supplies it. |
| Why partition by question ID? | Records for a key normally reach the same partition. A viral question can also create a hot partition. |
| Can ten replicas improve consumption with six partitions? | At most six consumers in one group can own partitions at once. Extra HTTP capacity can still help. |
| Is the view count exactly once? | No. A broker retry or redelivery can apply another increment. |
| Why retain both Mongo and search? | Mongo owns the document. Elasticsearch provides a rebuildable search projection. |
| When would you replace the TTL? | On mutable content, invalidate after writes and guard against old values repopulating the cache. |
| Why no Flyway SQL? | There are no SQL tables in this example. The Mongo index script records its own version. |
| What does HPA 40 percent mean? | Average CPU utilization relative to requested CPU for the target pods. |
| What does ACR do? | It stores and distributes images. AKS schedules the pods that run them. |

### Independent rebuild

- [ ] Draw Question, Answer, Comment and Like from memory.
- [ ] Implement create and read with Mongo alone, then add Redis and compare metrics.
- [ ] Trace one GET from HTTP through Kafka to the atomic update.
- [ ] Reproduce a failed index write and explain how to repair it.
- [ ] Pass the tests, build an immutable image and verify its rollout.
- [ ] Explain one real bottleneck using your own measurements.

</details>

<a id="course"></a>

## Course comparison

Use these panels only for comparison. Unchanged classes are already in the stages. Spring Boot 3.5.16 fills the missing plugin version in the supplied export.

| Supplied by the course | Added or adjusted here |
|---|---|
| WebFlux, reactive Mongo repositories, Kafka views, Elasticsearch repositories, answer CRUD | Missing Gradle files, controlled blocking boundaries, atomic counter, Redis cache |
| Tags and comments listed as tasks, Like DTOs and interface only | Tag query, answer threads, replies and anonymous reactions |
| Java 21 Dockerfile, K8s manifests, ACR notes, HPA | React demo served by Spring, Compose, automated checks, private service, rollout and monitoring |
| One context test | StepVerifier, real-store integration, external E2E and load exercise |

<details>
<summary>Original · QuestionAdapter.java</summary>

```java
package com.example.demo.adapter;

import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;

public class QuestionAdapter {
    
    public static QuestionResponseDTO toQuestionResponseDTO(Question question) {
        return QuestionResponseDTO.builder()
            .id(question.getId())
            .title(question.getTitle())
            .content(question.getContent())
            .createdAt(question.getCreatedAt())
            .build();
    }
}
```

</details>

<details>
<summary>Original · KafkaConfig.java</summary>

```java
package com.example.demo.config;

import java.util.HashMap;
import java.util.Map;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.DefaultKafkaConsumerFactory;
import org.springframework.kafka.core.ProducerFactory;
import org.springframework.kafka.support.serializer.JsonDeserializer;
import org.springframework.kafka.support.serializer.JsonSerializer;

@Configuration
@EnableKafka
public class KafkaConfig {


    @Value("${spring.kafka.bootstrap-servers:localhost:9092}")
    private String bootstrapServer;

    @Value("${spring.kafka.consumer.group-id:view-count-consumer}")
    private String groupId;

    public static final String TOPIC_NAME = "view-count-topic";
    

    @Bean
    public ProducerFactory<String, Object> producerFactory() { // producer factory is used to create a producer
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServer);
        configProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class);
        System.out.println("Producer factory created with config: " + configProps);
        return new DefaultKafkaProducerFactory<>(configProps);

    }

    @Bean
    public ConsumerFactory<String, Object> consumerFactory() {
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServer);
        configProps.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        configProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        configProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
        configProps.put(JsonDeserializer.TRUSTED_PACKAGES, "com.example.demo.events");

        return new DefaultKafkaConsumerFactory<>(configProps);
    }

    @Bean
    public KafkaTemplate<String, Object> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }


    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory() {
        ConcurrentKafkaListenerContainerFactory<String, Object> factory = new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(consumerFactory());
        factory.setConcurrency(3);
        return factory;
    }

}
```

</details>

<details>
<summary>Original · KafkaEventConsumer.java</summary>

```java
package com.example.demo.consumers;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

import com.example.demo.config.KafkaConfig;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.repositories.QuestionRepository;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class KafkaEventConsumer {
    
    private final QuestionRepository questionRepository;

    @KafkaListener(
        topics = KafkaConfig.TOPIC_NAME,
        groupId = "view-count-consumer",
        containerFactory = "kafkaListenerContainerFactory"
    )
    public void handleViewCountEvent(ViewCountEvent viewCountEvent) {
        questionRepository.findById(viewCountEvent.getTargetId())
        .flatMap(question -> {
            System.out.println("Incrementing view count for question: " + question.getId());
            Integer views = question.getViews();
            question.setViews(views == null ? 0 : views + 1);
            return questionRepository.save(question);
        })
        .subscribe(updatedQuestion -> {
            System.out.println("View count incremented for question: " + updatedQuestion.getId());
        }, error -> {
            System.out.println("Error incrementing view count for question: " + error.getMessage());
        });
    }
    
}

// interfcae ViewCountIncrStrategy 

// QuestionViewCountIncrementStrategy

// AnswerViewCountIncrementStrategy

// ViewCountStrategyFactory
```

</details>

<details>
<summary>Original · AnswerController.java</summary>

```java
package com.example.demo.controllers;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.demo.dto.AnswerRequestDTO;
import com.example.demo.dto.AnswerResponseDTO;
import com.example.demo.services.AnswerService;

import jakarta.validation.Valid;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@RestController
@RequestMapping("/api/answers")
public class AnswerController {

    @Autowired
    private AnswerService answerService;

    @PostMapping
    public Mono<ResponseEntity<AnswerResponseDTO>> createAnswer(@Valid @RequestBody AnswerRequestDTO answerRequestDTO) {
        return answerService.createAnswer(answerRequestDTO)
                .map(answer -> ResponseEntity.status(HttpStatus.CREATED).body(answer))
                .onErrorResume(error -> Mono.just(ResponseEntity.badRequest().build()));
    }

    @GetMapping("/{id}")
    public Mono<ResponseEntity<AnswerResponseDTO>> getAnswerById(@PathVariable String id) {
        return answerService.getAnswerById(id)
                .map(answer -> ResponseEntity.ok(answer))
                .onErrorResume(error -> Mono.just(ResponseEntity.notFound().build()));
    }

    @PutMapping("/{id}")
    public Mono<ResponseEntity<AnswerResponseDTO>> updateAnswer(@PathVariable String id, 
                                                               @Valid @RequestBody AnswerRequestDTO answerRequestDTO) {
        return answerService.updateAnswer(id, answerRequestDTO)
                .map(answer -> ResponseEntity.ok(answer))
                .onErrorResume(error -> Mono.just(ResponseEntity.notFound().build()));
    }

    @DeleteMapping("/{id}")
    public Mono<ResponseEntity<Void>> deleteAnswer(@PathVariable String id) {
        return answerService.deleteAnswer(id)
                .then(Mono.just(ResponseEntity.noContent().<Void>build()))
                .onErrorResume(error -> Mono.just(ResponseEntity.notFound().build()));
    }

    @GetMapping
    public Flux<AnswerResponseDTO> getAllAnswers() {
        return answerService.getAllAnswers();
    }

    @GetMapping("/question/{questionId}")
    public Flux<AnswerResponseDTO> getAnswersByQuestionId(@PathVariable String questionId) {
        return answerService.getAnswersByQuestionId(questionId);
    }

    @GetMapping("/question/{questionId}/count")
    public Mono<ResponseEntity<Long>> getAnswerCountByQuestionId(@PathVariable String questionId) {
        return answerService.getAnswerCountByQuestionId(questionId)
                .map(count -> ResponseEntity.ok(count))
                .onErrorResume(error -> Mono.just(ResponseEntity.badRequest().build()));
    }

    @GetMapping("/question/{questionId}/latest")
    public Flux<AnswerResponseDTO> getAnswersByQuestionIdLatestFirst(@PathVariable String questionId) {
        return answerService.getAnswersByQuestionIdOrderByCreatedAtDesc(questionId);
    }

    @GetMapping("/question/{questionId}/oldest")
    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOldestFirst(@PathVariable String questionId) {
        return answerService.getAnswersByQuestionIdOrderByCreatedAtAsc(questionId);
    }
}
```

</details>

<details>
<summary>Original · QuestionController.java</summary>

```java
package com.example.demo.controllers;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.QuestionElasticDocument;
import com.example.demo.services.IQuestionService;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;

import java.util.List;

import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestParam;



@RequiredArgsConstructor
@RestController
@RequestMapping("/api/questions")
public class QuestionController {

    private final IQuestionService questionService;
    
    @PostMapping()
    public Mono<QuestionResponseDTO> createQuestion(@RequestBody QuestionRequestDTO questionRequestDTO) {
        return questionService.createQuestion(questionRequestDTO)
        .doOnSuccess(response -> System.out.println("Question created successfully: " + response))
        .doOnError(error -> System.out.println("Error creating question: " + error));
    }
    
    @GetMapping("/{id}")
    public Mono<QuestionResponseDTO> getQuestionById(@PathVariable String id) {
        return questionService.getQuestionById(id)
        .doOnError(error -> System.out.println("Error fetching question: " + error))
        .doOnSuccess(response -> System.out.println("Question fetched successfully: " + response));
    }

    @GetMapping()
    public Flux<QuestionResponseDTO> getAllQuestions(
        @RequestParam(required = false) String cursor,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.getAllQuestions(cursor, size)
        .doOnError(error -> System.out.println("Error fetching questions: " + error))
        .doOnComplete(() -> System.out.println("Questions fetched successfully"));
    }

    @DeleteMapping("/{id}")
    public Mono<Void> deleteQuestionById(@PathVariable String id) {
        throw new UnsupportedOperationException("Not implemented");
    }

    @GetMapping("/search")
    public Flux<QuestionResponseDTO> searchQuestions(
        @RequestParam String query,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    ) {
        return questionService.searchQuestions(query, page, size);
    }
    
    @GetMapping("/tag/{tag}")
    public Flux<QuestionResponseDTO> getQuestionsByTag(@PathVariable String tag,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size
    ) {
        throw new UnsupportedOperationException("Not implemented");
    }


    @GetMapping("/elasticsearch")
    public List<QuestionElasticDocument> searchQuestionsByElasticsearch(@RequestParam String query) {
        return questionService.searchQuestionsByElasticsearch(query);
    }

    
    
    
}
```

</details>

<details>
<summary>Original · QuestionRequestDTO.java</summary>

```java
package com.example.demo.dto;

import jakarta.validation.constraints.*;
import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class QuestionRequestDTO {
    
    @NotBlank(message = "Title is required")
    @Size(min = 10, max = 100, message = "Title must be between 10 and 100 characters")
    private String title;

    @NotBlank(message = "Content is required")
    @Size(min = 10, max = 1000, message = "Content must be between 10 and 1000 characters")
    private String content;

}
```

</details>

<details>
<summary>Original · QuestionResponseDTO.java</summary>

```java
package com.example.demo.dto;

import java.time.LocalDateTime;

import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class QuestionResponseDTO {

    private String id;

    private String title;

    private String content;

    private LocalDateTime createdAt;    
}
```

</details>

<details>
<summary>Original · Question.java</summary>

```java
package com.example.demo.models;

import java.time.LocalDateTime;

import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.Id;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.mongodb.core.mapping.Document;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.*;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "questions")
public class Question {
    
    @Id
    private String id;

    @NotBlank(message = "Title is required")
    @Size(min = 10, max = 100, message = "Title must be between 10 and 100 characters")
    private String title;

    @NotBlank(message = "Content is required")
    @Size(min = 10, max = 1000, message = "Content must be between 10 and 1000 characters")
    private String content;

    private Integer views;
 
    @CreatedDate
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}


// Question has many tags, one tag can have many questions
```

</details>

<details>
<summary>Original · KafkaEventProducer.java</summary>

```java
package com.example.demo.producers;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

import com.example.demo.config.KafkaConfig;
import com.example.demo.events.ViewCountEvent;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class KafkaEventProducer {
    
    private final KafkaTemplate<String, Object> kafkaTemplate;

    public void publishViewCountEvent(ViewCountEvent viewCountEvent) {
        kafkaTemplate.send(KafkaConfig.TOPIC_NAME, viewCountEvent.getTargetId(), viewCountEvent)
        .whenComplete((result, err) -> {
            if(err != null) {
                System.out.println("Error publishing view count event: " + err.getMessage());
            }
        });
    }
}
```

</details>

<details>
<summary>Original · LikeRepository.java</summary>

```java
package com.example.demo.repositories;

import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import org.springframework.stereotype.Repository;

import com.example.demo.models.Like;

@Repository
public interface LikeRepository extends ReactiveMongoRepository<Like, String> {
    
}
```

</details>

<details>
<summary>Original · QuestionRepository.java</summary>

```java
package com.example.demo.repositories;

import org.springframework.data.domain.Pageable;
import org.springframework.data.mongodb.repository.Query;
import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import org.springframework.stereotype.Repository;

import com.example.demo.models.Question;

import reactor.core.publisher.Flux;

import java.time.LocalDateTime;


@Repository
public interface QuestionRepository extends ReactiveMongoRepository<Question, String> {

    @Query("{ '$or': [ { 'title': { $regex: ?0, $options: 'i'} }, { 'content' : { $regex: ?0, $options: 'i' } } ] }")
    Flux<Question> findByTitleOrContentContainingIgnoreCase(String searchTerm, Pageable pageable);

    Flux<Question> findByCreatedAtGreaterThanOrderByCreatedAtAsc(LocalDateTime cursor, Pageable pageable);

    Flux<Question> findTop10ByOrderByCreatedAtAsc();
}
```

</details>

<details>
<summary>Original · AnswerService.java</summary>

```java
package com.example.demo.services;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.example.demo.dto.AnswerRequestDTO;
import com.example.demo.dto.AnswerResponseDTO;
import com.example.demo.models.Answer;
import com.example.demo.repositories.AnswerRepository;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
public class AnswerService implements IAnswerService {

    @Autowired
    private AnswerRepository answerRepository;

    @Override
    public Mono<AnswerResponseDTO> createAnswer(AnswerRequestDTO answerRequestDTO) {
        Answer answer = Answer.builder()
                .content(answerRequestDTO.getContent())
                .questionId(answerRequestDTO.getQuestionId())
                .build();
        
        return answerRepository.save(answer)
                .map(this::mapToResponseDTO);
    }

    @Override
    public Mono<AnswerResponseDTO> getAnswerById(String id) {
        return answerRepository.findById(id)
                .map(this::mapToResponseDTO)
                .switchIfEmpty(Mono.error(new RuntimeException("Answer not found with id: " + id)));
    }

    public Mono<AnswerResponseDTO> updateAnswer(String id, AnswerRequestDTO answerRequestDTO) {
        return answerRepository.findById(id)
                .flatMap(existingAnswer -> {
                    existingAnswer.setContent(answerRequestDTO.getContent());
                    return answerRepository.save(existingAnswer);
                })
                .map(this::mapToResponseDTO)
                .switchIfEmpty(Mono.error(new RuntimeException("Answer not found with id: " + id)));
    }

    public Mono<Void> deleteAnswer(String id) {
        return answerRepository.findById(id)
                .flatMap(answer -> answerRepository.deleteById(id))
                .switchIfEmpty(Mono.error(new RuntimeException("Answer not found with id: " + id)));
    }

    public Flux<AnswerResponseDTO> getAllAnswers() {
        return answerRepository.findAll()
                .map(this::mapToResponseDTO);
    }

    public Flux<AnswerResponseDTO> getAnswersByQuestionId(String questionId) {
        return answerRepository.findByQuestionId(questionId)
                .map(this::mapToResponseDTO);
    }

    public Mono<Long> getAnswerCountByQuestionId(String questionId) {
        return answerRepository.countByQuestionId(questionId);
    }

    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOrderByCreatedAtDesc(String questionId) {
        return answerRepository.findByQuestionIdOrderByCreatedAtDesc(questionId)
                .map(this::mapToResponseDTO);
    }

    public Flux<AnswerResponseDTO> getAnswersByQuestionIdOrderByCreatedAtAsc(String questionId) {
        return answerRepository.findByQuestionIdOrderByCreatedAtAsc(questionId)
                .map(this::mapToResponseDTO);
    }

    private AnswerResponseDTO mapToResponseDTO(Answer answer) {
        return AnswerResponseDTO.builder()
                .id(answer.getId())
                .content(answer.getContent())
                .questionId(answer.getQuestionId())
                .createdAt(answer.getCreatedAt())
                .updatedAt(answer.getUpdatedAt())
                .build();
    }
}
```

</details>

<details>
<summary>Original · IQuestionService.java</summary>

```java
package com.example.demo.services;

import java.util.List;

import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

public interface IQuestionService {
    
    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO questionRequestDTO);

    public Flux<QuestionResponseDTO> searchQuestions(String searchTerm, int offset, int page);

    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size);

    public Mono<QuestionResponseDTO> getQuestionById(String id);

    public List<QuestionElasticDocument> searchQuestionsByElasticsearch(String query);
}
```

</details>

<details>
<summary>Original · QuestionService.java</summary>

```java
package com.example.demo.services;

import java.time.LocalDateTime;
import java.util.List;

import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;
import com.example.demo.producers.KafkaEventProducer;
import com.example.demo.repositories.QuestionDocumentRepository;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.utils.CursorUtils;

import lombok.RequiredArgsConstructor;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

@Service
@RequiredArgsConstructor
public class QuestionService implements IQuestionService {

    private final QuestionRepository questionRepository;

    private final KafkaEventProducer kafkaEventProducer;

    private final IQuestionIndexService questionIndexService;

    private final QuestionDocumentRepository questionDocumentRepository;
    
    @Override
    public Mono<QuestionResponseDTO> createQuestion(QuestionRequestDTO questionRequestDTO) {

        Question question = Question.builder()
            .title(questionRequestDTO.getTitle())
            .content(questionRequestDTO.getContent())
            .createdAt(LocalDateTime.now())
            .updatedAt(LocalDateTime.now())
            .build();

        return questionRepository.save(question)
        .map(savedQuestion -> {
            questionIndexService.createQuestionIndex(savedQuestion); // dumping the question to elasticsearch
            return QuestionAdapter.toQuestionResponseDTO(savedQuestion);
        })
        .doOnSuccess(response -> System.out.println("Question created successfully: " + response))
        .doOnError(error -> System.out.println("Error creating question: " + error));
    }

    @Override
    public Flux<QuestionResponseDTO> searchQuestions(String searchTerm, int offset, int page) {
        return questionRepository.findByTitleOrContentContainingIgnoreCase(searchTerm, PageRequest.of(offset, page))
        .map(QuestionAdapter::toQuestionResponseDTO)
        .doOnError(error -> System.out.println("Error searching questions: " + error))
        .doOnComplete(() -> System.out.println("Questions searched successfully"));
    }

    @Override
    public Flux<QuestionResponseDTO> getAllQuestions(String cursor, int size) {
        Pageable pageable = PageRequest.of(0, size);

        if(!CursorUtils.isValidCursor(cursor)) {
            return questionRepository.findTop10ByOrderByCreatedAtAsc()
            .take(size)
            .map(QuestionAdapter::toQuestionResponseDTO)
            .doOnError(error -> System.out.println("Error fetching questions: " + error))
            .doOnComplete(() -> System.out.println("Questions fetched successfully"));
        } else {
            LocalDateTime cursorTimeStamp = CursorUtils.parseCursor(cursor);
            return questionRepository.findByCreatedAtGreaterThanOrderByCreatedAtAsc(cursorTimeStamp, pageable)
            .map(QuestionAdapter::toQuestionResponseDTO)
            .doOnError(error -> System.out.println("Error fetching questions: " + error))
            .doOnComplete(() -> System.out.println("Questions fetched successfully"));
        }

    }

    @Override
    public Mono<QuestionResponseDTO> getQuestionById(String id) {
        return questionRepository.findById(id)
        .map(QuestionAdapter::toQuestionResponseDTO)
        .doOnError(error -> System.out.println("Error fetching question: " + error))
        .doOnSuccess(response -> {
            System.out.println("Question fetched successfully: " + response);
            ViewCountEvent viewCountEvent = new ViewCountEvent(id, "question", LocalDateTime.now());
            kafkaEventProducer.publishViewCountEvent(viewCountEvent);
        });
    }

    public List<QuestionElasticDocument> searchQuestionsByElasticsearch(String query) {
        return questionDocumentRepository.findByTitleContainingOrContentContaining(query, query);
    }
}
```

</details>

<details>
<summary>Course application.yml before Redis and metrics</summary>

```yaml
spring:
  application:
    name: QuoraApp
  data:
    mongodb:
      host: ${MONGODB_HOST:localhost}
      port: ${MONGODB_PORT:27017}
      database: ${MONGODB_DATABASE:quora_db}
      auto-index-creation: true
  elasticsearch:
    uris: ${ELASTICSEARCH_URIS:http://localhost:9200}
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:localhost:9092}
    consumer:
      group-id: ${KAFKA_CONSUMER_GROUP_ID:view-count-consumer}

server:
  port: ${SERVER_PORT:8080}

management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      probes:
        enabled: true
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
```

</details>

<details>
<summary>References and optional course Kubernetes examples</summary>

The original source is the supplied Quora export. The course README lists unfinished exercises. The code panels retain the original Java versions, while the implementation path includes the changes described above. The original Kubernetes teaching examples follow for isolated practice. They deploy a different sample container. They are unnecessary for the Quora rollout.

- [Spring Boot requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html)
- [Project Reactor and blocking calls](https://projectreactor.io/docs/core/release/reference/faq.html)
- [Spring Kafka asynchronous listener completion](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/async-returns.html)
- [AKS access to Azure Container Registry](https://learn.microsoft.com/en-us/azure/aks/cluster-container-registry-integration)
- [Kubernetes HPA behavior](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
- [New Relic Java configuration](https://docs.newrelic.com/docs/apm/agents/java-agent/configuration/java-agent-configuration-config-file/)

<details>
<summary>k8s/01-pods/pods.yaml · optional course example</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: samplepod
  labels:
    app: sampleapp
spec:
  containers:
  - name: samplecontainer
    image: paulbouwer/hello-kubernetes:1.10
    ports:
    - containerPort: 8080
```

</details>

<details>
<summary>k8s/02-services/service.yaml · optional course example</summary>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: sampleservice
spec:
  type: LoadBalancer
  selector:
    app: sampleapp
  ports:
    - port: 3001
      targetPort: 8080
```

</details>

<details>
<summary>k8s/03-replicaset/replicaset.yaml · optional course example</summary>

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: hello-rs
  labels:
    app: hello
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: hello-container
        image: paulbouwer/hello-kubernetes:1.10
        ports:
        - containerPort: 8080
```

</details>

<details>
<summary>k8s/04-deployments/deployment.yaml · optional course example</summary>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello-deployment
  labels:
    app: hello
spec:
  replicas: 3
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: hello-container
        image: paulbouwer/hello-kubernetes:1.10.1
        ports:
        - containerPort: 8080
```

</details>

</details>

[Return to the build map](#map)
