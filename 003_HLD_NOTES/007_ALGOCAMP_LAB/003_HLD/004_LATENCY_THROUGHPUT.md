# Latency and throughput · A Spring Boot and k6 lab

[01 Two measures](#01-two-measures) · [02 Percentiles](#02-percentiles) · [03 Capacity](#03-capacity) · [04 Spring Boot](#04-spring-boot) · [05 Load](#05-load-test) · [06 Stress](#06-stress-test) · [07 Spike](#07-spike-test) · [08 Improve performance](#08-improve-performance) · [09 Revision](#09-revision)

> **The puzzle** · If four people are checking prices and another twelve join, will the server finish four times as many requests? Predict the result, then measure it.

## 01 Two measures

Think of a supermarket checkout. A shopper watches the clock. The manager counts receipts.

| Measure | Question | Example |
|---|---|---|
| **Latency** | How long did one shopper wait from joining the line to getting a receipt? | 30 seconds |
| **Throughput** | How many shoppers finished per minute? | 40 receipts/min |
| **Concurrency** | How many shoppers are waiting or being served right now? | 20 shoppers |

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Spring Boot
    participant D as Database
    C->>S: Send request · 5 ms
    S->>S: Wait for worker · 30 ms
    S->>D: Query
    D-->>S: Result · 50 ms round trip
    S->>S: Build response · 10 ms
    S-->>C: Receive response · 5 ms
    Note over C,D: Total elapsed time = 100 ms
```

**Latency** = response completion time − request start time. Here the client experiences **100 ms**, even though the query takes only 50 ms.

**Throughput** = completed requests ÷ elapsed seconds. If 1,000 calls finish in 10 seconds, throughput is **100 requests per second (RPS)**.

| What happened in 10 seconds? | Rate |
|---|---:|
| Clients sent 1,200 requests | 120 incoming RPS |
| 1,000 finished, including errors | 100 completed RPS |
| 950 returned the correct answer | **95 successful RPS** |
| 200 still in flight at the end, starting from empty | Backlog grew by 20 requests/s |

**Watch both.** Fast error responses can raise completed RPS while fewer customers get useful results.

## 02 Percentiles

Sort 100 response times from fastest to slowest. For this hand calculation, use the nearest rank.

| Sorted positions | Requests | Duration | Landmark |
|---|---:|---:|---|
| 1–90 | 90 | 50 ms | p50 = 50 ms |
| 91–95 | 5 | 100 ms | p95 = 100 ms |
| 96–99 | 4 | 500 ms | p99 = 500 ms |
| 100 | 1 | 2,000 ms | max = 2 seconds |

**Average = 90 ms.** Averages hide the five users who waited at least half a second. k6 interpolates percentile values, so small samples can differ from nearest rank.

| Question | Read |
|---|---|
| What does a typical user experience? | `med` or p50 |
| Are roughly 95% of responses fast enough? | p95 against your target |
| How slow is the tail? | p99 and max, with sample count |

## 03 Capacity

### Ten requests per second with five seconds of latency

| Situation | Calculation | Result |
|---|---|---|
| One batch of 10 finishes in 5 s | 10 ÷ 5 | **2 RPS** for that batch |
| 10 new requests start every second, each takes 5 s, enough workers | 10 × 5 | **50 concurrent requests** in steady state |
| The pipeline is full and keeps up | 10 finish each second | **10 RPS** after warm-up |

**Little’s law** · In a stable system, average in-flight work ≈ average throughput × average time in seconds. Use the same system boundary and **mean** latency.

### Predict the bottleneck

Our endpoint holds a worker for 50 ms to imitate a blocking database call. Four workers can ideally finish **4 ÷ 0.050 = 80 RPS** before overhead.

```mermaid
flowchart TD
    A["8 simultaneous requests"] --> B["4 get workers"]
    A --> Q["4 wait in queue"]
    B --> C["First 4 finish near 50 ms"]
    C --> D["Workers become free"]
    Q --> D
    D --> E["Next 4 finish near 100 ms"]
    style Q fill:#ffe4a3,color:#543100
    style E fill:#bcebd7,color:#103e30
```

| Active users | Ideal RPS ceiling | Approximate response time under continuous load |
|---:|---:|---:|
| 2 | 40 | 50 ms |
| 4 | 80 | 50 ms |
| 8 | 80 | 100 ms |
| 16 | 80 | 200 ms |
| 24 | 80 | 300 ms |

## 04 Spring Boot

Use **JDK 21, Maven 3.9 and [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/)**. All commands below use Windows CMD. The lab runs on loopback and needs no database.

```cmd
java -version
mvn -version
k6 version
mkdir performance-lab
cd performance-lab
mkdir src\main\java\demo
mkdir src\main\resources
```

Create these files inside `performance-lab`. Save each k6 script beside `pom.xml` when you reach its lab.

### 1 · pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.3</version>
        <relativePath/>
    </parent>
    <groupId>demo</groupId>
    <artifactId>performance-lab</artifactId>
    <version>1.0</version>
    <properties><java.version>21</java.version></properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
    <build><plugins><plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
    </plugin></plugins></build>
</project>
```

### 2 · src/main/resources/application.properties

```properties
server.address=127.0.0.1
server.port=8080
server.tomcat.threads.min-spare=2
server.tomcat.threads.max=4
```

### 3 · src/main/java/demo/Lab.java

```java
package demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class Lab {
    public static void main(String[] args) {
        SpringApplication.run(Lab.class, args);
    }

    @GetMapping("/price")
    public String price() throws InterruptedException {
        Thread.sleep(50);
        return "199";
    }
}
```

`Thread.sleep(50)` holds a worker without burning CPU. It makes the queue visible. A real database has its own capacity limit.

**Window 1** · Start the API and leave it running.

```cmd
mvn spring-boot:run
```

**Window 2** · From the same folder, warm up the endpoint. Confirm the price before generating load.

```cmd
curl.exe -i http://127.0.0.1:8080/price
```

```http
HTTP/1.1 200
Content-Type: text/plain;charset=UTF-8
Content-Length: 3

199
```

### Choose a lab

Keep Spring Boot running with four workers in Window 1. Run each lab independently in Window 2 from the project folder. Each script is complete. Start with load if this is your first run.

| Test | Virtual users per 8-second phase | What to look for |
|---|---|---|
| **Load** | 2 | Can normal traffic meet the goal? |
| **Stress** | 2 → 4 → 8 → 16 | Where does RPS flatten while latency climbs? |
| **Spike** | 2 → 24 → 2 | How far does p95 jump? Does it recover? |

Each virtual user (VU) sends one GET, waits for the response and immediately repeats. **2 VUs ≠ 2 RPS.** This closed model slows its request rate when responses slow down. Use a [constant arrival rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/) to test a specific incoming RPS instead.

**Lab targets per phase** · p95 below 150 ms, HTTP failure rate below 1%, and every response must return status 200 with body `199`. These are teaching targets.

Each phase allows two extra seconds for requests already in progress to finish. A missed threshold gives k6 a nonzero exit code. Check which threshold failed before deciding whether the run exposed a slow response or a broken endpoint.

## 05 Load test

**Establish a baseline** · Can two users repeatedly fetch the correct price within 150 ms at p95?

### Step 1 · Predict the traffic

| Time | Phase | Virtual users |
|---|---|---:|
| 0–8 s | normal | 2 |

### Step 2 · Create `load.js`

```javascript
import http from 'k6/http';
import { check } from 'k6';

const scenarios = {
    normal: { executor: 'constant-vus', vus: 2, startTime: '0s', duration: '8s', gracefulStop: '2s' }
};

const thresholds = {
    'http_req_duration{scenario:normal}': ['p(95)<150'],
    'http_req_failed{scenario:normal}': ['rate<0.01'],
    'checks{scenario:normal}': ['rate==1']
};

export const options = {
    scenarios,
    thresholds,
    summaryTrendStats: ['avg', 'med', 'p(95)', 'p(99)', 'max']
};

export default function () {
    const res = http.get('http://127.0.0.1:8080/price', { timeout: '2s' });
    check(res, {
        'correct price': r => r.status === 200 && r.body === '199'
    });
}
```

### Step 3 · Run for 8 seconds plus any drain time

```cmd
k6 run load.js
```

### Step 4 · Read the baseline

Compare your p95 with 150 ms. Record your successful RPS for comparison with the stress test.

Selected lines from the local run, with spacing shortened.

```text
checks_succeeded  100.00%   299 out of 299
http_req_duration avg=53.27ms med=52.66ms p(95)=56.53ms p(99)=61.51ms max=84.88ms
http_req_failed   0.00%     0 out of 299
http_reqs         299       37.333525/s
```

| Read in order | Interpretation |
|---|---|
| 1 · `checks_succeeded` | All 299 responses contained the correct price. |
| 2 · `http_req_failed` | No failed HTTP calls. |
| 3 · `http_req_duration` | p95 of 56.53 ms passed the 150 ms target. |
| 4 · `http_reqs` | 37.33 completed requests/s. All were successful. |
| 5 · Sanity check | 37.33 × 0.05327 ≈ 1.99 requests in flight, matching 2 VUs. |

### Step 5 · Decide whether to proceed

**Pass.** The baseline met all three targets. If your baseline fails, check the cURL response and server load before increasing traffic.

**Measurement boundary** · k6 HTTP duration includes sending, waiting for the first byte and receiving. Initial DNS, TCP and TLS setup are outside this metric. Inspect `http_req_blocked`, `http_req_connecting` and `http_req_tls_handshaking` when connection setup matters.

## 06 Stress test

**Find the capacity limit** · At what point do more users mainly add waiting time?

### Step 1 · Predict the traffic

| Time | Phase | Virtual users |
|---|---|---:|
| 0–8 s | light | 2 |
| 8–16 s | full | 4 |
| 16–24 s | busy | 8 |
| 24–32 s | heavy | 16 |

### Step 2 · Create `stress.js`

```javascript
import http from 'k6/http';
import { check } from 'k6';

function phase(vus, startTime) {
    return { executor: 'constant-vus', vus, startTime, duration: '8s', gracefulStop: '2s' };
}

const scenarios = {
    light: phase(2, '0s'),
    full: phase(4, '8s'),
    busy: phase(8, '16s'),
    heavy: phase(16, '24s')
};

const thresholds = {};
for (const name in scenarios) {
    const tag = '{scenario:' + name + '}';
    thresholds['http_req_duration' + tag] = ['p(95)<150'];
    thresholds['http_req_failed' + tag] = ['rate<0.01'];
    thresholds['checks' + tag] = ['rate==1'];
}

export const options = {
    scenarios,
    thresholds,
    summaryTrendStats: ['avg', 'med', 'p(95)', 'p(99)', 'max']
};

export default function () {
    const res = http.get('http://127.0.0.1:8080/price', { timeout: '2s' });
    check(res, {
        'correct price': r => r.status === 200 && r.body === '199'
    });
}
```

### Step 3 · Run for 32 seconds plus any drain time

```cmd
k6 run stress.js
```

### Step 4 · Compare each phase

Look for the first phase where throughput barely grows and the first phase that misses the target. They may differ.

Read the rows tagged `scenario:light`, `scenario:full`, `scenario:busy` and `scenario:heavy`. All 2,179 price checks passed.

| Phase | VUs | Correct responses | RPS ≈ | p50 ms | p95 ms | p99 ms | p95 target |
|---|---:|---:|---:|---:|---:|---:|---|
| light | 2 | 304 | 37.9 | 52.0 | 54.2 | 63.5 | Pass |
| full | 4 | 612 | 76.0 | 51.5 | 55.7 | 61.1 | Pass |
| busy | 8 | 627 | 77.6 | 102.0 | 115.1 | 150.5 | Pass |
| heavy | 16 | 636 | 77.7 | 203.5 | 224.0 | 254.6 | Fail |

```mermaid
xychart-beta
    title "Throughput flattens near 78 RPS"
    x-axis "Virtual users" [2, 4, 8, 16]
    y-axis "Completed RPS" 0 --> 90
    bar [37.9, 76, 77.6, 77.7]
```

```mermaid
xychart-beta
    title "p95 crosses the 150 ms target"
    x-axis "Virtual users" [2, 4, 8, 16]
    y-axis "Milliseconds" 0 --> 250
    bar [54.2, 55.7, 115.1, 224]
    line [150, 150, 150, 150]
```

### Step 5 · Identify the bottleneck

**Interpretation** · From 4 to 16 VUs, throughput grew about **2%** and p95 grew **4×**. Four busy workers explain the plateau. Eight VUs was the highest tested level that met the target. Try 10, 12 and 14 VUs to narrow the boundary.

**How to reproduce the phase RPS** · The terminal’s `http_reqs` rate covers the entire run. The stress run averaged 67.69 RPS. To separate phases, export samples.

```cmd
k6 run --out json=stress.json stress.js
```

Filter `Point` entries for `http_req_duration` and group by `data.tags.scenario`. The sample time is the end of the request. Subtract its duration in milliseconds to estimate its start. Divide the number of samples by the time from the earliest start to the last completion in the group.

**Heavy phase** · 636 ÷ 8.188 s ≈ **77.7 RPS**. Using exactly 8 seconds overstates throughput because some requests finish during the grace period.

## 07 Spike test

**Check recovery after a burst** · Can the API return to normal once a sudden rush ends?

### Step 1 · Predict the traffic

| Time | Phase | Virtual users |
|---|---|---:|
| 0–8 s | before | 2 |
| 8–16 s | burst | 24 |
| 16–24 s | recovery | 2 |

### Step 2 · Create `spike.js`

```javascript
import http from 'k6/http';
import { check } from 'k6';

function phase(vus, startTime) {
    return { executor: 'constant-vus', vus, startTime, duration: '8s', gracefulStop: '2s' };
}

const scenarios = {
    before: phase(2, '0s'),
    burst: phase(24, '8s'),
    recovery: phase(2, '16s')
};

const thresholds = {};
for (const name in scenarios) {
    const tag = '{scenario:' + name + '}';
    thresholds['http_req_duration' + tag] = ['p(95)<150'];
    thresholds['http_req_failed' + tag] = ['rate<0.01'];
    thresholds['checks' + tag] = ['rate==1'];
}

export const options = {
    scenarios,
    thresholds,
    summaryTrendStats: ['avg', 'med', 'p(95)', 'p(99)', 'max']
};

export default function () {
    const res = http.get('http://127.0.0.1:8080/price', { timeout: '2s' });
    check(res, {
        'correct price': r => r.status === 200 && r.body === '199'
    });
}
```

### Step 3 · Run for 24 seconds plus any drain time

```cmd
k6 run spike.js
```

### Step 4 · Compare before, burst and recovery

Compare recovery with the starting phase at the same two VUs. Check p95, maximum latency and successful RPS.

All 1,254 price checks passed. The burst phase alone missed the p95 target.

| Phase | VUs | Correct responses | RPS ≈ | p95 | Maximum |
|---|---:|---:|---:|---:|---:|
| Before | 2 | 310 | 38.7 | 53.0 ms | 56.4 ms |
| Burst | 24 | 646 | 78.1 | **324.9 ms** | 353.5 ms |
| Recovery | 2 | 298 | 37.2 | 53.5 ms | **317.0 ms** |

```mermaid
xychart-beta
    title "Spike test · p95 by phase"
    x-axis [Before, Burst, Recovery]
    y-axis "Milliseconds" 0 --> 350
    bar [53, 324.9, 53.5]
    line [150, 150, 150]
```

### Step 5 · Check for lingering delays

**Did it recover?** Typical performance returned close to baseline during the recovery phase. At least one request still waited 317 ms. A phase summary alone cannot tell you the exact recovery time.

To inspect individual requests, run `k6 run --out json=spike.json spike.js`. Use the same phase RPS calculation as in the [stress test](#06-stress-test). Group by `before`, `burst` and `recovery`.

## 08 Improve performance

### Change one thing and repeat

Stop the app with Ctrl+C. In `application.properties`, change only `server.tomcat.threads.max=4` to `server.tomcat.threads.max=8`. Restart, repeat the cURL warm-up, then run `k6 run stress.js` again.


| Same demand | 4 workers · RPS | 8 workers · RPS | 4 workers · p95 | 8 workers · p95 |
|---|---:|---:|---:|---:|
| 2 VUs | 37.9 | 37.7 | 54.2 ms | 54.3 ms |
| 4 VUs | 76.0 | 76.5 | 55.7 ms | 53.6 ms |
| 8 VUs | 77.6 | 152.5 | 115.1 ms | 54.4 ms |
| **16 VUs** | **77.7** | **156.1** | **224.0 ms** | **117.8 ms** |

At 16 VUs, throughput doubled and p95 fell by **47%**. At 2 VUs, extra workers sat idle. This change helped because workers were waiting on simulated I/O. If a database only handles four simultaneous queries, more app threads may just move the queue.

### Find the slow part before tuning

```mermaid
flowchart TD
    A["p95 is high"] --> B{"Slow at low load?"}
    B -->|Yes| C["Trace a single request"]
    B -->|No| D{"RPS stops rising?"}
    D -->|Yes| E["Inspect CPU, pools and queue time"]
    D -->|No| F["Check slow dependencies and outliers"]
    C --> G["Change one bottleneck"]
    E --> G
    F --> G
    G --> H["Repeat the same test and compare"]
```

| Signal | Reduce latency | Increase sustainable throughput | Watch for |
|---|---|---|---|
| Long network calls | Place services closer, reuse connections | Compress large responses or cache at the edge | CPU cost and stale data |
| Slow database reads | Index the measured query, remove N+1 calls | Cache hot reads or add suitable read replicas | Replica lag |
| Slow writes | Shorten transactions and lock duration | Batch compatible writes | Batch waiting time |
| CPU near saturation | Remove expensive work from the hot path | Add cores or load-balanced replicas | Shared database limits |
| Workers busy, CPU low | Find blocking calls and pool waits | Increase bounded concurrency if downstream has room | More memory and connections |
| Sudden bursts | Set timeouts and bound queues | Reserve spare capacity and spread traffic | Rejections and retry storms |

**Second experiment** · Restore four workers. Change `Thread.sleep(50)` to `Thread.sleep(25)`, restart and repeat. Predict **4 ÷ 0.025 = 160 RPS** before overhead. Compare low-load latency with the eight-worker run. This is a prediction for you to test.

## 09 Revision

| Interview question | Short answer |
|---|---|
| Can latency rise while throughput stays flat? | Yes. Requests wait behind busy workers. |
| Does 100% HTTP success guarantee healthy performance? | No. The burst returned the right price every time and missed the p95 goal. |
| Why check both p95 and p99? | A small group can wait much longer than the majority. |
| Does adding servers always help? | Only if the bottleneck can be shared or scaled. |
| How do I confirm an improvement? | Keep the traffic profile fixed. Compare correct RPS, p95, p99, errors and resource usage across repeated runs. |

**Lab scope** · Java 21, Spring Boot 3.4.3 and k6 1.6.1 on one machine. The tables retain the original local measurements. The three standalone scripts were checked with `k6 inspect` against those runs for matching scenarios, thresholds and summary statistics. All 7,139 price checks passed across four runs. The Java source was compiled directly using local dependencies. The Maven command is provided for reproduction. These short runs illustrate queueing. Before sizing a deployment, use realistic traffic, a longer warm-up, repeated steady phases and an independent load generator.

**k6 references** · [Built-in metrics](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/) · [Constant VUs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-vus/) · [Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/) · [JSON samples](https://grafana.com/docs/k6/latest/results-output/real-time/json/)

