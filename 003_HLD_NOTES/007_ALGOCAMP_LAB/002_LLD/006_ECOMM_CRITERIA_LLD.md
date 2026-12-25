# E-commerce LLD · Criteria and order status in Java 21

## Table of contents

- [Requirements](#requirements) · [Business flow](#business-flow)
- [Criteria tree](#criteria-tree) · [Project setup](#project-setup)
- [A · Product search](#a-product-search)
- [B · Cart and order states](#b-cart-and-order-states)
- [C · Checkout and tracking](#c-checkout-and-tracking)
- [D · Simple Main](#d-simple-main)
- [End-to-end trace](#end-to-end-trace)
- [Concurrency and recovery](#concurrency-and-recovery) · [Interview revision](#interview-revision)

## Requirements

A shopper wants an Apple or Samsung phone priced between 500 and 900. They add three units, check out, track the order and decide whether to cancel.

| Customer action | Rule |
|---|---|
| Search | Match category, company or brand, and an inclusive price range. Combine filters with AND and OR. |
| Add to cart | Accept positive quantities. Adding the same product again increases its quantity. |
| Place order | Reject an empty cart. Save the purchased items and total, then clear the cart. |
| Track | Find the current status by customer and order ID. |
| Cancel | Allow cancellation while PLACED. Preserve the order for later lookup. |

**Scope** · Single-threaded Java demo with in-memory maps. The sample prices are whole currency units. Brand represents the company field. The cancellation cutoff is an example policy. The demo simulates shopping, with no login, inventory reservation or payment gateway.

## Business flow

```mermaid
flowchart TD
    A[Browse catalog] --> B[Combine filters]
    B --> C[Select product and quantity]
    C --> D[Add to cart]
    D -->|More items| B
    D -->|Checkout| E[Snapshot cart and create order]
    E --> F[Track order]
    F -->|Before shipment| G[Cancel]
    F -->|Fulfilment| H[Ship]
    H --> I[Deliver]
```

**Design choice** · Criteria answers “Which products qualify?” The order answers “Which action can this order accept now?” The catalog never needs to know how many filters exist.

## Criteria tree

```mermaid
flowchart TD
    A[AND] --> B[Category = Phone]
    A --> C[OR]
    A --> D[Price 500 to 900 inclusive]
    C --> E[Brand = Apple]
    C --> F[Brand = Samsung]
```

| ID | Product | Price | Phone? | Apple OR Samsung? | Within range? | Result |
|---|---|---:|---|---|---|---|
| 1 | Apple iPhone | 900 | Yes | Yes | Yes | **Keep** |
| 2 | Samsung Galaxy | 700 | Yes | Yes | Yes | **Keep** |
| 3 | Apple iPad | 650 | No | Yes | Yes | Skip |
| 4 | Google Pixel | 800 | Yes | No | Yes | Skip |
| 5 | Samsung GalaxyLite | 350 | Yes | Yes | No | Skip |

**Why group the brands?** A product has one brand. Requiring Apple AND Samsung produces an empty result. Nest OR inside AND to accept either brand while keeping category and price mandatory.

## Project setup

In IntelliJ create an empty Java 21 project named **Shop**. Mark **src** as Sources Root and **test** as Test Sources Root. Use the same package `shop` in both. There are no external libraries.

For the from-scratch route, use Windows Command Prompt in an empty project folder.

```cmd
mkdir src\shop
mkdir test\shop
mkdir out
javac -version
```

**How to follow the steps** · Write the check first. With a fresh output directory the first compile fails because the new classes are missing. Add each numbered source file in order and run the green commands. The `-ea` flag enables assertions. Run Main after step 14.

## A Product search

```mermaid
classDiagram
    Catalog "1" o-- "0..*" Product
    Catalog ..> Criteria : search
    Criteria ..> Product : evaluates
    Criteria <|.. AbstractCriteria
    AbstractCriteria <|-- BrandCriteria
    AbstractCriteria <|-- CategoryCriteria
    AbstractCriteria <|-- PriceCriteria
    class Criteria {
        <<interface>>
        +matches(Product) boolean
        +satisfyCriteria(List) List
    }
```

### Red · Check boundaries and overlapping filters

**Create `test/shop/SearchCheck.java`**

```java
package shop;

import java.util.List;

public class SearchCheck {
    public static void main(String[] args) {
        Product a = new Product(1, "iPhone", "Apple", "Phone", 900);
        Product b = new Product(2, "Galaxy", "Samsung", "Phone", 700);
        Product c = new Product(3, "iPad", "Apple", "Tablet", 650);
        Catalog catalog = new Catalog();
        catalog.add(a);
        catalog.add(b);
        catalog.add(c);

        Criteria apple = new BrandCriteria("apple");
        Criteria phone = new CategoryCriteria("Phone");
        Criteria brands = new OrCriteria(List.of(apple, new BrandCriteria("Samsung")));
        Criteria search = new AndCriteria(List.of(phone, brands, new PriceCriteria(700, 900)));
        assert catalog.search(search).equals(List.of(a, b));

        Criteria overlap = new OrCriteria(List.of(apple, phone));
        assert catalog.search(overlap).equals(List.of(a, b, c));
        assert catalog.search(new PriceCriteria(901, 999)).isEmpty();
        System.out.println("Search PASS");
    }
}
```

Run this command now and repeat it after the implementation below.

```cmd
javac -cp out -d out test\shop\SearchCheck.java && java -ea -cp out shop.SearchCheck
```

### 01 Product

An immutable product can be safely shared by the catalog, cart and order. The catalog assigns one object to each product ID.

**Create `src/shop/Product.java`**

```java
package shop;

public final class Product {
    private final int id;
    private final String name;
    private final String brand;
    private final String category;
    private final int price;

    public Product(int id, String name, String brand, String category, int price) {
        if (id <= 0 || price < 0) throw new IllegalArgumentException("Invalid product");
        this.id = id;
        this.name = name;
        this.brand = brand;
        this.category = category;
        this.price = price;
    }

    public int getId() { return id; }
    public String getBrand() { return brand; }
    public String getCategory() { return category; }
    public int getPrice() { return price; }

    @Override
    public String toString() {
        return id + " | " + name + " | " + brand + " | " + category + " | " + price;
    }
}
```

### 02 Criteria

The interface declares two abstract methods. `matches` checks one product. `satisfyCriteria` filters a list. A class that implements Criteria must provide both methods or remain abstract.

**Create `src/shop/Criteria.java`**

```java
package shop;

import java.util.List;

public interface Criteria {
    boolean matches(Product product);
    List<Product> satisfyCriteria(List<Product> products);
}
```

### 03 AbstractCriteria

Implement the shared loop once. Each concrete filter supplies its own `matches` method. For example, when a BrandCriteria object receives `satisfyCriteria(products)`, the loop calls `BrandCriteria.matches(product)` on each iteration.

**Create `src/shop/AbstractCriteria.java`**

```java
package shop;

import java.util.ArrayList;
import java.util.List;

public abstract class AbstractCriteria implements Criteria {
    @Override
    public abstract boolean matches(Product product);

    @Override
    public List<Product> satisfyCriteria(List<Product> products) {
        List<Product> results = new ArrayList<>();
        for (Product product : products) {
            if (matches(product)) {
                results.add(product);
            }
        }
        return List.copyOf(results);
    }
}
```

### 04 BrandCriteria

Compare the brand without requiring the same capitalization.

**Create `src/shop/BrandCriteria.java`**

```java
package shop;

public final class BrandCriteria extends AbstractCriteria {
    private final String value;

    public BrandCriteria(String value) {
        this.value = value.strip();
    }

    @Override
    public boolean matches(Product product) {
        return value.equalsIgnoreCase(product.getBrand());
    }
}
```

### 05 CategoryCriteria

Keep category matching separate. A tablet can pass the Apple rule and still fail the phone rule.

**Create `src/shop/CategoryCriteria.java`**

```java
package shop;

public final class CategoryCriteria extends AbstractCriteria {
    private final String value;

    public CategoryCriteria(String value) {
        this.value = value.strip();
    }

    @Override
    public boolean matches(Product product) {
        return value.equalsIgnoreCase(product.getCategory());
    }
}
```

### 06 PriceCriteria

Reject invalid ranges at construction. Prices equal to either endpoint qualify.

**Create `src/shop/PriceCriteria.java`**

```java
package shop;

public final class PriceCriteria extends AbstractCriteria {
    private final int min;
    private final int max;

    public PriceCriteria(int min, int max) {
        if (min < 0 || min > max) throw new IllegalArgumentException("Invalid price range");
        this.min = min;
        this.max = max;
    }

    @Override
    public boolean matches(Product product) {
        int price = product.getPrice();
        return price >= min && price <= max;
    }
}
```

### Combine simple filters

```mermaid
classDiagram
    Criteria <|.. AbstractCriteria
    AbstractCriteria <|-- AndCriteria
    AbstractCriteria <|-- OrCriteria
    AndCriteria --> "0..*" Criteria : requires all
    OrCriteria --> "0..*" Criteria : requires any
```

The **Composite pattern** lets a group act like one rule. Calling matches on a group calls matches on its children. The tree can be nested to any depth.

### 07 AndCriteria

The AND loop stops at the first false result. An empty AND matches every product.

**Create `src/shop/AndCriteria.java`**

```java
package shop;

import java.util.List;

public final class AndCriteria extends AbstractCriteria {
    private final List<Criteria> rules;

    public AndCriteria(List<Criteria> rules) {
        this.rules = List.copyOf(rules);
    }

    @Override
    public boolean matches(Product product) {
        for (Criteria rule : rules) {
            if (!rule.matches(product)) {
                return false;
            }
        }
        return true;
    }
}
```

### 08 OrCriteria

The OR loop stops at the first true result. An empty OR matches nothing. A product satisfying two branches is emitted once because the catalog visits each product once.

**Create `src/shop/OrCriteria.java`**

```java
package shop;

import java.util.List;

public final class OrCriteria extends AbstractCriteria {
    private final List<Criteria> rules;

    public OrCriteria(List<Criteria> rules) {
        this.rules = List.copyOf(rules);
    }

    @Override
    public boolean matches(Product product) {
        for (Criteria rule : rules) {
            if (rule.matches(product)) {
                return true;
            }
        }
        return false;
    }
}
```

### 09 Catalog

Index by ID for cart lookup. LinkedHashMap preserves insertion order for search results.

**Create `src/shop/Catalog.java`**

```java
package shop;

import java.util.*;

public final class Catalog {
    private final Map<Integer, Product> products = new LinkedHashMap<>();

    public void add(Product product) {
        if (products.putIfAbsent(product.getId(), product) != null) {
            throw new IllegalArgumentException("Duplicate product ID");
        }
    }

    public Product get(int id) {
        Product product = products.get(id);
        if (product == null) throw new IllegalArgumentException("Unknown product");
        return product;
    }

    public List<Product> search(Criteria rule) {
        return rule.satisfyCriteria(List.copyOf(products.values()));
    }
}
```

### Green · Run the check

```cmd
javac -cp out -d out src\shop\Product.java src\shop\Criteria.java src\shop\AbstractCriteria.java src\shop\BrandCriteria.java src\shop\CategoryCriteria.java src\shop\PriceCriteria.java src\shop\AndCriteria.java src\shop\OrCriteria.java src\shop\Catalog.java
javac -cp out -d out test\shop\SearchCheck.java && java -ea -cp out shop.SearchCheck
```

### Assemble a query by hand

This snippet assumes you already have a catalog. Step 14 puts the query inside a complete Main class.

```java
Criteria brands = new OrCriteria(List.of(
    new BrandCriteria("Apple"),
    new BrandCriteria("Samsung")
));

Criteria query = new AndCriteria(List.of(
    new CategoryCriteria("Phone"),
    brands,
    new PriceCriteria(500, 900)
));

List<Product> results = catalog.search(query);
```

**Dry run for Galaxy** · Phone matches. Apple fails. Samsung matches, so OR succeeds. Price 700 qualifies. AND returns true. The catalog includes product 2.

## B Cart and order states

```mermaid
classDiagram
    Cart "0..*" --> "0..*" Product : quantity per product
    Order "0..*" --> "1..*" Product : frozen quantities
    Order --> "1" OrderState : current state
    Order ..> Cart : copies at checkout
```

```mermaid
stateDiagram-v2
    [*] --> PLACED
    PLACED --> SHIPPED : advance
    PLACED --> CANCELLED : cancel
    SHIPPED --> DELIVERED : advance
    CANCELLED --> [*]
    DELIVERED --> [*]
```

### Red · Preserve purchased quantities after clearing the cart

**Create `test/shop/CartCheck.java`**

```java
package shop;

public class CartCheck {
    public static void main(String[] args) {
        Product p = new Product(2, "Galaxy", "Samsung", "Phone", 700);
        Cart cart = new Cart();
        cart.add(p, 2);
        cart.add(p, 1);
        Order order = new Order(1, "anu", cart);
        cart.clear();
        assert order.getItems().get(p) == 3;
        assert order.getTotal() == 2100;
        order.cancel();
        assert order.getState() == OrderState.CANCELLED;
        try {
            order.advance();
            throw new AssertionError("Cancelled order shipped");
        } catch (IllegalStateException expected) {
            assert order.getState() == OrderState.CANCELLED;
        }
        System.out.println("Cart PASS");
    }
}
```

Run this command now and repeat it after the implementation below.

```cmd
javac -cp out -d out test\shop\CartCheck.java && java -ea -cp out shop.CartCheck
```

### 10 Cart

The catalog supplies the same Product object for each ID. The cart reads the previous quantity and adds the new quantity. The order receives an independent, read-only copy of the cart map.

**Create `src/shop/Cart.java`**

```java
package shop;

import java.util.*;

public final class Cart {
    private final Map<Product, Integer> items = new LinkedHashMap<>();

    public void add(Product product, int quantity) {
        if (quantity <= 0) throw new IllegalArgumentException("Quantity must be positive");
        int current = items.getOrDefault(product, 0);
        items.put(product, Math.addExact(current, quantity));
    }

    public Map<Product, Integer> snapshot() {
        return Collections.unmodifiableMap(new LinkedHashMap<>(items));
    }

    void clear() { items.clear(); }
}
```

### 11 OrderState

The enum lists the four possible statuses. The Order class decides which changes are allowed.

**Create `src/shop/OrderState.java`**

```java
package shop;

public enum OrderState {
    PLACED,
    SHIPPED,
    DELIVERED,
    CANCELLED
}
```

### 12 Order

The order keeps a copy of the cart. Two methods control its status.

| Current status | advance() | cancel() |
|---|---|---|
| PLACED | SHIPPED | CANCELLED |
| SHIPPED | DELIVERED | Rejected |
| DELIVERED or CANCELLED | Rejected | Rejected |

**Create `src/shop/Order.java`**

```java
package shop;

import java.util.Map;

public final class Order {
    private final int id;
    private final String owner;
    private final Map<Product, Integer> items;
    private final long total;
    private OrderState state = OrderState.PLACED;

    Order(int id, String owner, Cart cart) {
        this.id = id;
        this.owner = owner;
        this.items = cart.snapshot();
        if (items.isEmpty()) throw new IllegalStateException("Cart is empty");

        long sum = 0;
        for (var line : items.entrySet()) {
            long cost = (long) line.getKey().getPrice() * line.getValue();
            sum = Math.addExact(sum, cost);
        }
        total = sum;
    }

    public int getId() { return id; }
    public String getOwner() { return owner; }
    public Map<Product, Integer> getItems() { return items; }
    public long getTotal() { return total; }
    public OrderState getState() { return state; }

    void advance() {
        if (state == OrderState.PLACED) {
            state = OrderState.SHIPPED;
        } else if (state == OrderState.SHIPPED) {
            state = OrderState.DELIVERED;
        } else {
            throw new IllegalStateException("Cannot advance " + state);
        }
    }

    void cancel() {
        if (state != OrderState.PLACED) {
            throw new IllegalStateException("Cannot cancel " + state);
        }
        state = OrderState.CANCELLED;
    }

    @Override
    public String toString() {
        return "Order #" + id + " | " + state + " | total " + total;
    }
}
```

### Green · Run the check

```cmd
javac -cp out -d out src\shop\Cart.java src\shop\OrderState.java src\shop\Order.java
javac -cp out -d out test\shop\CartCheck.java && java -ea -cp out shop.CartCheck
```

## C Checkout and tracking

```mermaid
sequenceDiagram
    participant U as Shopper
    participant S as ShopService
    participant C as Cart
    participant O as Order
    U->>S: checkout
    S->>O: Create with ID and owner
    O->>C: Copy items
    C-->>O: Immutable snapshot
    O-->>S: Order with total
    S->>S: Store by order ID
    S->>C: Clear
    S-->>U: PLACED
```

### Red · Keep customers separate and prevent cancellation after shipping

**Create `test/shop/FlowCheck.java`**

```java
package shop;

public class FlowCheck {
    public static void main(String[] args) {
        Catalog catalog = new Catalog();
        catalog.add(new Product(1, "iPhone", "Apple", "Phone", 900));
        ShopService shop = new ShopService(catalog);
        shop.add("anu", 1, 2);
        assert shop.items("ravi").isEmpty();
        Order order = shop.checkout("anu");
        int id = order.getId();
        assert shop.items("anu").isEmpty();
        assert order.getTotal() == 1800;
        try {
            shop.cancel("ravi", id);
            throw new AssertionError("Wrong customer");
        } catch (IllegalArgumentException expected) {
            assert order.getState() == OrderState.PLACED;
        }
        shop.advance(id);
        try {
            shop.cancel("anu", id);
            throw new AssertionError("Shipped order cancelled");
        } catch (IllegalStateException expected) {
            assert order.getState() == OrderState.SHIPPED;
        }
        shop.advance(id);
        assert shop.status("anu", id).getState() == OrderState.DELIVERED;
        System.out.println("Workflow PASS");
    }
}
```

Run this command now and repeat it after the implementation below.

```cmd
javac -cp out -d out test\shop\FlowCheck.java && java -ea -cp out shop.FlowCheck
```

### 13 ShopService

One map stores carts by customer. Another stores orders by ID. Both status and cancel verify the owner. The advance method acts as the simulated fulfilment operator.

**Create `src/shop/ShopService.java`**

```java
package shop;

import java.util.*;

public final class ShopService {
    private final Catalog catalog;
    private final Map<String, Cart> carts = new HashMap<>();
    private final Map<Integer, Order> orders = new HashMap<>();
    private int nextId = 1;

    public ShopService(Catalog catalog) {
        this.catalog = catalog;
    }

    private Cart cart(String user) {
        Cart cart = carts.get(user);
        if (cart == null) {
            cart = new Cart();
            carts.put(user, cart);
        }
        return cart;
    }

    public void add(String user, int productId, int quantity) {
        cart(user).add(catalog.get(productId), quantity);
    }

    public Map<Product, Integer> items(String user) {
        return cart(user).snapshot();
    }

    public Order checkout(String user) {
        Cart cart = cart(user);
        Order order = new Order(nextId, user, cart);
        orders.put(nextId++, order);
        cart.clear();
        return order;
    }

    public Order status(String user, int id) {
        Order order = orders.get(id);
        if (order == null || !order.getOwner().equals(user)) {
            throw new IllegalArgumentException("Order not found");
        }
        return order;
    }

    public Order cancel(String user, int id) {
        Order order = status(user, id);
        order.cancel();
        return order;
    }

    public Order advance(int id) {
        Order order = orders.get(id);
        if (order == null) throw new IllegalArgumentException("Order not found");
        order.advance();
        return order;
    }
}
```

### Green · Run the check

```cmd
javac -cp out -d out src\shop\ShopService.java
javac -cp out -d out test\shop\FlowCheck.java && java -ea -cp out shop.FlowCheck
```

## D Simple Main

### 14 Main

Read `main()` from top to bottom. It searches for phones, buys two units of the first match and cancels that order. The sample products are in a separate helper below it.

**Create `src/shop/Main.java`**

```java
package shop;

import java.util.List;

public class Main {
    public static void main(String[] args) {
        Catalog catalog = sampleCatalog();
        ShopService shop = new ShopService(catalog);

        // 1. Find Apple or Samsung phones priced from 500 to 900.
        Criteria apple = new BrandCriteria("Apple");
        Criteria samsung = new BrandCriteria("Samsung");
        Criteria brands = new OrCriteria(List.of(apple, samsung));
        Criteria phone = new CategoryCriteria("Phone");
        Criteria price = new PriceCriteria(500, 900);
        Criteria query = new AndCriteria(List.of(phone, brands, price));

        List<Product> results = catalog.search(query);
        for (Product product : results) {
            System.out.println(product);
        }
        if (results.isEmpty()) return;

        // 2. Add two units and place the order.
        String user = "anu";
        Product selected = results.getFirst();
        shop.add(user, selected.getId(), 2);
        Order order = shop.checkout(user);
        System.out.println(order);

        // 3. Cancel and check the latest status.
        shop.cancel(user, order.getId());
        System.out.println(shop.status(user, order.getId()));
    }

    static Catalog sampleCatalog() {
        Catalog catalog = new Catalog();
        catalog.add(new Product(1, "iPhone", "Apple", "Phone", 900));
        catalog.add(new Product(2, "Galaxy", "Samsung", "Phone", 700));
        catalog.add(new Product(3, "iPad", "Apple", "Tablet", 650));
        catalog.add(new Product(4, "Pixel", "Google", "Phone", 800));
        catalog.add(new Product(5, "GalaxyLite", "Samsung", "Phone", 350));
        return catalog;
    }
}
```

### Run the finished app


Run **shop.Main** in IntelliJ or execute these commands from the Shop folder in Windows Command Prompt.

```cmd
javac -d out src\shop\*.java
java -cp out shop.Main
```

To run all three checks with the finished code, use the following commands.

```cmd
javac -cp out -d out test\shop\*.java
java -ea -cp out shop.SearchCheck
java -ea -cp out shop.CartCheck
java -ea -cp out shop.FlowCheck
```

## End-to-end trace

| Step | Result |
|---|---|
| Search | iPhone and Galaxy match |
| Select the first result | iPhone, 900 per unit |
| Checkout | 2 × 900 = 1,800. The cart is empty. |
| Cancel | The same order now shows CANCELLED. |

**Verified output**

```text
1 | iPhone | Apple | Phone | 900
2 | Galaxy | Samsung | Phone | 700
Order #1 | PLACED | total 1800
Order #1 | CANCELLED | total 1800
```

## Concurrency and recovery

These extensions belong to a future multi-user implementation. The console data disappears when the process exits.

| Failure | Extension |
|---|---|
| Double-click checkout | Unique checkout request ID per customer and persisted result |
| Two buyers claim the last unit | Conditional stock decrement in the same transaction as the order |
| Cancel races with shipment | Conditional transition from PLACED using a version or status check |
| Price changes before purchase | Revalidate at checkout and persist the accepted unit price |
| Notification fails after checkout | Store an outbox event with the order and retry delivery |
| Catalog becomes large | Translate the same AND/OR tree into a parameterized database query with pagination |

## Interview revision

| Question | Answer |
|---|---|
| Criteria or Chain of Responsibility? | Criteria evaluates a logical expression. A chain delegates a request to a next handler. A nested OR is clearer as a tree. |
| Why Strategy and Composite together? | Each rule is interchangeable. Each group combines rules through the same interface. |
| What is the search cost? | For N products and K rule nodes, worst-case O(N × K). Short-circuiting skips unnecessary checks. |
| Where are the order rules? | The enum stores the status names. Order.advance and Order.cancel check the current status with simple if statements. |
| How do I add a rating filter? | Add a rating to Product, implement RatingCriteria and include it when building the query. Catalog.search stays unchanged. |

**Bug squash exercise** · Replace the loop in OrCriteria with the AND logic and rerun SearchCheck. Inspect which products disappear. Restore the OR logic, then replace the cart snapshot with a view over the live map and see why CartCheck fails after clear.


## Optional interactive console

<details>
<summary>Expand only if you want to type commands instead of running the fixed example.</summary>

The original menu is separate from Main. After adding this file, compile the project again and run `java -cp out shop.ShopConsole`.

| Command | Purpose |
|---|---|
| `list` | Print all five catalog entries |
| `find Phone Apple,Samsung 500 900` | Category AND either brand AND price |
| `find * Apple 0 1000` | Any category, Apple only |
| `find Phone * 0 800` | All phone brands up to 800 |
| `use ravi` | Switch customer. The initial customer is anu. |
| `add 2 3` · `cart` | Add three units of product 2 and inspect the cart |
| `checkout` | Create an order and print its ID |
| `status 1` · `cancel 1` | Read or cancel order 1 |
| `advance 1` | Simulate shipment, then delivery on the next call |
| `help` · `quit` | Display commands or exit |

Use single-word category, brand and customer names. Separate brands with commas and no spaces.

**Create `src/shop/ShopConsole.java`**

```java
package shop;

import java.util.*;

public class ShopConsole {
    private static Criteria filters(String[] words) {
        List<Criteria> rules = new ArrayList<>();
        if (!words[1].equals("*")) {
            rules.add(new CategoryCriteria(words[1]));
        }
        if (!words[2].equals("*")) {
            List<Criteria> brands = new ArrayList<>();
            for (String brand : words[2].split(",", -1)) {
                if (brand.isBlank()) throw new IllegalArgumentException("Missing brand");
                brands.add(new BrandCriteria(brand));
            }
            rules.add(new OrCriteria(brands));
        }
        rules.add(new PriceCriteria(number(words[3]), number(words[4])));
        return new AndCriteria(rules);
    }

    private static int number(String value) {
        return Integer.parseInt(value);
    }

    private static void help() {
        System.out.println("list | find CATEGORY BRAND1,BRAND2 MIN MAX | use NAME");
        System.out.println("add ID QTY | cart | checkout | status ID | cancel ID");
        System.out.println("advance ID (simulate fulfilment) | help | quit");
    }

    public static void main(String[] args) {
        Catalog catalog = Main.sampleCatalog();
        ShopService shop = new ShopService(catalog);
        String user = "anu";
        Scanner input = new Scanner(System.in);
        help();

        while (input.hasNextLine()) {
            String[] w = input.nextLine().strip().split("\\s+");
            String cmd = w[0].toLowerCase(Locale.ROOT);
            int size = 1;
            switch (cmd) {
                case "find":
                    size = 5;
                    break;
                case "add":
                    size = 3;
                    break;
                case "use":
                case "status":
                case "cancel":
                case "advance":
                    size = 2;
                    break;
            }
            if (w.length != size) {
                System.out.println("Wrong arguments. Type help.");
                continue;
            }

            try {
                switch (cmd) {
                    case "help":
                        help();
                        break;
                    case "quit":
                        return;
                    case "use":
                        user = w[1];
                        System.out.println("User " + user);
                        break;
                    case "list":
                    case "find":
                        Criteria filter = cmd.equals("list") ? new AndCriteria(List.of()) : filters(w);
                        List<Product> results = catalog.search(filter);
                        if (results.isEmpty()) System.out.println("No matches");
                        for (Product product : results) {
                            System.out.println(product);
                        }
                        break;
                    case "add":
                        shop.add(user, number(w[1]), number(w[2]));
                        System.out.println("Added");
                        break;
                    case "cart":
                        Map<Product, Integer> lines = shop.items(user);
                        if (lines.isEmpty()) System.out.println("Cart is empty");
                        for (Map.Entry<Product, Integer> line : lines.entrySet()) {
                            System.out.println(line.getKey() + " x " + line.getValue());
                        }
                        break;
                    case "checkout":
                        System.out.println(shop.checkout(user));
                        break;
                    case "status":
                        System.out.println(shop.status(user, number(w[1])));
                        break;
                    case "cancel":
                        System.out.println(shop.cancel(user, number(w[1])));
                        break;
                    case "advance":
                        System.out.println(shop.advance(number(w[1])));
                        break;
                    default:
                        System.out.println("Unknown command. Type help.");
                }
            } catch (IllegalArgumentException | IllegalStateException | ArithmeticException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```

</details>
