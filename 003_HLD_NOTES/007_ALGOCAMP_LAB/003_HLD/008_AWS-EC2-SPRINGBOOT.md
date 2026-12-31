# AWS from scratch · Deploy a Spring Boot API on EC2

| Understand AWS | Build the lab | Operate it |
|---|---|---|
| [1. Regions, zones and data centers](#1-regions-zones-and-data-centers) | [4. Build the API locally](#4-build-the-api-locally) | [8. Test and recover](#8-test-and-recover) |
| [2. Service selection](#2-service-selection) | [5. Launch EC2](#5-launch-ec2) | [9. From manual deployment to CI/CD](#9-from-manual-deployment-to-cicd) |
| [3. Lab architecture](#3-lab-architecture) | [6. Connect and upload](#6-connect-and-upload) · [7. Run with systemd](#7-run-with-systemd) | [10. Clean up](#10-clean-up) · [Reading](#reading) |

**Your first AWS deployment** · Run an Orders API on one EC2 instance and request order 42 from your laptop.

| You send | You get back |
|---|---|
| `GET /health` | **200** · `UP` |
| `GET /orders/42` | **200** · `{"id":42,"status":"PAID"}` |
| `GET /orders/43` | **404** · No matching route |

**Hands-on route** · Start at [Build locally](#4-build-the-api-locally). Open the code panels as you go. Finish with [cleanup](#10-clean-up) to avoid ongoing charges.

## 1 Regions, zones and data centers

A shop in Bucharest needs an API that can keep serving orders if one zone goes offline. Here is a two-zone design in Frankfurt.

```mermaid
flowchart TD
    subgraph R["Region · Frankfurt · eu-central-1"]
        subgraph V["VPC · one regional network"]
            L["Application Load Balancer"]
            subgraph A["AZ A · one or more data centers"]
                S["Subnet A"] --> X["EC2 · Orders API"]
            end
            subgraph B["AZ B · one or more data centers"]
                T["Subnet B"] --> Y["EC2 · Orders API"]
            end
            L -->|Healthy| S
            L -->|Healthy| T
        end
    end
```

| If this happens | What the customer sees |
|---|---|
| Both zones healthy | Either instance can answer. |
| Zone A fails | B can serve requests if it has enough capacity and its dependencies are available. |
| The Region fails | Both instances are affected. Recovery needs a separate plan. |

> **Lab scope** · One instance in one zone. If it stops, the API goes offline.

<details>
<summary>Reference · Region, AZ, data center, VPC and subnet</summary>

| Term | Simple meaning | Decision you make |
|---|---|---|
| Region | A geographic area containing multiple Availability Zones | Choose where the workload runs. Compare latency, data location, service availability and price. |
| Availability Zone (AZ) | One or more separate data centers with independent infrastructure within a Region | Choose subnets in different AZs when the service needs to survive a zone outage. |
| Data center | A facility containing physical servers, storage and network equipment | AWS manages the facility. For ordinary EC2 launches you choose a subnet, not a building. |
| VPC | Your logically isolated network in a Region | Plan address ranges, routes and connectivity. |
| Subnet | A range of IP addresses inside one AZ | Place each EC2 network interface in a subnet. |

</details>

## 2 Service selection

### Where should the Orders API run?

```mermaid
flowchart TD
    Q{"What will you deploy?"}
    Q -->|Java JAR| E["EC2 · manage the VM"]
    Q -->|Container| C["ECS · schedule tasks"]
    Q -->|Event handler| L["Lambda · run a function"]
    C --> H{"Who manages the hosts?"}
    H -->|Your team| I["EC2 capacity"]
    H -->|AWS| F["Fargate"]
    R["ECR · image registry"] -.-> C
```

**For this lab, choose EC2.** You install Java, upload a JAR and manage the process yourself.

<details>
<summary>Compare · EC2, ECS, Fargate, Lambda and Auto Scaling</summary>

| Service | What you provide | When to choose it |
|---|---|---|
| EC2 | A virtual machine configuration, OS setup and application | Learn Linux deployment or control the host |
| ECS | A container image and task definition | Run and replace containers as a managed service |
| Fargate | CPU and memory settings for tasks or pods | Run ECS tasks or EKS pods without managing worker instances |
| ECR | Container images | Store a versioned Docker image for deployment |
| Lambda | A function and trigger | Process a short event such as an uploaded invoice |
| EC2 Auto Scaling | Launch template and capacity rules | Replace unhealthy instances and adjust capacity |

| Same Orders API | EC2 lab | ECS on Fargate |
|---|---|---|
| Package | Executable JAR | Container image pushed to ECR |
| Runtime | Java installed on the instance | Java included in the image |
| Keep it running | systemd restarts a failed process | ECS service maintains desired task count |
| Release | Replace JAR and restart | Deploy a new task definition revision |
| Host maintenance | Your responsibility | AWS manages the underlying hosts |

</details>

### Where should order data go?

```mermaid
flowchart TD
    A{"What needs storing?"}
    A -->|Files| B{"How will you access them?"}
    A -->|Records| C{"How will you query them?"}
    B -->|Invoice by key| S["S3 · objects"]
    B -->|Server disk| E["EBS · blocks"]
    B -->|Shared path| F["EFS · files"]
    C -->|SQL transactions| R["RDS · MySQL"]
    C -->|Known key| D["DynamoDB"]
```

**For this lab, use EBS.** The server disk holds your JAR. The sample order lives in code.

<details>
<summary>Reference · Storage and database services</summary>

| Service | Model | Orders example |
|---|---|---|
| S3 | Objects in buckets, accessed by key | Invoices, exports and release artifacts |
| EBS | Block device attached to EC2 in the same AZ | Root disk, installed JAR and local files |
| EFS | Shared network file system | Several Linux instances need the same file paths |
| S3 Glacier storage classes | Archive tiers for S3 objects | Historical reports with suitable retrieval times |
| RDS for MySQL | Managed relational database | Orders, payments and transactions |
| DynamoDB | Managed key-value and document database | Order lookups with known access patterns |

</details>

### What controls access?

```mermaid
flowchart TD
    A["Laptop"] --> N{"Network rules allow SSH?"}
    N -->|No| X["Connection blocked"]
    N -->|Yes| K{"Correct private key?"}
    K -->|No| D["Login denied"]
    K -->|Yes| E["EC2 shell"]
    E -.->|Optional AWS API call| I{"IAM role allows action?"}
    I -->|Yes| S["Read invoice from S3"]
    I -->|No| Z["Access denied"]
```

| Question | Look here |
|---|---|
| Can my laptop reach the server? | Routes, security group and network ACL |
| Can I sign in to Linux? | SSH key and `ec2-user` |
| Can the server call AWS services? | IAM role and applicable permissions |
| Can a customer read order 42? | Application authorization. This lab uses invented data only. |

<details>
<summary>Networking · VPC, gateways, load balancers, DNS and CloudFront</summary>

| Service or feature | Job |
|---|---|
| VPC and subnets | Organize the network and place resources |
| Route table | Choose where traffic for a destination goes |
| Internet gateway | Connect a VPC to the internet. Public IPv4 access also needs a public address, a route and allowed traffic. |
| NAT gateway | Give private IPv4 workloads outbound connectivity without accepting unsolicited inbound connections |
| Application Load Balancer (ALB) | Route HTTP or HTTPS requests by host or path to healthy targets |
| Network Load Balancer (NLB) | Distribute transport-level traffic such as TCP or UDP |
| Route 53 | Resolve names such as `api.example.com` |
| CloudFront | Serve content through edge locations and cache eligible responses |

</details>

<details>
<summary>Security · IAM, security groups, NACLs, encryption and WAF</summary>

| Control | Example |
|---|---|
| IAM policies and roles | Give an EC2 role permission to read one S3 prefix without embedding AWS keys |
| Security group | Stateful firewall for network interfaces. Allow SSH only from your current public IP. |
| Network ACL | Stateless subnet rules. Both directions must permit the flow. |
| KMS | Manage encryption keys for supported services such as EBS and S3 |
| Secrets Manager | Store database passwords and support rotation |
| Certificate Manager (ACM) | Supply a TLS certificate for an HTTPS load balancer |
| AWS WAF | Filter unwanted HTTP requests at supported entry points |

</details>

<details>
<summary>Management and CI/CD · Monitoring, audit, cost and deployment tools</summary>

| Service | Question it answers |
|---|---|
| CloudWatch | Is CPU high? Are alarms firing? What do the collected logs show? |
| CloudTrail | Which identity changed this security group? |
| Systems Manager | How can I manage instances or connect through Session Manager with the required permissions and connectivity? |
| CloudFormation | How can I recreate infrastructure from a template? |
| AWS Budgets and Cost Explorer | Am I exceeding a budget, and which services contribute to spend? |
| CodePipeline | Which release stage runs next? |
| CodeBuild | Where will Maven compile, test and package the JAR? |
| CodeDeploy | How will a revision reach EC2 and run deployment hooks? |

</details>

## 3 Lab architecture

```mermaid
flowchart TD
    subgraph PC["Windows laptop"]
        M["Maven build"] --> J["orders.jar"]
        C["curl · 127.0.0.1:18080"]
    end
    subgraph VM["Amazon Linux 2023 · EC2"]
        S["SSH server · TCP 22"]
        F["/opt/orders/orders.jar"]
        D["systemd"] --> P["Spring Boot · 127.0.0.1:8080"]
        F --> P
    end
    J -->|SCP| S
    S -->|Install file| F
    C -->|SSH tunnel| S
    S -->|Forward locally| P
```

| Port | Location | Access |
|---|---|---|
| 22 | EC2 | Your public IPv4 address only |
| 8080 | EC2 loopback | Accessible from the instance itself |
| 18080 | Laptop loopback | Local end of the SSH tunnel |

**Follow the two paths** · SCP copies the JAR once per release. The SSH tunnel carries each HTTP request. Keep port 8080 private.

## 4 Build the API locally

| Window | Job |
|---|---|
| CMD A | Build, upload, sign in and open the tunnel |
| CMD B | Run cURL from Windows |
| EC2 shell | Run Linux commands after SSH login |

Use JDK 21, Maven 3.9, Windows OpenSSH Client and cURL.

### Step 1 · Check tools and create the project

```cmd
java -version
mvn -version
ssh -V
where scp
curl.exe --version
mkdir aws-orders
cd aws-orders
mkdir src\main\java\demo
```

Confirm Maven reports Java 21. Keep both CMD windows in the `aws-orders` folder.

<details>
<summary>Step 2 · Create pom.xml in the project root</summary>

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
    <artifactId>orders</artifactId>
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
        <finalName>orders</finalName>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

The build fixes the output name to `target/orders.jar`. The example pins a Spring Boot release for repeatability. Check support and updates before a real deployment.

</details>

<details>
<summary>Step 3 · Create src/main/java/demo/OrdersApplication.java</summary>

```java
package demo;

import java.util.Map;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class OrdersApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrdersApplication.class, args);
    }

    @GetMapping("/health")
    public String health() {
        return "UP";
    }

    @GetMapping("/orders/42")
    public Map<String, Object> order() {
        return Map.of("id", 42, "status", "PAID");
    }
}
```

</details>

### Step 4 · Package and run in CMD A

```cmd
mvn clean package
java -jar target\orders.jar --server.address=127.0.0.1
```

Wait for `Started OrdersApplication`. In CMD B run the following.

```cmd
curl.exe -i http://127.0.0.1:8080/health
curl.exe -i http://127.0.0.1:8080/orders/42
curl.exe -i http://127.0.0.1:8080/orders/43
```

| Request | Expected result | Why |
|---|---|---|
| `/health` | 200 and `UP` | The process answers HTTP |
| `/orders/42` | 200 and `{"id":42,"status":"PAID"}` | A fixed example order |
| `/orders/43` | 404 | No matching route exists |

**Checkpoint** · Confirm 200, 200 and 404. Stop the local app with **Ctrl+C** in CMD A before launching EC2.

## 5 Launch EC2

- [ ] Use an authorized account with MFA. Avoid routine root-user access.
- [ ] Check credits and prices for [EC2](https://aws.amazon.com/ec2/pricing/on-demand/), [EBS](https://aws.amazon.com/ebs/pricing/) and [public IPv4](https://aws.amazon.com/vpc/pricing/).
- [ ] Set a cleanup reminder. Budget alerts do not cap charges.

### Step 1 · Choose the machine

1. Open the [EC2 console](https://console.aws.amazon.com/ec2/). Choose your Region.
2. Select **Instances → Launch instances**.
3. Use the settings below. If a choice is unavailable, check your Region and permissions.

| Field | Lab value | Reason |
|---|---|---|
| Name | `orders-lab` | Easy to find during cleanup |
| AMI | Amazon Linux 2023, x86_64, published by Amazon | Matches the Java and Linux commands |
| Instance type | `t3.micro` if available and acceptable for your budget | Small demo VM. Build on your laptop to conserve RAM. |
| Key pair | Create `orders-lab`, RSA, `.pem` | Windows OpenSSH login |
| Storage | One encrypted gp3 root volume, 8 GiB or AMI minimum | Check **Delete on termination** for this disposable disk |
| IAM instance profile | None for this lab | The sample calls no AWS APIs |
| Number of instances | 1 | Avoid duplicate charges |

Download `orders-lab.pem` once. Keep it private, outside your project and out of Git. This guide assumes it is in your Windows Downloads folder.

### Step 2 · Configure the network

Choose **Network settings → Edit**.

```mermaid
flowchart TD
    A["Laptop · current public IP"] --> G["Internet gateway"]
    G --> Q{"Security group inbound rule"}
        Q -->|My IP on TCP 22| E["EC2 · SSH"]
        Q -->|Direct TCP 8080| B["Blocked"]
        Q -->|Other sources| B

```

| Field | Set or verify |
|---|---|
| Network | Default VPC and public subnet if available |
| Auto-assign public IP | Enable |
| Subnet route | `0.0.0.0/0` to an attached internet gateway |
| New security group | `orders-lab-sg` |
| Only inbound rule | SSH · TCP 22 · **My IP** using your actual IPv4 address with `/32` |
| HTTP and HTTPS inbound | Leave unchecked |
| Outbound | Allow package downloads |

<details>
<summary>If there is no default VPC</summary>

If the account has no default VPC, use an approved public subnet or follow [AWS instructions for a default VPC](https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html). Avoid changing a shared network for the exercise.

</details>

### Step 3 · Confirm readiness

Select **Launch instance** after reviewing the cost summary.

| Before continuing | Save for later |
|---|---|
| Instance is **Running** and status checks pass | Region, instance ID and public IPv4 address |

**Screenshot walkthrough** · [Launch an Amazon EC2 instance — Achuthancareers on Medium](https://medium.com/@achuthancareers/launch-an-amazon-ec2-instance-step-by-step-screenshots-b1ce4a7705f2). Use the restricted SSH rule above if the screenshots show different settings.

## 6 Connect and upload

| Direction | Tool | Result |
|---|---|---|
| Laptop → EC2 | `ssh` | Open a remote shell |
| Laptop → EC2 | `scp` | Upload `orders.jar` |
| EC2 → laptop | `exit` | Return to your local prompt |

### Step 1 · Prepare the key and sign in

In **CMD A**, replace `PUBLIC_IP` with the actual address. Run the two `set` lines again in any fresh CMD window that needs SSH or SCP.

```cmd
set "HOST=PUBLIC_IP"
set "KEY=%USERPROFILE%\Downloads\orders-lab.pem"
dir "%KEY%"
ssh -i "%KEY%" ec2-user@%HOST%
```

**First connection** · Verify the host fingerprint before accepting it.

1. Select the instance in EC2. Open **Actions → Monitor and troubleshoot → Get system log**.
2. Find `BEGIN SSH HOST KEY FINGERPRINTS` and compare the matching algorithm.
3. If you cannot verify a match, stop and check the [instance identity](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs-general.html).

### Step 2 · Install Java on EC2

```sh
whoami
cat /etc/os-release
sudo dnf install -y java-21-amazon-corretto-headless
java -version
command -v java
exit
```

**Check** · Expect `ec2-user`, Amazon Linux 2023, Java 21 and `/usr/bin/java`. The final `exit` returns to Windows.

### Step 3 · Upload from CMD A

```cmd
scp -i "%KEY%" target\orders.jar ec2-user@%HOST%:/home/ec2-user/orders.jar
ssh -i "%KEY%" ec2-user@%HOST%
```

On **EC2**, run the JAR once in the foreground.

```sh
ls -lh /home/ec2-user/orders.jar
java -Xmx256m -jar /home/ec2-user/orders.jar --server.address=127.0.0.1
```

Wait for startup, then press **Ctrl+C**. Stay connected. This first run separates application errors from service configuration errors.

## 7 Run with systemd

```mermaid
flowchart TD
    B["EC2 boots"] --> S["systemd starts orders"]
    S --> J["Java process"]
    J -->|Healthy| H["GET /health · 200"]
    J -->|Unexpected failure| R["Wait 5 seconds"]
    R --> S
    J -->|Manual stop| X["Stays stopped"]
```

### Step 1 · Install the JAR under a dedicated account

On **EC2**, create the account once. The service can read the application file. Only an administrator can replace it.

```sh
sudo useradd --system --no-create-home --shell /sbin/nologin orders
sudo install -d -o root -g root -m 755 /opt/orders
sudo install -o root -g root -m 644 /home/ec2-user/orders.jar /opt/orders/orders.jar
sudo nano /etc/systemd/system/orders.service
```

If `nano` is missing, install it with `sudo dnf install -y nano`. Paste the following unit and save with **Ctrl+O**, **Enter**, then **Ctrl+X**.

<details>
<summary>Paste into /etc/systemd/system/orders.service</summary>

```ini
[Unit]
Description=Orders API
After=network.target

[Service]
User=orders
WorkingDirectory=/opt/orders
ExecStart=/usr/bin/java -Xmx256m -jar /opt/orders/orders.jar --server.address=127.0.0.1 --server.port=8080
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

</details>

### Step 2 · Start and inspect on EC2

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now orders
sudo systemctl status orders --no-pager
sudo journalctl -u orders -n 30 --no-pager
curl -i http://127.0.0.1:8080/health
```

Expect `active (running)` and HTTP 200 after startup. If cURL runs too early, wait for the startup log and retry. Type `exit` to close SSH.

**Medium walkthrough** · [Davy De Waele’s Spring Boot and systemd guide for EC2](https://medium.com/spring-boot-tips/running-your-sprint-boot-app-on-ec2-9115a67e6883). It uses a different executable JAR setup. Keep the `java -jar` service command above for this Maven project.

## 8 Test and recover

### Step 1 · Reach the remote app from Windows

In **CMD A**, open the tunnel. A quiet terminal is expected. Leave it open.

```cmd
ssh -i "%KEY%" -o ExitOnForwardFailure=yes -N -L 127.0.0.1:18080:127.0.0.1:8080 ec2-user@%HOST%
```

In **CMD B** run the same three checks against port **18080**.

```cmd
curl.exe -i http://127.0.0.1:18080/health
curl.exe -i http://127.0.0.1:18080/orders/42
curl.exe -i http://127.0.0.1:18080/orders/43
```

**Checkpoint** · Expect the same 200, 200 and 404 results through port 18080. Your EC2 service survived closing the original SSH session.

### Step 2 · Break and recover

Keep the tunnel open. In a third CMD window repeat the `HOST` and `KEY` assignments from section 6, then connect with `ssh -i "%KEY%" ec2-user@%HOST%`.

| Step | Where | Command | Expected result |
|---|---|---|---|
| 1 | EC2 | `sudo systemctl stop orders` | Intentional stop |
| 2 | CMD B | `curl.exe -i http://127.0.0.1:18080/health` | Request fails |
| 3 | EC2 | `sudo systemctl start orders` | Process starts |
| 4 | CMD B | Retry the health check after startup | HTTP 200 |
| 5 | EC2 | `sudo journalctl -u orders -n 30 --no-pager` | Stop and start events |

An intentional stop stays stopped. `Restart=on-failure` handles unexpected failures.

<details>
<summary>Optional · Deploy a second version and roll back</summary>

Change `PAID` to `SHIPPED` in the local Java file. In a local CMD with `KEY` and `HOST` set, rebuild and upload.

```cmd
mvn clean package
scp -i "%KEY%" target\orders.jar ec2-user@%HOST%:/home/ec2-user/orders-v2.jar
```

On EC2 keep the previous version and move the staged file into place on the same filesystem.

```sh
sudo cp /opt/orders/orders.jar /opt/orders/previous.jar
sudo install -m 644 /home/ec2-user/orders-v2.jar /opt/orders/next.jar
sudo mv /opt/orders/next.jar /opt/orders/orders.jar
sudo systemctl restart orders
```

After startup check `/orders/42` through the tunnel. Expect `SHIPPED`. Restore the previous version for practice.

```sh
sudo mv /opt/orders/previous.jar /opt/orders/orders.jar
sudo systemctl restart orders
```

Verify `PAID` again. A restart on one EC2 instance creates downtime.

</details>

### Troubleshooting

```mermaid
flowchart TD
    A{"Can you sign in over SSH?"}
    A -->|Timeout| B["Check IP, route and TCP 22"]
    A -->|Permission denied| C["Check user and PEM"]
    A -->|Yes| D{"Does EC2 answer on 8080?"}
    D -->|No| E["Inspect systemd and logs"]
    D -->|Yes| F["Check tunnel and local port 18080"]
```

<details>
<summary>Symptoms and fixes</summary>

| Symptom | First check |
|---|---|
| SSH times out | Public IPv4, internet gateway route, instance state and current My IP rule. A VPN can change the address. |
| Permission denied (publickey) | Use `ec2-user`, the matching PEM and Windows file permissions restricted to your account. |
| Port 18080 already in use | Change only the local tunnel port and matching local cURL URLs. |
| Tunnel connects but cURL fails | Try the health URL directly on EC2. Check `systemctl status orders` and the journal. |
| Process exits immediately | Check Java 21, port conflicts, permissions, memory and the exact JAR path. |
| Public IP changed after stop/start | Update `HOST` and verify the host fingerprint again. |

</details>

## 9 From manual deployment to CI/CD

**Design exercise** · This is how the manual release could become a pipeline.

```mermaid
flowchart TD
    G["GitHub push"] --> P["CodePipeline via CodeConnections"]
    P --> B["CodeBuild · mvn clean verify"]
    B --> T{"Tests pass?"}
    T -->|No| X["Stop and inspect logs"]
    T -->|Yes| S["S3 · versioned release bundle"]
    S --> D["CodeDeploy · EC2"]
    D --> H{"Health check passes?"}
    H -->|Yes| A["Keep release"]
    H -->|No| R["Roll back if configured"]
```

| Practice | Release decision |
|---|---|
| Continuous integration | Build and test every change |
| Continuous delivery | Prepare a release, optionally wait for approval |
| Continuous deployment | Automatically release passing changes |

<details>
<summary>Map each manual command to a pipeline stage</summary>

| Manual lab step | Automated equivalent |
|---|---|
| Run cURL checks | Add HTTP integration tests for 200, 200 and 404. The sample Maven project starts with no test classes. |
| Build and upload | CodeBuild produces the JAR. Package it with `appspec.yml` and deployment scripts. |
| Replace and restart | Install the CodeDeploy agent, configure roles and use deployment hooks to install the JAR and restart systemd. |
| Confirm health | A validation hook retries `/health` locally and fails the deployment if it never returns 200. |
| Restore the previous JAR | Enable rollback on failed deployments or selected CloudWatch alarms. Test it before relying on it. |

</details>

<details>
<summary>Production changes · HTTPS, multiple zones and monitoring</summary>

**Before serving real users** · Put an HTTPS ALB in public subnets across two AZs. Use an Auto Scaling group in private subnets. Let only the ALB security group reach the app port. The app must then listen on a reachable private interface, since the current loopback binding only supports local access.

Use IAM roles, authentication, durable storage, centralized logs and monitoring. EC2 does not automatically ship the application journal to CloudWatch. This section is a design exercise. The lab creates no pipeline.

</details>

## 10 Clean up

```mermaid
flowchart TD
    A{"Finished with the lab?"}
    A -->|Resume later| S["Stop instance"]
    S --> D["Retained storage can still cost money"]
    D --> R["Start later and recheck public IP"]
    A -->|Finished| B["Save anything you need"]
    B --> T["Terminate · irreversible"]
    T --> V["Check disks, snapshots and addresses"]
```

- [ ] Close the tunnel with **Ctrl+C**. Exit any remaining SSH sessions.
- [ ] In the correct Region, select only your disposable `orders-lab` instance. Confirm the instance ID. Copy any data you want to keep.
- [ ] Choose **Instance state → Terminate (delete) instance** if you are finished. Termination is irreversible.
- [ ] Check **Volumes** for retained EBS disks, **Snapshots** for any backups you made and **Elastic IPs** for any addresses you allocated. Remove only unused lab resources.
- [ ] Delete the lab security group and key pair if no longer used. Remove the local PEM only after confirming nothing else depends on it.
- [ ] Review Billing and Cost Management later. Usage reporting can be delayed.

<details>
<summary>What can still cost money?</summary>

**Stopping vs terminating** · A stopped on-demand EC2 instance stops incurring instance compute charges. Retained EBS storage and other billable resources can still cost money. A stop/start can change an automatically assigned public IPv4 address.

</details>

## Reading

| Topic | Resource |
|---|---|
| Medium · EC2 screenshots | [Launch an Amazon EC2 instance](https://medium.com/@achuthancareers/launch-an-amazon-ec2-instance-step-by-step-screenshots-b1ce4a7705f2) |
| Medium · Spring Boot service | [Run a Spring Boot app on EC2 with systemd](https://medium.com/spring-boot-tips/running-your-sprint-boot-app-on-ec2-9115a67e6883) |
| AWS foundation | [Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions-availability-zones.html) · [AWS services by category](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html) |
| Launch and connect | [EC2 getting started](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) · [SSH and SCP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) |
| Java | [Install Corretto 21](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/amazon-linux-install.html) · [Spring Boot getting started](https://spring.io/guides/gs/spring-boot/) |
| Next project | [AWS CodePipeline to EC2 tutorial](https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-ec2-deploy.html) |

<details>
<summary>What was tested?</summary>

**Verification** · The Java class returned 200, 200 and 404 locally with Java 21 and the available Spring Boot 3.4.3 libraries. The Maven example pins 3.5.14. Its dependencies were unavailable offline. The systemd unit passed a local syntax check. The packaged JAR, live AWS deployment and CI/CD pipeline were not run.

</details>

