# Middleware library in Java 21

## Table of contents

- [Requirements](#requirements)
- [Build order](#build-order)
- [01 Request](#01-request) · [02 Response](#02-response)
- [03 Handler](#03-handler) · [04 Middleware](#04-middleware)
- [05 Body validation](#05-body-validation) · [06 Parameter validation](#06-parameter-validation)
- [07 Authentication](#07-authentication) · [08 Authorization](#08-authorization)
- [09 Post controller](#09-post-controller) · [10 Route mapper](#10-route-mapper)
- [11 Main](#11-main) · [Run](#run)

## Requirements

Build a console library that maps a method and path to a chain of handlers. Use one request and one response throughout the call. No database or HTTP server is needed.

| Route | Checks in execution order | Result |
|---|---|---|
| `POST /api/v1/posts` | Body → category → authentication → role | Simulate creating a post |
| `GET /api/v1/posts` | Category only | Show a public category |
| Unknown method and path combination | Stop at the mapper | 404 |

- Each handler can modify the request, call the next handler, then do more work when the call returns.
- A failed check writes a response and returns immediately. Only requests that pass all configured checks reach the controller.
- For this example the body is a title. The category must be **java OR design**. A writer must be an **AUTHOR OR ADMIN**. The tokens are console examples only.

```mermaid
flowchart TD
    R[Route mapper] -->|POST| B[Validate body]
    R -->|GET| G[Validate category]
    R -->|No match| N[404]
    B --> P[Validate category]
    P --> A[Authenticate]
    A --> Z[Check role]
    Z --> C[Create post]
    G --> L[List posts]
    B -->|Invalid| X[400]
    P -->|Invalid| X
    G -->|Invalid| X
    A -->|Unknown token| Y[401]
    Z -->|Role denied| F[403]
```

## Build order

Create a Java 21 project in IntelliJ. Under **src**, create the package **middleware**. Add each file once in the order below. Each step compiles with the preceding files. Run only the final Main.

## 01 Request

**Request.java** carries the input. Body validation can trim the title. Authentication supplies the role later, so the caller cannot pass a role to the constructor.

```java
package middleware;

public class Request {
    private final String method;
    private final String path;
    private String body;
    private final String category;
    private final String token;
    private String role;

    public Request(String method, String path, String body, String category, String token) {
        this.method = method;
        this.path = path;
        this.body = body;
        this.category = category;
        this.token = token;
    }

    public String getMethod() { return method; }
    public String getPath() { return path; }
    public String getBody() { return body; }
    public String getCategory() { return category; }
    public String getToken() { return token; }
    public String getRole() { return role; }

    public void setBody(String body) { this.body = body; }
    void setRole(String role) { this.role = role; }
}
```

## 02 Response

**Response.java** holds the result. A middleware can send an error, or the controller can send the successful response.

```java
package middleware;

public class Response {
    private int status = 500;
    private String message = "No response sent";

    public void send(int status, String message) {
        this.status = status;
        this.message = message;
    }

    public int getStatus() { return status; }
    public String getMessage() { return message; }
}
```

## 03 Handler

**Handler.java** gives middleware and controllers the same entry point.

```mermaid
classDiagram
    Handler ..> Request : reads or updates
    Handler ..> Response : writes
    class Handler {
        <<interface>>
        +handle(Request req, Response res) void
    }
```

```java
package middleware;

public interface Handler {
    void handle(Request req, Response res);
}
```

## 04 Middleware

**Middleware.java** stores the next object in the chain. Every middleware has exactly one successor. A controller ends the chain and implements Handler directly.

```mermaid
classDiagram
    Handler <|.. Middleware
    Middleware --> "1" Handler : next
    Handler <|.. PostController
    class Middleware {
        <<abstract>>
        #Handler next
    }
```

```java
package middleware;

import java.util.Objects;

public abstract class Middleware implements Handler {
    protected final Handler next;

    protected Middleware(Handler next) {
        this.next = Objects.requireNonNull(next);
    }
}
```

**How does the chain move?** The constructor stores a reference. Calling `next.handle(req, res)` invokes that object's implementation. Returning before that line stops the request. Main never needs a traversal loop.

## 05 Body validation

**BodyValidationHandler.java** rejects a blank title and trims a valid one. The last print runs after the downstream handler returns, even if it returned a rejection.

```java
package middleware;

public class BodyValidationHandler extends Middleware {
    public BodyValidationHandler(Handler next) {
        super(next);
    }

    @Override
    public void handle(Request req, Response res) {
        String body = req.getBody();
        if (body == null || body.isBlank()) {
            res.send(400, "Title is required");
            return;
        }

        req.setBody(body.strip());
        System.out.println("Body validated");
        next.handle(req, res);
        System.out.println("Back in body handler, status " + res.getStatus());
    }
}
```

## 06 Parameter validation

**ParamsValidationHandler.java** implements the category OR filter. Both routes use this class, each with a different successor.

```java
package middleware;

public class ParamsValidationHandler extends Middleware {
    public ParamsValidationHandler(Handler next) {
        super(next);
    }

    @Override
    public void handle(Request req, Response res) {
        String category = req.getCategory();
        boolean allowed = "java".equals(category) || "design".equals(category);
        if (!allowed) {
            res.send(400, "Category must be java or design");
            return;
        }

        System.out.println("Category validated");
        next.handle(req, res);
    }
}
```

## 07 Authentication

**AuthenticationHandler.java** looks up a demo token. The next handler reads the resulting role from the same request.

```java
package middleware;

import java.util.Map;

public class AuthenticationHandler extends Middleware {
    private final Map<String, String> roles = Map.of(
        "demo-author", "AUTHOR",
        "demo-admin", "ADMIN",
        "demo-reader", "READER"
    );

    public AuthenticationHandler(Handler next) {
        super(next);
    }

    @Override
    public void handle(Request req, Response res) {
        String token = req.getToken();
        String role = token == null ? null : roles.get(token);
        if (role == null) {
            res.send(401, "Missing or invalid token");
            return;
        }

        req.setRole(role);
        System.out.println("Authenticated as " + role);
        next.handle(req, res);
    }
}
```

## 08 Authorization

**RoleHandler.java** checks permission. A reader has a valid token but cannot create a post. The early return prevents the controller from running.

```mermaid
classDiagram
    Middleware <|-- BodyValidationHandler
    Middleware <|-- ParamsValidationHandler
    Middleware <|-- AuthenticationHandler
    Middleware <|-- RoleHandler
    AuthenticationHandler ..> Request : writes role
    RoleHandler ..> Request : reads role
```

```java
package middleware;

public class RoleHandler extends Middleware {
    public RoleHandler(Handler next) {
        super(next);
    }

    @Override
    public void handle(Request req, Response res) {
        String role = req.getRole();
        if (!"AUTHOR".equals(role) && !"ADMIN".equals(role)) {
            res.send(403, "Posting is forbidden");
            return;
        }

        System.out.println("Posting allowed");
        next.handle(req, res);
    }
}
```

## 09 Post controller

**PostController.java** is the last POST handler. Its separate public listing method will serve GET. Both operations simulate a result without storing data.

```java
package middleware;

public class PostController implements Handler {
    @Override
    public void handle(Request req, Response res) {
        System.out.println("Post controller");
        res.send(201, "Created " + req.getBody() + " in " + req.getCategory());
    }

    public void list(Request req, Response res) {
        res.send(200, "Public posts in " + req.getCategory());
    }
}
```

## 10 Route mapper

**RouteMapper.java** stores one first handler per exact method and path. Each dispatch creates a fresh response and calls the first handler once.

```mermaid
classDiagram
    RouteMapper "1" --> "0..*" Handler : route entries
    Middleware --> "1" Handler : next
    RouteMapper ..> Response : creates
    Handler <|.. Middleware
    Handler <|.. PostController
```

```java
package middleware;

import java.util.HashMap;
import java.util.Map;

public class RouteMapper {
    private final Map<String, Handler> routes = new HashMap<>();

    public void register(String method, String path, Handler first) {
        routes.put(method + " " + path, first);
    }

    public Response dispatch(Request req) {
        Response res = new Response();
        Handler first = routes.get(req.getMethod() + " " + req.getPath());

        if (first == null) {
            res.send(404, "Route not found");
            return res;
        }

        first.handle(req, res);
        return res;
    }
}
```

## 11 Main

**Main.java** builds the POST chain from the controller backward. At runtime the request travels forward, starting at body validation.

| Object | Its next handler |
|---|---|
| body | params |
| params | auth |
| auth | role |
| role | controller |
| publicParams | controller.list |

```java
package middleware;

public class Main {
    public static void main(String[] args) {
        PostController controller = new PostController();

        Handler role = new RoleHandler(controller);
        Handler auth = new AuthenticationHandler(role);
        Handler params = new ParamsValidationHandler(auth);
        Handler body = new BodyValidationHandler(params);

        Handler publicParams = new ParamsValidationHandler(controller::list);

        RouteMapper router = new RouteMapper();
        router.register("POST", "/api/v1/posts", body);
        router.register("GET", "/api/v1/posts", publicParams);

        Request req = new Request("POST", "/api/v1/posts",
                "  Java middleware  ", "design", "demo-author");

        Response res = router.dispatch(req);
        System.out.println(res.getStatus() + " " + res.getMessage());
    }
}
```

The method reference `controller::list` lets the GET chain call `list(req, res)` using the same Handler interface. GET skips body validation, authentication and authorization.

## Run

Run **Main** in IntelliJ or use Windows Command Prompt from the project root.

```cmd
javac -d out src\middleware\*.java
java -cp out middleware.Main
```

**Console output**

```text
Body validated
Category validated
Authenticated as AUTHOR
Posting allowed
Post controller
Back in body handler, status 201
201 Created Java middleware in design
```

The controller sees the trimmed title and sets status 201. Each call then returns to its caller. That is why the body handler can print the final status before Main prints the response.
