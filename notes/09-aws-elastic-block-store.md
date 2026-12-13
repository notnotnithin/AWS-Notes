# 09 · EBS – Elastic Block Store

> ⬅️ Previous [08 · Application Load Balancer](08-aws-application-load-balancer.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 1](10a-aws-s3-part-1.md)

---

## Table of Contents

1. [Storage in AWS: EBS vs S3](#storage-in-aws)
2. [What is EBS?](#what-is-ebs)
3. [Root volume vs additional volumes](#root-volume-vs-additional-volumes)
4. [Block storage, and HDD vs SSD](#block-storage-and-hdd-vs-ssd)
5. [EBS volume types](#ebs-volume-types)
6. [Hands-on: add a new EBS volume to EC2](#hands-on-add-a-new-ebs-volume-to-an-ec2-instance)
   1. [Create the volume (type + AZ)](#step-1--create-the-volume)
   2. [Attach it to EC2](#step-2--attach-the-volume-to-ec2)
   3. [Create a file system](#step-3--create-a-file-system)
   4. [Mount it](#step-4--mount-it)
   5. [Test it](#step-5--test-it)
7. [Delete on termination](#delete-on-termination)
8. [Extra: snapshots, resizing, encryption, EBS vs instance store vs EFS](#extra-good-to-know)
9. [Quick revision](#quick-revision)

---

## Storage in AWS

Storage comes in two main flavours that you'll use all the time:

| **EBS (Elastic Block Store)** | **S3 (Simple Storage Service)** |
|---|---|
| A **virtual hard disk** attached to an EC2 instance | **Object storage** over HTTP, accessed via API |
| Block storage, mounted as a drive (`/`, `/data`) | Stores files as objects in buckets, with practically unlimited size |
| Lives in **one AZ**, used by EC2 | Regional, accessible from anywhere with permission |

This note focuses on **EBS**. S3 is covered in [10 · S3](10a-aws-s3-part-1.md).

---

## What is EBS?

When you launch an EC2 instance, it needs a **disk** to store:

- the operating system
- boot files
- installed software
- configuration files
- …

In AWS, the most common disk for EC2 is **Amazon EBS**. So:

> **EBS = the virtual hard disk for EC2 instances.**

- It's **network-attached**: the disk lives on separate storage servers in the same AZ and is connected to your instance over AWS's network.
- It's **persistent**: data survives **stop/start** of the instance (unlike instance-store disks).
- It's **replicated within its AZ** automatically, to protect against hardware failure.
- It can be **detached** from one instance and **attached** to another (in the same AZ).

You already configured EBS when launching EC2 (the **Configure storage** step):

![EC2 Configure Storage – root volume (disk) and file systems](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-003.png)

---

## Root volume vs additional volumes

- The volume you configured at launch is the **root volume**, where the **OS and boot files** live.
- If you need **more disk space**, e.g. for a database, images or logs, you can **add more EBS volumes**:

```
                      ┌──► OS files            → EBS volume (root volume)
EC2 instance ──► Attached EBS volumes ──► Application files → EBS volume 2
                      └──► Logs                → EBS volume 3
```

![EC2 instance with root volume, app-files volume and logs volume](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/diagram-005.png)

> 💡 Keeping data on a **separate volume** from the OS is good practice: you can resize, snapshot or move it to another instance on its own.

---

## Block storage, and HDD vs SSD

**EBS provides block storage**: data is read and written in **fixed-size chunks called blocks**.

An EBS volume can be backed by either:

| **HDD (Hard Disk Drive)** | **SSD (Solid State Drive)** |
|---|---|
| **Mechanical**: spinning **platters**, each divided into **tracks**, each track into **sectors**, with a moving **read/write arm** | **Electronic**: no moving head, no platter; uses **flash memory cells** |
| **Reading block 9000:** (1) move the head to the correct track, (2) wait for the platter to rotate to the correct sector, (3) read the data, (4) send it to the OS | **Reading block 9000:** (1) the SSD controller maps the block to a flash location, (2) reads the cells electronically, (3) returns the data |
| ✅ Good for: **large sequential** reads/writes (big log files, backups, streaming) | ✅ Good for: **random** reads/writes, **low-latency** workloads |
| ❌ Bad for: **random small** reads/writes and very low-latency workloads, because the head keeps moving | ❌ Bad for: very large, low-cost archival storage, because it's more expensive than HDD |

![HDD platter with tracks and sectors](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/diagram-008.png)

**Two terms to know:**

- **IOPS** (Input/Output Operations Per Second): how many reads/writes per second. Matters for **random** access, e.g. databases.
- **Throughput**: how much **data** is transferred per second (MB/s). Matters for **sequential** access, e.g. log processing.

---

## EBS volume types

![Create volume – volume type options gp3, gp2, io1, io2, sc1, st1, magnetic](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-004.png)

| Type | Media | Use |
|---|---|---|
| **gp3** (General Purpose SSD) | SSD | General-purpose workloads. You can configure **IOPS and throughput independently** of size (baseline 3,000 IOPS, 125 MB/s). Good for boot volumes, medium apps and medium-sized databases. **The default and best choice in most cases.** |
| gp2 (General Purpose SSD, older) | SSD | IOPS scale with size (3 IOPS/GB). Prefer gp3 for new volumes. |
| **io2 / io2 Block Express** (Provisioned IOPS SSD) | SSD | **I/O-intensive** apps such as **high-performance databases**. Very high, consistent IOPS and the highest durability. Supports **Multi-Attach**. |
| io1 (Provisioned IOPS SSD, older) | SSD | Same idea as io2, previous generation. |
| **st1** (Throughput Optimized HDD) | HDD | **Large sequential/streaming** workloads where **throughput matters more than IOPS** (big data, log processing). Can't be a boot volume. |
| sc1 (Cold HDD) | HDD | Infrequently accessed data; the lowest-cost EBS. Can't be a boot volume. |
| Magnetic (standard) | HDD | Previous generation, legacy. |

---

## Hands-on: add a new EBS volume to an EC2 instance

### Step 1 – Create the volume

**EC2 → Elastic Block Store → Volumes → Create volume**

**a) Select the volume type**, e.g. **gp3**, and a **size** (e.g. 17 GiB).

**b) Select the AZ and click Create.**

> ⚠️ **An EC2 instance can attach an EBS volume only if both are in the same AZ.**

![EC2 in AZ-1 can attach an EBS volume in AZ-1 but not one in AZ-2](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/diagram-009.png)

> To move a volume to another AZ: take a **snapshot** → create a new volume from the snapshot in the target AZ.

### Step 2 – Attach the volume to EC2

Attaching an EBS volume to an EC2 instance means the **OS running inside the instance can now detect and access the volume as a block device**.

**Volumes → select the new volume → Actions → Attach volume**

![Volumes list – Actions → Attach volume](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-005.png)

- **Instance:** select the instance to attach this volume to (only instances in the **same AZ** are listed).
- **Device name:** e.g. `/dev/sdf`. This exposes the volume to the instance under that name, a bit like a **reference name** for the volume. On modern Nitro instances, Linux shows it as an NVMe device such as `/dev/nvme1n1` or `/dev/nvme2n1`.

![Attach volume – instance and device name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-006.png)

#### But a raw block device isn't usable yet

EBS provides **raw block storage**. Internally it only keeps block-level information:

| Block number | Data |
|---|---|
| 0 | Data block |
| 1 | Data block |
| 2 | Data block |
| 3 | Empty |
| 4 | Data block |

**EBS doesn't understand files** like `/data/xyz.png` or `/data/file.txt`. It only stores and retrieves **blocks**.

You need a **file system** for that. The file system knows **which blocks belong to which file**, e.g. `/data/xyz.png → blocks 10, 11, 18, 25`, and asks EBS for those blocks. It also maintains **metadata**:

- file name
- file size
- permissions
- owner
- timestamps
- …

**Without a file system, the OS sees only a raw disk.**

### Step 3 – Create a file system

**a) Connect to the EC2 instance:**

```bash
ssh -i ~/.ssh/my-ec2-key.pem ec2-user@13.206.221.46
```

**b) Check the attached disks:**

```bash
lsblk
```

![lsblk – nvme0n1 (8G root, mounted at /) and nvme2n1 (17G, no mountpoint)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-007.png)

`nvme0n1` is the 8 GB root disk (mounted at `/`). **`nvme2n1` (17 GB) is the new volume, with no mount point yet.**

**c) Check whether a file system already exists:**

```bash
sudo file -s /dev/nvme2n1
# Output "/dev/nvme2n1: data" means NO file system yet (raw disk)
```

![file -s shows 'data' = no filesystem](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-008.png)

> ⚠️ Only create a file system on an **empty** volume. Running `mkfs` on a volume with data **erases it**.

**d) Create the file system** (XFS is the default on Amazon Linux; ext4 is also common):

```bash
sudo mkfs -t xfs /dev/nvme2n1

# verify
sudo file -s /dev/nvme2n1
# → SGI XFS filesystem data ...
```

![mkfs -t xfs, then file -s shows XFS filesystem](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-009.png)

### Step 4 – Mount it

> A **mount point** is a **directory where the disk becomes accessible**.

```
EC2 instance (Linux)
/            ← root file system (on the root EBS volume)
├── var/
├── etc/
└── data/    ← if another EBS volume is mounted here, it's a different file system
```

When you access `/data/file.txt`:

- `/` → goes to the **root file system** on the root volume
- `data` → Linux sees it's a **mount point** and switches to the **other EBS volume**
- `file.txt` → is read from **that** EBS volume

Create the directory. At this point **it's just an ordinary directory**:

```bash
sudo mkdir /data
```

Now mount the volume on it:

```bash
sudo mount /dev/nvme2n1 /data
lsblk          # nvme2n1 now shows MOUNTPOINT /data
```

![lsblk shows nvme2n1 mounted at /data](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-010.png)

### Step 5 – Test it

```bash
echo "Hello" | sudo tee /data/demo.txt   # should land on the NEW EBS volume
echo "Hello" | sudo tee demo.txt         # (in /home/ec2-user) lands on the ROOT EBS volume
```

![Writing demo.txt to /data and to home directory](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-011.png)

Check where each file lives:

```bash
df -h                  # lists all file systems; /dev/nvme2n1 17G mounted on /data
df -h demo.txt         # → /dev/nvme0n1p1 mounted on /     (root volume)
df -h /data/demo.txt   # → /dev/nvme2n1   mounted on /data (new volume)
```

![df -h shows demo.txt on root volume and /data/demo.txt on nvme2n1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/09-aws-elastic-block-store/img-012.png)

#### Make the mount survive a reboot

A `mount` command is **lost after reboot**. To make it permanent, add it to `/etc/fstab` using the volume's UUID:

```bash
sudo blkid /dev/nvme2n1                  # copy the UUID
sudo cp /etc/fstab /etc/fstab.bak        # back up fstab first
echo 'UUID=<your-uuid>  /data  xfs  defaults,nofail  0  2' | sudo tee -a /etc/fstab
sudo umount /data && sudo mount -a       # test: should mount without errors
```

`nofail` lets the instance still boot if the volume is ever missing.

---

## Delete on termination

**EC2 → Instance → Storage tab → check your EBS volumes → *Delete on termination***

| Volume | Default | Meaning |
|---|---|---|
| **Root volume** (created at launch) | **Yes** | Deleted automatically when the instance is terminated |
| **Additional volume** (created separately and attached) | **No** | **Not** deleted when the instance is terminated, so the data survives |

That's usually fine for data volumes. You can change it with the CLI/API, or delete the volume manually when you no longer need it.

> 💰 Unattached ("available") volumes **still cost money**. Clean them up after practice.

---

## Extra: good to know

### Snapshots (backups)

- A **snapshot** is a **point-in-time backup** of an EBS volume, stored in **S3** (managed by AWS; you don't see the bucket).
- Snapshots are **incremental**: only blocks that changed since the last snapshot are saved.
- You can **create a new volume from a snapshot**, in **any AZ**, or copy it to **another Region**. This is how you move or replicate disks.
- AMIs are built on top of snapshots.
- Automate them with **Amazon Data Lifecycle Manager** or **AWS Backup**.

### Resizing (Elastic Volumes)

You can **increase size**, **change type** (e.g. gp2 → gp3) or **adjust IOPS/throughput** **while the volume is in use**: **Actions → Modify volume**. Then grow the file system inside Linux:

```bash
sudo xfs_growfs -d /data       # XFS
# sudo resize2fs /dev/nvme2n1  # ext4
```

> You **can't shrink** an EBS volume.

### Encryption

- Tick **Encrypt** (uses KMS) when creating the volume. Data at rest, snapshots and data in transit to the instance are all encrypted, with almost no performance impact.
- You can enable **encryption by default** for the whole Region in EC2 settings.

### Multi-Attach

**io1/io2** volumes can be attached to **up to 16 Nitro instances in the same AZ** at once. This needs a cluster-aware file system. Normally, one volume is attached to one instance.

### EBS vs Instance Store vs EFS vs S3

| | **EBS** | **Instance store** | **EFS** | **S3** |
|---|---|---|---|---|
| Type | Block (network disk) | Block (physical disk on the host) | File (NFS) | Object |
| Persistence | ✅ Survives stop/start | ❌ **Lost** on stop/terminate | ✅ | ✅ |
| Shared? | One instance (Multi-Attach for io1/io2) | One instance | ✅ **Many instances across AZs** | ✅ Anyone with permission |
| Scope | One AZ | One host | Regional | Regional |
| Best for | OS disks, databases | Caches, temporary scratch data, max IOPS | Shared files, content, home directories | Files, backups, static websites, data lakes |

---

## Quick revision

- **EBS** = a persistent, network-attached **virtual hard disk** for EC2, replicated **within one AZ**.
- **Root volume** = OS and boot files. Add **extra volumes** for data, apps and logs.
- **Block storage:** EBS only knows blocks. You need a **file system** (`mkfs`) and a **mount point** (`mount`) to use files.
- **HDD** = sequential/throughput (st1, sc1); **SSD** = random/low latency (gp3, io2). **gp3 is the default choice.**
- **IOPS** = operations per second; **throughput** = MB per second.
- **EC2 and EBS must be in the same AZ** to attach. To move across AZs, use a **snapshot**.
- Steps: create volume → attach → `lsblk` → `file -s` → `mkfs -t xfs` → `mkdir /data` → `mount` → add to `/etc/fstab`.
- **Delete on termination:** root = Yes (default), extra volumes = No.
- **Snapshots** = incremental backups (stored in S3). **Elastic Volumes** = resize or change type live (no shrinking).

---

> ⬅️ Previous [08 · Application Load Balancer](08-aws-application-load-balancer.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 1](10a-aws-s3-part-1.md)
