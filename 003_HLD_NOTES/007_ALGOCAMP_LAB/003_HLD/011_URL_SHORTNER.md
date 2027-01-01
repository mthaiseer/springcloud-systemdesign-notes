# URL Shortener · High-Level Design

| Define the problem | Build the design | Operate and scale |
|---|---|---|
| [01 Campaign](#01-campaign) | [06 REST APIs](#06-rest-apis) | [11 Cache strategy](#11-cache-strategy) |
| [02 Requirements](#02-requirements) | [07 Schema](#07-schema) | [12 Failures](#12-failures) |
| [03 Targets](#03-targets) | [08 Base62](#08-base62) | [13 Production](#13-production) |
| [04 Estimates](#04-estimates) | [09 Six design stages](#09-six-design-stages) | [14 Growth](#14-growth) |
| [05 Technology choices](#05-technology-choices) | [10 Request flows](#10-request-flows) | [15 Interview](#15-interview-practice) · [Sources](#sources) |

**Start here** · One Spring Boot service and a unique MySQL index solve the core problem. Replicate for availability. Add Redis when measurements show a benefit.

**Diagram key** · Yellow = client · Blue = routing · Pink = application · Purple = database · Green = cache. Follow each diagram down the page.

## 01 Campaign

A retailer advertises a summer sale on YouTube, Google Ads and Instagram. It wants one short link that works across all three channels.

| Long destination | Short link |
|---|---|
| https://example.com/products/summer-sale | https://short.ly/aB12xyz |

```mermaid
flowchart TD
    A["Campaign manager"]:::client -->|"Submit long URL"| S["URL shortener"]:::app
    S -->|"Return aB12xyz"| P["Publish the short link"]:::client
    P --> Y["YouTube"]:::client
    P --> G["Google Ads"]:::client
    P --> I["Instagram"]:::client
    Y --> V["Visitor opens short link"]:::client
    G --> V
    I --> V
    V --> R["302 · Location header"]:::app
    R --> D["Browser opens summer sale"]:::client
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
```

| Problem | Design question |
|---|---|
| Uniqueness | Can two creators claim the same code? |
| Storage | How much space will five years of links need? |
| Latency | How quickly can a browser learn the destination? |

The examples use illustrative domains. Use a domain you control for deployment. The API examples below use a separate mapping to Google.

## 02 Requirements

| ID | User action | Expected result |
|---|---|---|
| FR1 | Submit a valid URL | Receive a unique short link |
| FR2 | Open an active short link | Browser receives a redirect |
| FR3 | Request an available alias | Receive that exact alias |
| FR4 | Claim an existing code | HTTP 409, existing mapping unchanged |
| FR5 | Submit an invalid URL or open a missing code | HTTP 400 or 404 respectively |

**Boundary** · Accept absolute HTTP or HTTPS destinations with a valid host. Reject unsafe schemes, credentials and redirect loops back to this service. A valid destination can go offline later. The browser discovers that failure after redirection.

**Optional later** · Click analytics, expiry, user accounts and link management. The initial mapping is immutable. New submissions of the same destination may receive different codes.

## 03 Targets

| Workload input | Assumption |
|---|---:|
| Monthly active users | 10⁶ |
| Daily creators | 50% of that group |
| Links per daily creator | 2 |
| Reads per write | 100 |
| Peak traffic | 5× average |
| Planned annual capacity | 5 × 10⁸ links |
| Retention | 5 years |

| Quality target | Interpretation |
|---|---|
| Availability | 99.99% of eligible redirects succeed |
| Redirect latency | Proposed p95 ≤ 100 ms from regional ingress to 302 response |
| Consistency | One globally unique code per committed mapping |
| Read after create | A successful POST must be immediately resolvable |

At 100 reads per write, **100 ÷ 101 ≈ 99%** of requests are redirects. Protect this path first. Exclude the destination page load from redirect timing.

A 99.99% request target allows 1 failed eligible request per 10,000. A separate time-based target of 99.99% would allow about 4.32 minutes of downtime in 30 days.

## 04 Estimates

### 4.1 Powers of ten

| Quantity | Remember |
|---|---|
| Thousand · million · billion | 10³ · 10⁶ · 10⁹ |
| KB · MB · GB · TB | 10³ · 10⁶ · 10⁹ · 10¹² bytes |
| One day | 86,400 s = 8.64 × 10⁴ s ≈ 10⁵ s |
| One millisecond | 10⁻³ s |
| One byte | 8 bits |

Multiply powers of ten by adding exponents. Divide by subtracting them. For example, 10⁶ ÷ 10⁵ = 10¹ = 10.

### 4.2 Traffic

**QPS** means requests per second here. Use 10⁵ seconds per day for interview math.

| Step | Calculation | Result |
|---|---|---:|
| Daily creators | 10⁶ × 0.5 | 5 × 10⁵ |
| Daily writes | 5 × 10⁵ × 2 | 10⁶ |
| Daily reads | 10⁶ × 10² | 10⁸ |
| Average writes/s | 10⁶ ÷ 10⁵ | 10 |
| Average reads/s | 10⁸ ÷ 10⁵ | 1,000 |
| Peak writes/s | 10 × 5 | **50** |
| Peak reads/s | 1,000 × 5 | **5,000** |

**Now use 86,400 seconds.** Keep full precision until the last step.

| Requests/s | Average | Peak × 5 |
|---|---:|---:|
| Creates | 11.57 | 57.87 |
| Redirects | 1,157.41 | 5,787.04 |
| Total | 1,168.98 | **5,844.91** |

```mermaid
flowchart TD
    U["1 million users"]:::client --> A["1 million creates per day"]:::app
    A --> E["Expected · 365M per year"]:::db
    A --> P["Planned · 500M per year"]:::db
    E --> X["Test about 5,845 peak requests/s"]:::gate
    P --> Y["Test about 8,007 peak requests/s"]:::gate
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
```

**Why two targets?** The annual plan allows 500 ÷ 365 ≈ 1.37× expected volume. If the read ratio and peak factor hold, planned peak = (5 × 10⁸ ÷ 365 ÷ 86,400) × 101 × 5 ≈ **8,007 requests/s**.

### 4.3 Storage

| Field from the sketch | Average bytes |
|---|---:|
| BIGINT primary key | 8 |
| Original URL | 25 |
| Short code | 7 |
| **Raw total** | **40** |

| Expected traffic | Calculation | Raw storage |
|---|---|---:|
| Day | 10⁶ × 4 × 10¹ B | 40 MB |
| Year | 365 × 40 MB | 14.6 GB |
| Five years | 5 × 14.6 GB | 73 GB |

**Five-year capacity plan**

1. Rows = 5 × (5 × 10⁸) = **2.5 × 10⁹**.
2. Bytes = (2.5 × 10⁹) × (4 × 10¹) = 10 × 10¹⁰ = **10¹¹ B**.
3. GB = 10¹¹ ÷ 10⁹ = 10² = **100 GB**.

<details>
<summary>How much storage should we actually budget?</summary>

Assume an average of 200 B for the encoded URL and 50 B for all remaining fields and row overhead. Use 30% for secondary indexes as a placeholder. Measure compressed and uncompressed bytes with representative data.

| Planned five-year footprint | 40 B sketch | 250 B example |
|---|---:|---:|
| Table data | 100 GB | 625 GB |
| Extra index space | 30 GB | 187.5 GB |
| Primary including indexes | 130 GB | 812.5 GB |
| One additional full copy | 130 GB | 812.5 GB |
| **Both copies** | **260 GB** | **1.625 TB** |

Allow separate room for backups, logs, free space and migrations. With 25% extra space per copy, 812.5 × 1.25 ≈ 1,016 GB per database host. Managed service billing and physical replication vary.

</details>

### 4.4 Network

Assume these average HTTP sizes including headers. Exclude TLS, TCP, retries, replication and the destination page.

| Operation | Request | Response |
|---|---:|---:|
| Create | 800 B | 300 B |
| Redirect | 500 B | 250 B |

| Traffic | Bytes/day | Peak Mbps |
|---|---:|---:|
| Incoming creates | 10⁶ × 800 = 0.8 GB | 0.37 |
| Incoming redirects | 10⁸ × 500 = 50 GB | 23.15 |
| Outgoing create replies | 10⁶ × 300 = 0.3 GB | 0.14 |
| Outgoing 302 replies | 10⁸ × 250 = 25 GB | 11.57 |

**Example** · Peak redirect egress = (2.5 × 10¹⁰ B × 8 × 5) ÷ (8.64 × 10⁴ s) ≈ 1.157 × 10⁷ bits/s = **11.57 Mbps**.

| Measure | In | Out |
|---|---:|---:|
| Daily | 50.8 GB | 25.3 GB |
| Average | 4.70 Mbps | 2.34 Mbps |
| Peak | **23.52 Mbps** | **11.71 Mbps** |
| 30 days | 1.524 TB | 759 GB |

Use daily totals for monthly transfer. The service sends a Location header. The browser downloads the sale page from the retailer.

### 4.5 Compute

**Illustrative inputs** · Assume 0.5 ms of app CPU per read and 2 ms per create. Mean time in the service is 20 ms per read and 38 ms per create, including waits. These are hypothetical benchmark inputs.

| Peak CPU work | Requests/s × CPU seconds | vCPU |
|---|---|---:|
| Reads | 5,787.04 × 5 × 10⁻⁴ | 2.89 |
| Writes | 57.87 × 2 × 10⁻³ | 0.12 |
| **Total** | | **3.01** |

At 60% target CPU, 3.01 ÷ 0.60 ≈ **5.02 vCPU**. Round up to six across the serving fleet. Recalculate for the annual plan and you need approximately **6.87 vCPU**.

**Little’s Law** · Mean requests in flight = completed requests/s × mean response time in seconds during a stable peak.

| Path | Calculation | In flight |
|---|---|---:|
| Redirect | 5,787.04 × 2 × 10⁻² | 115.74 |
| Create | 57.87 × 3.8 × 10⁻² | 2.20 |
| Total | | **≈118** |

Waiting requests consume time without necessarily using CPU. Do not equate 118 in-flight requests to 118 database connections.

**Choose a test instance** · Try 4 vCPU and 4 GiB RAM. Assume 2 GiB heap, 1 GiB for JVM native memory and OS, and 1 GiB spare. Verify resident memory and GC pauses.

Suppose **one instance sustains 4,000 requests/s** at the required p95 with operating headroom. Round up, then add one spare.

| Demand | Serving instances | With one failure |
|---|---:|---:|
| Expected peak | ceil(5,845 ÷ 4,000) = 2 | **3** |
| Annual-plan peak | ceil(8,007 ÷ 4,000) = 3 | **4** |

Four instances provision 16 GiB RAM in total. With one down, the remaining three have 12 vCPU. A 2+2 split across two zones leaves only 8,000 requests/s after an entire zone fails. For that stricter target, test 3+3 or 2+2+2 across three zones.

### 4.6 Cache

**Assumption** · The most popular 20% of mappings attract 80% of redirects. This is a workload hypothesis. Confirm it from a frequency histogram.

| Five-year plan | Calculation | Result |
|---|---|---:|
| Hot mappings | 0.2 × 2.5 × 10⁹ | 5 × 10⁸ |
| At 300 B per entry | 5 × 10⁸ × 3 × 10² | 150 GB |
| At 75% occupancy | 150 ÷ 0.75 | 200 GB |
| With one cache replica | 200 × 2 | 400 GB |

**Start smaller** · If the hottest 10⁷ codes fit the workload, they use 3 GB live or about 4 GB per copy. Measure the hit ratio before expanding the cache. Evictions, expiry and cold starts can lower it.

| Rounded peak | 80% cache hits | Cache unavailable |
|---|---:|---:|
| Redirects/s | 5,000 | 5,000 |
| DB reads/s | 5,000 × 0.2 = 1,000 | 5,000 |
| DB creates/s | 50 | 50 |
| Total DB operations/s | **1,050** | **5,050** |

At the exact expected peak, DB reads rise from about 1,157/s to 5,787/s during failure. Include cache fills in Redis benchmarks. A cache miss can cause a GET, database lookup and SET.

### 4.7 Summary

| Metric | Expected workload | Capacity plan |
|---|---:|---:|
| Annual creates | 365M | 500M |
| Peak HTTP requests/s | 5,845 | 8,007 |
| Raw data in 5 years | 73 GB | 100 GB |
| Two indexed copies at 250 B/row | 1.186 TB | 1.625 TB |
| Peak ingress / egress | 23.52 / 11.71 Mbps | 32.22 / 16.05 Mbps |
| App CPU at 60% | 5.02 vCPU | 6.87 vCPU |
| Mean in flight at peak | 118 | 162 |
| App instances including one spare | 3 | 4 |
| Hot cache per copy at 75% occupancy | 146 GB | 200 GB |

## 05 Technology choices

**Decision** · Begin with Java 21, Spring Boot, an indexed MySQL writer and a load balancer for multiple application instances. Test the uncached path first. Protect the writer with a standby when operating against the availability objective.

| Need | Choose | Reason |
|---|---|---|
| Up to 8,007 peak requests/s | Stateless Spring Boot | One deployable service handles both routes. Scale copies independently of data. |
| Unique aliases and point reads | MySQL InnoDB | One unique index resolves races and serves the lookup. |
| Seven-character codes | Random Base62 + unique insert | No distributed ID service at this write rate. |
| Multiple healthy targets | AWS ALB or redundant NGINX | Route around failed instances. A single proxy would remain a failure point. |
| Repeated lookups | Redis when measured | 80% hits cut DB reads by 5×. Compare the gain to RAM cost. |
| Abuse control | App limits first | Add Spring Cloud Gateway for shared policies across services. |
| Optional click tracking | Start with aggregated logs | Add Kafka for durable replay or multiple independent consumers. |

### Can one MySQL instance handle it?

**Capacity** · One writer is a reasonable candidate. Test about 7,927 indexed reads/s and 79 creates/s with the planned working set, including a cold cache. Count actual SQL operations, index I/O, connection waits and p95. The estimates alone cannot prove the instance is sufficient.

**Availability** · One process can pass a throughput test and still disappear during a restart. Multiple app targets and database failover address different risks. Test recovery against the 99.99% objective.

<details>
<summary>Reference figures from the notes · Illustrative only</summary>

| Component | Latency | Throughput |
|---|---:|---:|
| Redis GET | 1 ms | 100K requests/s |
| Redis SET | 1–2 ms | Workload dependent |
| MySQL read | 5–30 ms | 50K TPS |
| MySQL write | 5–30 ms | 20K TPS |
| App server | Workload dependent | 100K requests/s |
| Kafka | 1–5 ms | 500K messages/s |

These figures do not represent guaranteed limits. SQL transactions, Redis operations, messages and HTTP requests count different work. Do not add them. The 4,000 requests/s per app assumption is a separate sizing exercise.

</details>

<details>
<summary>Why delay NoSQL, replicas, sharding, Kafka and microservices?</summary>

| Question | Decision |
|---|---|
| Why SQL? | A single unique constraint and transaction give a clear owner for each alias. A key-value database with conditional inserts is also viable when scale or distribution requirements change. |
| Need read replicas? | Test indexed reads first. A replica can offload reads, but recent writes may be absent. Route misses to the writer before declaring a code unknown. |
| Need sharding? | No measured bottleneck yet. Shard only after evaluating write saturation, data size, restore time and growth. |
| Need Redis? | Compare uncached p95 against 100 ms. Add it if the hot set and avoided DB work justify the cost. |
| Need a gateway? | A separate hop adds latency and another failure mode. Adopt it when multiple APIs need centralized routing or quotas. |
| Need Kafka? | The redirect needs a destination, not a stream. Add a durable analytics path only with a defined delivery requirement. |
| Need microservices? | Keep creation and lookup together until ownership, release cadence or scaling profiles diverge materially. |

</details>

## 06 REST APIs

| Operation | Endpoint | Success |
|---|---|---|
| Generate a code | `POST /api/v1/shortUrl` | 201 |
| Request an alias | Same POST with `customAlias` | 201 |
| Resolve a code | `GET /{shortCode}` | 302 + Location |

### Create a short URL

```json
{
  "originalUrl": "https://www.google.com"
}
```

Example HTTP 201 body. The numeric ID is internal. The public code is generated independently.

```json
{
  "success": true,
  "message": "Short URL created",
  "data": {
    "id": 1001,
    "originalUrl": "https://www.google.com",
    "shortCode": "aB12xyz",
    "shortUrl": "https://short.ly/aB12xyz"
  }
}
```

### Request a custom alias

```json
{
  "originalUrl": "https://www.google.com",
  "customAlias": "mygoogle"
}
```

Return the same 201 structure with `shortCode` set to `mygoogle`. On conflict return HTTP 409 with `{"success":false,"message":"Alias already taken"}`. Never silently change a requested alias.

### Redirect a browser

```http
GET /aB12xyz HTTP/1.1
Host: short.ly
```

```http
HTTP/1.1 302 Found
Location: https://www.google.com
Cache-Control: no-store
Content-Length: 0
```

The browser receives an address and makes a separate request to that destination. The shortener never downloads the page to perform a redirect.

| Code | Meaning | Use here |
|---|---|---|
| 201 | Created | Mapping committed |
| 301 | Permanent | Can be cached heuristically. Future visits may skip the service. |
| 302 | Temporary | Default for GET with `no-store` to keep visits visible |
| 307 | Temporary, method preserved | Useful when method and body must survive a redirect |
| 400 | Invalid input | Bad URL, scheme or alias |
| 404 | No active mapping | Unknown or expired code |
| 409 | Conflict | Alias already exists |
| 429 | Rate limited | Return an appropriate `Retry-After` |
| 503 | Unavailable | No reliable answer within the request budget |

**Why 302?** For GET, both 302 and 307 work. A 302 can also be cached with appropriate response headers. Explicit `no-store` prevents compliant caches from reusing this response. Redis can still store the internal mapping. Count redirect requests separately from verified human visits.

<details>
<summary>Windows CMD · Exercise the contract against a running implementation</summary>

This is an HLD. The commands assume a service implementing the contract at localhost:8080.

```cmd
set "BASE=http://localhost:8080"
curl.exe -i -H "Content-Type: application/json" -d "{\"originalUrl\":\"https://www.google.com\"}" "%BASE%/api/v1/shortUrl"
curl.exe -i -H "Content-Type: application/json" -d "{\"originalUrl\":\"https://www.google.com\",\"customAlias\":\"mygoogle\"}" "%BASE%/api/v1/shortUrl"
curl.exe -i "%BASE%/mygoogle"
curl.exe -i "%BASE%/unknown42"
```

Expect 201, 201, 302 and 404 on an empty database. Repeat the alias POST for 409. Do not add `-L` when inspecting the redirect itself. Use `curl.exe -L "%BASE%/mygoogle"` only to follow it.

</details>

## 07 Schema

One table stores both automatic and custom codes. A shared namespace prevents two destinations claiming the same short URL.

```mermaid
erDiagram
    direction TB
    LINKS {
        BIGINT id PK
        TEXT original_url
        VARCHAR short_code UK
        TIMESTAMP created_at
        TIMESTAMP expires_at
    }
```

```sql
CREATE TABLE links (
    id BIGINT NOT NULL AUTO_INCREMENT,
    original_url TEXT NOT NULL,
    short_code VARCHAR(32) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NULL DEFAULT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_code (short_code)
);
```

| Decision | Reason |
|---|---|
| BIGINT primary key | Stable internal identity and room for billions of rows |
| Unique `ascii_bin` short code | Indexed, case-sensitive equality. `aB12xyz` and `AB12xyz` differ. |
| TEXT destination | Store variable-length URLs. Apply a documented request size limit. |
| No unique original URL | Separate campaigns can point to the same page. |
| Nullable expiry | A null value means no scheduled expiration. |

Allow 3–32 ASCII letters or digits for custom aliases. Reserve application routes such as `api` and `health`. Reject whitespace. Preserve case at every proxy and cache layer.

<details>
<summary>Try the SQL · Insert, resolve and trigger an alias conflict</summary>

Run on an empty disposable table. The fixed ID makes the example reproducible. In production omit `id` and let MySQL assign it.

```sql
INSERT INTO links (id, original_url, short_code)
VALUES (1001, 'https://www.google.com', 'aB12xyz');

SELECT id, short_code, original_url FROM links
WHERE short_code = 'aB12xyz'
  AND (expires_at IS NULL OR expires_at > CURRENT_TIMESTAMP);
```

| id | short_code | original_url |
|---:|---|---|
| 1001 | aB12xyz | https://www.google.com |

```sql
INSERT INTO links (short_code, original_url)
VALUES ('AB12xyz', 'https://example.com');

INSERT INTO links (short_code, original_url)
VALUES ('AB12xyz', 'https://example.com/other');
```

The first succeeds. The second fails with MySQL error 1062. Map a collision on `uq_code` to 409 for a custom alias. A preliminary SELECT cannot prevent a concurrent insert. Use bound parameters in the application.

</details>

## 08 Base62

**Choose seven random Base62 characters and enforce uniqueness in MySQL.** Keep the auto-increment ID internal. At roughly 58 expected peak creates/s, this approach needs no separate ID service.

| Option | Advantage | Cost or limitation |
|---|---|---|
| Auto-increment ID | Unique with a single writer | Sequential public IDs reveal neighbors |
| Random code | No central allocator | Must detect collisions and retry |
| Hash of URL | Reproducible for the same input | Truncation collides and repeated URLs need a campaign policy |
| UUID | Easy decentralized generation | Full representation is long |
| Snowflake-style ID | Distributed, roughly time ordered | Worker coordination, clock handling and length |
| Base62 encoding | Compact text for an integer | An encoding alone does not allocate unique values |

### How many characters?

26 lowercase + 26 uppercase + 10 digits = **62 symbols**. For fixed length n, including leading zeroes, there are 62ⁿ strings.

| Length | Combinations | Fits 2.5 × 10⁹? |
|---:|---:|---|
| 4 | 14,776,336 | No |
| 5 | 916,132,832 | No |
| 6 | 56,800,235,584 | Yes |
| 7 | 3,521,614,606,208 | Yes |
| 8 | 218,340,105,584,896 | Yes |

**Six is the minimum.** Seven gives 62× more space. At 2.5 billion occupied seven-character codes, a uniform candidate has about 2.5 × 10⁹ ÷ 3.522 × 10¹² = **0.071%** probability of hitting an occupied code on that draw. This differs from the chance of any collision over the lifetime of the system.

```mermaid
flowchart TD
    A["Create request"]:::client --> B{"Custom alias?"}:::app
    B -->|Yes| C["Validate exact spelling"]:::app
    B -->|No| D["Draw 7 random symbols"]:::app
    C --> E["INSERT with unique index"]:::db
    D --> E
    E -->|Committed| F["201 · return short link"]:::client
    E -->|Duplicate| G{"Which kind?"}:::app
    G -->|Custom| H["409 · alias taken"]:::client
    G -->|Generated| I["Retry fresh code · at most 5 attempts total"]:::app
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
```

Retry only an automatic code collision in a fresh transaction. If five attempts fail, return 503 and alert. Never overwrite another mapping. Even unpredictable public links require separate authorization for private content.

### Dry run · Convert 1001 to Base62

Use `0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`. Digits 0–9 keep their value. Lowercase `a` starts at 10 and `g` is 16.

```mermaid
flowchart TD
    A["1001 ÷ 62"]:::app -->|"Quotient 16"| B["16 ÷ 62"]:::app
    A -->|"Remainder 9"| C["Right digit · 9"]:::gate
    B -->|"Quotient 0 · remainder 16"| D["Left digit · g"]:::gate
    D --> E["Read left to right · g9"]:::client
    C --> E
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
```

| Step | Calculation | Result |
|---|---|---|
| First division | 1001 = 16 × 62 + 9 | Save 9 |
| Second division | 16 = 0 × 62 + 16 | Save g |
| Reverse remainders | 9, g | **g9** |
| Decode | 16 × 62 + 9 | **1001** |

This dry run shows the sequential-ID alternative. The selected random generator never decodes an incoming public code to find a database ID.

<details>
<summary>Java 21 · Generate random codes, encode and decode</summary>

Save as `Base62.java`. The generator always produces seven characters. The numeric codec handles nonnegative signed Java long values and detects overflow.

```java
import java.security.SecureRandom;

public class Base62 {
    private static final String DIGITS =
        "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
    private static final SecureRandom RANDOM = new SecureRandom();

    public static String generate() {
        StringBuilder code = new StringBuilder();
        for (int i = 0; i < 7; i++) {
            code.append(DIGITS.charAt(RANDOM.nextInt(62)));
        }
        return code.toString();
    }

    public static String encode(long n) {
        if (n < 0) throw new IllegalArgumentException("Negative ID");
        StringBuilder result = new StringBuilder();
        do {
            result.append(DIGITS.charAt((int) (n % 62)));
            n /= 62;
        } while (n > 0);
        return result.reverse().toString();
    }

    public static long decode(String code) {
        if (code.isEmpty()) throw new IllegalArgumentException("Empty code");
        long n = 0;
        for (int i = 0; i < code.length(); i++) {
            int digit = DIGITS.indexOf(code.charAt(i));
            if (digit < 0) throw new IllegalArgumentException("Bad digit");
            n = Math.addExact(Math.multiplyExact(n, 62L), digit);
        }
        return n;
    }

    public static void main(String[] args) {
        System.out.println(encode(1001));
        System.out.println(decode("g9"));
        System.out.println(generate());
    }
}
```

```cmd
java Base62.java
```

Expected output is `g9`, then `1001`, then a different random seven-character sample on most runs. Numeric decoding discards leading zeroes. Keep random codes as exact strings.

</details>

<details>
<summary>Snowflake alternative · Why seven characters may be too short</summary>

```mermaid
flowchart TD
    A["Example 64-bit layout"]:::app --> B["1 reserved sign bit"]:::gate
    B --> C["41 timestamp bits"]:::gate
    C --> D["10 worker bits"]:::gate
    D --> E["12 sequence bits"]:::gate
    E --> F{"Fits 62⁷ values?"}:::db
    F -->|Small value| G["At most 7 characters"]:::client
    F -->|Full range| H["Up to 11 characters"]:::client
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
```

This is one possible layout. The largest positive signed value is 2⁶³ − 1 ≈ 9.22 × 10¹⁸. It exceeds 62¹⁰ ≈ 8.39 × 10¹⁷ and fits inside 62¹¹. Truncating the encoding loses uniqueness. Choose distributed IDs when several independent writers truly need them.

</details>

## 09 Six design stages

Each stage answers a new question. Stages 3, 4 and 6 are conditional. You can adopt high availability without installing every optional component.

### Stage 1 · Make one link work

```mermaid
flowchart TD
    C["Client"]:::client -->|"POST or GET"| A["Spring Boot"]:::app
    A -->|"Unique insert or lookup"| M[("MySQL")]:::db
    M -->|"Found"| R["201 or 302"]:::client
    M -->|"Missing on lookup"| F["404"]:::client
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
```

**Problem** · Make a durable mapping. **Change** · Commit one row and resolve by its index. **Remaining risk** · One app crash or one database outage stops traffic. This is the simplest teaching deployment.

### Stage 2 · Keep serving during an app restart

```mermaid
flowchart TD
    C["Client"]:::client --> L["Load balancer · health checks"]:::gate
    L --> A["Spring Boot A"]:::app
    L --> B["Spring Boot B"]:::app
    A --> D[("MySQL writer")]:::db
    B --> D
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
```

**Problem** · A deployment interrupts every request. **Change** · Add stateless targets behind an ALB or redundant NGINX. **Remaining risk** · More app instances mean more database connections. Cap the combined pool size.

### Stage 3 · Reduce repeated reads

```mermaid
flowchart TD
    C["Client"]:::client --> L["Load balancer"]:::gate
    L --> A["Spring Boot A"]:::app
    L --> B["Spring Boot B"]:::app
    A --> R[("Redis")]:::cache
    B --> R
    A -->|"Writes and misses"| D[("MySQL")]:::db
    B -->|"Writes and misses"| D
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
    classDef cache fill:#D1FAE5,stroke:#278365,color:#17243C
```

**Problem** · Popular links repeatedly hit MySQL. **Change** · Cache hot mappings. **Remaining risk** · Expiry, invalidation and Redis outages can drive reads back to MySQL.

### Stage 4 · Protect creation from abuse

```mermaid
flowchart TD
    C["Clients"]:::client --> L["Public load balancer"]:::gate
    L --> G{"Gateway replicas · quota and route"}:::gate
    G -->|Exceeded| X["429 · retry later"]:::client
    G -->|Allowed| S["Spring Boot pool · validate URL"]:::app
    S --> M[("MySQL")]:::db
    S --> R[("Redis · optional")]:::cache
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
    classDef cache fill:#D1FAE5,stroke:#278365,color:#17243C
```

**Problem** · Automated callers exhaust create capacity. **Change** · Use stricter quotas on POST, limits for invalid codes and destination abuse controls. **Trade-off** · A gateway adds another service to operate. Keep app-level authorization and validation.

### Stage 5 · Survive infrastructure failures

```mermaid
flowchart TD
    C["Client"]:::client --> L["Multi-AZ ALB · readiness checks"]:::gate
    L --> A["AZ A · app targets"]:::app
    L --> B["AZ B · app targets"]:::app
    A --> M[("MySQL primary")]:::db
    B --> M
    A --> R[("Optional Redis primary")]:::cache
    B --> R
    M -->|"Synchronous replication"| D[("Standby in another AZ")]:::db
    R -->|"Replication"| F[("Replica in another AZ")]:::cache
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
    classDef cache fill:#D1FAE5,stroke:#278365,color:#17243C
```

**Problem** · One zone can fail. **Change** · Auto-scale healthy targets, enable managed database failover and configure Redis promotion if used. **Trade-off** · Reserve spare capacity and test reconnects. A conventional RDS Multi-AZ instance standby does not serve normal read traffic.

### Stage 6 · Grow only where measurements demand it

```mermaid
flowchart TD
    A["Observe p95, load and saturation"]:::app --> Q{"Dominant constraint?"}:::gate
    Q -->|Distance| E["CDN or regional reads"]:::gate
    Q -->|Database| D{"Reads or writes?"}:::db
    Q -->|Analytics| K["Kafka and consumers"]:::app
    D -->|Reads| R["Replica or cache"]:::cache
    D -->|Writes| S["Shard by code"]:::db
    S --> I["Revisit ID allocation and ownership"]:::app
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
    classDef cache fill:#D1FAE5,stroke:#278365,color:#17243C
```

**Trade-off** · Replicas add lag, edge caches complicate revocation, sharding changes uniqueness enforcement and analytics introduces replay. Use the [growth table](#14-growth) to decide what to test.

## 10 Request flows

Read each sequence **from top to bottom**. Gateway represents the routing and policy layer. If you skip a dedicated gateway, the load balancer and application share those duties.

### 10.1 Create a short URL

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant S as Service
    participant D as MySQL
    participant R as Redis
    C->>G: POST /api/v1/shortUrl
    G->>S: Allowed request
    S->>S: Validate and choose code
    S->>D: INSERT and commit
    D-->>S: Committed
    opt Redis enabled
        S->>R: Replace cached miss or warm entry
    end
    S-->>G: 201 with short link
    G-->>C: 201 Created
```

Commit first. Otherwise a failed insert could leave a usable but nonexistent link in Redis. A failed cache fill does not undo a successful creation.

### 10.2 Redirect · cache hit

```mermaid
sequenceDiagram
    participant C as Browser
    participant G as Gateway
    participant S as Service
    participant R as Redis
    C->>G: GET /aB12xyz
    G->>S: Resolve exact code
    S->>R: GET url:aB12xyz
    R-->>S: Active destination
    S-->>G: 302 and Location
    G-->>C: 302 and Location
    Note over C: Browser follows Location
```

**Database reads** · Zero on a valid hit. Enforce expiry before returning the destination.

### 10.3 Redirect · cache miss

```mermaid
sequenceDiagram
    participant C as Browser
    participant G as Gateway
    participant S as Service
    participant R as Redis
    participant D as MySQL
    C->>G: GET /aB12xyz
    G->>S: Resolve
    S->>R: GET by code
    R-->>S: Miss
    S->>D: Indexed lookup on writer
    alt Active mapping
        D-->>S: URL and expiry
        S->>R: SET with bounded TTL
        S-->>G: 302 and Location
        G-->>C: Redirect
    else Missing or expired
        D-->>S: No active row
        S-->>G: 404
        G-->>C: Not found
    end
```

A cache miss means the cache has no answer. Only a successful authoritative lookup can confirm a missing mapping.

### 10.4 Two creators want the same alias

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    participant S as Service
    participant D as MySQL
    par Alice claims sale
        A->>S: POST alias sale
    and Bob claims sale
        B->>S: POST alias sale
    end
    S->>D: Insert Alice's mapping
    S->>D: Insert Bob's mapping
    D-->>S: Alice commits
    D-->>S: Bob gets duplicate key
    S-->>A: 201 Created
    S-->>B: 409 Conflict
```

Either transaction can win. The index ensures at most one committed owner, even when separate Spring Boot instances handle the requests.

### 10.5 Redis fails

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service
    participant R as Redis
    participant D as MySQL
    C->>S: GET short code
    S->>R: Lookup with short timeout
    R--xS: Timeout
    S->>S: Check fallback concurrency budget
    alt Slot available
        S->>D: Lookup on writer
        D-->>S: Active mapping
        S-->>C: 302
    else Database saturated
        S-->>C: 503 with Retry-After
    end
```

Open the cache circuit breaker after repeated failures. Admit only as many database lookups as the uncached benchmark supports. Probe recovery and restore traffic gradually.

### 10.6 An application instance fails

```mermaid
sequenceDiagram
    participant C as Client
    participant L as ALB
    participant A as App A
    participant B as App B
    L->>A: Readiness probe
    A--xL: No response
    L->>L: Failure threshold reached
    L->>B: Readiness probe
    B-->>L: Healthy
    C->>L: New GET request
    L->>B: Route to healthy target
    B-->>L: 302
    L-->>C: 302
    L->>A: Probe replacement
    A-->>L: Healthy after startup
```

Resume routing after the configured healthy threshold. A request already in flight can fail. Retry safe reads within a deadline. Use a durable idempotency key before retrying an ambiguous create.

## 11 Cache strategy

| Redis field | Example |
|---|---|
| Key | `url:aB12xyz` |
| Value | `https://www.google.com` |
| TTL | 24 hours = 86,400 s for an immutable mapping |

```text
SET url:aB12xyz https://www.google.com EX 86400
GET url:aB12xyz
```

```mermaid
flowchart TD
    A["Resolve exact code"]:::app --> C{"Active cache entry?"}:::cache
    C -->|Yes| R["Return redirect"]:::client
    C -->|No| M{"Writer lookup"}:::db
    M -->|Found| F["Fill Redis with bounded TTL"]:::cache
    F --> H["302"]:::client
    M -->|Missing| N["404"]:::client
    M -->|Timed out| E["503"]:::client
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
    classDef cache fill:#D1FAE5,stroke:#278365,color:#17243C
```

| Problem | Response |
|---|---|
| Cache-aside | Read Redis, consult MySQL on miss, refill after a successful lookup. |
| Expiry | Use the smaller of 24 hours and remaining link lifetime. Skip expired links. |
| Invalidation | Commit changes, then invalidate or replace the entry. Retry failed invalidations. |
| Negative caching | Initially skip it for creatable codes. A cached miss could hide a just-created alias. |
| Penetration | Reject malformed codes early and rate-limit repeated misses. |
| Stampede | Coalesce concurrent misses per code. Randomize TTL downward so entries expire at different times. |
| Hot key | A popular code can saturate one Redis shard. Consider a short local cache or edge caching for eligible links. |
| Local vs distributed | Local saves a network call but duplicates data. Redis shares mappings across instances. |
| Recovery | Restore hot codes gradually. Watch hit rate, database traffic and evictions. |

<details>
<summary>When does a 24-hour TTL become risky?</summary>

A disabled or malicious destination must stop redirecting quickly. A stale reader can refill an old mapping after invalidation. For revocable links use shorter TTLs, version-aware updates and a reliable invalidation path. Check an authoritative blocklist when immediate revocation is required.

If negative caching becomes necessary, a short TTL alone still permits stale 404s. Coordinate create and miss writes or confirm negative entries against the writer where read-after-create is mandatory.

</details>

## 12 Failures

| Failure and impact | Detect | Recover |
|---|---|---|
| App down · fewer targets | Health check and target count | Drain, route around and replace |
| Redis down · DB surge | Timeouts and falling hits | Bound fallback, then warm gradually |
| MySQL down · creates and misses fail | Connection errors and failover events | Promote standby, reconnect and return 503 until safe |
| Duplicate code · insert fails | Named unique-key violation | Retry generated code or return 409 for alias |
| Hot URL · one peer saturates | Per-key load and tail latency | Coalesce or cache locally where safe |
| DB overload · long queues | Pool waits, I/O and p99 | Limit in-flight work and shed excess demand |
| Timeout · commit outcome unknown | Trace ID and write log | Look up idempotency result before retry |
| Stampede · simultaneous misses | Sudden DB reads for one key | Single-flight lookup and expiry jitter |

**Failure drill** · Warm a popular link. Disable cache access in staging. Measure DB QPS and p95. Restore Redis and verify that read pressure decreases. Never turn dependency errors into cached 404s.

## 13 Production

**Solid paths** form the core. **Dashed paths** show optional acceleration and analytics. DNS provides the ALB address. It does not forward each HTTP request.

```mermaid
flowchart TD
    C["Browser"]:::client -->|"Resolve host"| N["DNS"]:::gate
    C -->|"HTTPS to resolved address"| L["Multi-AZ ALB"]:::gate
    L --> P["Routing and quota policy"]:::gate
    P --> A["AZ A · Spring Boot pool"]:::app
    P --> B["AZ B · Spring Boot pool"]:::app
    A --> D[("MySQL writer")]:::db
    B --> D
    D --> S[("Standby across AZs")]:::db
    A -.-> R[("Optional Redis with failover")]:::cache
    B -.-> R
    A -.-> K["Optional click events"]:::app
    B -.-> K
    K -.-> T["Analytics consumer"]:::app
    A --> M["Metrics and safe logs"]:::gate
    B --> M
    classDef client fill:#FEF3C7,stroke:#B97917,color:#17243C
    classDef gate fill:#DBEAFE,stroke:#3974B7,color:#17243C
    classDef app fill:#FCE0E8,stroke:#BA5576,color:#17243C
    classDef db fill:#EDE5FF,stroke:#835AB8,color:#17243C
    classDef cache fill:#D1FAE5,stroke:#278365,color:#17243C
```

The policy box represents controls in the app or redundant Spring Cloud Gateway instances if justified. The diagram groups hosts by zone. Use the capacity calculation to choose the number of instances in each pool.

| Required for this design | Add when justified |
|---|---|
| DNS, TLS, healthy routing and rate limits | Separate gateway for shared policies |
| Stateless app pools and durable MySQL failover | Redis, read replicas or partitioned ownership |
| Availability, latency and error monitoring | Kafka, analytics workers and CDN |

Track successful redirect rate, p95/p99, cache hit rate, pool waits, DB errors and unhealthy targets. Redact long URLs, query strings and credentials from logs. Keep analytics outside the redirect critical path. If events must never be lost, specify durable ingestion and replay semantics before promising that guarantee.

## 14 Growth

Use the **rounded interview rates** and the **40-byte five-year plan** for this comparison. Each row represents a separate sustained scale scenario.

| Scale | Peak writes / reads per second | Raw storage |
|---|---:|---:|
| Current | 50 / 5,000 | 100 GB |
| 10× | 500 / 50,000 | 1 TB |
| 100× | 5,000 / 500,000 | 10 TB |

| Pressure to investigate | Change to test | Trade-off |
|---|---|---|
| Current · indexed read p95 | One HA writer, replicated app, cache only if needed | Easy ownership, single writer ceiling |
| 10× · read load | Redis at 80% hits leaves 10K DB reads/s. Add replicas for stale-tolerant reads. | Cache misses and replication lag |
| 100× · 100K DB reads/s after 80% hits | Measure sharding by code, edge caching and regional reads | Rebalancing, invalidation and consistency |

<details>
<summary>How to preserve uniqueness while scaling</summary>

- **Shard ownership** · Route both inserts and lookups by the same normalized, case-sensitive code to one authoritative shard. A local unique index protects global uniqueness only if every writer agrees on ownership.
- **Migration** · Backfill a stable bucket, replay changes, fence the prior writer, verify the final position and switch the routing version. Never allow two active owners for the same code.
- **Multi-Region** · Route creation through the owning writer. On a replica miss, check the owner before returning 404. Decide how to behave during a partition.
- **IDs** · Independent writers may need globally unique internal IDs. Public random codes still require a unique owner. Snowflake solves a different problem.
- **CDN** · The default `no-store` response prevents caching. Introduce a separate policy for eligible immutable links and plan for revocation, missed origin analytics and edge logs.

</details>

## 15 Interview practice

<details>
<summary>1–5 · Requirements and estimation</summary>

| # | Question | Short answer |
|---|---|---|
| 1 | Why is this read-heavy? | One create generates about 100 redirects. |
| 2 | Why do 5,050 and 5,845 both appear? | One uses 10⁵ seconds per day. The other uses 86,400. |
| 3 | Why plan 500M when we expect 365M? | It adds about 37% annual volume headroom. |
| 4 | Why is 100 GB insufficient for provisioning? | The sketch omits longer URLs, metadata, indexes, replicas and spare space. |
| 5 | Does the shortener serve the sale page? | No. It sends a Location header. The browser fetches the page separately. |

</details>

<details>
<summary>6–10 · IDs and consistency</summary>

| # | Question | Short answer |
|---|---|---|
| 6 | Why choose SQL? | A unique index and atomic insert establish a clear winner for aliases. |
| 7 | Can five characters hold the plan? | No. 62⁵ is about 916 million. Six characters suffice. |
| 8 | Why choose seven? | Extra space reduces the chance of a collision on each draw. |
| 9 | Is Base62 encryption? | No. Sequential encoded values are reversible and predictable. |
| 10 | Why avoid a pre-check as the only guard? | Two callers may both see the alias available before either commits. |

</details>

<details>
<summary>11–15 · Caching and availability</summary>

| # | Question | Short answer |
|---|---|---|
| 11 | How do you keep new links immediately readable? | Commit before success, skip stale negative caches and read the writer on miss. |
| 12 | Why choose 302? | Temporary GET redirects support flexible response policy. Use explicit cache headers. |
| 13 | How can Redis worsen an outage? | Cache loss can multiply DB reads fivefold. Bound fallback work. |
| 14 | Why multiple application servers? | They allow replacement, rolling releases and failure recovery while serving traffic. |
| 15 | Is a standby a read replica? | A conventional RDS Multi-AZ instance standby is for failover. Use a readable replica for offload. |

</details>

<details>
<summary>16–20 · Scaling and trade-offs</summary>

| # | Question | Short answer |
|---|---|---|
| 16 | Does adding Redis shards solve one hot key? | A single key still maps to one owner. Consider local or edge caching. |
| 17 | When does Kafka help? | When analytics needs durable replay, buffering or multiple consumers. |
| 18 | How do you choose a shard key? | The short code is available for both creation and lookup. Keep ownership deterministic. |
| 19 | How do you handle a timeout after commit? | Persist an idempotency key and the result together, then replay that result. |
| 20 | How do you validate 99.99%? | Measure valid redirect success over a defined window and rehearse application, cache and database failures. |

</details>

## Sources

| Topic | Official reference |
|---|---|
| Redirect methods and caching | [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [HTTP caching](https://www.rfc-editor.org/rfc/rfc9111.html) |
| Unique keys and case sensitivity | [MySQL indexes](https://dev.mysql.com/doc/refman/8.4/en/create-index.html) · [MySQL string types](https://dev.mysql.com/doc/refman/8.4/en/string-type-syntax.html) |
| Code generation | [Java 21 SecureRandom](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/security/SecureRandom.html) |
| Caching | [Redis SET and expiry options](https://redis.io/docs/latest/commands/set/) |
| Routing and health | [Spring Cloud Gateway rate limiting](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux/gatewayfilter-factories/requestratelimiter-factory.html) · [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html) |
| Failover | [RDS Multi-AZ instance deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html) |

**Verification** · The Base62 code and sample MySQL statements were tested locally. The API contract, performance inputs, availability objective and infrastructure are design examples. No live service or cloud benchmark is implied.
