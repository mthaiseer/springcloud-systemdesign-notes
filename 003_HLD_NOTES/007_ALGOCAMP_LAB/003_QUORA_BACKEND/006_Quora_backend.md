# 006 · Quora backend from the course

**Build one complete flow.** Ask a question, find it in search, open it to publish a view, then post an answer linked to its ID.

[Setup](#s1) · [MongoDB](#s2) · [Question data](#s3) · [Search index](#s4) · [Kafka](#s5) · [Question API](#s6) · [Answers](#s7) · [Likes](#s8) · [Test and package](#s9) · [Kubernetes](#s10)

```text
                  Question
                     |
        +------------+------------+
        |            |            |
   saved once    indexed by ID    has 0..* answers
        v            v            v
     MongoDB    Elasticsearch   Answer.questionId
```

Create each file once, in order. All 31 Java files are from your attachment. The boxes show selected fields and methods. `-` means private, `+` public and `~` package access. Follow the arrow label to read the relationship.

<a id="s1"></a>

## Step 1 · Start the Spring Boot application

Create an empty `quora-lab` project in IntelliJ. Choose **Java 21**, **Gradle with Groovy**, and enable Lombok annotation processing. Remove generated sample classes. Use Bash in the project root.

**Added setup.** The export omits the Gradle files. These versions use the Spring Boot 3 API imported by the course. Add the remaining dependencies only when you reach them.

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
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}
tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}
tasks.named('bootJar') { archiveFileName = 'quora.jar' }
tasks.named('test') { useJUnitPlatform() }
```

```bash
gradle wrapper --gradle-version 8.14.3   # skip if you already have this wrapper
./gradlew --version
```

### 01 · QuoraAppApplication.java

Start in `com.example.demo` so Spring scans the packages underneath it.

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

Create the course configuration now. Each connection becomes active when its starter is added.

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

```bash
# Terminal A
./gradlew bootRun
```

```bash
# Terminal B
curl -fsS http://localhost:8080/actuator/health
```

Expect `{"status":"UP"}`. Stop Spring with Ctrl+C. Keep terminal B open for the API calls.

<a id="s2"></a>

## Step 2 · Connect MongoDB and save a sample document

**Added setup.** Save this Compose file once. Start only MongoDB here. The other services follow in steps 4 and 5. Use Docker Compose v2 with at least 6 GB available. Keep these unsecured dependencies local.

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

```bash
docker compose up -d --wait mongo
```

Insert this one line inside `dependencies { ... }` in `build.gradle`. Reload Gradle.

```groovy
    implementation 'org.springframework.boot:spring-boot-starter-data-mongodb-reactive'
```

### 02 · Question.java

One Java object maps to one Mongo document. Mongo stores `id` as `_id`. The tag relationship appears only as a comment.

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
| + getId() : String         |
| + getTitle() : String      |
| + getContent() : String    |
+----------------------------+
              |
          stored in
              |
              v
   +----------------------+
   | questions (MongoDB)  |
   +----------------------+
   | _id, title, content  |
   | views, timestamps    |
   +----------------------+
```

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

### 03 · QuestionRepository.java

Spring supplies `save` and `findById` through the parent interface. The course adds text search and two ways to fetch pages.

```text
  +------------------------------------------------------+
  |                  QuestionRepository                  |
  +------------------------------------------------------+
  | + findById(id)                                       |
  | + save(question)                                     |
  | + findTop10ByOrderByCreatedAtAsc()                   |
  | + findByCreatedAtGreaterThanOrderByCreatedAtAsc(...) |
  | + findByTitleOrContentContainingIgnoreCase(...)      |
  +------------------------------------------------------+
                              |
              +---------------+----------------+
              |                                |
           extends                          manages
              v                                v
+--------------------------+      +------------------------+
| ReactiveMongoRepository  |      |        Question        |
+--------------------------+      +------------------------+
| + findById(id)           |      | - String id            |
+--------------------------+      | - String title         |
                                  +------------------------+
                                  | + getId()              |
                                  +------------------------+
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

Compile the two classes. Before adding HTTP, use the Mongo shell to see exactly what a document looks like. This temporary insert bypasses Java and deletes only its own row.

```bash
./gradlew classes
docker compose exec -T mongo mongosh quora_db --quiet --eval '
  const q = db.questions.insertOne({title:"How does Kafka work?",content:"Explain event delivery.",views:0});
  printjson(db.questions.findOne({_id:q.insertedId}));
  db.questions.deleteOne({_id:q.insertedId});
' 
```

Find the generated `_id` in the output. Later the answer will store that ID as a string.

<a id="s3"></a>

## Step 3 · Define what the client sends and receives

### 04 · QuestionRequestDTO.java

The client sends a title and content. The service will copy them into `Question`. The arrow shows data flow, not inheritance.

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
      supplies fields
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

### 05 · QuestionResponseDTO.java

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
| + getId() : String         |
| + getTitle() : String      |
| + getContent() : String    |
+----------------------------+
              |
         fields from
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

### 06 · QuestionAdapter.java

This is where the conversion happens. Follow each builder call from the saved object to the response.

```text
  +----------------------------------------------------+
  |                  QuestionAdapter                   |
  +----------------------------------------------------+
  | + toQuestionResponseDTO(...) : QuestionResponseDTO |
  +----------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
           reads                          builds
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

### 07 · CursorUtils.java

The next page starts after the last creation time. Parse the timestamp the same way it was sent.

```text
+------------------------------------+
|            CursorUtils             |
+------------------------------------+
| + isValidCursor(...) : boolean     |
| + parseCursor(...) : LocalDateTime |
+------------------------------------+
                  |
             parses into
                  |
                  v
       +----------------------+
       |    LocalDateTime     |
       +----------------------+
       | + parse(text)        |
       +----------------------+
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

```bash
./gradlew classes
```

<a id="s4"></a>

## Step 4 · Index a saved question for search

Mongo owns the full document. Elasticsearch gets a smaller copy with the same ID.

```bash
docker compose up -d --wait elastic
curl -fsS http://localhost:9200/_cluster/health
```

Insert this one line inside `dependencies { ... }` in `build.gradle`. Reload Gradle.

```groovy
    implementation 'org.springframework.boot:spring-boot-starter-data-elasticsearch'
```

### 08 · QuestionElasticDocument.java

The index stores only the fields needed for this search.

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
             +--------------+---------------+
             |                              |
        copies from                    indexed in
             v                              v
+------------------------+      +----------------------+
|        Question        |      |  questions (index)   |
+------------------------+      +----------------------+
| - String id            |      | id, title, content   |
| - String title         |      +----------------------+
+------------------------+
| + getId()              |
+------------------------+
```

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

### 09 · QuestionDocumentRepository.java

This repository is synchronous. Its search returns a Java `List`.

```text
     +--------------------------------------------------+
     |            QuestionDocumentRepository            |
     +--------------------------------------------------+
     | + findByTitleContainingOrContentContaining(...)  |
     +--------------------------------------------------+
                               |
              +----------------+----------------+
              |                                 |
           extends                           manages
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

### 10 · IQuestionIndexService.java

The caller passes a Mongo question to this interface. The implementation decides how to index it.

```text
+------------------------------------+
|       IQuestionIndexService        |
+------------------------------------+
| + createQuestionIndex(...) : void  |
+------------------------------------+
                  |
               accepts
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

**`src/main/java/com/example/demo/services/IQuestionIndexService.java`**

```java
package com.example.demo.services;

import com.example.demo.models.Question;
import com.example.demo.models.QuestionElasticDocument;

public interface IQuestionIndexService {
    

    void createQuestionIndex(Question question) ;
}
```

### 11 · QuestionIndexService.java

Build the search document and call `save`. Copying the ID makes the two representations easy to compare.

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
| + createQuestionIndex(...) |      | + save(document)           |
+----------------------------+      +----------------------------+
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

```bash
./gradlew bootRun
```

When Spring starts, run this in B. Expect the `questions` index. A single-node lab can show yellow health. Stop Spring before adding Kafka.

```bash
curl -fsS 'http://localhost:9200/_cat/indices/questions?v'
```

<a id="s5"></a>

## Step 5 · Publish and consume a view event

```text
GET /questions/{id}
        |
        v
KafkaEventProducer --> view-count-topic
                              |
                              v
                     KafkaEventConsumer
                              |
                              v
                     QuestionRepository.save
```

```bash
docker compose up -d --wait kafka
docker compose exec -T kafka /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server kafka:9092 --create --if-not-exists \
  --topic view-count-topic --partitions 3 --replication-factor 1
```

Insert this one line inside `dependencies { ... }` in `build.gradle`. Reload Gradle.

```groovy
    implementation 'org.springframework.kafka:spring-kafka'
```

### 12 · ViewCountEvent.java

Carry the question ID, target type and event time. The event holds an ID, not a nested question.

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
         targetId refers to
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

### 13 · KafkaConfig.java

Create the factories, producer template and listener container. The topic name is shared by producer and consumer.

```text
        +------------------------------------+
        |            KafkaConfig             |
        +------------------------------------+
        | - String bootstrapServer           |
        | - String groupId                   |
        | + producerFactory()                |
        | + consumerFactory()                |
        | + kafkaTemplate()                  |
        | + kafkaListenerContainerFactory()  |
        +------------------------------------+
                           |
            +--------------+--------------+
            |                             |
         creates                       creates
            v                             v
+----------------------+      +----------------------+
|   ProducerFactory    |      |   ConsumerFactory    |
+----------------------+      +----------------------+
| + createProducer()   |      | + createConsumer()   |
+----------------------+      +----------------------+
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

### 14 · KafkaEventProducer.java

The target ID becomes the message key. The method starts the send and returns before acknowledgement.

```text
    +------------------------------------------------+
    |               KafkaEventProducer               |
    +------------------------------------------------+
    | - KafkaTemplate<String, Object> kafkaTemplate  |
    +------------------------------------------------+
    | + publishViewCountEvent(...) : void            |
    +------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
           sends                          through
             v                               v
+------------------------+      +------------------------+
|     ViewCountEvent     |      |     KafkaTemplate      |
+------------------------+      +------------------------+
| - String targetId      |      | + send(...)            |
| - String targetType    |      +------------------------+
+------------------------+
| + getTargetId()        |
+------------------------+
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

### 15 · KafkaEventConsumer.java

Read the question by target ID, update its counter and save it. Watch how the code handles a null counter.

```text
      +------------------------------------------+
      |            KafkaEventConsumer            |
      +------------------------------------------+
      | - QuestionRepository questionRepository  |
      +------------------------------------------+
      | + handleViewCountEvent(...) : void       |
      +------------------------------------------+
                            |
             +--------------+---------------+
             |                              |
         receives                      updates via
             v                              v
+------------------------+      +----------------------+
|     ViewCountEvent     |      |  QuestionRepository  |
+------------------------+      +----------------------+
| - String targetId      |      | + findById(id)       |
| - String targetType    |      | + save(question)     |
+------------------------+      +----------------------+
| + getTargetId()        |
+------------------------+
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

```bash
./gradlew classes
```

**Predict the result.** The first event changes `null` to `0`. The next changes `0` to `1`. We will verify that behavior with two separate reads.

<a id="s6"></a>

## Step 6 · Connect the question service and controller

### 16 · IQuestionService.java

Define the operations offered to the controller. `Mono` represents zero or one result. `Flux` can emit several.

```text
+------------------------------------------------------------------------+
|                            IQuestionService                            |
+------------------------------------------------------------------------+
| + createQuestion(...) : Mono<QuestionResponseDTO>                      |
| + searchQuestions(...) : Flux<QuestionResponseDTO>                     |
| + getAllQuestions(...) : Flux<QuestionResponseDTO>                     |
| + getQuestionById(...) : Mono<QuestionResponseDTO>                     |
| + searchQuestionsByElasticsearch(...) : List<QuestionElasticDocument>  |
+------------------------------------------------------------------------+
                                     |
             +-----------------------+-----------------------+
             |                                               |
           takes                                    returns via Reactor
             v                                               v
+------------------------+                      +------------------------+
|   QuestionRequestDTO   |                      |  QuestionResponseDTO   |
+------------------------+                      +------------------------+
| - String title         |                      | - String id            |
| - String content       |                      | - String title         |
+------------------------+                      +------------------------+
| + getTitle()           |                      | + getId()              |
+------------------------+                      +------------------------+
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

Read the next class one method at a time. Trace these calls in the same file.

```text
                    QuestionService
                    /             \
         createQuestion        getQuestionById
               |                      |
    QuestionRepository.save      findById
               |                      |
    IQuestionIndexService       QuestionAdapter
               |                      |
       QuestionAdapter         KafkaEventProducer

    searchQuestions              --> MongoDB
    searchQuestionsByElasticsearch --> search index
```

### 17 · QuestionService.java

Start with `createQuestion`. It sets timestamps itself. The index write runs inside `map` and can block a reactive thread. Mongo can already hold the question if indexing fails.

```text
+----------------------------------------------------------+
|                     QuestionService                      |
+----------------------------------------------------------+
| - QuestionRepository questionRepository                  |
| - KafkaEventProducer kafkaEventProducer                  |
| - IQuestionIndexService questionIndexService             |
| - QuestionDocumentRepository questionDocumentRepository  |
| + createQuestion(...)                                    |
| + getQuestionById(...)                                   |
| + getAllQuestions(...)                                   |
| + searchQuestions(...)                                   |
| + searchQuestionsByElasticsearch(...)                    |
+----------------------------------------------------------+
                              |
             +----------------+-----------------+
             |                                  |
        implements                            uses
             v                                  v
+------------------------+          +----------------------+
|    IQuestionService    |          |  QuestionRepository  |
+------------------------+          +----------------------+
| + createQuestion(...)  |          | + findById(id)       |
+------------------------+          | + save(question)     |
                                    +----------------------+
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

### 18 · QuestionController.java

Expose the service at `/api/questions`. The tag and delete methods still throw `UnsupportedOperationException`. The POST has no `@Valid` or explicit 201 status.

```text
+----------------------------------------+
|           QuestionController           |
+----------------------------------------+
| - IQuestionService questionService     |
| + createQuestion(...)                  |
| + getQuestionById(...)                 |
| + getAllQuestions(...)                 |
| + searchQuestions(...)                 |
| + searchQuestionsByElasticsearch(...)  |
+----------------------------------------+
                    |
                  calls
                    |
                    v
        +------------------------+
        |    IQuestionService    |
        +------------------------+
        | + createQuestion(...)  |
        +------------------------+
                     |
               implemented by
                     v
       +----------------------------+
       |      QuestionService       |
       +----------------------------+
       | + createQuestion(...)      |
       +----------------------------+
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

Spring injects `QuestionService` through `IQuestionService`. Start the server in A. Wait for Kafka partition assignment before reading a question.

```bash
./gradlew bootRun
```

### Ask one question

In B, use Bash and jq. Keep this shell open through step 7.

```bash
API=http://localhost:8080/api
JSON='Content-Type: application/json'
BODY=$(curl -fsS "$API/questions" -H "$JSON" \
  -d '{"title":"How does Kafka work?","content":"Explain how a consumer receives a message."}')
echo "$BODY" | jq
Q=$(echo "$BODY" | jq -er .id)
echo "$Q"
```

Expect HTTP 200. Your ID and timestamp will differ.

```json
{
  "id": "66531d57b10a532d4a0b05a1",
  "title": "How does Kafka work?",
  "content": "Explain how a consumer receives a message.",
  "createdAt": "2026-01-01T10:00:00"
}
```

### Find the same ID in both stores

```bash
curl -fsS "$API/questions/search?query=Kafka&page=0&size=10" | jq
curl -fsS "$API/questions/elasticsearch?query=kafka" | jq
curl -fsS "http://localhost:9200/questions/_doc/$Q" | jq ._source
```

Both searches return arrays. If the second is empty, retry after the index refresh. The exact-ID lookup shows the indexed document.

### Read once and inspect the counter

```bash
showViews() {
  docker compose exec -T mongo mongosh quora_db --quiet --eval \
    "db.questions.findOne({_id:ObjectId('$Q')},{views:1})"
}
curl -fsS "$API/questions/$Q" | jq
# Wait for "View count incremented" in A.
showViews
```

Wait for the first update before repeating the GET. If the worker is still running, repeat only `showViews`.

```bash
curl -fsS "$API/questions/$Q" | jq
# Wait for the second update in A.
showViews
```

The two completed events should leave `views: 1`. Concurrent reads can overwrite each other because this code loads and saves the document separately. The HTTP response does not wait for the consumer.

### Move to the next page

```bash
curl -fsS "$API/questions" -H "$JSON" \
  -d '{"title":"What is a consumer group?","content":"Show how partitions are shared."}' | jq
FIRST=$(curl -fsS "$API/questions?size=1")
echo "$FIRST" | jq
CURSOR=$(echo "$FIRST" | jq -er '.[0].createdAt')
curl -fsSG "$API/questions" --data-urlencode "cursor=$CURSOR" \
  --data-urlencode size=1 | jq
```

The second page should have a different ID. Invalid cursors return the first page. Questions with identical timestamps can be skipped. Stop Spring in A.

<a id="s7"></a>

## Step 7 · Attach answers to the question

```text
+----------------+          +--------------------+
|    Question    | 1   0..* |       Answer       |
+----------------+          +--------------------+
| - String id    |<---------| - String questionId|
+----------------+          | - String content   |
                            +--------------------+
```

### 19 · Answer.java

One answer stores one question ID. No embedded list or database foreign key is created.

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
             +--------------+---------------+
             |                              |
   questionId refers to                 stored in
             v                              v
+------------------------+      +----------------------+
|        Question        |      |  answers (MongoDB)   |
+------------------------+      +----------------------+
| - String id            |      | _id, questionId      |
| - String title         |      | content, timestamps  |
+------------------------+      +----------------------+
| + getId()              |
+------------------------+
```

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

### 20 · AnswerRequestDTO.java

The controller validates the text and requires a question ID. The service does not check whether that question exists.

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
       supplies fields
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

### 21 · AnswerResponseDTO.java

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
| + getId() : String         |
| + getContent() : String    |
| + getQuestionId() : String |
+----------------------------+
              |
         fields from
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

### 22 · AnswerRepository.java

The repository derives queries from method names. Find and count use the same question ID.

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
           extends                            manages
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

### 23 · IAnswerService.java

Define the answer operations before implementing them.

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
          accepts                          emits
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

### 24 · AnswerService.java

On creation, save the answer and map the returned document. On update, change only its content.

```text
     +------------------------------------------------+
     |                 AnswerService                  |
     +------------------------------------------------+
     | - AnswerRepository answerRepository            |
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

### 25 · AnswerController.java

This controller injects the concrete service. It explicitly returns 201 when an answer is created.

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
                              calls
                                |
                                v
                    +------------------------+
                    |     AnswerService      |
                    +------------------------+
                    | + createAnswer(...)    |
                    +------------------------+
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

```bash
./gradlew bootRun
```

In B, reuse `Q`. The request body must contain the actual ID.

```bash
answerBody() {
  jq -nc --arg q "$Q" --arg text "$1" '{questionId:$q,content:$text}'
}
A=$(curl -fsS "$API/answers" -H "$JSON" \
  -d "$(answerBody 'A consumer reads messages from a topic.')" | jq -er .id)
curl -fsS "$API/answers/$A" | jq
curl -fsS -X PUT "$API/answers/$A" -H "$JSON" \
  -d "$(answerBody 'A consumer reads records from assigned partitions.')" | jq
curl -fsS "$API/answers/question/$Q" | jq
curl -fsS "$API/answers/question/$Q/count"
```

Expect the edited text and count `1` on a new question. For an invalid request, try the following. Expect HTTP 400.

```bash
curl -i "$API/answers" -H "$JSON" -d '{"content":"short"}' 
```

**Deletion caveat.** `deleteById` completes without a value. The following `switchIfEmpty` can report an error even after deletion. The controller then returns 404. Keep the answer for now. Stop Spring.

<a id="s8"></a>

## Step 8 · Add the supplied like model and contract

### 26 · Like.java

A target type tells you which collection owns the target ID. These are possible references, not two mandatory links.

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
                             |
             +---------------+---------------+
             |                               |
        QUESTION or                       ANSWER
             v                               v
+------------------------+      +------------------------+
|        Question        |      |         Answer         |
+------------------------+      +------------------------+
| - String id            |      | - String id            |
| - String title         |      | - String content       |
+------------------------+      +------------------------+
| + getId()              |      | + getId()              |
+------------------------+      +------------------------+
```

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

### 27 · LikeRequestDTO.java

Carry the target and a Boolean vote. The class contains no user ID.

```text
+----------------------+
|    LikeRequestDTO    |
+----------------------+
| - String targetId    |
| - String targetType  |
| - Boolean isLike     |
+----------------------+
           |
       describes
           |
           v
+----------------------+
|         Like         |
+----------------------+
| - String id          |
| - String targetId    |
+----------------------+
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

### 28 · LikeResponseDTO.java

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
              |
         fields from
              |
              v
   +----------------------+
   |         Like         |
   +----------------------+
   | - String id          |
   | - String targetId    |
   +----------------------+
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

### 29 · LikeRepository.java

The repository currently inherits basic Mongo operations.

```text
                 +----------------------+
                 |    LikeRepository    |
                 +----------------------+
                 | + save(like)         |
                 | + findById(id)       |
                 +----------------------+
                             |
              +--------------+----------------+
              |                               |
           extends                         manages
              v                               v
+--------------------------+      +----------------------+
| ReactiveMongoRepository  |      |         Like         |
+--------------------------+      +----------------------+
| + findById(id)           |      | - String id          |
+--------------------------+      | - String targetId    |
                                  +----------------------+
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

### 30 · ILikeService.java

Stop at this interface. The export contains no implementation or HTTP controller for likes. Comments and tag support are course exercises.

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
            +-----------------------+-----------------------+
            |                                               |
         accepts                                          emits
            v                                               v
+----------------------+                        +----------------------+
|    LikeRequestDTO    |                        |   LikeResponseDTO    |
+----------------------+                        +----------------------+
| - String targetId    |                        | - String id          |
| - String targetType  |                        | - String targetId    |
+----------------------+                        +----------------------+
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

```bash
./gradlew classes
```

<a id="s9"></a>

## Step 9 · Run the supplied test and Docker image

### 31 · QuoraAppApplicationTests.java

This context test checks Spring startup. Keep the three backing services running. The cURL sequence above checks actual API behavior.

```text
+--------------------------+
| QuoraAppApplicationTests |
+--------------------------+
| ~ contextLoads() : void  |
+--------------------------+
             |
           loads
             |
             v
 +------------------------+
 |  QuoraAppApplication   |
 +------------------------+
 | + main(String[] args)  |
 +------------------------+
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

```bash
docker compose up -d --wait mongo elastic kafka
./gradlew clean test bootJar
```

Expect `BUILD SUCCESSFUL`. The test report is `build/reports/tests/test/index.html`. Save the original Dockerfile at the project root. Keep `gradlew` in LF format.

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

```bash
docker compose --profile app up -d --build app
docker compose logs --tail=30 app
# After startup
curl -fsS http://localhost:8080/actuator/health/readiness
curl -fsS "$API/answers/question/$Q" | jq
```

The app now runs in Docker. Compose supplies the service names for Mongo, Kafka and Elasticsearch. The same question and answer remain available.

```bash
# When finished locally. Named data volumes remain.
docker compose --profile app down
```

<a id="s10"></a>

## Step 10 · Deploy the course manifests in a lab cluster

This optional step assumes an existing AKS lab, a private ACR the cluster can pull from, Azure CLI, Docker Buildx, kubectl and Linux amd64 nodes. Azure resources can incur charges. Use an isolated namespace with synthetic data.

```text
Docker image --> ACR --> Deployment <-- HPA
                             |
                          app pods
                        /    |    \
                    Mongo  Kafka  Elasticsearch

Redis is a separate course deployment.
The supplied Java application does not call it.
```

### Publish the image

Replace the registry name with your own. Check the subscription and cluster before pushing.

```bash
az account show --query name
kubectl config current-context
kubectl get nodes
ACR=yourregistryname
az acr login --name "$ACR"
LOGIN=$(az acr show -n "$ACR" --query loginServer -o tsv)
IMAGE="$LOGIN/quora-app:course-$(date +%s)"
test -n "$LOGIN" && docker buildx build --platform linux/amd64 -t "$IMAGE" --push .
```

### Create the namespace and dependencies

Save each file, then apply it. Course folders 01–04 contain standalone Kubernetes examples. The Quora deployment starts with 00 and continues at 05.

### Namespace

**`k8s/00-namespace/namespace.yaml`**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: quora 
  labels:
    app.kubernetes.io/part-of: quora-platform
```

```bash
kubectl apply -f k8s/00-namespace/namespace.yaml
```

### Redis · optional and unused by Java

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

```bash
kubectl apply -f k8s/05-redis/redis.yaml
```

### Kafka · single broker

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

For one broker, set the consumer offsets replication factor to 1 in the running deployment. The original manifest above stays intact.

```bash
kubectl apply -f k8s/06-kafka/kafka.yaml
kubectl -n quora set env deployment/kafka KAFKA_CFG_OFFSETS_TOPIC_REPLICATION_FACTOR=1
```

### MongoDB · requires a default storage class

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

```bash
kubectl apply -f k8s/07-mongo/mongo.yaml
```

### Elasticsearch · single node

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

```bash
kubectl apply -f k8s/08-elasticsearch/elasticsearch.yaml
```

Wait for the databases and broker. Check image availability if Kafka shows `ImagePullBackOff`. The course references a legacy image.

```bash
kubectl -n quora get pods,pvc
for d in kafka mongodb elasticsearch; do
  kubectl -n quora rollout status deployment/$d --timeout=6m
done
kubectl -n quora exec deployment/kafka -- \
  /opt/bitnami/kafka/bin/kafka-topics.sh --bootstrap-server kafka-service:9092 \
  --create --if-not-exists --topic view-count-topic --partitions 3 --replication-factor 1
```

### Deploy the application

Save the original manifest. It contains a sample image and a public load balancer. Use the command below to substitute your image and a private ClusterIP in the applied copy. Keep the source file unchanged.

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

```bash
test -n "$IMAGE" && sed -e "s|demoquoraacr.azurecr.io/quora-app:v2|$IMAGE|" \
  -e 's/type: LoadBalancer/type: ClusterIP/' k8s/09-app/app.yaml | kubectl apply -f -
kubectl -n quora rollout status deployment/quora-app --timeout=7m
kubectl -n quora port-forward svc/quora-app-service 8081:80
```

In another shell run `curl -fsS http://localhost:8081/actuator/health/readiness`. Repeat step 6 with `API=http://localhost:8081/api`. The cluster has a separate database. Use fresh IDs.

### Apply the autoscaler

The HPA targets the app deployment. At 250m requested CPU, the 40% target is 100m average per pod.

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

```bash
kubectl apply -f k8s/09-app/hpa.yaml
kubectl -n quora top pods
kubectl -n quora get hpa
```

Expect a range of 2–6 replicas. Unknown CPU values require checking the metrics API. Stop port forwarding with Ctrl+C. Review and remove only resources created for this lab. Stopping the terminal does not stop Azure billing.
