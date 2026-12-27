# System design fundamentals

**A digital wallet, from four user actions to a fault-tolerant design**

## Table of contents

| Design the system | Keep it running |
|---|---|
| [01 Requirements](#01-requirements) | [05 Scaling up and out](#05-scaling-up-and-out) |
| [02 Wallet architecture](#02-wallet-architecture) | [06 Load balancing](#06-load-balancing) |
| [03 Availability](#03-availability) | [07 Fault tolerance and reliability](#07-fault-tolerance-and-reliability) |
| [04 Maintainability](#04-maintainability) | [08 NGINX lab on EC2](#08-nginx-lab-on-ec2) |

[Interview revision](#interview-revision) · [References](#references)

## 01 Requirements

```mermaid
flowchart TD
    W[Digital wallet] --> F[Functional requirements]
    W --> N[Non-functional requirements]
    F --> A[What can a user do?]
    A --> B[Load money · Check balance]
    A --> C[View history · Pay another user]
    N --> D[How well must it work?]
    D --> E[Availability · Reliability]
    D --> G[Scalability · Maintainability]
    style F fill:#dbeafe,stroke:#2563eb,color:#172554
    style N fill:#dcfce7,stroke:#16a34a,color:#14532d
```

### Functional requirements

| User story | Example endpoint | Expected result |
|---|---|---|
| Load money from a debit or credit card | `POST /wallet/top-ups` | Credit the wallet once after payment confirmation |
| Check current balance | `GET /wallet/balance` | Show the current available amount |
| View transaction history | `GET /wallet/transactions?limit=20` | Return recent entries, newest first |
| Pay another user | `POST /transfers` | Debit one wallet and credit the other together |

### Non-functional requirements

Turn a general requirement into something you can test. The targets below are examples for practice.

| Quality | Ask | Example acceptance criterion |
|---|---|---|
| Availability | Can customers use it? | 99.9% of eligible balance requests succeed over 30 days |
| Latency | How long do customers wait? | 95% of balance reads complete within 200 ms |
| Scalability | What happens when traffic grows? | Sustain 2,000 requests per second within the latency target |
| Correctness | Can a retry move money twice? | A repeated transfer with the same key and payload produces one transfer |
| Maintainability | Can we replace a card provider? | Change the provider adapter without modifying transfer rules |
| Fault tolerance | What if one instance stops? | Continue serving peak traffic after losing one application instance |

## 02 Wallet architecture

### Start with one service

```mermaid
flowchart TD
    U[Mobile or web client] --> API[Wallet API]
    API --> Q[Balance and history]
    API --> T[Transfer]
    API --> P[Card top-up]
    Q --> DB[(Wallets and ledger)]
    T --> DB
    P --> DB
    P <-->|Payment result| G[Card provider]
    style DB fill:#fef3c7,stroke:#d97706,color:#78350f
```

**Design question** · If the card provider is down, which features should still work? Balance, history and internal transfers can continue if they do not call the card provider.

### Follow one transfer

Anu sends Ravi 30 units. Assume both wallets use the same currency and there is no fee.

| Wallet | Before | Change | After |
|---|---:|---:|---:|
| Anu | 100 | −30 | 70 |
| Ravi | 40 | +30 | 70 |
| **Total** | **140** | **0** | **140** |

```mermaid
sequenceDiagram
    participant A as Anu
    participant W as Wallet API
    participant D as SQL database
    A->>W: Transfer 30 with request key K1
    W->>D: Begin transaction and claim K1
    W->>D: Lock both wallets in ID order
    W->>D: Validate funds and record both entries
    W->>D: Save transfer T7 and commit
    D-->>W: Committed
    W--xA: Response lost
    A->>W: Retry with K1
    W->>D: Look up completed request K1
    D-->>W: Existing transfer T7
    W-->>A: Return T7
```

**Two different guarantees**

- **Atomicity** keeps both balance changes in the same database transaction. A failure before commit rolls back both.
- **Idempotency** prevents the retry from creating a second transfer. Store a unique key per sender and the original request details. Reject a reused key with a different payload.

## 03 Availability

Availability measures how often customers can use a feature during a defined period.

### Two ways to measure it

| Time-based | Request-based |
|---|---|
| How long was the feature usable? | How many eligible requests succeeded? |
| Uptime ÷ total time × 100 | Good requests ÷ eligible requests × 100 |
| 43,170 good minutes out of 43,200 | 999,500 good requests out of 1,000,000 |
| **99.9306%** approximately | **99.95%** |

A minute of downtime at peak traffic can affect more customers than a minute at midnight. Always name the metric and window.

### How much downtime do the nines allow?

**Time budget = window duration × (1 − availability as a decimal)**

| Target | 365 days | 30 days | 7 days | 1 day |
|---:|---:|---:|---:|---:|
| 99% | 3.65 days | 7 h 12 min | 1 h 40 min 48 s | 14 min 24 s |
| 99.9% | 8 h 45 min 36 s | 43 min 12 s | 10 min 4.8 s | 1 min 26.4 s |
| 99.99% | 52 min 33.6 s | 4 min 19.2 s | 1 min 0.48 s | 8.64 s |
| 99.999% | 5 min 15.36 s | 25.92 s | 6.048 s | 864 ms |
| 99.9999% | 31.536 s | 2.592 s | 604.8 ms | 86.4 ms |

Each extra nine leaves **one tenth** of the previous downtime budget. These are separate time windows. A monthly target does not impose a separate daily cap.

### Worked example · one 30-minute outage

```mermaid
pie showData
    title 99.9% time budget over 30 days in minutes
    "Used by the outage" : 30
    "Remaining" : 13.2
```

| Step | Calculation | Result |
|---|---|---:|
| Month length | 30 × 24 × 60 | 43,200 min |
| Allowed downtime | 43,200 × 0.001 | 43.2 min |
| Remaining after outage | 43.2 − 30 | **13 min 12 s** |

For a **request-based** 99.9% target over 1,000,000 eligible requests, the budget is **1,000 unsuccessful requests**. You cannot convert that directly into minutes without knowing traffic over time.

| Term | Wallet example |
|---|---|
| SLI · service level indicator | Measured balance success rate is 99.95% |
| SLO · service level objective | Target is at least 99.9% over 30 days |
| SLA · service level agreement | Customer agreement specifies commitments and consequences for a breach |
| Error budget | Allowed share of unsuccessful requests, here 0.1% |

### Active-active and active-passive

```mermaid
flowchart TD
    subgraph AA[Active-active]
        R[Traffic router] -->|50%| A[Zone A serving]
        R -->|50%| B[Zone B serving]
    end
    subgraph AP[Active-passive]
        L[Traffic router] -->|100%| C[Zone A serving]
        L -.->|After failover| D[Zone B standby]
    end
    style A fill:#dcfce7,stroke:#15803d,color:#14532d
    style B fill:#dcfce7,stroke:#15803d,color:#14532d
    style C fill:#dcfce7,stroke:#15803d,color:#14532d
    style D fill:#fef3c7,stroke:#b45309,color:#78350f
```

| Question | Active-active | Active-passive |
|---|---|---|
| Who serves normally? | Both zones | One zone |
| On failure | Reroute to healthy capacity | Promote standby and redirect traffic |
| Main check | Can the survivor carry all traffic? | How long does promotion take? |

**Wallet detail** · Both API zones can be active while the database has a single writer. These are separate architecture decisions.

## 04 Maintainability

A maintainable system lets a team change, diagnose and release a feature with limited disruption.

```mermaid
flowchart TD
    C[WalletController] --> S[WalletService]
    S --> T[Transfer rules]
    S --> P[PaymentProvider interface]
    S --> R[LedgerRepository]
    P --> A[Provider A adapter]
    P --> B[Provider B adapter]
    R --> D[(SQL database)]
    style B fill:#dcfce7,stroke:#15803d,color:#14532d
```

**Change request** · Add a second card provider. Implement the green adapter, run its contract tests and switch routing gradually. The transfer rules stay unchanged.

| Area | Practical choice | What it helps answer |
|---|---|---|
| Code structure | Separate controller, service and repository | Where does this rule belong? |
| Modularity | Provider interface and adapters | Which modules change together? |
| Metrics | Request rate, errors, p95 latency, queue depth | Is the service getting worse? |
| Logs | Transfer ID, outcome and error code | Which operation failed? |
| Traces | API → service → SQL or provider | Where did the time go? |
| Releases | Automated tests and rollback plan | Can we undo a bad change? |

## 05 Scaling up and out

Scalability is the ability to handle a growing workload while meeting agreed performance targets.

### One larger machine or more machines?

```mermaid
flowchart TD
    T[Traffic grows] --> V[Vertical scaling · scale up]
    T --> H[Horizontal scaling · scale out]
    V --> A[One server · 2 CPU cores and 4 GB]
    A --> B[One larger server · 8 cores and 16 GB]
    H --> L[Load balancer]
    L --> X[API 1]
    L --> Y[API 2]
    L --> Z[API 3]
    style V fill:#fce7f3,stroke:#be185d,color:#831843
    style H fill:#dbeafe,stroke:#2563eb,color:#172554
```

| Dimension | Vertical | Horizontal |
|---|---|---|
| Add | CPU, memory or faster storage | More instances |
| Good first candidate | Memory-constrained database | Stateless Spring Boot API |
| Constraint | Machine size and possible resize downtime | Routing, coordination and shared data |
| Survives one server loss? | A larger single server still fails | Only with healthy routing and enough spare capacity |

**Autoscaling** is a policy for changing capacity automatically. A common horizontal policy uses CPU, request rate or queue depth.

```mermaid
flowchart LR
    M[Measure load] --> P[Compare with target]
    P --> A[Add or remove instances]
    A --> H[Wait for readiness]
    H --> M
```

### Capacity estimate · the missing spare server

Suppose load testing shows that one API instance can sustain **500 requests per second** while meeting the latency target. Peak demand is **2,000 requests per second**.

| Design | Healthy capacity | Capacity after one failure | Meets peak after failure? |
|---|---:|---:|---|
| 4 instances | 2,000 | 1,500 | No |
| 5 instances | 2,500 | 2,000 | Just enough |
| 6 instances | 3,000 | 2,500 | Yes, with headroom |

**Minimum for one instance failure** · Round up 2,000 ÷ 500, then add one spare. That gives **5 instances**.

**What if a whole zone fails?** Six instances split 3 + 3 leave only 1,500 requests per second. With the same assumptions, a two-zone design needs **4 + 4** to survive either zone disappearing at peak.

### Load testing

| Test | Traffic pattern | Check |
|---|---|---|
| Load | Hold 2,000 requests/s | p95 latency and errors stay within targets |
| Stress | Increase traffic until a limit appears | Which resource saturates first? |
| Spike | Jump from 200 to 2,000 requests/s | Can capacity arrive quickly enough? |
| Soak | Keep load steady for hours | Look for memory growth and exhausted pools |
| Failover | Stop one instance during peak load | Verify remaining capacity and error rate |

Capacity estimates assume the database and downstream services keep up. If the database saturates at 1,200 requests per second, adding more application instances alone cannot reach 2,000.

## 06 Load balancing

A load balancer distributes requests across eligible backends. A **single point of failure**, or **SPOF**, is a component whose failure can stop the whole path.

### Find the hidden SPOF

```mermaid
flowchart TD
    C[Customers] --> L[One NGINX host]
    L --> A[Wallet API 1]
    L --> B[Wallet API 2]
    L --> D[Wallet API 3]
    A --> DB[(One database)]
    B --> DB
    D --> DB
    style L fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    style DB fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
```

**Both red components can stop the service.** Three healthy application servers cannot rescue a failed entry point or an unavailable database.

### Improve the design

```mermaid
flowchart TD
    C[Customers] --> LB[Redundant load balancing across zones]
    LB --> A[API pool · Zone A]
    LB --> B[API pool · Zone B]
    A --> W[Database writer endpoint]
    B --> W
    W --> P[(Primary · Zone A)]
    P -->|Replicate| S[(Standby · Zone B)]
    W -.->|After promotion| S
    style LB fill:#dcfce7,stroke:#15803d,color:#14532d
    style S fill:#fef3c7,stroke:#b45309,color:#78350f
```

The writer endpoint is a logical address that must follow failover. Test promotion, reconnects and spare capacity. A diagram alone cannot establish your availability target.

| Algorithm | Example | Useful when |
|---|---|---|
| Round robin | A → B → C → A | Requests have roughly equal cost |
| Weighted round robin | A receives roughly twice B's traffic | A can handle twice the work |
| Least connections | Choose the backend with fewer active connections | Request durations vary |
| IP hash | Route by client IP | Some affinity is needed. Shared IPs can skew load. |

## 07 Fault tolerance and reliability

| Quality | The question | Example |
|---|---|---|
| Availability | Can I use the service now? | The balance endpoint responds successfully. |
| Reliability | Can I depend on correct behaviour over time? | Every accepted transfer is recorded once. |
| Fault tolerance | What continues working during a failure? | A healthy zone keeps serving requests after another fails. |
| Recoverability | How do we restore service and data? | Restore a backup and replay logs after corruption. |

### Why a replica is different from a backup

```mermaid
flowchart TD
    P[(Primary database)] -->|Live changes| R[(Replica)]
    P -->|Point-in-time copy| B[(Independent backup)]
    X[Accidental deletion] --> P
    R --> D[Deletion may replicate]
    B --> S[Restore earlier data and verify]
    style D fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    style S fill:#dcfce7,stroke:#15803d,color:#14532d
```

| Failure | First response | Verify |
|---|---|---|
| API instance crashes | Route away and replace it | Remaining instances sustain peak traffic |
| Database writer stops | Promote a suitable standby and reconnect | Only one writer is active |
| Data is accidentally deleted | Restore a known good point and reconcile changes | Ledger totals and transaction history agree |
| Card provider times out | Record a pending outcome and reconcile before retrying | No duplicate charge |
| Monitoring fails with the app | Check from a separate failure domain | Alerts reach the on-call team |

### RPO and RTO on one timeline

| 09:55 | 10:00 | 10:02 | 10:10 |
|---|---|---|---|
| Last recoverable data | Failure | Alert received | Service restored |

| Objective | How to read it | Example result |
|---|---|---|
| RPO · Recovery Point Objective | Maximum acceptable data loss measured in time | 09:55 to 10:00 leaves a **5-minute potential loss** |
| RTO · Recovery Time Objective | Target time to restore service after failure | 10:00 to 10:10 is **10 minutes of recovery** |

These elapsed times are observed results. Compare them with agreed objectives. A wallet that must preserve every acknowledged transfer needs a stronger design than a five-minute restore gap.

### Case study · Amazon S3, February 2017

```mermaid
flowchart TD
    A[Maintenance operation] --> B[Too much capacity removed]
    B --> C[Key subsystems required restart]
    C --> D[Dependent services disrupted]
    D --> E[Recovery in stages]
```

**Design lesson** · Limit how much capacity one operation can remove. Enforce a minimum healthy capacity and rehearse recovery at realistic scale. [AWS incident summary](https://aws.amazon.com/message/41926/)

## 08 NGINX lab on EC2

**Goal** · Watch four requests alternate between two backends. Then remove one backend from routing and predict the result.

```mermaid
flowchart TD
    subgraph VM[One EC2 instance]
        C[Local curl] --> N[NGINX on port 9080]
        N --> A[Wallet A on port 9101]
        N --> B[Wallet B on port 9102]
    end
```

All three listeners run in one NGINX process group on the same host. This demonstrates routing. It provides no protection against host failure.

### Step 1 · Prepare a disposable lab

Use a fresh Amazon Linux 2023 EC2 instance with terminal access. Run the commands inside the instance. The listeners bind to loopback, so no public inbound rule is needed for these three ports. Cloud usage may incur charges.

```sh
sudo dnf install -y nginx
mkdir -p "$HOME/walletlab/logs"
cd "$HOME/walletlab"
nano nginx.conf
```

Use any text editor if nano is unavailable. This lab uses a separate configuration file and high ports so you can run NGINX as your current user.

### Step 2 · Save this as nginx.conf

```nginx
worker_processes 1;
pid logs/nginx.pid;
error_log logs/error.log;

events {
    worker_connections 128;
}

http {
    access_log off;
    client_body_temp_path logs/body;
    proxy_temp_path logs/proxy;
    fastcgi_temp_path logs/fastcgi;
    uwsgi_temp_path logs/uwsgi;
    scgi_temp_path logs/scgi;

    upstream wallet {
        server 127.0.0.1:9101;
        server 127.0.0.1:9102;
    }

    server {
        listen 127.0.0.1:9101;
        return 200 "Wallet A\n";
    }

    server {
        listen 127.0.0.1:9102;
        return 200 "Wallet B\n";
    }

    server {
        listen 127.0.0.1:9080;
        location / {
            proxy_pass http://wallet;
        }
    }
}
```

### Step 3 · Validate, start and send four requests

```sh
nginx -e stderr -p "$PWD/" -c nginx.conf -t
nginx -e stderr -p "$PWD/" -c nginx.conf
for i in 1 2 3 4; do curl -fsS http://127.0.0.1:9080/; done
```

### Step 4 · Remove B from routing

In the **upstream wallet** block only, change the second server line to `server 127.0.0.1:9102 down;`. Leave the separate listen directive untouched.

```sh
nginx -e stderr -p "$PWD/" -c nginx.conf -t && nginx -e stderr -p "$PWD/" -c nginx.conf -s reload
sleep 1
for i in 1 2 3 4; do curl -fsS http://127.0.0.1:9080/; done
```

| Request | Both available | B marked down |
|---|---|---|
| 1 | Wallet A | Wallet A |
| 2 | Wallet B | Wallet A |
| 3 | Wallet A | Wallet A |
| 4 | Wallet B | Wallet A |

**Verified locally** · NGINX 1.26.3 produced the table above. This is a manual routing change. Automatic failure detection and an actual EC2 deployment were not tested.

### Step 5 · Stop the lab

From the same directory, stop only this lab instance. If you created an EC2 instance solely for the exercise, terminate it when finished and check for retained resources.

```sh
nginx -e stderr -p "$PWD/" -c nginx.conf -s quit
```

## Interview revision

### Five questions before drawing more boxes

| Ask | Wallet answer |
|---|---|
| What must the system do? | Load, check, list and transfer funds |
| What must never happen? | A retry must never debit twice |
| How much traffic must it handle? | Example peak of 2,000 requests/s |
| Which failure must it survive? | One application instance or an entire zone? Size for the agreed case. |
| How will we prove it works? | Load test, remove capacity, retry a transfer and restore a backup |

### Quick self-check

1. A wallet meets its uptime target but sometimes double-debits. Which requirement failed?
2. At 99.99% availability, how much downtime fits in a 30-day month?
3. Six servers each sustain 500 requests/s. Can three survivors handle 2,000 requests/s?
4. A deletion reaches every replica. Where do you recover from?

<details>
<summary>Show answers</summary>

1. Correctness and reliability failed. Uptime alone missed the error.
2. 4 minutes and 19.2 seconds.
3. No. The remaining capacity is 1,500 requests/s, leaving a 500 requests/s shortfall.
4. Restore an independent backup or a point-in-time recovery source, then verify and reconcile.

</details>

## References

- [Google SRE · Availability table](https://sre.google/sre-book/availability-table/)
- [Google SRE · Service level objectives](https://sre.google/sre-book/service-level-objectives/)
- [NGINX · HTTP load balancing](https://nginx.org/en/docs/http/load_balancing.html)
- [AWS · Amazon Linux 2023 package management](https://docs.aws.amazon.com/linux/al2023/ug/package-management.html)
- [AWS · 2017 S3 disruption report](https://aws.amazon.com/message/41926/)
