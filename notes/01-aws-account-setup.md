# 01 · Cloud Service Models & AWS Account Setup

> 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [02 · AWS Global Infrastructure](02-aws-global-infrastructure.md)

---

## Table of Contents

1. [What is AWS?](#what-is-aws)
2. [What does it take to run one application?](#what-does-it-take-to-run-one-application)
3. [IaaS – Infrastructure as a Service](#iaas--infrastructure-as-a-service)
4. [PaaS – Platform as a Service](#paas--platform-as-a-service)
5. [CaaS – Container as a Service](#caas--container-as-a-service)
6. [FaaS – Function as a Service](#faas--function-as-a-service)
7. [SaaS – Software as a Service](#saas--software-as-a-service)
8. [Side-by-side comparison](#side-by-side-comparison)
9. [Creating and securing your AWS account](#creating-and-securing-your-aws-account)
10. [Quick revision](#quick-revision)

---

## What is AWS?

**Amazon Web Services (AWS)** provides **reliable, scalable, on-demand cloud computing services**.

In simple words: instead of buying servers, keeping them in a room, paying for electricity and hiring people to fix hardware, you *rent* computing power, storage, databases, networking and hundreds of other services from Amazon, and you pay only for what you use.

- **Reliable**: AWS runs its services across many data centers, so one failure does not take your app down.
- **Scalable**: you can go from 1 server to 1,000 servers (and back) in minutes.
- **On-demand**: you create a resource when you need it and delete it when you don't. No long contracts.

There are five common ways cloud providers offer services. Each one hides a different amount of work from you:

```
                    Cloud service models
   ┌────────┬────────┬────────┬────────┬────────┐
   ▼        ▼        ▼        ▼        ▼
  IaaS     PaaS     CaaS     FaaS     SaaS
 (more control) ─────────────────────► (less to manage)
```

To understand them, first look at what an application actually needs in order to run.

---

## What does it take to run one application?

Take a typical Spring Boot application (`app.jar`). To run it in production you need **all** of the layers below:

| Layer | What it is | Example |
|---|---|---|
| **Application** | Your code | Spring Boot `app.jar` |
| **Data** | Where your app keeps its data | MySQL, S3 |
| **Runtime** | The engine that runs your code | JVM (executes the bytecode) |
| **Middleware** | Software that sits between your application and the OS. It handles request routing, HTTP handling, connection management, etc. | Tomcat |
| **OS** | Operating system | Ubuntu, Windows |
| **Virtualization** | Splits one physical server into many virtual machines. Running only one application per physical server is costly, so one server hosts many VMs | Hypervisor (e.g. AWS Nitro) |
| **Server – RAM** | In-memory working space | 16 GB RAM |
| **Server – CPU** | Does the computing | 4 vCPUs |
| **Storage** | Permanent storage | HDD, SSD |
| **Networking** | Connects everything together | Routers, switches, cables |

The cloud service models differ in **which of these layers you manage** and **which the cloud provider manages**.

---

## IaaS – Infrastructure as a Service

- **Infrastructure is managed by the cloud provider.**
- **Software and application are managed by you.**

| Layer | Managed by |
|---|---|
| Application | 🧑‍💻 You |
| Data | 🧑‍💻 You |
| Runtime | 🧑‍💻 You |
| Middleware | 🧑‍💻 You |
| OS | 🧑‍💻 You |
| Virtualization | ☁️ AWS |
| Server (CPU/RAM) | ☁️ AWS |
| Storage | ☁️ AWS |
| Networking | ☁️ AWS |

**AWS example: EC2 (Elastic Compute Cloud)**

After you launch an EC2 instance you get a bare virtual machine. **You** still have to:

- Install / patch the OS (e.g. Ubuntu)
- Install Java
- Install MySQL
- Set up a load balancer
- Deploy the application
- …and so on

**Why choose IaaS?** You get **full control** over the environment, such as JVM tuning or custom Tomcat configuration. The price of that control is that you do more work yourself.

---

## PaaS – Platform as a Service

- You only think about **your application, its business logic and its data**.
- Everything else is managed by the cloud provider.

| Layer | Managed by |
|---|---|
| Application | 🧑‍💻 You |
| Data | 🧑‍💻 You |
| Runtime | ☁️ AWS |
| Middleware | ☁️ AWS |
| OS | ☁️ AWS |
| Virtualization | ☁️ AWS |
| Server (CPU/RAM) | ☁️ AWS |
| Storage | ☁️ AWS |
| Networking | ☁️ AWS |

**AWS example: Elastic Beanstalk**

You upload `MyApp.jar`, and Beanstalk creates everything for you behind the scenes:

- EC2 instances
- OS
- Java runtime
- Tomcat
- Load balancer
- Security settings
- Auto scaling
- …and so on

**When to use it:** simplified application deployment, especially for **small-scale systems**.

**Trade-off:** because Beanstalk hides so much configuration, large enterprises often prefer **EC2** or a **container platform (ECS, Kubernetes)** to get more control over infrastructure and scaling.

---

## CaaS – Container as a Service

### The problem: "It works on my machine, but not in production!"

This happens because the **development and production environments are different**. For example:

- In development you use **Java 17**, but production runs **Java 21**.
- Missing dependencies
- Different library versions
- Different environment variables
- Different file paths

### The solution: containers

A **container** packs together:

- Your **application**
- The **runtime** it needs
- All of its **dependencies**

Because everything travels together, the container behaves the same on your laptop, in testing and in production.

### What CaaS gives you

You hand your container (a Docker image) to the cloud provider, and **it runs and manages the container for you**.

Popular CaaS technologies:

- **Kubernetes**: think of it as a giant *container orchestration engine*. AWS offers it as **EKS**.
- **AWS ECS** (Elastic Container Service), optionally with **Fargate** so you don't manage any servers at all.

Containers run *inside* virtual machines, which themselves run on a physical server:

![Physical server running EC2 VMs that each run containers](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/01-aws-account-setup/diagram-006.png)

### Who does what in CaaS?

| Your responsibility | CaaS provider's responsibility |
|---|---|
| Provide the Docker image | Decide which VM should run each container |
| Tell it the configuration: how many containers you need | Restart failed containers |
| CPU / RAM limits per container | Scaling |
| Scaling rules | Load balancing |

---

## FaaS – Function as a Service

You **only write a function**. The platform runs it whenever it's needed.

**AWS example: AWS Lambda**

Everything else is managed by the provider:

- Servers
- Runtime
- Scaling
- Infrastructure
- Availability
- Execution environment

**Use FaaS for tasks that are short-lived and event-driven.**

### Example: video conversion

You need to convert uploaded 4K videos to 1080p and 720p.

1. You write the conversion function and upload it to **AWS Lambda**.
2. A user uploads a 4K video to **S3**.
3. S3 publishes an **event**, which **invokes** your Lambda function.
4. The function converts the video into multiple formats and saves them back to S3.

```
User ──upload 4K──► S3 bucket ──event──► Lambda function ──1080p / 720p──► S3 bucket
```

- **No uploads for 5 hours?** Your function uses **no compute resources**, so you pay nothing.
- **1,000 videos uploaded suddenly?** AWS **automatically scales** the function to run many copies in parallel.

---

## SaaS – Software as a Service

The **complete software is managed by the provider**. You simply use it and pay for its usage. You don't manage any layer.

| Layer | Managed by |
|---|---|
| Application → Networking (all layers) | ☁️ Provider |

**AWS SaaS examples:**

- **Amazon Chime**: video meetings, chat, etc.
- **Amazon WorkMail**: business email
- **Amazon QuickSight**: business dashboards

Gmail, Microsoft 365 and Salesforce are other everyday examples of SaaS.

---

## Side-by-side comparison

| Layer | On-Premises | IaaS | PaaS | CaaS | FaaS | SaaS |
|---|---|---|---|---|---|---|
| Application | You | You | You | You | You (just a function) | Provider |
| Data | You | You | You | You | You | Provider |
| Runtime | You | You | Provider | You (inside the image) | Provider | Provider |
| Middleware | You | You | Provider | You (inside the image) | Provider | Provider |
| OS | You | You | Provider | Provider | Provider | Provider |
| Virtualization | You | Provider | Provider | Provider | Provider | Provider |
| Servers / Storage / Networking | You | Provider | Provider | Provider | Provider | Provider |
| **AWS example** | – | EC2 | Elastic Beanstalk | ECS / EKS / Fargate | Lambda | Chime, WorkMail, QuickSight |

> 💡 **Rule of thumb:** moving left to right means **less control** but **less work**. Pick the model that hides the work you don't want to do, while still giving you the control you need.

---

## Creating and securing your AWS account

> This section covers the practical steps for getting started with AWS.

### 1. Sign up

1. Go to <https://aws.amazon.com> and click **Create an AWS Account**.
2. Enter an email address and an account name. This email becomes the **root user** login.
3. Add a payment card. AWS may place a small temporary authorization charge to verify it.
4. Verify your phone number.
5. Choose the **Basic support plan** (free).

### 2. Understand the root user

- The **root user** has unrestricted access to everything in the account, including billing and closing the account.
- **Don't use root for daily work.** Use it only for a few account-level tasks.

### 3. Secure the account straight away

| Step | Why |
|---|---|
| Enable **MFA** on the root user | Protects the most powerful login with a second factor |
| Create an **IAM user** (or IAM Identity Center user) with admin rights for daily use | Keeps root locked away (see [03 · IAM](03-aws-iam.md)) |
| Never create **access keys** for root | Leaked root keys mean losing the whole account |
| Set up a **billing alarm / AWS Budget** (e.g. alert at $5) | Avoid surprise bills while learning |
| Choose a **Region** close to you (top-right of the console) | Lower latency; most resources are Region-specific (see [02 · Global Infrastructure](02-aws-global-infrastructure.md)) |

### 4. Free Tier reminders

- AWS offers a **Free Tier** for new accounts (for example, limited hours of small EC2 instances and some S3 storage). Check the current limits on the AWS Free Tier page.
- **Always delete resources after practising.** NAT gateways, load balancers and unattached Elastic IPs keep charging even when you aren't using them.

---

## Quick revision

- **AWS** = reliable, scalable, on-demand cloud services, paid per use.
- An app needs: Application → Data → Runtime → Middleware → OS → Virtualization → CPU/RAM → Storage → Networking.
- **IaaS (EC2):** AWS manages the hardware and virtualization; you manage the OS and everything above. Maximum control.
- **PaaS (Elastic Beanstalk):** upload your code; AWS manages everything else. Great for small and simple apps.
- **CaaS (ECS/EKS):** give AWS a container image plus config; AWS places, restarts, scales and load-balances containers. Fixes "works on my machine".
- **FaaS (Lambda):** write a function; it runs on events, scales automatically and costs nothing when idle.
- **SaaS (Chime, WorkMail, QuickSight):** just use the software.
- **New account:** enable MFA on root, create an admin IAM user, set a billing alarm.

---

> 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [02 · AWS Global Infrastructure](02-aws-global-infrastructure.md)
