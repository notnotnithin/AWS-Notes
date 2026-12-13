# 04 · AWS Networking – Part 2: VPC, Subnets, Route Tables, IGW & NAT Gateway

> ⬅️ Previous [04 · Networking Part 1 (Fundamentals)](04a-aws-networking-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [04 · Networking Part 3 (Security Groups & NACL)](04c-aws-networking-part-3.md)

---

## Table of Contents

1. [From fundamentals to AWS terms](#from-fundamentals-to-aws-terms)
2. [VPC – Virtual Private Cloud](#vpc--virtual-private-cloud)
3. [Subnets](#subnet)
   - [Splitting a VPC into subnets (CIDR math)](#splitting-the-vpc-cidr-into-subnets)
   - [Public vs Private subnets](#public-vs-private-subnet)
4. [Target architecture](#target-architecture-we-will-build)
5. [Hands-on](#hands-on-build-it-step-by-step)
   1. [Create the VPC](#step-1--create-the-vpc)
   2. [Create the public and private subnets](#step-2--create-the-subnets)
   3. [Create and attach an Internet Gateway](#step-3--internet-gateway)
   4. [Create a NAT Gateway](#step-4--nat-gateway)
   5. [Public route table](#step-5--public-route-table)
   6. [Private route table](#step-6--private-route-table)
   7. [Verify](#step-7--verify-with-the-resource-map)
6. [Quick revision](#quick-revision)

---

## From fundamentals to AWS terms

In [Part 1](04a-aws-networking-part-1.md) you covered network, switch, routers, NAT, internet gateway, CIDR and routing tables. If those are clear, AWS networking is easy, because AWS simply gives each concept a managed version:

| Networking fundamental | AWS equivalent |
|---|---|
| A private network with a CIDR range | **VPC** (Virtual Private Cloud) |
| Smaller sub-networks | **Subnet** |
| Routing table | **Route table** |
| NAT router | **NAT Gateway** |
| Internet gateway router | **IGW** (Internet Gateway) |
| Firewall | **Security Group / NACL** (see [Part 3](04c-aws-networking-part-3.md)) |

---

## VPC – Virtual Private Cloud

> A **VPC** is just a **private network block, defined by a CIDR range**, inside an AWS Region.

```
AWS Region (e.g. ap-south-1)
└── VPC  (CIDR: 192.168.0.0/23)
```

- A VPC belongs to **one Region** but **spans all AZs** in that Region.
- It's **logically isolated**: nothing gets in or out unless you configure it.
- Every AWS account has a **default VPC** in each Region (that's what EC2 picks if you don't choose). For real workloads, create your own.
- When you create a VPC, AWS automatically creates a **main (default) route table** with one entry:

| Destination | Target |
|---|---|
| `192.168.0.0/23` (the VPC CIDR) | `local` |

The `local` route means **any host in the VPC can reach any other host in the VPC**. You can't delete this route.

> 💡 **Allowed VPC sizes:** between `/16` (65,536 IPs) and `/28` (16 IPs). Use private ranges (`10.x`, `172.16–31.x`, `192.168.x`), and avoid overlapping CIDRs if you might connect VPCs together later (peering, VPN).

---

## Subnet

> A **big network is divided into smaller sub-networks**: these are **subnets**.

- **A subnet lives in exactly one AZ.** Generally you create **separate subnets for each AZ**.
- Every resource you launch (EC2, RDS, load balancer node, …) goes **into a subnet**.
- Each subnet is associated with **one route table**, which decides where its traffic goes.

### Splitting the VPC CIDR into subnets

VPC `192.168.0.0/23` = 2⁹ = **512 IPs** → roughly 500 hosts.

**Goal:** about **100 IPs per subnet**.

- 2⁶ = 64 → too small, 100 hosts won't fit ❌
- 2⁷ = 128 → perfect fit ✅ → host bits = 7 → prefix = 32 − 7 = **/25**

```
192.168.0.0/25
11000000 . 10101000 . 0000000 | 0 | . 0000000
 ◄──── fixed by VPC (23) ─────►|◄►| ◄ free for hosts (7) ►
                         fixed by subnet (1 bit)
```

With 2 extra subnet bits (/23 → /25) you get **4 subnets** of 128 IPs each:

| Subnet | CIDR | IP range | Total IPs |
|---|---|---|---|
| Subnet-1 | `192.168.0.0/25` | 192.168.0.0 – 192.168.0.127 | 128 |
| Subnet-2 | `192.168.0.128/25` | 192.168.0.128 – 192.168.0.255 | 128 |
| Subnet-3 | `192.168.1.0/25` | 192.168.1.0 – 192.168.1.127 | 128 |
| Subnet-4 | `192.168.1.128/25` | 192.168.1.128 – 192.168.1.255 | 128 |

![Subnet CIDR table with binary ranges](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/diagram-002.png)

> ⚠️ **AWS reserves 5 IPs in every subnet.** In `192.168.0.0/25`:
> `.0` network address · `.1` VPC router · `.2` DNS · `.3` reserved for future use · `.127` broadcast
> So a /25 subnet gives you **128 − 5 = 123 usable IPs**.

### Public vs Private subnet

There are **two types of subnet**. The only difference is the **route table**.

| | **Public subnet** | **Private subnet** |
|---|---|---|
| Route table | **Has** a route to the **Internet Gateway** (`0.0.0.0/0 → igw-…`) | **No** route to the IGW. Internet-bound traffic goes to a **NAT Gateway** (`0.0.0.0/0 → nat-…`) |
| Hosts | Get a **public IP** and can talk **directly** with the internet (both ways) | Only private IPs. Can reach the internet **outbound only**, via NAT |
| Typically holds | Load balancers, NAT Gateways, bastion hosts | Application EC2 instances, databases |

> These are conventions, not hard rules: you *can* put an EC2 or database in a public subnet, but for security you usually shouldn't.

---

## Target architecture we will build

```
AWS Region
└── VPC  192.168.0.0/23                     Main route table: 192.168.0.0/23 → local
    │
    ├── AZ-1a ── Public Subnet-1a  192.168.0.0/25
    │             └── NAT Gateway (Elastic IP)
    │             Public route table:   0.0.0.0/0 → igw-0abc   ───────┐
    │                                                                 ▼
    ├── AZ-1b ── Private Subnet-1b 192.168.0.128/25            Internet Gateway ──► Internet
    │             └── EC2 instance (private IP only)                  ▲
    │             Private route table:  0.0.0.0/0 → nat-1ab1c ──► NAT ─┘
```

![Target architecture: VPC with public subnet + NAT GW in AZ-1a, private subnet + EC2 in AZ-1b, IGW](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/diagram-013.png)

*(Blue circle = NAT Gateway, red circle = Internet Gateway.)*

**How the private EC2 reaches the internet:** EC2 (private subnet) → private route table → **NAT Gateway** (public subnet) → public route table → **Internet Gateway** → Internet.

---

## Hands-on: build it step by step

### Step 1 – Create the VPC

Go to **All services → VPC**.

![VPC service in console](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-001.png)

Create the VPC in your chosen Region: click **Create VPC**.

![Create VPC](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-002.png)

Fill in the details:

- **Resources to create:** choose **VPC only**, because you'll set up everything else yourself to learn it. ("VPC and more" creates subnets, IGW, NAT and route tables automatically.)
- **Name:** e.g. `my-vpc`
- **IPv4 CIDR:** `192.168.0.0/23` → about **512 IPs**

![VPC settings – VPC only, name, CIDR](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-003.png)

The VPC is created. Notice the **main (default) route table** that was created with it:

![VPC created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-004.png)

![Main route table with local route](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-005.png)

### Step 2 – Create the subnets

Go to **VPC → Subnets → Create subnet**.

![Subnets page](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-006.png)

![Create subnet button](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-007.png)

Select the **VPC** in which this subnet should be created:

![Select VPC](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-008.png)

**Public subnet:** name → **AZ** (e.g. `ap-south-1a`) → subnet CIDR `192.168.0.0/25` → **Create subnet**.

![Public subnet – name, AZ, CIDR](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-009.png)

Because it's a **public** subnet, any EC2 instance launched in it should **automatically get a public IPv4 address**, which it uses to talk through the Internet Gateway.

Select the public subnet → **Actions → Edit subnet settings** → tick **Enable auto-assign public IPv4 address** → **Save**.

![Actions – Edit subnet settings](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-010.png)

![Enable auto-assign public IPv4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-011.png)

**Private subnet:** create another subnet in a **different AZ** (e.g. `ap-south-1b`) with CIDR `192.168.0.128/25`.

![Private subnet – name, AZ, CIDR](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-012.png)

![Subnets created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-013.png)

EC2 instances in the private subnet **don't need public IPv4 addresses**, so leave auto-assign off.

> 📝 You'll set up the route tables for each subnet **after** creating the Internet Gateway and NAT Gateway.

### Step 3 – Internet Gateway

> An **Internet Gateway (IGW)** is the **gate between your VPC and the internet**.

**Two things are required** for a host to talk to the internet through the IGW:

1. Its **subnet's route table** must have a route to the IGW.
2. The **host must have a public IP** (or an Elastic IP).

The IGW is **horizontally scaled, redundant and highly available** (AWS-managed), and **one VPC can have only one IGW**.

Go to **VPC → Internet gateways → Create internet gateway**, give it a name and create it.

![Create internet gateway](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-014.png)

![Name and create](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-015.png)

The new IGW is **Detached**. Click **Actions → Attach to VPC**:

![Attach to VPC](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-016.png)

Select your VPC and click **Attach internet gateway**:

![Select VPC and attach](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-017.png)

### Step 4 – NAT Gateway

> A **NAT Gateway** is the **gate between the private network and the public network**.

- It **removes the sender's private IP** (e.g. `192.168.0.130`) and **replaces it with its own public IP**.
- It sends the packet out through the **Internet Gateway**.
- When the response comes back, it **remembers who asked** and forwards the response to that host.

**Another major advantage: NAT only supports outgoing connections.**

- Any packet arriving from the internet **without a matching entry** in the NAT's mapping table is **dropped**.
- In other words, the conversation **must be started by the private host**. Only then does the NAT have an entry in its mapping table.
- This is why private-subnet instances can download updates but **can't be reached from the internet**.

(The NAT translation flow is the same one shown in [Part 1 → NAT](04a-aws-networking-part-1.md#nat--network-address-translation).)

Go to **VPC → NAT gateways → Create NAT gateway**.

![NAT gateways page](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-018.png)

![Create NAT gateway](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-019.png)

Enter the details:

![NAT gateway settings](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-020.png)

- **Name:** e.g. `my-nat`
- **Subnet:** choose the **PUBLIC subnet**. The NAT Gateway needs to talk to the Internet Gateway, so it must sit in a public subnet.
- **Connectivity type:** Public
- **Elastic IP:** click **Allocate Elastic IP**.
  - An Elastic IP is a **stable public IP address** that doesn't change even if the service restarts.
  - Why it must be permanent: websites send replies to the NAT's public address. If that address kept changing, replies would get lost.

> 💰 **Cost warning:** the **NAT Gateway** (charged per hour plus per GB processed) and the **Elastic IP** are both **chargeable**. **Delete them** when you're done practising.

> 🏗️ **Production tip:** a NAT Gateway lives in **one AZ**. For high availability, create **one NAT Gateway per AZ** and point each private subnet's route table to the NAT in its own AZ.

### Step 5 – Public route table

Go to **VPC → Route tables → Create route table**.

![Create route table](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-021.png)

Enter a name (e.g. `public-rt`), choose your VPC and click **Create route table**:

![Name and VPC](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-022.png)

Since this is the **public** route table, add a route to the **Internet Gateway**: **Routes → Edit routes**.

![Route table – Edit routes](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-023.png)

![Edit routes](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-024.png)

Add `0.0.0.0/0` → **Target: Internet Gateway** (`igw-…`) → **Save**.

![Add route 0.0.0.0/0 to IGW](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-025.png)

| Destination | Target |
|---|---|
| `192.168.0.0/23` | `local` |
| `0.0.0.0/0` | `igw-0abc…` |

Now connect this route table to the public subnet: **Actions → Edit subnet associations**.

![Actions – Edit subnet associations](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-026.png)

Select the **public subnet** and save:

![Select public subnet](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-027.png)

✅ The public route table is set.

### Step 6 – Private route table

Now set up the **private** route table: **Create route table** → name (e.g. `private-rt`) → select the VPC.

![Create private route table](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-028.png)

Because this table is for the **private subnet**, add a route to the **NAT Gateway**:

![Edit routes – private](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-029.png)

![Add route 0.0.0.0/0 to NAT gateway](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-030.png)

| Destination | Target |
|---|---|
| `192.168.0.0/23` | `local` |
| `0.0.0.0/0` | `nat-1ab1c…` |

Associate this route table with the **private subnet**:

![Edit subnet associations – private](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-031.png)

![Private subnet associated](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-032.png)

✅ **Done!**

### Step 7 – Verify with the resource map

Go to **VPC → select your VPC → Resource map**. It shows the VPC, subnets, route tables and gateways, and how they're connected:

![Your VPCs](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-033.png)

![VPC resource map showing subnets, route tables, IGW and NAT](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04b-aws-networking-part-2/img-034.png)

### Clean-up checklist (to avoid charges)

1. Delete the **NAT Gateway** and wait until it shows *Deleted*.
2. **Release the Elastic IP** (VPC → Elastic IPs → Actions → Release).
3. Then delete the VPC (this removes its subnets, route tables and the detached IGW).

---

## Quick revision

- **VPC** = your private network in a Region, defined by a CIDR (`/16`–`/28`). It comes with a main route table containing `VPC-CIDR → local`.
- **Subnet** = a slice of the VPC CIDR **in one AZ**. AWS reserves **5 IPs** per subnet.
- **Public subnet** = its route table has `0.0.0.0/0 → IGW`, and instances get public IPs.
- **Private subnet** = its route table has `0.0.0.0/0 → NAT GW`, and instances have private IPs only.
- **IGW** = the gate between the VPC and the internet. One per VPC; attach it to the VPC.
- To use the internet directly you need **(1)** a route to the IGW and **(2)** a public IP.
- **NAT Gateway** = lives in a **public subnet**, has an **Elastic IP**, and allows **outbound-only** internet access for private subnets. It's chargeable, so delete it after practice.
- A route table does nothing until it's **associated** with a subnet.

---

> ⬅️ Previous [04 · Networking Part 1 (Fundamentals)](04a-aws-networking-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [04 · Networking Part 3 (Security Groups & NACL)](04c-aws-networking-part-3.md)
