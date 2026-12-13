# 04 · AWS Networking – Part 3: Security Groups & NACL

> ⬅️ Previous [04 · Networking Part 2 (VPC, Subnets, IGW, NAT)](04b-aws-networking-part-2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [05 · Terraform Part 1](05a-terraform-part-1.md)

---

## Table of Contents

1. [Where Security Groups and NACLs sit](#where-security-groups-and-nacls-sit)
2. [Security Group vs NACL](#security-group-vs-nacl)
3. [Stateful vs Stateless (with examples)](#stateful-vs-stateless-explained)
4. [Traffic flow from a private EC2 to the internet](#traffic-flow-from-a-private-ec2-to-the-internet)
5. [Hands-on: create a Security Group](#hands-on-create-a-security-group)
6. [Hands-on: create a NACL](#hands-on-create-a-nacl)
7. [Quick revision](#quick-revision)

---

## Where Security Groups and NACLs sit

In [Part 2](04b-aws-networking-part-2.md) you built a VPC with a public and a private subnet. Now add the **firewalls**:

- A **NACL** guards each **subnet** (pink bars in the diagram).
- A **Security Group** guards each **instance**, e.g. the EC2 in the private subnet (yellow bar).

![VPC architecture with NACL on each subnet and a Security Group on the EC2 instance](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/diagram-001.png)

```
Internet ──► IGW ──► [ NACL ] ──► Subnet ──► [ Security Group ] ──► EC2
                    (subnet-level)           (instance-level)
            Both must allow the packet, or it's dropped.
```

![Internet → NACL → Subnet → Security Group → EC2: both should allow the packet](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/diagram-002.png)

---

## Security Group vs NACL

| | **Security Group (SG)** | **NACL (Network Access Control List)** |
|---|---|---|
| **Level** | Applied at the **host / instance** level (EC2, RDS, ALB, Lambda in a VPC, …), on the network interface (ENI) | Applied at the **subnet** level, to every resource in the subnet |
| **Analogy** | 🚪 A security guard **outside a particular door** | 🏢 A security guard **outside the building** |
| **State** | **Stateful**: replies are **automatically allowed** | **Stateless**: you must **explicitly** allow both inbound **and** outbound (including replies) |
| **Rule types** | **ALLOW rules only** | **ALLOW and DENY** rules |
| **Default (new custom one)** | All **inbound denied**, all **outbound allowed** | All inbound and outbound **denied** |
| **Rule evaluation** | **All** rules are evaluated together; if any rule allows, traffic is allowed | Rules are evaluated **in order of rule number** (lowest first); the **first match wins**. If nothing matches, the final `*` rule **denies** |
| **Attach to** | Up to 5 SGs per network interface | Exactly **one** NACL per subnet (one NACL can serve many subnets) |
| **Typical use** | Main firewall for each app or tier | Coarse subnet-wide rules, e.g. **block a malicious IP range** |

> 💡 The **default NACL** that comes with a VPC **allows all** traffic in and out. A **custom NACL** you create **denies everything** until you add rules.

---

## Stateful vs Stateless explained

### Security Group = stateful

- **Outbound allowed: HTTPS (443)** → EC2 calls Google. The **response from Google back to EC2 is allowed automatically**. You don't need an inbound rule for it.
- **Inbound allowed: HTTPS (443)** → a user calls EC2. The **response from EC2 back to the user is allowed automatically**. You don't need an outbound rule for it.
- By default **all inbound is denied**, so you only ever write **ALLOW** rules for what you want to open.

### NACL = stateless

- The NACL **doesn't remember** connections. Each packet is checked against the rules on its own.
- So if EC2 calls Google on port 443:
  - The **outbound** NACL rule must allow destination port **443**, **and**
  - The **inbound** NACL rule must allow the **reply**. Replies come back to a random **ephemeral port** (`1024–65535`) on your instance, so the inbound rule must allow that port range.
- It supports **DENY** rules, which is useful for blocking specific IPs.
- **Rule numbers** set priority: a **lower number means higher priority**. If no rule matches, the implicit `*` rule denies the traffic.

**Example NACL (web subnet):**

| Rule # | Direction | Type | Port | Source/Destination | Allow/Deny |
|---|---|---|---|---|---|
| 90 | Inbound | All | All | `203.0.113.0/24` (bad actor) | ❌ DENY |
| 100 | Inbound | HTTPS | 443 | `0.0.0.0/0` | ✅ ALLOW |
| 110 | Inbound | Custom TCP | 1024–65535 | `0.0.0.0/0` (return traffic) | ✅ ALLOW |
| `*` | Inbound | All | All | `0.0.0.0/0` | ❌ DENY |
| 100 | Outbound | HTTPS | 443 | `0.0.0.0/0` | ✅ ALLOW |
| 110 | Outbound | Custom TCP | 1024–65535 | `0.0.0.0/0` (replies to clients) | ✅ ALLOW |
| `*` | Outbound | All | All | `0.0.0.0/0` | ❌ DENY |

Rule 90 is checked before rule 100, so the bad actor is blocked even though rule 100 allows HTTPS from everyone.

> 💡 **SG tip:** a Security Group rule's source can be **another Security Group**. For example, "allow port 8080 only from the ALB's security group". This is the cleanest way to connect tiers without hard-coding IPs.

---

## Traffic flow from a private EC2 to the internet

For a **future EC2 instance in the private subnet** calling the internet, a packet passes through these checks:

![Outgoing and incoming path through SG and NACL rules](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/diagram-003.png)

| Request (going out) | Response (coming back) |
|---|---|
| EC2 instance (private subnet) | Internet |
| ↓ **Outbound** rule of the EC2 **Security Group** | ↓ Internet Gateway |
| ↓ **Outbound** rule of the **private subnet NACL** | ↓ **Inbound** rule of the **public subnet NACL** |
| ↓ **Inbound** rule of the **public subnet NACL** | ↓ NAT Gateway |
| ↓ NAT Gateway | ↓ **Outbound** rule of the **public subnet NACL** |
| ↓ **Outbound** rule of the **public subnet NACL** | ↓ **Inbound** rule of the **private subnet NACL** |
| ↓ Internet Gateway | ↓ **Inbound** rule of the EC2 **Security Group** *(auto-allowed because SGs are stateful)* |
| ↓ Internet | ↓ EC2 instance |

Because NACLs are stateless, each NACL is checked in **both directions** on both the request and the response.

---

## Hands-on: create a Security Group

Go to **VPC → Security → Security groups** (also available under EC2 → Network & Security).

![VPC dashboard – Security groups and Network ACLs in the left menu](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-001.png)

Click **Create security group** and fill in:

- **Name:** e.g. `private-sg-ec2`
- **Description:** e.g. "private ec2, no inbound"
- **VPC:** attach it to **your VPC**
- **Inbound rules:** leave **empty** → **no incoming connection is allowed**
- **Outbound rules:** allow **HTTPS (443)** to `0.0.0.0/0` → the instance can make HTTPS calls out (e.g. download packages via the NAT)

![Create security group – name, VPC, no inbound, outbound HTTPS](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-002.png)

Now, when you **launch an EC2 instance**, select this security group:

![Launch an instance](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-003.png)

Under **Network settings → Edit**: select **your VPC**, the **subnet**, then **Select existing security group** → choose `private-sg-ec2`.

![Network settings – select VPC, subnet and existing security group](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-004.png)

---

## Hands-on: create a NACL

Go to **VPC → Security → Network ACLs → Create network ACL**. Set a **name** (e.g. `private-subnet-NACL`), select the **VPC**, and create it.

![Create network ACL](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-005.png)

A new NACL **denies all** inbound and outbound traffic by default (only the `*` deny rule exists):

![New NACL – inbound rules: only * Deny](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-006.png)

**Set inbound rules:** **Edit inbound rules → Add new rule**, e.g. rule `100`, **All traffic**, source `0.0.0.0/0`, **Allow**. This allows all traffic, for learning purposes.

![Edit inbound rules – rule 100 allow all](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-007.png)

**Set outbound rules:** do the same on the outbound side (e.g. rule `200`, All traffic, `0.0.0.0/0`, Allow).

![Outbound rules – default deny](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-008.png)

![Edit outbound rules – allow all](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-009.png)

> ⚠️ "Allow all" is fine for practice, but in production you'd tighten NACL rules (specific ports plus the ephemeral range) or leave the NACL open and rely mainly on Security Groups.

**Associate the NACL with a subnet:** **Actions → Edit subnet associations**:

![Actions – Edit subnet associations](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-010.png)

Select the **private subnet** and save. A subnet can have only one NACL, so this replaces the default NACL for that subnet.

![Select private-subnet-1b and save](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/04c-aws-networking-part-3/img-011.png)

---

## Quick revision

- **Security Group** = an **instance-level** firewall. **Stateful** (replies auto-allowed), **ALLOW-only** rules, all rules evaluated together. Default: inbound denied, outbound allowed.
- **NACL** = a **subnet-level** firewall. **Stateless** (allow both directions, including ephemeral ports `1024–65535` for replies), supports **ALLOW and DENY**, evaluated by **rule number, lowest first, first match wins**, and ends with an implicit `*` deny.
- **Default NACL allows all; a custom NACL denies all** until you add rules.
- One subnet → exactly one NACL. One instance → up to 5 SGs.
- A packet must pass **both** the NACL **and** the SG.
- Use **SG-to-SG references** to connect tiers (ALB SG → App SG → DB SG).
- Use a NACL **DENY** to block a specific IP or range (SGs can't deny).

---

> ⬅️ Previous [04 · Networking Part 2 (VPC, Subnets, IGW, NAT)](04b-aws-networking-part-2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [05 · Terraform Part 1](05a-terraform-part-1.md)
