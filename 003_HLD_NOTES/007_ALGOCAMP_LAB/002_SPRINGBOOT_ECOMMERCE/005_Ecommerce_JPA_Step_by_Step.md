# 005 · Build a small online shop with Spring Boot and MySQL

[1 · Plan](#plan) · [2 · Setup](#setup) · [3 · Schema](#schema) · [4 · Entities](#entities) · [5 · Queries](#queries) · [6 · DTOs](#dtos) · [7 · Service](#service) · [8 · HTTP](#http) · [9 · Run](#run) · [10 · Test](#test) · [11 · SQL check](#verify) · [Revision](#revision)

<details>
<summary>Jump to any of the 14 Java files</summary>

| Layer | Files in implementation order |
|---|---|
| Startup | [ShopApplication](#java-1) |
| Entities | [BaseEntity](#java-2) · [Product](#java-3) · [User](#java-4) · [PurchaseOrder](#java-5) · [OrderItem](#java-6) |
| Repositories | [ProductRepository](#java-7) · [UserRepository](#java-8) · [OrderRepository](#java-9) |
| DTOs | [Requests](#java-10) · [Views](#java-11) |
| Service | [ShopService](#java-12) |
| HTTP | [ShopController](#java-13) · [ApiErrors](#java-14) |

</details>

<a id="plan"></a>
## 1 · Plan the purchase

**Mira saves a keyboard to her wishlist, then buys one keyboard and two mice.** Build the API from an empty folder. You will create data, place two orders and check how many SQL queries the order history uses.

| Product | Price in RON | Quantity | Line total |
|---|---:|---:|---:|
| Keyboard | 120.00 | 1 | 120.00 |
| Mouse | 40.00 | 2 | 80.00 |
| **First order** | | **3 units** | **200.00** |

```mermaid
flowchart TD
    U["Mira"] --> W["Wishlist"]
    W --> K["Keyboard"]
    U --> O["Order 1 · 200 RON"]
    O --> A["1 × 120 RON"]
    O --> B["2 × 40 RON"]
    A --> K
    B --> M["Mouse"]
    classDef green fill:#dcfce7,stroke:#15803d,color:#14532d
    class O green
```

| Relationship | Java mapping | Where the link lives |
|---|---|---|
| One user has many orders | `User.orders` → `PurchaseOrder.user` | `purchase_orders.user_id` |
| One order has many lines | `PurchaseOrder.items` → `OrderItem.order` | `order_items.order_id` |
| Many lines reference one product | `OrderItem.product` | `order_items.product_id` |
| Many users can save many products | `User.wishlist` | `wishlist(user_id, product_id)` |

**Why introduce OrderItem?** A wishlist only needs two IDs. An order line also remembers how many units were bought and what each cost. If the keyboard becomes more expensive tomorrow, Mira’s receipt must still show 120 RON.

This independent learning project covers a create-and-read workflow. It assumes one currency and an unlimited catalog. Authentication, stock reservation, payment and shipment are outside this exercise.

<a id="setup"></a>
## 2 · Set up the project

```mermaid
flowchart LR
    A["cURL"] --> B["Spring Boot · 8085"]
    B --> C["MySQL · 3315 on host"]
    C --> D["Container · 3306"]
```

Use **Java 21**, Gradle 8.14.3, Docker Compose v2 and Bash or Git Bash. Run Java locally so you can debug in IntelliJ. Docker runs MySQL. Use a Mermaid-compatible Markdown preview for the diagrams.

1. Create a Gradle project called `shop` in IntelliJ with Groovy DSL and JDK 21. Choose Gradle 8.14.3 or generate its wrapper with `gradle wrapper --gradle-version 8.14.3` if Gradle is installed.
2. Keep the wrapper files. Remove any generated sample main class and sample test. Create package `shop` under `src/main/java`.
3. Add the files below. Reload Gradle after editing the build. Enable annotation processing in IntelliJ if Lombok methods appear unresolved.

| Location | Contents |
|---|---|
| Project root | Gradle files and Compose |
| `src/main/resources` | Configuration and Flyway migrations |
| `src/main/java/shop` | Every Java class and interface in this guide |

All Java examples use regular classes. Create one file per heading. All commands run from the project root.

**settings.gradle**  
`settings.gradle`

Give the independent build a name.

```groovy
rootProject.name = 'shop'
```

**build.gradle**  
`build.gradle`

Web handles JSON. JPA manages entities. Validation checks requests. Flyway owns the schema. Lombok generates Java methods at compile time.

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
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    implementation 'org.flywaydb:flyway-core'
    runtimeOnly 'org.flywaydb:flyway-mysql'
    runtimeOnly 'com.mysql:mysql-connector-j'
    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'
}
```

**compose.yaml**  
`compose.yaml`

The named volume keeps data across restarts. These credentials and loopback settings are for local practice only.

```yaml
name: shop005
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: shop
      MYSQL_USER: shop
      MYSQL_PASSWORD: shop_local
      MYSQL_ROOT_PASSWORD: root_local
    ports:
      - "127.0.0.1:3315:3306"
    volumes:
      - shop_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysql", "-h127.0.0.1", "-ushop", "-pshop_local", "shop", "-e", "SELECT 1"]
      interval: 3s
      timeout: 3s
      retries: 40
volumes:
  shop_data:
```

**application.yml**  
`src/main/resources/application.yml`

Flyway runs before Hibernate validates the schema. With Open Session in View disabled, load the data needed by each response inside the service. SQL logging makes the last exercise visible.

```yaml
server:
  port: 8085
  address: 127.0.0.1
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3315/shop?sslMode=DISABLED&allowPublicKeyRetrieval=true
    username: shop
    password: shop_local
  flyway:
    enabled: true
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate
logging:
  level:
    org.hibernate.SQL: DEBUG
```

**Reading the diagrams** · A hollow triangle points to a parent type. A solid arrow points to a referenced object. A dashed arrow shows a dependency. A filled diamond marks a whole and its parts. Read `1` as exactly one, `0..*` as zero or more and `1..*` as one or more.

<a id="java-1"></a>
### Java 01 · ShopApplication.java

`src/main/java/shop/ShopApplication.java`

```mermaid
classDiagram
    ShopApplication ..> SpringApplication : calls run
    SpringApplication ..> ShopController : discovers
    SpringApplication ..> ShopService : discovers
```

Keep the main class in `shop`. Spring Boot scans this package and its children. You will create the controller and service later.

```java
package shop;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}
```

**Checkpoint** · Run these commands. Wait for MySQL to report healthy before starting Spring Boot.

```bash
docker compose up -d --wait
docker compose ps
```

<a id="schema"></a>
## 3 · Create five tables with Flyway

```mermaid
erDiagram
    USERS ||--o{ PURCHASE_ORDERS : places
    PURCHASE_ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : appears_in
    USERS ||--o{ WISHLIST : owns
    PRODUCTS ||--o{ WISHLIST : saved_in
```

The two vertical bars mean exactly one. A circle and fork mean zero or many. The order API requires at least one line. The database foreign key alone cannot enforce that minimum.

**V1__create_shop.sql**  
`src/main/resources/db/migration/V1__create_shop.sql`

Use two underscores after V1. Each product appears once per order. Use quantity for multiple units.

```sql
CREATE TABLE users (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    created_at DATETIME(6) NOT NULL,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE products (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    created_at DATETIME(6) NOT NULL,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(12,2) NOT NULL CHECK (price > 0)
) ENGINE=InnoDB;

CREATE TABLE purchase_orders (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    created_at DATETIME(6) NOT NULL,
    user_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id)
) ENGINE=InnoDB;

CREATE TABLE order_items (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    created_at DATETIME(6) NOT NULL,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(12,2) NOT NULL CHECK (unit_price > 0),
    UNIQUE (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES purchase_orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
) ENGINE=InnoDB;

CREATE TABLE wishlist (
    user_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    PRIMARY KEY (user_id, product_id),
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
) ENGINE=InnoDB;
```

**Checkpoint** · Once applied, leave V1 unchanged. Put the next change in a new file such as `V2__add_product_description.sql`.

<a id="entities"></a>
## 4 · Map the tables to Java classes

Build the four entities on top of BaseEntity. User, PurchaseOrder and OrderItem refer to one another, so IntelliJ may underline a class name until you finish all three files.

**Lombok rule** · Use getters and a protected no-argument constructor for JPA. Avoid `@Data` on these entities because generated string and equality methods can traverse associations.

<a id="java-2"></a>
### Java 02 · BaseEntity.java

`src/main/java/shop/BaseEntity.java`

```mermaid
classDiagram
    class BaseEntity {
        -Long id
        -LocalDateTime createdAt
        #stampCreation()
    }
    BaseEntity <|-- Product
    BaseEntity <|-- User
    BaseEntity <|-- PurchaseOrder
    BaseEntity <|-- OrderItem
```

Follow the hollow triangles up to `BaseEntity`. Each child table receives its own `id` and `created_at` columns. The parent has no table. The callback sets the creation time in UTC.

```java
package shop;

import jakarta.persistence.*;
import java.time.LocalDateTime;
import java.time.ZoneOffset;
import lombok.Getter;

@Getter
@MappedSuperclass
public abstract class BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @PrePersist
    protected void stampCreation() {
        createdAt = LocalDateTime.now(ZoneOffset.UTC);
    }
}
```

<a id="java-3"></a>
### Java 03 · Product.java

`src/main/java/shop/Product.java`

```mermaid
classDiagram
    BaseEntity <|-- Product
    class Product {
        -String name
        -BigDecimal price
    }
    OrderItem "*" --> "1" Product : product
```

The keyboard has one catalog price. Many order lines can reference the same keyboard. Look for the product field later in `OrderItem`.

```java
package shop;

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;

@Entity
@Table(name = "products")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Product extends BaseEntity {
    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    public Product(String name, BigDecimal price) {
        this.name = name;
        this.price = price;
    }
}
```

<a id="java-4"></a>
### Java 04 · User.java

`src/main/java/shop/User.java`

```mermaid
classDiagram
    BaseEntity <|-- User
    User "1" --> "0..*" PurchaseOrder : orders
    User "0..*" --> "0..*" Product : wishlist
```

Mira can have several orders and save several products. Alex can save the same products. Compare `mappedBy = "user"` with `@JoinTable(name = "wishlist")` below. In `mappedBy`, user means the Java field on PurchaseOrder.

```java
package shop;

import jakarta.persistence.*;
import lombok.*;
import java.util.*;

@Entity
@Table(name = "users")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class User extends BaseEntity {
    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, length = 150, unique = true)
    private String email;

    @OneToMany(mappedBy = "user")
    private List<PurchaseOrder> orders = new ArrayList<>();

    @ManyToMany
    @JoinTable(name = "wishlist",
        joinColumns = @JoinColumn(name = "user_id"),
        inverseJoinColumns = @JoinColumn(name = "product_id"))
    private Set<Product> wishlist = new LinkedHashSet<>();

    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }
}
```

<a id="java-5"></a>
### Java 05 · PurchaseOrder.java

`src/main/java/shop/PurchaseOrder.java`

```mermaid
classDiagram
    BaseEntity <|-- PurchaseOrder
    PurchaseOrder "0..*" --> "1" User : user
    PurchaseOrder "1" *-- "1..*" OrderItem : items
```

The `user` field completes the link from `User.orders`. The filled diamond marks the order that owns the lifetime of its lines. The foreign key `order_id` lives on each line. Calling `addItem` sets both sides. Cascading PERSIST saves the new lines.

```java
package shop;

import jakarta.persistence.*;
import lombok.*;
import java.util.*;

@Entity
@Table(name = "purchase_orders")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class PurchaseOrder extends BaseEntity {
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id")
    private User user;

    @OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST)
    @OrderBy("id ASC")
    private List<OrderItem> items = new ArrayList<>();

    public PurchaseOrder(User user) {
        this.user = user;
    }

    public void addItem(Product product, int quantity) {
        items.add(new OrderItem(this, product, quantity));
    }
}
```

<a id="java-6"></a>
### Java 06 · OrderItem.java

`src/main/java/shop/OrderItem.java`

```mermaid
classDiagram
    BaseEntity <|-- OrderItem
    OrderItem "1..*" --> "1" PurchaseOrder : order
    OrderItem "*" --> "1" Product : product
    class OrderItem {
        -int quantity
        -BigDecimal unitPrice
    }
```

Trace Mira’s mouse line. The order supplies `order_id`, the mouse supplies `product_id`, and the line stores quantity 2 and unit price 40.00.

```java
package shop;

import jakarta.persistence.*;
import lombok.*;
import java.math.BigDecimal;

@Entity
@Table(name = "order_items")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class OrderItem extends BaseEntity {
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id")
    private PurchaseOrder order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "product_id")
    private Product product;

    @Column(nullable = false)
    private int quantity;

    @Column(name = "unit_price", nullable = false, precision = 12, scale = 2)
    private BigDecimal unitPrice;

    public OrderItem(PurchaseOrder order, Product product, int quantity) {
        this.order = order;
        this.product = product;
        this.quantity = quantity;
        this.unitPrice = product.getPrice();
    }
}
```

<a id="queries"></a>
## 5 · Load the data each screen needs

```mermaid
flowchart TD
    H["History for two orders"] --> L["Lazy traversal"]
    L --> A["1 order query"]
    A --> B["2 item queries"]
    B --> C["Up to 2 product queries"]
    H --> J["Fetch join"]
    J --> D["1 SELECT for orders, lines and products"]
    classDef good fill:#dcfce7,stroke:#15803d,color:#14532d
    class D good
```

A loop that calls `order.getItems()` can issue a separate query for every order. That is the **N+1 problem**. The first-level cache can reduce repeated product reads. Count the SQL statements to see what happened.

<a id="java-7"></a>
### Java 07 · ProductRepository.java

`src/main/java/shop/ProductRepository.java`

```mermaid
classDiagram
    JpaRepository <|-- ProductRepository
    ShopService --> ProductRepository : products
    ProductRepository ..> Product : loads by ID
```

`JpaRepository<Product, Long>` supplies `findAllById`. The service uses one call to look up both the keyboard and mouse.

```java
package shop;

import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository extends JpaRepository<Product, Long> {
}
```

<a id="java-8"></a>
### Java 08 · UserRepository.java

`src/main/java/shop/UserRepository.java`

```mermaid
classDiagram
    ShopService --> UserRepository : users
    UserRepository ..> User : withWishlist
    User "0..*" --> "0..*" Product : wishlist
```

Read the path from the repository to Product. `left join fetch u.wishlist` loads both ends while retaining users whose wishlist is empty.

```java
package shop;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {
    @Query("""
        select u from User u
        left join fetch u.wishlist
        where u.id = :id
        """)
    Optional<User> withWishlist(@Param("id") Long id);
}
```

<a id="java-9"></a>
### Java 09 · OrderRepository.java

`src/main/java/shop/OrderRepository.java`

```mermaid
classDiagram
    OrderRepository ..> PurchaseOrder : history
    PurchaseOrder "1" *-- "1..*" OrderItem : items
    OrderItem "*" --> "1" Product : product
```

Match each solid link to a fetch join. `o.items` loads the lines and `i.product` loads each product. The response mapper can read the names without extra queries.

```java
package shop;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import java.util.List;

public interface OrderRepository extends JpaRepository<PurchaseOrder, Long> {
    @Query("""
        select o from PurchaseOrder o
        join fetch o.items i
        join fetch i.product
        where o.user.id = :userId
        order by o.id
        """)
    List<PurchaseOrder> history(@Param("userId") Long userId);
}
```

**Keep the query small** · Fetching both the wishlist and order history together can multiply rows. Keep them separate. For large histories, page order IDs first and fetch details for those IDs in a second query. Avoid applying pagination directly to a collection fetch join.

<a id="dtos"></a>
## 6 · Define the JSON contract

| Client sends | Server supplies |
|---|---|
| Name and email | Generated user ID |
| Product name and price | Generated product ID |
| Product IDs and quantities | Stored unit prices, line totals and order total |

Group small request classes in one file and response classes in another. Static nested classes keep each type independent. Returning DTOs also prevents a JSON loop from order to user and back to orders.

<a id="java-10"></a>
### Java 10 · Requests.java

`src/main/java/shop/Requests.java`

```mermaid
classDiagram
    ShopController ..> NewUser : createUser
    ShopController ..> NewProduct : createProduct
    ShopController ..> NewOrder : order
    NewOrder "1" *-- "1..50" Line : items
```

The diagram uses the short names of the nested classes. In Java, `Requests.NewOrder` contains a list of `Requests.Line` objects. Each line sends a product ID and quantity. The nested `@Valid` validates every line.

```java
package shop;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import java.math.BigDecimal;
import java.util.List;
import lombok.Getter;
import lombok.Setter;

public class Requests {
    @Getter @Setter
    public static class NewUser {
        @NotBlank @Size(max = 100)
        private String name;

        @NotBlank @Email @Size(max = 150)
        private String email;
    }

    @Getter @Setter
    public static class NewProduct {
        @NotBlank @Size(max = 100)
        private String name;

        @NotNull @DecimalMin("0.01") @Digits(integer = 10, fraction = 2)
        private BigDecimal price;
    }

    @Getter @Setter
    public static class Line {
        @NotNull @Positive
        private Long productId;

        @NotNull @Min(1) @Max(100)
        private Integer quantity;
    }

    @Getter @Setter
    public static class NewOrder {
        @NotEmpty @Size(max = 50)
        private List<@NotNull @Valid Line> items;
    }
}
```

<a id="java-11"></a>
### Java 11 · Views.java

`src/main/java/shop/Views.java`

```mermaid
classDiagram
    OrderView ..> PurchaseOrder : reads
    OrderView "1" *-- "1..*" LineView : items
    LineView ..> OrderItem : reads
    ProductView ..> Product : reads
```

Follow the receipt from `OrderView` to `LineView`. Each line calculates its subtotal from the stored price. The order sums those subtotals. The separate `Id` response is used after creating a user or product. The receipt uses the current product name and the historical price.

```java
package shop;

import java.math.BigDecimal;
import java.util.List;
import lombok.Getter;
import lombok.AllArgsConstructor;

public class Views {
    @Getter @AllArgsConstructor
    public static class Id {
        private final Long id;
    }

    @Getter @AllArgsConstructor
    public static class ProductView {
        private final Long id;
        private final String name;
        private final BigDecimal price;

        public static ProductView from(Product p) {
            return new ProductView(p.getId(), p.getName(), p.getPrice());
        }
    }

    @Getter
    public static class LineView {
        private final String product;
        private final int quantity;
        private final BigDecimal unitPrice;
        private final BigDecimal subtotal;

        public LineView(OrderItem item) {
            product = item.getProduct().getName();
            quantity = item.getQuantity();
            unitPrice = item.getUnitPrice();
            subtotal = unitPrice.multiply(BigDecimal.valueOf(quantity));
        }
    }

    @Getter
    public static class OrderView {
        private final Long id;
        private final List<LineView> items;
        private final BigDecimal total;

        public OrderView(PurchaseOrder order) {
            id = order.getId();
            items = order.getItems().stream().map(LineView::new).toList();
            total = items.stream().map(LineView::getSubtotal)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);
        }
    }
}
```

<a id="service"></a>
## 7 · Place the order in one transaction

```mermaid
sequenceDiagram
    participant C as Controller
    participant S as ShopService
    participant D as MySQL
    C->>S: User 1 and two lines
    S->>D: Find user 1
    S->>D: Load products 1 and 2 together
    alt Missing product
        S-->>C: Throw error and roll back
    else Valid basket
        S->>D: Insert order and both items
        S->>D: Commit
        S-->>C: Return receipt
    end
```

| Request line | Product lookup | Stored unit price |
|---|---|---:|
| Product 1 × 1 | Map key 1 → Keyboard | 120.00 |
| Product 2 × 2 | Map key 2 → Mouse | 40.00 |

The map avoids relying on the database to return IDs in request order. Reject repeated product IDs and ask the client to combine quantities.

<a id="java-12"></a>
### Java 12 · ShopService.java

`src/main/java/shop/ShopService.java`

```mermaid
classDiagram
    ShopController --> ShopService : service
    ShopService --> UserRepository : users
    ShopService --> ProductRepository : products
    ShopService --> OrderRepository : orders
```

Follow the three constructor dependencies in `placeOrder`. Load Mira, load both products, then save the order and its lines in one transaction. A managed wishlist is saved at commit. A runtime exception rolls back the transaction. History returns an empty list for an unknown user.

```java
package shop;

import java.util.*;
import java.util.stream.Collectors;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@Transactional
public class ShopService {
    private final UserRepository users;
    private final ProductRepository products;
    private final OrderRepository orders;

    public Views.Id createUser(Requests.NewUser request) {
        User user = users.save(new User(request.getName(), request.getEmail()));
        return new Views.Id(user.getId());
    }

    public Views.Id createProduct(Requests.NewProduct request) {
        Product product = products.save(new Product(request.getName(), request.getPrice()));
        return new Views.Id(product.getId());
    }

    @Transactional(readOnly = true)
    public List<Views.ProductView> catalog() {
        return products.findAll().stream().map(Views.ProductView::from).toList();
    }

    private User loadWishlist(Long id) {
        return users.withWishlist(id)
                .orElseThrow(() -> new NoSuchElementException("User not found"));
    }

    public void addToWishlist(Long userId, Long productId) {
        User user = loadWishlist(userId);
        Product product = products.findById(productId)
                .orElseThrow(() -> new NoSuchElementException("Product not found"));
        user.getWishlist().add(product);
    }

    @Transactional(readOnly = true)
    public List<Views.ProductView> wishlist(Long userId) {
        return loadWishlist(userId).getWishlist().stream()
                .map(Views.ProductView::from).toList();
    }

    public Views.OrderView placeOrder(Long userId, Requests.NewOrder request) {
        User user = users.findById(userId)
                .orElseThrow(() -> new NoSuchElementException("User not found"));

        List<Long> ids = request.getItems().stream()
                .map(Requests.Line::getProductId).toList();

        if (new HashSet<>(ids).size() != ids.size()) {
            throw new IllegalArgumentException("Combine repeated product quantities");
        }

        Map<Long, Product> byId = products.findAllById(ids).stream()
                .collect(Collectors.toMap(Product::getId, product -> product));

        PurchaseOrder order = new PurchaseOrder(user);
        for (Requests.Line line : request.getItems()) {
            Product product = byId.get(line.getProductId());
            if (product == null) {
                throw new NoSuchElementException("Product not found " + line.getProductId());
            }
            order.addItem(product, line.getQuantity());
        }

        orders.save(order);
        return new Views.OrderView(order);
    }

    @Transactional(readOnly = true)
    public List<Views.OrderView> history(Long userId) {
        return orders.history(userId).stream().map(Views.OrderView::new).toList();
    }
}
```

<a id="http"></a>
## 8 · Expose the endpoints and handle errors

```mermaid
flowchart TD
    A["JSON request"] --> B{"Valid fields?"}
    B -->|No| C["400 · Bad request"]
    B -->|Yes| D["ShopService"]
    D -->|Missing resource| E["404 · Missing user or product"]
    D -->|Constraint conflict| F["409 · Conflict"]
    D -->|Success| G["200, 201 or 204"]
```

<a id="java-13"></a>
### Java 13 · ShopController.java

`src/main/java/shop/ShopController.java`

```mermaid
classDiagram
    ShopController ..> NewOrder : validates
    ShopController --> ShopService : calls placeOrder
    ShopController ..> OrderView : returns
```

Follow `POST /api/users/1/orders`. Spring converts JSON to `Requests.NewOrder`. The controller passes it to the service and returns `Views.OrderView` with HTTP 201.

```java
package shop;

import jakarta.validation.Valid;
import java.util.List;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api")
@RequiredArgsConstructor
public class ShopController {
    private final ShopService service;

    @PostMapping("/users")
    @ResponseStatus(HttpStatus.CREATED)
    public Views.Id createUser(@Valid @RequestBody Requests.NewUser body) {
        return service.createUser(body);
    }

    @PostMapping("/products")
    @ResponseStatus(HttpStatus.CREATED)
    public Views.Id createProduct(@Valid @RequestBody Requests.NewProduct body) {
        return service.createProduct(body);
    }

    @GetMapping("/products")
    public List<Views.ProductView> catalog() {
        return service.catalog();
    }

    @PutMapping("/users/{id}/wishlist/{productId}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void add(@PathVariable("id") Long id, @PathVariable("productId") Long productId) {
        service.addToWishlist(id, productId);
    }

    @GetMapping("/users/{id}/wishlist")
    public List<Views.ProductView> wishlist(@PathVariable("id") Long id) {
        return service.wishlist(id);
    }

    @PostMapping("/users/{id}/orders")
    @ResponseStatus(HttpStatus.CREATED)
    public Views.OrderView order(@PathVariable("id") Long id,
                                 @Valid @RequestBody Requests.NewOrder body) {
        return service.placeOrder(id, body);
    }

    @GetMapping("/users/{id}/orders")
    public List<Views.OrderView> history(@PathVariable("id") Long id) {
        return service.history(id);
    }
}
```

<a id="java-14"></a>
### Java 14 · ApiErrors.java

`src/main/java/shop/ApiErrors.java`

```mermaid
classDiagram
    ApiErrors ..> MethodArgumentNotValidException : handles 400
    ApiErrors ..> NoSuchElementException : handles 404
    ApiErrors ..> DataIntegrityViolationException : handles 409
    ApiErrors ..> ProblemDetail : returns
```

Spring routes a matching exception to the advice automatically. For example, a missing product reaches `missing()`, which returns a 404 response. The controller needs no explicit call to ApiErrors.

```java
package shop;

import java.util.NoSuchElementException;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.*;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class ApiErrors {
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail invalid(MethodArgumentNotValidException ex) {
        var field = ex.getBindingResult().getFieldError();
        String message = field == null ? "Invalid request"
                : field.getField() + " " + field.getDefaultMessage();
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, message);
    }

    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ProblemDetail malformed() {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Invalid JSON body");
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ProblemDetail badInput(IllegalArgumentException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage());
    }

    @ExceptionHandler(NoSuchElementException.class)
    public ProblemDetail missing(NoSuchElementException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ProblemDetail conflict() {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, "Database constraint conflict");
    }
}
```

<a id="run"></a>
## 9 · Start the application

| Terminal | Action | Expected result |
|---|---|---|
| A | Start Spring Boot | Flyway applies V1, Hibernate validates, server listens on 8085 |
| B | Call the API | Requests return JSON or HTTP 204 |
| A | Watch the SQL | SELECT and INSERT statements appear |

```bash
docker compose up -d --wait
./gradlew clean bootRun
```

On Windows PowerShell use `./gradlew.bat clean bootRun`. Use Git Bash for the cURL commands below. You can also run ShopApplication from IntelliJ.

In terminal B, confirm the migration before making requests.

```bash
docker compose exec -T mysql mysql -ushop -pshop_local shop -e "SHOW TABLES; SELECT version, success FROM flyway_schema_history;"
```

Look for the five application tables, Flyway’s history table and version 1 with success 1.

<a id="test"></a>
## 10 · Walk through the shop with cURL

Use the same Bash session throughout. The sample IDs assume a fresh database. If you already have data, set the variables to the IDs returned by your POST calls. Creating another order with POST creates a new purchase.

### A · Create Mira and Alex

```bash
BASE=http://127.0.0.1:8085/api
JSON='Content-Type: application/json'

curl -i "$BASE/users" -H "$JSON" -d '{"name":"Mira","email":"mira@example.com"}'
curl -i "$BASE/users" -H "$JSON" -d '{"name":"Alex","email":"alex@example.com"}'
MIRA=1
ALEX=2
```

Expect **201** with `{"id":1}` and `{"id":2}`. The `-d` flag makes cURL send POST automatically.

### B · Add two products

```bash
curl -i "$BASE/products" -H "$JSON" -d '{"name":"Keyboard","price":120.00}'
curl -i "$BASE/products" -H "$JSON" -d '{"name":"Mouse","price":40.00}'
KEYBOARD=1
MOUSE=2
curl -i "$BASE/products"
```

Expect two **201** responses and a **200** list containing both products.

### C · Prove ManyToMany

```bash
curl -i -X PUT "$BASE/users/$MIRA/wishlist/$KEYBOARD"
curl -i -X PUT "$BASE/users/$MIRA/wishlist/$MOUSE"
curl -i -X PUT "$BASE/users/$ALEX/wishlist/$KEYBOARD"
curl -i "$BASE/users/$MIRA/wishlist"
curl -i "$BASE/users/$ALEX/wishlist"
```

| User | Keyboard | Mouse |
|---|:---:|:---:|
| Mira | ✓ | ✓ |
| Alex | ✓ | — |

Each PUT returns **204**. Mira has two products and one keyboard appears on two wishlists. Repeat the first PUT. The same pair should still have only one row.

### D · Buy two different products in one order

```bash
curl -i "$BASE/users/$MIRA/orders" -H "$JSON" \
  -d "{\"items\":[{\"productId\":$KEYBOARD,\"quantity\":1},{\"productId\":$MOUSE,\"quantity\":2}]}"
```

Expected **201** response on a fresh database.

```json
{
  "id": 1,
  "items": [
    {"product": "Keyboard", "quantity": 1, "unitPrice": 120.00, "subtotal": 120.00},
    {"product": "Mouse", "quantity": 2, "unitPrice": 40.00, "subtotal": 80.00}
  ],
  "total": 200.00
}
```

### E · Buy another mouse and read the history

```bash
curl -i "$BASE/users/$MIRA/orders" -H "$JSON" \
  -d "{\"items\":[{\"productId\":$MOUSE,\"quantity\":1}]}"
curl -i "$BASE/users/$MIRA/orders"
```

| Order | Lines | Units | Total |
|---|---:|---:|---:|
| 1 | 2 | 3 | 200.00 |
| 2 | 1 | 1 | 40.00 |

**OneToMany check** · One user now owns two orders. The first order owns two lines. Buying a product does not remove it from this wishlist.

### F · Test the failure paths

```bash
# 400 · quantity must be positive
curl -i "$BASE/users/$MIRA/orders" -H "$JSON" \
  -d "{\"items\":[{\"productId\":$MOUSE,\"quantity\":0}]}"

# 404 · one valid line and one unknown product
curl -i "$BASE/users/$MIRA/orders" -H "$JSON" \
  -d "{\"items\":[{\"productId\":$MOUSE,\"quantity\":1},{\"productId\":999999,\"quantity\":1}]}"

# 409 · duplicate email
curl -i "$BASE/users" -H "$JSON" -d '{"name":"Mira","email":"mira@example.com"}'

# 200 · exactly two orders remain
curl -i "$BASE/users/$MIRA/orders"
```

The 404 example fails before save. It verifies that no partial order was created. To test rollback after SQL execution locally, temporarily replace `orders.save(order);` with `orders.saveAndFlush(order);` and add `if (order.getId() != null) throw new IllegalStateException("Rollback drill");` immediately afterward. Restart and repeat a valid POST. Expect 500 and unchanged row counts. Remove the drill and restart.

<a id="verify"></a>
## 11 · Verify the query count and stored data

### A · Watch the last GET in isolation

Wait for earlier requests to finish. In terminal B run only the command below. Look at new Hibernate SQL lines in terminal A.

```bash
curl -sS "$BASE/users/$MIRA/orders"
```

| Operation | Expected SQL shape |
|---|---|
| Read order history | One SELECT joining purchase_orders, order_items and products |
| Read one wishlist | One SELECT joining users, wishlist and products |
| Place a two-line order | One user lookup, one product lookup with IN, one order insert and two line inserts |

The history query should return three joined SQL rows. Hibernate groups them into two Java orders. The DTO mapping should add **zero extra SELECTs**. SQL aliases and column order may vary.

### B · Reproduce N+1 deliberately

In OrderRepository temporarily replace only the history query text with this JPQL. Keep the method signature.

```sql
select o from PurchaseOrder o where o.user.id = :userId order by o.id
```

Restart and repeat the GET. The service still runs inside a transaction, so the lazy collections can load. Count the new statements. Restore both fetch joins and repeat with the same data.

| History implementation | Order reads | Line reads | Product reads |
|---|---:|---:|---:|
| Plain JPQL with lazy traversal | 1 | 2 | Up to 2 |
| Fetch join | 1 combined | 0 extra | 0 extra |

### C · Compare the API with MySQL

```bash
docker compose exec -T mysql mysql -ushop -pshop_local shop <<'SQL'
SELECT user_id, product_id FROM wishlist ORDER BY user_id, product_id;
SELECT o.id, o.user_id, COUNT(*) AS line_count,
       SUM(i.quantity * i.unit_price) AS total
FROM purchase_orders o
JOIN order_items i ON i.order_id = o.id
GROUP BY o.id, o.user_id
ORDER BY o.id;
SQL
```

On a fresh run, expect three wishlist rows and order totals of 200 and 40. To finish, stop Spring Boot with Ctrl+C and run `docker compose down`. The named volume preserves the data.

<a id="revision"></a>
## Quick revision

| Symptom | First thing to check |
|---|---|
| Missing Lombok methods | Gradle reload, JDK 21 and annotation processing |
| Connection refused | Check `docker compose ps` and host port 3315 |
| Flyway checksum mismatch | Restore the applied migration and add a new version |
| Missing foreign key value | Set the owning field, such as OrderItem.order |
| Extra SELECT for each order | Restore the fetch joins and inspect the SQL log |
| Duplicate email on a new run | The volume still contains the original user |

**Before deployment** · Keep this demo on localhost. Bind orders to an authenticated user, restrict catalog writes, protect secrets, enable database TLS, paginate lists and add integration tests. Introduce order idempotency before enabling automatic POST retries. A limited-stock store also needs atomic inventory reservation.

### References

- [Hibernate query language and association fetching](https://docs.hibernate.org/orm/6.6/querylanguage/html_single/Hibernate_Query_Language.html)
- [Spring Boot database initialization and Flyway](https://docs.spring.io/spring-boot/3.5/how-to/data-initialization.html)
- [Lombok with Gradle](https://projectlombok.org/setup/gradle)
