# 006 · Quora | Bottom-up build

| Phase | Steps |
|---|---|
| Design | [1 Project setup](#step-1-project-setup) · [2 Class relationships](#step-2-class-relationships) · [3 Use cases](#step-3-use-cases) |
| Data | [4 Documents](#step-4-documents) · [5 Repositories](#step-5-repositories) · [6 DTOs](#step-6-dtos) · [7 Adapter and cursor](#step-7-adapter-and-cursor) |
| Business logic | [8 Search indexing](#step-8-search-indexing) · [9 Kafka events](#step-9-kafka-events) · [10 Services](#step-10-services) · [11 Controllers](#step-11-controllers) |
| Run locally | [12 Docker dependencies](#step-12-docker-dependencies) · [13 Local API](#step-13-local-api) · [14 Docker image](#step-14-docker-image) |
| Deploy | [15 Kubernetes](#step-15-kubernetes) · [16 Scaling and ACR](#step-16-scaling-and-acr) |

## Step 1 Project setup

**Java 21 · Spring Boot 3.5.16 · Gradle 8.14.3 · WebFlux · Windows CMD**

Create an empty `quora-lab` project. Set IntelliJ and Gradle to Java 21. Enable Lombok annotation processing. Run commands at the project root.

### Project tree

`[4]` means create this file in step 4. [Jump to Gradle](#gradle).

```text
quora-lab/
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar  [1]
│       └── gradle-wrapper.properties  [1]
├── k8s/
│   ├── 00-namespace/
│   │   └── namespace.yaml  [15]
│   ├── 05-redis/
│   │   └── redis.yaml  [16]
│   ├── 06-kafka/
│   │   └── kafka.yaml  [15]
│   ├── 07-mongo/
│   │   └── mongo.yaml  [15]
│   ├── 08-elasticsearch/
│   │   └── elasticsearch.yaml  [15]
│   └── 09-app/
│       ├── app.yaml  [15]
│       └── hpa.yaml  [16]
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/demo/
│   │   │       ├── adapter/
│   │   │       │   └── QuestionAdapter.java  [7]
│   │   │       ├── config/
│   │   │       │   └── KafkaConfig.java  [9]
│   │   │       ├── consumers/
│   │   │       │   └── KafkaEventConsumer.java  [9]
│   │   │       ├── controllers/
│   │   │       │   ├── AnswerController.java  [11]
│   │   │       │   └── QuestionController.java  [11]
│   │   │       ├── dto/
│   │   │       │   ├── AnswerRequestDTO.java  [6]
│   │   │       │   ├── AnswerResponseDTO.java  [6]
│   │   │       │   ├── LikeRequestDTO.java  [6]
│   │   │       │   ├── LikeResponseDTO.java  [6]
│   │   │       │   ├── QuestionRequestDTO.java  [6]
│   │   │       │   └── QuestionResponseDTO.java  [6]
│   │   │       ├── events/
│   │   │       │   └── ViewCountEvent.java  [9]
│   │   │       ├── models/
│   │   │       │   ├── Answer.java  [4]
│   │   │       │   ├── Like.java  [4]
│   │   │       │   ├── Question.java  [4]
│   │   │       │   └── QuestionElasticDocument.java  [4]
│   │   │       ├── producers/
│   │   │       │   └── KafkaEventProducer.java  [9]
│   │   │       ├── repositories/
│   │   │       │   ├── AnswerRepository.java  [5]
│   │   │       │   ├── LikeRepository.java  [5]
│   │   │       │   ├── QuestionDocumentRepository.java  [5]
│   │   │       │   └── QuestionRepository.java  [5]
│   │   │       ├── services/
│   │   │       │   ├── AnswerService.java  [10]
│   │   │       │   ├── IAnswerService.java  [10]
│   │   │       │   ├── ILikeService.java  [10]
│   │   │       │   ├── IQuestionIndexService.java  [8]
│   │   │       │   ├── IQuestionService.java  [10]
│   │   │       │   ├── QuestionIndexService.java  [8]
│   │   │       │   └── QuestionService.java  [10]
│   │   │       ├── utils/
│   │   │       │   └── CursorUtils.java  [7]
│   │   │       └── QuoraAppApplication.java  [1]
│   │   └── resources/
│   │       └── application.yml  [1]
│   └── test/
│       └── java/
│           └── com/example/demo/
│               ├── AnswerServiceTest.java  [10]
│               ├── AnswerValidationTest.java  [6]
│               ├── DocumentLinkTest.java  [4]
│               ├── JavaRuntimeTest.java  [1]
│               ├── QuestionHttpTest.java  [11]
│               ├── QuestionIndexTest.java  [8]
│               ├── QuestionMappingTest.java  [7]
│               ├── QuestionReadTest.java  [10]
│               ├── QuoraAppApplicationTests.java  [12]
│               └── ViewConsumerTest.java  [9]
├── build.gradle  [1]
├── compose.yaml  [12]
├── Dockerfile  [14]
├── gradlew  [1]
├── gradlew.bat  [1]
└── settings.gradle  [1]
```

### Gradle

**`settings.gradle`**

```groovy
rootProject.name = 'quora-lab'
```

**`build.gradle`**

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
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
    implementation 'org.springframework.boot:spring-boot-starter-data-elasticsearch'
    implementation 'org.springframework.kafka:spring-kafka'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'io.projectreactor:reactor-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}
tasks.named('bootJar') { archiveFileName = 'quora.jar' }
tasks.named('test') { useJUnitPlatform() }
```

Generate the wrapper once if it is missing.

```bat
gradle wrapper --gradle-version 8.14.3
gradlew.bat --version
```

### 01 QuoraAppApplication

Start in `com.example.demo` so Spring scans the packages underneath it.

```text
+----------------------------+
|    QuoraAppApplication     |
+----------------------------+
| + main(String[] args)      |
+----------------------------+
   |
   +-- starts --> SpringApplication
```

**`src/main/java/com/example/demo/QuoraAppApplication.java`**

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

**`src/main/resources/application.yml`**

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

### 02 JavaRuntimeTest

**Added test** · Run before continuing.

```text
+----------------------------+
|      JavaRuntimeTest       |
+----------------------------+
| ~ usesJava21()             |
+----------------------------+
   |
   +-- checks --> Java 21 runtime
```

**`src/test/java/com/example/demo/JavaRuntimeTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;


class JavaRuntimeTest {
    @Test
    void usesJava21() {
        assertEquals(21, Runtime.version().feature());
    }
}
```

```bat
gradlew.bat test --tests "*JavaRuntimeTest" --rerun-tasks
```

- [ ] **Check** · One test passes. Use focused tests through step 11. Start the server in step 13.  
Next → [2 Class relationships](#step-2-class-relationships)

## Step 2 Class relationships

**1** = exactly one · **0..1** = zero or one · `0..*` = zero or many

Start with [Question](#03-question). At each step, the next diagram keeps all earlier domain relationships. Fields are abbreviated in older boxes.

### Complete model after all five additions

```text
+----------------------------+               +----------------------------+
|  QuestionElasticDocument   |               |       ViewCountEvent       |
+----------------------------+               +----------------------------+
| - String id                |               | - String targetId          |
| - String title             |               | - String targetType        |
| - String content           |               | - LocalDateTime timestamp  |
+----------------------------+               +----------------------------+
| + getId()                  |               | + getTargetId()            |
+----------------------------+               +----------------------------+
       | 0..1                                              | 0..*
       |                                                   |
       | same id                 targetId = Question.id    |
       |               +-----------------------------------+
       | 1             | 1
+----------------------------+               +----------------------------+
|          Question          | 1 ------ 0..* |           Answer           |
+----------------------------+               +----------------------------+
| - String id                |               | - String id                |
| - String title             |               | - String questionId        |
| - Integer views            |               | - String content           |
+----------------------------+               +----------------------------+
| + getId()                  |               | + getQuestionId()          |
+----------------------------+               +----------------------------+
              | 1                                          | 1
              |                                            |
              | QUESTION                                   | ANSWER
              |                                            |
              | 0..*                                       | 0..*
        +---------------------------------------------------------+
        |                Like  (choose ONE target)                |
        +---------------------------------------------------------+
        | - String id                                             |
        | - String targetType                                     |
        | - String targetId                                       |
        | - Boolean isLike                                        |
        +---------------------------------------------------------+
        | + getTargetType()                                       |
        | + getTargetId()                                         |
        +---------------------------------------------------------+
```

**Like** · Follow either QUESTION or ANSWER according to `targetType`. Each branch is conditional. The application stores the chosen ID in `targetId`.

### Build one example as you go

| Add | What changes for question Q1 |
|---|---|
| [03 Question](#03-question) | Q1 exists with zero answers |
| [04 Answer](#04-answer) | A1 and A2 both store `questionId = Q1` |
| [05 Like](#05-like) | L1 targets Q1. L2 targets A1. Q1 has one direct like |
| [06 Search copy](#06-questionelasticdocument) | Elasticsearch stores Q1 under the same ID after indexing |
| [25 View event](#25-viewcountevent) | Two reads can publish two events for Q1 |

These are sample IDs. Use the actual IDs returned by the API in step 13. Events describe activity over time. They are not embedded Mongo documents.

### How to read the next diagrams

Numbers such as `[08]` inside a class diagram point back to an earlier file. The tree uses step numbers. `uses` means a dependency. `implements` and `extends` describe Java type relationships. Use multiplicity to count related documents and events.

## Step 3 Use cases

**Mira asks how Kafka works. Alex finds the question, opens it and posts an answer.**

| Action | Entry point | Expected result |
|---|---|---|
| Ask | `POST /api/questions` | 200 and a question ID |
| Find | `GET /api/questions/search` | Mongo results |
| Search index | `GET /api/questions/elasticsearch` | Search results after refresh |
| Open | `GET /api/questions/{id}` | Question JSON and an asynchronous view event |
| Answer | `POST /api/answers` | 201 and an answer ID |
| Count | `GET /api/answers/question/{id}/count` | 1 for the first answer |
| Edit | `PUT /api/answers/{id}` | Updated text |

**Course boundaries** · Question deletion and tag lookup throw `UnsupportedOperationException`. Likes stop at the service interface. Comments have no endpoint. The supplied Java code does not use Redis. The optional Redis manifest is retained.

## Step 4 Documents

Start with Question. Each new class below adds a relationship to a class above it.

### 03 Question

**1 of 5 · Start with a question.** MongoDB stores Q1 in `questions`. It can exist with zero answers.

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
+----------------------------+
| + getId()                  |
| + getTitle()               |
+----------------------------+
```

Q1 · How does Kafka work?

**`src/main/java/com/example/demo/models/Question.java`**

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

### 04 Answer

**2 of 5 · Add answers.** One question can have zero or many answers. Each answer stores one `questionId`.

```text
+----------------------------+               +----------------------------+
|          Question          | 1 ------ 0..* |           Answer           |
+----------------------------+               +----------------------------+
| - String id                |               | - String id                |
| - String title             |               | - String questionId        |
| - String content           |               | - String content           |
| - Integer views            |               | - LocalDateTime createdAt  |
| - LocalDateTime createdAt  |               | - LocalDateTime updatedAt  |
| - LocalDateTime updatedAt  |               +----------------------------+
+----------------------------+               | + getQuestionId()          |
| + getId()                  |               | + getContent()             |
| + getTitle()               |               +----------------------------+
+----------------------------+
```

| Question.id | Answer.id | Answer.questionId |
|---|---|---|
| Q1 | A1 | Q1 |
| Q1 | A2 | Q1 |

**Read it backwards** · A2 belongs to Q1. The reference lives on `Answer`. MongoDB does not enforce that Q1 exists.

**`src/main/java/com/example/demo/models/Answer.java`**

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

### 05 Like

**3 of 5 · Add likes.** Keep the question–answer line. Both classes can receive likes. Each like takes just one of the two paths.

```text
+----------------------------+               +----------------------------+
|          Question          | 1 ------ 0..* |           Answer           |
+----------------------------+               +----------------------------+
| - String id                |               | - String id                |
| - String title             |               | - String questionId        |
| - Integer views            |               | - String content           |
+----------------------------+               +----------------------------+
| + getId()                  |               | + getQuestionId()          |
+----------------------------+               +----------------------------+
              | 1                                          | 1
              |                                            |
              | QUESTION                                   | ANSWER
              |                                            |
              | 0..*                                       | 0..*
        +---------------------------------------------------------+
        |                Like  (choose ONE target)                |
        +---------------------------------------------------------+
        | - String id                                             |
        | - String targetType                                     |
        | - String targetId                                       |
        | - Boolean isLike                                        |
        | - LocalDateTime createdAt                               |
        +---------------------------------------------------------+
        | + getTargetType()                                       |
        | + getTargetId()                                         |
        +---------------------------------------------------------+
```

| Like.id | targetType | targetId | Counts toward |
|---|---|---|---|
| L1 | QUESTION | Q1 | Question Q1 |
| L2 | ANSWER | A1 | Answer A1 |

Q1 has two answers and one direct like. L2 belongs to A1. Each like stores a single target ID.

**`src/main/java/com/example/demo/models/Like.java`**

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

### 06 QuestionElasticDocument

**4 of 5 · Add search.** The new box above Question holds an optional search copy. The links to Answer and Like stay the same.

```text
+----------------------------+
|  QuestionElasticDocument   |
+----------------------------+
| - String id                |
| - String title             |
| - String content           |
+----------------------------+
| + getId()                  |
+----------------------------+
              | 0..1
              | same id
              | 1
+----------------------------+               +----------------------------+
|          Question          | 1 ------ 0..* |           Answer           |
+----------------------------+               +----------------------------+
| - String id                |               | - String id                |
| - String title             |               | - String questionId        |
| - Integer views            |               | - String content           |
+----------------------------+               +----------------------------+
| + getId()                  |               | + getQuestionId()          |
+----------------------------+               +----------------------------+
              | 1                                          | 1
              |                                            |
              | QUESTION                                   | ANSWER
              |                                            |
              | 0..*                                       | 0..*
        +---------------------------------------------------------+
        |                Like  (choose ONE target)                |
        +---------------------------------------------------------+
        | - String id                                             |
        | - String targetType                                     |
        | - String targetId                                       |
        | - Boolean isLike                                        |
        +---------------------------------------------------------+
        | + getTargetType()                                       |
        | + getTargetId()                                         |
        +---------------------------------------------------------+
```

Q1 in MongoDB → Q1 in Elasticsearch. The copy may be absent until indexing succeeds.

**`src/main/java/com/example/demo/models/QuestionElasticDocument.java`**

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

### 07 DocumentLinkTest

**Added test** · Run before continuing.

```text
+------------------------------------+
|          DocumentLinkTest          |
+------------------------------------+
| ~ twoAnswersReferenceOneQuestion() |
+------------------------------------+
   |
   +-- creates --> [03] Question
   +-- links two instances of --> [04] Answer
```

**`src/test/java/com/example/demo/DocumentLinkTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.models.Answer;
import com.example.demo.models.Question;

class DocumentLinkTest {
    @Test
    void twoAnswersReferenceOneQuestion() {
        Question question = Question.builder().id("Q1").build();
        Answer first = Answer.builder().id("A1").questionId(question.getId()).build();
        Answer second = Answer.builder().id("A2").questionId(question.getId()).build();

        assertEquals("Q1", first.getQuestionId());
        assertEquals(first.getQuestionId(), second.getQuestionId());
        assertNotEquals(first.getId(), second.getId());
    }
}
```

```bat
gradlew.bat test --tests "*DocumentLinkTest" --rerun-tasks
```

- [ ] **Check** · Both answers refer to Q1. Their own IDs differ.  
Next → [5 Repositories](#step-5-repositories)

## Step 5 Repositories

### MongoDB repositories

`Mono<T>` emits zero or one value. `Flux<T>` can emit several.

### 08 QuestionRepository

Spring supplies `save` and `findById` through the parent interface. The course adds text search and two ways to fetch pages.

```text
+------------------------------------+
| QuestionRepository  <<interface>>  |
+------------------------------------+
| + save(question)                   |
| + findById(id)                     |
| + findTop10ByOrderByCreatedAtAsc() |
+------------------------------------+
   |
   +-- extends --> ReactiveMongoRepository
   +-- manages --> [03] Question
```

**`src/main/java/com/example/demo/repositories/QuestionRepository.java`**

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

### 09 AnswerRepository

The repository derives queries from method names. Find and count use the same question ID.

```text
+---------------------------------+
| AnswerRepository  <<interface>> |
+---------------------------------+
| + findByQuestionId(id)          |
| + countByQuestionId(id)         |
+---------------------------------+
   |
   +-- extends --> ReactiveMongoRepository
   +-- manages --> [04] Answer
   +-- filters by --> Question.id via answer.questionId
```

**`src/main/java/com/example/demo/repositories/AnswerRepository.java`**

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

### 10 LikeRepository

The repository currently inherits basic Mongo operations.

```text
+-------------------------------+
| LikeRepository  <<interface>> |
+-------------------------------+
| + save(like)                  |
| + findById(id)                |
+-------------------------------+
   |
   +-- extends --> ReactiveMongoRepository
   +-- manages --> [05] Like
```

**`src/main/java/com/example/demo/repositories/LikeRepository.java`**

```java
package com.example.demo.repositories;

import org.springframework.data.mongodb.repository.ReactiveMongoRepository;
import org.springframework.stereotype.Repository;

import com.example.demo.models.Like;

@Repository
public interface LikeRepository extends ReactiveMongoRepository<Like, String> {
    
}
```

### Elasticsearch repository

This one returns a blocking `List`. Trace the call in step 10.

### 11 QuestionDocumentRepository

This repository is synchronous. Its search returns a Java `List`.

```text
+-------------------------------------------------+
|    QuestionDocumentRepository  <<interface>>    |
+-------------------------------------------------+
| + findByTitleContainingOrContentContaining(...) |
+-------------------------------------------------+
   |
   +-- extends --> ElasticsearchRepository
   +-- manages --> [06] QuestionElasticDocument
```

**`src/main/java/com/example/demo/repositories/QuestionDocumentRepository.java`**

```java
package com.example.demo.repositories;

import java.util.List;

import org.springframework.data.elasticsearch.repository.ElasticsearchRepository;

import com.example.demo.models.QuestionElasticDocument;

public interface QuestionDocumentRepository extends ElasticsearchRepository<QuestionElasticDocument, String> {
    
    List<QuestionElasticDocument> findByTitleContainingOrContentContaining(String title, String content);
}
```

```bat
gradlew.bat classes
```

- [ ] **Check** · All four interfaces compile. Live queries are checked in step 13.  
Next → [6 DTOs](#step-6-dtos)

## Step 6 DTOs

### Question input and output

### 12 QuestionRequestDTO

The client sends a title and content. The service will copy them into `Question`. The arrow shows data flow, not inheritance.

```text
+----------------------------+
|     QuestionRequestDTO     |
+----------------------------+
| - String title             |
| - String content           |
+----------------------------+
| + getTitle()               |
| + getContent()             |
+----------------------------+
   |
   +-- supplies title and content for --> [03] Question
```

**`src/main/java/com/example/demo/dto/QuestionRequestDTO.java`**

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

### 13 QuestionResponseDTO

The response contains the generated ID and creation time. The internal view count stays in Mongo.

```text
+----------------------------+
|    QuestionResponseDTO     |
+----------------------------+
| - String id                |
| - String title             |
| - String content           |
| - LocalDateTime createdAt  |
+----------------------------+
| + getId()                  |
| + getCreatedAt()           |
+----------------------------+
   |
   +-- returns selected fields from --> [03] Question
```

**`src/main/java/com/example/demo/dto/QuestionResponseDTO.java`**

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

### Answer input and output

### 14 AnswerRequestDTO

The controller validates the text and requires a question ID. The service does not check whether that question exists.

```text
+----------------------------+
|      AnswerRequestDTO      |
+----------------------------+
| - String content           |
| - String questionId        |
+----------------------------+
| + getQuestionId()          |
| + getContent()             |
+----------------------------+
   |
   +-- supplies content for --> [04] Answer
   +-- questionId identifies --> [03] Question
```

**`src/main/java/com/example/demo/dto/AnswerRequestDTO.java`**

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

### 15 AnswerResponseDTO

The response carries the parent ID, so a client can group answers. The course does not enable reactive Mongo auditing, so answer dates can be null.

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
| + getId()                  |
| + getQuestionId()          |
+----------------------------+
   |
   +-- returns selected fields from --> [04] Answer
   +-- questionId identifies --> [03] Question
```

**`src/main/java/com/example/demo/dto/AnswerResponseDTO.java`**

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

### Like input and output

### 16 LikeRequestDTO

Carry the target and a Boolean vote. The class contains no user ID.

```text
+----------------------------+
|       LikeRequestDTO       |
+----------------------------+
| - String targetId          |
| - String targetType        |
| - Boolean isLike           |
+----------------------------+
| + getTargetType()          |
| + getTargetId()            |
+----------------------------+
   |
   +-- supplies vote fields for --> [05] Like
```

**`src/main/java/com/example/demo/dto/LikeRequestDTO.java`**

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

### 17 LikeResponseDTO

Return the stored vote ID and creation time alongside the target.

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
| + getId()                  |
| + getTargetId()            |
+----------------------------+
   |
   +-- returns selected fields from --> [05] Like
```

**`src/main/java/com/example/demo/dto/LikeResponseDTO.java`**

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

### 18 AnswerValidationTest

**Added test** · Run before continuing.

```text
+-------------------------------+
|      AnswerValidationTest     |
+-------------------------------+
| ~ requiresTextAndQuestionId() |
+-------------------------------+
   |
   +-- validates --> [14] AnswerRequestDTO
```

**`src/test/java/com/example/demo/AnswerValidationTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.dto.AnswerRequestDTO;
import jakarta.validation.Validation;

class AnswerValidationTest {
    @Test
    void requiresTextAndQuestionId() {
        try (var factory = Validation.buildDefaultValidatorFactory()) {
            var validator = factory.getValidator();
            var body = new AnswerRequestDTO();
            body.setContent("A producer sends a record.");
            assertFalse(validator.validate(body).isEmpty());
            body.setQuestionId("Q1");
            assertTrue(validator.validate(body).isEmpty());
        }
    }
}
```

```bat
gradlew.bat test --tests "*AnswerValidationTest" --rerun-tasks
```

- [ ] **Check** · The answer passes validation after a question ID is supplied.  
Next → [7 Adapter and cursor](#step-7-adapter-and-cursor)

## Step 7 Adapter and cursor

### 19 QuestionAdapter

This is where the conversion happens. Follow each builder call from the saved object to the response.

```text
+-----------------------------------+
|          QuestionAdapter          |
+-----------------------------------+
| + toQuestionResponseDTO(question) |
+-----------------------------------+
   |
   +-- reads --> [03] Question
   +-- builds --> [13] QuestionResponseDTO
```

**`src/main/java/com/example/demo/adapter/QuestionAdapter.java`**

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

### 20 CursorUtils

The next page starts after the last creation time. Parse the timestamp the same way it was sent.

```text
+----------------------------+
|        CursorUtils         |
+----------------------------+
| + isValidCursor(cursor)    |
| + parseCursor(cursor)      |
+----------------------------+
   |
   +-- parses --> LocalDateTime
   +-- cursor value comes from --> [13] QuestionResponseDTO
```

**`src/main/java/com/example/demo/utils/CursorUtils.java`**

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

### 21 QuestionMappingTest

**Added test** · Run before continuing.

```text
+------------------------------+
|     QuestionMappingTest      |
+------------------------------+
| ~ mapsTheTimeUsedForPaging() |
| ~ rejectsMalformedTime()     |
+------------------------------+
   |
   +-- checks mapping --> [19] QuestionAdapter
   +-- checks cursor --> [20] CursorUtils
```

**`src/test/java/com/example/demo/QuestionMappingTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.adapter.QuestionAdapter;
import com.example.demo.models.Question;
import com.example.demo.utils.CursorUtils;
import java.time.LocalDateTime;

class QuestionMappingTest {
    @Test
    void mapsTheTimeUsedForPaging() {
        var time = LocalDateTime.of(2026, 1, 1, 10, 30);
        var q = Question.builder().id("Q1").createdAt(time).build();
        var dto = QuestionAdapter.toQuestionResponseDTO(q);
        assertEquals("Q1", dto.getId());
        assertEquals(time, CursorUtils.parseCursor(dto.getCreatedAt().toString()));
    }

    @Test
    void rejectsMalformedTime() {
        assertFalse(CursorUtils.isValidCursor("bad"));
        assertThrows(IllegalArgumentException.class, () -> CursorUtils.parseCursor("bad"));
    }
}
```

```bat
gradlew.bat test --tests "*QuestionMappingTest" --rerun-tasks
```

- [ ] **Check** · Both tests pass. The service falls back to page one when the cursor is invalid.  
Next → [8 Search indexing](#step-8-search-indexing)

## Step 8 Search indexing

```text
Question --> QuestionIndexService --> QuestionElasticDocument
   Q1                                           Q1
```

### 22 IQuestionIndexService

The caller passes a Mongo question to this interface. The implementation decides how to index it.

```text
+--------------------------------------+
| IQuestionIndexService  <<interface>> |
+--------------------------------------+
| + createQuestionIndex(question)      |
+--------------------------------------+
   |
   +-- accepts --> [03] Question
```

**`src/main/java/com/example/demo/services/IQuestionIndexService.java`**

```java
package com.example.demo.services;

import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;

public interface IQuestionIndexService {
    

    void createQuestionIndex(Question question) ;
}
```

### 23 QuestionIndexService

Build the search document and call `save`. Copying the ID makes the two representations easy to compare.

```text
+---------------------------------------------------------+
|                   QuestionIndexService                  |
+---------------------------------------------------------+
| - QuestionDocumentRepository questionDocumentRepository |
+---------------------------------------------------------+
| + createQuestionIndex(question)                         |
+---------------------------------------------------------+
   |
   +-- implements --> [22] IQuestionIndexService
   +-- reads --> [03] Question
   +-- builds --> [06] QuestionElasticDocument
   +-- saves through --> [11] QuestionDocumentRepository
```

**`src/main/java/com/example/demo/services/QuestionIndexService.java`**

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

### 24 QuestionIndexTest

**Added test** · Run before continuing.

```text
+------------------------------+
|      QuestionIndexTest       |
+------------------------------+
| ~ keepsMongoIdWhenIndexing() |
+------------------------------+
   |
   +-- tests --> [23] QuestionIndexService
   +-- mocks --> [11] QuestionDocumentRepository
   +-- captures --> [06] QuestionElasticDocument
```

**`src/test/java/com/example/demo/QuestionIndexTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;
import com.example.demo.repositories.QuestionDocumentRepository;
import com.example.demo.services.QuestionIndexService;
import org.mockito.ArgumentCaptor;
import static org.mockito.Mockito.*;

class QuestionIndexTest {
    @Test
    void keepsMongoIdWhenIndexing() {
        var repo = mock(QuestionDocumentRepository.class);
        var service = new QuestionIndexService(repo);
        var q = Question.builder().id("Q1").title("Kafka").content("How?").build();
        service.createQuestionIndex(q);
        var copy = ArgumentCaptor.forClass(QuestionElasticDocument.class);
        verify(repo).save(copy.capture());
        assertEquals("Q1", copy.getValue().getId());
        assertEquals("Kafka", copy.getValue().getTitle());
        assertEquals("How?", copy.getValue().getContent());
    }
}
```

```bat
gradlew.bat test --tests "*QuestionIndexTest" --rerun-tasks
```

- [ ] **Check** · The index receives the original Mongo ID, title and content.  
Next → [9 Kafka events](#step-9-kafka-events)

## Step 9 Kafka events

```text
GET question --> producer --> view-count-topic
                                     |
                                  consumer
                                     |
                          load --> update --> save
```

### 25 ViewCountEvent

**5 of 5 · Add views.** Follow the line from `ViewCountEvent` to `Question`. The current producer publishes question views only.

```text
+----------------------------+               +----------------------------+
|  QuestionElasticDocument   |               |       ViewCountEvent       |
+----------------------------+               +----------------------------+
| - String id                |               | - String targetId          |
| - String title             |               | - String targetType        |
| - String content           |               | - LocalDateTime timestamp  |
+----------------------------+               +----------------------------+
| + getId()                  |               | + getTargetId()            |
+----------------------------+               +----------------------------+
       | 0..1                                              | 0..*
       |                                                   |
       | same id                 targetId = Question.id    |
       |               +-----------------------------------+
       | 1             | 1
+----------------------------+               +----------------------------+
|          Question          | 1 ------ 0..* |           Answer           |
+----------------------------+               +----------------------------+
| - String id                |               | - String id                |
| - String title             |               | - String questionId        |
| - Integer views            |               | - String content           |
+----------------------------+               +----------------------------+
| + getId()                  |               | + getQuestionId()          |
+----------------------------+               +----------------------------+
              | 1                                          | 1
              |                                            |
              | QUESTION                                   | ANSWER
              |                                            |
              | 0..*                                       | 0..*
        +---------------------------------------------------------+
        |                Like  (choose ONE target)                |
        +---------------------------------------------------------+
        | - String id                                             |
        | - String targetType                                     |
        | - String targetId                                       |
        | - Boolean isLike                                        |
        +---------------------------------------------------------+
        | + getTargetType()                                       |
        | + getTargetId()                                         |
        +---------------------------------------------------------+
```

Two reads of Q1 can publish two events with `targetId = Q1`. The event count describes activity over time. The stored `views` field is updated separately by the consumer.

**`src/main/java/com/example/demo/events/ViewCountEvent.java`**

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

### 26 KafkaConfig

Create the factories, producer template and listener container. The topic name is shared by producer and consumer.

```text
+-----------------------------------+
|            KafkaConfig            |
+-----------------------------------+
| - String bootstrapServer          |
| - String groupId                  |
| + TOPIC_NAME = "view-count-topic" |
+-----------------------------------+
| + kafkaTemplate()                 |
| + kafkaListenerContainerFactory() |
+-----------------------------------+
   |
   +-- creates --> KafkaTemplate
   +-- configures --> Kafka listener factory
```

**`src/main/java/com/example/demo/config/KafkaConfig.java`**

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

### 27 KafkaEventProducer

The target ID becomes the message key. The method starts the send and returns before acknowledgement.

```text
+-----------------------------------------------+
|               KafkaEventProducer              |
+-----------------------------------------------+
| - KafkaTemplate<String, Object> kafkaTemplate |
+-----------------------------------------------+
| + publishViewCountEvent(event)                |
+-----------------------------------------------+
   |
   +-- publishes --> [25] ViewCountEvent
   +-- uses topic constant from --> [26] KafkaConfig
   +-- sends through --> KafkaTemplate
```

**`src/main/java/com/example/demo/producers/KafkaEventProducer.java`**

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

### 28 KafkaEventConsumer

Read the question by target ID, update its counter and save it. Watch how the code handles a null counter.

```text
+-----------------------------------------+
|            KafkaEventConsumer           |
+-----------------------------------------+
| - QuestionRepository questionRepository |
+-----------------------------------------+
| + handleViewCountEvent(event)           |
+-----------------------------------------+
   |
   +-- receives --> [25] ViewCountEvent
   +-- uses listener settings from --> [26] KafkaConfig
   +-- loads and saves through --> [08] QuestionRepository
```

**`src/main/java/com/example/demo/consumers/KafkaEventConsumer.java`**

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

### 29 ViewConsumerTest

**Added test** · Run before continuing.

```text
+------------------------------------------+
|             ViewConsumerTest             |
+------------------------------------------+
| ~ firstViewInitializesZeroInCourseCode() |
+------------------------------------------+
   |
   +-- tests --> [28] KafkaEventConsumer
   +-- mocks --> [08] QuestionRepository
   +-- delivers twice --> [25] ViewCountEvent
```

**`src/test/java/com/example/demo/ViewConsumerTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.consumers.KafkaEventConsumer;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.models.Question;
import com.example.demo.repositories.QuestionRepository;
import java.time.LocalDateTime;
import reactor.core.publisher.Mono;
import static org.mockito.Mockito.*;

class ViewConsumerTest {
    @Test
    void firstViewInitializesZeroInCourseCode() {
        var repo = mock(QuestionRepository.class);
        var q = Question.builder().id("Q1").build();
        when(repo.findById("Q1")).thenReturn(Mono.just(q));
        when(repo.save(q)).thenReturn(Mono.just(q));
        var listener = new KafkaEventConsumer(repo);
        var event = new ViewCountEvent("Q1", "question", LocalDateTime.now());

        listener.handleViewCountEvent(event);
        assertEquals(Integer.valueOf(0), q.getViews());
        listener.handleViewCountEvent(event);
        assertEquals(Integer.valueOf(1), q.getViews());
        verify(repo, times(2)).save(q);
    }
}
```

```bat
gradlew.bat test --tests "*ViewConsumerTest" --rerun-tasks
```

**Course behavior** · The first event sets a null count to 0. The second sets it to 1. This test reproduces that bug with immediate mock results. Live updates run asynchronously. Concurrent saves can lose increments.

- [ ] **Check** · Two deliveries cause two saves. A future fix should initialize the counter and increment it atomically.  
Next → [10 Services](#step-10-services)

## Step 10 Services

### Question service

### 30 IQuestionService

Define the operations offered to the controller. `Mono` represents zero or one result. `Flux` can emit several.

```text
+---------------------------------------+
|    IQuestionService  <<interface>>    |
+---------------------------------------+
| + createQuestion(...)                 |
| + getQuestionById(...)                |
| + getAllQuestions(...)                |
| + searchQuestionsByElasticsearch(...) |
+---------------------------------------+
   |
   +-- accepts --> [12] QuestionRequestDTO
   +-- emits --> [13] QuestionResponseDTO
   +-- search also returns --> [06] QuestionElasticDocument
```

**`src/main/java/com/example/demo/services/IQuestionService.java`**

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

### Trace the components you have built

```text
Create   QuestionRepository --> IQuestionIndexService
                            --> QuestionAdapter

Read     QuestionRepository --> QuestionAdapter
                            --> KafkaEventProducer
                                     |
                                  Kafka topic
                                     |
                                KafkaEventConsumer
                                     |
                              QuestionRepository
```

### 31 QuestionService

Start with `createQuestion`. It sets timestamps itself. The index write runs inside `map` and can block a reactive thread. Mongo can already hold the question if indexing fails.

```text
+---------------------------------------------------------+
|                     QuestionService                     |
+---------------------------------------------------------+
| - QuestionRepository questionRepository                 |
| - KafkaEventProducer kafkaEventProducer                 |
| - IQuestionIndexService questionIndexService            |
| - QuestionDocumentRepository questionDocumentRepository |
+---------------------------------------------------------+
| + createQuestion(...)                                   |
| + getQuestionById(...)                                  |
| + getAllQuestions(...)                                  |
| + searchQuestionsByElasticsearch(...)                   |
+---------------------------------------------------------+
   |
   +-- implements --> [30] IQuestionService
   +-- loads and saves through --> [08] QuestionRepository
   +-- maps with --> [19] QuestionAdapter
   +-- pages with --> [20] CursorUtils
   +-- indexes through --> [22] IQuestionIndexService
   +-- searches through --> [11] QuestionDocumentRepository
   +-- publishes through --> [27] KafkaEventProducer
```

**`src/main/java/com/example/demo/services/QuestionService.java`**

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

### 32 QuestionReadTest

**Added test** · Run before continuing.

```text
+-----------------------------------+
|          QuestionReadTest         |
+-----------------------------------+
| ~ openingQuestionPublishesItsId() |
+-----------------------------------+
   |
   +-- tests --> [31] QuestionService
   +-- stubs reads from --> [08] QuestionRepository
   +-- verifies calls to --> [27] KafkaEventProducer
```

**`src/test/java/com/example/demo/QuestionReadTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.models.Question;
import com.example.demo.events.ViewCountEvent;
import com.example.demo.producers.KafkaEventProducer;
import com.example.demo.repositories.QuestionRepository;
import com.example.demo.repositories.QuestionDocumentRepository;
import com.example.demo.services.IQuestionIndexService;
import com.example.demo.services.QuestionService;
import reactor.core.publisher.Mono;
import reactor.test.StepVerifier;
import static org.mockito.Mockito.*;

class QuestionReadTest {
    @Test
    void openingQuestionPublishesItsId() {
        var repo = mock(QuestionRepository.class);
        var producer = mock(KafkaEventProducer.class);
        var service = new QuestionService(repo, producer,
                mock(IQuestionIndexService.class), mock(QuestionDocumentRepository.class));
        when(repo.findById("Q1")).thenReturn(Mono.just(Question.builder().id("Q1").build()));

        StepVerifier.create(service.getQuestionById("Q1"))
                .assertNext(dto -> assertEquals("Q1", dto.getId()))
                .verifyComplete();
        verify(producer).publishViewCountEvent(
                argThat((ViewCountEvent event) -> "Q1".equals(event.getTargetId())));
    }
}
```

```bat
gradlew.bat test --tests "*QuestionReadTest" --rerun-tasks
```

### Answer service

### 33 IAnswerService

Define the answer operations before implementing them.

```text
+-------------------------------+
| IAnswerService  <<interface>> |
+-------------------------------+
| + createAnswer(...)           |
| + getAnswerById(...)          |
| + getAnswersByQuestionId(...) |
+-------------------------------+
   |
   +-- accepts --> [14] AnswerRequestDTO
   +-- emits --> [15] AnswerResponseDTO
```

**`src/main/java/com/example/demo/services/IAnswerService.java`**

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

### 34 AnswerService

On creation, save the answer and map the returned document. On update, change only its content.

```text
+-------------------------------------+
|            AnswerService            |
+-------------------------------------+
| - AnswerRepository answerRepository |
+-------------------------------------+
| + createAnswer(...)                 |
| + getAnswerById(...)                |
| + getAnswersByQuestionId(...)       |
+-------------------------------------+
   |
   +-- implements --> [33] IAnswerService
   +-- reads and saves through --> [09] AnswerRepository
   +-- creates --> [04] Answer
   +-- maps to --> [15] AnswerResponseDTO
```

**`src/main/java/com/example/demo/services/AnswerService.java`**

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

### 35 AnswerServiceTest

**Added test** · Run before continuing.

```text
+----------------------------+
|     AnswerServiceTest      |
+----------------------------+
| ~ returnsTheSavedAnswer()  |
+----------------------------+
   |
   +-- tests --> [34] AnswerService
   +-- mocks --> [09] AnswerRepository
```

**`src/test/java/com/example/demo/AnswerServiceTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.dto.AnswerRequestDTO;
import com.example.demo.models.Answer;
import com.example.demo.repositories.AnswerRepository;
import com.example.demo.services.AnswerService;
import org.springframework.test.util.ReflectionTestUtils;
import reactor.core.publisher.Mono;
import reactor.test.StepVerifier;
import static org.mockito.Mockito.*;

class AnswerServiceTest {
    @Test
    void returnsTheSavedAnswer() {
        var repo = mock(AnswerRepository.class);
        var service = new AnswerService();
        ReflectionTestUtils.setField(service, "answerRepository", repo);
        var body = AnswerRequestDTO.builder()
                .questionId("Q1").content("Kafka stores records.").build();
        when(repo.save(any(Answer.class))).thenAnswer(call -> {
            Answer answer = call.getArgument(0);
            answer.setId("A1");
            return Mono.just(answer);
        });
        StepVerifier.create(service.createAnswer(body))
                .assertNext(dto -> {
                    assertEquals("A1", dto.getId());
                    assertEquals("Q1", dto.getQuestionId());
                }).verifyComplete();
    }
}
```

```bat
gradlew.bat test --tests "*AnswerServiceTest" --rerun-tasks
```

### Like contract

### 36 ILikeService

Stop at this interface. The export contains no implementation or HTTP controller for likes. Comments and tag support are course exercises.

```text
+-----------------------------+
| ILikeService  <<interface>> |
+-----------------------------+
| + createLike(request)       |
| + toggleLike(...)           |
+-----------------------------+
   |
   +-- accepts --> [16] LikeRequestDTO
   +-- declares results of type --> [17] LikeResponseDTO
```

**`src/main/java/com/example/demo/services/ILikeService.java`**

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

- [ ] **Check** · Question reads publish an event. The saved answer retains its question ID. No like implementation is required for startup.  
Next → [11 Controllers](#step-11-controllers)

## Step 11 Controllers

### 37 QuestionController

Expose the service at `/api/questions`. The tag and delete methods still throw `UnsupportedOperationException`. The POST has no `@Valid` or explicit 201 status.

```text
+---------------------------------------+
|           QuestionController          |
+---------------------------------------+
| - IQuestionService questionService    |
+---------------------------------------+
| + createQuestion(...)                 |
| + getQuestionById(...)                |
| + getAllQuestions(...)                |
| + searchQuestionsByElasticsearch(...) |
+---------------------------------------+
   |
   +-- injects --> [30] IQuestionService
   +-- Spring supplies --> [31] QuestionService
   +-- accepts --> [12] QuestionRequestDTO
   +-- returns --> [13] QuestionResponseDTO
   +-- search also returns --> [06] QuestionElasticDocument
```

**`src/main/java/com/example/demo/controllers/QuestionController.java`**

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

### 38 AnswerController

This controller injects the concrete service. It explicitly returns 201 when an answer is created.

```text
+-------------------------------+
|        AnswerController       |
+-------------------------------+
| - AnswerService answerService |
+-------------------------------+
| + createAnswer(...)           |
| + getAnswerById(...)          |
| + getAnswersByQuestionId(...) |
+-------------------------------+
   |
   +-- injects directly --> [34] AnswerService
   +-- accepts --> [14] AnswerRequestDTO
   +-- returns --> [15] AnswerResponseDTO
```

**`src/main/java/com/example/demo/controllers/AnswerController.java`**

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

### 39 QuestionHttpTest

**Added test** · Run before continuing.

```text
+-------------------------------------+
|           QuestionHttpTest          |
+-------------------------------------+
| ~ postReturnsTheCourseStatusAndId() |
+-------------------------------------+
   |
   +-- tests --> [37] QuestionController
   +-- mocks --> [30] IQuestionService
```

**`src/test/java/com/example/demo/QuestionHttpTest.java`**

```java
package com.example.demo;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import com.example.demo.controllers.QuestionController;
import com.example.demo.dto.QuestionRequestDTO;
import com.example.demo.dto.QuestionResponseDTO;
import com.example.demo.services.IQuestionService;
import org.springframework.test.web.reactive.server.WebTestClient;
import org.springframework.http.MediaType;
import reactor.core.publisher.Mono;
import static org.mockito.Mockito.*;

class QuestionHttpTest {
    @Test
    void postReturnsTheCourseStatusAndId() {
        var service = mock(IQuestionService.class);
        when(service.createQuestion(any(QuestionRequestDTO.class)))
                .thenReturn(Mono.just(QuestionResponseDTO.builder().id("Q1").build()));
        var web = WebTestClient.bindToController(new QuestionController(service)).build();
        web.post().uri("/api/questions")
                .contentType(MediaType.APPLICATION_JSON)
                .bodyValue(QuestionRequestDTO.builder()
                        .title("How does Kafka work?")
                        .content("Explain a consumer group.").build())
                .exchange().expectStatus().isOk()
                .expectBody().jsonPath("$.id").isEqualTo("Q1");
    }
}
```

```bat
gradlew.bat test --tests "*QuestionHttpTest" --rerun-tasks
```

### Run all isolated tests

```bat
gradlew.bat clean test --tests "*Test"
start "" "build\reports\tests\test\index.html"
```

- [ ] **Check** · 10 tests across nine added classes. The filter excludes the course context test ending in `Tests`.  
Next → [12 Docker dependencies](#step-12-docker-dependencies)

## Step 12 Docker dependencies

Use Docker Desktop with Linux containers. Give the supporting services about 6 GB of memory. All exposed data ports bind to localhost. Use synthetic data.

```text
Local JVM :8080
    +-- localhost:27017 --> MongoDB
    +-- localhost:9200  --> Elasticsearch
    +-- localhost:9092  --> Kafka host listener

Docker app uses mongo:27017, elastic:9200 and kafka:9092.
```

**`compose.yaml`**

```yaml
name: quora-course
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
    image: quora:local-v1
    profiles:
    - app
    build: .
    ports:
    - 127.0.0.1:8080:8080
    depends_on:
      mongo:
        condition: service_healthy
      kafka:
        condition: service_healthy
      elastic:
        condition: service_healthy
    environment:
      MONGODB_HOST: mongo
      ELASTICSEARCH_URIS: http://elastic:9200
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092
      JAVA_TOOL_OPTIONS: -Duser.timezone=UTC
volumes:
  mongo-data: {}
  es-data: {}
```

```bat
docker compose config --quiet
docker compose up -d --wait mongo elastic kafka
docker compose ps
docker compose exec -T mongo mongosh --quiet --eval "db.adminCommand({ping:1})"
curl.exe -fsS http://localhost:9200/_cluster/health
docker compose exec -T kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --create --if-not-exists --topic view-count-topic --partitions 3 --replication-factor 1
```

Expect Mongo `ok: 1` and Elasticsearch yellow or green. Three partitions match the configured listener concurrency.

### 40 QuoraAppApplicationTests

This context test checks Spring startup. Keep the three backing services running. The next step checks API behavior over HTTP.

```text
+----------------------------+
|  QuoraAppApplicationTests  |
+----------------------------+
| ~ contextLoads()           |
+----------------------------+
   |
   +-- loads --> [01] QuoraAppApplication
   +-- connects to --> MongoDB, Elasticsearch, Kafka
```

**`src/test/java/com/example/demo/QuoraAppApplicationTests.java`**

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

```bat
gradlew.bat clean test bootJar
start "" "build\reports\tests\test\index.html"
dir build\libs\quora.jar
```

- [ ] **Check** · 11 tests including context startup. Keep the three backing services running.  
Next → [13 Local API](#step-13-local-api)

## Step 13 Local API

**CMD 1** · Start Spring. Wait for Kafka partition assignment before reading a question.

```bat
gradlew.bat bootRun
```

**CMD 2** · Keep this window open for all requests.

```bat
set "API=http://127.0.0.1:8080/api"
curl.exe -fsS http://127.0.0.1:8080/actuator/health/readiness
```

### API walkthrough

Run one command at a time. At each prompt paste the returned `id` without quotation marks. Repeat this section with fresh IDs for Docker and Kubernetes.

**1 · Ask and search**

```bat
curl.exe -i "%API%/questions" -H "Content-Type: application/json" -d "{\"title\":\"How does Kafka work?\",\"content\":\"Explain how a consumer receives a message.\"}"
```

```bat
set /p "Q=Question ID: "
curl.exe -i "%API%/questions/search?query=Kafka&page=0&size=10"
curl.exe -i "%API%/questions/elasticsearch?query=kafka"
```

POST returns 200. Look for `Q` in both result arrays. Retry the search after index refresh if necessary.

**2 · Open twice**

```bat
curl.exe -i "%API%/questions/%Q%"
```

Wait for `View count incremented` in the application log. Repeat the command once and wait again. Expect two HTTP 200 responses. The detail JSON excludes views.

**3 · Post an answer and edit it**

```bat
curl.exe -i "%API%/answers" -H "Content-Type: application/json" -d "{\"questionId\":\"%Q%\",\"content\":\"A consumer reads messages from a topic.\"}"
```

```bat
set /p "A=Answer ID: "
curl.exe -i "%API%/answers/%A%"
```

```bat
curl.exe -i -X PUT "%API%/answers/%A%" -H "Content-Type: application/json" -d "{\"questionId\":\"%Q%\",\"content\":\"A consumer reads records from assigned partitions.\"}"
```

```bat
curl.exe -i "%API%/answers/question/%Q%"
curl.exe -i "%API%/answers/question/%Q%/count"
curl.exe -i "%API%/answers/question/%Q%/latest"
curl.exe -i "%API%/answers/question/%Q%/oldest"
```

Expect 201 on creation, 200 on edit and a count of 1 for the fresh question. Answer timestamps can be null because auditing is not enabled. The course accepts unverified parent IDs.

**4 · Check validation**

```bat
curl.exe -i "%API%/answers" -H "Content-Type: application/json" -d "{\"content\":\"short\"}"
```

Expect 400. Answer creation uses `@Valid`. Question creation lacks the same annotation.

**5 · Request page two**

```bat
curl.exe -i "%API%/questions" -H "Content-Type: application/json" -d "{\"title\":\"What is a consumer group?\",\"content\":\"Show how partitions are shared.\"}"
```

```bat
curl.exe -fsS "%API%/questions?size=1"
set /p "CURSOR=Copy createdAt without quotes: "
curl.exe -G "%API%/questions" --data-urlencode "cursor=%CURSOR%" --data-urlencode "size=1"
```

Expect another ID when timestamps differ. A timestamp tie can skip a document. The first page is capped at ten by the repository.

**End of shared walkthrough** · [Return to Docker](#docker-check) · [Return to Kubernetes](#cluster-check)

### Inspect local storage

```bat
docker compose exec -T mongo mongosh quora_db --quiet --eval "db.questions.findOne({_id:ObjectId('%Q%')},{views:1})"
curl.exe -fsS "http://localhost:9200/questions/_doc/%Q%"
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:9092 --describe --group view-count-consumer
```

For a new question and two sequential deliveries, expect `views: 1` due to the initialization bug. The index should contain the same ID. Stop the JVM with Ctrl+C in CMD 1 before Docker claims 8080.

- [ ] **Check** · The edited answer belongs to Q. The question exists in MongoDB and Elasticsearch.  
Next → [14 Docker image](#step-14-docker-image)

## Step 14 Docker image

Save the original Dockerfile. Keep the generated `gradlew` file in LF format for the Linux build stage. Run these commands from Windows CMD.

**`Dockerfile`**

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

```bat
docker compose --profile app up -d --build app
docker compose logs --tail=40 app
docker image inspect quora:local-v1 --format "{{.Id}}"
```

### Docker check

```bat
set "API=http://127.0.0.1:8080/api"
curl.exe -fsS http://127.0.0.1:8080/actuator/health/readiness
```

After `UP`, run the [API walkthrough](#api-walkthrough). Check the asynchronous log after each read.

```bat
docker compose logs app | findstr /C:"View count incremented"
```

When finished, release the ports. Compose retains the named data volumes.

```bat
docker compose --profile app down
```

- [ ] **Check** · The checkout uses the containerized API. Keep the image for kind.  
Next → [15 Kubernetes](#step-15-kubernetes)

## Step 15 Kubernetes

Install kind and kubectl. Use Docker Desktop with Linux containers. This lab uses a dedicated cluster, a private service and the locally built image.

```text
127.0.0.1:8081 --> port-forward --> quora-app-service:80
                                           |
                                    API pods :8080
                                 /         |         \
                             Mongo       Kafka     Elastic
```

### Cluster and namespace

```bat
kind create cluster --name quora-lab --wait 120s
kind load docker-image quora:local-v1 --name quora-lab
kubectl --context kind-quora-lab get nodes
kubectl --context kind-quora-lab get storageclass
```

**`k8s/00-namespace/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: quora 
  labels:
    app.kubernetes.io/part-of: quora-platform
```

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\00-namespace\namespace.yaml
```

### MongoDB

**`k8s/07-mongo/mongo.yaml`**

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

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\07-mongo\mongo.yaml
```

```bat
kubectl --context kind-quora-lab -n quora get pvc
kubectl --context kind-quora-lab -n quora rollout status deployment/mongodb --timeout=6m
```

The claim should become Bound. If it stays Pending, check the default storage class.

### Elasticsearch

**`k8s/08-elasticsearch/elasticsearch.yaml`**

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

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\08-elasticsearch\elasticsearch.yaml
```

```bat
kubectl --context kind-quora-lab -n quora rollout status deployment/elasticsearch --timeout=6m
```

### Kafka

**Local change** · Use the Apache Kafka image from Compose and one broker. Only the internal listener is needed in kind.

**`k8s/06-kafka/kafka.yaml`**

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
          value: '3'
        - name: CLUSTER_ID
          value: MkU3OEVBNTcwNTJENDM2Qk
        - name: KAFKA_HEAP_OPTS
          value: -Xms256m -Xmx512m
        resources:
          requests:
            cpu: 200m
            memory: 512Mi
          limits:
            cpu: '1'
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

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\06-kafka\kafka.yaml
```

```bat
kubectl --context kind-quora-lab -n quora rollout status deployment/kafka --timeout=6m
kubectl --context kind-quora-lab -n quora exec deployment/kafka -- /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka-service:9092 --create --if-not-exists --topic view-count-topic --partitions 3 --replication-factor 1
```

### Deploy the application

**Local change** · Use `quora:local-v1` with image pulls disabled and ClusterIP for private access. The database starts empty.

**`k8s/09-app/app.yaml`**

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
          image: quora:local-v1
          imagePullPolicy: Never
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
  type: ClusterIP
  selector:
    app: quora-app
  ports:
    - name: http
      port: 80
      targetPort: 8080
```

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\09-app\app.yaml
```

```bat
kubectl --context kind-quora-lab -n quora rollout status deployment/quora-app --timeout=7m
kubectl --context kind-quora-lab -n quora get pods,svc
```

### Cluster check

**CMD 1** · Keep port forwarding open.

```bat
kubectl --context kind-quora-lab -n quora port-forward svc/quora-app-service 8081:80
```

**CMD 2**

```bat
set "API=http://127.0.0.1:8081/api"
curl.exe -fsS http://127.0.0.1:8081/actuator/health/readiness
```

After `UP`, run the [API walkthrough](#api-walkthrough). Keep the 8081 URL. A different pod may handle each event.

```bat
kubectl --context kind-quora-lab -n quora logs -l app=quora-app --prefix=true --tail=80
kubectl --context kind-quora-lab -n quora exec deployment/mongodb -- mongosh quora_db --quiet --eval "db.questions.findOne({_id:ObjectId('%Q%')},{views:1})"
```

- [ ] **Check** · The edited answer and Mongo view count are visible. Stop forwarding with Ctrl+C.  
Next → [16 Scaling and ACR](#step-16-scaling-and-acr)

## Step 16 Scaling and ACR

### Horizontal Pod Autoscaler

Run `kubectl top` first. If CPU metrics are unavailable, skip this optional exercise until the cluster has a working metrics server.

```bat
kubectl --context kind-quora-lab -n quora top pods
```

**`k8s/09-app/hpa.yaml`**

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

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\09-app\hpa.yaml
kubectl --context kind-quora-lab -n quora get hpa
kubectl --context kind-quora-lab -n quora describe hpa quora-app-hpa
```

At a request of 250m CPU per pod, 40% is 100m. With two pods at 80% utilization the simplified recommendation is four. Verify the actual replica count. Unknown metrics do not prove scaling.

### Optional Redis deployment

This standalone course exercise checks connectivity. No Java cache is wired into the project.

**`k8s/05-redis/redis.yaml`**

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

```bat
kubectl --context kind-quora-lab -n quora apply -f k8s\05-redis\redis.yaml
```

```bat
kubectl --context kind-quora-lab -n quora rollout status deployment/redis --timeout=3m
kubectl --context kind-quora-lab -n quora exec deployment/redis -- redis-cli ping
```

Expect `PONG`.

### Optional Azure Container Registry

Only use this section to publish the image to your own registry. It requires Azure CLI, a signed-in account and push access. Azure charges can apply. Use an unused version tag.

```bat
az account show --query name
set /p "ACR=Registry name: "
az acr login --name %ACR%
az acr show --name %ACR% --query loginServer -o tsv
set /p "LOGIN=Paste login server: "
set /p "TAG=New version tag: "
docker tag quora:local-v1 %LOGIN%/quora-app:%TAG%
docker push %LOGIN%/quora-app:%TAG%
az acr repository show-tags --name %ACR% --repository quora-app -o table
```

The local workload still uses the kind image. For AKS, configure registry pull access, replace the image with the ACR reference and change `imagePullPolicy` to `IfNotPresent`.

### Troubleshooting

| Symptom | First check |
|---|---|
| Startup fails | Verify the three dependencies and Elasticsearch readiness. |
| Search misses a saved ID | Compare Mongo and the index. Retry after refresh. A failed write can require reindexing. |
| View count is low | Check consumer lag, the first-event bug and concurrent read-modify-save operations. |
| Delete returns 404 | The course uses switchIfEmpty after a void delete. Verify the row before retrying. |
| Image missing in kind | Load the exact local image tag into quora-lab. |
| Browser cannot connect | Restart the port forward after replacing pods. |

```bat
kubectl --context kind-quora-lab -n quora get pods,pvc
kubectl --context kind-quora-lab -n quora get events --sort-by=.metadata.creationTimestamp
```

For a new local build, rebuild and load a fresh tag before updating the deployment.

```bat
gradlew.bat classes
docker build -t quora:local-v2 .
kind load docker-image quora:local-v2 --name quora-lab
```

```bat
kubectl --context kind-quora-lab -n quora set image deployment/quora-app quora-app=quora:local-v2
kubectl --context kind-quora-lab -n quora rollout status deployment/quora-app --timeout=7m
```

Update the manifest tag before reapplying. Repeat the [cluster check](#cluster-check). Delete the disposable cluster with `kind delete cluster --name quora-lab` only when you want to discard its data.

[Return to project setup](#step-1-project-setup)
