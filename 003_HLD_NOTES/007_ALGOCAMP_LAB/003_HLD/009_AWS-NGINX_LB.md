# NGINX on AWS · One URL, two Spring Boot servers

| Build | Experiment | Operate |
|---|---|---|
| [1 · Architecture](#1-architecture) | [6 · Round robin](#round-robin) | [8 · k6 tests](#8-performance-tests) |
| [2 · Fundamentals](#2-fundamentals) | [Weighted](#weighted-round-robin) · [Least connections](#least-connections) | [9 · Production](#9-production-design) |
| [3 · Java API](#3-build-the-api) | [IP hash](#ip-hash) | [10 · Fix and clean up](#10-troubleshooting-and-cleanup) |
| [4 · EC2](#4-launch-three-instances) · [5 · NGINX](#5-configure-nginx) | [7 · Failure drills](#7-failure-drills) | [11 · Interview](#11-interview-practice) · [Sources](#sources-and-verification) |

**Your goal** · Call `GET /server-info` twice at the same URL. See two different private IPs. Stop one application and check whether the other still answers.

| First pass | Second pass | Finish |
|---|---|---|
| One working backend, then two | Change the routing rule and break a server | Measure, recover and [remove billable resources](#clean-up) |

## 1 Architecture

```mermaid
flowchart TD
    C["Windows · curl or k6"] -->|"HTTP · TCP 80"| N
    subgraph V["One VPC · one Region"]
        N["EC2-1 · NGINX"]
        N -->|"Request 1 · private TCP 8080"| A["EC2-2 · Spring Boot A"]
        N -->|"Request 2 · private TCP 8080"| B["EC2-3 · Spring Boot B"]
        A --> X["serverIp · 10.0.1.10"]
        B --> Y["serverIp · 10.0.1.11"]
    end
```

**Example addresses** · Use the private and public IPv4 values from your EC2 console. The request numbers show one possible round-robin sequence.

| Label used below | Instance | Purpose | Example private IP | Listening port |
|---|---|---|---|---|
| **LB** | EC2-1 | NGINX entry point | 10.0.1.5 | 80 |
| **A** | EC2-2 | First copy of the JAR | 10.0.1.10 | 8080 |
| **B** | EC2-3 | Second copy of the same JAR | 10.0.1.11 | 8080 |

```mermaid
sequenceDiagram
    participant C as Client
    participant N as NGINX
    participant A as App A
    participant B as App B
    C->>N: GET /server-info
    N->>A: GET /server-info
    A-->>N: 200 · 10.0.1.10
    N-->>C: 200 · 10.0.1.10
    C->>N: GET /server-info
    N->>B: GET /server-info
    B-->>N: 200 · 10.0.1.11
    N-->>C: 200 · 10.0.1.11
```

> **Lab only** · HTTP carries invented data and exposes host details. Restrict access to your IP. Use HTTPS and remove or protect the diagnostic endpoint before a real release.

## 2 Fundamentals

Imagine two checkout counters. A staff member directs customers to an available counter. The customer uses one entrance even when a counter closes. NGINX plays that role for HTTP requests.

| Question | Option 1 | Option 2 |
|---|---|---|
| How do we add capacity? | **Vertical** · Give A more CPU or RAM | **Horizontal** · Add B and distribute work |
| Who does the proxy represent? | **Forward proxy** · Acts for clients reaching external sites | **Reverse proxy** · Acts for servers receiving client requests |
| What does the balancer select? | **Layer 4** · Route a transport connection or flow | **Layer 7** · Route an HTTP request using host, path or headers |

```mermaid
flowchart TD
    Q{"What must routing understand?"}
    Q -->|"TCP or UDP flows"| T["AWS Network Load Balancer"]
    Q -->|"HTTP requests"| H{"Who runs the proxy?"}
    H -->|"AWS"| L["Application Load Balancer"]
    H -->|"Your team"| N["NGINX on EC2"]
```

| Choice | Good fit | Responsibility |
|---|---|---|
| NGINX Open Source | Custom HTTP proxy rules and hands-on control | You patch, monitor and replicate the proxy. Its stream module can also handle Layer 4 traffic. |
| AWS ALB | Managed HTTP/HTTPS, host and path rules | Configure listeners, certificates, target groups and health checks. |
| AWS NLB | TCP, TLS or UDP workloads | Configure transport listeners, targets and health checks. |

**Stateless test** · A handles login and B receives the next request. If A alone holds the session in memory, B cannot find it. Share session state or validate a signed token on either server. This lab stores no session data.

## 3 Build the API

**Windows CMD** · Install JDK 21, Maven 3.9, Windows OpenSSH Client, cURL and [Grafana k6](https://grafana.com/docs/k6/latest/set-up/install-k6/). Run commands in interactive CMD. Each Linux block below names the EC2 machine where it belongs.

```cmd
java -version
mvn -version
ssh -V
where scp
curl.exe --version
k6 version
mkdir nginx-lab
cd nginx-lab
mkdir src\main\java\demo
```

**Check** · Maven should report Java 21. Use the same `nginx-lab` folder in each local window.

<details>
<summary>Create pom.xml · Spring Web and Java 21</summary>

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.5.14</version>
        <relativePath/>
    </parent>
    <groupId>demo</groupId>
    <artifactId>lb-demo</artifactId>
    <version>1.0</version>
    <properties>
        <java.version>21</java.version>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
    <build>
        <finalName>lb-demo</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

</details>

### Create `src/main/java/demo/ServerApplication.java`

```java
package demo;

import jakarta.servlet.http.HttpServletRequest;
import java.net.InetAddress;
import java.net.UnknownHostException;
import java.util.Map;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class ServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ServerApplication.class, args);
    }

    private final String hostname = resolveHostname();

    private static String resolveHostname() {
        try {
            return InetAddress.getLocalHost().getHostName();
        } catch (UnknownHostException ex) {
            return System.getenv().getOrDefault("HOSTNAME", "unknown");
        }
    }

    @GetMapping("/server-info")
    public Map<String, Object> info(HttpServletRequest request) {
        return Map.of(
            "hostname", hostname,
            "serverIp", request.getLocalAddr(),
            "port", request.getLocalPort(),
            "message", "Hello from Spring Boot"
        );
    }

    @GetMapping("/health")
    public String health() {
        return "UP";
    }
}
```

| Value | Meaning |
|---|---|
| `getLocalAddr()` | Address on the backend socket that received this connection |
| `getLocalPort()` | Backend port, normally 8080 |
| `getRemoteAddr()` | Immediate peer, normally NGINX when forwarded-header rewriting is disabled |
| `hostname` | Name resolved by the host. It may be a DNS name or `unknown`. Use the IP to identify A or B. |

### Run locally before spending money

**CMD 1**

```cmd
mvn clean package
java -jar target\lb-demo.jar --server.address=127.0.0.1
```

**CMD 2** · Wait for `Started ServerApplication`.

```cmd
curl.exe -i http://127.0.0.1:8080/health
curl.exe -sS http://127.0.0.1:8080/server-info
```

Expect HTTP 200 with `UP` and a JSON object showing `127.0.0.1`. Stop the local app with **Ctrl+C**. You will copy the same `target\lb-demo.jar` twice.

**Later, through NGINX** · A possible response from A follows. JSON key order can vary.

```json
{
    "hostname": "ip-10-0-1-10",
    "serverIp": "10.0.1.10",
    "port": 8080,
    "message": "Hello from Spring Boot"
}
```

## 4 Launch three instances

### Step 1 · Plan the bill and network

- [ ] Use an authorized AWS account with MFA. Check [EC2](https://aws.amazon.com/ec2/pricing/on-demand/), [EBS](https://aws.amazon.com/ebs/pricing/) and [public IPv4](https://aws.amazon.com/vpc/pricing/) charges.
- [ ] Budget for **three** instances, volumes and public IPv4 addresses. Check credits, data transfer and burstable CPU charges. Set a cleanup reminder.
- [ ] Select one Region, for example Frankfurt (`eu-central-1`). Use one VPC and a public subnet with a route `0.0.0.0/0` to an internet gateway for this direct-SSH lab.

| IP | Use it for | After stop/start |
|---|---|---|
| Public IPv4 | Windows SSH/SCP to each host and HTTP to LB | Auto-assigned addresses can change |
| Private IPv4 | LB to A and B inside the VPC | The primary private IP normally stays with the interface |

### Step 2 · Create security groups first

In **EC2 → Network & Security → Security Groups → Create security group**, select the chosen VPC. Create `lb-sg` first, then `app-sg`. Use only these inbound rules.

| Attach to | Group | Inbound | Source |
|---|---|---|---|
| LB | `lb-sg` | HTTP · TCP 80 | My IP · your public IPv4 /32 |
| LB | `lb-sg` | SSH · TCP 22 | My IP · your public IPv4 /32 |
| A and B | `app-sg` | Custom TCP 8080 | Select the **security group ID** of `lb-sg` |
| A and B | `app-sg` | SSH · TCP 22 | My IP · your public IPv4 /32 |

```mermaid
flowchart TD
    W["Your laptop"] -->|"80 and 22"| L["lb-sg · EC2-1"]
    W -->|"22 only"| P["app-sg · EC2-2 and EC2-3"]
    W -.->|"Direct 8080"| X["Blocked"]
    L -->|"8080 · private IPs"| P
    Z["Other internet clients"] -.-> X
```

Keep outbound access for package downloads and proxy connections. Check all attached groups because their allow rules combine. Leave `lb-sg` off the app servers. Public 8080 would let callers bypass proxy controls.

### Step 3 · Launch LB, A and B

1. Open **EC2 → Instances → Launch instances**. Launch one at a time using this table.
2. On the first launch create one RSA key pair named `nginx-lab` in PEM format. Save it privately in Downloads. Select that key for the other two hosts.
3. Edit network settings, choose the planned VPC and subnet, enable public IPv4 and select the existing group for that host.
4. Review the price and choose **Launch instance**. Wait for **Running** and passing status checks. Record all three instance IDs and both addresses for each.

| Setting | LB | A | B |
|---|---|---|---|
| Name | `nginx-lb` | `spring-a` | `spring-b` |
| AMI | Amazon Linux 2023 x86_64 | Same | Same |
| Type | `t3.micro` if available and affordable | Same | Same |
| Storage | Encrypted gp3 root, AMI minimum, delete on termination | Same | Same |
| Security group | `lb-sg` | `app-sg` | `app-sg` |

**Windows CMD** · Replace all five uppercase address placeholders. Use only the IP numbers, without brackets or protocols. Repeat in each new CMD window. Keep this window for uploads, cURL and k6.

```cmd
set "KEY=%USERPROFILE%\Downloads\nginx-lab.pem"
set "LB=LB_PUBLIC_IPV4"
set "APUB=A_PUBLIC_IPV4"
set "BPUB=B_PUBLIC_IPV4"
set "A=A_PRIVATE_IPV4"
set "B=B_PRIVATE_IPV4"
set "BASE=http://%LB%"
dir "%KEY%"
```

### Step 4 Install A first

**Windows CMD** · Run from the project root. Compare the first SSH host fingerprint for each machine with its EC2 system log before accepting it. [AWS verification steps](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html).

```cmd
scp -i "%KEY%" target\lb-demo.jar ec2-user@%APUB%:/home/ec2-user/lb-demo.jar
ssh -i "%KEY%" ec2-user@%APUB%
```

**A now, B later** · Repeat the next two Linux blocks on each application host. Keep a separate SSH window for LB.

```sh
hostname
sudo dnf install -y java-21-amazon-corretto-headless nano
java -version
sudo useradd --system --no-create-home --shell /sbin/nologin lb-demo
sudo install -d -o root -g root -m 755 /opt/lb-demo
sudo install -o root -g root -m 644 /home/ec2-user/lb-demo.jar /opt/lb-demo/lb-demo.jar
sudo nano /etc/systemd/system/lb-demo.service
```

Create the user only once. Paste the following service file. Save in nano with **Ctrl+O**, **Enter**, **Ctrl+X**.

<details>
<summary>Open the systemd service file for A and B</summary>

```ini
[Unit]
Description=Backend identity API
After=network.target

[Service]
User=lb-demo
WorkingDirectory=/opt/lb-demo
ExecStart=/usr/bin/java -Xmx256m -jar /opt/lb-demo/lb-demo.jar --server.address=0.0.0.0 --server.port=8080 --server.forward-headers-strategy=none
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

</details>

**A now, B later**

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now lb-demo
sudo systemctl status lb-demo --no-pager
sudo journalctl -u lb-demo -n 25 --no-pager
curl -i http://127.0.0.1:8080/health
sha256sum /opt/lb-demo/lb-demo.jar
```

**Check** · Wait for the startup log and HTTP 200 with `UP`. Record the checksum for comparison. Binding to `0.0.0.0` lets the private interface accept NGINX traffic. The security group limits who can connect. Type `exit` to return to CMD.

## 5 Configure NGINX

### Step 1 · Prove LB can reach A

**Windows CMD** · Open a dedicated SSH terminal for LB.

```cmd
ssh -i "%KEY%" ec2-user@%LB%
```

**LB Linux** · Replace the example addresses with your two private IPs. Repeat these assignments if you reconnect. Keep the quotes as shown.

```sh
A=10.0.1.10
B=10.0.1.11
curl -fsS --connect-timeout 3 http://$A:8080/server-info
```

**Check** · Expect A’s private IP and port 8080. Fix this connection before installing NGINX. The Windows variables do not carry into Linux.

### Step 2 · Start with a single backend

**LB Linux** · Use a fresh lab machine. These steps replace its packaged configuration. Preserve the original once.

```sh
sudo dnf install -y nginx nano
nginx -v
sudo cp -n /etc/nginx/nginx.conf /etc/nginx/nginx.conf.original
sudo mkdir -p /etc/nginx/lab
echo "server $A:8080 max_fails=1 fail_timeout=10s;" | sudo tee /etc/nginx/lab/pool.inc
sudo nano /etc/nginx/nginx.conf
```

Replace the **entire** file with the configuration below. The pool file holds only the balancing method and backend lines. This avoids a second default server from the packaged configuration.

<details>
<summary>Open the complete /etc/nginx/nginx.conf for LB</summary>

```nginx
user nginx;
worker_processes auto;
pid /run/nginx.pid;
error_log /var/log/nginx/error.log warn;

events {
    worker_connections 1024;
}

http {
    log_format route '$remote_addr "$request" status=$status '
                     'upstream="$upstream_addr" code="$upstream_status" '
                     'total=$request_time backend="$upstream_response_time"';
    access_log /var/log/nginx/access.log route;

    upstream apps {
        zone apps 64k;
        include /etc/nginx/lab/pool.inc;
        keepalive 16;
    }

    server {
        listen 80 default_server;
        server_name _;

        location / {
            proxy_pass http://apps;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $remote_addr;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_connect_timeout 2s;
            proxy_send_timeout 5s;
            proxy_read_timeout 5s;
            proxy_next_upstream error timeout http_502 http_503 http_504;
            proxy_next_upstream_tries 2;
        }
    }
}
```

</details>

**LB Linux** · Save the file, validate and start.

```sh
sudo nginx -t && sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
curl -fsS http://127.0.0.1/server-info
```

Expect `syntax is ok`, `test is successful`, an active service and A’s IP. If NGINX was already running, apply the validated file with `sudo systemctl reload nginx`.

<details>
<summary>Directive reference · Understand every line</summary>

| Directive | Role |
|---|---|
| `user`, `worker_processes`, `pid` | Worker account, automatic worker count and master PID file |
| `error_log` and `warn` | Capture warnings and more severe errors |
| `events`, `worker_connections` | Event settings and per-worker connection limit. Both client and upstream sockets count. |
| `http`, `log_format`, `access_log` | HTTP scope, named log fields and access log destination |
| `upstream apps`, `zone apps 64k` | Name the backend group and share its runtime state across workers |
| `include` | Read the active pool definition at configuration load |
| `server` inside `upstream` | One private backend address and port |
| `max_fails=1`, `fail_timeout=10s` | One qualifying failure in ten seconds can exclude the peer for ten seconds. These settings are ignored for a single-server group. |
| `weight=3`, `least_conn`, `ip_hash` | Relative selection weight, fewest active connections and client-IP affinity |
| `keepalive 16` | Cache up to 16 idle upstream connections per worker. Active connections can exceed 16. |
| HTTP `server`, `listen 80 default_server`, `server_name _` | Configure the HTTP listener. The default listener catches unmatched hosts. The underscore is a placeholder. |
| `location /`, `proxy_pass http://apps` | Match the path prefix and send the original URI to the selected peer |
| `proxy_http_version 1.1`, `proxy_set_header Connection ""` | Enable HTTP/1.1 upstream reuse by removing the hop-by-hop Connection header |
| `proxy_set_header Host $host` | Pass the requested host name |
| `X-Real-IP`, `X-Forwarded-For` | Set the direct client address. This edge proxy overwrites spoofable incoming values. |
| `X-Forwarded-Proto` | Tell the app whether the incoming scheme was HTTP or HTTPS |
| `proxy_connect_timeout` | Bound upstream connection establishment |
| `proxy_send_timeout`, `proxy_read_timeout` | Limit inactivity between successive writes or reads. These are not end-to-end deadlines. |
| `proxy_next_upstream` | For these GETs, try another peer after a connection error, timeout or specified upstream 5xx response while retry remains possible |
| `proxy_next_upstream_tries 2` | At most two total attempts including the first |

</details>

### Step 3 · Test one backend through the public entry point

**Windows CMD**

```cmd
curl.exe -i "%BASE%/health"
curl.exe -sS "%BASE%/server-info"
curl.exe --connect-timeout 3 "http://%APUB%:8080/health"
```

**Check** · The first two calls return `UP` and A’s identity. The direct public 8080 call should fail. If it succeeds, fix the attached security groups now.

**LB Linux** · Open a second LB session for live logs. Press **Ctrl+C** to stop following them.

```sh
sudo tail -F /var/log/nginx/access.log /var/log/nginx/error.log
```

Example access record, with illustrative times.

```text
203.0.113.8 "GET /server-info HTTP/1.1" status=200 upstream="10.0.1.10:8080" code="200" total=0.012 backend="0.011"
```

### Step 4 · Deploy B without changing the proxy yet

**Windows CMD**

```cmd
scp -i "%KEY%" target\lb-demo.jar ec2-user@%BPUB%:/home/ec2-user/lb-demo.jar
ssh -i "%KEY%" ec2-user@%BPUB%
```

On **B**, repeat [Step 4 Install A first](#step-4-install-a-first) starting at the Linux commands. Compare both JAR checksums. Then from **LB Linux** run the following.

```sh
curl -fsS --connect-timeout 3 http://$B:8080/server-info
sudo cp /etc/nginx/lab/pool.inc /etc/nginx/lab/one.inc
```

**Gate** · Direct requests from LB now show two distinct IPs. Public requests still go only to A. Keep `one.inc` for the k6 baseline.

## 6 Balancing algorithms

Use the **LB Linux** terminal where `$A` and `$B` are set. Verify them with `echo "$A $B"`. Each block replaces only `/etc/nginx/lab/pool.inc`. Run the Windows test after each successful reload.

> **CMD syntax** · The loops use a single `%i` in interactive Windows CMD. If saved in a batch file, change it to `%%i`. Look at `serverIp` in every response.

### Round robin

**Problem** · Two identical counters can handle similar work. Share requests evenly.

```mermaid
sequenceDiagram
    participant N as NGINX
    participant A as A
    participant B as B
    N->>A: 1
    N->>B: 2
    N->>A: 3
    N->>B: 4
```

**1 · LB Linux** · No method directive is needed for default round robin.

```sh
sudo tee /etc/nginx/lab/pool.inc <<EOF_POOL
server $A:8080 max_fails=1 fail_timeout=10s;
server $B:8080 max_fails=1 fail_timeout=10s;
EOF_POOL
sudo nginx -t && sudo systemctl reload nginx
```

**2 · Windows CMD**

```cmd
for /L %i in (1,1,4) do @curl.exe -sS -w "\n" "%BASE%/server-info"
```

| Request | Example destination | Private IP |
|---:|---|---|
| 1 | A | 10.0.1.10 |
| 2 | B | 10.0.1.11 |
| 3 | A | 10.0.1.10 |
| 4 | B | 10.0.1.11 |

**3 · Save the working configuration on LB** after confirming both IPs.

```sh
sudo cp /etc/nginx/lab/pool.inc /etc/nginx/lab/two.inc
```

Expect roughly half on each over many similar requests. The first peer can vary. Concurrent clients, retries, in-flight requests during reload and temporarily unavailable peers affect the visible order.

**Good fit** · Similar stateless API instances. **Trade-off** · Equal request counts can hide different processing times.

### Weighted round robin

**Problem** · A has roughly three times B’s measured capacity. Assign relative weights 3 and 1.

```mermaid
xychart-beta
    title "Illustrative split over 12 requests"
    x-axis ["A · weight 3", "B · weight 1"]
    y-axis "Requests" 0 --> 12
    bar [9, 3]
```

**1 · LB Linux** · Change the two server weights.

```sh
sudo tee /etc/nginx/lab/pool.inc <<EOF_POOL
server $A:8080 weight=3 max_fails=1 fail_timeout=10s;
server $B:8080 weight=1 max_fails=1 fail_timeout=10s;
EOF_POOL
sudo nginx -t && sudo systemctl reload nginx
```

**2 · Windows CMD**

```cmd
for /L %i in (1,1,12) do @curl.exe -sS -w "\n" "%BASE%/server-info"
```

**3 · Count** · With healthy peers expect about 75% A and 25% B. The order can interleave. Weight does not enforce a fixed requests-per-second limit.

**Good fit** · Mixed instance sizes or a gradual release. **Trade-off** · Static weights need retuning when capacity changes. Our two identical machines use 3:1 only for demonstration.

### Least connections

**Problem** · One counter has several slow orders in progress. Prefer the peer with fewer active connections relative to its weight.

```mermaid
flowchart TD
    N["New request"] --> Q{"Compare active connections"}
    Q -->|"A · 5 active"| A["Keep serving current work"]
    Q -->|"B · 1 active"| B["Send next request to B"]
    Q -->|"Equal load"| T["Weighted round robin breaks tie"]
```

**1 · LB Linux** · Insert `least_conn;` and return to equal weights.

```sh
sudo tee /etc/nginx/lab/pool.inc <<EOF_POOL
least_conn;
server $A:8080 max_fails=1 fail_timeout=10s;
server $B:8080 max_fails=1 fail_timeout=10s;
EOF_POOL
sudo nginx -t && sudo systemctl reload nginx
```

**2 · Windows CMD** · Check reachability, then ask cURL to overlap four transfers.

```cmd
curl.exe -sS "%BASE%/server-info"
curl.exe -sS --parallel --parallel-max 4 -w "\n" "%BASE%/server-info" "%BASE%/server-info" "%BASE%/server-info" "%BASE%/server-info"
```

**3 · Observe** · No fixed ratio. The tiny endpoint often finishes before the next connection arrives, so ties can look like round robin. Compare upstream times in the access log. For a stronger experiment, repeat the [load profile](#load-test) with variable-duration work in a separate test environment.

**Good fit** · Long downloads or requests with unequal durations. **Trade-off** · Connection count does not measure CPU or queue depth.

### IP hash

**Problem** · Repeated visits from one address should usually reach the same peer.

```mermaid
flowchart TD
    C["Customer 1"] --> G["Shared NAT address"]
    D["Customer 2"] --> G
    G --> K["NGINX IP hash"]
    E["Customer 3 · another network"] --> K
    K -->|"Example bucket A"| A["App A"]
    K -->|"Example bucket B"| B["App B"]
```

**1 · LB Linux** · Replace `least_conn;` with `ip_hash;`.

```sh
sudo tee /etc/nginx/lab/pool.inc <<EOF_POOL
ip_hash;
server $A:8080 max_fails=1 fail_timeout=10s;
server $B:8080 max_fails=1 fail_timeout=10s;
EOF_POOL
sudo nginx -t && sudo systemctl reload nginx
```

**2 · Windows CMD**

```cmd
for /L %i in (1,1,8) do @curl.exe -sS -w "\n" "%BASE%/server-info"
```

**3 · Observe** · Usually 8:0 or 0:8 from one public IP with two healthy peers. NGINX hashes the first three octets of IPv4 or the entire IPv6 address. Many users behind one NAT can land on the same backend. If it fails, another peer may serve them.

**Good fit** · Temporary affinity for a legacy app. **Trade-off** · Affinity cannot preserve a session when a server fails. Prefer shared state where required.

### Restore the two-server default

**LB Linux** · Use this before the failure drills and after experimenting.

```sh
sudo cp /etc/nginx/lab/two.inc /etc/nginx/lab/pool.inc
sudo nginx -t && sudo systemctl reload nginx
```

Confirm both IPs with the round-robin loop. If validation fails, the running workers keep their previous configuration. Correct the file before restarting the machine.

## 7 Failure drills

Keep the LB log window visible. For dedicated A and B shells, use the matching SSH commands from sections 4 and 5. Confirm the hostname before stopping any service.

```mermaid
sequenceDiagram
    participant C as Client
    participant N as NGINX
    participant A as App A
    participant B as App B
    C->>N: GET /server-info
    N->>A: Attempt 1
    A--xN: Connection refused
    N->>B: Attempt 2
    B-->>N: 200
    N-->>C: 200 from B
    Note over N,A: After 10 seconds A may be tried again
```

### Drill A · Lose one application

1. **A Linux** · Run `sudo systemctl stop lb-demo`.
2. **Windows CMD** · Send enough requests for NGINX to try A.
3. **LB Linux** · Compare client status with the list of upstream attempts.

```cmd
for /L %i in (1,1,8) do @curl.exe -sS -w "\n" "%BASE%/server-info"
```

```sh
sudo tail -n 12 /var/log/nginx/access.log
sudo tail -n 8 /var/log/nginx/error.log
```

**Expected** · B answers. One log record might show `status=200` and `code="502, 200"`. A user can see success even when a backend failed. A timeout may delay the first affected request.

**Recover** · On A run `sudo systemctl start lb-demo`. Check `curl -fsS http://127.0.0.1:8080/health`. Wait at least ten seconds after the last failed attempt and repeat the loop. Both addresses should reappear.

| Check | Trigger | How recovery is discovered |
|---|---|---|
| Passive · this NGINX Open Source lab | A real request fails | A later eligible request tries the peer after the exclusion window |
| Active · NGINX Plus or managed ALB | Scheduled probes such as `GET /health` | Successful probes satisfy the configured healthy threshold |

The Open Source configuration does not poll `/health`. Its retry rules apply before response bytes have gone to the client. Keep these exercises to idempotent GETs. Blind retries of payments can duplicate a charge.

### Drill B · Lose both applications

| Step | Run on | Command | Expected |
|---|---|---|---|
| 1 | A and B | `sudo systemctl stop lb-demo` | Both inactive |
| 2 | Windows | `curl.exe -i "%BASE%/server-info"` | Usually 502 for refused connections. A timeout can produce 504. |
| 3 | A and B | `sudo systemctl start lb-demo` | Wait for local `UP` on each |
| 4 | Windows | Repeat the round-robin loop after the failure window | Both IPs return |

### Drill C · Lose the load balancer

1. **LB** · Confirm `curl -fsS http://$A:8080/health` and `curl -fsS http://$B:8080/health` both return `UP`.
2. **LB** · Run `sudo systemctl stop nginx`. SSH remains connected.
3. **Windows** · Run `curl.exe -i --connect-timeout 4 "%BASE%/health"`. Expect a connection failure. No HTTP proxy is available to send a 502.
4. **LB** · Run `sudo nginx -t && sudo systemctl start nginx`. Confirm public health returns `UP`.

**Lesson** · Two app servers protect against one app failing. A single proxy still controls the entire entry point.

## 8 Performance tests

Use only your own isolated lab. Start small, avoid shared workloads and stop with **Ctrl+C** if errors persist, costs rise or the hosts become unresponsive. The stress and spike profiles are bounded experiments.

### Prepare once

**Windows CMD** · Save `test.js` alongside `pom.xml`. Keep the `BASE`, `A` and `B` variables from section 4. Use private IPs for `A` and `B`.

<details>
<summary>Create test.js · one script for all five k6 profiles</summary>

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter } from 'k6/metrics';

const base = __ENV.BASE;
const a = __ENV.A;
const b = __ENV.B;
const mode = __ENV.MODE || 'load';
const profiles = {
    baseline: [[5, 8], [20, 8], [5, 0]],
    load:     [[5, 8], [20, 8], [5, 0]],
    stress:   [[5, 8], [10, 16], [10, 32], [10, 48], [5, 0]],
    spike:    [[5, 4], [1, 60], [5, 60], [1, 4], [10, 4], [3, 0]],
    failure:  [[5, 8], [60, 8], [5, 0]]
};
if (!base || !a || !b || a === b || !profiles[mode]) {
    throw new Error('Check BASE, A, B and MODE');
}
const fromA = new Counter('from_A');
const fromB = new Counter('from_B');
export const options = {
    stages: profiles[mode].map(([seconds, target]) => ({duration: seconds + 's', target})),
    summaryTrendStats: ['avg', 'med', 'p(95)', 'p(99)', 'max'],
    thresholds: {
        http_req_duration: ['p(95)<250'],
        http_req_failed: ['rate<0.01'],
        checks: ['rate==1'],
        from_A: ['count>0'],
        from_B: [mode === 'baseline' ? 'count==0' : 'count>0']
    }
};
export default function () {
    const r = http.get(base + '/server-info', {timeout: '16s', redirects: 0});
    let body = {};
    if (r.status === 200) {
        try { body = r.json() || {}; } catch (_) { body = {}; }
    }
    const ip = body.serverIp;
    fromA.add(ip === a ? 1 : 0);
    fromB.add(ip === b ? 1 : 0);
    check(r, {
        'valid backend response': () => r.status === 200 && body.port === 8080 &&
            body.message === 'Hello from Spring Boot' &&
            (ip === a || (mode !== 'baseline' && ip === b))
    });
    sleep(0.2);
}
```

</details>

```cmd
echo %BASE% %A% %B%
curl.exe -sS "%BASE%/server-info"
```

**Check** · The reported address must match A or B. Run the five profiles separately. Wait for recovery between runs. Keep the same JAR, instance types, client location and test duration for the first two.

```mermaid
xychart-beta
    title "Spike profile · target virtual users"
    x-axis "Stage end · seconds" ["0", "5", "6", "11", "12", "22", "25"]
    y-axis "Users" 0 --> 60
    line [1, 4, 60, 60, 4, 4, 0]
```

The chart shows stage endpoints at equal spacing. Use the labels for elapsed time.

### Baseline test

1. **LB** · Restore the one-server file. B can stay running.
2. **Windows** · Run the baseline command.
3. **Record** · Only `from_A` should increase. Save the summary before changing the pool.

```sh
sudo cp /etc/nginx/lab/one.inc /etc/nginx/lab/pool.inc
sudo nginx -t && sudo systemctl reload nginx
```

```cmd
k6 run -e BASE=%BASE% -e A=%A% -e B=%B% -e MODE=baseline test.js
```

### Load test

1. **LB** · Restore both healthy backends.
2. **Windows** · Run exactly the same traffic profile. Both profiles ramp to 8 virtual users in 5 seconds, hold for 20 seconds and ramp down over 5 seconds.
3. **Compare** · Look for both IPs, approximately equal counts and any p95 change.

```sh
sudo cp /etc/nginx/lab/two.inc /etc/nginx/lab/pool.inc
sudo nginx -t && sudo systemctl reload nginx
```

```cmd
k6 run -e BASE=%BASE% -e A=%A% -e B=%B% -e MODE=load test.js
```

### Stress test

1. Keep both backends. Capture CPU on LB, A and B.
2. **Windows** · Ramp to 8, 16, 32 and 48 users, then back down.
3. Watch whether throughput stops growing while p95, errors or CPU rise. Rerun the load profile after recovery.

```cmd
k6 run -e BASE=%BASE% -e A=%A% -e B=%B% -e MODE=stress test.js
```

**Expected** · A healthy run may stay below saturation. A passing test does not identify maximum capacity.

### Spike test

1. Check both IPs are visible before starting.
2. **Windows** · Go from 4 to 60 users in one second. Hold for 5 seconds and return to 4.
3. Watch the ten-second recovery interval before ramp-down. Check the logs for slow responses and retries.

```cmd
k6 run -e BASE=%BASE% -e A=%A% -e B=%B% -e MODE=spike test.js
```

**Expected** · A latency increase is possible. Follow the access log in real time or use interval metrics to judge recovery. A single overall p95 cannot identify the recovery time.

### Failure during load

**Windows CMD** · Start this 70-second run with A and B healthy. Keep A’s SSH shell ready.

```cmd
k6 run -e BASE=%BASE% -e A=%A% -e B=%B% -e MODE=failure test.js
```

| Elapsed time | Machine | Action | Observe |
|---|---|---|---|
| 0 s | Windows | Start k6 | Both IPs |
| 15 s | A | `sudo systemctl stop lb-demo` | B takes over after failure detection |
| 35 s | A | `sudo systemctl start lb-demo` | Wait for JVM startup and retry eligibility |
| 55–70 s | LB | Inspect the live access log | Look for A returning alongside B |

**Recover** · Check both local health URLs. Repeat the round-robin cURL loop. A failed threshold makes k6 exit nonzero. Record any failure even if NGINX recovers.

### Compare the evidence

Read `checks` and `http_req_failed` first. Then compare `http_reqs` per second and `http_req_duration`. The example thresholds are 100% valid checks, less than 1% failed HTTP requests and p95 below 250 ms.

| Metric | A only · your AWS run | A + B · your AWS run |
|---|---:|---:|
| Throughput · requests/s | | |
| Average duration · ms | | |
| p95 · ms | | |
| p99 · ms | | |
| HTTP failure rate | | |
| CPU utilization · LB / A / B | | |
| Response counts · A / B | | |

**CPU** · In EC2 select each instance and open **Monitoring → CPU utilization**. Basic EC2 CPU metrics use five-minute intervals. Detailed monitoring provides one-minute intervals and can incur charges. For these short runs use `top` on each host or repeat longer steady phases. Compare like-for-like time windows and check CPU credits on T instances.

<details>
<summary>Measured local results · Compare with your AWS run</summary>

One machine, two JVMs on separate loopback IPs and a local NGINX listener on port 19080. Paths, worker count and addresses were adapted for the test. These are single runs with client pacing. EC2 CPU utilization was unavailable.

| Profile | A / B responses | Requests/s | Mean | p95 | p99 | HTTP failures |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 958 / 0 | 31.76 | 9.68ms | 29.4ms | 57.71ms | 0.00% |
| Load | 479 / 478 | 31.71 | 9.38ms | 22.75ms | 43.14ms | 0.00% |
| Stress | 2072 / 2073 | 103.10 | 11.87ms | 40.83ms | 82.24ms | 0.00% |
| Spike | 996 / 996 | 79.29 | 10.46ms | 36.24ms | 69.31ms | 0.00% |
| Failure | 624 / 1821 | 34.86 | 10.45ms | 35.9ms | 78.1ms | 0.00% |

All 10,497 k6 body checks passed. The one-server and two-server runs stayed near 32 requests/s. The load generator was paced and the endpoint was small. The result shows traffic distribution, not a capacity limit.

**Failure evidence** · While A was down, the proxy retried B. After A restarted, its IP reappeared. With both apps stopped, a separate health check returned HTTP 502.

```text
status=200 upstream="127.0.0.2:8080, 127.0.0.3:8080" code="502, 200"
```

**Eight sequential cURL requests per algorithm** · Round robin split 4/4, weighted split 6/2, least connections split 4/4 and IP hash split 8/0. Sequential requests alone cannot demonstrate least connections under queueing.

</details>

| Observation | Investigate next |
|---|---|
| Both servers idle, throughput unchanged | Each user waits 200 ms. Client pacing, network delay or the generator can limit throughput. |
| High LB CPU, low app CPU | NGINX, encryption overhead if enabled, connection limits or proxy network capacity |
| A busy, B idle | Pool file, affinity, failure exclusions and weights |
| Both apps busy and p99 climbs | CPU credits, JVM pauses, thread queues and downstream dependencies |
| 200 responses with multiple upstream codes | A failing peer hidden by retries |

**Repeat fairly** · Warm up, alternate test order and run each profile three times. Report the median of comparable runs. The 200 ms pause creates a closed workload. Adding a server does not automatically double throughput.

## 9 Production design

**The weak point** · If the only NGINX instance stops, neither healthy app can receive public traffic. For this HTTP service, one option is to replace that proxy with an AWS-managed Application Load Balancer.

```mermaid
flowchart TD
    C["Client"] -->|"HTTPS 443"| L["ALB · ACM certificate"]
    subgraph V["VPC · two Availability Zones"]
        subgraph G["Auto Scaling group · private subnets"]
            A["App A · AZ 1"]
            B["App B · AZ 2"]
        end
        R[("Shared Redis sessions")]
        A --> R
        B --> R
    end
    L -->|"Healthy target"| A
    L -->|"Healthy target"| B
    A -.-> M["CloudWatch"]
    B -.-> M
    L -.-> M
```

Place the internet-facing ALB in public subnets in at least two AZs. Give apps private addresses, accept app traffic only from the ALB security group and arrange outbound access for required services. Use Systems Manager with suitable permissions and connectivity for administration.

| Problem | Production change | Verify |
|---|---|---|
| One proxy can fail | Managed ALB or redundant NGINX nodes behind a highly available entry point | Remove one target and confirm service continues |
| One AZ goes offline | Spread app instances across AZs and size remaining capacity for failover | Check healthy target count per AZ |
| Traffic varies | Auto Scaling group with an instance launch template, warm-up and a measured scaling policy | New targets pass readiness before receiving traffic |
| Unencrypted traffic | Terminate TLS at the ALB with ACM. Redirect HTTP to HTTPS. Use HTTPS to targets when required. | Check certificate, redirect and backend protocol |
| Connection setup cost | Reuse HTTP connections. Bound each instance’s database pool if a DB is added. | Check queue times, idle sockets and total DB connections |
| Login state disappears | Use shared Redis sessions with expiry and appropriate redundancy, or validated tokens | Sign in through A and continue through B |
| A caller overloads the service | Apply AWS WAF rate rules or NGINX rate limiting and per-user limits in the application | Verify the configured limit and rejection response |
| Failures go unnoticed | CloudWatch alarms for healthy hosts, 5xx, latency and CPU. Ship application and NGINX logs with an agent. | Trigger a test alarm and inspect one failed request |

### Roll out a new JAR without dropping traffic

```mermaid
flowchart TD
    A["Keep current targets healthy"] --> B["Start replacement instance"]
    B --> C{"Ready and smoke tests pass?"}
    C -->|No| R["Keep old release and investigate"]
    C -->|Yes| D["Shift a small share of traffic"]
    D --> E{"Errors and p95 acceptable?"}
    E -->|No| F["Return traffic to old release"]
    E -->|Yes| G["Drain old requests, then retire old targets"]
```

Use a rolling deployment with spare capacity or blue/green target groups. Allow in-flight requests to finish. Test rollback and backward compatibility before rollout. The demo `/health` proves the process can respond. Add a readiness check for dependencies needed to serve traffic.

## 10 Troubleshooting and cleanup

### Follow the request

```mermaid
flowchart TD
    X{"Can Windows reach LB?"}
    X -->|No| N["Check public IP, port 80 and nginx"]
    X -->|Yes| Q{"Can LB reach each private health URL?"}
    Q -->|Yes| P["Check active pool and proxy logs"]
    Q -->|No| H{"Does local health work on the app?"}
    H -->|Yes| S["Check bind address, VPC rules and IP"]
    H -->|No| J["Inspect Java service and port 8080"]
```

<details>
<summary>Symptom, likely cause and exact command</summary>

| Symptom | Machine and first check | Repair |
|---|---|---|
| SSH permission denied | Windows · `dir "%KEY%"` | Confirm matching key, restricted local permissions and `ec2-user` |
| SSH timeout | AWS console · check status, public address and port 22 | Update My IP after a VPN or ISP change |
| Connection refused | A or B · `sudo ss -ltnp` | Start the service and verify it listens on 8080 beyond loopback |
| LB to app timeout | LB · `curl -v --connect-timeout 3 http://$A:8080/health` | Compare actual private IP, app-sg source, routes and subnet ACLs |
| Incorrect private IP | LB · `sudo nginx -T` | Correct the pool file and saved copies. Validate and reload. |
| 502 Bad Gateway | LB · `sudo tail -n 25 /var/log/nginx/error.log` | Look for connection refused, invalid responses or no live upstreams |
| 504 Gateway Timeout | LB · compare total and backend durations | Check packet drops, overloaded workers and slow dependencies before raising timeouts |
| Port already in use | A, B or LB · `sudo ss -ltnp` | Identify the owner of 8080 or 80. Stop only the conflicting lab process. |
| NGINX welcome page | LB · `sudo nginx -T` | Check which configuration and default listener are active |
| LB curl succeeds but proxy fails with permission denied | LB · `getenforce` and `sudo journalctl -u nginx -n 40` | Check SELinux audit denials. Use an approved proxy policy. Keep enforcement enabled. |
| App exits | A or B · `sudo journalctl -u lb-demo -n 50 --no-pager` | Verify the Java version, JAR path, file permissions and memory |
| Only one address | LB · `cat /etc/nginx/lab/pool.inc` | Check for IP hash, the one-server file or temporary peer exclusion |

**Restore the packaged configuration** · Only on this fresh lab host. This removes the load-balancing configuration from active use.

```sh
sudo cp /etc/nginx/nginx.conf.original /etc/nginx/nginx.conf
sudo nginx -t && sudo systemctl reload nginx
```

</details>

### Clean up

- [ ] Stop k6, close the SSH sessions and save results.
- [ ] In the selected Region confirm the **three instance IDs** belong to this lab. Save any needed files before termination.
- [ ] Select those three instances in EC2 and choose **Instance state → Terminate**. This is irreversible.
- [ ] Check for retained EBS volumes, snapshots and any allocated Elastic IPs. Remove only unused lab resources.
- [ ] After network interfaces detach, delete `app-sg` first because it references `lb-sg`. Then delete `lb-sg` if unused.
- [ ] Delete the dedicated key pair and local PEM only if no remaining host relies on them.
- [ ] Review Billing and Cost Management after usage updates. Stopped instances can retain billable storage. The production diagram does not require provisioning an ALB, Redis or NAT gateway.

## 11 Interview practice

Try answering aloud before opening each group.

<details>
<summary>1–5 · Routing decisions</summary>

| # | Question | Short answer |
|---|---|---|
| 1 | Why put NGINX in front of two servers? | One entry point can route traffic and retry eligible failures. A single proxy is still a failure point. |
| 2 | How do forward and reverse proxies differ? | A forward proxy represents clients. A reverse proxy represents origin servers. |
| 3 | Can a TCP balancer use `/orders` to choose a target? | A pure transport balancer lacks HTTP path awareness. Use a Layer 7 listener. |
| 4 | Why can equal requests produce unequal CPU? | One request can perform much more work. Compare duration, queue depth and resource use. |
| 5 | Does weight 3 guarantee three consecutive requests? | No. It gives relative preference over many eligible selections. |

</details>

<details>
<summary>6–10 · State, failures and retries</summary>

| # | Question | Short answer |
|---|---|---|
| 6 | When might least connections outperform round robin? | When durations differ and active connections approximate current load. |
| 7 | Why can IP hash overwhelm one peer? | NAT and shared IPv4 prefixes make many clients look alike. |
| 8 | Why does the app return a private address? | NGINX opens a new connection to the backend’s VPC address. The servlet reports that socket’s local endpoint. |
| 9 | How can HTTP 200 hide a failed backend? | One attempt failed, then a different upstream succeeded. Inspect the upstream status list. |
| 10 | Why avoid replaying a timed-out payment automatically? | The first attempt may already have committed. Use an idempotency key and durable outcome tracking. |

</details>

<details>
<summary>11–15 · Operations and scaling</summary>

| # | Question | Short answer |
|---|---|---|
| 11 | Is passive failure detection enough for an idle backend? | No traffic means no observations. Active probes can detect failures before the next request. |
| 12 | What does upstream keepalive limit? | Cached idle connections per worker. It does not cap all active backend connections. |
| 13 | How do you remove the proxy failure point? | Use a managed multi-AZ ALB or multiple NGINX instances with an independent, highly available traffic entry point. |
| 14 | Why might two servers show unchanged throughput? | Fixed user pacing, a network bottleneck or a saturated shared dependency can limit completions. |
| 15 | How do you verify a safe rolling release? | Maintain spare capacity, test readiness, shift traffic gradually, watch tail latency and errors, drain old peers and rehearse rollback. |

</details>

## Sources and verification

### Medium walkthroughs

- [Launch an Amazon EC2 instance with screenshots · Achuthancareers](https://medium.com/@achuthancareers/launch-an-amazon-ec2-instance-step-by-step-screenshots-b1ce4a7705f2)
- [Setting up NGINX on EC2 to distribute traffic · Merdi Lukongo](https://medium.com/@merdi_lukongo/setting-up-a-load-balancer-with-nginx-on-ec2-to-distribute-traffic-77ff9e9010d4)
- [Spring Boot as a systemd service on EC2 · Davy De Waele](https://medium.com/spring-boot-tips/running-your-sprint-boot-app-on-ec2-9115a67e6883)

Use the articles for extra examples. Keep this guide’s restricted inbound rules, Amazon Linux commands and JAR names together.

### Official references

| Topic | Documentation |
|---|---|
| EC2 | [Launch and connect](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) · [SSH and SCP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) · [Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |
| Java | [Corretto 21 for Amazon Linux](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/amazon-linux-install.html) · [Spring Boot guide](https://spring.io/guides/gs/spring-boot/) |
| NGINX | [Upstream algorithms](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) · [Proxy directives](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) · [Health checks](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-health-check/) |
| Performance | [k6 options](https://grafana.com/docs/k6/latest/using-k6/k6-options/reference/) · [EC2 monitoring intervals](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/manage-detailed-monitoring.html) |
| Production | [Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) · [EC2 Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |

**Verification boundary** · The local exercise uses Java 21, Spring Boot 3.4.3 from available libraries, two JVMs, NGINX Open Source 1.26.3 and k6 1.6.1. The JAR example pins Spring Boot 3.5.14. Its Maven build, the Amazon Linux installation, live security groups, CloudWatch and the three-instance AWS deployment need verification on your account. The systemd unit passed a syntax check. The production architecture is a design exercise.
