# 06 · EC2 – Elastic Compute Cloud

> ⬅️ Previous [05 · Terraform Part 2](05b-terraform-part-2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [07 · Auto Scaling Group](07-aws-auto-scaling-group.md)

---

## Table of Contents

1. [What is EC2?](#what-is-ec2)
2. [EC2 components](#ec2-components)
   1. [AMI – Amazon Machine Image](#1-ami--amazon-machine-image)
   2. [Instance type (and what a vCPU is)](#2-instance-type)
   3. [Key pair](#3-key-pair)
   4. [Network settings](#4-network-settings)
   5. [Storage – EBS volume & file systems](#5-storage--ebs-volume-and-file-system)
3. [Hands-on: launch EC2 and deploy a Spring Boot app](#hands-on-deploy-a-spring-boot-app-on-ec2)
4. [Problem 1 – the app stops when SSH closes → systemd](#problem-1--the-app-stops-when-you-close-ssh)
5. [Problem 2 – the public IP changes on restart → Elastic IP](#problem-2--public-ip-changes-after-stopstart)
6. [Extra: instance lifecycle, user data, pricing options](#extra-good-to-know)
7. [Quick revision](#quick-revision)

---

## What is EC2?

> **EC2 (Elastic Compute Cloud)**: think of it as **renting a virtual computer (virtual machine)** in an AWS data center.

Each EC2 instance behaves like an **independent computer** where you can:

- access it remotely via **SSH**
- **install any software** (Java, MySQL, Nginx, …)
- **run your applications 24/7**
- **pay only for what you use** (per second for Linux)

Under the hood, one **physical server** (CPU, RAM, SSD) runs a **hypervisor (AWS Nitro)**, which carves the hardware into many isolated VMs, each with its own OS and size:

![Physical server → AWS Nitro hypervisor → EC2-1 (Ubuntu, 2 vCPU, 4 GB), EC2-2 (Windows, 4 vCPU, 8 GB), EC2-3 (Amazon Linux, 8 vCPU, 16 GB)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/diagram-001.png)

EC2 is the classic **IaaS** service (see [01 · Service Models](01-aws-account-setup.md#iaas--infrastructure-as-a-service)).

---

## EC2 components

When you click **Launch instance**, you choose:

1. **AMI** (Amazon Machine Image)
2. **Instance type**
3. **Key pair**
4. **Network settings**
5. **EBS volume** (storage)
6. **File system** (optional)

### 1. AMI – Amazon Machine Image

> A **pre-configured template** used to launch EC2 instances.

![Launch an instance – Application and OS Images (AMI)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-001.png)

Think of it this way: without an AMI, it's like buying a **laptop with no OS installed**. The hardware exists, but there's nothing to boot, so you can't use it.

When you launch an EC2 instance from an AMI, AWS creates a new VM using **everything stored in that AMI**.

AMI sources:

- **AWS-provided:** Amazon Linux 2023, Ubuntu, Windows, Red Hat, SUSE, Debian, macOS, …
- **AWS Marketplace / community:** pre-built images, e.g. with a database or firewall installed
- **Your own custom AMI**

**Custom AMI example:**

1. Launch an EC2 instance and configure it the way you want: OS, **Java**, **Git**, **Nginx**, **Docker**, other software, system configuration…
2. **Create an AMI** from that instance (**EC2 → Instance → Actions → Image and templates → Create image**).
3. The AMI now contains the **OS + installed packages + system configuration**.
4. Every new EC2 launched from this custom AMI has all of that **ready immediately**.

```
        Configure EC2 (Amazon Linux + Java + Git + Docker)
                          │
                   Create custom AMI
                  ┌───────┴───────┐
             Launch EC2       Launch EC2
     (Amazon Linux + Java + Git + Docker already installed)
```

> 💡 Custom AMIs make new servers boot **fast and identical**, which is very useful with [Auto Scaling](07-aws-auto-scaling-group.md). AMIs are **Region-specific**, but you can copy them to other Regions.

### 2. Instance type

Choose the **server size** (vCPU, RAM, network):

![Instance type – t3.micro, 2 vCPU, 1 GiB memory, free tier eligible](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-002.png)

**Naming:** `t3.micro` → **family** `t` + **generation** `3` + **size** `micro`. (Extra letters may follow the generation: `g` = Graviton/ARM, e.g. `m7g`; `a` = AMD; `i` = Intel; `n` = extra networking; `d` = local NVMe disk.)

| Family | Purpose | Typical use |
|---|---|---|
| **t** | **Burstable**: low baseline CPU with credits to burst | Dev/test, small websites, low-traffic apps |
| **m** | **General purpose** (balanced CPU and RAM) | Most application servers |
| **c** | **Compute optimised** (more CPU) | Batch processing, video encoding, high-performance web servers |
| **r** | **Memory optimised** (more RAM) | In-memory caches, large databases |
| i / d | Storage optimised | High I/O databases, data warehousing |
| p / g / inf / trn | Accelerated (GPU / ML chips) | ML training and inference, graphics |

**Sizes** (smallest to largest): `nano → micro → small → medium → large → xlarge → 2xlarge → 4xlarge → …`. Each step up roughly **doubles** the vCPU and RAM.

#### What is a vCPU?

![4-core CPU, each core with 2 hardware threads = 8 vCPUs](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/diagram-003.png)

- Suppose the physical CPU has **4 cores**, and each core runs **2 hardware threads** (hyper-threading).
- That gives **8 vCPUs** in total: **1 vCPU = 1 hardware thread**.
- When you pick `t3.micro` (**2 vCPU**), you might get **Core-1 Thread-1 = vCPU1** and **Core-1 Thread-2 = vCPU2**, i.e. one physical core.

> (Graviton/ARM instances have no hyper-threading, so there **1 vCPU = 1 physical core**.)

### 3. Key pair

An **SSH key pair** lets you **securely log in to EC2 without a password**.

![Key pair (login) – select or create new key pair](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-003.png)

![Create key pair – name, RSA/ED25519, .pem/.ppk](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-004.png)

- **Private key (`.pem`)**: **downloaded to your machine** (only once, so keep it safe). Use `.ppk` if you use PuTTY on Windows.
- **Public key**: **stored inside the EC2 instance** in `~/.ssh/authorized_keys`.

**How login works:**

1. You connect using your **private key**. The SSH client creates a **signature** with it.
2. The EC2 instance already has the matching **public key** and uses it to **verify the signature**.
3. If verification succeeds, **access is granted**. The private key never leaves your machine.

> ⚠️ If you lose the `.pem` file, you can't download it again. You'd need EC2 Instance Connect / Session Manager, or to replace the key. **Never commit `.pem` files to Git.**

### 4. Network settings

You've already covered **VPC and subnets** ([Networking Part 2](04b-aws-networking-part-2.md)) and **security groups** ([Part 3](04c-aws-networking-part-3.md)).

![Network settings – VPC, subnet, auto-assign public IP, security group](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-005.png)

- **An EC2 instance is created inside a particular subnet**, either public or private.
- **Auto-assign public IP:** enable it if you want to reach the instance from the internet.
- **Firewall (security groups):** create one or pick an existing one. The default wizard opens **SSH (22) from `0.0.0.0/0`**, which is fine for a quick lab but should be **restricted to "My IP"** in real use.

### 5. Storage – EBS volume and file system

![Configure storage – 8 GiB gp3 root volume, file systems options](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-006.png)

| | What it is |
|---|---|
| **Disk (EBS volume)** | The **root volume** is the primary disk attached to the instance, where the **OS and its essential files** live (default 8 GiB **gp3**). You can **add more volumes** if needed. See [09 · EBS](09-aws-elastic-block-store.md). |
| **File system (EFS / FSx / S3 Files)** | A **shared** network file system: **multiple EC2 instances can read and write the same files**. |

**That's everything you need to create an EC2 instance.** Click **Launch instance**:

![Instances list – myec2 running, t3.micro, public IPv4 shown](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-007.png)

---

## Hands-on: deploy a Spring Boot app on EC2

Next you'll install a JDK and deploy a simple Spring Boot project.

### A. SSH into the instance

```bash
# 1. Move the private key from Downloads to the hidden .ssh folder
mv ~/Downloads/my-ec2-key.pem ~/.ssh/

# 2. Set the correct permission (owner read-only). SSH refuses keys that others can read.
chmod 400 ~/.ssh/my-ec2-key.pem

# 3. Connect (the default user for Amazon Linux is ec2-user; for Ubuntu it's ubuntu)
ssh -i ~/.ssh/my-ec2-key.pem ec2-user@<EC2-public-IP>
# e.g.
ssh -i ~/.ssh/my-ec2-key.pem ec2-user@13.232.14.79
```

![SSH login to Amazon Linux 2023](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-008.png)

### B. Install Java 17

```bash
# Install Amazon Corretto (AWS's free OpenJDK distribution)
sudo yum install -y java-17-amazon-corretto-devel     # (dnf also works on Amazon Linux 2023)

# Verify the installation
java -version
```

![java -version shows Corretto 17](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-009.png)

### C. Build the Spring Boot JAR (on your laptop)

A simple controller:

```java
@RestController
public class DemoController {
    @GetMapping("/")
    public String hello() {
        return "Hi all - from shrayansh";
    }
}
```

```bash
mvn clean package
# The JAR is created in the target/ folder, e.g. target/demo-0.0.1-SNAPSHOT.jar
```

![mvn clean package – BUILD SUCCESS, jar in target folder](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-010.png)

### D. Upload the JAR to EC2

```bash
# On your local machine (new terminal)
scp -i ~/.ssh/my-ec2-key.pem \
    ~/Downloads/demo/target/demo-0.0.1-SNAPSHOT.jar \
    ec2-user@13.232.14.79:/home/ec2-user/
```

![scp upload 100%](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-011.png)

### E. Run the app

```bash
java -jar demo-0.0.1-SNAPSHOT.jar
```

![Spring Boot started on port 8080](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-012.png)

### F. Test it, and fix the security group

```bash
curl http://13.232.14.79:8080/
```

![curl hangs – cannot connect](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-013.png)

**You can't connect to the server. Why?** You're hitting port **8080**, so check the **security group's inbound rules**. Currently only **22 (SSH)** and **80 (HTTP)** are allowed, and **8080 isn't**:

![Security group inbound rules – only 80 and 22](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-014.png)

**Update the inbound rules:** add **Custom TCP, port 8080, source `0.0.0.0/0`** (or your IP):

![Inbound rules now include 8080](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-015.png)

Test again:

![curl returns 'Hi all - from shrayansh'](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-016.png)

![Browser shows the response on port 8080](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/06-aws-ec2/img-017.png)

✅ The app is reachable.

---

## Problem 1 – the app stops when you close SSH

If you **close the SSH session, the app stops**, because it was a child process of your shell.

**Solution:** in production, run the app as a **systemd service** (a daemon).

```
Linux boots → systemd starts → reads *.service files → loads them → waits for start/stop commands
```

**A. Create a unit file**

```bash
sudo nano /etc/systemd/system/myapp.service
```

**B. Describe how to start the service**

```ini
[Unit]
Description=Spring Boot Application
After=network.target

[Service]
User=ec2-user
# How to start the service
ExecStart=/usr/bin/java -jar /home/ec2-user/demo-0.0.1-SNAPSHOT.jar
# If the app crashes (or the VM restarts), start it again
Restart=always

[Install]
# Start it after Linux finishes booting into normal multi-user mode
WantedBy=multi-user.target
```

**C.** Save the file.

**D. Reload systemd** so it knows about the new service:

```bash
sudo systemctl daemon-reload
```

**E. Enable auto-start on boot:**

```bash
sudo systemctl enable myapp
```

**F. Start the app.** Linux is now responsible for keeping it running:

```bash
sudo systemctl start myapp
sudo systemctl status myapp       # check it's active (running)
journalctl -u myapp -f            # follow the app's logs
```

Test it by **stopping and starting the instance**: the app comes back automatically, with no manual start needed.

---

## Problem 2 – public IP changes after stop/start

If you **stop** the EC2 instance and **start** it again, its **public IPv4 address changes**. Anyone using the old IP can no longer reach it.

**Solution: an Elastic IP**, a **static public IP that doesn't change**.

Steps (AWS Console):

1. **EC2 → Elastic IPs**
2. Click **Allocate Elastic IP address** → **Allocate**
3. Select the new Elastic IP
4. **Actions → Associate Elastic IP address**
5. **Instance:** select your EC2 instance
6. Click **Associate**

> 💰 AWS charges for **all public IPv4 addresses**, including Elastic IPs, whether attached or idle. **Release** Elastic IPs you no longer need.
> In real systems you usually put EC2 behind a **load balancer** ([08 · ALB](08-aws-application-load-balancer.md)) with a DNS name, rather than relying on a single instance's IP.

---

## Extra: good to know

### Instance lifecycle

| Action | What happens |
|---|---|
| **Stop** | The instance shuts down. **EBS root volume data is kept.** You don't pay for compute, but you **do** pay for EBS storage. The public IP is released (unless it's an Elastic IP). |
| **Start** | Usually moves to new underlying hardware. A new public IP is assigned. |
| **Reboot** | Restarts the OS on the same host. The IP is kept. |
| **Terminate** | The instance is **deleted**. The root EBS volume is deleted by default (*Delete on termination*). Not reversible. |
| **Hibernate** | RAM contents are saved to EBS, so the instance resumes where it left off. |

### User data (bootstrap script)

Under **Advanced details → User data**, you can supply a script that runs **once at first boot**, for example to install Java and start your app automatically:

```bash
#!/bin/bash
yum install -y java-17-amazon-corretto-headless
# download the app jar from S3, write systemd unit, start it…
```

### Pricing options

| Option | Best for | Savings vs On-Demand |
|---|---|---|
| **On-Demand** | Short-term, unpredictable workloads. Pay per second, no commitment. | – |
| **Savings Plans / Reserved Instances** | Steady usage. Commit to 1 or 3 years. | Up to ~72% |
| **Spot Instances** | Fault-tolerant, flexible jobs. Uses spare capacity that AWS can reclaim with a **2-minute warning**. | Up to ~90% |
| **Dedicated Hosts / Instances** | Compliance or licensing needs that require dedicated hardware | – (costs more) |

### Connecting without SSH keys

- **EC2 Instance Connect**: browser-based SSH from the console.
- **Systems Manager Session Manager**: shell access through IAM, with **no inbound port 22 needed**. This is the most secure option and ideal for instances in **private subnets**.

---

## Quick revision

- **EC2** = a rented virtual machine (IaaS) on AWS Nitro. Pay per use.
- **AMI** = the OS + software template. Create **custom AMIs** for fast, identical servers.
- **Instance type** = family (t, m, c, r, …) + generation + size. **vCPU = one hardware thread.**
- **Key pair** = the private `.pem` stays with you (`chmod 400`), the public key sits in `~/.ssh/authorized_keys` on the instance.
- **Network** = the instance lives in a subnet. The **security group** must allow your port (e.g. **8080**).
- **Storage** = EBS root volume (8 GiB gp3 by default) + optional extra volumes + shared EFS.
- Deploy: `ssh` → install Java → `scp` the JAR → `java -jar`.
- Keep the app running after logout and reboot → **systemd service** (`daemon-reload`, `enable`, `start`).
- Keep a fixed public IP across stop/start → **Elastic IP** (it's charged, so release it when done).

---

> ⬅️ Previous [05 · Terraform Part 2](05b-terraform-part-2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [07 · Auto Scaling Group](07-aws-auto-scaling-group.md)
