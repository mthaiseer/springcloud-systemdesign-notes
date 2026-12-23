# 008 · Spring Boot product API from local build to automatic deployment

[1 Setup](#1-setup) · [2 MySQL](#2-mysql) · [3 Model](#3-model) · [4 Repository](#4-repository) · [5 API](#5-api) · [6 Tests](#6-tests) · [7 Docker](#7-docker) · [8 Kubernetes](#8-kubernetes) · [9 GitHub](#9-github) · [10 Prove deployment](#10-prove-deployment) · [11 Recovery](#11-recovery)

## What happens when you push

Every branch push in your private lab repository starts the same workflow. Each successful run replaces the API in **one shared local cluster**, including pushes to feature branches. Saving a file or committing without pushing does nothing.

```text
Git push
   |
   v
GitHub hosted runner
   1  Test Java and build the JAR
   2  Build the Docker image tagged with the commit SHA
   3  Start the image with a fresh MySQL database
   4  Run the Postman collection using Newman
   5  Push that image to GitHub Container Registry (GHCR)
   |
   v
Your Windows runner
   6  Pull the same image and load it into kind
   7  Deploy to Kubernetes and wait for both pods
   8  Run the two read-only Postman checks
```

| Tool | Purpose |
|---|---|
| Java 21 · Spring Boot 4.0.2 · Gradle 8.14.3 | Simple product API and two JUnit tests |
| JDBC · Flyway · MySQL 8.4 | Save a keyboard and read it by SKU |
| Postman Desktop · Newman | Run the same requests by hand and in GitHub Actions |
| Docker Desktop · Compose · GHCR | Build, test, publish and pull the container |
| kind · kubectl · GitHub Actions | Update local Kubernetes from Windows |

**You will use three files** · This guide, `Catalog.postman_collection.json` in the project root and `catalog.yml` in `.github/workflows/`. The workflow needs one lowercase GitHub username edit in Step 9.

**Local lab only** · Use a private repository where only you can push and control workflows. A self-hosted runner executes repository commands with your account permissions. Keep Docker Desktop, your cluster and the Windows runner online. Keep the runner outside your project.

**Verified here** · The two Java unit tests and six Postman requests passed locally. The HTTP run used Spring Boot with H2 in MySQL mode. A wrong commit hash failed the smoke check as intended. The live MySQL, Docker, GHCR, GitHub Actions and Kubernetes stages still need a run in your environment.

## 1 Setup

Install JDK 21, Gradle 8.14.3, Git, Docker Desktop with Linux containers, kubectl, kind and Postman Desktop. Use Windows Command Prompt. Run one command at a time. Open extra windows in the same project folder.

```bat
java -version
gradle -v
git --version
docker version
docker compose version
kubectl version --client
kind version
mkdir catalog-api
cd catalog-api
git init -b main
```

**Check** · Gradle reports JVM 21 and Docker shows both client and server.

```text
catalog-api/
+-- build.gradle
+-- settings.gradle
+-- gradlew, gradlew.bat, gradle/wrapper/
+-- compose.yaml
+-- compose.api.yaml
+-- Catalog.postman_collection.json
+-- .dockerignore
+-- Dockerfile
+-- src/
|   +-- main/
|   |   +-- java/com/example/catalog/
|   |   |   +-- CatalogApplication.java
|   |   |   +-- Product.java
|   |   |   +-- ProductRepository.java
|   |   |   +-- ProductController.java
|   |   |   +-- VersionController.java
|   |   +-- resources/
|   |       +-- application.properties
|   |       +-- db/migration/V1__products.sql
|   +-- test/java/com/example/catalog/
|       +-- ProductTest.java
+-- k8s/
|   +-- kind.yaml
|   +-- mysql.yaml
|   +-- service.yaml
|   +-- api.yaml
+-- .github/workflows/catalog.yml
```

**`.gitignore`**

```text
.gradle/
build/
.idea/
*.iml
.env
deploy-rendered.yaml
*.log
```

**`.gitattributes`**

```text
gradlew text eol=lf
*.bat text eol=crlf
```

**`settings.gradle`**

```groovy
rootProject.name = 'catalog-api'
```

**`build.gradle`**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.2'
}

java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }
repositories { mavenCentral() }

dependencies {
    implementation platform('org.springframework.boot:spring-boot-dependencies:4.0.2')
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-flyway'
    runtimeOnly 'org.flywaydb:flyway-mysql'
    runtimeOnly 'com.mysql:mysql-connector-j'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.named('test') { useJUnitPlatform() }
tasks.named('bootJar') { archiveFileName = 'catalog.jar' }
```

```bat
gradle wrapper --gradle-version 8.14.3
gradlew.bat --version
dir gradle\wrapper
```

**Check** · Keep the wrapper JAR and properties in Git. The hosted runner uses the Linux launcher.

### CatalogApplication

```text
+-----------------------+
|   CatalogApplication  |
+-----------------------+
| + main(String[] args) |
+-----------------------+
    |
    +-- starts Spring Boot and scans com.example.catalog
```

**`src/main/java/com/example/catalog/CatalogApplication.java`**

```java
package com.example.catalog;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CatalogApplication {
    public static void main(String[] args) {
        SpringApplication.run(CatalogApplication.class, args);
    }
}
```

```bat
gradlew.bat classes
```

**Pass** · BUILD SUCCESSFUL. Start the server after configuring MySQL.

## 2 MySQL

Start one local database. GitHub CI uses the same Compose file on a fresh machine. Kubernetes gets its own database later. Use only these disposable sample credentials.

**`compose.yaml`**

```yaml
name: cataloglab
services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: catalog
      MYSQL_USER: app
      MYSQL_PASSWORD: labpass
      MYSQL_ROOT_PASSWORD: demoRootOnly
    ports:
      - "127.0.0.1:3307:3306"
    volumes:
      - catalog-data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysql", "-h127.0.0.1", "-uapp", "-plabpass", "catalog", "-e", "SELECT 1"]
      interval: 5s
      timeout: 4s
      retries: 36

volumes:
  catalog-data:
```

```bat
docker compose config --quiet
docker compose up -d --wait mysql
docker compose ps
docker compose exec -T mysql mysql -uapp -plabpass catalog -e "SELECT DATABASE();"
```

**Pass** · MySQL is healthy and the query prints `catalog`.

**`src/main/resources/application.properties`**

```properties
spring.application.name=catalog-api
spring.datasource.url=jdbc:mysql://${DB_HOST:127.0.0.1}:${DB_PORT:3307}/catalog?sslMode=DISABLED&allowPublicKeyRetrieval=true
spring.datasource.username=${DB_USER:app}
spring.datasource.password=${DB_PASSWORD:labpass}
spring.flyway.enabled=true
server.port=8080
app.revision=${APP_REVISION:local}
```

**`src/main/resources/db/migration/V1__products.sql`**

```sql
CREATE TABLE products (
    sku VARCHAR(32) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price_cents INT NOT NULL CHECK (price_cents > 0)
);
```

Run in CMD 1. In CMD 2 check the tables after startup.

```bat
gradlew.bat bootRun
```

```bat
docker compose exec -T mysql mysql -uapp -plabpass catalog -e "SHOW TABLES; SELECT version,success FROM flyway_schema_history;"
```

**Pass** · `products` and `flyway_schema_history` exist. Version 1 has success 1. Stop CMD 1 with Ctrl+C. For later schema changes add a V2 migration and leave V1 intact.

## 3 Model

A SKU uniquely identifies one product. Store 49.99 as 4999 cents. Keep the SKU uppercase so the URL and database key agree.

### Product

```text
+---------------------+
|       Product       |
+---------------------+
| - sku : String      |
| - name : String     |
| - priceCents : int  |
| + valid() : boolean |
+---------------------+
    |
    +-- one Product maps to one products row
```

**`src/main/java/com/example/catalog/Product.java`**

```java
package com.example.catalog;

public class Product {
    private String sku;
    private String name;
    private int priceCents;

    public Product() {}

    public Product(String sku, String name, int priceCents) {
        this.sku = sku;
        this.name = name;
        this.priceCents = priceCents;
    }

    public String getSku() { return sku; }
    public String getName() { return name; }
    public int getPriceCents() { return priceCents; }
    public void setSku(String sku) { this.sku = sku; }
    public void setName(String name) { this.name = name; }
    public void setPriceCents(int priceCents) { this.priceCents = priceCents; }

    public boolean valid() {
        return sku != null && sku.matches("[A-Z0-9-]{1,32}")
            && name != null && !name.isBlank() && name.length() <= 100
            && priceCents > 0;
    }
}
```

### ProductTest

```text
+----------------------+
|     ProductTest      |
+----------------------+
| + acceptsKeyboard()  |
| + rejectsBadInputs() |
+----------------------+
    |
    +-- tests Product without a server or database
```

**`src/test/java/com/example/catalog/ProductTest.java`**

```java
package com.example.catalog;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class ProductTest {
    @Test void acceptsKeyboard() {
        assertTrue(new Product("KB-1", "Keyboard", 4999).valid());
    }

    @Test void rejectsBadInputs() {
        assertFalse(new Product("KB-1", "Keyboard", 0).valid());
        assertFalse(new Product("KB-1", " ", 4999).valid());
        assertFalse(new Product("bad sku", "Keyboard", 4999).valid());
    }
}
```

```bat
gradlew.bat test --tests "*ProductTest" --rerun-tasks
```

**Pass** · Two tests pass. No database connection is needed.

## 4 Repository

### ProductRepository

```text
+------------------------------------+
|         ProductRepository          |
+------------------------------------+
| - sql : JdbcTemplate               |
| + save(Product)                    |
| + find(String) : Optional<Product> |
+------------------------------------+
    |
    +-- reads 0..1 Product by SKU through JdbcTemplate
```

**`src/main/java/com/example/catalog/ProductRepository.java`**

```java
package com.example.catalog;

import java.util.Optional;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

@Repository
public class ProductRepository {
    private final JdbcTemplate sql;

    public ProductRepository(JdbcTemplate sql) { this.sql = sql; }

    public void save(Product product) {
        sql.update("INSERT INTO products(sku,name,price_cents) VALUES (?,?,?)",
            product.getSku(), product.getName(), product.getPriceCents());
    }

    public Optional<Product> find(String sku) {
        return sql.query("SELECT sku,name,price_cents FROM products WHERE sku=?",
            (rs, row) -> new Product(rs.getString("sku"), rs.getString("name"),
                rs.getInt("price_cents")), sku).stream().findFirst();
    }
}
```

```bat
gradlew.bat classes
```

**Pass** · Compilation succeeds. Step 6 will exercise both queries through Postman.

## 5 API

### ProductController

```text
+-----------------------------------+
|         ProductController         |
+-----------------------------------+
| + create(Product) : 201, 400, 409 |
| + get(String) : 200, 404          |
+-----------------------------------+
    |
    +-- ProductRepository --> products in MySQL
```

**`src/main/java/com/example/catalog/ProductController.java`**

```java
package com.example.catalog;

import org.springframework.dao.DuplicateKeyException;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/products")
public class ProductController {
    private final ProductRepository products;

    public ProductController(ProductRepository products) { this.products = products; }

    @PostMapping
    public ResponseEntity<Product> create(@RequestBody Product product) {
        if (!product.valid()) return ResponseEntity.badRequest().build();
        try {
            products.save(product);
            return ResponseEntity.status(201).body(product);
        } catch (DuplicateKeyException duplicate) {
            return ResponseEntity.status(409).build();
        }
    }

    @GetMapping("/{sku}")
    public ResponseEntity<Product> get(@PathVariable("sku") String sku) {
        return ResponseEntity.of(products.find(sku));
    }
}
```

### VersionController

```text
+----------------------+
|  VersionController   |
+----------------------+
| + version() : String |
+----------------------+
    |
    +-- reads APP_REVISION set when the image is built
```

**`src/main/java/com/example/catalog/VersionController.java`**

```java
package com.example.catalog;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class VersionController {
    @Value("${app.revision}")
    private String revision;

    @GetMapping("/version")
    public String version() {
        return "v1 " + revision;
    }
}
```

In CMD 1 run the API. Leave it running for the next step.

```bat
gradlew.bat bootRun
```

## 6 Tests

### A · Import once

1. Save `Catalog.postman_collection.json` beside `build.gradle`. Commit this file later so GitHub can run it.
2. Open **Postman Desktop → Import** and select the JSON file.
3. Open **Catalog API → Variables**. Change `baseUrl` for the target below. Use no trailing slash. Leave `expectedSha` empty during manual testing. Save.
4. Open **Smoke → Running version** and click **Send**. Expect HTTP 200 with `v1 local`.

| Where the API runs | Collection variable `baseUrl` |
|---|---|
| Spring Boot in CMD | `http://127.0.0.1:8080` |
| Docker Compose | `http://127.0.0.1:8081` |
| Local Kubernetes | `http://127.0.0.1:18080` |

### B · Run the collection

With a fresh database select the collection, click **Run** and run one iteration in the listed order.

| Folder | Request | Expected |
|---|---|---|
| Create | POST /products | 201 |
| Smoke | GET /version | 200 and the build identity |
| Smoke | GET /products/KB-1 | 200 and the saved product |
| Errors | POST the same SKU again | 409 |
| Errors | POST a zero price | 400 |
| Errors | GET a missing SKU | 404 |

**Create keyboard** already contains this raw JSON body.

```json
{"sku":"KB-1","name":"Keyboard","priceCents":4999}
```

**Pass** · Six requests and eight assertions pass. On an existing database, run only the **Smoke** folder. Repeating Create returns 409. GitHub automatically supplies the expected commit SHA and uses a fresh database for the full collection.

### C · Package the tested API

Stop the API with Ctrl+C. Build the JAR in the project root.

```bat
gradlew.bat clean test bootJar
start build\reports\tests\test\index.html
dir build\libs\catalog.jar
```

**Pass** · Two JUnit tests pass and `catalog.jar` exists. The Postman assertions appear separately in Postman or the GitHub job log.

## 7 Docker

### A · Build one image

```text
catalog.jar + APP_REVISION --> Docker image --> /version
```

Pass a different revision for each build. This lets you verify what was actually deployed.

**`Dockerfile`**

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
ARG REVISION=manual
ENV APP_REVISION=${REVISION}
COPY build/libs/catalog.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

**`.dockerignore`**

```text
*
!build/
build/*
!build/libs/
build/libs/*
!build/libs/catalog.jar
!Dockerfile
```

```bat
docker build --build-arg REVISION=manual -t catalog-api:manual .
docker image inspect catalog-api:manual --format "{{.Id}}"
```

### B · Connect the container to Compose MySQL

The API uses the service name `mysql` inside Docker. Port 3307 is only for the Windows host.

**`compose.api.yaml`**

```yaml
services:
  api:
    image: ${IMAGE:-catalog-api:manual}
    environment:
      DB_HOST: mysql
      DB_PORT: "3306"
    depends_on:
      mysql:
        condition: service_healthy
    ports:
      - "127.0.0.1:8081:8080"
```

```bat
set "DC=docker compose -f compose.yaml -f compose.api.yaml"
%DC% config --quiet
%DC% up -d api
%DC% logs --tail=60 api
```

When `Started CatalogApplication` appears, change Postman's `baseUrl` to `http://127.0.0.1:8081`. Run **Smoke**. Expect `v1 manual` and the same keyboard. Compose defaults to the local image. GitHub supplies the `IMAGE` variable to test the commit image.

Stop Compose and retain the volume.

```bat
%DC% down
```

## 8 Kubernetes

### A · Create the cluster once

```text
Windows 127.0.0.1:18080
            |
     kind node :30080
            |
     catalog Service
       /          \
    pod A        pod B       image catalog-api:manual
       \          /
       mysql Service
            |
       MySQL pod
            |
       catalog-data PVC
```

The NodePort mapping keeps the same URL during a rollout. No port-forward terminal is needed.

**`k8s/kind.yaml`**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 18080
        listenAddress: "127.0.0.1"
        protocol: TCP
```

```bat
kind create cluster --name catalog-lab --config k8s\kind.yaml
kubectl --context kind-catalog-lab get nodes
kubectl --context kind-catalog-lab get storageclass
kubectl --context kind-catalog-lab create namespace catalog
set "K=kubectl --context kind-catalog-lab -n catalog"
```

**Pass** · The node is Ready and there is a default storage class. In any new CMD window repeat the `set "K=..."` command. Keep Docker Desktop running.

### B · Create the database credentials once

These credentials are disposable local examples. The next command creates a Secret directly in this cluster. No Secret YAML or kubeconfig belongs in Git.

```bat
%K% create secret generic catalog-db --from-literal=username=app --from-literal=password=labpass --from-literal=root-password=demoRootOnly
%K% get secret catalog-db
```

**Pass** · The Secret has three entries. Leave it in place across releases.

### C · Deploy persistent MySQL

**`k8s/mysql.yaml`**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: catalog-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  selector: {app: mysql}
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
  strategy: {type: Recreate}
  selector:
    matchLabels: {app: mysql}
  template:
    metadata:
      labels: {app: mysql}
    spec:
      containers:
        - name: mysql
          image: mysql:8.4
          env:
            - name: MYSQL_DATABASE
              value: catalog
            - name: MYSQL_USER
              valueFrom:
                secretKeyRef: {name: catalog-db, key: username}
            - name: MYSQL_PASSWORD
              valueFrom:
                secretKeyRef: {name: catalog-db, key: password}
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef: {name: catalog-db, key: root-password}
          readinessProbe:
            tcpSocket: {port: 3306}
            periodSeconds: 5
            timeoutSeconds: 4
          volumeMounts:
            - {name: data, mountPath: /var/lib/mysql}
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: catalog-data
```

```bat
%K% apply -f k8s\mysql.yaml
%K% rollout status deployment/mysql --timeout=300s
%K% get pods,pvc,svc
%K% exec deployment/mysql -- mysql -uapp -plabpass catalog -e "SELECT DATABASE();"
```

**Pass** · The claim shows Bound and the SQL query returns `catalog`. This cluster has a fresh database. Flyway will create the product table when the API starts.

### D · Deploy the API manually once

The image is already on your PC. Load it into kind. The Deployment controls the pods. The Service below routes requests to pods whose labels match its selector.

**`k8s/api.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalog
spec:
  replicas: 2
  revisionHistoryLimit: 3
  minReadySeconds: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels: {app: catalog}
  template:
    metadata:
      labels: {app: catalog}
    spec:
      containers:
        - name: api
          image: catalog-api:manual
          imagePullPolicy: Never
          ports:
            - containerPort: 8080
          env:
            - {name: DB_HOST, value: mysql}
            - {name: DB_PORT, value: "3306"}
            - name: DB_USER
              valueFrom:
                secretKeyRef: {name: catalog-db, key: username}
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef: {name: catalog-db, key: password}
          readinessProbe:
            httpGet: {path: /version, port: 8080}
            periodSeconds: 4
            timeoutSeconds: 3
```

**`k8s/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: catalog
spec:
  type: NodePort
  selector: {app: catalog}
  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30080
```

```bat
kind load docker-image catalog-api:manual --name catalog-lab
%K% apply -f k8s\service.yaml
%K% apply -f k8s\api.yaml
%K% rollout status deployment/catalog --timeout=300s
%K% get pods,svc
```

**Pass** · Two catalog pods and one MySQL pod are Ready.

### E · Seed the cluster once with Postman

Change `baseUrl` to `http://127.0.0.1:18080`. Run the entire collection once against the fresh Kubernetes database. Confirm `v1 manual` and the new keyboard. The API deployment changes on each push. The database volume persists.

```bat
%K% exec deployment/mysql -- mysql -uapp -plabpass catalog -e "SELECT * FROM products;"
```

**Pass** · KB-1, Keyboard and 4999. From now on use **Smoke** to check this cluster. Do not delete KB-1. The deployment job reads it automatically.

## 9 GitHub

### A · Create the private repository

On GitHub create an empty **private** repository called `catalog-api`. Leave README, license and .gitignore unchecked. Sign in through Git Credential Manager when prompted. Replace `YOUR-LOGIN` with your account name.

```bat
git branch -M main
git remote add origin https://github.com/YOUR-LOGIN/catalog-api.git
git remote -v
git status --short
```

### B · Register a Windows runner

GitHub-hosted CI can test the project on its own machine. The deployment job needs access to your PC’s Docker engine and kubeconfig.

1. Open the repository’s **Settings → Actions → Runners → New self-hosted runner**.
2. Select **Windows → x64**. Use the current runner archive shown by GitHub. Download it with your browser and extract the contents into `C:\actions-runner-catalog`, outside the Git repository.
3. In a separate CMD window, check that Docker, Git, kind and kubectl work as the same Windows user who created the cluster.
4. Copy GitHub’s generated `config.cmd` command, including the temporary token, into that window. Never commit the token. Use the default runner group, name the runner `catalog-pc` and enter `catalog-local` when prompted for extra labels. Keep the default work folder. Choose **N** for running as a service for this lab.
5. Start the runner interactively. Leave this window open while you want deployments.

```bat
cd /d C:\actions-runner-catalog
git --version
docker info
kind get clusters
kubectl --context kind-catalog-lab -n catalog get pods
```

Run GitHub’s `config.cmd` command here, then start the runner.

```bat
run.cmd
```

**Pass** · The console says it is listening for jobs. GitHub shows the runner as Idle with the `catalog-local` label. A stopped runner leaves CD queued. Hosted CI can still finish.

### C · Install the workflow

Save the supplied `catalog.yml` in `.github/workflows/`. Replace `your-login` in the IMAGE line with your **lowercase** GitHub login. For example, the package for a user named alex will be `ghcr.io/alex/catalog-api`. Use a fresh package name if another repository already owns it.

GitHub supplies `GITHUB_TOKEN` for each job. The hosted job gets package write access. The Windows job gets package read access. You do not need a Docker Hub account or a personal access token for this setup.

The workflow below matches the supplied file. The two jobs share a commit tag. The cluster always runs the image that passed the Postman checks.

```yaml
name: Catalog delivery

on:
  push:
    branches: ['**']
  workflow_dispatch:

concurrency:
  group: catalog-local-deploy
  queue: max

env:
  IMAGE: ghcr.io/your-login/catalog-api:${{ github.sha }}

jobs:
  publish:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '21'
          cache: gradle
      - uses: actions/setup-node@v5
        with:
          node-version: '22'

      - name: Test Java and package the JAR
        run: ./gradlew clean test bootJar --no-daemon

      - name: Build the image
        run: docker build --build-arg REVISION=${{ github.sha }} -t $IMAGE .

      - name: Start MySQL and the image
        run: docker compose -f compose.yaml -f compose.api.yaml up -d --wait api

      - name: Wait for Spring Boot
        run: npx --yes wait-on@8.0.3 --timeout 120000 http-get://127.0.0.1:8081/version

      - name: Test all six Postman requests
        run: >
          npx --yes newman@6.2.1 run Catalog.postman_collection.json
          --env-var baseUrl=http://127.0.0.1:8081
          --env-var expectedSha=${{ github.sha }}

      - name: Show logs on failure
        if: failure()
        run: docker compose -f compose.yaml -f compose.api.yaml logs --tail 80

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Push the tested image to GHCR
        run: docker push $IMAGE

  deploy:
    needs: publish
    runs-on: [self-hosted, Windows, X64, catalog-local]
    timeout-minutes: 15
    permissions:
      contents: read
      packages: read
    defaults:
      run:
        shell: cmd
    env:
      K: kubectl --context kind-catalog-lab -n catalog
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v5
        with:
          node-version: '22'
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull the published image
        run: docker pull %IMAGE%

      - name: Import the image into kind
        run: kind load docker-image %IMAGE% --name catalog-lab

      - name: Apply database and service configuration
        run: |
          %K% apply -f k8s\mysql.yaml || exit /b 1
          %K% rollout status deployment/mysql --timeout=300s || exit /b 1
          %K% apply -f k8s\service.yaml || exit /b 1

      - name: Deploy the new API
        run: |
          %K% set image -f k8s\api.yaml api=%IMAGE% --local -o yaml > deploy-rendered.yaml || exit /b 1
          %K% apply -f deploy-rendered.yaml || exit /b 1
          %K% rollout status deployment/catalog --timeout=300s || exit /b 1

      - name: Verify the deployed commit and saved product
        run: call npx --yes newman@6.2.1 run Catalog.postman_collection.json --folder Smoke --env-var baseUrl=http://127.0.0.1:18080 --env-var expectedSha=%GITHUB_SHA%

      - name: Show diagnostics on failure
        if: failure()
        run: |
          %K% get pods,svc
          %K% logs deployment/catalog --tail=80
```

**One cluster, one queue** · GitHub queues runs for this lab, up to 100 pending. If your PC goes offline, the Windows job waits and later runs queue behind it. The next release can come from any branch. Use a dedicated private practice repository.

### D · First push

Verify the JSON is at the repository root and the workflow is in its nested folder. The workflow needs both files in Git.

Back in the project CMD, review the staged files, including the wrapper. Keep the runner directory, real credentials and kubeconfig outside the repository.

```bat
dir Catalog.postman_collection.json
dir .github\workflows\catalog.yml
git add .
git update-index --chmod=+x gradlew
git ls-files --stage gradlew
git diff --cached --stat
```

**Check** · Confirm mode `100755` for `gradlew` and verify the wrapper JAR appears in the staged files.

```bat
git commit -m "Build catalog API with MySQL and local Kubernetes deployment"
git push -u origin main
```

If Git asks for your identity, configure your actual Git name and email for this repository.

Open **GitHub → Actions → Catalog delivery**.

| Stage | What to see |
|---|---|
| publish | Java tests pass, Docker builds, Newman reports zero failures and the registry accepts the push |
| GitHub → Packages → catalog-api | The full commit hash appears as an image tag |
| deploy | Windows pulls that tag, kind imports it, Kubernetes finishes the rollout and four smoke assertions pass |

```bat
git rev-parse HEAD
kubectl --context kind-catalog-lab -n catalog get deployment catalog -o custom-columns=IMAGE:.spec.template.spec.containers[0].image
```

**Pass** · In Postman use `http://127.0.0.1:18080` and send **Running version**. Expect `v1` followed by the same full hash. **Read keyboard** should still return priceCents 4999.

## 10 Prove deployment

### A · Change one line

In `src/main/java/com/example/catalog/VersionController.java` change only the return line.

```java
return "v2 " + revision;
```

From the repository root run these commands.

```bat
git diff
git add src/main/java/com/example/catalog/VersionController.java
git commit -m "Show v2 in the version endpoint"
git push
```

Wait for **publish** and **deploy** to turn green. No manual Gradle build, Docker build, image push or kubectl apply is required.

```bat
git rev-parse HEAD
```

In Postman set the collection variable `expectedSha` to that hash and run **Smoke** with `baseUrl` set to `http://127.0.0.1:18080`.

| Evidence | Expected result |
|---|---|
| GitHub Packages | A new image tagged with the commit hash |
| Running version | `v2` and that same hash |
| Read keyboard | Same SKU, name and price |
| Postman results | Four assertions pass |

Clear `expectedSha` before the next manual test if you don't want to update it on each push. The workflow supplies it automatically.

### B · Verify the failure path

In `ProductTest.java` change `assertTrue` in `acceptsKeyboard` to `assertFalse`. This intentionally fails the unit test. Use this experiment only in your personal lab.

```bat
git add src/test/java/com/example/catalog/ProductTest.java
git commit -m "Demonstrate the CI test gate"
git push
```

**Expected** · The publish job fails at the Java test. There is no new image for this failed commit and deploy is skipped. Postman still shows the last successful revision. To restore the test, revert that exact test-only commit. Run the following only if the failed commit is still HEAD.

```bat
git log -1 --oneline
git revert --no-edit HEAD
git push
```

The revert creates a fresh commit. A successful run publishes and deploys a new hash.

### C · Everyday use

```bat
git status
git add src
git commit -m "Update the catalog API"
git push
```

Stage other changed files explicitly if you edited Kubernetes, Docker, the workflow or Postman tests. If you change a request in Postman, export the updated collection as v2.1 to the same filename and commit it. The repository copy is what Newman runs. Keep the **Smoke** folder read-only.

## 11 Recovery

| Symptom | First check |
|---|---|
| Workflow missing | Check `.github/workflows/catalog.yml` is committed and Actions is enabled |
| Wrapper permission denied | Repeat `git update-index --chmod=+x gradlew`, commit and push |
| Container build fails | Confirm `build/libs/catalog.jar` exists and .dockerignore permits it |
| GHCR denied | Verify lowercase owner, workflow package permissions and repository access in the package settings |
| Deploy queued | Check `run.cmd`, Docker Desktop, cluster name and `catalog-local` runner label |
| Smoke says 404 | Check the base URL and that KB-1 was created once in that database |
| Old SHA in Postman | Check the runner, rollout and collection variables. Remove overriding environment variables |
| YAML rejects `queue` in an older editor | The lab uses GitHub.com workflow queues. Update the editor schema |

### Inspect or roll back

```bat
set "K=kubectl --context kind-catalog-lab -n catalog"
%K% get pods,svc,pvc
%K% logs deployment/catalog --tail=100
%K% rollout history deployment/catalog
```

A failure before image publication leaves the current deployment alone. A failure during the smoke test happens **after** deployment. Inspect the logs first. If the previous image is known to work with the current database, restore it using the following commands.

```bat
%K% rollout undo deployment/catalog
%K% rollout status deployment/catalog --timeout=300s
```

Run **Smoke** in Postman with the previous SHA or a blank `expectedSha`. Rolling back the image does not undo Flyway migrations. Fix the source and push again. Keep migrations compatible with older pods during rolling updates.

### Pause or remove the lab

- **Pause** · Ctrl+C in the runner window stops local deployments. Restart it with `run.cmd` in the runner folder. Keep the cluster for your next session.
- **Remove the runner** · Follow the removal command shown in repository Settings → Actions → Runners. Revoke it before sharing the repository.
- **Delete the cluster only when finished** · The command below removes the local Kubernetes database and its volume. The separate Compose data volume remains.

```bat
kind delete cluster --name catalog-lab
```

### References

[GitHub runner setup](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners) · [Self-hosted runner security](https://docs.github.com/en/actions/reference/security/secure-use) · [GHCR publishing](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images) · [Workflow queues](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency) · [Postman collection export](https://learning.postman.com/v11/docs/getting-started/importing-and-exporting/exporting-data) · [Newman](https://github.com/postmanlabs/newman)
