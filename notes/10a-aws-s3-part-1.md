# 10 · S3 – Part 1: Architecture, Buckets, Objects & Storage Classes

> ⬅️ Previous [09 · Elastic Block Store](09-aws-elastic-block-store.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 2 (Spring Boot ↔ S3)](10b-aws-s3-part-2.md)

---

## Table of Contents

1. [Why S3? Problems with storing files on servers](#why-s3)
2. [S3 is a regional service](#s3-is-a-regional-service)
3. [Bucket](#bucket)
   - [Creating a bucket](#creating-a-bucket-console)
4. [Object](#object)
5. [How S3 finds an object among trillions (index layer)](#how-does-s3-find-one-object-among-trillions)
6. [How S3 achieves 11 nines of durability (erasure coding)](#how-is-99999999999-11-nines-durability-achieved)
7. [Storage classes](#storage-classes)
8. [Lifecycle rules](#lifecycle-rules)
9. [Quick revision](#quick-revision)

---

## Why S3?

**S3 = Simple Storage Service**, AWS's **object storage** service. To see why it exists, compare storing files on an EC2 disk with storing them in S3:

| # | ❌ Problem (files on EC2 disk) | ✅ Solution (S3) |
|---|---|---|
| 1 | **Fixed disk size.** An EBS volume of, say, 200 GB fills up, so you have to resize it, add more disks or migrate data. | **Virtually unlimited storage.** S3 scales automatically, so you never worry about running out of space. |
| 2 | **A server crash can lead to data loss**, depending on the setup. | **Designed for 99.999999999% (11 nines) durability.** It keeps multiple redundant pieces of your data across multiple facilities (AZs). Even if the EC2 instance dies, the data is safe. |
| 3 | **Scaling to multiple servers is hard.** With 3 EC2s each holding its own disk: which server has the real copy? How do you keep them in sync? | **Central, shared storage accessible from anywhere.** All servers read and write the same bucket. |
| 4 | **Your server becomes the bottleneck.** Millions of file downloads go through your server's limited CPU and memory, which hurts your business logic and performance. | **S3 can serve files directly to end users.** Your application only handles business logic. |

| Problem | Solution |
|---|---|
| ![EC2 with fixed 200GB EBS disk](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-001.png) | ![S3 bucket – virtually unlimited](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-002.png) |
| ![EC2 crashes, local disk data at risk](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-003.png) | ![EC2 crashes but data in S3 is still safe](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-004.png) |
| ![3 EC2s each with own disk](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-005.png) | ![3 EC2s read/write one shared S3 bucket](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-006.png) |
| ![All users download through EC2](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-010.png) | ![Users download directly from S3](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-009.png) |

> S3 is used for user uploads (images, videos, documents), static website hosting, backups, logs, data lakes, ML datasets, build artefacts, and more.

---

## S3 is a regional service

- You create buckets **in a specific Region** (e.g. Mumbai).
- **S3 lives outside your VPC.** It's an AWS-managed service reached over HTTPS, from the internet or privately via a VPC endpoint.
- Within its Region, S3 **redundantly stores data across multiple Availability Zones** (at least 3 for most storage classes), so an AZ failure doesn't lose data.

```
AWS Region: Mumbai
├── VPC
│   ├── AZ-1
│   └── AZ-2
└── S3  (regional service – data spread across AZ-1, AZ-2, AZ-3 storage)
```

---

## Bucket

- Think of a bucket as a **top-level logical container** that holds your data. It's *logical* because creating a bucket doesn't allocate any storage; you pay only for what you store.
- You can create **multiple buckets**, each a container for specific data:
  - `myapp-uat` → files for the UAT environment
  - `myapp-prod` → files for the PROD environment
- **Bucket names must be globally unique** (across all AWS accounts), but the bucket's data is stored **in the Region you choose**.
- When creating a bucket you set its **boundaries**: Region, permissions, replication configuration, versioning, encryption, etc.

![S3 with buckets myapp-photos and myapp-videos; bucket settings: region, permissions, replication, versioning, encryption](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-011.png)

**Bucket naming rules (short version):** 3–63 characters, lowercase letters, numbers, hyphens and dots; must start and end with a letter or number; can't look like an IP address.

### Creating a bucket (console)

**AWS → S3 → Create bucket**

**General configuration:** the **Region** the bucket will live in, the bucket type (**General purpose**) and the **bucket name**:

![Create bucket – region, general purpose, bucket name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/img-001.png)

**Object Ownership & Block Public Access:** these control **who can read and write**. Keep **ACLs disabled** and **Block all public access** turned on (the secure defaults). S3 security and access control are covered in [Part 3](10c-aws-s3-part-3.md) and [Part 4](10d-aws-s3-part-4.md).

![Object ownership – ACLs disabled; Block all public access](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/img-002.png)

**Bucket Versioning:** do you allow **different versions of the same object**?

![Bucket versioning – disable/enable, tags](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/img-003.png)

If versioning is enabled and you upload the key `users/101/profile.jpg` three times, S3 keeps **three objects**: V1, V2 and V3. When fetching, you can **ask for a specific version**. This protects against accidental overwrites and deletes.

**Default encryption:** objects are encrypted at rest (SSE-S3 by default). Then click **Create bucket**.

![Default encryption SSE-S3, bucket key, Create bucket](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/img-004.png)

---

## Object

**S3 is an object storage service**: it stores data as **objects**.

- An **object** is the **fundamental unit of storage** in S3.
- You always **upload, download and delete one complete object at a time**. You can't edit a few bytes in the middle the way you can on a disk; you replace the whole object.

An object consists of:

| Part | Meaning |
|---|---|
| **Bucket name** | The bucket is the logical container of objects, with a globally unique name |
| **Key** | **Uniquely identifies an object within a bucket.** The key is just a **text string**: even if you use a path like `users/101/profile.jpg`, **S3 has no folder hierarchy**, and `/` is simply part of the key. (The console shows "folders" by splitting on `/` for convenience; these are called **prefixes**.) |
| **Metadata** | Information about the object: size, content type (`image/jpeg`, `video/mp4`), upload date, plus your own custom metadata |
| **Version ID** *(if versioning is enabled)* | With versioning on (off by default), uploading a file with an existing key **keeps both** the old and the new object, each with its own version ID |
| **Data bytes** | The actual content: jpg, mp4, pdf, … (up to **5 TB** per object) |

![Object anatomy: bucket name, key, metadata, version, data bytes](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-012.png)

Every object has a URL like `https://<bucket>.s3.<region>.amazonaws.com/<key>` and an ARN like `arn:aws:s3:::<bucket>/<key>`.

---

## How does S3 find one object among trillions?

> ⚠️ This section is a **mental model** (the author's understanding) of how a system like S3 could work. AWS doesn't publish its exact internals.

**Question:** S3 holds billions or even **trillions** of objects. How does it store them, and how does it **quickly find** a specific one?

Think of each object as being managed in **two layers**:

| **Physical layer** | **Index layer** |
|---|---|
| The **actual data** (png, mp4, pdf, …) is **divided into small fragments** and **distributed across multiple AZs** in the Region. Simplified example: data `ABC` → `A` on AZ-1 storage, `B` on AZ-2, `C` on AZ-3. | Something like a **distributed key-value store**. **Key** = **bucket name + object key**, unique across the globe. **Value** = metadata, version and **pointer(s)** to where the fragments physically live. |

![Each object managed in 2 layers: physical layer (fragments across AZs) and index layer](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-014.png)

Using **distributed partitioning** (similar in principle to **consistent hashing**, where keys are placed on a ring and each server owns a range of keys), S3 can quickly locate the **value** for a given *bucket + key*. The value then tells the storage layer where to fetch the object's actual data.

![Consistent-hashing style ring: keys K1–K15 mapped to servers](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-016.png)

```
GET  bucket=myapp-prod, key=users/101/profile.jpg
  │
  ├─► Index layer: hash(bucket+key) → partition/server → value {metadata, version, pointers}
  │
  └─► Physical layer: read fragments from AZ-1, AZ-2, AZ-3 → reassemble → return bytes
```

---

## How is 99.999999999% (11 nines) durability achieved?

Data is split into pieces spread across AZs. **What if the disk in one AZ fails?**

![Data A, B, C across 3 AZs; AZ-1 disk fails](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-018.png)

### Option 1: replication (simple, but wasteful)

Store **full copies** of every piece in other AZs:

```
AZ-1: A, B(replica), C(replica)
AZ-2: B, A(replica), C(replica)
AZ-3: C, A(replica), B(replica)
```

Even if one AZ's disk fails, there's still a copy, so no data is lost. **But at S3's enormous scale, blindly making full copies isn't storage-efficient** (3× the storage).

### Option 2: erasure coding ✅

**Example:** the data is `A B C` with `A = 10`, `B = 30`, `C = 20`.

1. **Calculate parity** from the original data: `P1 = A + B + C = 60`.
2. **Add the parity** to the original data, which now becomes `A B C P1`.
3. **Split and store** the pieces in different places:

```
AZ-1: A(10)      AZ-2: B(30)      AZ-3: C(20), P1(60)
```

Now suppose **AZ-1 is completely gone** and `A` is lost. Can you rebuild it from what's left?

```
Remaining: B = 30, C = 20, P1 = 60
Formula:   P1 = A + B + C
           60 = A + 30 + 20   →   A = 10  ✅
```

**That's erasure coding:** store a little extra **parity** information instead of full copies, and **reconstruct** lost pieces mathematically. Real systems use more advanced codes (e.g. Reed-Solomon) that can survive **several** simultaneous failures with much less overhead than full replication.

---

## Storage classes

Different data has different access patterns. S3 offers **storage classes** that trade **storage cost** against **retrieval cost and latency**:

![Storage classes from frequent access/high cost to rarely accessed/low cost](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10a-aws-s3-part-1/diagram-019.png)

| Storage class | When to use | Retrieval latency | Notes |
|---|---|---|---|
| **S3 Standard** *(default)* | Frequently accessed data | Milliseconds | Highest storage cost, no retrieval fee |
| **S3 Intelligent-Tiering** | Unknown or changing access patterns | Milliseconds (for frequent/infrequent tiers) | **Automatically moves** objects between tiers based on how popular they are. Small monitoring fee. |
| **S3 Standard-IA** (Infrequent Access) | Data you **rarely** need but want fast when you do | Milliseconds | Cheaper storage, but a **retrieval fee** per GB. Minimum 30 days. |
| **S3 One Zone-IA** | Infrequent data you **can afford to lose** (e.g. re-creatable copies) | Milliseconds | Cheaper because it's stored in **one AZ only** (no multi-AZ resilience) |
| **S3 Glacier Instant Retrieval** | "I almost never need it, but when I do, give it to me **immediately**" | Milliseconds | Cheap storage, higher retrieval cost. Minimum 90 days. |
| **S3 Glacier Flexible Retrieval** | Rarely touched and not needed instantly (backups) | **Minutes to hours** | Retrieval options: expedited, standard, bulk |
| **S3 Glacier Deep Archive** | Regulatory archives kept for years, **almost never accessed** | **12–48 hours** | **The cheapest** storage in AWS |

```
FREQUENT ACCESS / HIGH COST
   S3 Standard → Intelligent-Tiering → Standard-IA → One Zone-IA
   → Glacier Instant → Glacier Flexible → Glacier Deep Archive
RARELY ACCESSED / LOW COST
```

> All classes except One Zone-IA store data across **≥ 3 AZs**. All are designed for 11 nines of **durability**; what differs is **availability**, **latency** and **cost**.

---

## Lifecycle rules

**S3 Lifecycle** means **automatically changing what happens to objects as time passes**, based on rules you define.

**Configure:** bucket → **Management** → **Lifecycle rules** → **Create lifecycle rule**

Example rule:

```
Object uploaded ─► S3 Standard
     │ after 30 days
     ▼
S3 Standard-IA
     │ after 90 days
     ▼
S3 Glacier
     │ after 365 days
     ▼
Delete (expire)
```

Lifecycle rules can:

- **Transition** objects to cheaper storage classes after N days
- **Expire** (delete) objects after N days
- Delete **old (non-current) versions** when versioning is on
- **Abort incomplete multipart uploads**, which otherwise keep costing money
- Apply to the whole bucket or only to objects with a certain **prefix** (e.g. `logs/`) or **tag**

---

## Quick revision

- **S3** = object storage: virtually **unlimited**, **11 nines durable**, **shared**, and can **serve files directly** to users.
- It's **regional**, lives **outside your VPC**, and stores data across **multiple AZs**.
- **Bucket** = a logical container with a **globally unique name**; you configure the Region, permissions, versioning and encryption.
- **Object** = bucket + **key** (a flat string; "folders" are just prefixes) + metadata + version ID + data (up to 5 TB). You upload and download **whole objects**.
- Mental model: an **index layer** (distributed key-value store, consistent-hashing-like) plus a **physical layer** (fragments across AZs).
- **Durability** comes from **erasure coding** (parity lets you rebuild lost fragments) rather than costly full replication.
- **Storage classes:** Standard → Intelligent-Tiering → Standard-IA → One Zone-IA → Glacier Instant → Glacier Flexible → Deep Archive (cheaper storage, slower or costlier retrieval).
- **Lifecycle rules** transition or expire objects automatically over time.

---

> ⬅️ Previous [09 · Elastic Block Store](09-aws-elastic-block-store.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 2 (Spring Boot ↔ S3)](10b-aws-s3-part-2.md)
