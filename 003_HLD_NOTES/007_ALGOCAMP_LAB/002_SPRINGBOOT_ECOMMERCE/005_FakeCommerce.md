# 005 · FakeCommerce | Class relationships, implementation and testing

## 1. Requirements

Build a catalog with a category and two products. Create an order, change its lines, verify the total, post a review and trace a request in New Relic. Start with Java 21 and an empty database.

[Associations](#links) · [Setup](#setup) · [Flyway](#sql) · [Entities](#model) · [Repositories](#repos) · [DTOs](#dto) · [Errors](#errors) · [Adapters](#map) · [Services](#service) · [Controllers](#web) · [cURL](#run) · [Unit](#unit) · [Integration](#integration) · [E2E](#e2e) · [New Relic](#nr) · [Checklist](#last)

| Layer | What you will prove |
|---|---|
| Catalog | Two products can reference Electronics |
| Order | Two keyboards at 120 and one mouse at 40 total 280 |
| Review | A review links a product and an order |
| Unit | Mockito isolates one service from all collaborators |
| Integration | MockMvc exercises Spring. A separate MySQL test verifies Flyway and rollback |
| E2E | A real client reaches the running JAR, MySQL and Redis |
| Monitoring | APM receives HTTP traffic and a startup event identifies the migrated schema |

**How to use this guide.** Copy the first expandable file at each step. For changed files the second panel preserves your original for comparison. Never create both versions. All diagrams use plain text. Keep the course spelling `OrderRespository` and `OrderproductsRepository` because the pasted tests import those names.

<details>
<summary>Scope and differences from the paste</summary>

- The course Java source, four SQL migrations and supplied test classes are preserved in the code panels. The working path corrects two category queries, the order status and review column mappings, lazy JSON serialization, order-list fetching, Redis invalidation and test configuration. It retains the original service rules, DTOs and endpoints.
- The previous guide added extra validation and an inverse collection. This version follows the paste. There is no wishlist, order.items entity collection or automatic check that a reviewed product was purchased. Use valid quantities, unique product IDs per order and valid references. Product totals use current prices.
- The paste omits a Gradle build. Added files supply it, local infrastructure, two extra verification layers and New Relic. Use the local configuration below. The course’s separate OpenTelemetry log appender and ELK/Grafana infrastructure are optional and excluded from this run. No original credentials are reproduced.
- This is a local learning project. It lacks authentication, stock protection, full input validation and historical price snapshots. The custom delete exception exists, but the pasted services do not enforce parent deletion guards.

</details>

<a id="links"></a>
## 2. Read the associations first

### How to read the class diagrams

Read each box from top to bottom. The first section names the class, the second lists its fields and the third shows selected methods. A class without fields skips the middle section. Related classes show only a few members to keep the diagram narrow.

| Symbol or label | Meaning |
|---|---|
| `-` / `+` / `~` | Private / public / package-private |
| `extends` | Inherits from a class or interface |
| `belongs to 1` | A required reference on the current object |
| `0..1` / `0..*` | Optional single value / zero or more values |
| `uses`, `queries`, `maps with` | A collaborator, not a database relationship |
| `...` | Some parameters or generic types are omitted |

### Which class owns the relationship?

```text
+----------------------+                +----------------------+
|       Category       |                |        Order         |
+----------------------+                +----------------------+
| - String name        |                | - OrderStatus status |
+----------------------+                +----------------------+
| + getName()          |                | + getStatus()        |
+----------------------+                +----------------------+
           1                                       1
           ^                                       ^
           | category_id                           | order_id
         0..*                                    0..*
+----------------------+                +----------------------+
|       Product        |                |    OrderProducts     |
+----------------------+                +----------------------+
| - String title       |   product_id   | - Order order        |
| - BigDecimal price   | 1 <------ 0..* | - Product product    |
+----------------------+                | - Integer quantity   |
| + getPrice()         |                +----------------------+
+----------------------+                | + getQuantity()      |
                                        +----------------------+
```

Arrows in the overview point from the row storing a foreign key to the row it references. Each product belongs to one category. Many order lines can refer to the same product. The order header has no Java collection in the course code.

### A review has two required references

```text
                   +--------------------------+
                   |          Review          |
                   +--------------------------+
                   | - String comment         |
                   | - Order order            |
                   | - Product product        |
                   | - BigDecimal rating      |
                   +--------------------------+
                   | + getOrder() : Order     |
                   | + getProduct() : Product |
                   +--------------------------+
                                 |
              +------------------+----------------+
              |                                   |
          reviews 1                          refers to 1
              |                                   |
              v                                   v
+--------------------------+      +------------------------------+
|         Product          |      |            Order             |
+--------------------------+      +------------------------------+
| - String title           |      | - OrderStatus status         |
| - BigDecimal price       |      +------------------------------+
+--------------------------+      | + getStatus() : OrderStatus  |
| + getTitle() : String    |      +------------------------------+
+--------------------------+
```

Both references must exist. The two foreign keys alone cannot prove the reviewed product was part of the order. That check would require looking up the pair in `order_products`.

| Object being saved | Set this reference | Column written |
|---|---|---|
| Product | `.category(category)` | products.category_id |
| OrderProducts | `.order(order)` | order_products.order_id |
| Same OrderProducts | `.product(product)` | order_products.product_id |
| Review | `order.id` and `product.id` in the request | reviews.order_id and product_id |

**Why a join entity?** A product can appear in many orders and an order can contain many products. A third value, quantity, belongs to that pair. The course uses two owning `@ManyToOne` fields in OrderProducts. A parent collection is optional. Here a repository finds the children.

```text
Order 1 (PENDING)
  |
  +-- line 1 --> product 1, Keyboard, 2 x 120 = 240
  +-- line 2 --> product 2, Mouse,    1 x  40 =  40
                                         Total = 280
```

<a id="setup"></a>
## 3. Set up a fresh project

Use IntelliJ, JDK 21, Gradle 8.14.3 Groovy DSL, Docker Compose v2 and Bash or Git Bash. Create an empty Gradle project called FakeCommerce. Keep the wrapper, remove sample classes, reload Gradle and enable annotation processing. With a local Gradle installation you can generate the wrapper using `gradle wrapper --gradle-version 8.14.3`. Run commands from the project root.

```text
FakeCommerce/
  build.gradle       settings.gradle       compose.yaml
  src/main/java/com/example/FakeCommerce/
  src/main/resources/db/migration/
  src/test/java/com/example/FakeCommerce/
  src/test/resources/
  newrelic/
  scripts/
```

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
    implementation 'com.newrelic.agent.java:newrelic-api:9.5.0'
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

configurations { nrAgent }
dependencies {
    nrAgent('com.newrelic.agent.java:newrelic-agent:9.5.0') { transitive = false }
}
tasks.register('copyAgent', Copy) {
    from configurations.nrAgent
    into layout.buildDirectory.dir('nr')
    rename { 'newrelic.jar' }
}
tasks.named('bootJar') { archiveFileName = 'fakecommerce.jar' }
tasks.named('test') {
    useJUnitPlatform()
    if (!project.hasProperty('mysqlIT')) {
        exclude '**/FlywayMySqlTest.class'
    }
}
```

**`compose.yaml`**

```yaml
name: fakecommerce_course
services:
  mysql:
    image: mysql:8.4
    ports: ["127.0.0.1:3316:3306"]
    environment:
      MYSQL_DATABASE: fakecommerce
      MYSQL_USER: lab
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: localroot
    volumes: ["shop:/var/lib/mysql"]
    healthcheck:
      test: ["CMD", "mysql", "-h127.0.0.1", "-ulab", "-plabpass", "fakecommerce", "-e", "SELECT 1"]
      interval: 3s
      timeout: 3s
      retries: 45
  mysql-test:
    image: mysql:8.4
    profiles: ["it"]
    ports: ["127.0.0.1:3317:3306"]
    environment:
      MYSQL_DATABASE: course_it
      MYSQL_USER: tester
      MYSQL_PASSWORD: testpass
      MYSQL_ROOT_PASSWORD: localtest
    tmpfs: ["/var/lib/mysql"]
    healthcheck:
      test: ["CMD", "mysql", "-h127.0.0.1", "-utester", "-ptestpass", "course_it", "-e", "SELECT 1"]
      interval: 3s
      timeout: 3s
      retries: 45
  redis:
    image: redis:7.4-alpine
    ports: ["127.0.0.1:6385:6379"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 3s
      timeout: 3s
      retries: 20
volumes:
  shop:
```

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

Use these loopback credentials only for the lab. Stop any previous project using the same ports. Run `docker compose up -d --wait` and `docker compose ps`. Only mysql and redis should start.

<a id="sql"></a>
## 4. Let Flyway build MySQL

```text
V1  tables and foreign keys
 |   products.rating begins as VARCHAR
 v
V2  rating becomes DECIMAL(3,1)
 |
 v
V3  reviews --> orders and products
 |
 v
V4  index on products.price
 |
 v
Hibernate validates --> Spring starts --> New Relic startup event
```

Create all four files before startup. Preserve the two underscores and filenames. For an existing schema use its original migration files to avoid checksum drift. Add a new version for future changes.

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

**`src/main/resources/db/migration/V2__update_rating_to_decimal.sql`**

```sql
ALTER TABLE products MODIFY COLUMN rating DECIMAL(3, 1) NOT NULL;
```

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

**`src/main/resources/db/migration/V4__add_product_price_index.sql`**

```sql
CREATE INDEX idx_product_price ON products (price);
```

<a id="model"></a>
## 5. Application and entities

### 01 · FakeCommerceApplication.java

`src/main/java/com/example/FakeCommerce/FakeCommerceApplication.java`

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

Keep this class above all subpackages so component scanning finds them.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 02 · JpaAuditingConfig.java

`src/main/java/com/example/FakeCommerce/config/JpaAuditingConfig.java`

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

Enable JPA auditing once. The listener fills the timestamps on insert and update.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@Configuration
@EnableJpaAuditing
public class JpaAuditingConfig {
    
}
```

</details>

### 03 · BaseEntity.java

`src/main/java/com/example/FakeCommerce/schema/BaseEntity.java`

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

Five entities inherit id, createdAt, updatedAt and deletedAt. Auditing fills the timestamps. No base table is created.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 04 · Category.java

`src/main/java/com/example/FakeCommerce/schema/Category.java`

```text
                  +--------------------------+
                  |         Category         |
                  +--------------------------+
                  | - String name            |
                  +--------------------------+
                  | + getName() : String     |
                  +--------------------------+
                                |
               +----------------+-----------------+
               |                                  |
            extends                      referenced by 0..*
               |                                  |
               v                                  v
+----------------------------+      +--------------------------+
|         BaseEntity         |      |         Product          |
+----------------------------+      +--------------------------+
| - Long id                  |      | - String title           |
| - LocalDateTime createdAt  |      | - BigDecimal price       |
+----------------------------+      +--------------------------+
| + getId() : Long           |      | + getTitle() : String    |
+----------------------------+      +--------------------------+
```

Save Electronics first. Products carry category_id. Category needs no product list for this API.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 05 · Product.java

`src/main/java/com/example/FakeCommerce/schema/Product.java`

```text
          +------------------------------------------+
          |                 Product                  |
          +------------------------------------------+
          | - String title                           |
          | - String description                     |
          | - BigDecimal price                       |
          | - Category category                      |
          | - String image                           |
          | - BigDecimal rating                      |
          +------------------------------------------+
          | + getTitle() : String                    |
          | + getCategory() : Category               |
          | + setCategory(Category category) : void  |
          +------------------------------------------+
                                |
               +----------------+-----------------+
               |                                  |
            extends                         belongs to 1
               |                                  |
               v                                  v
+----------------------------+      +--------------------------+
|         BaseEntity         |      |         Category         |
+----------------------------+      +--------------------------+
| - Long id                  |      | - String name            |
| - LocalDateTime createdAt  |      +--------------------------+
+----------------------------+      | + getName() : String     |
| + getId() : Long           |      +--------------------------+
+----------------------------+
```

The product owns category_id. JsonIgnore keeps a detached category proxy out of entity JSON. The details endpoint still maps its name explicitly.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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
    private Category category;

    private String image;
    
    @Column(nullable = false)
    private BigDecimal rating;
}
```

</details>

### 06 · OrderStatus.java

`src/main/java/com/example/FakeCommerce/schema/OrderStatus.java`

```text
 +----------------------------+
 |        OrderStatus         |
 +----------------------------+
 | PENDING                    |
 | SHIPPED                    |
 | DELIVERED                  |
 | CANCELLED                  |
 +----------------------------+
 | + values() : OrderStatus[] |
 +----------------------------+
               |
            used by
               |
               v
+------------------------------+
|            Order             |
+------------------------------+
| - OrderStatus status         |
+------------------------------+
| + getStatus() : OrderStatus  |
+------------------------------+
```

The ordinal mapping is PENDING 0, SHIPPED 1, DELIVERED 2 and CANCELLED 3.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.schema;

public enum OrderStatus {
    PENDING,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

</details>

### 07 · Order.java

`src/main/java/com/example/FakeCommerce/schema/Order.java`

```text
                 +------------------------------+
                 |            Order             |
                 +------------------------------+
                 | - OrderStatus status         |
                 +------------------------------+
                 | + getStatus() : OrderStatus  |
                 +------------------------------+
                                 |
               +-----------------+-----------------+
               |                                   |
            extends                           status 0..1
               |                                   |
               v                                   v
+----------------------------+      +----------------------------+
|         BaseEntity         |      |        OrderStatus         |
+----------------------------+      +----------------------------+
| - Long id                  |      | PENDING                    |
| - LocalDateTime createdAt  |      | SHIPPED                    |
+----------------------------+      +----------------------------+
| + getId() : Long           |      | + values() : OrderStatus[] |
+----------------------------+      +----------------------------+
```

The course header stores status only. Bind its ordinal to V1 SMALLINT explicitly. Never reorder the enum without a data migration.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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

    private OrderStatus status;

}
```

</details>

### 08 · OrderProducts.java

`src/main/java/com/example/FakeCommerce/schema/OrderProducts.java`

```text
             +--------------------------------------+
             |            OrderProducts             |
             +--------------------------------------+
             | - Order order                        |
             | - Product product                    |
             | - Integer quantity                   |
             +--------------------------------------+
             | + getOrder() : Order                 |
             | + getProduct() : Product             |
             | + getQuantity() : Integer            |
             | + setOrder(Order order) : void       |
             | + setProduct(Product product) : void |
             +--------------------------------------+
                                 |
                +----------------+------------------+
                |                                   |
          belongs to 1                        references 1
                |                                   |
                v                                   v
+------------------------------+      +--------------------------+
|            Order             |      |         Product          |
+------------------------------+      +--------------------------+
| - OrderStatus status         |      | - String title           |
+------------------------------+      | - BigDecimal price       |
| + getStatus() : OrderStatus  |      +--------------------------+
+------------------------------+      | + getTitle() : String    |
                                      +--------------------------+
```

Each object is one line. Set order and product on that object. The course does not need an inverse collection.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 09 · Review.java

`src/main/java/com/example/FakeCommerce/schema/Review.java`

```text
                   +--------------------------+
                   |          Review          |
                   +--------------------------+
                   | - String comment         |
                   | - Order order            |
                   | - Product product        |
                   | - BigDecimal rating      |
                   +--------------------------+
                   | + getOrder() : Order     |
                   | + getProduct() : Product |
                   +--------------------------+
                                 |
              +------------------+----------------+
              |                                   |
          reviews 1                          refers to 1
              |                                   |
              v                                   v
+--------------------------+      +------------------------------+
|         Product          |      |            Order             |
+--------------------------+      +------------------------------+
| - String title           |      | - OrderStatus status         |
| - BigDecimal price       |      +------------------------------+
+--------------------------+      | + getStatus() : OrderStatus  |
| + getTitle() : String    |      +------------------------------+
+--------------------------+
```

The course uses a TEXT column for comment. The two references are supplied as nested IDs. Their foreign keys only check that both parents exist.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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

</details>

<a id="repos"></a>
## 6. Repositories

### 10 · CategoryRepository.java

`src/main/java/com/example/FakeCommerce/repositories/CategoryRepository.java`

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

Inherited save, findAll and findById cover catalog groups.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.repositories;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import com.example.FakeCommerce.schema.Category;

@Repository
public interface CategoryRepository extends JpaRepository<Category, Long> {
    
}
```

</details>

### 11 · ProductRepository.java

`src/main/java/com/example/FakeCommerce/repositories/ProductRepository.java`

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

Keep the course method names for Mockito. The queries navigate p.category.name because products stores category_id. A String cannot be compared directly to a Category entity.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

```java
package com.example.FakeCommerce.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import com.example.FakeCommerce.schema.Product;

@Repository
public interface ProductRepository extends JpaRepository<Product, Long> {
    
    List<Product> findByCategory(String category);

    @Query(nativeQuery = true, value = "SELECT DISTINCT category FROM products")
    List<String> findAllCategories();


    @Query("SELECT p FROM Product p JOIN FETCH p.category WHERE p.id = :id")
    List<Product> findProductWithDetailsById(Long id);
}
```

</details>

### 12 · OrderRespository.java

`src/main/java/com/example/FakeCommerce/repositories/OrderRespository.java`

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

The pasted spelling includes an extra s. Keep it everywhere, including mocks. JpaRepository supplies save, findAll, findById and delete.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.repositories;


import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;

import com.example.FakeCommerce.schema.Order;

public interface OrderRespository extends JpaRepository<Order, Long> {

    
}
```

</details>

### 13 · OrderproductsRepository.java

`src/main/java/com/example/FakeCommerce/repositories/OrderproductsRepository.java`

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

The single-order query loads products with lines. The additional IN query loads all lines for a page of order IDs in one round trip.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

```java
package com.example.FakeCommerce.repositories;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;

import com.example.FakeCommerce.schema.Order;
import com.example.FakeCommerce.schema.OrderProducts;


public interface OrderproductsRepository extends JpaRepository<OrderProducts, Long> {
    
    List<OrderProducts> findByOrderId(Long orderId);

    @Query("SELECT op FROM OrderProducts op JOIN FETCH op.product WHERE op.order = :order")
    List<OrderProducts> findByOrderWithProduct(Order order);
    
}
```

</details>

### 14 · ReviewRepository.java

`src/main/java/com/example/FakeCommerce/repositories/ReviewRepository.java`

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

Find reviews by either parent. The adapter only reads their IDs.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

<a id="dto"></a>
## 7. Request and response DTOs

### 15 · CreateCategoryRequestDto.java

`src/main/java/com/example/FakeCommerce/dtos/CreateCategoryRequestDto.java`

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

Accept one nonblank name.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 16 · CreateProductRequestDto.java

`src/main/java/com/example/FakeCommerce/dtos/CreateProductRequestDto.java`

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

Keep price and rating decimal. Only the server loads Category.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 17 · GetProductResponseDto.java

`src/main/java/com/example/FakeCommerce/dtos/GetProductResponseDto.java`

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

The normal catalog response skips the lazy category.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 18 · GetProductWithDetailsResponseDto.java

`src/main/java/com/example/FakeCommerce/dtos/GetProductWithDetailsResponseDto.java`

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

SuperBuilder supplies the base product fields and the extra category name.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 19 · OrderItemRequestDto.java

`src/main/java/com/example/FakeCommerce/dtos/OrderItemRequestDto.java`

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

The course defaults omitted quantity to one. Send positive quantities.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 20 · CreateOrderRequestDTO.java

`src/main/java/com/example/FakeCommerce/dtos/CreateOrderRequestDTO.java`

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

orderItems contains a list of IDs and quantities. Send at least one valid line even though the pasted service permits empty orders.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 21 · OrderItemAction.java

`src/main/java/com/example/FakeCommerce/dtos/OrderItemAction.java`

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

The action enum is only used in update JSON.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.dtos;

public enum OrderItemAction {
    ADD,
    REMOVE,
    INCREMENT,
    DECREMENT
}
```

</details>

### 22 · OrderItemActionDto.java

`src/main/java/com/example/FakeCommerce/dtos/OrderItemActionDto.java`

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

ADD uses quantity. INCREMENT and DECREMENT move by one. REMOVE ignores quantity.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 23 · UpdateOrderRequestDto.java

`src/main/java/com/example/FakeCommerce/dtos/UpdateOrderRequestDto.java`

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

Send a status, actions or both. Use one action per product for predictable updates.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 24 · OrderItemResponseDto.java

`src/main/java/com/example/FakeCommerce/dtos/OrderItemResponseDto.java`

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

The adapter calculates subTotal for one line.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 25 · GetOrderResponseDto.java

`src/main/java/com/example/FakeCommerce/dtos/GetOrderResponseDto.java`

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

An order contains a list of flattened line DTOs.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 26 · GetOrderSummaryResponseDto.java

`src/main/java/com/example/FakeCommerce/dtos/GetOrderSummaryResponseDto.java`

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

Two keyboards and one mouse yield totalItems 3 even though there are two lines.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 27 · GetReviewResponseDto.java

`src/main/java/com/example/FakeCommerce/dtos/GetReviewResponseDto.java`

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

Expose orderId and productId without walking the full object graph.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

<a id="errors"></a>
## 8. Responses and exceptions

### 28 · ApiResponse.java

`src/main/java/com/example/FakeCommerce/utils/ApiResponse.java`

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

The wrapper contains success, message, error and data. Successful review calls bypass it.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 29 · BadRequestException.java

`src/main/java/com/example/FakeCommerce/exceptions/BadRequestException.java`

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

400 · invalid quantity or repeated product. This unchecked exception also rolls back the current service transaction.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.exceptions;

public class BadRequestException extends RuntimeException {
    public BadRequestException(String message) {
        super(message);
    }
}
```

</details>

### 30 · ResourceNotFoundException.java

`src/main/java/com/example/FakeCommerce/exceptions/ResourceNotFoundException.java`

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

404 · missing category, order, product or review. This unchecked exception also rolls back the current service transaction.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.exceptions;

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

</details>

### 31 · ResourceDeletionException.java

`src/main/java/com/example/FakeCommerce/exceptions/ResourceDeletionException.java`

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

409 · another active row still references the resource. This unchecked exception also rolls back the current service transaction.

<details>
<summary>Course code · expand to implement</summary>

```java
package com.example.FakeCommerce.exceptions;

public class ResourceDeletionException extends RuntimeException {
    public ResourceDeletionException(String message) {
        super(message);
    }
}
```

</details>

### 32 · GlobalExceptionHandler.java

`src/main/java/com/example/FakeCommerce/exceptions/GlobalExceptionHandler.java`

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

ResourceNotFoundException maps to 404. The other exception handlers only apply if the corresponding errors are raised.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

<a id="map"></a>
## 9. Mapping adapters

### 33 · OrderAdapter.java

`src/main/java/com/example/FakeCommerce/adapters/OrderAdapter.java`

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

The list path groups lines by order ID. The single-order path still uses findByOrderId. Both paths reuse the course subtotal calculation.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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
        return orders.stream()
                .map(this::mapToGetOrderResponseDto)
                .collect(Collectors.toList());
    }

    public GetOrderResponseDto mapToGetOrderResponseDto(Order order) {

        List<OrderProducts> orderProducts = orderproductsRepository.findByOrderId(order.getId());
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

</details>

### 34 · ReviewAdapter.java

`src/main/java/com/example/FakeCommerce/adapters/ReviewAdapter.java`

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

Read the referenced IDs to flatten the review into a DTO.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

<a id="service"></a>
## 10. Services and association setup

### 35 · CategoryService.java

`src/main/java/com/example/FakeCommerce/services/CategoryService.java`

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

Create Electronics first. Delete children first during cleanup, because soft delete alone does not enforce that order.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 36 · ProductRedisCache.java

`src/main/java/com/example/FakeCommerce/services/cache/ProductRedisCache.java`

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

A Redis key uses the product ID. The course uses Jackson 3 and a one-minute TTL. The added evict method clears a stale summary on deletion.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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

</details>

### 37 · ProductService.java

`src/main/java/com/example/FakeCommerce/services/ProductService.java`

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

On a cache miss, load the DTO and cache it for one minute. After deleting a product, evict its cached summary. The lab assumes Redis is reachable.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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
    }

    public List<Product> getProductsByCategory(String category) {
        return productRepository.findByCategory(category);
    }

    public List<String> getAllCategories() {
        return productRepository.findAllCategories();
    }

}
```

</details>

```text
POST orderItems
  |
  +-- save PENDING order ----------------> id 1
  +-- findAllById([1, 2]) ---------------> product map
  +-- build OrderProducts(order, product, quantity)
  +-- saveAll(lines) --------------------> order_products
  +-- map response, then commit
  |
  +-- missing product? throw exception --> rollback
```

### 38 · OrderService.java

`src/main/java/com/example/FakeCommerce/services/OrderService.java`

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

Class-level transactions keep the course reads and writes inside a persistence context. Look at createOrder first. It saves the header, resolves IDs and saves lines. A missing product triggers rollback.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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

</details>

### 39 · ReviewService.java

`src/main/java/com/example/FakeCommerce/services/ReviewService.java`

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

The course passes the request entity to save. Always supply existing order and product IDs. It does not guard against a review for an unrelated pair.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

<a id="web"></a>
## 11. Controllers

### 40 · CategoryController.java

`src/main/java/com/example/FakeCommerce/controllers/CategoryController.java`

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

Create, list, fetch and soft-delete categories.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 41 · ProductController.java

`src/main/java/com/example/FakeCommerce/controllers/ProductController.java`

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

Create, search and read products. Use details for the category name.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 42 · OrderController.java

`src/main/java/com/example/FakeCommerce/controllers/OrderController.java`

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

The order paths return wrapped DTOs. The summary endpoint additionally calculates total units and total price.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 43 · ReviewController.java

`src/main/java/com/example/FakeCommerce/controllers/ReviewController.java`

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

POST accepts a Review entity with nested IDs. Reads return flattened DTOs.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

<a id="run"></a>
## 12. Start locally and exercise the API

**Terminal A** · Keep the server running. In IntelliJ you can run FakeCommerceApplication instead of bootRun.

```bash
docker compose up -d --wait
./gradlew clean classes
./gradlew bootRun
```

Windows PowerShell users can use `./gradlew.bat`. Use Bash or Git Bash for terminal B. Wait for four Flyway migrations and the application startup message. These commands exercise the API. Add the automated tests in the next sections.

**Terminal B** · Run all blocks in the same shell. The examples assume fresh IDs. Replace the numeric IDs in URLs and bodies with the returned IDs if your database already contains data. Keep the successful creation calls to one execution.

### A. Create the parent and two products

```bash
API=http://127.0.0.1:8080/api/v1
JSON='Content-Type: application/json'
curl -i "$API/categories" -H "$JSON" -d '{"name":"Electronics"}'
curl -i "$API/categories"
curl -i "$API/categories/1"

curl -i "$API/products" -H "$JSON" -d '{"title":"Keyboard","description":"USB","price":120.00,"categoryId":1,"rating":4.5}'
curl -i "$API/products" -H "$JSON" -d '{"title":"Mouse","price":40.00,"categoryId":1,"rating":4.0}'
curl -i "$API/products"
curl -i "$API/products/1"
curl -i "$API/products/1/details"
curl -i "$API/products/search?categoryName=Electronics"
curl -i "$API/products/categories"
```

Expect 201 for the three POST calls. Details should show `data.category` equal to Electronics. Category search should return two products.

### B. Set two associations per order line

```bash
curl -i "$API/orders" -H "$JSON" -d '{"orderItems":[{"productId":1,"quantity":2},{"productId":2,"quantity":1}]}'
curl -i "$API/orders/1"
curl -i "$API/orders/1/summary"
```

Compare these selected fields inside the summary response’s data object.

```json
{"id":1,"status":"PENDING","totalItems":3,"totalPrice":280.00}
```

### C. Exercise every update action

```bash
curl -i -X PUT "$API/orders/1" -H "$JSON" -d '{"orderItems":[{"productId":1,"action":"INCREMENT"}]}'
curl -i -X PUT "$API/orders/1" -H "$JSON" -d '{"orderItems":[{"productId":1,"action":"DECREMENT"}]}'
curl -i -X PUT "$API/orders/1" -H "$JSON" -d '{"orderItems":[{"productId":2,"action":"REMOVE","quantity":0}]}'
curl -i -X PUT "$API/orders/1" -H "$JSON" -d '{"status":"SHIPPED","orderItems":[{"productId":2,"action":"ADD","quantity":2}]}'
curl -i "$API/orders/1/summary"
```

| After | Keyboards | Mice | Units | Total |
|---|---:|---:|---:|---:|
| Initial order | 2 | 1 | 3 | 280 |
| INCREMENT | 3 | 1 | 4 | 400 |
| DECREMENT | 2 | 1 | 3 | 280 |
| REMOVE | 2 | 0 | 2 | 240 |
| ADD and SHIPPED | 2 | 2 | 4 | 320 |

The removed mouse row remains in MySQL with deleted_at set. ADD inserts a fresh active row.

### D. Connect a review to both parents

```bash
curl -i "$API/reviews" -H "$JSON" -d '{"comment":"Great keyboard","rating":4.5,"order":{"id":1},"product":{"id":1}}'
curl -i "$API/reviews"
curl -i "$API/reviews/1"
curl -i "$API/reviews/product/1"
curl -i "$API/reviews/order/1"
```

The course review POST returns 200. Verify productId 1 and orderId 1. The two filtered lists each contain the same review.

### E. Check order queries and rollback

```bash
curl -i "$API/orders" -H "$JSON" -d '{"orderItems":[{"productId":2,"quantity":1}]}'
curl -i "$API/orders" -H "$JSON" -d '{"orderItems":[{"productId":999999,"quantity":1}]}'
curl -i "$API/orders"
```

Look at the last GET in the SQL log. The original course adapter requests lines per order. The adjusted version uses one header query and one line query with products fetched for all IDs. The missing product POST should return 404 and leave two committed orders. A skipped auto-increment value is normal.

### F. Verify the migrations and totals

```bash
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce <<'SQL'
SELECT version, success FROM flyway_schema_history ORDER BY installed_rank;
SELECT p.title, c.name FROM products p JOIN categories c ON c.id=p.category_id;
SELECT order_id, product_id, quantity, deleted_at FROM order_products ORDER BY id;
SELECT o.id, SUM(op.quantity) AS units, SUM(op.quantity*p.price) AS total
FROM orders o JOIN order_products op ON op.order_id=o.id
JOIN products p ON p.id=op.product_id
WHERE o.deleted_at IS NULL AND op.deleted_at IS NULL AND p.deleted_at IS NULL
GROUP BY o.id ORDER BY o.id;
SELECT id, order_id, product_id, rating FROM reviews;
SQL
```

### G. Optional cleanup of the sample data

Run only after completing the other checks. These DELETE calls soft-delete the sample data. Children go first to avoid leaving active children pointing at hidden parents.

```bash
curl -i -X DELETE "$API/reviews/1"
curl -i -X DELETE "$API/orders/1"
curl -i -X DELETE "$API/orders/2"
curl -i -X DELETE "$API/products/1"
curl -i -X DELETE "$API/products/2"
curl -i -X DELETE "$API/categories/1"
curl -i "$API/products/1"
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce -e "SELECT id,deleted_at FROM products;"
```

Expect HTTP 404 on the last GET. The SQL rows still exist. Hibernate uses @SQLDelete for the update and @SQLRestriction for filtered reads. Native SQL must include the filter explicitly.

Stop the Java process with Ctrl+C. Keep the two containers running for E2E.

<a id="unit"></a>
## 13. Unit tests with JUnit and Mockito

```text
JUnit --> real OrderService --> mock ProductRepository
                            --> mock OrderRespository
                            --> mock OrderproductsRepository
                            --> mock OrderAdapter

No HTTP server, database, Redis or New Relic agent.
```

1. Create the four files below in src/test/java. Gradle has the required test dependencies.
2. Start with CategoryServiceTest. Find the mocked repository and the service with @InjectMocks.
3. Read one test in three passes. Arrange a returned value, call the service, then assert the result or verify a repository call.
4. Run each class. A red unit test points to business logic or mock setup. It cannot prove a database rollback.

| Test | Arrange | Act | Assert |
|---|---|---|---|
| Product cache hit | Cached DTO | getProductById | Cached title and price |
| Missing category | Empty Optional | getCategoryById | ResourceNotFoundException |
| Order update | Existing line | INCREMENT | Quantity increases by one |
| Review delete | Existing review | deleteReview | Repository delete called |

### 44 · CategoryServiceTest.java

`src/test/java/com/example/FakeCommerce/services/CategoryServiceTest.java`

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

7 supplied test methods. Run `./gradlew test --tests "*CategoryServiceTest"`.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 45 · ProductServiceTest.java

`src/test/java/com/example/FakeCommerce/services/ProductServiceTest.java`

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

14 supplied test methods. Run `./gradlew test --tests "*ProductServiceTest"`.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 46 · OrderServiceTest.java

`src/test/java/com/example/FakeCommerce/services/OrderServiceTest.java`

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

24 supplied test methods. Run `./gradlew test --tests "*OrderServiceTest"`.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 47 · ReviewServiceTest.java

`src/test/java/com/example/FakeCommerce/services/ReviewServiceTest.java`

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

11 supplied test methods. Run `./gradlew test --tests "*ReviewServiceTest"`.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

**Run the four service suites together**

```bash
./gradlew test --tests '*ServiceTest'
```

Read `build/reports/tests/test/index.html` after each Gradle run. The report can be replaced by the next run.

<a id="integration"></a>
## 14. Integration tests in four stages

```text
1. MVC slice      MockMvc -> Controller -> mocked service
2. JPA slice      Repository -> Hibernate -> H2
3. Spring flow    MockMvc -> Controller -> Service -> H2
4. MySQL check    Spring -> Flyway -> MySQL 8.4 -> rollback
```

### A. Reuse the course H2 configuration

H2 creates its own schema. Flyway is intentionally disabled for these fast tests. The full MySQL check below overrides the H2 settings. Keep the file in test resources only.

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

### 48 · CategoryControllerTest.java

`src/test/java/com/example/FakeCommerce/controllers/CategoryControllerTest.java`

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

POST JSON and expect HTTP 201 and data.name. Run `./gradlew test --tests "*CategoryControllerTest"`.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### B. Persist, flush, clear and reload

Save a parent and its children. Flush SQL to H2, clear the persistence context, and read the row back. This checks the actual mapping instead of returning the same in-memory entity.

### 49 · TestJpaConfig.java

`src/test/java/com/example/FakeCommerce/config/TestJpaConfig.java`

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

Use TestConfiguration so only the tests that import this class activate it. The full application already has JpaAuditingConfig.

<details>
<summary>Use this file · small compatibility or query change</summary>

```java
package com.example.FakeCommerce.config;

import org.springframework.boot.test.context.TestConfiguration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@TestConfiguration 
@EnableJpaAuditing
public class TestJpaConfig {
    
}
```

</details>

<details>
<summary>Original course version · comparison only</summary>

```java
package com.example.FakeCommerce.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@Configuration 
@EnableJpaAuditing
public class TestJpaConfig {
    
}
```

</details>

### 50 · CategoryRepositoryTest.java

`src/test/java/com/example/FakeCommerce/repositories/CategoryRepositoryTest.java`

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

Soft delete, flush and clear. The category should no longer be visible.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 51 · ProductRepositoryTest.java

`src/test/java/com/example/FakeCommerce/repositories/ProductRepositoryTest.java`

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

Fetch a product with its category and compare fields.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 52 · OrderRepositoryTest.java

`src/test/java/com/example/FakeCommerce/repositories/OrderRepositoryTest.java`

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

Check status and header persistence.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 53 · OrderProductsRepositoryTest.java

`src/test/java/com/example/FakeCommerce/repositories/OrderProductsRepositoryTest.java`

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

Check two matching lines and a fetched product.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

### 54 · ReviewRepositoryTest.java

`src/test/java/com/example/FakeCommerce/repositories/ReviewRepositoryTest.java`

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

Check both parent lookups and empty results.

<details>
<summary>Course code · expand to implement</summary>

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

</details>

```bash
./gradlew test --tests '*RepositoryTest'
```

### C. Test the course checkout through MockMvc

The supplied test loads Spring, mocks the Redis cache and dispatches in memory. It opens no real HTTP port. Its original exclusion list contains a misspelled package and old Redis classes. The adjusted version relies on @MockitoBean.

| Step | Check |
|---|---|
| 1 | Save Electronics and extract its generated ID |
| 2 | Create three products and capture their IDs |
| 3 | POST quantities 2, 1 and 3 |
| 4 | Verify 6 units and 3399.94 |
| 5 | Change status to SHIPPED and verify the same price |
| 6 | Soft-delete and verify 404 |

### 55 · EcomFlowIntegrationTest.java

`src/test/java/com/example/FakeCommerce/integration/EcomFlowIntegrationTest.java`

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

Run `./gradlew test --tests "*EcomFlowIntegrationTest"`. Then run `./gradlew clean test` for all course suites.

<details>
<summary>Use this file · small compatibility or query change</summary>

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

</details>

<details>
<summary>Original course version · comparison only</summary>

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

@SpringBootTest(
    webEnvironment = SpringBootTest.WebEnvironment.MOCK,
    properties = {
        "spring.autoconfigure.exclude="+
            "org.springframeframework.boot.data.redis.autoconfigure.DataRedisAutoConfiguration," +
            "org.springframework.boot.autoconfigure.data.redis.DataRedisReactiveAutoConfiguration," +
            "org.springframework.boot.autoconfigure.data.redis.DataRedisRepositoriesAutoConfiguration",
        "spring.main.allow-bean-definition-overriding=true"
    }
)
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

</details>

### D. Verify real MySQL migrations and rollback

1. Start a separate MySQL container. Port 3317 and database course_it isolate the test from the lab on 3316.
2. Set explicit test properties. Hibernate validates the result of Flyway V1 through V4.
3. Assert the version history, rating column and price index. Submit an unknown product and count committed orders after the service throws.
4. Keep the test method outside a test-managed transaction. The service must finish its rollback before the second count.

```bash
docker compose --profile it up -d --wait mysql-test
```

**`src/test/java/com/example/FakeCommerce/integration/FlywayMySqlTest.java`**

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

```bash
./gradlew test -PmysqlIT --tests '*FlywayMySqlTest' --rerun-tasks
docker compose --profile it logs --tail 20 mysql-test
```

The test container uses temporary storage. Stopping it discards its test data. After the run, use `docker compose --profile it stop mysql-test`. If you add V5 later, update the expected migration list.

<a id="e2e"></a>
## 15. End-to-end test over a real HTTP connection

```text
Python client --> localhost:8080 --> running Spring Boot JAR
                                           |          |
                                         MySQL      Redis
                                           |
                                    Flyway V1 through V4
```

Use Python 3 with its standard library as an external test client. The application remains Java. Run this against the local course database. It creates uniquely named test rows and soft-deletes those same IDs after success. A failure leaves its data available for inspection.

**Terminal A** · Stop any previous server on port 8080 first.

```bash
docker compose up -d --wait
./gradlew bootJar
java -jar build/libs/fakecommerce.jar
```

**Terminal B** · Save this script and run it without Python optimization flags.

**`scripts/e2e.py`**

```python
import json
import uuid
from decimal import Decimal
from urllib.request import Request, urlopen
from urllib.error import HTTPError

base = "http://127.0.0.1:8080/api/v1"
tag = uuid.uuid4().hex[:10]

def call(method, path, body=None, expected=200):
    data = None if body is None else json.dumps(body).encode()
    req = Request(base + path, data=data, method=method,
                  headers={"Content-Type": "application/json"})
    try:
        with urlopen(req, timeout=15) as response:
            status, raw = response.status, response.read()
    except HTTPError as error:
        status, raw = error.code, error.read()
    print(method, path, status)
    assert status == expected, (status, raw[:400])
    return json.loads(raw, parse_float=Decimal) if raw else None

category = call("POST", "/categories", {"name": "E2E-" + tag}, 201)["data"]["id"]
product = call("POST", "/products", {
    "categoryId": category, "title": "Keyboard-" + tag, "price": 120, "rating": 4.5
}, 201)["data"]["id"]
p = f"/products/{product}"
for _ in range(2):
    assert call("GET", p)["data"]["id"] == product
assert call("GET", p + "/details")["data"]["category"] == "E2E-" + tag

order = call("POST", "/orders", {
    "orderItems": [{"productId": product, "quantity": 2}]
}, 201)["data"]["id"]
o = f"/orders/{order}"
summary = call("GET", o + "/summary")["data"]
assert summary["totalItems"] == 2 and summary["totalPrice"] == Decimal("240.00")
call("PUT", o, {"orderItems": [{"productId": product, "action": "INCREMENT"}]})
assert call("GET", o + "/summary")["data"]["totalPrice"] == Decimal("360.00")

review = call("POST", "/reviews", {
    "order": {"id": order}, "product": {"id": product},
    "comment": "Course test", "rating": 4.5
})["id"]
assert any(r["id"] == review for r in call("GET", f"/reviews/order/{order}"))
assert any(r["id"] == review for r in call("GET", f"/reviews/product/{product}"))

call("DELETE", f"/reviews/{review}")
call("DELETE", o)
call("GET", o, expected=404)
call("DELETE", p)
call("GET", p, expected=404)
call("DELETE", f"/categories/{category}")
print("PASS", tag)
```

```bash
python3 scripts/e2e.py
```

Windows users can run `py -3 scripts/e2e.py`. Expect PASS and a unique suffix. Check application logs for a cache miss followed by a hit. Equal JSON alone does not prove a cache hit. The final product GET checks cache invalidation. The course soft-delete leaves physical rows in MySQL.

<a id="nr"></a>
## 16. Monitor the API and Flyway with New Relic

```text
JVM starts with -javaagent
   |
   +--> Flyway migrates MySQL --> Hibernate validates
   |                                |
   |                       ApplicationReadyEvent
   |                                |
   |                       read Flyway history
   |                                |
   |                       CourseSchemaReady event
   |
   +--> HTTP requests --> APM transactions and JDBC timing
```

### A. Keep the two signals separate

The Java agent tracks application traffic. The small listener below reports the current schema version after successful startup. A restart can produce another event even when Flyway applied zero changes. If migration fails before startup finishes, inspect the application log and migration history. An absent ready event alone cannot diagnose the failure.

1. Get the ingest license key for the target New Relic account. Only use synthetic lab data. Starting the agent sends telemetry outside the machine.
2. Keep the key out of Git, Markdown, commands and screenshots. Create the files below. The account key will be read silently at launch.
3. The Gradle build above uses the same pinned version for the API and the external agent. The API dependency alone does not start the agent.

**`.gitignore · append these entries`**

```text
build/
newrelic/*.jar
newrelic/logs/
.env
```

**`newrelic/newrelic.yml`**

```yaml
common: &default_settings
  app_name: FakeCommerce-Course
  agent_enabled: true
  log_level: info
  application_logging:
    forwarding:
      enabled: false
  transaction_tracer:
    record_sql: obfuscated
  custom_insights_events:
    enabled: true
production:
  <<: *default_settings
```

### B. Report the successfully validated schema

This is an addition to the course. Keep it in the main config package. The nr profile isolates monitoring from the default launch and test suites. The SQL reads successful versioned rows only. No user values, SQL text or credentials go into the custom event.

**`src/main/java/com/example/FakeCommerce/config/SchemaReporter.java`**

```text
                 +--------------------------+
                 |      SchemaReporter      |
                 +--------------------------+
                 | - JdbcTemplate db        |
                 +--------------------------+
                 | + report() : void        |
                 +--------------------------+
                               |
              +----------------+----------------+
              |                                 |
      reads history via                    reports via
              |                                 |
              v                                 v
+--------------------------+      +--------------------------+
|       JdbcTemplate       |      |         NewRelic         |
+--------------------------+      +--------------------------+
| + queryForList(...)      |      | + getAgent() : Agent     |
+--------------------------+      +--------------------------+
```

```java
package com.example.FakeCommerce.config;

import com.newrelic.api.agent.NewRelic;
import java.util.Map;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.boot.context.event.ApplicationReadyEvent;
import org.springframework.context.annotation.Profile;
import org.springframework.context.event.EventListener;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Component;

@Slf4j
@Component
@Profile("nr")
@RequiredArgsConstructor
public class SchemaReporter {
    private final JdbcTemplate db;

    @EventListener(ApplicationReadyEvent.class)
    public void report() {
        try {
            var versions = db.queryForList("""
                    SELECT version FROM flyway_schema_history
                    WHERE success = 1 AND version IS NOT NULL
                    ORDER BY installed_rank
                    """, String.class);
            if (versions.isEmpty()) return;

            String version = versions.getLast();
            Map<String, Object> fields = Map.of(
                    "serviceName", "FakeCommerce-Course",
                    "schemaVersion", version,
                    "versionCount", versions.size());
            NewRelic.getAgent().getInsights().recordCustomEvent("CourseSchemaReady", fields);
            log.info("Schema ready at V{}, {} applied versions", version, versions.size());
        } catch (RuntimeException ex) {
            log.warn("Could not report schema metadata", ex);
        }
    }
}
```

### C. Launch with the agent

Stop the previous JAR first. Use Bash in terminal A. The subshell keeps the key out of the parent environment. If the project path contains spaces, retain the quotes.

```bash
./gradlew bootJar copyAgent
(
  read -rsp 'New Relic ingest license key: ' NEW_RELIC_LICENSE_KEY
  echo
  export NEW_RELIC_LICENSE_KEY
  export NEW_RELIC_APP_NAME=FakeCommerce-Course
  java -javaagent:build/nr/newrelic.jar \
    -Dnewrelic.config.file="$PWD/newrelic/newrelic.yml" \
    -Dnewrelic.environment=production \
    -jar build/libs/fakecommerce.jar --spring.profiles.active=nr
)
```

With Windows Git Bash, if Java cannot resolve the absolute file path, use `-Dnewrelic.config.file=newrelic/newrelic.yml` from the project root.

### D. Send traffic and check both signals

In terminal B, run the E2E script again and send a few list requests.

```bash
python3 scripts/e2e.py
for i in {1..10}; do
    curl -fsS http://127.0.0.1:8080/api/v1/products > /dev/null
done
docker compose exec -T mysql mysql -ulab -plabpass fakecommerce -e "SELECT version, success FROM flyway_schema_history ORDER BY installed_rank;"
```

Open New Relic APM and choose FakeCommerce-Course. Allow time for the agent to report. Use the query builder to run each NRQL query separately.

```sql
SELECT latest(schemaVersion), latest(versionCount)
FROM CourseSchemaReady
WHERE serviceName = 'FakeCommerce-Course'
SINCE 30 minutes ago
```

For the four supplied migrations, expect version 4 and count 4. Compare these with the local history. The local log proves the listener ran. The query proves ingestion.

```sql
SELECT count(*), average(duration), percentile(duration, 95)
FROM Transaction
WHERE appName = 'FakeCommerce-Course'
FACET name
SINCE 30 minutes ago
LIMIT 20
```

The duration values are in seconds. Use transaction traces to inspect JDBC calls when a trace is sampled. Use the SQL console log for exact query counts on a specific local request.

| Symptom | First check |
|---|---|
| Agent does not start | Confirm build/nr/newrelic.jar exists and -javaagent appears before -jar |
| No application in APM | Check ingest key, selected account, network access and agent logs |
| HTTP data but no schema event | Confirm nr profile, listener package and startup log. Check custom event settings |
| Flyway checksum mismatch | Restore the applied migration and add a new version. Avoid editing history to silence the error |
| H2 green, MySQL red | Check V1 through V4, column types, test port and test profile overrides |
| Duplicate auditing beans | Use the adjusted TestJpaConfig in test sources only |

### E. Optional migration exercise

To see an actual version change, add this file only **after** the V4 exercise. The test for four versions must then be updated to include version 5. The index is for a demonstration query that filters by category and sorts by price.

**`src/main/resources/db/migration/V5__category_price.sql`**

```sql
CREATE INDEX idx_products_category_price ON products(category_id, price);
```

Rebuild the JAR, restart with the agent and run the schema query again. Expect version 5 and count 5. Restart once more. The event repeats, while the history still has five versioned rows.

<a id="last"></a>
## 17. Completion checklist

| Order | Run | Expected evidence |
|---|---|---|
| 1 | `./gradlew test --tests '*ServiceTest'` | 56 supplied unit test methods |
| 2 | `./gradlew clean test` | 77 supplied test methods including the MVC, repository and MockMvc suites |
| 3 | Start mysql-test and run with -PmysqlIT | Two extra tests for MySQL schema and rollback |
| 4 | Start the JAR and run scripts/e2e.py | PASS plus a unique tag |
| 5 | Launch with nr and repeat E2E | API traffic and the matching schema version in New Relic |

The counts are based on the source annotations. They are expected checks, not a local execution report. To stop the lab, press Ctrl+C in the application terminal and run `docker compose --profile it down`. The main database volume persists. Redis is a disposable cache.

### Documentation

- [Spring Boot 4 starters](https://docs.spring.io/spring-boot/4.0/reference/using/build-systems.html)
- [New Relic Java agent configuration](https://docs.newrelic.com/docs/apm/agents/java-agent/configuration/java-agent-configuration-config-file/)
- [New Relic agent API and custom events](https://docs.newrelic.com/docs/apm/agents/java-agent/api-guides/guide-using-java-agent-api/)
- [Java agent artifact](https://central.sonatype.com/artifact/com.newrelic.agent.java/newrelic-agent)
