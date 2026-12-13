# 08 · Application Load Balancer (ALB)

> ⬅️ Previous [07 · Auto Scaling Group](07-aws-auto-scaling-group.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [09 · Elastic Block Store](09-aws-elastic-block-store.md)

---

## Table of Contents

1. [Recap and the problems with ASG alone](#recap-and-the-problems-with-asg-alone)
2. [Enter the Application Load Balancer](#enter-the-application-load-balancer)
3. [Target group](#target-group)
4. [How a request flows through the ALB](#how-a-request-flows-through-the-alb)
5. [Architecture you'll build](#architecture-youll-build)
6. [Hands-on](#hands-on)
   1. [Network (VPC, subnets, route tables)](#step-1--set-up-the-network)
   2. [Security groups (ALB and EC2)](#step-2--security-groups-for-alb-and-private-ec2)
   3. [Launch template (new version)](#step-3--update-the-launch-template)
   4. [Target group](#step-4--create-the-target-group)
   5. [Application Load Balancer](#step-5--create-the-alb-in-the-public-subnets)
   6. [Auto Scaling Group in the private subnets](#step-6--create-the-asg-in-the-private-subnets)
   7. [Verify](#step-7--verify)
7. [Listener rules: path-based and host-based routing](#listener-rules-path-based-and-host-based-routing)
8. [Extra: ALB vs NLB vs GWLB, HTTPS, stickiness](#extra-good-to-know)
9. [Quick revision](#quick-revision)

---

## Recap and the problems with ASG alone

So far you have:

```
EC2 ──► Launch Template (custom AMI, vCPU/RAM, security group …)
          ──► Auto Scaling Group (desired/min/max, scaling policy, AZs …)
                 ──► EC2  EC2  …  EC2
```

![EC2 → Launch Template → Auto Scaling Group → many EC2](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/diagram-001.png)

But **users** still have problems reaching these instances:

### 1. Multiple instances have multiple IPs

| Instance | URL |
|---|---|
| EC2 1 | `http://13.x.x.x:8080/` |
| EC2 2 | `http://3.x.x.x:8080/` |
| EC2 3 | `http://15.x.x.x:8080/` |

**Which IP should a user access?** That's not practical. Users shouldn't know your backend server IPs.

### 2. IPs change during replacement

When the ASG terminates an unhealthy instance and launches a replacement, the new instance may get a **new public IP**. Users who were using the old IP find the application **broken**.

### 3. No intelligent traffic distribution

Without a load balancer, **one instance may get too much traffic while another sits idle**. And users shouldn't be the ones deciding which instance gets a request.

---

## Enter the Application Load Balancer

An **ALB** gives users **one stable DNS name** (e.g. `alb-demo-1313453882.ap-south-1.elb.amazonaws.com`) and **spreads requests across the healthy instances** behind it.

```
Users ──HTTP:80──► Application Load Balancer ──HTTP:8080──► Target Group (EC2, EC2, … EC2)
                                                                 ▲
                         Auto Scaling Group ── manages (add/remove) EC2s
                                            └─ also registers them with the target group
```

![ALB → target group ← ASG registers instances](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/diagram-008.png)

- The ALB works at **Layer 7 (HTTP/HTTPS)**. It understands URLs, headers, hosts and methods, so it can route smartly.
- It's **fully managed** and **highly available**: AWS runs ALB nodes in every AZ/subnet you select.
- It **health-checks** targets and **only sends traffic to healthy ones**.

---

## Target group

> A **target group** is just a **logical group of EC2 instances (targets)** that the load balancer uses to decide **which healthy instance should receive a request**.

- **It's not a server.**
- It's an **AWS-managed object that holds a list of targets**, so think of it as **configuration**.
- It defines the **protocol and port** the ALB uses to talk to targets (e.g. HTTP:8080) and the **health check** settings.
- Targets can be **instances**, **IP addresses**, **Lambda functions** or another **ALB**.
- The **ASG automatically registers and deregisters** its instances in the target group.

---

## How a request flows through the ALB

![Sequence: user → ALB (rules) → target group (healthy targets) → EC2 → response](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/diagram-007.png)

1. The **user** sends an **HTTP request on port 80** to the ALB's DNS name.
2. The **ALB** runs its **listener rules**, e.g. "path `/order/*` goes to target group X".
3. The ALB **fetches the healthy target list** from that target group.
4. It **forwards the request to a healthy EC2 instance on port 8080**.
5. **Spring Boot** sends the response back to the ALB.
6. The ALB returns the **response to the browser**.

---

## Architecture you'll build

1. **2 AZs** for reliability: the app should keep working even if one AZ goes down.
2. **In each AZ, a public and a private subnet:**
   1. **Public subnet** → holds the **Application Load Balancer** (and NAT Gateways, if any).
   2. **Private subnet** → holds the **EC2 instances**.
3. **Route tables:**
   1. Public subnet → **public route table** (talks to the internet directly via the IGW).
   2. Private subnet → **private route table** (no one on the internet can reach these instances directly; outbound access only via a NAT Gateway, if you add one).
4. **Security groups:**
   1. **ALB SG:** inbound **HTTP 80 from `0.0.0.0/0`**; outbound unrestricted.
   2. **EC2 SG:** inbound **8080 only from the ALB SG**; outbound all.
5. **Target group** in the VPC.
6. **Auto Scaling Group** in the VPC (private subnets).

![Full architecture: 2 AZs, public subnets with ALB, private subnets with EC2 from ASG, target group, IGW](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/stitch-architecture.png)

---

## Hands-on

### Step 1 – Set up the network

**VPC → Create VPC → "VPC and more"** builds everything in one go:

![VPC settings – VPC and more, name ALB-ASG-DEMO-VPC, 10.0.0.0/16](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-002.png)

- **Number of AZs:** 2
- **Public subnets:** 2
- **Private subnets:** 2
- **NAT gateways:** **None**. The EC2 instances don't need to reach the internet, because the custom AMI already contains Java and the app.
- **VPC endpoints:** None

![2 AZs, 2 public, 2 private subnets, no NAT gateway](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-003.png)

The preview shows the VPC, 4 subnets, route tables and IGW:

![VPC preview – subnets, route tables, IGW](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-004.png)

### Step 2 – Security groups for ALB and private EC2

Why create security groups **first**? Because the **launch template needs the EC2 security group**, so that every instance the ASG creates automatically gets it.

| Security group | Inbound | Outbound |
|---|---|---|
| **`alb-sg`** (ALB) | HTTP **80** from **`0.0.0.0/0`** (anyone on the internet) | All traffic |
| **`private-ec2-sg`** (EC2) | Custom TCP **8080** from **source = `alb-sg`** (only the ALB) | All traffic |

**1. Create the ALB security group:** VPC → Security groups → Create security group. This lets users reach the ALB on port 80.

![alb-sg – inbound HTTP 80 from anywhere](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-005.png)

**2. Create the private EC2 security group.** This allows the ALB to connect inbound to EC2 on port 8080.

![private-ec2-sg – inbound 8080 from alb-sg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-006.png)

> 💡 **Note the source:** it's the **ALB's security group**, not an IP range. Only traffic coming from resources that have `alb-sg` is allowed, so nobody can bypass the load balancer to hit EC2 directly.

### Step 3 – Update the launch template

You already know how to create a launch template ([07 · ASG](07-aws-auto-scaling-group.md#step-4--create-a-launch-template)). Here you **modify the existing one**: **Actions → Modify template (Create new version)**.

![Launch templates – Actions → Modify template (Create new version)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-007.png)

The only change: choose the **new `private-ec2-sg`** security group, so instances only accept traffic from the ALB.

![Modify template – source template, AMI myapp-ami-v1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-008.png)

![Network settings – subnet not included, security group private-ec2-sg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-009.png)

> ⚠️ Every time you modify a launch template, a **new version** is created (the **latest version** changes, but the **default version** may not). **Make sure the ASG uses the updated version.**

![Launch template – default version vs latest version](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-010.png)

### Step 4 – Create the target group

Create the target group **before** the ALB and ASG, so you can attach it to both.

**EC2 → Target Groups → Create target group**

| Setting | Value |
|---|---|
| Target type | **Instances** |
| Target group name | `alb-tg` |
| Protocol : Port | **HTTP : 8080**, the protocol and default port the ALB uses to talk to targets |
| IP address type | IPv4 |
| VPC | The VPC this target group belongs to (`ALB-ASG-DEMO-VPC`) |
| Protocol version | HTTP1 |
| Health check path | The health endpoint of your app, e.g. `/`, `/health` or `/actuator/health` |

![Create target group – Instances, alb-tg, HTTP 8080](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-011.png)

![IP type, VPC, protocol version](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-012.png)

![Health checks – protocol and path](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-013.png)

**You don't need to add EC2 instances manually.** The ASG will register them.

![Register targets – skip, ASG will do it](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-014.png)

Review and click **Create**.

![Review and create](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-015.png)

![Target group created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-016.png)

### Step 5 – Create the ALB in the public subnets

**EC2 → Load Balancers → Create load balancer → Application Load Balancer**

![Create Application Load Balancer – name, internet-facing, IPv4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-017.png)

| Setting | Value |
|---|---|
| Name | `alb-demo` |
| Scheme | **Internet-facing** |
| VPC | `ALB-ASG-DEMO-VPC` |
| Mappings | **2 AZs → the public subnet in each**, for reliability |
| Security group | **`alb-sg`** |
| Listener | **HTTP : 80** → default action **Forward to target group `alb-tg`** |

![Network mapping – VPC, 2 AZs, public subnets](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-018.png)

![Security group alb-sg, listener HTTP:80 forward to alb-tg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-019.png)

### Step 6 – Create the ASG in the private subnets

**EC2 → Auto Scaling Groups → Create Auto Scaling group**

![Create Auto Scaling group – name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-020.png)

Select the **launch template** and **double-check the version** (the latest one, with `private-ec2-sg`):

![Launch template myapp-lt-v1, version 4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-021.png)

Select the VPC and the **2 private subnets**. The ASG distributes EC2 instances across them.

**Attach to an existing load balancer** → **Choose from your load balancer target groups** → **`alb-tg`**:

![Load balancing – attach to existing load balancer target group alb-tg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-022.png)

**Health checks:** turn on **Elastic Load Balancing health checks** (recommended). The ASG then also considers the **health status reported by the load balancer**: if the ALB marks an instance unhealthy (e.g. the app crashed while the VM is still running), the ASG **replaces** it.

![Health checks – turn on ELB health checks, grace period 300s](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-023.png)

Group size and scaling (e.g. desired 2, min 2, max 4, target tracking CPU 50%):

![Group size and target tracking policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-024.png)

Add a **Name tag** (e.g. `private-ec2-instance`) so the launched instances are easy to identify:

![Add tag Name = private-ec2-instance](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-025.png)

### Step 7 – Verify

**Instances are private.** The ASG's instances have **no public IP**, only private IPs in the private subnets:

![Instances list – private-ec2-instance without public IPv4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-026.png)

![Instance summary – private IP only, private subnet](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-027.png)

**Target health:** **EC2 → Target Groups → `alb-tg` → Targets**. Both targets should be **Healthy**:

![Target group alb-tg – 2 healthy targets in 2 AZs](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-028.png)

**Users connect to the ALB DNS name:** **EC2 → Load Balancers → `alb-demo`**, copy the **DNS name** and open it in a browser:

![Browser – alb-demo-xxxx.ap-south-1.elb.amazonaws.com shows Hi all](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-029.png)

✅ Users hit **one stable URL**, the ALB spreads requests across healthy private instances, and the ASG keeps the fleet healthy and sized correctly.

> 💰 **Clean-up order:** delete the **ASG** → the **ALB** → the **target group** → (the NAT Gateway/EIP, if created) → the **VPC**.

---

## Listener rules: path-based and host-based routing

An ALB listener can have **multiple rules**, evaluated in **priority order** (lowest number first). The **default rule** applies when nothing else matches.

**Path-based:**

```
/users/*    ──forward to──►  Target Group 1 (user-service)
/payment/*  ──forward to──►  Target Group 2 (payment-service)
```

**Host-based:**

```
admin.example.com  ──forward to──►  Target Group 1
api.example.com    ──forward to──►  Target Group 2
```

Other conditions: **HTTP header**, **HTTP method**, **query string**, **source IP**.
Actions: **forward** (optionally weighted across target groups, which is great for canary or blue-green deployments), **redirect** (e.g. HTTP → HTTPS), **fixed response** (e.g. a 404 page).

**In the console:** Load balancer → **Listeners and rules** → select **HTTP:80** → **Add rule**:

![Load balancer – Listeners and rules](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-030.png)

![Listener HTTP:80 – rules, default rule forward to alb-tg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-031.png)

Add a condition (Host header, **Path**, query string, HTTP method, HTTP header, source IP):

![Add rule – Add condition: Path](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-032.png)

Path value `/users/*`:

![Condition Path = /users/*](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-033.png)

Action → **Forward to target groups** → choose the target group (with optional weights and stickiness):

![Action – forward to target group alb-tg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/08-aws-application-load-balancer/img-034.png)

---

## Extra: good to know

### Types of Elastic Load Balancer

| | **ALB** (Application) | **NLB** (Network) | **GWLB** (Gateway) |
|---|---|---|---|
| OSI layer | **7** (HTTP/HTTPS/gRPC/WebSocket) | **4** (TCP/UDP/TLS) | 3 (IP packets) |
| Routing on | Path, host, headers, method, query | IP + port | – (sends traffic through appliances) |
| Static IP | ❌ (DNS name only) | ✅ one static/Elastic IP per AZ | – |
| Performance | Very high | **Extreme** (millions of req/s, ultra-low latency) | – |
| Typical use | Web apps, microservices, APIs | Gaming, IoT, non-HTTP protocols, fixed IP needs | Third-party firewalls and inspection appliances |

### HTTPS on the ALB

- Add an **HTTPS:443 listener** with a free certificate from **AWS Certificate Manager (ACM)**.
- The ALB **terminates TLS**, so instances receive plain HTTP on 8080.
- Add an **HTTP:80 → redirect to HTTPS:443** rule.

### Other ALB features

- **Cross-zone load balancing:** always on for ALB, so requests spread evenly across all healthy targets in all AZs.
- **Sticky sessions:** cookie-based. They bind a user to the same target. Avoid them if your app is stateless.
- **Deregistration delay (connection draining):** in-flight requests can finish before a target is removed (default 300 s).
- **Access logs** can be written to S3, and the ALB can be protected with **AWS WAF**.
- Instances see the ALB's IP as the caller. The **real client IP** is in the **`X-Forwarded-For`** header.

---

## Quick revision

- **ASG alone:** many IPs, IPs change on replacement, no traffic distribution. The **ALB** fixes this with **one stable DNS name** plus distribution to **healthy** targets.
- **Target group** = a logical list of targets (instances, IPs, Lambda) with a **port** and **health check**. It's configuration, not a server. The **ASG auto-registers** instances.
- Flow: user → ALB **listener (80)** → **rules** → target group → **healthy** EC2 (8080) → response.
- **Design:** ALB in **public subnets** (2 AZs); EC2 in **private subnets**; ALB SG allows 80 from anywhere; **EC2 SG allows 8080 only from the ALB SG**.
- After modifying a launch template, make sure the ASG uses the **new version**.
- Turn on **ELB health checks** in the ASG so app-level failures trigger replacement.
- **Listener rules:** path-based (`/users/*`), host-based (`api.example.com`), plus header, method, query and source-IP conditions; actions are forward, redirect or fixed response.
- **ALB = L7**, **NLB = L4** (static IP, extreme performance), **GWLB = appliances**.

---

> ⬅️ Previous [07 · Auto Scaling Group](07-aws-auto-scaling-group.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [09 · Elastic Block Store](09-aws-elastic-block-store.md)
