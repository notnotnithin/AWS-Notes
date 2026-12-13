# ☁️ AWS Notes

Easy-to-read AWS notes in Markdown, with diagrams and console screenshots. They go from cloud basics through networking, compute, storage, CDN, messaging and serverless, with hands-on Spring Boot integrations along the way.

Every note has **Previous / Index / Next** links at the top and bottom, a **table of contents**, and a **Quick revision** section at the end.

---

## 🗺️ Learning roadmap

![AWS learning roadmap: Foundation → Networking → Compute → Storage / Database / Container → Serverless](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/00-roadmap.png)

---

## 📚 Index

### 🧱 Foundation

| # | Note | What you'll learn |
|---|---|---|
| 01 | [Cloud Service Models & AWS Account Setup](notes/01-aws-account-setup.md) | IaaS, PaaS, CaaS, FaaS, SaaS; creating and securing an AWS account |
| 02 | [AWS Global Infrastructure & Disaster Recovery](notes/02-aws-global-infrastructure.md) | Regions, AZs, Local Zones, Edge Locations; RTO/RPO; DR strategies |
| 03 | [IAM – Users, Policies, Groups & Roles](notes/03-aws-iam.md) | Policy JSON, identity vs resource policies, evaluation logic, AssumeRole |

### 🌐 Networking

| # | Note | What you'll learn |
|---|---|---|
| 04 | [Networking Part 1 – Fundamentals](notes/04a-aws-networking-part-1.md) | IP, CIDR, private ranges, switch, router, ARP, NAT, internet gateway |
| 04 | [Networking Part 2 – VPC, Subnets, IGW, NAT Gateway](notes/04b-aws-networking-part-2.md) | Build a VPC with public and private subnets and route tables, step by step |
| 04 | [Networking Part 3 – Security Groups & NACL](notes/04c-aws-networking-part-3.md) | Stateful vs stateless firewalls, rule evaluation, traffic flow |

### 🏗️ Infrastructure as Code

| # | Note | What you'll learn |
|---|---|---|
| 05 | [Terraform Part 1 – IaC Basics](notes/05a-terraform-part-1.md) | Declarative IaC, Terraform architecture, blocks, variables, state |
| 05 | [Terraform Part 2 – VPC with Terraform](notes/05b-terraform-part-2.md) | The whole VPC from Part 2 as code; `init` / `plan` / `apply` / `destroy` |

### 💻 Compute

| # | Note | What you'll learn |
|---|---|---|
| 06 | [EC2 – Elastic Compute Cloud](notes/06-aws-ec2.md) | AMI, instance types, key pairs, deploying Spring Boot, systemd, Elastic IP |
| 07 | [Auto Scaling Group](notes/07-aws-auto-scaling-group.md) | Custom AMI, launch template, desired/min/max, scaling policies |
| 08 | [Application Load Balancer](notes/08-aws-application-load-balancer.md) | Target groups, ALB + ASG in private subnets, listener rules |

### 💾 Storage

| # | Note | What you'll learn |
|---|---|---|
| 09 | [EBS – Elastic Block Store](notes/09-aws-elastic-block-store.md) | Volume types, attaching, formatting and mounting a disk, snapshots |
| 10 | [S3 Part 1 – Architecture](notes/10a-aws-s3-part-1.md) | Buckets, objects, durability (erasure coding), storage classes, lifecycle |
| 10 | [S3 Part 2 – Spring Boot ↔ S3](notes/10b-aws-s3-part-2.md) | Access keys vs IAM roles, SigV4 signing, DefaultCredentialsProvider |
| 10 | [S3 Part 3 – S3 APIs](notes/10c-aws-s3-part-3.md) | PutObject, multipart upload, GetObject with Range, ETag |
| 10 | [S3 Part 4 – Presigned URLs](notes/10d-aws-s3-part-4.md) | Direct browser ↔ S3 uploads and downloads, S3Presigner |

### 🚀 Content Delivery

| # | Note | What you'll learn |
|---|---|---|
| 11 | [CloudFront (CDN) – Part 1 & 2](notes/11-aws-cloudfront.md) | Edge caching, OAC, bucket policy, signed URLs, key groups, custom domain |

### 📨 Messaging

| # | Note | What you'll learn |
|---|---|---|
| 12 | [SQS – Simple Queue Service](notes/12-aws-sqs.md) | Polling, visibility timeout, Standard vs FIFO, DLQ, Spring Cloud AWS |
| 13 | [SNS – Simple Notification Service](notes/13-aws-sns.md) | Pub/sub fan-out, filter policies, FIFO topics, SNS → SQS |

### ⚡ Serverless

| # | Note | What you'll learn |
|---|---|---|
| 14 | [Lambda Part 1 – Concepts](notes/14a-aws-lambda-part-1.md) | Execution environment, cold/warm start, concurrency, reserved/provisioned |
| 14 | [Lambda Part 2 & 3 – Hands-on](notes/14b-aws-lambda-part-2-and-3.md) | Java handlers, deploying, versions/aliases, Spring Boot invoke, S3 and SQS triggers |

---

## 📁 Folder structure

```
AWS/
├── README.md                ← you are here (index)
├── notes/
│   ├── 01-aws-account-setup.md
│   ├── 02-aws-global-infrastructure.md
│   ├── …
│   ├── 14b-aws-lambda-part-2-and-3.md
│   └── images/
│       └── <note-name>/     ← screenshots and diagrams for each note
└── pdfs/                    ← original source PDFs
```

## 💡 How to use these notes

- **GitHub:** push this folder to a repository. GitHub renders the Markdown, images and relative links automatically.
- **Obsidian / Typora / VS Code / Notion import / Joplin:** open the `AWS` folder as a vault or workspace. All links and images are **relative**, so they work offline.
- **Revision:** jump straight to the **Quick revision** section at the bottom of each note.

> ⚠️ **Cost reminder:** many hands-on steps create billable resources (NAT Gateway, Elastic IP, load balancers, EC2). **Delete them after practising.**
