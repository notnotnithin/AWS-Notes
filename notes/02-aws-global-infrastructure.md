# 02 · AWS Global Infrastructure & Disaster Recovery

> ⬅️ Previous [01 · Cloud Service Models & Account Setup](01-aws-account-setup.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [03 · IAM](03-aws-iam.md)

---

## Table of Contents

- **AWS Global Infrastructure**
  1. [Region](#1-region)
  2. [Availability Zone (AZ)](#2-availability-zone-az)
  3. [Local Zone](#3-local-zone)
  4. [Edge Location / Point of Presence (PoP)](#4-edge-location--point-of-presence-pop)
- **Disaster Recovery**
  - [RTO and RPO](#disaster-recovery-metrics-rto-and-rpo)
  - [Strategy 1 – Backup and Restore](#strategy-1--backup-and-restore)
  - [Strategy 2 – Pilot Light](#strategy-2--pilot-light)
  - [Strategy 3 – Active-Passive (Warm Standby)](#strategy-3--active-passive-warm-standby)
  - [Strategy 4 – Active-Active](#strategy-4--active-active)
  - [Resolving write conflicts in Active-Active](#resolving-write-conflicts-in-active-active)
- [Quick revision](#quick-revision)

---

## AWS Global Infrastructure

AWS's physical infrastructure is organised in layers, from large to small:

```
Globe
 └── Region            (a city / geographic area, e.g. Mumbai)
      ├── Availability Zone  (a data-center building or group of buildings)
      └── Local Zone         (a small extension of a Region in another city)
Edge Locations / PoPs  (hundreds of small sites worldwide for CDN, DNS, DDoS protection)
```

---

### 1. Region

> Think of a **Region** as a **city (geographic area)** where AWS has built a **cluster of Availability Zones**.

Examples: **Mumbai** (`ap-south-1`), **Singapore** (`ap-southeast-1`), **N. Virginia** (`us-east-1`).

#### Regional vs Global services

- Many AWS services are **regional**. Data does **not** automatically replicate across Regions unless you explicitly configure it.

| Type | Meaning | Examples |
|---|---|---|
| **Regional services** | A resource created in Region 1 is **not visible** in other Regions | EC2, RDS, Lambda, S3 buckets |
| **Global services** | Shared across **all** Regions | IAM, CloudFront (CDN), Route 53 (DNS) |

![Global services (IAM, Route 53, CloudFront) sit above the Regions; EC2, RDS and S3 live inside a Region](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-001.png)

#### Zonal vs Regional (Multi-AZ) services

Drilling down **inside** a Region, some regional services are also **zonal**:

| Type | Meaning | Examples |
|---|---|---|
| **Zonal services** | Created in **one AZ**, **not** replicated to other AZs in the same Region | EC2 instance, EBS volume |
| **Regional (not zonal) services** | Operate at Region scope; **AWS automatically replicates across multiple AZs** for you | S3, DynamoDB, Lambda |

![Inside each Region: S3 and DynamoDB span the Region, while EC2 and EBS live inside a single AZ](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-002.png)

#### Region naming

![AWS console Region selector](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/img-001.png)

Region codes follow the pattern **`{geographic area}-{sub area}-{sequence number}`**.

| Example | Meaning |
|---|---|
| `ap-south-1` | **ap** = Asia Pacific, **south** = South Asia, **1** = 1st Region in this sub-area → **Mumbai** |
| `us-east-1` | US, East, first → **N. Virginia** |
| `ap-southeast-2` | Asia Pacific, South-East, second → **Sydney** |

AWS has **30+ Regions** distributed across the world.

#### Why do Regions exist?

1. **Latency – closer means faster.**
   - If both users and servers are in India, you can provide a low-latency service.
   - If Indian users are served from servers in America, the data's travel time adds latency.
2. **Compliance.**
   - Many countries (e.g. China, India) require certain data to **stay in-country** (data residency laws).
3. **Disaster isolation.**
   - A flood in Region 1 does not affect Region 2. Regions are far apart and completely independent of each other.

> 💡 **Choosing a Region:** consider (1) latency to your users, (2) compliance or data-residency rules, (3) whether the services you need are available there, and (4) price, which varies a little by Region.

---

### 2. Availability Zone (AZ)

- Think of an **AZ** as a **building (or group of buildings)** where physical servers are kept, i.e. one or more **data centers**.
- **Physical servers** are where all AWS services ultimately live, whether they're regional or zonal.
- If a service is **regional**, AWS automatically replicates it to physical servers in other AZs.

![Two Availability Zones in a Region, each made of multiple buildings](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-003.png)

**Each Region generally has ≥ 3 AZs.** Why? Multiple AZs let you **survive a single data center failure**:

- If your app runs in **only one AZ** and that AZ goes down, you're **offline**.
- If it runs in **two AZs**, the other one keeps serving.

**Key facts about AZs:**

- Two AZs are generally **10–100 km apart**: close enough to be fast, but far enough that one disaster can't hit both.
- Each AZ has **independent power, cooling and networking**.
- AZs in a Region are connected by **private, high-bandwidth fiber**, so round-trip latency is in the single-digit milliseconds (usually **< 1–2 ms**).

#### AZ naming

![Availability Zones list in the AWS console](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/img-002.png)

`ap-northeast-1a` → **`ap-northeast-1`** = parent Region (Tokyo), **`a` / `b` / `c`** = AZ identifier.

> ℹ️ AZ letters are mapped randomly per account: your `us-east-1a` might be a different physical AZ from someone else's `us-east-1a`. AWS provides **AZ IDs** (e.g. `use1-az1`) when you need to match the physical location across accounts.

---

### 3. Local Zone

**The problem:** a user in **Kolkata** is served from the nearest Region, **Mumbai**, about 1,500+ km away, with a round-trip latency of around **30 ms**.

![User in Kolkata connecting to the Mumbai Region, about 1500 km away with 30 ms latency](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-004.png)

30 ms is fine for most businesses, but for **video calling, live gaming, real-time media, AR/VR**, etc. it isn't acceptable.

**The solution: a Local Zone.**

- The Region is still **Mumbai**, but AWS runs a **small set of servers in Kolkata**.
- A Local Zone has **limited services**, such as:
  - **EC2** (virtual machines)
  - **EBS** (virtual hard disks)
  - (a few others, such as some networking and load-balancing features)
- For everything else (S3, DynamoDB, etc.) it **relies on the parent Region**.

![Local Zone in Kolkata connected to its parent Region, Mumbai](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-005.png)

**When does a Local Zone help?**

| Scenario | Is a Local Zone useful? |
|---|---|
| Latency-sensitive compute (e.g. game servers, video encoding) that rarely calls the DB | ✅ Yes, this is where it shines |
| An app that must call the database (in the parent Region) on **every** request | ❌ No benefit, because each call still travels to the parent Region |

#### Local Zone naming

![Local Zones list in the AWS console](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/img-003.png)

`ap-south-1-ccu-1a` → **`ap-south-1`** = parent Region, **`ccu`** = city code (Kolkata), **`1a`** = Local Zone identifier.

> Local Zones are **opt-in**: you must enable them in the console before use.

---

### 4. Edge Location / Point of Presence (PoP)

- Edge Locations are **hundreds of small AWS sites** spread across many more cities than Regions.
- Services running at Edge Locations are **managed and operated by AWS**.
- **You don't deploy your servers there.** You simply make your service *use* the edge infrastructure.

**What runs at Edge Locations?**

| Service | What it does at the edge |
|---|---|
| **CloudFront** | A **CDN** that caches static content (videos, images, JS/CSS) close to users (see [11 · CloudFront](11-aws-cloudfront.md)) |
| **Route 53** | **DNS**: resolves queries such as `amazon.com → 54.x.x.x` |
| **AWS Shield** | **DDoS protection**: absorbs network floods at the edge before they reach your Region |
| (also) AWS WAF, Lambda@Edge, Global Accelerator | Web firewall, code at the edge, faster global routing |

#### How a request uses the edge

1. A user in Kolkata types `amazon.com`.
2. The query goes to the **nearest Route 53 edge**.
3. Route 53 returns the IP or endpoint of a **CloudFront edge**, a **load balancer** (ALB in Mumbai or Singapore), an **API Gateway**, etc., depending on the **Route 53 routing policy**.

![User in Kolkata → nearest Route 53 edge → returns endpoint in Mumbai or Singapore Region](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/stitch-edge.png)

---

## Disaster Recovery

> The entire AWS global infrastructure is designed on the assumption that **failures are inevitable**.
> The goal is to **minimise downtime** and keep serving users with maximum availability and minimal disruption.

### Disaster Recovery metrics: RTO and RPO

When you design a system's disaster recovery, first answer **two questions**:

| Metric | Full form | Question it answers |
|---|---|---|
| **RTO** | Recovery **Time** Objective | **How long can we be DOWN** before we recover? |
| **RPO** | Recovery **Point** Objective | **How much data can we afford to lose?** |

```
        last backup / sync            disaster             service restored
 ──────────────●──────────────────────────✖───────────────────────●──────────► time
               │◄──────── RPO ───────────►│◄──────── RTO ─────────►│
               (data lost)                  (downtime)
```

Your answers decide the infrastructure:

- **Smaller RTO** → more infrastructure, with a replica Region already up and running → **more costly**
- **Smaller RPO** → more frequent (continuous) data replication → **more costly**

The four common DR strategies, from **cheapest** to **most expensive**:

| # | Strategy | RTO | RPO | Cost |
|---|---|---|---|---|
| 1 | Backup & Restore | Hours | Hours (backup frequency) | 💲 |
| 2 | Pilot Light | 10–30 minutes | Seconds–minutes | 💲💲 |
| 3 | Warm Standby (Active-Passive) | Minutes | Seconds–minutes | 💲💲💲 |
| 4 | Active-Active | ~Zero | ~Zero | 💲💲💲💲 |

---

### Strategy 1 – Backup and Restore

- The **DR Region is empty** and takes **no traffic**.
  - No app servers running
  - No DB instances running
  - **Only DB backup files** land there (e.g. daily)

```
   Region 1 – PRIMARY                         Region 2 – DR
 ┌───────────────────────────┐            ┌───────────────────────────┐
 │  AZ-1          AZ-2       │  DB backup │                           │
 │ [App][DB]    [App][DB]    │ ─────────► │   (empty – nothing        │
 │                           │  files,    │    running, only backup   │
 │                           │  say daily │    files stored)          │
 └───────────────────────────┘            └───────────────────────────┘
```

**On disaster:**

1. **Manually** create app servers and DB servers in Region 2.
2. **Restore** the database from the latest backup.
3. Promote the Region 2 DB as primary.
4. **Repoint DNS** to Region 2.

**RTO = hours, RPO = hours** (depends on backup frequency).

✅ Good for **dev/test environments** or **low-traffic SaaS**, where a half-day outage is annoying but not catastrophic.

---

### Strategy 2 – Pilot Light

The name comes from the small flame in a gas heater that's always on, ready to ignite the full burner.

- In the DR Region, keep the **database alive**, continuously replicated from the primary.
- **App servers stay off**, but **templates** to build them exist (AMIs, Launch Templates, Terraform, etc.).
- The DR Region takes **no traffic**.

```
   Region 1 – PRIMARY                         Region 2 – DR
 ┌───────────────────────────┐            ┌───────────────────────────┐
 │  AZ-1          AZ-2       │  DB live   │  AZ-1                     │
 │ [App][DB]    [App][DB]    │ ─────────► │  [DB]  (in sync)          │
 │                           │   sync     │  App servers: OFF         │
 │                           │            │  (templates ready)        │
 └───────────────────────────┘            └───────────────────────────┘
```

**On disaster:**

1. **Boot app servers** from the pre-built templates in Region 2.
2. Promote the Region 2 DB as primary.
3. Repoint DNS to Region 2.

**RTO = 10–30 minutes, RPO = seconds to minutes** (depends on replication lag).

---

### Strategy 3 – Active-Passive (Warm Standby)

- In the DR Region, keep:
  - **App servers alive**, but at a **smaller scale**, so during a disaster you only need to **scale up**.
  - The **database alive**, continuously replicated from the primary.
- The DR Region **may take some traffic**:
  - Some teams send a small share (say **1%**) of traffic to the DR Region.
  - The DR DB acts as a **read replica**, so **reads** are served from the Region 2 database.
  - **Writes** arriving in the DR Region are sent to the **primary Region's DB**.
  - Other teams send **0%** traffic to DR but **regularly test** it: they take the primary down, promote DR to primary and serve all traffic from it, so there are no surprises in a real disaster.

![Warm standby: primary Region with live DB sync to a DR Region where app and DB servers are running](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-012.png)

**On disaster:**

1. **Scale** the app servers (e.g. from 2 to 10).
2. Promote the Region 2 DB as primary.
3. Repoint DNS to Region 2.

**RTO = minutes, RPO = seconds to minutes** (depends on replication lag).

---

### Strategy 4 – Active-Active

- There's **no concept of primary and DR** any more.
- **Both Regions serve real users all the time.**
- If one fails, the other absorbs the traffic, so there's **no downtime at all**.
- The database syncs **in both directions**.

![Active-Active: Mumbai and Singapore Regions both serving users with two-way DB sync](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/02-aws-global-infrastructure/diagram-014.png)

#### Resolving write conflicts in Active-Active

Because both Regions accept writes, **conflicts can happen**:

```
Available balance = 100
Region 1: deposit +10
Region 2: deposit +20
→ When the databases sync, which value is correct?
```

There are three common ways to resolve this:

| Approach | How it works | Example | Trade-off |
|---|---|---|---|
| **Last Write Wins** | The write with the latest timestamp wins. Region 1 deposits +10 at 10:00, Region 2 deposits +20 at 10:01 → balance = **120** (Region 2's write is latest) | **DynamoDB Global Tables** use this approach | Simple, but it **loses data** in cases like this one (the +10 vanishes). Not suitable for money. |
| **Single write primary (global database)** | One Region's DB is the **primary** and takes **all writes**. Other Regions serve **reads** locally and forward writes to the primary. | **Aurora Global Database** | No conflicts, but writes from far-away Regions are slower. |
| **Geo-sharding** | Each user's data "belongs" to one Region (e.g. Mumbai users' data always lives in Mumbai). All reads and writes for that user go to their home Region. | Custom sharding by user location | No conflicts, but if that Region fails its users are affected until failover. |

---

## Quick revision

- **Region** = city or geographic area containing multiple AZs. Pick one based on latency, compliance and service availability.
- **Global services:** IAM, Route 53, CloudFront. **Regional:** EC2, RDS, Lambda, S3.
- **Zonal:** EC2, EBS (live in one AZ). **Multi-AZ automatically:** S3, DynamoDB, Lambda.
- **AZ** = one or more data centers with independent power, cooling and network, 10–100 km apart and linked by low-latency fiber. Use **≥ 2 AZs** for high availability.
- **Local Zone** = a small extension of a Region in another city (EC2, EBS) for ultra-low latency. Other services come from the parent Region.
- **Edge Location (PoP)** = AWS-managed sites for CloudFront, Route 53 and Shield. You don't deploy servers there.
- **RTO** = how long you can be down; **RPO** = how much data you can lose.
- DR strategies from cheapest to most expensive: **Backup & Restore → Pilot Light → Warm Standby → Active-Active**.
- Active-Active conflicts: **Last Write Wins**, **single write primary**, or **geo-sharding**.

---

> ⬅️ Previous [01 · Cloud Service Models & Account Setup](01-aws-account-setup.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [03 · IAM](03-aws-iam.md)
