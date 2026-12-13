# 07 · Auto Scaling Group (ASG)

> ⬅️ Previous [06 · EC2](06-aws-ec2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [08 · Application Load Balancer](08-aws-application-load-balancer.md)

---

## Table of Contents

1. [Where we are so far](#where-we-are-so-far)
2. [The problems with a single EC2 instance](#the-problems-with-a-single-ec2-instance)
3. [What is an Auto Scaling Group?](#what-is-an-auto-scaling-group-asg)
4. [What an ASG needs: AMI + Launch Template](#what-an-asg-needs-ami--launch-template)
5. [Hands-on: set up an ASG step by step](#hands-on-set-up-an-asg-step-by-step)
6. [Group size: desired, min, max](#group-size-desired-minimum-maximum)
7. [Scaling policies](#scaling-policies)
8. [Limitation of an ASG-only setup](#important-limitation-of-an-asg-only-setup)
9. [Quick revision](#quick-revision)

---

## Where we are so far

In [06 · EC2](06-aws-ec2.md) you set up the following:

![One EC2 in a public subnet, routed to the internet gateway](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/diagram-001.png)

1. Launched **one EC2 instance** in a public subnet: AMI → instance type → key pair → network settings → storage.
2. SSH'd in and **installed Java 17** (`sudo yum install -y java-17-amazon-corretto-devel`).
3. **Uploaded the JAR** with `scp`.
4. Set up the Spring Boot app as a **systemd service**, so it starts automatically whenever the instance starts or restarts.

---

## The problems with a single EC2 instance

### 1. Single point of failure

Everything depends on **one EC2 instance**. If it fails, the **whole application is unavailable**.

Failure can happen for many reasons:

- The instance is **stopped or terminated accidentally**
- The **OS crashes**
- The **Java process crashes**
- The **disk fills up**
- **CPU reaches 100%**
- **Memory runs out**
- The **Availability Zone has a problem**
- …

### 2. No automatic scaling

When traffic grows, one server may not cope:

| Users | Result |
|---|---|
| 10 | Works fine |
| 1,000 | The application may become slow |
| 10,000 | The instance may fail |

To add capacity, you'd have to **create more EC2 instances manually**, which is **slow and risky**. And when traffic drops, you'd keep paying for idle servers.

---

## What is an Auto Scaling Group (ASG)?

> An **Auto Scaling Group** is an AWS service that **automatically manages a group of EC2 instances**.

Its job:

- **Self-healing:** if an instance **fails** its health check, the ASG **replaces** it.
- **Scale out:** if **traffic increases**, the ASG **launches more** instances.
- **Scale in:** if **traffic decreases**, the ASG **removes extra** instances.
- **Spread across AZs:** it balances instances across the subnets and AZs you choose, so one AZ outage doesn't take everything down.

> ASG itself is **free**. You pay only for the EC2 instances it runs.

---

## What an ASG needs: AMI + Launch Template

To launch EC2 instances by itself, an ASG needs **two important things**:

| **AMI (image)** | **Launch template** |
|---|---|
| **What's inside** the instance: OS, installed software (Java), configuration, files (your JAR, systemd service) | **How to create** the instance: which AMI, instance type, key pair, network settings, security group, storage, user data |

**Why the AMI matters here:** previously you installed the JDK and uploaded the JAR **manually** on one EC2 instance. When the ASG launches a **new** instance, it **won't** have Java or the JAR unless you provide a proper setup method. A **custom AMI** made from your working instance solves this: every new instance boots with Java, the JAR and the systemd service already in place.

> Alternatives: use a plain AMI plus a **user data** script that installs Java and downloads the JAR from S3 at boot, or bake images automatically with **EC2 Image Builder** / **Packer**.

---

## Hands-on: set up an ASG step by step

Set up the **template first**, then create the ASG.

### Step 1 – Select the working EC2 instance

**AWS Console → EC2 → Instances**, and select the existing instance where Spring Boot is working.

![EC2 instances – select my-ec2](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-007.png)

### Step 2 – Create an image (AMI)

**Actions → Image and templates → Create image**

![Actions → Image and templates → Create image](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-008.png)

| Field | Value |
|---|---|
| Image name | `myapp-ami-v1` |
| Image description | AMI with JDK and Spring Boot application configured as service |

![Create image form](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-009.png)

> By default AWS **reboots** the instance while creating the image, so the disk snapshot is consistent.

### Step 3 – Wait for the AMI to become available

**EC2 → AMIs**: wait until the status changes from *Pending* to **Available**. This can take a few minutes.

![AMI summary – status pending → available](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-010.png)

### Step 4 – Create a launch template

**EC2 → Launch Templates → Create launch template**

| Field | Value |
|---|---|
| Launch template name | `myapp-lt-v1` |
| Description | Launch template for Spring Boot ASG using custom AMI |
| Auto Scaling guidance | ✅ Tick it (the console then helps you build a template that works with ASG) |
| AMI | **My AMIs** → select `myapp-ami-v1` |
| Instance type | e.g. `t3.micro` |
| Key pair | Select one, or skip it if you don't need SSH |
| Network settings → Subnet | **Don't include in launch template**. You'll choose subnets and AZs in the ASG |
| Security group | One that **allows inbound 8080** |

![Create launch template – name, description, Auto Scaling guidance, My AMIs](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-011.png)

![Instance type, key pair, network settings (subnet not included), security group](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-012.png)

![Storage and Create launch template](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-013.png)

The template is ready. Now create the ASG.

### Step 5 – Create the Auto Scaling group

**EC2 → Auto Scaling Groups → Create Auto Scaling group**

| Field | Value |
|---|---|
| Group name | `myapp-asg-demo` |
| Launch template | `myapp-lt-v1` (version: Default) |

![Choose launch template](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-014.png)

**Choose the VPC and subnets:**

- Pick the **same VPC** your previous EC2 instance used.
- Select **at least two subnets in two different AZs**, e.g. `ap-south-1a` and `ap-south-1b`.
- **AZ distribution:** *Balanced best effort*. If launches fail in one AZ, the ASG tries another healthy AZ.

![Network – VPC and two subnets in different AZs](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-015.png)

---

## Group size: desired, minimum, maximum

![Desired 3, min 2, max 5, target tracking policy on average CPU 50%](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-016.png)

| Setting | Meaning | Example |
|---|---|---|
| **Desired capacity** | The **current** number of instances the ASG should run. It **changes over time** based on scaling policies. | 3 |
| **Minimum** | The ASG **never goes below** this number | 2 |
| **Maximum** | The ASG **never goes above** this number (a cost guard) | 5 |

```
min (2) ≤ desired (3) ≤ max (5)
```

### Scaling policies

The example uses a **target tracking scaling policy** with **Average CPU utilisation = 50%**:

- The ASG tries to keep **average CPU around 50%**.
- If CPU is **high**, the ASG **scales out** (adds instances).
- If CPU is **low**, the ASG **may scale in** (removes instances).
- **Instance warm-up** (e.g. 300 s): a new instance's metrics are ignored until it has had time to boot.

**Types of scaling:**

| Type | How it works | Example |
|---|---|---|
| **Target tracking** | Keep a metric at a target value (like a thermostat) | Average CPU = 50%, ALB requests per target = 1,000 |
| **Step / simple scaling** | A CloudWatch alarm triggers fixed adjustments | CPU > 70% → +2 instances; CPU > 90% → +4 |
| **Scheduled scaling** | Change capacity at known times | Every weekday 9 AM → desired 10; 9 PM → desired 2 |
| **Predictive scaling** | ML forecasts load from history and scales ahead of time | Daily traffic pattern |

### Verify

The ASG shows **3 instances, all healthy**, at desired capacity:

![Auto Scaling groups – myapp-asg-demo, 3 instances, 3/3 healthy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-017.png)

The EC2 list now shows **three instances spread across AZs**:

![EC2 instances – 3 running across ap-south-1a and 1b](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-018.png)

Each one serves the app, because it was built from your custom AMI:

![Instance 1 serving Hi all](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-019.png)

![Instance 2 serving Hi all](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/07-aws-auto-scaling-group/img-020.png)

**Test self-healing:** terminate one instance. After a short while, the ASG detects it and **launches a replacement** automatically.

> 💰 **Clean-up:** deleting the instances isn't enough, because the ASG will recreate them. **Delete the Auto Scaling group** (or set min/desired/max to 0).

---

## Important limitation of an ASG-only setup

At this point the ASG creates **multiple EC2 instances**, but there's still a problem:

- **Each instance has its own public IP:**
  - `http://IP-1:8080/`
  - `http://IP-2:8080/`
  - `http://IP-3:8080/`
- **Users shouldn't have to choose which server to access.**
- When the ASG **replaces** an instance, the new one gets a **new IP**.

So **ASG alone doesn't solve the stable-endpoint problem.** Real user traffic needs a **load balancer**, which is why an **ASG and a load balancer are normally used together**:

```
Users ──► Load Balancer (one stable DNS name) ──► Target group ◄── registered automatically by ──► ASG (EC2 × N)
```

➡️ That's the next topic: [08 · Application Load Balancer](08-aws-application-load-balancer.md).

---

## Quick revision

- A single EC2 instance = **single point of failure** + **no automatic scaling**.
- **ASG** = automatically manages a fleet of EC2: **replaces unhealthy** instances, **scales out/in**, **spreads across AZs**. The ASG is free; you pay for the EC2s.
- The ASG needs a **launch template** (how to launch) + an **AMI** (what's inside). Make a **custom AMI** from a working instance so new instances already have Java, the JAR and the systemd service.
- Launch template: leave the **subnet out** and choose subnets in the ASG (≥ 2 AZs).
- **min ≤ desired ≤ max.** The desired capacity changes with the scaling policy.
- **Target tracking** (e.g. CPU 50%) is the simplest and most common policy. Others: step, scheduled, predictive.
- An ASG alone gives you many changing IPs. Add a **load balancer** for a single stable endpoint.

---

> ⬅️ Previous [06 · EC2](06-aws-ec2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [08 · Application Load Balancer](08-aws-application-load-balancer.md)
