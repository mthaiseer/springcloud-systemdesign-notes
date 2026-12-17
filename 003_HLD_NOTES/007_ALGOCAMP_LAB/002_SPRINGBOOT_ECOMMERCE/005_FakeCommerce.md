# 005 · FakeCommerce | Build from the database up

| Phase | Steps |
|---|---|
| Design | [1 Project setup](#step-1-project-setup) · [2 Class relationships](#step-2-class-relationships) · [3 Use cases](#step-3-use-cases) |
| Data | [4 Entities](#step-4-entities) · [5 Repositories](#step-5-repositories) · [6 DTOs](#step-6-dtos) |
| Application | [7 Adapters and cache](#step-7-adapters-and-cache) · [8 Services](#step-8-services) · [9 Controllers](#step-9-controllers) |
| Verify | [10 Integration tests](#step-10-integration-tests) · [11 Docker dependencies](#step-11-docker-dependencies) · [12 Local API](#step-12-local-api) |
| Deploy | [13 Docker image](#step-13-docker-image) · [14 Kubernetes](#step-14-kubernetes) |

## Step 1 Project setup

**Java 21 · Spring Boot 4.0.2 · Gradle 8.14.3 · Windows CMD**

Create an empty `FakeCommerce` folder. Set the IntelliJ project SDK and Gradle JVM to Java 21. Run commands from the project root.

### Project tree

Numbers in brackets show when to create each file. [Jump to Gradle](#gradle).

```text
FakeCommerce/
├── gradle/
│   └── wrapper/
│       ├── gradle-wrapper.jar  [1]
│       └── gradle-wrapper.properties  [1]
├── k8s/
│   ├── 01-data.yaml  [14]
│   └── 02-shop.yaml  [14]
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/FakeCommerce/
│   │   │       ├── adapters/
│   │   │       │   ├── OrderAdapter.java  [7]
│   │   │       │   └── ReviewAdapter.java  [7]
│   │   │       ├── config/
│   │   │       │   └── JpaAuditingConfig.java  [4]
│   │   │       ├── controllers/
│   │   │       │   ├── CategoryController.java  [9]
│   │   │       │   ├── OrderController.java  [9]
│   │   │       │   ├── ProductController.java  [9]
│   │   │       │   └── ReviewController.java  [9]
│   │   │       ├── dtos/
│   │   │       │   ├── CreateCategoryRequestDto.java  [6]
│   │   │       │   ├── CreateOrderRequestDTO.java  [6]
│   │   │       │   ├── CreateProductRequestDto.java  [6]
│   │   │       │   ├── GetOrderResponseDto.java  [6]
│   │   │       │   ├── GetOrderSummaryResponseDto.java  [6]
│   │   │       │   ├── GetProductResponseDto.java  [6]
│   │   │       │   ├── GetProductWithDetailsResponseDto.java  [6]
│   │   │       │   ├── GetReviewResponseDto.java  [6]
│   │   │       │   ├── OrderItemAction.java  [6]
│   │   │       │   ├── OrderItemActionDto.java  [6]
│   │   │       │   ├── OrderItemRequestDto.java  [6]
│   │   │       │   ├── OrderItemResponseDto.java  [6]
│   │   │       │   └── UpdateOrderRequestDto.java  [6]
│   │   │       ├── exceptions/
│   │   │       │   ├── BadRequestException.java  [8]
│   │   │       │   ├── GlobalExceptionHandler.java  [9]
│   │   │       │   ├── ResourceDeletionException.java  [8]
│   │   │       │   └── ResourceNotFoundException.java  [8]
│   │   │       ├── repositories/
│   │   │       │   ├── CategoryRepository.java  [5]
│   │   │       │   ├── OrderproductsRepository.java  [5]
│   │   │       │   ├── OrderRespository.java  [5]
│   │   │       │   ├── ProductRepository.java  [5]
│   │   │       │   └── ReviewRepository.java  [5]
│   │   │       ├── schema/
│   │   │       │   ├── BaseEntity.java  [4]
│   │   │       │   ├── Category.java  [4]
│   │   │       │   ├── Order.java  [4]
│   │   │       │   ├── OrderProducts.java  [4]
│   │   │       │   ├── OrderStatus.java  [4]
│   │   │       │   ├── Product.java  [4]
│   │   │       │   └── Review.java  [4]
│   │   │       ├── services/
│   │   │       │   ├── cache/
│   │   │       │   │   └── ProductRedisCache.java  [7]
│   │   │       │   ├── CategoryService.java  [8]
│   │   │       │   ├── OrderService.java  [8]
│   │   │       │   ├── ProductService.java  [8]
│   │   │       │   └── ReviewService.java  [8]
│   │   │       ├── utils/
│   │   │       │   └── ApiResponse.java  [6]
│   │   │       └── FakeCommerceApplication.java  [1]
│   │   └── resources/
│   │       ├── db/
│   │       │   └── migration/
│   │       │       ├── V1__init_schema.sql  [4]
│   │       │       ├── V2__update_rating_to_decimal.sql  [4]
│   │       │       ├── V3__add_reviews_table.sql  [4]
│   │       │       └── V4__add_product_price_index.sql  [4]
│   │       └── application.yml  [11]
│   └── test/
│       ├── java/
│       │   └── com/example/FakeCommerce/
│       │       ├── config/
│       │       │   └── TestJpaConfig.java  [5]
│       │       ├── controllers/
│       │       │   └── CategoryControllerTest.java  [9]
│       │       ├── integration/
│       │       │   ├── EcomFlowIntegrationTest.java  [10]
│       │       │   └── FlywayMySqlTest.java  [11]
│       │       ├── repositories/
│       │       │   ├── CategoryRepositoryTest.java  [5]
│       │       │   ├── OrderProductsRepositoryTest.java  [5]
│       │       │   ├── OrderRepositoryTest.java  [5]
│       │       │   ├── ProductRepositoryTest.java  [5]
│       │       │   └── ReviewRepositoryTest.java  [5]
│       │       ├── services/
│       │       │   ├── CategoryServiceTest.java  [8]
│       │       │   ├── OrderServiceTest.java  [8]
│       │       │   ├── ProductServiceTest.java  [8]
│       │       │   └── ReviewServiceTest.java  [8]
│       │       ├── ApplicationStartupTest.java  [1]
│       │       ├── ErrorMappingTest.java  [9]
│       │       └── JavaRuntimeTest.java  [1]
│       └── resources/
│           └── application.yml  [1]
├── .dockerignore  [13]
├── build.gradle  [1]
├── docker-compose.yml  [11]
├── Dockerfile  [13]
├── gradlew  [1]
├── gradlew.bat  [1]
└── settings.gradle  [1]
```

### Gradle

**`settings.gradle`**

```groovy
rootProject.name = 'FakeCommerce'
```

**`build.gradle`**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.2'
    id 'io.spring.dependency-management' version '1.1.7'
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }
}
repositories { mavenCentral() }

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.springframework.boot:spring-boot-starter-flyway'
    runtimeOnly 'org.flywaydb:flyway-mysql'
    runtimeOnly 'com.mysql:mysql-connector-j'
    implementation 'org.springframework.boot:spring-boot-starter-data-redis'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-webmvc-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-data-jpa-test'
    testRuntimeOnly 'com.h2database:h2'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}

tasks.withType(JavaCompile).configureEach {
    options.compilerArgs.add('-parameters')
}

tasks.named('bootJar') { archiveFileName = 'fakecommerce.jar' }
tasks.named('test') {
    useJUnitPlatform()
    if (!project.hasProperty('mysqlIT')) {
        exclude '**/FlywayMySqlTest.class'
    }
}
```

Generate the wrapper once if `gradlew.bat` is missing.

```bat
gradle wrapper --gradle-version 8.14.3
```

```bat
gradlew.bat --version
```

### 01 · JavaRuntimeTest.java

**Added test** · Check the Java runtime used by the Gradle test worker.

```text
       +----------------------------+
       |      JavaRuntimeTest       |
       +----------------------------+
                     |
                  verifies
                     v
     +-------------------------------+
     |  Runtime.version().feature()  |
     +-------------------------------+
```

**`src/test/java/com/example/FakeCommerce/JavaRuntimeTest.java`**

```java
package com.example.FakeCommerce;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.assertEquals;

class JavaRuntimeTest {
    @Test
    void testWorkerUsesJava21() {
        assertEquals(21, Runtime.version().feature());
    }
}
```

```bat
gradlew.bat test --tests "*JavaRuntimeTest" --rerun-tasks
```

**Expected** · 1 test and zero failures.

### 02 · FakeCommerceApplication.java

The root package is the starting point for component, entity and repository scanning.

```text
+------------------------------+
|   FakeCommerceApplication    |
+------------------------------+
| + main(String[] args) : void |
+------------------------------+
               |
             starts
               |
               v
  +--------------------------+
  |    SpringApplication     |
  +--------------------------+
  | + run(...)               |
  +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/FakeCommerceApplication.java`**

```java
package com.example.FakeCommerce;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class FakeCommerceApplication {

	public static void main(String[] args) {
		SpringApplication.run(FakeCommerceApplication.class, args);
	}

}
```

### Test database

H2 runs inside the tests. Keep this configuration under `src/test`.

**`src/test/resources/application.yml`**

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password: ''
    driver-class-name: org.h2.Driver
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
  flyway:
    enabled: false
```

### 03 · ApplicationStartupTest.java

**Added test** · Load Spring with H2. MySQL verification comes in step 11.

```text
       +----------------------------+
       |   ApplicationStartupTest   |
       +----------------------------+
                     |
                  verifies
                     v
       +----------------------------+
       |  FakeCommerceApplication   |
       +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/ApplicationStartupTest.java`**

```java
package com.example.FakeCommerce;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.beans.factory.annotation.Autowired;
import javax.sql.DataSource;
import static org.junit.jupiter.api.Assertions.assertEquals;

@SpringBootTest(properties = "spring.datasource.url=jdbc:h2:mem:startup")
class ApplicationStartupTest {
    @Autowired DataSource dataSource;

    @Test
    void opensTestDatabase() throws Exception {
        try (var connection = dataSource.getConnection()) {
            assertEquals("H2", connection.getMetaData().getDatabaseProductName());
        }
    }
}
```

```bat
gradlew.bat test --tests "*ApplicationStartupTest" --rerun-tasks
```

**Expected** · 1 test and zero failures.

- [ ] **Check** · Both tests pass. Leave Docker stopped through step 10.  
Next → [2 Class relationships](#step-2-class-relationships)

## Step 2 Class relationships

### The finished model

Read each vertical line from top to bottom. **1** means exactly one parent. `0..*` means a parent can have zero or more children. `<|--` means the listed classes extend `BaseEntity`. Dots connect a field to its enum type.

```text
BaseEntity <|-- Category, Product, Order, OrderProducts, Review

+-----------------------------+          +-----------------------------+
|           Category          |          |      OrderStatus (enum)     |
+-----------------------------+          +-----------------------------+
| - String name               |          | PENDING      SHIPPED        |
+-----------------------------+          +-----------------------------+
| + getName() : String        |          | DELIVERED    CANCELLED      |
+-----------------------------+          +-----------------------------+
              | 1                                      .
              | category_id                            . type of status
              | 0..*                                   .
+-----------------------------+          +-----------------------------+
|           Product           |          |            Order            |
+-----------------------------+          +-----------------------------+
| - String title              |          | - OrderStatus status        |
| - BigDecimal price          |          |   stored as an ordinal      |
| - Category category         |          |   in orders.status          |
+-----------------------------+          +-----------------------------+
| + getCategory() : Category  |          | + getStatus() : OrderStatus |
+-----------------------------+          +-----------------------------+
   | 1               | 1                          | 1             1 |
   |                 | product_id                 | order_id        |
   |                 | 0..*                       | 0..*            |
   |         +--------------------------------------------+         |
   |         |               OrderProducts                |         |
   |         +--------------------------------------------+         |
   |         | - Product product       - Order order      |         |
   |         | - Integer quantity                         |         |
   |         +--------------------------------------------+         |
   |         | + getQuantity() : Integer                  |         |
   |         +--------------------------------------------+         |
   | product_id                                           order_id  |
   | 0..*                                                      0..* |
+----------------------------------------------------------------------+
|                                Review                                |
+----------------------------------------------------------------------+
| - Product product                        - Order order               |
| - BigDecimal rating                      - String comment            |
+----------------------------------------------------------------------+
| + getProduct() : Product                 + getOrder() : Order        |
+----------------------------------------------------------------------+
```

### Build one class at a time

| Add | What changes |
|---|---|
| [05 · BaseEntity](#05--baseentityjava) | Share IDs and timestamps. |
| [06 · Category](#06--categoryjava) | Create the first entity. |
| [07 · Product](#07--productjava) | Connect each product to one category. |
| [08 · OrderStatus](#08--orderstatusjava) | Define the possible order states. |
| [09 · Order](#09--orderjava) | Give the order a status. |
| [10 · OrderProducts](#10--orderproductsjava) | Connect orders and products through a line with quantity. |
| [11 · Review](#11--reviewjava) | Attach feedback to both an order and a product. |

### Match the diagram to the Java fields

| One side | Many side owns the reference | SQL foreign key |
|---|---|---|
| Category | `Product.category` | `products.category_id` |
| Order | `OrderProducts.order` | `order_products.order_id` |
| Product | `OrderProducts.product` | `order_products.product_id` |
| Order | `Review.order` | `reviews.order_id` |
| Product | `Review.product` | `reviews.product_id` |

The Java classes use `@ManyToOne` on the child. The parent has no `@OneToMany` collection. All five entities inherit `id` and audit fields from `BaseEntity`.

### Build order and request flow

```text
Write these layers first       Runtime calls

1  Entities                    Controller
2  Repositories                    |
3  DTOs                            v
4  Adapters and cache          Service ---> Adapter / Cache
5  Services                        |
6  Controllers                     v
                               Repository --> Database
```

The numbers show the order you write the code. At runtime the controller calls a service, which uses repositories and maps the result to a response.

## Step 3 Use cases

**Use case** · A customer orders two keyboards and one mouse, changes the order and reviews the keyboard.

| Action | Objects involved | Expected result |
|---|---|---|
| Create Electronics | Category | One category ID |
| Add keyboard and mouse | Product → Category | Two products share the category |
| Read keyboard twice | ProductService → ProductRedisCache | Miss, then hit within 60 seconds |
| Place order | Order → OrderProducts → Product | Two lines, three units |
| Change quantity | OrderItemActionDto → OrderService | Recomputed total |
| Submit review | Review → Order and Product | Both lookups find the review |
| Order a missing product | OrderService → ProductRepository | 404 and no committed order |

```text
Order 501
  +-- Keyboard 101     2 x 120 = 240
  +-- Mouse    102     1 x  40 =  40
                       -------------
                       3 units   280
```

## Step 4 Entities

### Define the database schema

Save V1–V4 now. Flyway will run them on MySQL in step 11. Until then, H2 creates temporary test tables from the entities.

Create the parent tables first, then the order lines that reference them.

**`src/main/resources/db/migration/V1__init_schema.sql`**

```sql
CREATE TABLE IF NOT EXISTS categories (
    id BIGINT NOT NULL AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6),
    deleted_at DATETIME(6),
    PRIMARY KEY (id)
);


CREATE TABLE IF NOT EXISTS products (
    id BIGINT NOT NULL AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    price DECIMAL(38, 2) NOT NULL,
    category_id BIGINT NOT NULL,
    image VARCHAR(255),
    rating VARCHAR(255),
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6),
    deleted_at DATETIME(6),
    PRIMARY KEY (id),
    CONSTRAINT fk_product_category FOREIGN KEY (category_id) REFERENCES categories (id)
);


CREATE TABLE IF NOT EXISTS orders (
    id BIGINT NOT NULL AUTO_INCREMENT,
    status SMALLINT,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6),
    deleted_at DATETIME(6),
    PRIMARY KEY (id)
);

CREATE TABLE IF NOT EXISTS order_products (
    id BIGINT NOT NULL AUTO_INCREMENT,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6),
    deleted_at DATETIME(6),
    PRIMARY KEY (id),
    CONSTRAINT fk_order_product FOREIGN KEY (order_id) REFERENCES orders (id),
    CONSTRAINT fk_product_order FOREIGN KEY (product_id) REFERENCES products (id)
);
```

Convert product ratings to a required decimal before inserting products.

**`src/main/resources/db/migration/V2__update_rating_to_decimal.sql`**

```sql
ALTER TABLE products MODIFY COLUMN rating DECIMAL(3, 1) NOT NULL;
```

Link a review to an order and a product.

**`src/main/resources/db/migration/V3__add_reviews_table.sql`**

```sql
CREATE TABLE IF NOT EXISTS reviews (
    id BIGINT NOT NULL AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    order_id BIGINT NOT NULL,
    rating DECIMAL(3, 1) NOT NULL,
    comment TEXT,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6),
    deleted_at DATETIME(6),
    PRIMARY KEY (id),
    CONSTRAINT fk_review_product FOREIGN KEY (product_id) REFERENCES products (id),
    CONSTRAINT fk_review_order FOREIGN KEY (order_id) REFERENCES orders (id)
);
```

Index price for range queries.

**`src/main/resources/db/migration/V4__add_product_price_index.sql`**

```sql
CREATE INDEX idx_product_price ON products (price);
```

### Map the shared fields and entities

### 04 · JpaAuditingConfig.java

Enable Spring Data to populate creation and modification times.

```text
+--------------------------+
|    JpaAuditingConfig     |
+--------------------------+
| @EnableJpaAuditing       |
+--------------------------+
             |
      enables auditing
             |
             v
+--------------------------+
|  AuditingEntityListener  |
+--------------------------+
| + touchForCreate(...)    |
+--------------------------+
```

**`src/main/java/com/example/FakeCommerce/config/JpaAuditingConfig.java`**

```java
package com.example.FakeCommerce.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@Configuration
@EnableJpaAuditing
public class JpaAuditingConfig {
    
}
```

### 05 · BaseEntity.java

Every entity inherits these columns. A mapped superclass has no table of its own.

```text
+----------------------------------+
|            BaseEntity            |
+----------------------------------+
| - Long id                        |
| - LocalDateTime createdAt        |
| - LocalDateTime updatedAt        |
| - LocalDateTime deletedAt        |
+----------------------------------+
| + getId() : Long                 |
| + getCreatedAt() : LocalDateTime |
| + getUpdatedAt() : LocalDateTime |
+----------------------------------+
                 |
           listened to by
                 |
                 v
    +--------------------------+
    |  AuditingEntityListener  |
    +--------------------------+
    | + touchForCreate(...)    |
    +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/schema/BaseEntity.java`**

```java
package com.example.FakeCommerce.schema;

import java.time.LocalDateTime;

import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;

import jakarta.persistence.Column;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.MappedSuperclass;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;
import lombok.Data;

@Data
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public class BaseEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY) // auto-increment specially for mysql
    private Long id; 


    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @Column(name = "deleted_at")
    private LocalDateTime deletedAt;
}
```

### 06 · Category.java

Start with the parent. Deletion sets deleted_at and normal reads skip that row.

```text
BaseEntity <|-- Category

+-----------------------------+
|           Category          |
+-----------------------------+
| - String name               |
+-----------------------------+
| + getName() : String        |
+-----------------------------+
```

**Try it mentally.** Electronics (`10`) has zero products. Its ID and timestamps come from `BaseEntity`.

**`src/main/java/com/example/FakeCommerce/schema/Category.java`**

```java
package com.example.FakeCommerce.schema;


import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import org.hibernate.annotations.Collate;
import org.hibernate.annotations.SQLDelete;
import org.hibernate.annotations.SQLRestriction;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Table;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
@Entity
@Table(name = "categories")
@SQLDelete(sql = "UPDATE categories SET deleted_at = CURRENT_TIMESTAMP WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class Category extends BaseEntity {

    @Column(nullable = false)
    private String name;
    
}
```

### 07 · Product.java

Many products can share one category. Product owns the join column. Category needs no collection for this direction.

**Fix** · Exclude the lazy category from direct JSON serialization. The details DTO exposes its name.

```text
BaseEntity <|-- Category, Product

+-----------------------------+
|           Category          |
+-----------------------------+
| - String name               |
+-----------------------------+
| + getName() : String        |
+-----------------------------+
              | 1
              | category_id
              | 0..*
+-----------------------------+
|           Product           |
+-----------------------------+
| - String title              |
| - BigDecimal price          |
| - Category category         |
+-----------------------------+
| + getCategory() : Category  |
+-----------------------------+
```

**First association.** Keyboard (`101`) and Mouse (`102`) both store `category_id = 10`. Follow either product back to Electronics.

**`src/main/java/com/example/FakeCommerce/schema/Product.java`**

```java
package com.example.FakeCommerce.schema;

import java.math.BigDecimal;

import org.hibernate.annotations.SQLDelete;
import org.hibernate.annotations.SQLRestriction;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.Index;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;


@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
@Entity
// @Table(name = "products", indexes = {
//     @Index(name = "idx_product_price", columnList = "price"),
//     @Index(name = "idx_product_price_rating", columnList = "price, rating")
// })
@Table(name = "products")
@SQLDelete(sql = "UPDATE products SET deleted_at = CURRENT_TIMESTAMP WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class Product extends BaseEntity {

    @Column(nullable = false)
    private String title;

    @Column(columnDefinition = "TEXT")
    private String description;

    @Column(nullable = false)
    private BigDecimal price;

    @ManyToOne(fetch = FetchType.LAZY) // ManyToOne can be read as Many Products can have One Category
    @JoinColumn(name = "category_id", nullable = false)
    @com.fasterxml.jackson.annotation.JsonIgnore
    private Category category;

    private String image;
    
    @Column(nullable = false)
    private BigDecimal rating;
}
```

### 08 · OrderStatus.java

The first constant is PENDING. Existing rows depend on the ordinal positions.

```text
BaseEntity <|-- Category, Product

+-----------------------------+          +-----------------------------+
|           Category          |          |      OrderStatus (enum)     |
+-----------------------------+          +-----------------------------+
| - String name               |          | PENDING      SHIPPED        |
+-----------------------------+          +-----------------------------+
| + getName() : String        |          | DELIVERED    CANCELLED      |
+-----------------------------+          +-----------------------------+
              | 1
              | category_id
              | 0..*
+-----------------------------+
|           Product           |
+-----------------------------+
| - String title              |
| - BigDecimal price          |
| - Category category         |
+-----------------------------+
| + getCategory() : Category  |
+-----------------------------+
```

**Enum only.** `PENDING` has ordinal `0`. The next class will use it as a field type.

**`src/main/java/com/example/FakeCommerce/schema/OrderStatus.java`**

```java
package com.example.FakeCommerce.schema;

public enum OrderStatus {
    PENDING,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

### 09 · Order.java

Save the header before assembling the lines.

**Fix** · Map the ordinal explicitly to the SMALLINT in V1. Keep the enum order stable.

```text
BaseEntity <|-- Category, Product, Order

+-----------------------------+          +-----------------------------+
|           Category          |          |      OrderStatus (enum)     |
+-----------------------------+          +-----------------------------+
| - String name               |          | PENDING      SHIPPED        |
+-----------------------------+          +-----------------------------+
| + getName() : String        |          | DELIVERED    CANCELLED      |
+-----------------------------+          +-----------------------------+
              | 1                                      .
              | category_id                            . type of status
              | 0..*                                   .
+-----------------------------+          +-----------------------------+
|           Product           |          |            Order            |
+-----------------------------+          +-----------------------------+
| - String title              |          | - OrderStatus status        |
| - BigDecimal price          |          |   stored as an ordinal      |
| - Category category         |          |   in orders.status          |
+-----------------------------+          +-----------------------------+
| + getCategory() : Category  |          | + getStatus() : OrderStatus |
+-----------------------------+          +-----------------------------+
```

**Order 501** starts as `PENDING`. There is still no link to Keyboard or Mouse.

**`src/main/java/com/example/FakeCommerce/schema/Order.java`**

```java
package com.example.FakeCommerce.schema;

import java.util.List;

import org.hibernate.annotations.SQLDelete;
import org.hibernate.annotations.SQLRestriction;

import jakarta.persistence.Entity;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.JoinTable;
import jakarta.persistence.ManyToMany;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.Builder;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Entity
@Builder
@Table(name = "orders")
@SQLDelete(sql = "UPDATE orders SET deleted_at = CURRENT_TIMESTAMP WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class Order extends BaseEntity {

    @jakarta.persistence.Enumerated(jakarta.persistence.EnumType.ORDINAL)
    @org.hibernate.annotations.JdbcTypeCode(java.sql.Types.SMALLINT)
    private OrderStatus status;

}
```

### 10 · OrderProducts.java

Each row points to exactly one order and one product. The two ManyToOne mappings own both foreign keys.

```text
BaseEntity <|-- Category, Product, Order, OrderProducts

+-----------------------------+          +-----------------------------+
|           Category          |          |      OrderStatus (enum)     |
+-----------------------------+          +-----------------------------+
| - String name               |          | PENDING      SHIPPED        |
+-----------------------------+          +-----------------------------+
| + getName() : String        |          | DELIVERED    CANCELLED      |
+-----------------------------+          +-----------------------------+
              | 1                                      .
              | category_id                            . type of status
              | 0..*                                   .
+-----------------------------+          +-----------------------------+
|           Product           |          |            Order            |
+-----------------------------+          +-----------------------------+
| - String title              |          | - OrderStatus status        |
| - BigDecimal price          |          |   stored as an ordinal      |
| - Category category         |          |   in orders.status          |
+-----------------------------+          +-----------------------------+
| + getCategory() : Category  |          | + getStatus() : OrderStatus |
+-----------------------------+          +-----------------------------+
                     | 1                          | 1
                     | product_id                 | order_id
                     | 0..*                       | 0..*
             +--------------------------------------------+
             |               OrderProducts                |
             +--------------------------------------------+
             | - Product product       - Order order      |
             | - Integer quantity                         |
             +--------------------------------------------+
             | + getQuantity() : Integer                  |
             +--------------------------------------------+
```

**Now the order and product are connected.** Each row below is one `OrderProducts` object.

| order_id | product_id | quantity |
|---:|---|---:|
| 501 | 101 · Keyboard | 2 |
| 501 | 102 · Mouse | 1 |
| 502 | 101 · Keyboard | 4 |

Order 501 has two lines and three units. Keyboard 101 appears in two orders. Together these two one-to-many relationships give **many-to-many** between orders and products.

**`src/main/java/com/example/FakeCommerce/schema/OrderProducts.java`**

```java
package com.example.FakeCommerce.schema;

import org.hibernate.annotations.SQLDelete;
import org.hibernate.annotations.SQLRestriction;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.Builder;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Entity
@Builder
@Table(name = "order_products")
@SQLDelete(sql = "UPDATE order_products SET deleted_at = CURRENT_TIMESTAMP WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class OrderProducts extends BaseEntity {


    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;


    @Column(nullable = false)
    private Integer quantity;
    
}
```

### 11 · Review.java

Two foreign keys enforce that both parents exist. They do not prove the product belongs to the order.

**Fix** · Map comment to TEXT as declared in V3.

```text
BaseEntity <|-- Category, Product, Order, OrderProducts, Review

+-----------------------------+          +-----------------------------+
|           Category          |          |      OrderStatus (enum)     |
+-----------------------------+          +-----------------------------+
| - String name               |          | PENDING      SHIPPED        |
+-----------------------------+          +-----------------------------+
| + getName() : String        |          | DELIVERED    CANCELLED      |
+-----------------------------+          +-----------------------------+
              | 1                                      .
              | category_id                            . type of status
              | 0..*                                   .
+-----------------------------+          +-----------------------------+
|           Product           |          |            Order            |
+-----------------------------+          +-----------------------------+
| - String title              |          | - OrderStatus status        |
| - BigDecimal price          |          |   stored as an ordinal      |
| - Category category         |          |   in orders.status          |
+-----------------------------+          +-----------------------------+
| + getCategory() : Category  |          | + getStatus() : OrderStatus |
+-----------------------------+          +-----------------------------+
   | 1               | 1                          | 1             1 |
   |                 | product_id                 | order_id        |
   |                 | 0..*                       | 0..*            |
   |         +--------------------------------------------+         |
   |         |               OrderProducts                |         |
   |         +--------------------------------------------+         |
   |         | - Product product       - Order order      |         |
   |         | - Integer quantity                         |         |
   |         +--------------------------------------------+         |
   |         | + getQuantity() : Integer                  |         |
   |         +--------------------------------------------+         |
   | product_id                                           order_id  |
   | 0..*                                                      0..* |
+----------------------------------------------------------------------+
|                                Review                                |
+----------------------------------------------------------------------+
| - Product product                        - Order order               |
| - BigDecimal rating                      - String comment            |
+----------------------------------------------------------------------+
| + getProduct() : Product                 + getOrder() : Order        |
+----------------------------------------------------------------------+
```

**Follow the outer lines.** Review `901` stores `product_id = 101` and `order_id = 501`. The inner lines still represent the items purchased.

**Check your understanding.** Could order 502 receive a review for Mouse 102? Both IDs exist, so the two foreign keys allow it. To enforce verified purchases, check for the pair `(502, 102)` in `order_products`. It is missing in the example above.

**`src/main/java/com/example/FakeCommerce/schema/Review.java`**

```java
package com.example.FakeCommerce.schema;

import java.math.BigDecimal;


import org.hibernate.annotations.SQLDelete;
import org.hibernate.annotations.SQLRestriction;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
@Entity
@Table(name = "reviews")
@SQLDelete(sql = "UPDATE reviews SET deleted_at = CURRENT_TIMESTAMP WHERE id = ?")
@SQLRestriction("deleted_at IS NULL")
public class Review extends BaseEntity {

    @Column(columnDefinition = "TEXT")
    private String comment;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(nullable = false)
    private BigDecimal rating;

}
```

```bat
gradlew.bat test --tests "*ApplicationStartupTest" --rerun-tasks
```

- [ ] **Check** · The JPA context starts with all five entities on H2. This does not yet verify the MySQL schema.  
Next → [5 Repositories](#step-5-repositories)

## Step 5 Repositories

Each repository is followed by its persistence test. Keep the course spellings `OrderRespository` and `OrderproductsRepository`.

### 12 · TestJpaConfig.java

Each repository test imports this configuration for audit timestamps.

**Fix** · Use @TestConfiguration to prevent a second auditing configuration in the full test context.

```text
+--------------------------+
|      TestJpaConfig       |
+--------------------------+
| @EnableJpaAuditing       |
+--------------------------+
             |
      enables auditing
             |
             v
+--------------------------+
|  AuditingEntityListener  |
+--------------------------+
| + touchForCreate(...)    |
+--------------------------+
```

**`src/test/java/com/example/FakeCommerce/config/TestJpaConfig.java`**

```java
package com.example.FakeCommerce.config;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@TestConfiguration 
@EnableJpaAuditing
public class TestJpaConfig {
    
}
```

### 13 · CategoryRepository.java

JpaRepository supplies save, findAll and findById.

```text
           +------------------------------------------+
           |            CategoryRepository            |
           +------------------------------------------+
           | + findById(Long id) : Optional<Category> |
           | + findAll() : List<Category>             |
           +------------------------------------------+
                                 |
                +----------------+------------------+
                |                                   |
             extends                             manages
                |                                   |
                v                                   v
+------------------------------+      +--------------------------+
|        JpaRepository         |      |         Category         |
+------------------------------+      +--------------------------+
| + findById(id) : Optional<T> |      | - String name            |
+------------------------------+      +--------------------------+
                                      | + getName() : String     |
                                      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/repositories/CategoryRepository.java`**

```java
package com.example.FakeCommerce.repositories;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.FakeCommerce.schema.Category;

@Repository
public interface CategoryRepository extends JpaRepository<Category, Long> {
    
}
```

### 14 · CategoryRepositoryTest.java

Persist a fixture and check how the Category mapping behaves after a database operation.

```text
         +------------------------------------------------+
         |             CategoryRepositoryTest             |
         +------------------------------------------------+
         | - TestEntityManager testEntityManager          |
         | - CategoryRepository categoryRepository        |
         | - Category category1                           |
         | - Category category2                           |
         +------------------------------------------------+
         | ~ findAll_returnsAllCategories() : void        |
         | ~ findById_whenFound_returnsCategory() : void  |
         +------------------------------------------------+
                                  |
                +-----------------+------------------+
                |                                    |
              tests                            arranges with
                |                                    |
                v                                    v
+------------------------------+      +----------------------------+
|      CategoryRepository      |      |     TestEntityManager      |
+------------------------------+      +----------------------------+
| + findAll() : List<Category> |      | + persistAndFlush(entity)  |
+------------------------------+      +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/repositories/CategoryRepositoryTest.java`**

```java
package com.example.FakeCommerce.repositories;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;
import org.springframework.boot.jpa.test.autoconfigure.TestEntityManager;
import org.springframework.context.annotation.Import;

import com.example.FakeCommerce.config.TestJpaConfig;
import com.example.FakeCommerce.schema.Category;

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY)
@Import(TestJpaConfig.class)
public class CategoryRepositoryTest {

    @Autowired
    private TestEntityManager testEntityManager;

    @Autowired
    private CategoryRepository categoryRepository;

    private Category category1;
    private Category category2;

    @BeforeEach
    void setUp() {
        category1 = Category.builder().name("Electronics").build();
        category2 = Category.builder().name("Clothing").build();

        testEntityManager.persistAndFlush(category1);
        testEntityManager.persistAndFlush(category2);

        testEntityManager.clear();
    }

    @Test
    void findAll_returnsAllCategories() {
        List<Category> result = categoryRepository.findAll();

        assertEquals(2, result.size());
    }

    @Test
    void findById_whenFound_returnsCategory() {
        Optional<Category> result = categoryRepository.findById(category1.getId());

        assertTrue(result.isPresent());
        assertEquals("Electronics", result.get().getName());
    }

    @Test
    void findById_whenNotFound_returnsEmpty() {
        Optional<Category> result = categoryRepository.findById(999L);

        assertFalse(result.isPresent());
    }

    @Test
    void save_persistsCategory() {
        Category newCategory = Category.builder().name("Books").build();

        Category saved = categoryRepository.save(newCategory);

        assertEquals("Books", saved.getName());
        assertTrue(saved.getId() > 0);
    }

    @Test
    void delete_softDeletesCategory() {
        categoryRepository.deleteById(category1.getId());
        testEntityManager.flush();
        testEntityManager.clear();

        Optional<Category> result = categoryRepository.findById(category1.getId());

        assertFalse(result.isPresent());
    }
}
```

```bat
gradlew.bat test --tests "*CategoryRepositoryTest" --rerun-tasks
```

**Expected** · 5 tests and zero failures.

### 15 · ProductRepository.java

Use the category name for search. The details query fetches the category in the same SQL statement.

**Fix** · Query category.name through the association. V1 stores category_id, so a direct category string comparison fails.

```text
    +--------------------------------------------------------+
    |                   ProductRepository                    |
    +--------------------------------------------------------+
    | + findByCategory(String category) : List<Product>      |
    | + findAllCategories() : List<String>                   |
    | + findProductWithDetailsById(Long id) : List<Product>  |
    +--------------------------------------------------------+
                                 |
                +----------------+------------------+
                |                                   |
             extends                             manages
                |                                   |
                v                                   v
+------------------------------+      +--------------------------+
|        JpaRepository         |      |         Product          |
+------------------------------+      +--------------------------+
| + findById(id) : Optional<T> |      | - String title           |
+------------------------------+      | - BigDecimal price       |
                                      +--------------------------+
                                      | + getTitle() : String    |
                                      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/repositories/ProductRepository.java`**

```java
package com.example.FakeCommerce.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import com.example.FakeCommerce.schema.Product;

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    
    @Query("select p from Product p join fetch p.category c where c.name = :category")
    List<Product> findByCategory(String category);

    @Query("select distinct c.name from Product p join p.category c")
    List<String> findAllCategories();


    @Query("SELECT p FROM Product p JOIN FETCH p.category WHERE p.id = :id")
    List<Product> findProductWithDetailsById(Long id);
}
```

### 16 · ProductRepositoryTest.java

Persist a fixture and check how the Product mapping behaves after a database operation.

```text
+------------------------------------------------------------------------+
|                         ProductRepositoryTest                          |
+------------------------------------------------------------------------+
| - TestEntityManager testEntityManager                                  |
| - ProductRepository productRepository                                  |
| - Category category                                                    |
| - Product product                                                      |
+------------------------------------------------------------------------+
| ~ findProductWithDetailsById_whenFound_returnsProductWith...() : void  |
| + getTestEntityManager() : TestEntityManager                           |
+------------------------------------------------------------------------+
                                     |
              +----------------------+---------------------+
              |                                            |
            tests                                    arranges with
              |                                            |
              v                                            v
+--------------------------+                +----------------------------+
|    ProductRepository     |                |     TestEntityManager      |
+--------------------------+                +----------------------------+
| + findByCategory(...)    |                | + persistAndFlush(entity)  |
+--------------------------+                +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/repositories/ProductRepositoryTest.java`**

```java
package com.example.FakeCommerce.repositories;


import static org.junit.jupiter.api.Assertions.assertEquals;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;
import org.springframework.boot.jpa.test.autoconfigure.TestEntityManager;
import org.springframework.context.annotation.Import;

import com.example.FakeCommerce.config.TestJpaConfig;
import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.schema.Product;

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY)
@Import(TestJpaConfig.class)
public class ProductRepositoryTest {

    @Autowired
    private TestEntityManager testEntityManager;

    @Autowired
    private ProductRepository productRepository;

    private Category category;
    private Product product;

    @BeforeEach
    void setUp() {
        // arrange.
        category = Category.builder().name("Electronics").build();
        product = Product.builder()
            .title("Phone")
            .description("A phone")
            .price(BigDecimal.valueOf(999.0).setScale(2, RoundingMode.HALF_UP))
            .rating(BigDecimal.valueOf(4.5).setScale(2, RoundingMode.HALF_UP))
            .category(category)
            .build();

        testEntityManager.persistAndFlush(category);
        testEntityManager.persistAndFlush(product);

        testEntityManager.clear();
    }

    @Test
    void findProductWithDetailsById_whenFound_returnsProductWithCategory() {
        // act.
        List<Product> result = productRepository.findProductWithDetailsById(product.getId());

        // assert.
        assertEquals(1, result.size());
        assertEquals(category, result.get(0).getCategory());
        assertEquals(product.getTitle(), result.get(0).getTitle());
        assertEquals(product.getDescription(), result.get(0).getDescription());
        assertEquals(product.getPrice(), result.get(0).getPrice());
        assertEquals(product.getRating(), result.get(0).getRating());
        assertEquals(product.getImage(), result.get(0).getImage());
        assertEquals(product.getCategory().getName(), result.get(0).getCategory().getName());
    }

}
```

```bat
gradlew.bat test --tests "*ProductRepositoryTest" --rerun-tasks
```

**Expected** · 1 test and zero failures.

### 17 · OrderRespository.java

Keep the course spelling. This repository loads order headers.

```text
              +----------------------------------------+
              |            OrderRespository            |
              +----------------------------------------+
              | + findById(Long id) : Optional<Order>  |
              | + findAll() : List<Order>              |
              +----------------------------------------+
                                   |
                +------------------+------------------+
                |                                     |
             extends                               manages
                |                                     |
                v                                     v
+------------------------------+      +------------------------------+
|        JpaRepository         |      |            Order             |
+------------------------------+      +------------------------------+
| + findById(id) : Optional<T> |      | - OrderStatus status         |
+------------------------------+      +------------------------------+
                                      | + getStatus() : OrderStatus  |
                                      +------------------------------+
```

**`src/main/java/com/example/FakeCommerce/repositories/OrderRespository.java`**

```java
package com.example.FakeCommerce.repositories;


import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;

import com.example.FakeCommerce.schema.Order;

public interface OrderRespository extends JpaRepository<Order, Long> {

    
}
```

### 18 · OrderRepositoryTest.java

Persist a fixture and check how the Order mapping behaves after a database operation.

```text
          +--------------------------------------------+
          |            OrderRepositoryTest             |
          +--------------------------------------------+
          | - TestEntityManager testEntityManager      |
          | - OrderRespository orderRepository         |
          | - Order order1                             |
          | - Order order2                             |
          +--------------------------------------------+
          | ~ findAll_returnsAllOrders() : void        |
          | ~ findById_whenFound_returnsOrder() : void |
          +--------------------------------------------+
                                 |
               +-----------------+-----------------+
               |                                   |
             tests                           arranges with
               |                                   |
               v                                   v
+----------------------------+      +----------------------------+
|      OrderRespository      |      |     TestEntityManager      |
+----------------------------+      +----------------------------+
| + findAll() : List<Order>  |      | + persistAndFlush(entity)  |
+----------------------------+      +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/repositories/OrderRepositoryTest.java`**

```java
package com.example.FakeCommerce.repositories;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;
import org.springframework.boot.jpa.test.autoconfigure.TestEntityManager;
import org.springframework.context.annotation.Import;

import com.example.FakeCommerce.config.TestJpaConfig;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderStatus;

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY)
@Import(TestJpaConfig.class)
public class OrderRepositoryTest {

    @Autowired
    private TestEntityManager testEntityManager;

    @Autowired
    private OrderRespository orderRepository;

    private Order order1;
    private Order order2;

    @BeforeEach
    void setUp() {
        order1 = Order.builder().status(OrderStatus.PENDING).build();
        order2 = Order.builder().status(OrderStatus.SHIPPED).build();

        testEntityManager.persistAndFlush(order1);
        testEntityManager.persistAndFlush(order2);

        testEntityManager.clear();
    }

    @Test
    void findAll_returnsAllOrders() {
        List<Order> result = orderRepository.findAll();

        assertEquals(2, result.size());
    }

    @Test
    void findById_whenFound_returnsOrder() {
        Optional<Order> result = orderRepository.findById(order1.getId());

        assertTrue(result.isPresent());
        assertEquals(OrderStatus.PENDING, result.get().getStatus());
    }

    @Test
    void findById_whenNotFound_returnsEmpty() {
        Optional<Order> result = orderRepository.findById(999L);

        assertFalse(result.isPresent());
    }

    @Test
    void save_persistsOrder() {
        Order newOrder = Order.builder().status(OrderStatus.DELIVERED).build();

        Order saved = orderRepository.save(newOrder);

        assertEquals(OrderStatus.DELIVERED, saved.getStatus());
        assertTrue(saved.getId() > 0);
    }

    @Test
    void delete_softDeletesOrder() {
        orderRepository.deleteById(order1.getId());
        testEntityManager.flush();
        testEntityManager.clear();

        Optional<Order> result = orderRepository.findById(order1.getId());

        assertFalse(result.isPresent());
    }
}
```

```bat
gradlew.bat test --tests "*OrderRepositoryTest" --rerun-tasks
```

**Expected** · 5 tests and zero failures.

### 19 · OrderproductsRepository.java

The single-order path uses findByOrderId. The list path loads matching lines in one batch.

**Fix** · Fetch the product for one order or a batch of order IDs.

```text
 +--------------------------------------------------------------+
 |                   OrderproductsRepository                    |
 +--------------------------------------------------------------+
 | + findLines(...) : List<OrderProducts>                       |
 | + findByOrderId(Long orderId) : List<OrderProducts>          |
 | + findByOrderWithProduct(Order order) : List<OrderProducts>  |
 +--------------------------------------------------------------+
                                 |
                +----------------+------------------+
                |                                   |
             extends                             manages
                |                                   |
                v                                   v
+------------------------------+      +--------------------------+
|        JpaRepository         |      |      OrderProducts       |
+------------------------------+      +--------------------------+
| + findById(id) : Optional<T> |      | - Order order            |
+------------------------------+      | - Product product        |
                                      +--------------------------+
                                      | + getOrder() : Order     |
                                      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/repositories/OrderproductsRepository.java`**

```java
package com.example.FakeCommerce.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderProducts;


public interface OrderproductsRepository extends JpaRepository<OrderProducts, Long> {
    
    @Query("select line from OrderProducts line join fetch line.product where line.order.id in :ids")
    List<OrderProducts> findLines(java.util.Collection<Long> ids);

    @org.springframework.data.jpa.repository.EntityGraph(attributePaths = "product")
    List<OrderProducts> findByOrderId(Long orderId);

    @Query("SELECT op FROM OrderProducts op JOIN FETCH op.product WHERE op.order = :order")
    List<OrderProducts> findByOrderWithProduct(Order order);
    
}
```

### 20 · OrderProductsRepositoryTest.java

Persist a fixture and check how the OrderProducts mapping behaves after a database operation.

```text
  +----------------------------------------------------------+
  |               OrderProductsRepositoryTest                |
  +----------------------------------------------------------+
  | - TestEntityManager testEntityManager                    |
  | - OrderproductsRepository orderProductsRepository        |
  | - Order order1                                           |
  | - Order order2                                           |
  | - Product product1                                       |
  +----------------------------------------------------------+
  | ~ findByOrderId_returnsMatchingOrderProducts() : void    |
  | ~ findByOrderId_whenNoProducts_returnsEmptyList() : void |
  +----------------------------------------------------------+
                                |
              +-----------------+----------------+
              |                                  |
            tests                          arranges with
              |                                  |
              v                                  v
+--------------------------+      +----------------------------+
| OrderproductsRepository  |      |     TestEntityManager      |
+--------------------------+      +----------------------------+
| + findLines(...)         |      | + persistAndFlush(entity)  |
+--------------------------+      +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/repositories/OrderProductsRepositoryTest.java`**

```java
package com.example.FakeCommerce.repositories;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;
import org.springframework.boot.jpa.test.autoconfigure.TestEntityManager;
import org.springframework.context.annotation.Import;

import com.example.FakeCommerce.config.TestJpaConfig;
import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderProducts;
import com.example.FakeCommerce.schema.OrderStatus;
import com.example.FakeCommerce.schema.Product;

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY)
@Import(TestJpaConfig.class)
public class OrderProductsRepositoryTest {

    @Autowired
    private TestEntityManager testEntityManager;

    @Autowired
    private OrderproductsRepository orderProductsRepository;

    private Order order1;
    private Order order2;
    private Product product1;
    private Product product2;
    private OrderProducts orderProduct1;
    private OrderProducts orderProduct2;
    private OrderProducts orderProduct3;

    @BeforeEach
    void setUp() {
        Category category = Category.builder().name("Electronics").build();
        testEntityManager.persistAndFlush(category);

        product1 = Product.builder()
            .title("Phone")
            .description("A phone")
            .price(BigDecimal.valueOf(999.00).setScale(2, RoundingMode.HALF_UP))
            .rating(BigDecimal.valueOf(4.5).setScale(2, RoundingMode.HALF_UP))
            .category(category)
            .build();
        product2 = Product.builder()
            .title("Laptop")
            .description("A laptop")
            .price(BigDecimal.valueOf(1999.00).setScale(2, RoundingMode.HALF_UP))
            .rating(BigDecimal.valueOf(4.0).setScale(2, RoundingMode.HALF_UP))
            .category(category)
            .build();

        testEntityManager.persistAndFlush(product1);
        testEntityManager.persistAndFlush(product2);

        order1 = Order.builder().status(OrderStatus.PENDING).build();
        order2 = Order.builder().status(OrderStatus.SHIPPED).build();

        testEntityManager.persistAndFlush(order1);
        testEntityManager.persistAndFlush(order2);

        orderProduct1 = OrderProducts.builder()
            .order(order1)
            .product(product1)
            .quantity(2)
            .build();
        orderProduct2 = OrderProducts.builder()
            .order(order1)
            .product(product2)
            .quantity(1)
            .build();
        orderProduct3 = OrderProducts.builder()
            .order(order2)
            .product(product1)
            .quantity(3)
            .build();

        testEntityManager.persistAndFlush(orderProduct1);
        testEntityManager.persistAndFlush(orderProduct2);
        testEntityManager.persistAndFlush(orderProduct3);

        testEntityManager.clear();
    }

    @Test
    void findByOrderId_returnsMatchingOrderProducts() {
        List<OrderProducts> result = orderProductsRepository.findByOrderId(order1.getId());

        assertEquals(2, result.size());
        assertTrue(result.stream().allMatch(op -> op.getOrder().getId().equals(order1.getId())));
    }

    @Test
    void findByOrderId_whenNoProducts_returnsEmptyList() {
        Order emptyOrder = Order.builder().status(OrderStatus.CANCELLED).build();
        testEntityManager.persistAndFlush(emptyOrder);
        testEntityManager.clear();

        List<OrderProducts> result = orderProductsRepository.findByOrderId(emptyOrder.getId());

        assertTrue(result.isEmpty());
    }

    @Test
    void findByOrderWithProduct_returnsOrderProductsWithFetchedProduct() {
        List<OrderProducts> result = orderProductsRepository.findByOrderWithProduct(order1);

        assertEquals(2, result.size());
        assertEquals("Phone", result.stream()
            .filter(op -> op.getProduct().getId().equals(product1.getId()))
            .findFirst().get().getProduct().getTitle());
        assertEquals("Laptop", result.stream()
            .filter(op -> op.getProduct().getId().equals(product2.getId()))
            .findFirst().get().getProduct().getTitle());
    }

    @Test
    void findByOrderWithProduct_whenNoProducts_returnsEmptyList() {
        Order emptyOrder = Order.builder().status(OrderStatus.CANCELLED).build();
        testEntityManager.persistAndFlush(emptyOrder);
        testEntityManager.clear();

        List<OrderProducts> result = orderProductsRepository.findByOrderWithProduct(emptyOrder);

        assertTrue(result.isEmpty());
    }
}
```

```bat
gradlew.bat test --tests "*OrderProductsRepositoryTest" --rerun-tasks
```

**Expected** · 4 tests and zero failures.

### 21 · ReviewRepository.java

Filter by either parent ID.

```text
       +--------------------------------------------------+
       |                 ReviewRepository                 |
       +--------------------------------------------------+
       | + findByProductId(Long productId) : List<Review> |
       | + findByOrderId(Long orderId) : List<Review>     |
       +--------------------------------------------------+
                                 |
                +----------------+------------------+
                |                                   |
             extends                             manages
                |                                   |
                v                                   v
+------------------------------+      +--------------------------+
|        JpaRepository         |      |          Review          |
+------------------------------+      +--------------------------+
| + findById(id) : Optional<T> |      | - String comment         |
+------------------------------+      | - Order order            |
                                      +--------------------------+
                                      | + getOrder() : Order     |
                                      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/repositories/ReviewRepository.java`**

```java
package com.example.FakeCommerce.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.FakeCommerce.schema.Review;

@Repository
public interface ReviewRepository extends JpaRepository<Review, Long> {

    List<Review> findByProductId(Long productId);

    List<Review> findByOrderId(Long orderId);
}
```

### 22 · ReviewRepositoryTest.java

Persist a fixture and check how the Review mapping behaves after a database operation.

```text
 +------------------------------------------------------------+
 |                    ReviewRepositoryTest                    |
 +------------------------------------------------------------+
 | - TestEntityManager testEntityManager                      |
 | - ReviewRepository reviewRepository                        |
 | - Product product1                                         |
 | - Product product2                                         |
 | - Order order1                                             |
 +------------------------------------------------------------+
 | ~ findByProductId_returnsMatchingReviews() : void          |
 | ~ findByProductId_whenNoReviews_returnsEmptyList() : void  |
 +------------------------------------------------------------+
                                |
              +-----------------+----------------+
              |                                  |
            tests                          arranges with
              |                                  |
              v                                  v
+--------------------------+      +----------------------------+
|     ReviewRepository     |      |     TestEntityManager      |
+--------------------------+      +----------------------------+
| + findByProductId(...)   |      | + persistAndFlush(entity)  |
+--------------------------+      +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/repositories/ReviewRepositoryTest.java`**

```java
package com.example.FakeCommerce.repositories;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.jdbc.test.autoconfigure.AutoConfigureTestDatabase;
import org.springframework.boot.jpa.test.autoconfigure.TestEntityManager;
import org.springframework.context.annotation.Import;

import com.example.FakeCommerce.config.TestJpaConfig;
import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderStatus;
import com.example.FakeCommerce.schema.Product;
import com.example.FakeCommerce.schema.Review;

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.ANY)
@Import(TestJpaConfig.class)
public class ReviewRepositoryTest {

    @Autowired
    private TestEntityManager testEntityManager;

    @Autowired
    private ReviewRepository reviewRepository;

    private Product product1;
    private Product product2;
    private Order order1;
    private Order order2;
    private Review review1;
    private Review review2;
    private Review review3;

    @BeforeEach
    void setUp() {
        Category category = Category.builder().name("Electronics").build();
        testEntityManager.persistAndFlush(category);

        product1 = Product.builder()
            .title("Phone")
            .description("A phone")
            .price(BigDecimal.valueOf(999.00).setScale(2, RoundingMode.HALF_UP))
            .rating(BigDecimal.valueOf(4.5).setScale(2, RoundingMode.HALF_UP))
            .category(category)
            .build();
        product2 = Product.builder()
            .title("Laptop")
            .description("A laptop")
            .price(BigDecimal.valueOf(1999.00).setScale(2, RoundingMode.HALF_UP))
            .rating(BigDecimal.valueOf(4.0).setScale(2, RoundingMode.HALF_UP))
            .category(category)
            .build();

        testEntityManager.persistAndFlush(product1);
        testEntityManager.persistAndFlush(product2);

        order1 = Order.builder().status(OrderStatus.DELIVERED).build();
        order2 = Order.builder().status(OrderStatus.DELIVERED).build();

        testEntityManager.persistAndFlush(order1);
        testEntityManager.persistAndFlush(order2);

        review1 = Review.builder()
            .comment("Great phone!")
            .rating(BigDecimal.valueOf(5.0).setScale(2, RoundingMode.HALF_UP))
            .product(product1)
            .order(order1)
            .build();
        review2 = Review.builder()
            .comment("Decent phone")
            .rating(BigDecimal.valueOf(3.0).setScale(2, RoundingMode.HALF_UP))
            .product(product1)
            .order(order2)
            .build();
        review3 = Review.builder()
            .comment("Amazing laptop")
            .rating(BigDecimal.valueOf(4.5).setScale(2, RoundingMode.HALF_UP))
            .product(product2)
            .order(order1)
            .build();

        testEntityManager.persistAndFlush(review1);
        testEntityManager.persistAndFlush(review2);
        testEntityManager.persistAndFlush(review3);

        testEntityManager.clear();
    }

    @Test
    void findByProductId_returnsMatchingReviews() {
        List<Review> result = reviewRepository.findByProductId(product1.getId());

        assertEquals(2, result.size());
        assertTrue(result.stream().allMatch(r -> r.getProduct().getId().equals(product1.getId())));
    }

    @Test
    void findByProductId_whenNoReviews_returnsEmptyList() {
        Category category = Category.builder().name("Books").build();
        testEntityManager.persistAndFlush(category);

        Product productWithNoReviews = Product.builder()
            .title("Book")
            .description("A book")
            .price(BigDecimal.valueOf(19.99).setScale(2, RoundingMode.HALF_UP))
            .rating(BigDecimal.valueOf(0.0).setScale(2, RoundingMode.HALF_UP))
            .category(category)
            .build();
        testEntityManager.persistAndFlush(productWithNoReviews);
        testEntityManager.clear();

        List<Review> result = reviewRepository.findByProductId(productWithNoReviews.getId());

        assertTrue(result.isEmpty());
    }

    @Test
    void findByOrderId_returnsMatchingReviews() {
        List<Review> result = reviewRepository.findByOrderId(order1.getId());

        assertEquals(2, result.size());
        assertTrue(result.stream().allMatch(r -> r.getOrder().getId().equals(order1.getId())));
    }

    @Test
    void findByOrderId_whenNoReviews_returnsEmptyList() {
        Order orderWithNoReviews = Order.builder().status(OrderStatus.PENDING).build();
        testEntityManager.persistAndFlush(orderWithNoReviews);
        testEntityManager.clear();

        List<Review> result = reviewRepository.findByOrderId(orderWithNoReviews.getId());

        assertTrue(result.isEmpty());
    }
}
```

```bat
gradlew.bat test --tests "*ReviewRepositoryTest" --rerun-tasks
```

**Expected** · 4 tests and zero failures.

```bat
gradlew.bat test --tests "*RepositoryTest" --rerun-tasks
```

- [ ] **Check** · 19 repository tests pass across five classes.  
Next → [6 DTOs](#step-6-dtos)

## Step 6 DTOs

### Category and product data

### 23 · CreateCategoryRequestDto.java

The client supplies only the name.

```text
    +--------------------------+
    | CreateCategoryRequestDto |
    +--------------------------+
    | - String name            |
    +--------------------------+
    | + getName() : String     |
    +--------------------------+
                 |
              input to
                 |
                 v
+----------------------------------+
|         CategoryService          |
+----------------------------------+
| + createCategory(...) : Category |
+----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/CreateCategoryRequestDto.java`**

```java
package com.example.FakeCommerce.dtos;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class CreateCategoryRequestDto {
    
    private String name;
}
```

### 24 · CreateProductRequestDto.java

Send categoryId and a numeric rating. The service will look up the parent.

```text
                  +------------------------------+
                  |   CreateProductRequestDto    |
                  +------------------------------+
                  | - String title               |
                  | - String description         |
                  | - String image               |
                  | - BigDecimal price           |
                  | - Long categoryId            |
                  | - BigDecimal rating          |
                  +------------------------------+
                  | + getTitle() : String        |
                  | + getDescription() : String  |
                  | + getImage() : String        |
                  +------------------------------+
                                  |
                 +----------------+-------------------+
                 |                                    |
             input to                       categoryId identifies
                 |                                    |
                 v                                    v
+--------------------------------+      +--------------------------+
|         ProductService         |      |         Category         |
+--------------------------------+      +--------------------------+
| + createProduct(...) : Product |      | - String name            |
+--------------------------------+      +--------------------------+
                                        | + getName() : String     |
                                        +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/CreateProductRequestDto.java`**

```java
package com.example.FakeCommerce.dtos;

import java.math.BigDecimal;

import jakarta.persistence.Column;
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class CreateProductRequestDto {
    
    private String title;

    private String description;

    private String image;

    private BigDecimal price;

    private Long categoryId;

    private BigDecimal rating;
}
```

### 25 · GetProductResponseDto.java

Cache only the summary fields.

```text
                  +------------------------------+
                  |    GetProductResponseDto     |
                  +------------------------------+
                  | - Long id                    |
                  | - String title               |
                  | - String description         |
                  | - BigDecimal price           |
                  | - String image               |
                  | - BigDecimal rating          |
                  +------------------------------+
                  | + getId() : Long             |
                  | + getTitle() : String        |
                  | + getDescription() : String  |
                  +------------------------------+
                                  |
                 +----------------+-------------------+
                 |                                    |
            created by                            cached by
                 |                                    |
                 v                                    v
+--------------------------------+      +--------------------------+
|         ProductService         |      |    ProductRedisCache     |
+--------------------------------+      +--------------------------+
| + createProduct(...) : Product |      | - String KEY_SUMMARY     |
+--------------------------------+      | - Duration CACHE_TTL     |
                                        +--------------------------+
                                        | + evict(Long id) : void  |
                                        +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/GetProductResponseDto.java`**

```java
package com.example.FakeCommerce.dtos;

import java.math.BigDecimal;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.experimental.SuperBuilder;

@Data
@AllArgsConstructor
@NoArgsConstructor
@SuperBuilder
public class GetProductResponseDto {
    
    private Long id;

    private String title;

    private String description;

    private BigDecimal price;

    private String image;

    private BigDecimal rating;

}
```

### 26 · GetProductWithDetailsResponseDto.java

Extend the summary with a category name.

```text
             +----------------------------------+
             | GetProductWithDetailsResponseDto |
             +----------------------------------+
             | - String category                |
             +----------------------------------+
             | + getCategory() : String         |
             +----------------------------------+
                               |
              +----------------+----------------+
              |                                 |
           extends                     category name from
              |                                 |
              v                                 v
+--------------------------+      +--------------------------+
|  GetProductResponseDto   |      |         Category         |
+--------------------------+      +--------------------------+
| - Long id                |      | - String name            |
| - String title           |      +--------------------------+
+--------------------------+      | + getName() : String     |
| + getId() : Long         |      +--------------------------+
+--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/GetProductWithDetailsResponseDto.java`**

```java
package com.example.FakeCommerce.dtos;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.experimental.SuperBuilder;

@Data
@AllArgsConstructor
@NoArgsConstructor
@SuperBuilder
public class GetProductWithDetailsResponseDto extends GetProductResponseDto {
    
    private String category;
}
```

### Order requests

```text
CreateOrderRequestDTO             UpdateOrderRequestDto
  +-- orderItems[]                  +-- status
      +-- productId                 +-- orderItems[]
      +-- quantity                      +-- productId
                                        +-- action
                                        +-- quantity
```

### 27 · OrderItemRequestDto.java

A single line carries a product ID and quantity.

```text
+----------------------------+
|    OrderItemRequestDto     |
+----------------------------+
| - Long productId           |
| - Integer quantity         |
+----------------------------+
| + getProductId() : Long    |
| + getQuantity() : Integer  |
+----------------------------+
              |
     productId identifies
              |
              v
 +--------------------------+
 |         Product          |
 +--------------------------+
 | - String title           |
 | - BigDecimal price       |
 +--------------------------+
 | + getTitle() : String    |
 +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/OrderItemRequestDto.java`**

```java
package com.example.FakeCommerce.dtos;


import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class OrderItemRequestDto {

    private Long productId;

    private Integer quantity;
    
}
```

### 28 · CreateOrderRequestDTO.java

Collect the lines in orderItems.

```text
+------------------------------------------------+
|             CreateOrderRequestDTO              |
+------------------------------------------------+
| - List<OrderItemRequestDto> orderItems         |
+------------------------------------------------+
| + getOrderItems() : List<OrderItemRequestDto>  |
+------------------------------------------------+
                        |
                  contains 0..*
                        |
                        v
           +--------------------------+
           |   OrderItemRequestDto    |
           +--------------------------+
           | - Long productId         |
           | - Integer quantity       |
           +--------------------------+
           | + getProductId() : Long  |
           +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/CreateOrderRequestDTO.java`**

```java
package com.example.FakeCommerce.dtos;

import java.util.List;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;


@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class CreateOrderRequestDTO {

    private List<OrderItemRequestDto> orderItems;
    
}
```

### 29 · OrderItemAction.java

Choose one update operation per product in this example.

```text
+--------------------------------+
|        OrderItemAction         |
+--------------------------------+
| ADD                            |
| REMOVE                         |
| INCREMENT                      |
| DECREMENT                      |
+--------------------------------+
| + values() : OrderItemAction[] |
+--------------------------------+
                |
             used by
                |
                v
   +--------------------------+
   |    OrderItemActionDto    |
   +--------------------------+
   | - Long productId         |
   | - Integer quantity       |
   +--------------------------+
   | + getProductId() : Long  |
   +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/OrderItemAction.java`**

```java
package com.example.FakeCommerce.dtos;

public enum OrderItemAction {
    ADD,
    REMOVE,
    INCREMENT,
    DECREMENT
}
```

### 30 · OrderItemActionDto.java

Associate the operation with a product. ADD can specify quantity.

```text
                +----------------------------------+
                |        OrderItemActionDto        |
                +----------------------------------+
                | - Long productId                 |
                | - Integer quantity               |
                | - OrderItemAction action         |
                +----------------------------------+
                | + getProductId() : Long          |
                | + getQuantity() : Integer        |
                | + getAction() : OrderItemAction  |
                +----------------------------------+
                                  |
                 +----------------+-------------------+
                 |                                    |
              action                        productId identifies
                 |                                    |
                 v                                    v
+--------------------------------+      +--------------------------+
|        OrderItemAction         |      |         Product          |
+--------------------------------+      +--------------------------+
| ADD                            |      | - String title           |
| REMOVE                         |      | - BigDecimal price       |
+--------------------------------+      +--------------------------+
| + values() : OrderItemAction[] |      | + getTitle() : String    |
+--------------------------------+      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/OrderItemActionDto.java`**

```java
package com.example.FakeCommerce.dtos;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class OrderItemActionDto {
    
    private Long productId;

    private Integer quantity;

    private OrderItemAction action;
}
```

### 31 · UpdateOrderRequestDto.java

Allow an order status change, line changes or both.

```text
        +----------------------------------------------+
        |            UpdateOrderRequestDto             |
        +----------------------------------------------+
        | - OrderStatus status                         |
        | - List<OrderItemActionDto> orderItems        |
        +----------------------------------------------+
        | + getStatus() : OrderStatus                  |
        | + getOrderItems() : List<OrderItemActionDto> |
        +----------------------------------------------+
                                |
               +----------------+-----------------+
               |                                  |
        optional status                     contains 0..*
               |                                  |
               v                                  v
+----------------------------+      +--------------------------+
|        OrderStatus         |      |    OrderItemActionDto    |
+----------------------------+      +--------------------------+
| PENDING                    |      | - Long productId         |
| SHIPPED                    |      | - Integer quantity       |
+----------------------------+      +--------------------------+
| + values() : OrderStatus[] |      | + getProductId() : Long  |
+----------------------------+      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/UpdateOrderRequestDto.java`**

```java
package com.example.FakeCommerce.dtos;

import java.util.List;

import com.example.FakeCommerce.schema.OrderStatus;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class UpdateOrderRequestDto {

    private OrderStatus status;

    private List<OrderItemActionDto> orderItems;


    
}
```

### Order and review responses

### 32 · OrderItemResponseDto.java

Return product fields, quantity and subtotal.

```text
             +----------------------------------+
             |       OrderItemResponseDto       |
             +----------------------------------+
             | - Long productId                 |
             | - String productName             |
             | - BigDecimal productPrice        |
             | - String productImage            |
             | - Integer quantity               |
             | - BigDecimal subTotal            |
             +----------------------------------+
             | + getProductId() : Long          |
             | + getProductName() : String      |
             | + getProductPrice() : BigDecimal |
             +----------------------------------+
                               |
              +----------------+----------------+
              |                                 |
        quantity from                      price from
              |                                 |
              v                                 v
+--------------------------+      +--------------------------+
|      OrderProducts       |      |         Product          |
+--------------------------+      +--------------------------+
| - Order order            |      | - String title           |
| - Product product        |      | - BigDecimal price       |
+--------------------------+      +--------------------------+
| + getOrder() : Order     |      | + getTitle() : String    |
+--------------------------+      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/OrderItemResponseDto.java`**

```java
package com.example.FakeCommerce.dtos;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class OrderItemResponseDto {
    
    private Long productId;

    private String productName;

    private BigDecimal productPrice;
    
    private String productImage;

    private Integer quantity;

    private BigDecimal subTotal;
}
```

### 33 · GetOrderResponseDto.java

Return the header with its mapped lines.

```text
         +--------------------------------------------+
         |            GetOrderResponseDto             |
         +--------------------------------------------+
         | - Long id                                  |
         | - OrderStatus status                       |
         | - List<OrderItemResponseDto> items         |
         | - LocalDateTime createdAt                  |
         | - LocalDateTime updatedAt                  |
         +--------------------------------------------+
         | + getId() : Long                           |
         | + getStatus() : OrderStatus                |
         | + getItems() : List<OrderItemResponseDto>  |
         +--------------------------------------------+
                                |
               +----------------+-----------------+
               |                                  |
            status                          contains 0..*
               |                                  |
               v                                  v
+----------------------------+      +--------------------------+
|        OrderStatus         |      |   OrderItemResponseDto   |
+----------------------------+      +--------------------------+
| PENDING                    |      | - Long productId         |
| SHIPPED                    |      | - String productName     |
+----------------------------+      +--------------------------+
| + values() : OrderStatus[] |      | + getProductId() : Long  |
+----------------------------+      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/GetOrderResponseDto.java`**

```java
package com.example.FakeCommerce.dtos;

import java.time.LocalDateTime;
import java.util.List;

import com.example.FakeCommerce.schema.OrderStatus;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class GetOrderResponseDto {
    

    private Long id;

    private OrderStatus status;

    private List<OrderItemResponseDto> items;

    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;
}
```

### 34 · GetOrderSummaryResponseDto.java

Add totalItems and totalPrice to the summary.

```text
         +--------------------------------------------+
         |         GetOrderSummaryResponseDto         |
         +--------------------------------------------+
         | - Long id                                  |
         | - OrderStatus status                       |
         | - List<OrderItemResponseDto> items         |
         | - Integer totalItems                       |
         | - BigDecimal totalPrice                    |
         | - LocalDateTime createdAt                  |
         | - LocalDateTime updatedAt                  |
         +--------------------------------------------+
         | + getId() : Long                           |
         | + getStatus() : OrderStatus                |
         | + getItems() : List<OrderItemResponseDto>  |
         +--------------------------------------------+
                                |
               +----------------+-----------------+
               |                                  |
            status                          contains 0..*
               |                                  |
               v                                  v
+----------------------------+      +--------------------------+
|        OrderStatus         |      |   OrderItemResponseDto   |
+----------------------------+      +--------------------------+
| PENDING                    |      | - Long productId         |
| SHIPPED                    |      | - String productName     |
+----------------------------+      +--------------------------+
| + values() : OrderStatus[] |      | + getProductId() : Long  |
+----------------------------+      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/GetOrderSummaryResponseDto.java`**

```java
package com.example.FakeCommerce.dtos;

import java.util.List;
import java.math.BigDecimal;
import java.time.LocalDateTime;

import com.example.FakeCommerce.schema.OrderStatus;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class GetOrderSummaryResponseDto {
    
    private Long id;

    private OrderStatus status;

    private List<OrderItemResponseDto> items;

    private Integer totalItems;

    private BigDecimal totalPrice;

    private LocalDateTime createdAt;

    private LocalDateTime updatedAt;
}
```

### 35 · GetReviewResponseDto.java

Return IDs instead of nested objects.

```text
                    +----------------------------+
                    |    GetReviewResponseDto    |
                    +----------------------------+
                    | - Long id                  |
                    | - Long productId           |
                    | - Long orderId             |
                    | - BigDecimal rating        |
                    | - String comment           |
                    | - LocalDateTime createdAt  |
                    +----------------------------+
                    | + getId() : Long           |
                    | + getProductId() : Long    |
                    | + getOrderId() : Long      |
                    +----------------------------+
                                   |
              +--------------------+----------------+
              |                                     |
         mapped from                           created by
              |                                     |
              v                                     v
+--------------------------+      +----------------------------------+
|          Review          |      |          ReviewAdapter           |
+--------------------------+      +----------------------------------+
| - String comment         |      | + mapToGetReviewResponseDto(...) |
| - Order order            |      +----------------------------------+
+--------------------------+
| + getOrder() : Order     |
+--------------------------+
```

**`src/main/java/com/example/FakeCommerce/dtos/GetReviewResponseDto.java`**

```java
package com.example.FakeCommerce.dtos;

import java.math.BigDecimal;
import java.time.LocalDateTime;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class GetReviewResponseDto {

    private Long id;

    private Long productId;

    private Long orderId;

    private BigDecimal rating;

    private String comment;

    private LocalDateTime createdAt;
}
```

### 36 · ApiResponse.java

Wrap category, product and order responses. Successful reviews use their own response shape.

```text
                 +----------------------------------+
                 |           ApiResponse            |
                 +----------------------------------+
                 | - boolean success                |
                 | - String message                 |
                 | - String error                   |
                 | - T data                         |
                 +----------------------------------+
                 | + success(...) : ApiResponse<T>  |
                 | + error(...) : ApiResponse<T>    |
                 | + isSuccess() : boolean          |
                 | + getMessage() : String          |
                 | + getError() : String            |
                 +----------------------------------+
                                   |
              +--------------------+----------------+
              |                                     |
      example data type                    error response from
              |                                     |
              v                                     v
+--------------------------+      +----------------------------------+
|   GetOrderResponseDto    |      |      GlobalExceptionHandler      |
+--------------------------+      +----------------------------------+
| - Long id                |      | + handleBadRequestException(...) |
| - OrderStatus status     |      +----------------------------------+
+--------------------------+
| + getId() : Long         |
+--------------------------+
```

**`src/main/java/com/example/FakeCommerce/utils/ApiResponse.java`**

```java
package com.example.FakeCommerce.utils;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class ApiResponse<T> {

    private boolean success;
    private String message;
    private String error;
    private T data;

    public static <T> ApiResponse<T> success(T data, String message) {
        return ApiResponse.<T>builder()
            .success(true)
            .message(message)
            .data(data)
            .build();
    }

    public static <T> ApiResponse<T> error(String error, String message) {
        return ApiResponse.<T>builder()
            .success(false)
            .error(error)
            .message(message)
            .build();
    }
    
}
```

```bat
gradlew.bat classes
```

- [ ] **Check** · The DTOs compile. The mapping and JSON checks follow in the service and controller tests.  
Next → [7 Adapters and cache](#step-7-adapters-and-cache)

## Step 7 Adapters and cache

The order adapter reads order lines. The review adapter extracts parent IDs. The product cache stores a summary as JSON.

### 37 · OrderAdapter.java

Turn the join rows into line DTOs. Read product fields from the fetched associations.

**Fix** · Group the fetched lines by order ID. This avoids one repository call per order.

```text
+------------------------------------------------------------------+
|                           OrderAdapter                           |
+------------------------------------------------------------------+
| - OrderproductsRepository orderproductsRepository                |
+------------------------------------------------------------------+
| + mapToGetOrderResponseDtoList(...) : List<GetOrderResponseDto>  |
| + mapToGetOrderResponseDto(Order order) : GetOrderResponseDto    |
| - build(...) : GetOrderResponseDto                               |
| + mapToOrderItemResponseDto(...) : List<OrderItemResponseDto>    |
+------------------------------------------------------------------+
                                  |
              +-------------------+-------------------+
              |                                       |
           queries                                 builds
              |                                       |
              v                                       v
+--------------------------+            +--------------------------+
| OrderproductsRepository  |            |   GetOrderResponseDto    |
+--------------------------+            +--------------------------+
| + findLines(...)         |            | - Long id                |
+--------------------------+            | - OrderStatus status     |
                                        +--------------------------+
                                        | + getId() : Long         |
                                        +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/adapters/OrderAdapter.java`**

```java
package com.example.FakeCommerce.adapters;

import java.math.BigDecimal;
import java.util.List;
import java.util.stream.Collectors;

import org.springframework.stereotype.Component;

import com.example.FakeCommerce.dtos.GetOrderResponseDto;
import com.example.FakeCommerce.dtos.OrderItemResponseDto;
import com.example.FakeCommerce.repositories.OrderproductsRepository;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderProducts;

import lombok.RequiredArgsConstructor;


@Component
@RequiredArgsConstructor
public class OrderAdapter { 
    // TODO(https://github.com/singhsanket143/FakeCommerceSpring/issues/1): try to implement this using mapstruct
    
    private final OrderproductsRepository orderproductsRepository;

    public List<GetOrderResponseDto> mapToGetOrderResponseDtoList(List<Order> orders) {
        if (orders.isEmpty()) return List.of();

        List<Long> ids = orders.stream().map(Order::getId).toList();
        var grouped = orderproductsRepository.findLines(ids).stream()
                .collect(Collectors.groupingBy(line -> line.getOrder().getId()));

        return orders.stream()
                .map(order -> build(order, grouped.getOrDefault(order.getId(), List.of())))
                .toList();
    }

    public GetOrderResponseDto mapToGetOrderResponseDto(Order order) {

        List<OrderProducts> orderProducts = orderproductsRepository.findByOrderId(order.getId());
        return build(order, orderProducts);
    }

    private GetOrderResponseDto build(Order order, List<OrderProducts> orderProducts) {
        List<OrderItemResponseDto> items = mapToOrderItemResponseDto(orderProducts);
        
        return GetOrderResponseDto.builder()
            .id(order.getId())
            .status(order.getStatus())
            .createdAt(order.getCreatedAt())
            .updatedAt(order.getUpdatedAt())
            .items(items)
            .build();

    }

    public List<OrderItemResponseDto> mapToOrderItemResponseDto(List<OrderProducts> orderProducts) {
        return orderProducts.stream()
            .map(op -> OrderItemResponseDto.builder()
                .productId(op.getProduct().getId())
                .quantity(op.getQuantity())
                .productName(op.getProduct().getTitle())
                .productPrice(op.getProduct().getPrice())
                .productImage(op.getProduct().getImage())
                .subTotal(op.getProduct().getPrice().multiply(BigDecimal.valueOf(op.getQuantity())))
                .build())
            .collect(Collectors.toList());
    }
}
```

### 38 · ReviewAdapter.java

Read the IDs from the two associations.

```text
+--------------------------------------------------------------------+
|                           ReviewAdapter                            |
+--------------------------------------------------------------------+
| + mapToGetReviewResponseDtoList(...) : List<GetReviewResponseDto>  |
| + mapToGetReviewResponseDto(Review review) : GetReviewResponseDto  |
+--------------------------------------------------------------------+
                                   |
              +--------------------+--------------------+
              |                                         |
            reads                                    builds
              |                                         |
              v                                         v
+--------------------------+              +--------------------------+
|          Review          |              |   GetReviewResponseDto   |
+--------------------------+              +--------------------------+
| - String comment         |              | - Long id                |
| - Order order            |              | - Long productId         |
+--------------------------+              +--------------------------+
| + getOrder() : Order     |              | + getId() : Long         |
+--------------------------+              +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/adapters/ReviewAdapter.java`**

```java
package com.example.FakeCommerce.adapters;

import java.util.List;
import java.util.stream.Collectors;

import org.springframework.stereotype.Component;

import com.example.FakeCommerce.dtos.GetReviewResponseDto;
import com.example.FakeCommerce.schema.Review;

@Component
public class ReviewAdapter {

    public List<GetReviewResponseDto> mapToGetReviewResponseDtoList(List<Review> reviews) {
        return reviews.stream()
                .map(this::mapToGetReviewResponseDto)
                .collect(Collectors.toList());
    }

    public GetReviewResponseDto mapToGetReviewResponseDto(Review review) {
        return GetReviewResponseDto.builder()
                .id(review.getId())
                .productId(review.getProduct().getId())
                .orderId(review.getOrder().getId())
                .rating(review.getRating())
                .comment(review.getComment())
                .createdAt(review.getCreatedAt())
                .build();
    }
}
```

### 39 · ProductRedisCache.java

Read a JSON string and deserialize it with Jackson 3. A missing key falls back to the database. A Redis connection failure can still fail the request.

**Fix** · Add evict so a deleted product cannot remain readable from cache after a successful eviction.

```text
 +----------------------------------------------------------+
 |                    ProductRedisCache                     |
 +----------------------------------------------------------+
 | - String KEY_SUMMARY                                     |
 | - Duration CACHE_TTL                                     |
 | - StringRedisTemplate stringRedisTemplate                |
 | - ObjectMapper objectMapper                              |
 +----------------------------------------------------------+
 | + getSummary(Long id) : Optional<GetProductResponseDto>  |
 | + evict(Long id) : void                                  |
 | + putSummary(...) : void                                 |
 +----------------------------------------------------------+
                               |
              +----------------+----------------+
              |                                 |
      reads and writes                   serializes with
              |                                 |
              v                                 v
+--------------------------+      +--------------------------+
|   StringRedisTemplate    |      |       ObjectMapper       |
+--------------------------+      +--------------------------+
| + opsForValue()          |      | + readValue(...)         |
+--------------------------+      +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/services/cache/ProductRedisCache.java`**

```java
package com.example.FakeCommerce.services.cache;

import java.time.Duration;
import java.util.Optional;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import com.example.FakeCommerce.dtos.GetProductResponseDto;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import tools.jackson.databind.ObjectMapper;

@Service
@RequiredArgsConstructor
@Slf4j
public class ProductRedisCache {

    private static final String KEY_SUMMARY = "product:summary:";
    private static final Duration CACHE_TTL = Duration.ofMinutes(1);
    
    private final StringRedisTemplate stringRedisTemplate;
    private final ObjectMapper objectMapper;

    public Optional<GetProductResponseDto> getSummary(Long id) {
        String responseJson = stringRedisTemplate.opsForValue().get(KEY_SUMMARY + id);

        if (responseJson == null) {
            log.info("Cache miss for product summary: {}", id);
            return Optional.empty();
        }
        log.info("Cache hit for product summary: {}", id);
        // cache hit
        try {
            GetProductResponseDto response = objectMapper.readValue(responseJson, GetProductResponseDto.class);
            return Optional.of(response);
        } catch (Exception e) {
            log.error("Error parsing product summary from cache: {}", e.getMessage());
            stringRedisTemplate.delete(KEY_SUMMARY + id); // because the data is corrupted
            return Optional.empty();
        }
    }

    public void evict(Long id) {
        stringRedisTemplate.delete(KEY_SUMMARY + id);
    }

    public void putSummary(Long id, GetProductResponseDto response) {
        try {
            stringRedisTemplate.opsForValue().set(
                KEY_SUMMARY + id, 
                objectMapper.writeValueAsString(response), 
                CACHE_TTL);
        } catch (Exception e) {
            throw new RuntimeException("Error serializing product summary to cache: " + e.getMessage());
        }
    }
}
```

```bat
gradlew.bat test --tests "*ApplicationStartupTest" --rerun-tasks
```

- [ ] **Check** · Spring creates the adapters and cache bean. The live Redis read comes in step 12.  
Next → [8 Services](#step-8-services)

## Step 8 Services

### Define the exceptions used by the services

### 40 · BadRequestException.java

Define the exception used by the handler for 400 for bad input.

```text
              +----------------------------------------+
              |          BadRequestException           |
              +----------------------------------------+
              | + BadRequestException(String message)  |
              +----------------------------------------+
                                   |
              +--------------------+----------------+
              |                                     |
           extends                             handled by
              |                                     |
              v                                     v
+--------------------------+      +----------------------------------+
|     RuntimeException     |      |      GlobalExceptionHandler      |
+--------------------------+      +----------------------------------+
| + getMessage() : String  |      | + handleBadRequestException(...) |
+--------------------------+      +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/exceptions/BadRequestException.java`**

```java
package com.example.FakeCommerce.exceptions;

public class BadRequestException extends RuntimeException {
    public BadRequestException(String message) {
        super(message);
    }
}
```

### 41 · ResourceNotFoundException.java

Define the exception used by the handler for 404 for a missing ID.

```text
           +----------------------------------------------+
           |          ResourceNotFoundException           |
           +----------------------------------------------+
           | + ResourceNotFoundException(String message)  |
           +----------------------------------------------+
                                   |
              +--------------------+----------------+
              |                                     |
           extends                             handled by
              |                                     |
              v                                     v
+--------------------------+      +----------------------------------+
|     RuntimeException     |      |      GlobalExceptionHandler      |
+--------------------------+      +----------------------------------+
| + getMessage() : String  |      | + handleBadRequestException(...) |
+--------------------------+      +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/exceptions/ResourceNotFoundException.java`**

```java
package com.example.FakeCommerce.exceptions;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

### 42 · ResourceDeletionException.java

Define the exception used by the handler for 409 for a deletion conflict.

```text
           +----------------------------------------------+
           |          ResourceDeletionException           |
           +----------------------------------------------+
           | + ResourceDeletionException(String message)  |
           +----------------------------------------------+
                                   |
              +--------------------+----------------+
              |                                     |
           extends                             handled by
              |                                     |
              v                                     v
+--------------------------+      +----------------------------------+
|     RuntimeException     |      |      GlobalExceptionHandler      |
+--------------------------+      +----------------------------------+
| + getMessage() : String  |      | + handleBadRequestException(...) |
+--------------------------+      +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/exceptions/ResourceDeletionException.java`**

```java
package com.example.FakeCommerce.exceptions;

public class ResourceDeletionException extends RuntimeException {
    public ResourceDeletionException(String message) {
        super(message);
    }
}
```

### Implement business rules

Build CategoryService first. ProductService calls it to resolve the category.

### 43 · CategoryService.java

Build the entity, save it and return the generated ID.

```text
+------------------------------------------+
|             CategoryService              |
+------------------------------------------+
| - CategoryRepository categoryRepository  |
+------------------------------------------+
| + createCategory(...) : Category         |
| + getAllCategories() : List<Category>    |
| + getCategoryById(Long id) : Category    |
| + deleteCategory(Long id) : void         |
+------------------------------------------+
                     |
                    uses
                     |
                     v
      +------------------------------+
      |      CategoryRepository      |
      +------------------------------+
      | + findAll() : List<Category> |
      +------------------------------+
```

**`src/main/java/com/example/FakeCommerce/services/CategoryService.java`**

```java
package com.example.FakeCommerce.services;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.FakeCommerce.dtos.CreateCategoryRequestDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.CategoryRepository;
import com.example.FakeCommerce.schema.Category;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Service
@RequiredArgsConstructor
public class CategoryService {

    private final CategoryRepository categoryRepository;

    public Category createCategory(CreateCategoryRequestDto requestDto) {
        Category newCategory = Category.builder()
            .name(requestDto.getName())
            .build();

        return categoryRepository.save(newCategory);
    }

    public List<Category> getAllCategories() {
        log.warn("getAllCategories method called");
        return categoryRepository.findAll();
    }

    public Category getCategoryById(Long id) {
        log.info("getCategoryById method called with id {}", id);
        return categoryRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Category with id " + id + " not found"));
    }

    public void deleteCategory(Long id) {
        Category category = categoryRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Category with id " + id + " not found"));
        categoryRepository.delete(category);
        log.info("Category with id {} deleted successfully", id);
    }
    
}
```

### 44 · CategoryServiceTest.java

Verify category creation, lookup and deletion.

```text
         +------------------------------------------------------+
         |                 CategoryServiceTest                  |
         +------------------------------------------------------+
         | - CategoryRepository categoryRepository              |
         | - CategoryService categoryService                    |
         +------------------------------------------------------+
         | ~ createCategory_savesAndReturnsCategory() : void    |
         | ~ getCategoryById_whenFound_returnsCategory() : void |
         +------------------------------------------------------+
                                     |
                  +------------------+--------------------+
                  |                                       |
                tests                                   mocks
                  |                                       |
                  v                                       v
+----------------------------------+      +------------------------------+
|         CategoryService          |      |      CategoryRepository      |
+----------------------------------+      +------------------------------+
| + createCategory(...) : Category |      | + findAll() : List<Category> |
+----------------------------------+      +------------------------------+
```

**`src/test/java/com/example/FakeCommerce/services/CategoryServiceTest.java`**

```java
package com.example.FakeCommerce.services;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.util.Collections;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import com.example.FakeCommerce.dtos.CreateCategoryRequestDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.CategoryRepository;
import com.example.FakeCommerce.schema.Category;

@ExtendWith(MockitoExtension.class)
public class CategoryServiceTest {
    
    @Mock
    private CategoryRepository categoryRepository;

    @InjectMocks
    private CategoryService categoryService;


    @Test
    void createCategory_savesAndReturnsCategory() {
        // arrange.
        CreateCategoryRequestDto dto = CreateCategoryRequestDto.builder().name("Test Category").build();
        Category testCategory = Category.builder().name("Test Category").build();
        testCategory.setId(1L);
        when(categoryRepository.save(any(Category.class))).thenReturn(testCategory);

        // act.
        Category result = categoryService.createCategory(dto);

        // assert.
        assertEquals("Test Category", result.getName());
        assertEquals(1L, result.getId());
    }

    @Test
    void getCategoryById_whenFound_returnsCategory() {
        // arrange.
        Category testCategory = Category.builder().name("Test Category").build();
        testCategory.setId(1L);
        when(categoryRepository.findById(1L)).thenReturn(Optional.of(testCategory));

        // act.
        Category result = categoryService.getCategoryById(1L);

        // assert.
        assertEquals("Test Category", result.getName());
        assertEquals(1L, result.getId());
    }

    @Test
    void getCategoryById_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(categoryRepository.findById(2L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> categoryService.getCategoryById(2L));
    }

    @Test
    void getAllCategories_returnsList() {
        // arrange.
        Category cat1 = Category.builder().name("Electronics").build();
        cat1.setId(1L);
        Category cat2 = Category.builder().name("Clothing").build();
        cat2.setId(2L);
        when(categoryRepository.findAll()).thenReturn(List.of(cat1, cat2));

        // act.
        List<Category> result = categoryService.getAllCategories();

        // assert.
        assertEquals(2, result.size());
        assertEquals("Electronics", result.get(0).getName());
        assertEquals("Clothing", result.get(1).getName());
    }

    @Test
    void getAllCategories_whenEmpty_returnsEmptyList() {
        // arrange.
        when(categoryRepository.findAll()).thenReturn(Collections.emptyList());

        // act.
        List<Category> result = categoryService.getAllCategories();

        // assert.
        assertTrue(result.isEmpty());
    }

    @Test
    void deleteCategory_whenFound_deletesSuccessfully() {
        // arrange.
        Category testCategory = Category.builder().name("Test Category").build();
        testCategory.setId(1L);
        when(categoryRepository.findById(1L)).thenReturn(Optional.of(testCategory));

        // act.
        categoryService.deleteCategory(1L);

        // assert.
        verify(categoryRepository).delete(testCategory);
    }

    @Test
    void deleteCategory_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(categoryRepository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> categoryService.deleteCategory(99L));
    }
}
```

```bat
gradlew.bat test --tests "*CategoryServiceTest" --rerun-tasks
```

**Expected** · 7 tests and zero failures.

### 45 · ProductService.java

Resolve the category before saving. For reads, check the cache before calling findById.

**Fix** · Evict the summary when deleting a product.

```text
+----------------------------------------------------------------------+
|                            ProductService                            |
+----------------------------------------------------------------------+
| - ProductRepository productRepository                                |
| - CategoryService categoryService                                    |
| - ProductRedisCache productRedisCache                                |
+----------------------------------------------------------------------+
| + getAllProducts() : List<GetProductResponseDto>                     |
| + getProductById(Long id) : GetProductResponseDto                    |
| + getProductWithDetailsById(...) : GetProductWithDetailsResponseDto  |
| + createProduct(...) : Product                                       |
| + deleteProduct(Long id) : void                                      |
| + getProductsByCategory(String category) : List<Product>             |
| + getAllCategories() : List<String>                                  |
+----------------------------------------------------------------------+
   |
   |                    +--------------------------+
   +-- uses         --> |    ProductRepository     |
   |                    +--------------------------+
   |                    | + findByCategory(...)    |
   |                    +--------------------------+
   |
   |                    +----------------------------------+
   +-- resolves via --> |         CategoryService          |
   |                    +----------------------------------+
   |                    | + createCategory(...) : Category |
   |                    +----------------------------------+
   |
   |                    +--------------------------+
   +-- caches via   --> |    ProductRedisCache     |
                        +--------------------------+
                        | - String KEY_SUMMARY     |
                        | - Duration CACHE_TTL     |
                        +--------------------------+
                        | + evict(Long id) : void  |
                        +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/services/ProductService.java`**

```java
package com.example.FakeCommerce.services;

import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

import org.springframework.stereotype.Service;

import com.example.FakeCommerce.dtos.CreateProductRequestDto;
import com.example.FakeCommerce.dtos.GetProductResponseDto;
import com.example.FakeCommerce.dtos.GetProductWithDetailsResponseDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.ProductRepository;
import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.schema.Product;
import com.example.FakeCommerce.services.cache.ProductRedisCache;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class ProductService {
    
    private final ProductRepository productRepository;
    private final CategoryService categoryService;
    private final ProductRedisCache productRedisCache;

    public List<GetProductResponseDto> getAllProducts() {
        List<Product> products = productRepository.findAll();

        return products.stream()
        .map(product -> GetProductResponseDto.builder()
                        .id(product.getId())
                        .title(product.getTitle())
                        .description(product.getDescription())
                        .price(product.getPrice())
                        .image(product.getImage())
                        .rating(product.getRating())
                        .build())
                    .collect(Collectors.toList());
    }

    public GetProductResponseDto getProductById(Long id) {
        Optional<GetProductResponseDto> cachedSummary = productRedisCache.getSummary(id);
        if (cachedSummary.isPresent()) {
            return cachedSummary.get();
        }
        GetProductResponseDto response =  productRepository.findById(id)
            .map(product -> GetProductResponseDto.builder()
                .id(product.getId())
                .title(product.getTitle())
                .description(product.getDescription())
                .price(product.getPrice())
                .image(product.getImage())
                .rating(product.getRating())
                .build())
            .orElseThrow(() -> new ResourceNotFoundException("Product with id " + id + " not found"));
        productRedisCache.putSummary(id, response);
        return response;
    }

    public GetProductWithDetailsResponseDto getProductWithDetailsById(Long id) {
        List<Product> results = productRepository.findProductWithDetailsById(id);
        if (results.isEmpty()) {
            throw new ResourceNotFoundException("Product with id " + id + " not found");
        }
        Product product = results.get(0);

        return GetProductWithDetailsResponseDto.builder()
                    .id(product.getId())
                    .title(product.getTitle())
                    .description(product.getDescription())
                    .price(product.getPrice())
                    .category(product.getCategory().getName())
                    .image(product.getImage())
                    .rating(product.getRating())
                    .build();
    }

    public Product createProduct(CreateProductRequestDto requestDto) {

        Category category = categoryService.getCategoryById(
            requestDto.getCategoryId()
        );

        Product newProduct = Product.builder()
            .title(requestDto.getTitle())
            .description(requestDto.getDescription())
            .image(requestDto.getImage())
            .price(requestDto.getPrice())
            .category(category)
            .rating(requestDto.getRating())
            .build();

        return productRepository.save(newProduct); // this will save the product to the database


    }

    public void deleteProduct(Long id) {
        Product product = productRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Product with id " + id + " not found"));
        productRepository.delete(product);
        productRedisCache.evict(id);
    }

    public List<Product> getProductsByCategory(String category) {
        return productRepository.findByCategory(category);
    }

    public List<String> getAllCategories() {
        return productRepository.findAllCategories();
    }

}
```

### 46 · ProductServiceTest.java

Verify cache hit and miss branches independently.

```text
      +------------------------------------------------------+
      |                  ProductServiceTest                  |
      +------------------------------------------------------+
      | - ProductRepository productRepository                |
      | - CategoryService categoryService                    |
      | - ProductRedisCache productRedisCache                |
      | - ProductService productService                      |
      +------------------------------------------------------+
      | ~ getAllProducts_returnsMappedDtoList() : void       |
      | ~ getAllProducts_whenEmpty_returnsEmptyList() : void |
      +------------------------------------------------------+
                                  |
                 +----------------+-------------------+
                 |                                    |
               tests                                mocks
                 |                                    |
                 v                                    v
+--------------------------------+      +--------------------------+
|         ProductService         |      |    ProductRepository     |
+--------------------------------+      +--------------------------+
| + createProduct(...) : Product |      | + findByCategory(...)    |
+--------------------------------+      +--------------------------+
```

**`src/test/java/com/example/FakeCommerce/services/ProductServiceTest.java`**

```java
package com.example.FakeCommerce.services;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import com.example.FakeCommerce.dtos.CreateProductRequestDto;
import com.example.FakeCommerce.dtos.GetProductResponseDto;
import com.example.FakeCommerce.dtos.GetProductWithDetailsResponseDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.ProductRepository;
import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.schema.Product;
import com.example.FakeCommerce.services.cache.ProductRedisCache;

@ExtendWith(MockitoExtension.class)
public class ProductServiceTest {

    @Mock
    private ProductRepository productRepository;

    @Mock
    private CategoryService categoryService;

    @Mock
    private ProductRedisCache productRedisCache;

    @InjectMocks
    private ProductService productService;

    private Product buildProduct(Long id, String title, BigDecimal price, BigDecimal rating, Category category) {
        Product product = Product.builder()
                .title(title)
                .description(title + " description")
                .price(price)
                .image("http://img/" + id + ".png")
                .rating(rating)
                .category(category)
                .build();
        product.setId(id);
        return product;
    }

    // --- getAllProducts ---

    @Test
    void getAllProducts_returnsMappedDtoList() {
        // arrange.
        Product p1 = buildProduct(1L, "Phone", BigDecimal.valueOf(999), BigDecimal.valueOf(4.5), null);
        Product p2 = buildProduct(2L, "Laptop", BigDecimal.valueOf(1999), BigDecimal.valueOf(4.8), null);
        when(productRepository.findAll()).thenReturn(List.of(p1, p2));

        // act.
        List<GetProductResponseDto> result = productService.getAllProducts();

        // assert.
        assertEquals(2, result.size());
        assertEquals("Phone", result.get(0).getTitle());
        assertEquals(BigDecimal.valueOf(999), result.get(0).getPrice());
        assertEquals("Laptop", result.get(1).getTitle());
    }

    @Test
    void getAllProducts_whenEmpty_returnsEmptyList() {
        // arrange.
        when(productRepository.findAll()).thenReturn(Collections.emptyList());

        // act.
        List<GetProductResponseDto> result = productService.getAllProducts();

        // assert.
        assertTrue(result.isEmpty());
    }

    // --- getProductById ---

    @Test
    void getProductById_cacheHit_returnsCachedDto() {
        // arrange.
        GetProductResponseDto cached = GetProductResponseDto.builder()
                .id(1L).title("Cached Phone").price(BigDecimal.valueOf(500)).build();
        when(productRedisCache.getSummary(1L)).thenReturn(Optional.of(cached));

        // act.
        GetProductResponseDto result = productService.getProductById(1L);

        // assert.
        assertEquals("Cached Phone", result.getTitle());
        assertEquals(BigDecimal.valueOf(500), result.getPrice());
    }

    @Test
    void getProductById_cacheMiss_fetchesFromDbAndCaches() {
        // arrange.
        when(productRedisCache.getSummary(1L)).thenReturn(Optional.empty());
        Product product = buildProduct(1L, "Phone", BigDecimal.valueOf(999), BigDecimal.valueOf(4.5), null);
        when(productRepository.findById(1L)).thenReturn(Optional.of(product));

        // act.
        GetProductResponseDto result = productService.getProductById(1L);

        // assert.
        assertEquals("Phone", result.getTitle());
        assertEquals(1L, result.getId());
        verify(productRedisCache).putSummary(eq(1L), any(GetProductResponseDto.class));
    }

    @Test
    void getProductById_notFound_throwsResourceNotFoundException() {
        // arrange.
        when(productRedisCache.getSummary(99L)).thenReturn(Optional.empty());
        when(productRepository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> productService.getProductById(99L));
    }

    // --- getProductWithDetailsById ---

    @Test
    void getProductWithDetailsById_whenFound_returnsDtoWithCategory() {
        // arrange.
        Category category = Category.builder().name("Electronics").build();
        category.setId(1L);
        Product product = buildProduct(1L, "Phone", BigDecimal.valueOf(999), BigDecimal.valueOf(4.5), category);
        when(productRepository.findProductWithDetailsById(1L)).thenReturn(List.of(product));

        // act.
        GetProductWithDetailsResponseDto result = productService.getProductWithDetailsById(1L);

        // assert.
        assertEquals("Phone", result.getTitle());
        assertEquals("Electronics", result.getCategory());
        assertEquals(BigDecimal.valueOf(999), result.getPrice());
    }

    @Test
    void getProductWithDetailsById_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(productRepository.findProductWithDetailsById(99L)).thenReturn(Collections.emptyList());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> productService.getProductWithDetailsById(99L));
    }

    // --- createProduct ---

    @Test
    void createProduct_savesAndReturnsProduct() {
        // arrange.
        Category category = Category.builder().name("Electronics").build();
        category.setId(1L);
        when(categoryService.getCategoryById(1L)).thenReturn(category);

        CreateProductRequestDto dto = CreateProductRequestDto.builder()
                .title("Phone")
                .description("A phone")
                .image("http://img/phone.png")
                .price(BigDecimal.valueOf(999))
                .categoryId(1L)
                .rating(BigDecimal.valueOf(4.5))
                .build();

        Product savedProduct = buildProduct(1L, "Phone", BigDecimal.valueOf(999), BigDecimal.valueOf(4.5), category);
        when(productRepository.save(any(Product.class))).thenReturn(savedProduct);

        // act.
        Product result = productService.createProduct(dto);

        // assert.
        assertEquals("Phone", result.getTitle());
        assertEquals(1L, result.getId());
        assertEquals(category, result.getCategory());
    }

    @Test
    void createProduct_categoryNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(categoryService.getCategoryById(99L))
                .thenThrow(new ResourceNotFoundException("Category with id 99 not found"));

        CreateProductRequestDto dto = CreateProductRequestDto.builder()
                .title("Phone")
                .categoryId(99L)
                .price(BigDecimal.valueOf(999))
                .rating(BigDecimal.valueOf(4.0))
                .build();

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> productService.createProduct(dto));
    }

    // --- deleteProduct ---

    @Test
    void deleteProduct_whenFound_deletesSuccessfully() {
        // arrange.
        Product product = buildProduct(1L, "Phone", BigDecimal.valueOf(999), BigDecimal.valueOf(4.5), null);
        when(productRepository.findById(1L)).thenReturn(Optional.of(product));

        // act.
        productService.deleteProduct(1L);

        // assert.
        verify(productRepository).delete(product);
    }

    @Test
    void deleteProduct_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(productRepository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> productService.deleteProduct(99L));
    }

    // --- getProductsByCategory ---

    @Test
    void getProductsByCategory_returnsList() {
        // arrange.
        Product p1 = buildProduct(1L, "Phone", BigDecimal.valueOf(999), BigDecimal.valueOf(4.5), null);
        Product p2 = buildProduct(2L, "Tablet", BigDecimal.valueOf(599), BigDecimal.valueOf(4.2), null);
        when(productRepository.findByCategory("Electronics")).thenReturn(List.of(p1, p2));

        // act.
        List<Product> result = productService.getProductsByCategory("Electronics");

        // assert.
        assertEquals(2, result.size());
    }

    @Test
    void getProductsByCategory_whenNoneMatch_returnsEmptyList() {
        // arrange.
        when(productRepository.findByCategory("NonExistent")).thenReturn(Collections.emptyList());

        // act.
        List<Product> result = productService.getProductsByCategory("NonExistent");

        // assert.
        assertTrue(result.isEmpty());
    }

    // --- getAllCategories (from ProductService) ---

    @Test
    void getAllCategories_returnsDistinctCategoryNames() {
        // arrange.
        when(productRepository.findAllCategories()).thenReturn(List.of("Electronics", "Clothing"));

        // act.
        List<String> result = productService.getAllCategories();

        // assert.
        assertEquals(2, result.size());
        assertEquals("Electronics", result.get(0));
        assertEquals("Clothing", result.get(1));
    }
}
```

```bat
gradlew.bat test --tests "*ProductServiceTest" --rerun-tasks
```

**Expected** · 14 tests and zero failures.

```text
createOrder
   +-- save PENDING header
   +-- load products by IDs
   |     +-- missing ID --> throw --> rollback header
   +-- save order lines
   +-- map response --> commit
```

### 47 · OrderService.java

Follow createOrder first, then getOrderSummary. The total uses current product prices. A real checkout should also store the agreed unit price on each line.

**Fix** · Extend the transaction boundary to the read methods so the adapter runs inside the persistence context.

```text
+----------------------------------------------------------+
|                       OrderService                       |
+----------------------------------------------------------+
| - OrderRespository orderRespository                      |
| - OrderproductsRepository orderproductsRepository        |
| - ProductRepository productRepository                    |
| - OrderAdapter orderAdapter                              |
+----------------------------------------------------------+
| + getAllOrders() : List<GetOrderResponseDto>             |
| + getOrderById(Long id) : GetOrderResponseDto            |
| + deleteOrder(Long id) : void                            |
| + createOrder(...) : GetOrderResponseDto                 |
| + updateOrder(...) : GetOrderResponseDto                 |
| + getOrderSummary(Long id) : GetOrderSummaryResponseDto  |
+----------------------------------------------------------+
   |
   |                    +----------------------------+
   +-- headers      --> |      OrderRespository      |
   |                    +----------------------------+
   |                    | + findAll() : List<Order>  |
   |                    +----------------------------+
   |
   |                    +--------------------------+
   +-- lines        --> | OrderproductsRepository  |
   |                    +--------------------------+
   |                    | + findLines(...)         |
   |                    +--------------------------+
   |
   |                    +--------------------------+
   +-- loads        --> |    ProductRepository     |
   |                    +--------------------------+
   |                    | + findByCategory(...)    |
   |                    +--------------------------+
   |
   |                    +----------------------------------+
   +-- maps with    --> |           OrderAdapter           |
                        +----------------------------------+
                        | + mapToGetOrderResponseDto(...)  |
                        +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/services/OrderService.java`**

```java
package com.example.FakeCommerce.services;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

import org.springframework.stereotype.Service;

import com.example.FakeCommerce.adapters.OrderAdapter;
import com.example.FakeCommerce.dtos.CreateOrderRequestDTO;
import com.example.FakeCommerce.dtos.GetOrderResponseDto;
import com.example.FakeCommerce.dtos.GetOrderSummaryResponseDto;
import com.example.FakeCommerce.dtos.OrderItemActionDto;
import com.example.FakeCommerce.dtos.OrderItemResponseDto;
import com.example.FakeCommerce.dtos.UpdateOrderRequestDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.OrderRespository;
import com.example.FakeCommerce.repositories.OrderproductsRepository;
import com.example.FakeCommerce.repositories.ProductRepository;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderProducts;
import com.example.FakeCommerce.schema.OrderStatus;
import com.example.FakeCommerce.schema.Product;

import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@Service
@Transactional
@RequiredArgsConstructor
public class OrderService {

    private final OrderRespository orderRespository;
    private final OrderproductsRepository orderproductsRepository;
    private final ProductRepository productRepository;
    private final OrderAdapter orderAdapter;


    public List<GetOrderResponseDto> getAllOrders() {

        List<Order> orders = orderRespository.findAll();
        return orderAdapter.mapToGetOrderResponseDtoList(orders);

    }

    public GetOrderResponseDto getOrderById(Long id) {
        Order order = orderRespository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found with id: " + id));

        return orderAdapter.mapToGetOrderResponseDto(order);
    }

    public void deleteOrder(Long id) {
        Order order = orderRespository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found with id: " + id));

        orderRespository.delete(order);
    }


    @Transactional
    public GetOrderResponseDto createOrder(CreateOrderRequestDTO createOrderRequestDTO) {
        Order order = Order.builder()
                        .status(OrderStatus.PENDING)
                        .build();

        orderRespository.save(order);

        if(createOrderRequestDTO.getOrderItems() != null) {
            List<Long> productIds = createOrderRequestDTO.getOrderItems().stream().map(item -> item.getProductId()).collect(Collectors.toList());

            List<Product> products = productRepository.findAllById(productIds);

            Map<Long, Product> productMap = products.stream().collect(Collectors.toMap(Product::getId, Function.identity()));

            for(Long id : productIds) {
                if(!productMap.containsKey(id)) {
                    log.error("Product not found with id: " + id);
                    throw new ResourceNotFoundException("Product not found with id: " + id);
                }
            }


            List<OrderProducts> orderProducts = new ArrayList<>();

            for(var itemDto : createOrderRequestDTO.getOrderItems()) {
                Product product = productMap.get(itemDto.getProductId());

                orderProducts.add(OrderProducts.builder()
                                                .order(order)
                                                .product(product)
                                                .quantity(itemDto.getQuantity() != null ? itemDto.getQuantity() : 1)
                                                .build());
                                                
            }

            orderproductsRepository.saveAll(orderProducts);
        }

        return orderAdapter.mapToGetOrderResponseDto(order);
    }

    @Transactional
    public GetOrderResponseDto updateOrder(Long id, UpdateOrderRequestDto updateOrderRequestDto) {
        Order order = orderRespository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found with id: " + id));

        
        if(updateOrderRequestDto.getStatus() != null) {
            order.setStatus(updateOrderRequestDto.getStatus());
            orderRespository.save(order);
        }

        if(updateOrderRequestDto.getOrderItems() != null) {
            List<Long> productIds = updateOrderRequestDto.getOrderItems().stream().map(item -> item.getProductId()).collect(Collectors.toList());

            List<Product> products = productRepository.findAllById(productIds);

            Map<Long, Product> productMap = products.stream().collect(Collectors.toMap(Product::getId, Function.identity()));
            
            for(var pid : productIds) {
                if(!productMap.containsKey(pid)) {
                    throw new ResourceNotFoundException("Product not found with id: " + pid);
                }
            }

            List<OrderProducts> toSave = new ArrayList<>();
            List<OrderProducts> toDelete = new ArrayList<>();

            Map<Long, OrderProducts> existingItems = orderproductsRepository.findByOrderWithProduct(order)
                .stream().collect(Collectors.toMap(op -> op.getProduct().getId(), Function.identity()));

            for(OrderItemActionDto itemAction : updateOrderRequestDto.getOrderItems()) {
                Product product = productMap.get(itemAction.getProductId());

                OrderProducts existing = existingItems.get(product.getId());

                switch(itemAction.getAction()) {
                    case ADD -> {
                        if(existing != null) {
                            int addQty = (itemAction.getQuantity() != null ? itemAction.getQuantity() : 1);
                            existing.setQuantity(existing.getQuantity() + addQty);
                            toSave.add(existing);
                        } else {
                            OrderProducts newItem = OrderProducts
                                                    .builder()
                                                    .order(order)
                                                    .product(product)
                                                    .quantity(itemAction.getQuantity() != null ? itemAction.getQuantity() : 1)
                                                    .build();
                            existingItems.put(product.getId(), newItem);
                            toSave.add(newItem);
                        }
                    }
                    case REMOVE -> {
                        if(existing == null) {
                            throw new ResourceNotFoundException("Product not found with id: " + product.getId());
                        }
                        toDelete.add(existing);
                        existingItems.remove(product.getId());
                    }
                    case INCREMENT -> {
                        if(existing == null) {
                            throw new ResourceNotFoundException("Product not found with id: " + product.getId());
                        }
                        existing.setQuantity(existing.getQuantity() + 1);
                        toSave.add(existing);

                    }
                    case DECREMENT -> {
                        if(existing == null) {
                            throw new ResourceNotFoundException("Product not found with id: " + product.getId());
                        }
                        if(existing.getQuantity() <= 1) {
                            toDelete.add(existing);
                            existingItems.remove(product.getId());
                        } else {
                            existing.setQuantity(existing.getQuantity() - 1);
                            toSave.add(existing);
                        }

                        
                    }
                }
                
            }

            if(!toSave.isEmpty()) {
                orderproductsRepository.saveAll(toSave);
            }
            if(!toDelete.isEmpty()) {
                orderproductsRepository.deleteAll(toDelete);
            }
            
        }

        return orderAdapter.mapToGetOrderResponseDto(order);

    } // TODO: Add controller for create and update order and test the api

    public GetOrderSummaryResponseDto getOrderSummary(Long id) {

        Order order = orderRespository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order not found with id: " + id));

        List<OrderProducts> orderProducts = orderproductsRepository.findByOrderWithProduct(order);

        List<OrderItemResponseDto> items = orderAdapter.mapToOrderItemResponseDto(orderProducts);

        int totalItems = orderProducts.stream().mapToInt(OrderProducts::getQuantity).sum();

        BigDecimal totalPrice = orderProducts.stream().map(op -> op.getProduct().getPrice().multiply(BigDecimal.valueOf(op.getQuantity())))
        .reduce(BigDecimal.ZERO, BigDecimal::add);

        return GetOrderSummaryResponseDto.builder()
            .id(order.getId())
            .status(order.getStatus())
            .items(items)
            .totalItems(totalItems)
            .totalPrice(totalPrice)
            .createdAt(order.getCreatedAt())
            .updatedAt(order.getUpdatedAt())
            .build();
        
    }

}


// User -> Cart -> Adds an item -> New Order (Pending)

// User -> adds more items in the cart -> Same order will be updated

// During checkout -> Order Pending -> Success/Failure
```

### 48 · OrderServiceTest.java

Trace order creation, item actions and exception cases through mocked collaborators.

```text
        +----------------------------------------------------+
        |                  OrderServiceTest                  |
        +----------------------------------------------------+
        | - OrderRespository orderRespository                |
        | - OrderproductsRepository orderproductsRepository  |
        | - ProductRepository productRepository              |
        | - OrderAdapter orderAdapter                        |
        | - OrderService orderService                        |
        +----------------------------------------------------+
        | ~ getAllOrders_returnsMappedDtoList() : void       |
        | ~ getAllOrders_whenEmpty_returnsEmptyList() : void |
        +----------------------------------------------------+
                                   |
                 +-----------------+-------------------+
                 |                                     |
               tests                                 mocks
                 |                                     |
                 v                                     v
+--------------------------------+      +----------------------------+
|          OrderService          |      |      OrderRespository      |
+--------------------------------+      +----------------------------+
| - OrderAdapter orderAdapter    |      | + findAll() : List<Order>  |
+--------------------------------+      +----------------------------+
| + deleteOrder(Long id) : void  |
+--------------------------------+
```

**`src/test/java/com/example/FakeCommerce/services/OrderServiceTest.java`**

```java
package com.example.FakeCommerce.services;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyList;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import com.example.FakeCommerce.adapters.OrderAdapter;
import com.example.FakeCommerce.dtos.CreateOrderRequestDTO;
import com.example.FakeCommerce.dtos.GetOrderResponseDto;
import com.example.FakeCommerce.dtos.GetOrderSummaryResponseDto;
import com.example.FakeCommerce.dtos.OrderItemAction;
import com.example.FakeCommerce.dtos.OrderItemActionDto;
import com.example.FakeCommerce.dtos.OrderItemRequestDto;
import com.example.FakeCommerce.dtos.OrderItemResponseDto;
import com.example.FakeCommerce.dtos.UpdateOrderRequestDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.OrderRespository;
import com.example.FakeCommerce.repositories.OrderproductsRepository;
import com.example.FakeCommerce.repositories.ProductRepository;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderProducts;
import com.example.FakeCommerce.schema.OrderStatus;
import com.example.FakeCommerce.schema.Product;

@ExtendWith(MockitoExtension.class)
public class OrderServiceTest {

    @Mock
    private OrderRespository orderRespository;

    @Mock
    private OrderproductsRepository orderproductsRepository;

    @Mock
    private ProductRepository productRepository;

    @Mock
    private OrderAdapter orderAdapter;

    @InjectMocks
    private OrderService orderService;

    private Order buildOrder(Long id, OrderStatus status) {
        Order order = Order.builder().status(status).build();
        order.setId(id);
        order.setCreatedAt(LocalDateTime.now());
        order.setUpdatedAt(LocalDateTime.now());
        return order;
    }

    private Product buildProduct(Long id, String title, BigDecimal price) {
        Product product = Product.builder()
                .title(title)
                .price(price)
                .rating(BigDecimal.valueOf(4.0))
                .build();
        product.setId(id);
        return product;
    }

    private GetOrderResponseDto buildOrderResponseDto(Long id, OrderStatus status) {
        return GetOrderResponseDto.builder()
                .id(id)
                .status(status)
                .items(Collections.emptyList())
                .build();
    }

    // --- getAllOrders ---

    @Test
    void getAllOrders_returnsMappedDtoList() {
        // arrange.
        List<Order> orders = List.of(
                buildOrder(1L, OrderStatus.PENDING),
                buildOrder(2L, OrderStatus.SHIPPED));
        List<GetOrderResponseDto> dtos = List.of(
                buildOrderResponseDto(1L, OrderStatus.PENDING),
                buildOrderResponseDto(2L, OrderStatus.SHIPPED));
        when(orderRespository.findAll()).thenReturn(orders);
        when(orderAdapter.mapToGetOrderResponseDtoList(orders)).thenReturn(dtos);

        // act.
        List<GetOrderResponseDto> result = orderService.getAllOrders();

        // assert.
        assertEquals(2, result.size());
        assertEquals(OrderStatus.PENDING, result.get(0).getStatus());
        assertEquals(OrderStatus.SHIPPED, result.get(1).getStatus());
    }

    @Test
    void getAllOrders_whenEmpty_returnsEmptyList() {
        // arrange.
        when(orderRespository.findAll()).thenReturn(Collections.emptyList());
        when(orderAdapter.mapToGetOrderResponseDtoList(Collections.emptyList())).thenReturn(Collections.emptyList());

        // act.
        List<GetOrderResponseDto> result = orderService.getAllOrders();

        // assert.
        assertEquals(0, result.size());
    }

    // --- getOrderById ---

    @Test
    void getOrderById_whenFound_returnsDto() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        GetOrderResponseDto dto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(dto);

        // act.
        GetOrderResponseDto result = orderService.getOrderById(1L);

        // assert.
        assertEquals(1L, result.getId());
        assertEquals(OrderStatus.PENDING, result.getStatus());
    }

    @Test
    void getOrderById_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(orderRespository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.getOrderById(99L));
    }

    // --- deleteOrder ---

    @Test
    void deleteOrder_whenFound_deletesSuccessfully() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));

        // act.
        orderService.deleteOrder(1L);

        // assert.
        verify(orderRespository).delete(order);
    }

    @Test
    void deleteOrder_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(orderRespository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.deleteOrder(99L));
    }

    // --- createOrder ---

    @Test
    void createOrder_withOrderItems_createsOrderAndSavesItems() {
        // arrange.
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderItemRequestDto itemDto = OrderItemRequestDto.builder().productId(10L).quantity(2).build();
        CreateOrderRequestDTO requestDTO = CreateOrderRequestDTO.builder()
                .orderItems(List.of(itemDto))
                .build();

        Order savedOrder = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.save(any(Order.class))).thenReturn(savedOrder);
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(any(Order.class))).thenReturn(expectedDto);

        // act.
        GetOrderResponseDto result = orderService.createOrder(requestDTO);

        // assert.
        assertEquals(1L, result.getId());
        assertEquals(OrderStatus.PENDING, result.getStatus());
        verify(orderproductsRepository).saveAll(anyList());
    }

    @Test
    void createOrder_withNullOrderItems_createsOrderOnly() {
        // arrange.
        CreateOrderRequestDTO requestDTO = CreateOrderRequestDTO.builder().orderItems(null).build();
        Order savedOrder = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.save(any(Order.class))).thenReturn(savedOrder);

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(any(Order.class))).thenReturn(expectedDto);

        // act.
        GetOrderResponseDto result = orderService.createOrder(requestDTO);

        // assert.
        assertEquals(1L, result.getId());
        verify(orderproductsRepository, never()).saveAll(anyList());
    }

    @Test
    void createOrder_productNotFound_throwsResourceNotFoundException() {
        // arrange.
        OrderItemRequestDto itemDto = OrderItemRequestDto.builder().productId(99L).quantity(1).build();
        CreateOrderRequestDTO requestDTO = CreateOrderRequestDTO.builder()
                .orderItems(List.of(itemDto))
                .build();

        Order savedOrder = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.save(any(Order.class))).thenReturn(savedOrder);
        when(productRepository.findAllById(List.of(99L))).thenReturn(Collections.emptyList());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.createOrder(requestDTO));
    }

    @Test
    void createOrder_withNullQuantity_defaultsToOne() {
        // arrange.
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderItemRequestDto itemDto = OrderItemRequestDto.builder().productId(10L).quantity(null).build();
        CreateOrderRequestDTO requestDTO = CreateOrderRequestDTO.builder()
                .orderItems(List.of(itemDto))
                .build();

        Order savedOrder = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.save(any(Order.class))).thenReturn(savedOrder);
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(any(Order.class))).thenReturn(expectedDto);

        // act.
        GetOrderResponseDto result = orderService.createOrder(requestDTO);

        // assert.
        assertEquals(1L, result.getId());
        verify(orderproductsRepository).saveAll(anyList());
    }

    // --- updateOrder ---

    @Test
    void updateOrder_statusOnly_updatesStatusAndSaves() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));

        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .status(OrderStatus.SHIPPED)
                .orderItems(null)
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.SHIPPED);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        GetOrderResponseDto result = orderService.updateOrder(1L, dto);

        // assert.
        assertEquals(OrderStatus.SHIPPED, result.getStatus());
        verify(orderRespository).save(order);
    }

    @Test
    void updateOrder_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(orderRespository.findById(99L)).thenReturn(Optional.empty());
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder().status(OrderStatus.SHIPPED).build();

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.updateOrder(99L, dto));
    }

    @Test
    void updateOrder_addNewItem_savesNewOrderProduct() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(Collections.emptyList());

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).quantity(3).action(OrderItemAction.ADD).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        GetOrderResponseDto result = orderService.updateOrder(1L, dto);

        // assert.
        assertEquals(1L, result.getId());
        verify(orderproductsRepository).saveAll(anyList());
    }

    @Test
    void updateOrder_addExistingItem_incrementsQuantity() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderProducts existing = OrderProducts.builder()
                .order(order).product(product).quantity(2).build();
        existing.setId(100L);

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(List.of(existing));

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).quantity(3).action(OrderItemAction.ADD).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        orderService.updateOrder(1L, dto);

        // assert: quantity should be 2 + 3 = 5
        assertEquals(5, existing.getQuantity());
        verify(orderproductsRepository).saveAll(anyList());
    }

    @Test
    void updateOrder_removeItem_deletesOrderProduct() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderProducts existing = OrderProducts.builder()
                .order(order).product(product).quantity(2).build();
        existing.setId(100L);

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(List.of(existing));

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.REMOVE).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        orderService.updateOrder(1L, dto);

        // assert.
        verify(orderproductsRepository).deleteAll(anyList());
    }

    @Test
    void updateOrder_removeNonExistingItem_throwsResourceNotFoundException() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(Collections.emptyList());

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.REMOVE).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.updateOrder(1L, dto));
    }

    @Test
    void updateOrder_incrementItem_incrementsQuantityByOne() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderProducts existing = OrderProducts.builder()
                .order(order).product(product).quantity(3).build();
        existing.setId(100L);

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(List.of(existing));

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.INCREMENT).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        orderService.updateOrder(1L, dto);

        // assert: 3 + 1 = 4
        assertEquals(4, existing.getQuantity());
        verify(orderproductsRepository).saveAll(anyList());
    }

    @Test
    void updateOrder_incrementNonExistingItem_throwsResourceNotFoundException() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(Collections.emptyList());

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.INCREMENT).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.updateOrder(1L, dto));
    }

    @Test
    void updateOrder_decrementItem_quantityAboveOne_decrementsQuantity() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderProducts existing = OrderProducts.builder()
                .order(order).product(product).quantity(5).build();
        existing.setId(100L);

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(List.of(existing));

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.DECREMENT).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        orderService.updateOrder(1L, dto);

        // assert: 5 - 1 = 4
        assertEquals(4, existing.getQuantity());
        verify(orderproductsRepository).saveAll(anyList());
    }

    @Test
    void updateOrder_decrementItem_quantityIsOne_removesItem() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));
        OrderProducts existing = OrderProducts.builder()
                .order(order).product(product).quantity(1).build();
        existing.setId(100L);

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(List.of(existing));

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.DECREMENT).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        GetOrderResponseDto expectedDto = buildOrderResponseDto(1L, OrderStatus.PENDING);
        when(orderAdapter.mapToGetOrderResponseDto(order)).thenReturn(expectedDto);

        // act.
        orderService.updateOrder(1L, dto);

        // assert.
        verify(orderproductsRepository).deleteAll(anyList());
    }

    @Test
    void updateOrder_decrementNonExistingItem_throwsResourceNotFoundException() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product product = buildProduct(10L, "Phone", BigDecimal.valueOf(999));

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(10L))).thenReturn(List.of(product));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(Collections.emptyList());

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(10L).action(OrderItemAction.DECREMENT).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.updateOrder(1L, dto));
    }

    @Test
    void updateOrder_productNotFound_throwsResourceNotFoundException() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(productRepository.findAllById(List.of(99L))).thenReturn(Collections.emptyList());

        OrderItemActionDto actionDto = OrderItemActionDto.builder()
                .productId(99L).action(OrderItemAction.ADD).quantity(1).build();
        UpdateOrderRequestDto dto = UpdateOrderRequestDto.builder()
                .orderItems(List.of(actionDto))
                .build();

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.updateOrder(1L, dto));
    }

    // --- getOrderSummary ---

    @Test
    void getOrderSummary_whenFound_returnsComputedSummary() {
        // arrange.
        Order order = buildOrder(1L, OrderStatus.PENDING);
        Product p1 = buildProduct(10L, "Phone", BigDecimal.valueOf(100));
        Product p2 = buildProduct(20L, "Case", BigDecimal.valueOf(25));

        OrderProducts op1 = OrderProducts.builder().order(order).product(p1).quantity(2).build();
        OrderProducts op2 = OrderProducts.builder().order(order).product(p2).quantity(4).build();

        when(orderRespository.findById(1L)).thenReturn(Optional.of(order));
        when(orderproductsRepository.findByOrderWithProduct(order)).thenReturn(List.of(op1, op2));

        List<OrderItemResponseDto> itemDtos = List.of(
                OrderItemResponseDto.builder().productId(10L).quantity(2).subTotal(BigDecimal.valueOf(200)).build(),
                OrderItemResponseDto.builder().productId(20L).quantity(4).subTotal(BigDecimal.valueOf(100)).build());
        when(orderAdapter.mapToOrderItemResponseDto(List.of(op1, op2))).thenReturn(itemDtos);

        // act.
        GetOrderSummaryResponseDto result = orderService.getOrderSummary(1L);

        // assert.
        assertEquals(1L, result.getId());
        assertEquals(OrderStatus.PENDING, result.getStatus());
        assertEquals(6, result.getTotalItems());
        assertEquals(0, BigDecimal.valueOf(300).compareTo(result.getTotalPrice()));
        assertEquals(2, result.getItems().size());
    }

    @Test
    void getOrderSummary_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(orderRespository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> orderService.getOrderSummary(99L));
    }
}
```

```bat
gradlew.bat test --tests "*OrderServiceTest" --rerun-tasks
```

**Expected** · 24 tests and zero failures.

### 49 · ReviewService.java

Map read results. The course create method saves the incoming entity directly.

```text
+----------------------------------------------------------------------+
|                            ReviewService                             |
+----------------------------------------------------------------------+
| - ReviewRepository reviewRepository                                  |
| - ReviewAdapter reviewAdapter                                        |
+----------------------------------------------------------------------+
| + getAllReviews() : List<GetReviewResponseDto>                       |
| + getReviewById(Long id) : GetReviewResponseDto                      |
| + getReviewsByProductId(Long productId) : List<GetReviewResponseDto> |
| + getReviewsByOrderId(Long orderId) : List<GetReviewResponseDto>     |
| + createReview(Review review) : Review                               |
| + deleteReview(Long id) : void                                       |
+----------------------------------------------------------------------+
                                    |
              +---------------------+-----------------+
              |                                       |
            uses                                  maps with
              |                                       |
              v                                       v
+--------------------------+        +----------------------------------+
|     ReviewRepository     |        |          ReviewAdapter           |
+--------------------------+        +----------------------------------+
| + findByProductId(...)   |        | + mapToGetReviewResponseDto(...) |
+--------------------------+        +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/services/ReviewService.java`**

```java
package com.example.FakeCommerce.services;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.FakeCommerce.adapters.ReviewAdapter;
import com.example.FakeCommerce.dtos.GetReviewResponseDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.ReviewRepository;
import com.example.FakeCommerce.schema.Review;

import lombok.RequiredArgsConstructor;

@Service
@RequiredArgsConstructor
public class ReviewService {

    private final ReviewRepository reviewRepository;
    private final ReviewAdapter reviewAdapter;

    public List<GetReviewResponseDto> getAllReviews() {
        return reviewAdapter.mapToGetReviewResponseDtoList(reviewRepository.findAll());
    }

    public GetReviewResponseDto getReviewById(Long id) {
        return reviewRepository.findById(id)
                .map(reviewAdapter::mapToGetReviewResponseDto)
                .orElseThrow(() -> new ResourceNotFoundException("Review with id " + id + " not found"));
    }

    public List<GetReviewResponseDto> getReviewsByProductId(Long productId) {
        return reviewAdapter.mapToGetReviewResponseDtoList(reviewRepository.findByProductId(productId));
    }

    public List<GetReviewResponseDto> getReviewsByOrderId(Long orderId) {
        return reviewAdapter.mapToGetReviewResponseDtoList(reviewRepository.findByOrderId(orderId));
    }

    public Review createReview(Review review) {
        return reviewRepository.save(review);
    }

    public void deleteReview(Long id) {
        Review review = reviewRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Review with id " + id + " not found"));
        reviewRepository.delete(review);
    }
}
```

### 50 · ReviewServiceTest.java

Check the two filtered review paths.

```text
      +------------------------------------------------------+
      |                  ReviewServiceTest                   |
      +------------------------------------------------------+
      | - ReviewRepository reviewRepository                  |
      | - ReviewAdapter reviewAdapter                        |
      | - ReviewService reviewService                        |
      +------------------------------------------------------+
      | ~ getAllReviews_returnsMappedDtoList() : void        |
      | ~ getAllReviews_whenEmpty_returnsEmptyList() : void  |
      +------------------------------------------------------+
                                  |
                 +----------------+-------------------+
                 |                                    |
               tests                                mocks
                 |                                    |
                 v                                    v
+--------------------------------+      +--------------------------+
|         ReviewService          |      |     ReviewRepository     |
+--------------------------------+      +--------------------------+
| - ReviewAdapter reviewAdapter  |      | + findByProductId(...)   |
+--------------------------------+      +--------------------------+
| + deleteReview(Long id) : void |
+--------------------------------+
```

**`src/test/java/com/example/FakeCommerce/services/ReviewServiceTest.java`**

```java
package com.example.FakeCommerce.services;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.Collections;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import com.example.FakeCommerce.adapters.ReviewAdapter;
import com.example.FakeCommerce.dtos.GetReviewResponseDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.repositories.ReviewRepository;
import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderStatus;
import com.example.FakeCommerce.schema.Product;
import com.example.FakeCommerce.schema.Review;

@ExtendWith(MockitoExtension.class)
public class ReviewServiceTest {

    @Mock
    private ReviewRepository reviewRepository;

    @Mock
    private ReviewAdapter reviewAdapter;

    @InjectMocks
    private ReviewService reviewService;

    private Review buildReview(Long id, String comment, BigDecimal rating, Product product, Order order) {
        Review review = Review.builder()
                .comment(comment)
                .rating(rating)
                .product(product)
                .order(order)
                .build();
        review.setId(id);
        review.setCreatedAt(LocalDateTime.now());
        return review;
    }

    private GetReviewResponseDto buildReviewDto(Long id, String comment, BigDecimal rating,
                                                 Long productId, Long orderId) {
        return GetReviewResponseDto.builder()
                .id(id)
                .comment(comment)
                .rating(rating)
                .productId(productId)
                .orderId(orderId)
                .createdAt(LocalDateTime.now())
                .build();
    }

    private Product buildProduct(Long id) {
        Product product = Product.builder()
                .title("Product " + id)
                .price(BigDecimal.valueOf(100))
                .rating(BigDecimal.valueOf(4.0))
                .build();
        product.setId(id);
        return product;
    }

    private Order buildOrder(Long id) {
        Order order = Order.builder().status(OrderStatus.DELIVERED).build();
        order.setId(id);
        return order;
    }

    // --- getAllReviews ---

    @Test
    void getAllReviews_returnsMappedDtoList() {
        // arrange.
        Product product = buildProduct(10L);
        Order order = buildOrder(1L);
        Review r1 = buildReview(1L, "Great", BigDecimal.valueOf(5), product, order);
        Review r2 = buildReview(2L, "Good", BigDecimal.valueOf(4), product, order);
        List<Review> reviews = List.of(r1, r2);

        List<GetReviewResponseDto> dtos = List.of(
                buildReviewDto(1L, "Great", BigDecimal.valueOf(5), 10L, 1L),
                buildReviewDto(2L, "Good", BigDecimal.valueOf(4), 10L, 1L));

        when(reviewRepository.findAll()).thenReturn(reviews);
        when(reviewAdapter.mapToGetReviewResponseDtoList(reviews)).thenReturn(dtos);

        // act.
        List<GetReviewResponseDto> result = reviewService.getAllReviews();

        // assert.
        assertEquals(2, result.size());
        assertEquals("Great", result.get(0).getComment());
        assertEquals("Good", result.get(1).getComment());
    }

    @Test
    void getAllReviews_whenEmpty_returnsEmptyList() {
        // arrange.
        when(reviewRepository.findAll()).thenReturn(Collections.emptyList());
        when(reviewAdapter.mapToGetReviewResponseDtoList(Collections.emptyList())).thenReturn(Collections.emptyList());

        // act.
        List<GetReviewResponseDto> result = reviewService.getAllReviews();

        // assert.
        assertTrue(result.isEmpty());
    }

    // --- getReviewById ---

    @Test
    void getReviewById_whenFound_returnsMappedDto() {
        // arrange.
        Product product = buildProduct(10L);
        Order order = buildOrder(1L);
        Review review = buildReview(1L, "Excellent", BigDecimal.valueOf(5), product, order);
        GetReviewResponseDto dto = buildReviewDto(1L, "Excellent", BigDecimal.valueOf(5), 10L, 1L);

        when(reviewRepository.findById(1L)).thenReturn(Optional.of(review));
        when(reviewAdapter.mapToGetReviewResponseDto(review)).thenReturn(dto);

        // act.
        GetReviewResponseDto result = reviewService.getReviewById(1L);

        // assert.
        assertEquals(1L, result.getId());
        assertEquals("Excellent", result.getComment());
        assertEquals(BigDecimal.valueOf(5), result.getRating());
    }

    @Test
    void getReviewById_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(reviewRepository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> reviewService.getReviewById(99L));
    }

    // --- getReviewsByProductId ---

    @Test
    void getReviewsByProductId_returnsMappedDtoList() {
        // arrange.
        Product product = buildProduct(10L);
        Order order = buildOrder(1L);
        Review review = buildReview(1L, "Nice product", BigDecimal.valueOf(4), product, order);
        List<Review> reviews = List.of(review);

        List<GetReviewResponseDto> dtos = List.of(
                buildReviewDto(1L, "Nice product", BigDecimal.valueOf(4), 10L, 1L));

        when(reviewRepository.findByProductId(10L)).thenReturn(reviews);
        when(reviewAdapter.mapToGetReviewResponseDtoList(reviews)).thenReturn(dtos);

        // act.
        List<GetReviewResponseDto> result = reviewService.getReviewsByProductId(10L);

        // assert.
        assertEquals(1, result.size());
        assertEquals(10L, result.get(0).getProductId());
    }

    @Test
    void getReviewsByProductId_whenNone_returnsEmptyList() {
        // arrange.
        when(reviewRepository.findByProductId(99L)).thenReturn(Collections.emptyList());
        when(reviewAdapter.mapToGetReviewResponseDtoList(Collections.emptyList())).thenReturn(Collections.emptyList());

        // act.
        List<GetReviewResponseDto> result = reviewService.getReviewsByProductId(99L);

        // assert.
        assertTrue(result.isEmpty());
    }

    // --- getReviewsByOrderId ---

    @Test
    void getReviewsByOrderId_returnsMappedDtoList() {
        // arrange.
        Product product = buildProduct(10L);
        Order order = buildOrder(1L);
        Review review = buildReview(1L, "Fast delivery", BigDecimal.valueOf(5), product, order);
        List<Review> reviews = List.of(review);

        List<GetReviewResponseDto> dtos = List.of(
                buildReviewDto(1L, "Fast delivery", BigDecimal.valueOf(5), 10L, 1L));

        when(reviewRepository.findByOrderId(1L)).thenReturn(reviews);
        when(reviewAdapter.mapToGetReviewResponseDtoList(reviews)).thenReturn(dtos);

        // act.
        List<GetReviewResponseDto> result = reviewService.getReviewsByOrderId(1L);

        // assert.
        assertEquals(1, result.size());
        assertEquals(1L, result.get(0).getOrderId());
    }

    @Test
    void getReviewsByOrderId_whenNone_returnsEmptyList() {
        // arrange.
        when(reviewRepository.findByOrderId(99L)).thenReturn(Collections.emptyList());
        when(reviewAdapter.mapToGetReviewResponseDtoList(Collections.emptyList())).thenReturn(Collections.emptyList());

        // act.
        List<GetReviewResponseDto> result = reviewService.getReviewsByOrderId(99L);

        // assert.
        assertTrue(result.isEmpty());
    }

    // --- createReview ---

    @Test
    void createReview_savesAndReturnsReview() {
        // arrange.
        Product product = buildProduct(10L);
        Order order = buildOrder(1L);
        Review review = buildReview(null, "Amazing!", BigDecimal.valueOf(5), product, order);

        Review savedReview = buildReview(1L, "Amazing!", BigDecimal.valueOf(5), product, order);
        when(reviewRepository.save(review)).thenReturn(savedReview);

        // act.
        Review result = reviewService.createReview(review);

        // assert.
        assertEquals(1L, result.getId());
        assertEquals("Amazing!", result.getComment());
        assertEquals(BigDecimal.valueOf(5), result.getRating());
    }

    // --- deleteReview ---

    @Test
    void deleteReview_whenFound_deletesSuccessfully() {
        // arrange.
        Product product = buildProduct(10L);
        Order order = buildOrder(1L);
        Review review = buildReview(1L, "Good", BigDecimal.valueOf(4), product, order);
        when(reviewRepository.findById(1L)).thenReturn(Optional.of(review));

        // act.
        reviewService.deleteReview(1L);

        // assert.
        verify(reviewRepository).delete(review);
    }

    @Test
    void deleteReview_whenNotFound_throwsResourceNotFoundException() {
        // arrange.
        when(reviewRepository.findById(99L)).thenReturn(Optional.empty());

        // act and assert.
        assertThrows(ResourceNotFoundException.class, () -> reviewService.deleteReview(99L));
    }
}
```

```bat
gradlew.bat test --tests "*ReviewServiceTest" --rerun-tasks
```

**Expected** · 11 tests and zero failures.

```bat
gradlew.bat test --tests "*ServiceTest" --rerun-tasks
```

- [ ] **Check** · 56 service tests pass. The collaborators are mocked.  
Next → [9 Controllers](#step-9-controllers)

## Step 9 Controllers

### Map failures to HTTP responses

### 51 · GlobalExceptionHandler.java

Convert exceptions into HTTP responses in one place. A nonnumeric ID and an absent numeric ID follow different branches.

```text
   +----------------------------------------------------------------------+
   |                        GlobalExceptionHandler                        |
   +----------------------------------------------------------------------+
   | + handleResourceNotFoundException(...) : ResponseEntity<...>         |
   | + handleResourceDeletionException(...) : ResponseEntity<...>         |
   | + handleBadRequestException(...) : ResponseEntity<ApiResponse<Void>> |
   | + handleMethodArgumentTypeMismatch(...) : ResponseEntity<...>        |
   | + handleAllGeneralExceptions(...) : ResponseEntity<...>              |
   +----------------------------------------------------------------------+
                                       |
                  +--------------------+--------------------+
                  |                                         |
            handles e.g.                             wraps errors in
                  |                                         |
                  v                                         v
+----------------------------------+      +----------------------------------+
|    ResourceNotFoundException     |      |           ApiResponse            |
+----------------------------------+      +----------------------------------+
| + ResourceNotFoundException(...) |      | - boolean success                |
+----------------------------------+      | - String message                 |
                                          +----------------------------------+
                                          | + success(...) : ApiResponse<T>  |
                                          +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/exceptions/GlobalExceptionHandler.java`**

```java
package com.example.FakeCommerce.exceptions;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import com.example.FakeCommerce.utils.ApiResponse;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleResourceNotFoundException(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(ex.getMessage(), "Resource not found"));
    }

    @ExceptionHandler(ResourceDeletionException.class)
    public ResponseEntity<ApiResponse<Void>> handleResourceDeletionException(ResourceDeletionException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(ApiResponse.error(ex.getMessage(), "Delete operation failed"));
    }

    @ExceptionHandler(BadRequestException.class)
    public ResponseEntity<ApiResponse<Void>> handleBadRequestException(BadRequestException ex) {
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error(ex.getMessage(), "Bad request"));
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public ResponseEntity<ApiResponse<Void>> handleMethodArgumentTypeMismatch(MethodArgumentTypeMismatchException ex) {
        String message = "Invalid value '" + ex.getValue() + "' for parameter '" + ex.getName()
                + "'. Expected type: " + ex.getRequiredType().getSimpleName();
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error(message, "Invalid request parameter"));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleAllGeneralExceptions(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Something went wrong", "Internal server error"));
    }

}
```

### 52 · ErrorMappingTest.java

**Added test** · Call the handler directly. Verify both the HTTP code and error body.

```text
       +----------------------------+
       |      ErrorMappingTest      |
       +----------------------------+
                     |
                  verifies
                     v
       +----------------------------+
       |   GlobalExceptionHandler   |
       +----------------------------+
```

**`src/test/java/com/example/FakeCommerce/ErrorMappingTest.java`**

```java
package com.example.FakeCommerce;

import org.junit.jupiter.api.Test;
import com.example.FakeCommerce.exceptions.GlobalExceptionHandler;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import static org.junit.jupiter.api.Assertions.*;

class ErrorMappingTest {
    @Test
    void missingResourceReturns404() {
        var handler = new GlobalExceptionHandler();
        var result = handler.handleResourceNotFoundException(
                new ResourceNotFoundException("Missing category"));
        assertEquals(404, result.getStatusCode().value());
        var body = result.getBody();
        assertNotNull(body);
        assertFalse(body.isSuccess());
        assertEquals("Missing category", body.getError());
    }
}
```

```bat
gradlew.bat test --tests "*ErrorMappingTest" --rerun-tasks
```

**Expected** · 1 test and zero failures.

### Expose the four APIs

| URL under `/api/v1` | Controller | Service |
|---|---|---|
| `/categories` | CategoryController | CategoryService |
| `/products` | ProductController | ProductService |
| `/orders` | OrderController | OrderService |
| `/reviews` | ReviewController | ReviewService |

### 53 · CategoryController.java

Expose the POST and GET routes under /api/v1/categories.

```text
    +--------------------------------------------------------------------+
    |                         CategoryController                         |
    +--------------------------------------------------------------------+
    | - CategoryService categoryService                                  |
    +--------------------------------------------------------------------+
    | + createCategory(...) : ResponseEntity<ApiResponse<Category>>      |
    | + getAllCategories() : ResponseEntity<ApiResponse<List<Category>>> |
    | + getCategoryById(...) : ResponseEntity<ApiResponse<Category>>     |
    | + deleteCategory(...) : ResponseEntity<ApiResponse<Void>>          |
    +--------------------------------------------------------------------+
                                       |
                  +--------------------+--------------------+
                  |                                         |
            delegates to                                wraps in
                  |                                         |
                  v                                         v
+----------------------------------+      +----------------------------------+
|         CategoryService          |      |           ApiResponse            |
+----------------------------------+      +----------------------------------+
| + createCategory(...) : Category |      | - boolean success                |
+----------------------------------+      | - String message                 |
                                          +----------------------------------+
                                          | + success(...) : ApiResponse<T>  |
                                          +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/controllers/CategoryController.java`**

```java
package com.example.FakeCommerce.controllers;


import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.FakeCommerce.dtos.CreateCategoryRequestDto;
import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.services.CategoryService;
import com.example.FakeCommerce.utils.ApiResponse;

import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/v1/categories")
@RequiredArgsConstructor
public class CategoryController {

    private final CategoryService categoryService;

    @PostMapping
    public ResponseEntity<ApiResponse<Category>> createCategory(@RequestBody CreateCategoryRequestDto requestDto) {
        Category category = categoryService.createCategory(requestDto);
        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(ApiResponse.success(category, "Category created successfully"));
    }

    @GetMapping
    public ResponseEntity<ApiResponse<List<Category>>> getAllCategories() {
        List<Category> categories = categoryService.getAllCategories();
        return ResponseEntity
                .ok(ApiResponse.success(categories, "Categories fetched successfully"));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<Category>> getCategoryById(@PathVariable Long id) {
        Category category = categoryService.getCategoryById(id);
        return ResponseEntity
                .ok(ApiResponse.success(category, "Category fetched successfully"));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<ApiResponse<Void>> deleteCategory(@PathVariable Long id) {
        categoryService.deleteCategory(id);
        return ResponseEntity
                .ok(ApiResponse.success(null, "Category deleted successfully"));
    }



}
```

### 54 · CategoryControllerTest.java

Drive the controller through MockMvc without starting MySQL.

```text
               +--------------------------------------+
               |        CategoryControllerTest        |
               +--------------------------------------+
               | - MockMvc mockMvc                    |
               | - CategoryService categoryService    |
               +--------------------------------------+
               | ~ createCategory_returns201() : void |
               +--------------------------------------+
                                   |
              +--------------------+----------------+
              |                                     |
       dispatches via                             mocks
              |                                     |
              v                                     v
+--------------------------+      +----------------------------------+
|         MockMvc          |      |         CategoryService          |
+--------------------------+      +----------------------------------+
| + perform(request)       |      | + createCategory(...) : Category |
+--------------------------+      +----------------------------------+
```

**`src/test/java/com/example/FakeCommerce/controllers/CategoryControllerTest.java`**

```java
package com.example.FakeCommerce.controllers;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import com.example.FakeCommerce.schema.Category;
import com.example.FakeCommerce.services.CategoryService;
import org.springframework.test.web.servlet.request.MockMvcRequestBuilders;
import org.springframework.test.web.servlet.result.MockMvcResultMatchers;

@WebMvcTest(CategoryController.class)
public class CategoryControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private CategoryService categoryService;

    @Test
    void createCategory_returns201() throws Exception {
        // arrange.
        Category testCategory = Category.builder().name("Test Category").build();
        testCategory.setId(1L);
        when(categoryService.createCategory(any())).thenReturn(testCategory);

        // act & assert.
        mockMvc.perform(MockMvcRequestBuilders.post("/api/v1/categories")
        .contentType(MediaType.APPLICATION_JSON)
        .content("{\"name\": \"Test Category\"}"))
        .andExpect(MockMvcResultMatchers.status().isCreated())
        .andExpect(MockMvcResultMatchers.jsonPath("$.data.name").value("Test Category"));

    }
    // TODO: Add tests for get all categories, get category by id, delete category.
}
```

```bat
gradlew.bat test --tests "*CategoryControllerTest" --rerun-tasks
```

**Expected** · 1 test and zero failures.

### 55 · ProductController.java

Expose summary, details, category search and creation endpoints.

```text
    +------------------------------------------------------------------+
    |                        ProductController                         |
    +------------------------------------------------------------------+
    | - ProductService productService                                  |
    +------------------------------------------------------------------+
    | + getAllProducts(...) : ResponseEntity<...>                      |
    | + getProductById(...) : ResponseEntity<...>                      |
    | + getProductWithDetailsById(...) : ResponseEntity<...>           |
    | + createProduct(...) : ResponseEntity<ApiResponse<Product>>      |
    | + deleteProduct(...) : ResponseEntity<ApiResponse<Void>>         |
    | + getProductsByCategory(...) : ResponseEntity<...>               |
    | + getAllCategories() : ResponseEntity<ApiResponse<List<String>>> |
    +------------------------------------------------------------------+
                                      |
                 +--------------------+-------------------+
                 |                                        |
           delegates to                               wraps in
                 |                                        |
                 v                                        v
+--------------------------------+      +----------------------------------+
|         ProductService         |      |           ApiResponse            |
+--------------------------------+      +----------------------------------+
| + createProduct(...) : Product |      | - boolean success                |
+--------------------------------+      | - String message                 |
                                        +----------------------------------+
                                        | + success(...) : ApiResponse<T>  |
                                        +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/controllers/ProductController.java`**

```java
package com.example.FakeCommerce.controllers;

import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import com.example.FakeCommerce.dtos.CreateProductRequestDto;
import com.example.FakeCommerce.dtos.GetProductResponseDto;
import com.example.FakeCommerce.dtos.GetProductWithDetailsResponseDto;
import com.example.FakeCommerce.schema.Product;
import com.example.FakeCommerce.services.ProductService;
import com.example.FakeCommerce.utils.ApiResponse;

import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/v1/products")
@RequiredArgsConstructor
public class ProductController {

    private final ProductService productService;

    @GetMapping
    public ResponseEntity<ApiResponse<List<GetProductResponseDto>>> getAllProducts() {
        List<GetProductResponseDto> products = productService.getAllProducts();
        return ResponseEntity
                .ok(ApiResponse.success(products, "Products fetched successfully"));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<GetProductResponseDto>> getProductById(@PathVariable Long id) {
        GetProductResponseDto product = productService.getProductById(id);
        return ResponseEntity
                .ok(ApiResponse.success(product, "Product fetched successfully"));
    }

    @GetMapping("/{id}/details")
    public ResponseEntity<ApiResponse<GetProductWithDetailsResponseDto>> getProductWithDetailsById(@PathVariable Long id) {
        GetProductWithDetailsResponseDto product = productService.getProductWithDetailsById(id);
        return ResponseEntity
                .ok(ApiResponse.success(product, "Product details fetched successfully"));
    }

    @PostMapping
    public ResponseEntity<ApiResponse<Product>> createProduct(@RequestBody CreateProductRequestDto requestDto) {
        Product product = productService.createProduct(requestDto);
        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(ApiResponse.success(product, "Product created successfully"));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<ApiResponse<Void>> deleteProduct(@PathVariable Long id) {
        productService.deleteProduct(id);
        return ResponseEntity
                .ok(ApiResponse.success(null, "Product deleted successfully"));
    }

    @GetMapping("/search")
    public ResponseEntity<ApiResponse<List<Product>>> getProductsByCategory(@RequestParam("categoryName") String category) {
        List<Product> products = productService.getProductsByCategory(category);
        return ResponseEntity
                .ok(ApiResponse.success(products, "Products fetched successfully"));
    }

    @GetMapping("/categories")
    public ResponseEntity<ApiResponse<List<String>>> getAllCategories() {
        List<String> categories = productService.getAllCategories();
        return ResponseEntity
                .ok(ApiResponse.success(categories, "Categories fetched successfully"));
    }
}
```

### 56 · OrderController.java

POST creates an order. PUT accepts changes. GET /{id}/summary calculates totals.

```text
         +--------------------------------------------------------+
         |                    OrderController                     |
         +--------------------------------------------------------+
         | - OrderService orderService                            |
         +--------------------------------------------------------+
         | + getAllOrders(...) : ResponseEntity<...>              |
         | + createOrder(...) : ResponseEntity<...>               |
         | + deleteOrder(...) : ResponseEntity<ApiResponse<Void>> |
         | + getOrderById(...) : ResponseEntity<...>              |
         | + updateOrder(...) : ResponseEntity<...>               |
         | + getOrderSummary(...) : ResponseEntity<...>           |
         +--------------------------------------------------------+
                                      |
                 +--------------------+-------------------+
                 |                                        |
           delegates to                               wraps in
                 |                                        |
                 v                                        v
+--------------------------------+      +----------------------------------+
|          OrderService          |      |           ApiResponse            |
+--------------------------------+      +----------------------------------+
| - OrderAdapter orderAdapter    |      | - boolean success                |
+--------------------------------+      | - String message                 |
| + deleteOrder(Long id) : void  |      +----------------------------------+
+--------------------------------+      | + success(...) : ApiResponse<T>  |
                                        +----------------------------------+
```

**`src/main/java/com/example/FakeCommerce/controllers/OrderController.java`**

```java
package com.example.FakeCommerce.controllers;

import java.util.List;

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

import com.example.FakeCommerce.dtos.CreateOrderRequestDTO;
import com.example.FakeCommerce.dtos.GetOrderResponseDto;
import com.example.FakeCommerce.dtos.GetOrderSummaryResponseDto;
import com.example.FakeCommerce.dtos.UpdateOrderRequestDto;
import com.example.FakeCommerce.services.OrderService;
import com.example.FakeCommerce.utils.ApiResponse;

import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderService orderService;

    @GetMapping
    public ResponseEntity<ApiResponse<List<GetOrderResponseDto>>> getAllOrders() {
        List<GetOrderResponseDto> orders = orderService.getAllOrders();

        return ResponseEntity.status(HttpStatus.OK).body(ApiResponse.success(orders, "Orders fetched successfully"));
    }

    @PostMapping
    public ResponseEntity<ApiResponse<GetOrderResponseDto>> createOrder(@RequestBody CreateOrderRequestDTO createOrderRequestDTO) {
        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(
                    ApiResponse.success(
                        orderService.createOrder(createOrderRequestDTO), 
                        "Order created successfully")
                    );
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<ApiResponse<Void>> deleteOrder(@PathVariable Long id) {
        orderService.deleteOrder(id);

        return ResponseEntity.status(HttpStatus.OK).body(ApiResponse.success(null, "Order deleted successfully"));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<GetOrderResponseDto>> getOrderById(@PathVariable Long id) {
        GetOrderResponseDto order = orderService.getOrderById(id);

        return ResponseEntity.status(HttpStatus.OK).body(ApiResponse.success(order, "Order fetched successfully"));
    }


    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse<GetOrderResponseDto>> updateOrder(@PathVariable Long id, @RequestBody UpdateOrderRequestDto updateOrderRequestDto) {
        return ResponseEntity
               .status(HttpStatus.OK)
               .body(
                    ApiResponse.success(orderService.updateOrder(id, updateOrderRequestDto), 
                    "Order updated successfully")
               );
    }

    @GetMapping("/{id}/summary")
    public ResponseEntity<ApiResponse<GetOrderSummaryResponseDto>> getOrderSummary(@PathVariable Long id) {
        return ResponseEntity
               .status(HttpStatus.OK)
               .body(
                    ApiResponse.success(orderService.getOrderSummary(id), 
                    "Order summary fetched successfully")
               );
    }

}
```

### 57 · ReviewController.java

POST accepts nested ID objects. The GET routes return unwrapped DTOs.

```text
   +------------------------------------------------------------+
   |                      ReviewController                      |
   +------------------------------------------------------------+
   | - ReviewService reviewService                              |
   +------------------------------------------------------------+
   | + getAllReviews() : List<GetReviewResponseDto>             |
   | + createReview(...) : Review                               |
   | + deleteReview(...) : void                                 |
   | + getReviewById(...) : GetReviewResponseDto                |
   | + getReviewsByProductId(...) : List<GetReviewResponseDto>  |
   | + getReviewsByOrderId(...) : List<GetReviewResponseDto>    |
   +------------------------------------------------------------+
                                  |
                 +----------------+-------------------+
                 |                                    |
           delegates to                        returns on GET
                 |                                    |
                 v                                    v
+--------------------------------+      +--------------------------+
|         ReviewService          |      |   GetReviewResponseDto   |
+--------------------------------+      +--------------------------+
| - ReviewAdapter reviewAdapter  |      | - Long id                |
+--------------------------------+      | - Long productId         |
| + deleteReview(Long id) : void |      +--------------------------+
+--------------------------------+      | + getId() : Long         |
                                        +--------------------------+
```

**`src/main/java/com/example/FakeCommerce/controllers/ReviewController.java`**

```java
package com.example.FakeCommerce.controllers;

import java.util.List;

import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.FakeCommerce.dtos.GetReviewResponseDto;
import com.example.FakeCommerce.schema.Review;
import com.example.FakeCommerce.services.ReviewService;

import lombok.RequiredArgsConstructor;

@RestController
@RequestMapping("/api/v1/reviews")
@RequiredArgsConstructor
public class ReviewController {

    private final ReviewService reviewService;

    @GetMapping
    public List<GetReviewResponseDto> getAllReviews() {
        return reviewService.getAllReviews();
    }

    @PostMapping
    public Review createReview(@RequestBody Review review) {
        return reviewService.createReview(review);
    }

    @DeleteMapping("/{id}")
    public void deleteReview(@PathVariable Long id) {
        reviewService.deleteReview(id);
    }

    @GetMapping("/{id}")
    public GetReviewResponseDto getReviewById(@PathVariable Long id) {
        return reviewService.getReviewById(id);
    }

    @GetMapping("/product/{productId}")
    public List<GetReviewResponseDto> getReviewsByProductId(@PathVariable Long productId) {
        return reviewService.getReviewsByProductId(productId);
    }

    @GetMapping("/order/{orderId}")
    public List<GetReviewResponseDto> getReviewsByOrderId(@PathVariable Long orderId) {
        return reviewService.getReviewsByOrderId(orderId);
    }
}
```

```bat
gradlew.bat test --tests "*ApplicationStartupTest" --rerun-tasks
```

- [ ] **Check** · The exception test, category MVC test and startup check pass. The next test exercises checkout through MockMvc.  
Next → [10 Integration tests](#step-10-integration-tests)

## Step 10 Integration tests

### Full checkout with H2

```text
MockMvc --> Controller --> Service --> Repository --> H2
                              |
                              +--> Mock product cache
```

### 58 · EcomFlowIntegrationTest.java

Run the checkout through Spring MVC and JPA. The mocked cache keeps Redis out of this test.

**Fix** · Remove the invalid Redis exclusion names and the override flag. The test already mocks ProductRedisCache.

```text
          +----------------------------------------+
          |        EcomFlowIntegrationTest         |
          +----------------------------------------+
          | - MockMvc mockMvc                      |
          | - ObjectMapper objectMapper            |
          | - ProductRedisCache productRedisCache  |
          +----------------------------------------+
          | ~ testFullEcommerceFlow() : void       |
          +----------------------------------------+
                               |
              +----------------+----------------+
              |                                 |
       dispatches via                         mocks
              |                                 |
              v                                 v
+--------------------------+      +--------------------------+
|         MockMvc          |      |    ProductRedisCache     |
+--------------------------+      +--------------------------+
| + perform(request)       |      | - String KEY_SUMMARY     |
+--------------------------+      | - Duration CACHE_TTL     |
                                  +--------------------------+
                                  | + evict(Long id) : void  |
                                  +--------------------------+
```

**`src/test/java/com/example/FakeCommerce/integration/EcomFlowIntegrationTest.java`**

```java
package com.example.FakeCommerce.integration;

import static org.mockito.ArgumentMatchers.anyLong;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.MvcResult;

import com.example.FakeCommerce.dtos.CreateCategoryRequestDto;
import com.example.FakeCommerce.dtos.CreateOrderRequestDTO;
import com.example.FakeCommerce.dtos.CreateProductRequestDto;
import com.example.FakeCommerce.dtos.OrderItemRequestDto;
import com.example.FakeCommerce.dtos.UpdateOrderRequestDto;
import com.example.FakeCommerce.schema.OrderStatus;
import com.example.FakeCommerce.services.cache.ProductRedisCache;
import com.jayway.jsonpath.JsonPath;

import tools.jackson.databind.ObjectMapper;

@SpringBootTest
@AutoConfigureMockMvc
public class EcomFlowIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @MockitoBean
    private ProductRedisCache productRedisCache;

    @BeforeEach
    void setUp() {
        when(productRedisCache.getSummary(anyLong())).thenReturn(Optional.empty());
    }

    private Long extractId(MvcResult result) throws Exception {
        String json = result.getResponse().getContentAsString();
        return ((Number) JsonPath.read(json, "$.data.id")).longValue();
    }

    @Test
    void testFullEcommerceFlow() throws Exception {

        // ── 1. Create a category ──

        String categoryJson = objectMapper.writeValueAsString(
            CreateCategoryRequestDto.builder().name("Electronics").build()
        );

        MvcResult categoryResult = mockMvc.perform(post("/api/v1/categories")
                .contentType(MediaType.APPLICATION_JSON)
                .content(categoryJson))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.name").value("Electronics"))
            .andReturn();

        Long categoryId = extractId(categoryResult);

        // ── 2. Verify category retrieval ──

        mockMvc.perform(get("/api/v1/categories/{id}", categoryId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.name").value("Electronics"));

        // ── 3. Create 3 products ──

        Long productAId = createProduct("Laptop", "High-end laptop", "laptop.jpg",
            new BigDecimal("999.99"), categoryId, new BigDecimal("4.5"));

        Long productBId = createProduct("Phone", "Flagship phone", "phone.jpg",
            new BigDecimal("499.99"), categoryId, new BigDecimal("4.2"));

        Long productCId = createProduct("Tablet", "Portable tablet", "tablet.jpg",
            new BigDecimal("299.99"), categoryId, new BigDecimal("4.0"));

        // ── 4. Verify each product by ID and the full list ──

        mockMvc.perform(get("/api/v1/products/{id}", productAId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.title").value("Laptop"));

        mockMvc.perform(get("/api/v1/products/{id}", productBId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.title").value("Phone"));

        mockMvc.perform(get("/api/v1/products/{id}", productCId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.title").value("Tablet"));

        mockMvc.perform(get("/api/v1/products"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.length()").value(3));

        // ── 5. Create an order with all 3 products (different quantities) ──

        CreateOrderRequestDTO orderRequest = CreateOrderRequestDTO.builder()
            .orderItems(List.of(
                OrderItemRequestDto.builder().productId(productAId).quantity(2).build(),
                OrderItemRequestDto.builder().productId(productBId).quantity(1).build(),
                OrderItemRequestDto.builder().productId(productCId).quantity(3).build()
            ))
            .build();

        MvcResult orderResult = mockMvc.perform(post("/api/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(orderRequest)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.success").value(true))
            .andExpect(jsonPath("$.data.status").value("PENDING"))
            .andExpect(jsonPath("$.data.items.length()").value(3))
            .andReturn();

        Long orderId = extractId(orderResult);

        // ── 6. Verify order by ID ──

        mockMvc.perform(get("/api/v1/orders/{id}", orderId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.status").value("PENDING"))
            .andExpect(jsonPath("$.data.items.length()").value(3));

        // ── 7. Fetch order summary and verify totals ──
        // totalItems = 2 + 1 + 3 = 6
        // totalPrice = (999.99 * 2) + (499.99 * 1) + (299.99 * 3) = 1999.98 + 499.99 + 899.97 = 3399.94

        mockMvc.perform(get("/api/v1/orders/{id}/summary", orderId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.status").value("PENDING"))
            .andExpect(jsonPath("$.data.totalItems").value(6))
            .andExpect(jsonPath("$.data.totalPrice").value(3399.94));

        // ── 8. Update order status to SHIPPED ──

        UpdateOrderRequestDto updateRequest = UpdateOrderRequestDto.builder()
            .status(OrderStatus.SHIPPED)
            .build();

        mockMvc.perform(put("/api/v1/orders/{id}", orderId)
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(updateRequest)))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.status").value("SHIPPED"));

        // ── 9. Fetch summary again — status updated, totals unchanged ──

        mockMvc.perform(get("/api/v1/orders/{id}/summary", orderId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.data.status").value("SHIPPED"))
            .andExpect(jsonPath("$.data.totalItems").value(6))
            .andExpect(jsonPath("$.data.totalPrice").value(3399.94));

        // ── 10. Delete the order and verify it's gone ──

        mockMvc.perform(delete("/api/v1/orders/{id}", orderId))
            .andExpect(status().isOk());

        mockMvc.perform(get("/api/v1/orders/{id}", orderId))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.success").value(false));

        // ── 11. Delete each product and verify ──

        for (Long productId : List.of(productAId, productBId, productCId)) {
            mockMvc.perform(delete("/api/v1/products/{id}", productId))
                .andExpect(status().isOk());

            mockMvc.perform(get("/api/v1/products/{id}", productId))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.success").value(false));
        }

        // ── 12. Delete the category and verify ──

        mockMvc.perform(delete("/api/v1/categories/{id}", categoryId))
            .andExpect(status().isOk());

        mockMvc.perform(get("/api/v1/categories/{id}", categoryId))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.success").value(false));
    }

    private Long createProduct(String title, String description, String image,
                               BigDecimal price, Long categoryId, BigDecimal rating) throws Exception {
        CreateProductRequestDto dto = CreateProductRequestDto.builder()
            .title(title)
            .description(description)
            .image(image)
            .price(price)
            .categoryId(categoryId)
            .rating(rating)
            .build();

        MvcResult result = mockMvc.perform(post("/api/v1/products")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(dto)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.success").value(true))
            .andReturn();

        return extractId(result);
    }
}
```

```bat
gradlew.bat test --tests "*EcomFlowIntegrationTest" --rerun-tasks
```

**Expected** · 1 test and zero failures.

```bat
gradlew.bat clean test
start "" "build\reports\tests\test\index.html"
```

- [ ] **Check** · 80 tests pass with no external database. The last two tests require MySQL.  
Next → [11 Docker dependencies](#step-11-docker-dependencies)

## Step 11 Docker dependencies

Start Docker Desktop with Linux containers. Keep these example credentials local.

```text
Local JVM :8080
  |--- 127.0.0.1:3316 --> MySQL :3306  fakecommerce
  +--- 127.0.0.1:6385 --> Redis :6379  product summaries

Test JVM ---- :3317 ----> isolated MySQL  course_it
```

**`docker-compose.yml`**

```yaml
name: fc-incremental
services:
  mysql:
    image: mysql:8.4
    ports:
    - 127.0.0.1:3316:3306
    environment:
      MYSQL_DATABASE: fakecommerce
      MYSQL_USER: lab
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: localroot
    volumes:
    - shop:/var/lib/mysql
    healthcheck:
      test:
      - CMD
      - mysql
      - -h127.0.0.1
      - -ulab
      - -plabpass
      - fakecommerce
      - -e
      - SELECT 1
      interval: 3s
      timeout: 3s
      retries: 45
  mysql-test:
    image: mysql:8.4
    profiles:
    - it
    ports:
    - 127.0.0.1:3317:3306
    environment:
      MYSQL_DATABASE: course_it
      MYSQL_USER: tester
      MYSQL_PASSWORD: testpass
      MYSQL_ROOT_PASSWORD: localtest
    tmpfs:
    - /var/lib/mysql
    healthcheck:
      test:
      - CMD
      - mysql
      - -h127.0.0.1
      - -utester
      - -ptestpass
      - course_it
      - -e
      - SELECT 1
      interval: 3s
      timeout: 3s
      retries: 45
  redis:
    image: redis:7.4-alpine
    ports:
    - 127.0.0.1:6385:6379
    healthcheck:
      test:
      - CMD
      - redis-cli
      - ping
      interval: 3s
      timeout: 3s
      retries: 20
  app:
    image: fakecommerce:local-v1
    build: .
    profiles:
    - app
    ports:
    - 127.0.0.1:8080:8080
    environment:
      SERVER_ADDRESS: 0.0.0.0
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/fakecommerce?sslMode=DISABLED&allowPublicKeyRetrieval=true
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: '6379'
    depends_on:
      mysql:
        condition: service_healthy
      redis:
        condition: service_healthy
volumes:
  shop: {}
```

Only MySQL and Redis start now. The two profiles are for later. All credentials here are disposable local examples.

```bat
docker compose config --quiet
docker compose up -d --wait mysql redis
docker compose ps
docker compose exec -T redis redis-cli PING
```

Redis should return `PONG`. Create the main application configuration now. Flyway applies migrations and Hibernate validates entity mappings.

**`src/main/resources/application.yml`**

```yaml
server:
  address: 127.0.0.1
  port: 8080
spring:
  application:
    name: FakeCommerce
  datasource:
    url: jdbc:mysql://127.0.0.1:3316/fakecommerce?sslMode=DISABLED&allowPublicKeyRetrieval=true
    username: lab
    password: labpass
  data:
    redis:
      host: 127.0.0.1
      port: 6385
      repositories:
        enabled: false
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    locations: classpath:db/migration
logging:
  level:
    org.hibernate.SQL: DEBUG
```

### Check Flyway on isolated MySQL

### 59 · FlywayMySqlTest.java

Added local test. Verify all four migrations, the price index and rollback on a separate MySQL instance. The test deliberately runs outside a test-managed transaction.

```text
        +--------------------------------------------------+
        |                 FlywayMySqlTest                  |
        +--------------------------------------------------+
        | ~ JdbcTemplate db                                |
        | ~ OrderService orders                            |
        | ~ ProductRedisCache cache                        |
        +--------------------------------------------------+
        | ~ schemaMatchesTheFourCourseMigrations() : void  |
        | ~ missingProductRollsBackTheHeader() : void      |
        +--------------------------------------------------+
                                  |
              +-------------------+----------------+
              |                                    |
      checks schema via                    tests rollback of
              |                                    |
              v                                    v
+--------------------------+      +--------------------------------+
|       JdbcTemplate       |      |          OrderService          |
+--------------------------+      +--------------------------------+
| + queryForList(...)      |      | - OrderAdapter orderAdapter    |
+--------------------------+      +--------------------------------+
                                  | + deleteOrder(Long id) : void  |
                                  +--------------------------------+
```

**`src/test/java/com/example/FakeCommerce/integration/FlywayMySqlTest.java`**

```java
package com.example.FakeCommerce.integration;

import com.example.FakeCommerce.dtos.CreateOrderRequestDTO;
import com.example.FakeCommerce.dtos.OrderItemRequestDto;
import com.example.FakeCommerce.exceptions.ResourceNotFoundException;
import com.example.FakeCommerce.services.OrderService;
import com.example.FakeCommerce.services.cache.ProductRedisCache;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest(properties = {
    "spring.datasource.url=jdbc:mysql://127.0.0.1:3317/course_it?sslMode=DISABLED&allowPublicKeyRetrieval=true",
    "spring.datasource.username=tester",
    "spring.datasource.password=testpass",
    "spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver",
    "spring.jpa.hibernate.ddl-auto=validate",
    "spring.jpa.open-in-view=false",
    "spring.flyway.enabled=true"
})
class FlywayMySqlTest {
    @Autowired JdbcTemplate db;
    @Autowired OrderService orders;
    @MockitoBean ProductRedisCache cache;

    @Test
    void schemaMatchesTheFourCourseMigrations() {
        assertEquals("course_it", db.queryForObject("SELECT DATABASE()", String.class));
        var versions = db.queryForList("""
                SELECT version FROM flyway_schema_history
                WHERE success = 1 AND version IS NOT NULL ORDER BY installed_rank
                """, String.class);
        assertEquals(List.of("1", "2", "3", "4"), versions);

        String rating = db.queryForObject("""
                SELECT column_type FROM information_schema.columns
                WHERE table_schema = DATABASE() AND table_name = 'products'
                AND column_name = 'rating'
                """, String.class);
        assertEquals("decimal(3,1)", rating);

        Integer indexes = db.queryForObject("""
                SELECT COUNT(*) FROM information_schema.statistics
                WHERE table_schema = DATABASE() AND table_name = 'products'
                AND index_name = 'idx_product_price' AND column_name = 'price'
                """, Integer.class);
        assertEquals(1, indexes.intValue());
    }

    @Test
    void missingProductRollsBackTheHeader() {
        String sql = "SELECT COUNT(*) FROM orders";
        Long before = db.queryForObject(sql, Long.class);
        var line = OrderItemRequestDto.builder().productId(-1L).quantity(1).build();
        var body = CreateOrderRequestDTO.builder().orderItems(List.of(line)).build();
        assertThrows(ResourceNotFoundException.class, () -> orders.createOrder(body));
        assertEquals(before, db.queryForObject(sql, Long.class));
    }
}
```

```bat
docker compose --profile it up -d --wait mysql-test
gradlew.bat test -PmysqlIT --tests "*FlywayMySqlTest" --rerun-tasks
```

Expected · 2 MySQL tests pass.

### Run all tests and build the JAR

```bat
gradlew.bat clean test bootJar -PmysqlIT
start "" "build\reports\tests\test\index.html"
dir build\libs\fakecommerce.jar
docker compose --profile it stop mysql-test
```

- [ ] **Check** · The full report shows 82 tests with zero failures. Keep MySQL and Redis running for the local JVM.  
Next → [12 Local API](#step-12-local-api)

## Step 12 Local API

Open two Windows Command Prompt windows in the project root. Keep CMD 2 open to preserve the IDs. Run each line separately.

**CMD 1**

```bat
gradlew.bat bootRun
```

**CMD 2**

```bat
set "API=http://127.0.0.1:8080/api/v1"
curl.exe -fsS http://127.0.0.1:8080/actuator/health
```

Wait for `UP`, then verify the four migrations on the application database.

```bat
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce -e "SELECT version, success FROM flyway_schema_history ORDER BY installed_rank"
```

Expect versions 1–4 with `success = 1`. Run the next four examples in CMD 2 without restarting Spring.

### Create the category

Enter the number from `data.id` at each prompt. Keep CMD 2 open.

```bat
curl.exe -i "%API%/categories" -H "Content-Type: application/json" -d "{\"name\":\"Electronics\"}"
```

```bat
set /p "CAT=Enter category ID: "
curl.exe -i "%API%/categories/%CAT%"
curl.exe -i "%API%/categories/abc"
curl.exe -i "%API%/categories/9223372036854775807"
```

- [ ] **Expected** · 201 → 200 → 400 → 404.

### Create products and verify Redis

```bat
curl.exe -i "%API%/products" -H "Content-Type: application/json" -d "{\"title\":\"Keyboard\",\"price\":120,\"rating\":4.5,\"categoryId\":%CAT%}"
```

```bat
set /p "KEY=Enter keyboard ID: "
```

```bat
curl.exe -i "%API%/products" -H "Content-Type: application/json" -d "{\"title\":\"Mouse\",\"price\":40,\"rating\":4.0,\"categoryId\":%CAT%}"
```

```bat
set /p "MOUSE=Enter mouse ID: "
```

```bat
curl.exe -i "%API%/products/%KEY%/details"
curl.exe -i "%API%/products/search?categoryName=Electronics"
curl.exe -i "%API%/products/categories"
curl.exe -i "%API%/products/%KEY%"
curl.exe -i "%API%/products/%KEY%"
docker compose exec -T redis redis-cli TTL product:summary:%KEY%
```

- [ ] **Expected** · Two 201 responses, Electronics in details, cache miss then hit, positive TTL.

### Place and update the order

```bat
curl.exe -i "%API%/orders" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%KEY%,\"quantity\":2},{\"productId\":%MOUSE%,\"quantity\":1}]}"
```

```bat
set /p "OID=Enter order ID: "
curl.exe -i "%API%/orders/%OID%/summary"
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce -e "SELECT product_id,quantity FROM order_products WHERE order_id=%OID% AND deleted_at IS NULL"
```

**Expected** · PENDING, 3 units, 280.00.

**INCREMENT → 400.00**

```bat
curl.exe -i -X PUT "%API%/orders/%OID%" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%KEY%,\"action\":\"INCREMENT\",\"quantity\":1}]}"
curl.exe -i "%API%/orders/%OID%/summary"
```

**DECREMENT → 280.00**

```bat
curl.exe -i -X PUT "%API%/orders/%OID%" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%KEY%,\"action\":\"DECREMENT\",\"quantity\":1}]}"
curl.exe -i "%API%/orders/%OID%/summary"
```

**REMOVE → 240.00**

```bat
curl.exe -i -X PUT "%API%/orders/%OID%" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%MOUSE%,\"action\":\"REMOVE\",\"quantity\":0}]}"
curl.exe -i "%API%/orders/%OID%/summary"
```

**ADD → 320.00**

```bat
curl.exe -i -X PUT "%API%/orders/%OID%" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%MOUSE%,\"action\":\"ADD\",\"quantity\":2}]}"
curl.exe -i "%API%/orders/%OID%/summary"
```

```bat
curl.exe -i -X PUT "%API%/orders/%OID%" -H "Content-Type: application/json" -d "{\"status\":\"SHIPPED\"}"
curl.exe -i "%API%/orders/%OID%/summary"
```

### Check rollback and N+1

```bat
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce -e "SELECT COUNT(*) FROM orders"
curl.exe -i "%API%/orders" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":-1,\"quantity\":1}]}"
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce -e "SELECT COUNT(*) FROM orders"
curl.exe -i "%API%/orders" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%KEY%,\"quantity\":1}]}"
curl.exe -i "%API%/orders"
```

- [ ] **Expected** · SHIPPED, 4 units, 320.00. The failed POST returns 404 with no row count change. For the last GET, look for one header query and one batch query.

### Review the keyboard

```bat
curl.exe -i "%API%/reviews" -H "Content-Type: application/json" -d "{\"order\":{\"id\":%OID%},\"product\":{\"id\":%KEY%},\"rating\":4.5,\"comment\":\"Great keyboard\"}"
```

Use the top-level `id`.

```bat
set /p "RID=Enter review ID: "
curl.exe -i "%API%/reviews/%RID%"
curl.exe -i "%API%/reviews/product/%KEY%"
curl.exe -i "%API%/reviews/order/%OID%"
```

- [ ] **Expected** · Both lists contain the same review ID.

- [ ] **Check** · Both review lookups return the same ID. Stop the local JVM with Ctrl+C in CMD 1 before starting the container.  
Next → [13 Docker image](#step-13-docker-image)

## Step 13 Docker image

```text
127.0.0.1:8080 --> app:8080
                      +--> mysql:3306
                      +--> redis:6379
```

The Dockerfile copies only the JAR already built by Gradle. Keep the host JVM stopped. Compose overrides the bind address and connection settings inside the container.

**`Dockerfile`**

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/fakecommerce.jar /app/app.jar
USER 10001:10001
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

**`.dockerignore`**

```text
**
!build/
!build/libs/
!build/libs/fakecommerce.jar
```

Stop the local JVM first.

```bat
docker compose --profile app up -d --build app
docker compose logs --tail=40 app
```

After startup, run in CMD 2.

```bat
set "API=http://127.0.0.1:8080/api/v1"
curl.exe -fsS http://127.0.0.1:8080/actuator/health
```

Use CMD 2 for the next sequence. Keep the container running while you test.

### Checkout commands

Use these commands again in Kubernetes. Start with fresh IDs for each run. After each `set /p` prompt, enter the numeric ID from `data.id` or the review’s top-level `id`.

**1 · Create a category and product**

```bat
curl.exe -i "%API%/categories" -H "Content-Type: application/json" -d "{\"name\":\"Electronics\"}"
```

```bat
set /p "CAT=Enter category ID: "
```

```bat
curl.exe -i "%API%/products" -H "Content-Type: application/json" -d "{\"title\":\"Keyboard\",\"price\":120,\"rating\":4.5,\"categoryId\":%CAT%}"
```

```bat
set /p "KEY=Enter keyboard ID: "
curl.exe -i "%API%/products/%KEY%"
curl.exe -i "%API%/products/%KEY%"
curl.exe -i "%API%/products/%KEY%/details"
```

**2 · Order two keyboards, then add one**

```bat
curl.exe -i "%API%/orders" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%KEY%,\"quantity\":2}]}"
```

```bat
set /p "OID=Enter order ID: "
curl.exe -i "%API%/orders/%OID%/summary"
```

```bat
curl.exe -i -X PUT "%API%/orders/%OID%" -H "Content-Type: application/json" -d "{\"orderItems\":[{\"productId\":%KEY%,\"action\":\"INCREMENT\",\"quantity\":1}]}"
curl.exe -i "%API%/orders/%OID%/summary"
```

**Expected** · 240.00 → 360.00.

**3 · Post and retrieve a review**

```bat
curl.exe -i "%API%/reviews" -H "Content-Type: application/json" -d "{\"order\":{\"id\":%OID%},\"product\":{\"id\":%KEY%},\"rating\":4.5,\"comment\":\"Great keyboard\"}"
```

```bat
set /p "RID=Enter review ID: "
curl.exe -i "%API%/reviews/product/%KEY%"
curl.exe -i "%API%/reviews/order/%OID%"
```

**4 · Delete only this checkout’s rows**

Verify the IDs first. The GET requests after deletion should return 404.

```bat
echo %RID% %OID% %KEY% %CAT%
```

```bat
curl.exe -i -X DELETE "%API%/reviews/%RID%"
curl.exe -i -X DELETE "%API%/orders/%OID%"
curl.exe -i "%API%/orders/%OID%"
curl.exe -i -X DELETE "%API%/products/%KEY%"
curl.exe -i "%API%/products/%KEY%"
curl.exe -i -X DELETE "%API%/categories/%CAT%"
```

### Finish the Docker run

Only run the next block for Docker Compose.

```bat
docker compose logs app | findstr /C:"Cache hit" /C:"Cache miss"
docker compose --profile app down
```

- [ ] **Check** · Health UP, 240 → 360 and two expected 404 responses. The Docker image remains available for kind.  
Next → [14 Kubernetes](#step-14-kubernetes)

## Step 14 Kubernetes

Use kind and kubectl. The cluster starts with a separate database. Use the existing `fakecommerce:local-v1` image from step 13.

```text
Laptop 127.0.0.1:8081
          | kubectl port-forward
          v
   Service shop:80
          |
   Deployment shop:8080
      +---+------------------+
      v                      v
 Service mysql:3306      Service redis:6379
      |                      |
 MySQL pod --> PVC        Redis pod
```

### Create the local cluster

```bat
kind create cluster --name fc-lab --wait 120s
kind load docker-image fakecommerce:local-v1 --name fc-lab
kubectl --context kind-fc-lab get nodes
kubectl --context kind-fc-lab get storageclass
kubectl --context kind-fc-lab create namespace shop
```

### MySQL and Redis

**`k8s/01-data.yaml`**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: shop-db
type: Opaque
stringData:
  MYSQL_DATABASE: fakecommerce
  MYSQL_USER: lab
  MYSQL_PASSWORD: labpass
  MYSQL_ROOT_PASSWORD: localroot
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shop-data
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 2Gi
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  selector:
    app: mysql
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
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.4
        ports:
        - containerPort: 3306
        envFrom:
        - secretRef:
            name: shop-db
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
          subPath: mysql
        readinessProbe:
          exec:
            command:
            - sh
            - -c
            - mysql -h127.0.0.1 -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SELECT 1"
          timeoutSeconds: 4
          periodSeconds: 5
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: shop-data
---
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector:
    app: redis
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
  strategy:
    type: RollingUpdate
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
        image: redis:7.4-alpine
        ports:
        - containerPort: 6379
        readinessProbe:
          exec:
            command:
            - redis-cli
            - ping
          periodSeconds: 5
```

```bat
kubectl --context kind-fc-lab -n shop apply -f k8s\01-data.yaml
kubectl --context kind-fc-lab -n shop get pvc
kubectl --context kind-fc-lab -n shop rollout status deployment/mysql --timeout=6m
kubectl --context kind-fc-lab -n shop rollout status deployment/redis --timeout=3m
kubectl --context kind-fc-lab -n shop get pods,svc
```

### Spring Boot

**`k8s/02-shop.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
  ports:
  - port: 80
    targetPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 1
  strategy:
    type: RollingUpdate
  selector:
    matchLabels:
      app: shop
  template:
    metadata:
      labels:
        app: shop
    spec:
      containers:
      - name: shop
        image: fakecommerce:local-v1
        ports:
        - containerPort: 8080
        imagePullPolicy: Never
        env:
        - name: SERVER_ADDRESS
          value: 0.0.0.0
        - name: SPRING_DATASOURCE_URL
          value: jdbc:mysql://mysql:3306/fakecommerce?sslMode=DISABLED&allowPublicKeyRetrieval=true
        - name: SPRING_DATA_REDIS_HOST
          value: redis
        - name: SPRING_DATA_REDIS_PORT
          value: '6379'
        - name: MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED
          value: 'true'
        - name: SPRING_DATASOURCE_USERNAME
          valueFrom:
            secretKeyRef:
              name: shop-db
              key: MYSQL_USER
        - name: SPRING_DATASOURCE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: shop-db
              key: MYSQL_PASSWORD
        startupProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 48
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8080
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8080
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 5
```

**CMD 1**

```bat
kubectl --context kind-fc-lab -n shop apply -f k8s\02-shop.yaml
kubectl --context kind-fc-lab -n shop rollout status deployment/shop --timeout=5m
kubectl --context kind-fc-lab -n shop logs deployment/shop --tail=40
kubectl --context kind-fc-lab -n shop port-forward service/shop 8081:80
```

**CMD 2**

```bat
set "API=http://127.0.0.1:8081/api/v1"
curl.exe -fsS http://127.0.0.1:8081/actuator/health
```

Run the [checkout commands](#checkout-commands) on port 8081. Use fresh IDs. Stop at the two expected 404 responses. Stop forwarding with Ctrl+C in CMD 1.

### Test two replicas

**CMD 1**

```bat
kubectl --context kind-fc-lab -n shop scale deployment/shop --replicas=2
kubectl --context kind-fc-lab -n shop rollout status deployment/shop --timeout=5m
kubectl --context kind-fc-lab -n shop get pods -l app=shop
```

Enter the first running pod name.

```bat
set /p "POD1=First pod name: "
```

```bat
kubectl --context kind-fc-lab -n shop port-forward pod/%POD1% 8082:8080
```

**CMD 2** · Enter the second pod name.

```bat
set /p "POD2=Second pod name: "
```

```bat
kubectl --context kind-fc-lab -n shop port-forward pod/%POD2% 8083:8080
```

**CMD 3** · Write through pod 1 and read through pod 2.

```bat
curl.exe -i "http://127.0.0.1:8082/api/v1/categories" -H "Content-Type: application/json" -d "{\"name\":\"Replica check\"}"
```

```bat
set /p "CAT=Enter category ID: "
curl.exe -i "http://127.0.0.1:8083/api/v1/categories/%CAT%"
```

- [ ] **Step 14 passed** · Port 8081 passes checkout. Pod 2 returns Replica check with the same ID.

### Rebuild after a code change

Stop both port forwards with Ctrl+C.

```bat
gradlew.bat test bootJar
docker build -t fakecommerce:local-v2 .
kind load docker-image fakecommerce:local-v2 --name fc-lab
```

```bat
kubectl --context kind-fc-lab -n shop set image deployment/shop shop=fakecommerce:local-v2
kubectl --context kind-fc-lab -n shop rollout status deployment/shop --timeout=5m
kubectl --context kind-fc-lab -n shop port-forward service/shop 8081:80
```

Repeat the [checkout commands](#checkout-commands) on 8081. Update the image in `k8s/02-shop.yaml` before reapplying it.

### Pause the lab

```bat
kubectl --context kind-fc-lab -n shop scale deployment/shop deployment/mysql deployment/redis --replicas=0
```
