# 03 · IAM – Users, Policies, Groups & Roles

> ⬅️ Previous [02 · AWS Global Infrastructure](02-aws-global-infrastructure.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [04 · Networking Part 1](04a-aws-networking-part-1.md)

---

## Table of Contents

1. [What is IAM and why do we need it?](#what-is-iam-and-why-do-we-need-it)
2. [IAM User](#1-iam-user)
   - [Create an IAM user (console)](#create-an-iam-user-console)
   - [Logging in as the user and calling AWS from code](#logging-in-as-the-user-and-calling-aws-from-code)
3. [IAM Policy](#2-iam-policy)
   - [Policy JSON anatomy](#policy-json-anatomy)
   - [Identity-based vs Resource-based policies](#identity-based-vs-resource-based-policies)
   - [Hands-on: identity-based policy](#hands-on-create-an-identity-based-policy)
   - [Hands-on: resource-based (bucket) policy](#hands-on-create-a-resource-based-policy-s3-bucket-policy)
   - [Policy evaluation logic: Explicit Deny vs Allow](#policy-evaluation-logic)
4. [IAM Group](#3-iam-group)
5. [IAM Role](#4-iam-role)
   - [Trust policy vs Permissions policy](#trust-policy-vs-permissions-policy)
   - [Hands-on: create and assume a role](#hands-on-create-and-assume-a-role)
6. [Best practices](#iam-best-practices)
7. [Quick revision](#quick-revision)

---

## What is IAM and why do we need it?

**IAM = Identity and Access Management.**

**Every API call in AWS** (from the console, CLI or SDK) asks the same question:

> **Identity X** wants to perform **Action Y** on **Resource Z**. **Allow or Deny?**

![WHO (identity) wants WHAT (service:API operation) on WHICH (resource)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-001.png)

For example: *User "Shrayansh" wants to invoke the S3 `GetObject` API on `bucket-prod/videos/*`. Allow or deny?*

> ⚠️ **Very important:** in AWS, **every API call is DENIED by default.**
> If you want someone to access a resource, you must **explicitly grant permission**. That's where IAM comes in.

### The root user problem

When you create an AWS account (see [01](01-aws-account-setup.md)), you get a single **root user** with full access to everything:

![Root user with username/password has full access to S3, EC2, DynamoDB, Lambda etc.](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-002.png)

- The root user has **unlimited power**. It can even **delete the account**.
- Sharing root credentials across a team is **extremely risky**: everyone gets unrestricted access, with no isolation and no accountability (you can't tell who did what).

A real organisation needs **different permissions for different people**:

![Developers, DevOps and Finance each need different permissions](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-003.png)

| Team member | Needs |
|---|---|
| Developers | Debug the app and restart EC2 instances, but **not** delete S3 buckets or databases |
| DevOps | Provision and manage infrastructure (EC2, load balancers, etc.) |
| Finance | **Read-only** access to billing and cost-management information |

So you need **multiple identities, each with precise permissions, managed independently**. That's exactly what IAM provides.

> IAM is a **global** service: users, groups, roles and policies are not tied to a Region. IAM itself is **free**.

### IAM entities

| Entity | One-line meaning |
|---|---|
| **User** | A long-lived identity for a person or a program |
| **Policy** | A JSON document that says what is allowed or denied |
| **Group** | A collection of users who share the same policies |
| **Role** | A **temporary** identity that users or services *assume* |

---

## 1. IAM User

- A user represents either:
  - a **human**, or
  - a **long-lived program** (application).
- Each user has:
  - an **ARN (Amazon Resource Name)**, a unique identifier, e.g. `arn:aws:iam::123456789012:user/Shrayansh`
  - **credentials**:
    - **username / password**: for **console** login
    - **access key ID + secret access key**: for the **CLI / SDK** (programmatic access)
  - **permissions** (attached policies)

> **ARN format:** `arn:partition:service:region:account-id:resource`
> Almost every AWS resource (users, S3 buckets, Lambda functions, etc.) has its own ARN. IAM ARNs have an empty Region because IAM is global, and S3 bucket ARNs (`arn:aws:s3:::bucket-name`) have no Region or account because bucket names are globally unique.

### Create an IAM user (console)

**Step 1:** Go to **IAM → Users → Create user**.

![IAM Users page with Create user button](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-001.png)

**Step 2:** Enter a **username** and click **Next**.

![Specify user details](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-002.png)

**Step 3:** For now, just click **Next**. Groups, policies and permission boundaries are covered later in this note.

![Set permissions step](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-003.png)

**Step 4:** The user is created. Notice the **ARN**, the unique identifier for this IAM user.

![User summary showing ARN](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-004.png)

#### How will this new user log in?

There are two ways:

| Way | Used for | Where to set it up |
|---|---|---|
| **Console username/password** | Humans using the web console | User → **Security credentials** → **Enable console access** |
| **Access key ID + secret key** | Code, CLI, SDKs | User → **Security credentials** → **Create access key** |

**Enable console access:** go to **Security credentials → Enable console access** and set a password.

![Security credentials tab](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-005.png)

![Enable console access – set custom password](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-006.png)

Save the **console sign-in URL, username and password**. You will need them to log in.

![Console password created – save sign-in URL, username and password](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-008.png)

**Create an access key:** click **Create access key** and select your use case. Based on your reason, AWS suggests **better alternatives**. For example, for an app running on EC2 it recommends using an **IAM Role** instead of long-lived keys (more on roles below).

![Access key best practices & alternatives](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-007.png)

Save the **access key** and **secret access key**. The secret is shown **only once**.

![Retrieve access keys](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-009.png)

### Logging in as the user and calling AWS from code

**Console login:** use the sign-in URL returned when the user was created (it contains the account ID), then enter the IAM username and password.

![IAM user sign in page](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-010.png)

![Logged in console home](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-011.png)

When you open S3, you get **Access Denied**:

![S3 Buckets: You don't have permissions to list buckets](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-012.png)

**From code (Spring Boot + AWS SDK v2):**

`application.properties`

```properties
aws.access-key=ABCD...
aws.secret-key=MCtOz...
aws.region=ap-south-1
```

> ⚠️ Reading keys from properties is **only for testing**. In real projects, store secrets in a **vault** (AWS Secrets Manager, HashiCorp Vault) or, better, use an **IAM Role** so there are no keys at all.

`AwsConfig.java`

```java
package com.concepts;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import software.amazon.awssdk.auth.credentials.AwsBasicCredentials;
import software.amazon.awssdk.auth.credentials.StaticCredentialsProvider;
import software.amazon.awssdk.regions.Region;
import software.amazon.awssdk.services.s3.S3Client;

@Configuration
public class AwsConfig {

    @Value("${aws.access-key}")
    private String accessKey;

    @Value("${aws.secret-key}")
    private String secretKey;

    @Value("${aws.region}")
    private String region;

    @Bean
    public S3Client s3Client() {
        AwsBasicCredentials credentials = AwsBasicCredentials.create(accessKey, secretKey);
        return S3Client.builder()
                .region(Region.of(region))
                .credentialsProvider(StaticCredentialsProvider.create(credentials))
                .build();
    }
}
```

`S3Controller.java`

```java
@RestController
@RequestMapping("/s3")
public class S3Controller {

    @Autowired
    private S3Client s3Client;

    @GetMapping("/buckets")
    public String listBuckets() {
        try {
            s3Client.listBuckets();   // trying to list all S3 buckets
            return "SUCCESS";
        } catch (Exception e) {
            return e.getMessage();
        }
    }
}
```

Calling `GET /s3/buckets` from Postman also returns **Access Denied**:

![Postman – Access Denied](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-013.png)

**Why "Access Denied" everywhere?** Because **every AWS API call is denied by default**, and you haven't granted this new user any permission yet.

---

## 2. IAM Policy

Once AWS knows **who you are** (**authentication**, via username/password or access keys), it asks:

> **"Are you allowed to do what you are trying to do?"** (**authorization**)

**Policies** answer this question.

### Identity-based vs Resource-based policies

There are **two types**. They use the same JSON language but look at access from different perspectives:

| | **Identity-based policy** | **Resource-based policy** |
|---|---|---|
| Attached to | An IAM **identity** (user / group / role) | A **resource** (S3 bucket, SQS queue, KMS key, Lambda function, …) |
| Perspective | "What can **this identity** do?" | "**Who** can access **this resource**, and how?" |
| Has `Principal`? | ❌ No (the principal is whoever the policy is attached to) | ✅ Yes, it must say who is allowed |
| Example | Policy on user `USER-1` allowing `s3:GetObject` on `bucket-prod` | Bucket policy on `bucket-prod` allowing `USER-1` to `GetObject` |

### Policy JSON anatomy

**Identity-based policy** attached to `USER-1`:

![Identity-based policy attached to USER-1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-007.png)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bucket-prod/*"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `Version` | Policy language version. Always keep it as `"2012-10-17"`. |
| `Statement` | An **array of rules** |
| `Effect` | `Allow` or `Deny`, i.e. an **explicit** allow or deny |
| `Action` | `service:APIOperation`, the **WHAT** part (what the identity wants to do). It can be a list, e.g. `["s3:GetObject", "s3:ListBucket"]`, and wildcards are allowed: `s3:*`, `s3:Get*` |
| `Resource` | The ARN(s) of the resource, the **WHICH** part. It can be a list: `["arn:aws:s3:::bucket-a/*", "arn:aws:s3:::bucket-b/*"]` |
| `Principal` | (resource-based policies only) The **WHO** part: a user, role, account, AWS service, etc. |
| `Condition` | *(optional)* Extra rules, e.g. only from a certain IP, only with MFA, only during certain times |

**Resource-based policy** attached to the bucket. Since the policy is attached to the resource, it must specify **all three**: **who** is allowed to access it, **what** operation they can perform, and on **which** resource.

![Resource-based policy on bucket-prod with a Principal](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-009.png)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::1234567:user/Shrayansh" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bucket-prod/*"
    }
  ]
}
```

When `USER-1` tries to access the bucket, the service checks with the **IAM engine**: *"USER-1 is trying to perform action X on resource Y. Should I allow it?"* IAM checks **all applicable policies** and responds.

```
USER-1 ──try to access──► S3 bucket-prod ──"allow?"──► IAM engine (evaluates all policies) ──► Allow / Deny
```

### Hands-on: create an identity-based policy

**Step 1:** Go to **IAM → Policies → Create policy**.

![IAM Policies – Create policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-014.png)

**Step 2:** Click **JSON**.

![Policy editor – JSON tab](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-015.png)

**Step 3:** Add the policy document and click **Next**.

![Add policy document](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-016.png)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

- `Action: s3:*` → the S3 service and **all** of its APIs (`*` is a wildcard)
- `Resource: *` → **all** S3 resources (all buckets, all objects, all Regions)

**Step 4:** Give the policy a proper name and click **Create policy**.

![Policy name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-017.png)

![Policy created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-018.png)

**Step 5:** Attach the policy to the user: **IAM → Users → (user) → Permissions tab → Add permissions**.

![User permissions tab](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-019.png)

![Add permissions dropdown](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-020.png)

**Step 6:** Choose **Attach policies directly**, search for your custom policy, select it and click **Add permissions**.

![Attach policies directly](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-021.png)

![Add permissions – review](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-022.png)

**Result:** the user who was getting **Access Denied** before…

![Earlier – access denied](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-023.png)

…now gets access after refreshing the page:

![After policy attached – buckets visible](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-024.png)

The Postman call also works now:

![Postman – SUCCESS](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-025.png)

### Hands-on: create a resource-based policy (S3 bucket policy)

**Step 1:** First **remove** the identity policy you just attached, so you can test the bucket policy on its own.

![Remove the policy from the user](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-027.png)

**Step 2:** A resource-based policy needs a resource. Go to **S3 → Create bucket**, give it a name (e.g. `sj-payment-prod`) and keep everything else as default.

![S3 – Create bucket](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-026.png)

![Create bucket – provide name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-028.png)

**Step 3:** Open the new bucket → **Permissions** → **Bucket policy → Edit**.

![Open the bucket](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-029.png)

![Permissions tab – Bucket policy Edit](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-030.png)

**Step 4:** Add the policy JSON and click **Save**.

![Bucket policy JSON](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-031.png)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::123456789012:user/Shrayansh" },
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::sj-payment-prod",
        "arn:aws:s3:::sj-payment-prod/*"
      ]
    }
  ]
}
```

This grants **all S3 API operations** on the bucket `sj-payment-prod` **and** on **all objects** inside it.

> 💡 Notice the **two** resource ARNs: `arn:aws:s3:::sj-payment-prod` is the **bucket itself** (needed for bucket-level actions such as `ListBucket` and `GetBucketLocation`), and `arn:aws:s3:::sj-payment-prod/*` covers **objects** inside it (needed for `GetObject`, `PutObject`, …).

**Step 5:** Test from code, using an API call on that **specific** bucket:

```java
@GetMapping("/bucket-location")
public String bucketLocation() {
    try {
        String bucketName = "sj-payment-prod";
        return s3Client.getBucketLocation(
                request -> request.bucket(bucketName)
        ).locationConstraintAsString();   // just get the Region of this specific bucket
    } catch (Exception e) {
        return e.getMessage();
    }
}
```

![Postman – bucket location works](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-032.png)

**But in the console UI you still see Access Denied on the S3 bucket list.**

![Console – access denied on bucket list](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-033.png)

**Why?** The `s3/buckets` page tries to load **all buckets** (`s3:ListAllMyBuckets`), not one specific bucket, and your policy is attached only to one specific resource. With the API you can test operations on that specific resource directly. To make the console work, you'd also need an **identity-based** policy allowing `s3:ListAllMyBuckets`.

### Policy evaluation logic

When a request arrives, AWS gathers **all applicable policies** (identity-based, resource-based, and others such as permission boundaries and SCPs) and evaluates them with this priority:

> **Explicit DENY  >  Explicit ALLOW  >  Implicit DENY (the default)**

![Simplified evaluation flow: explicit deny? → allow? → implicit deny](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-013.png)

```
              Call arrives
                   │
     Is there any EXPLICIT DENY in the applicable policies?
           │YES                         │NO
           ▼                            ▼
     ❌ EXPLICIT DENY      Is there any ALLOW in the applicable policies?
                                 │YES                 │NO
                                 ▼                    ▼
                             ✅ ALLOW          ❌ IMPLICIT DENY
```

#### Case 1 – Explicit Deny wins

**Identity policy (on the user):** all S3 operations on all buckets and objects are **allowed**.

```json
{ "Effect": "Allow", "Action": "s3:*", "Resource": "*" }
```

**Resource policy (on the bucket):** `GetObject` is **denied** for all objects in `sj-payment-prod`.

```json
{
  "Effect": "Deny",
  "Principal": { "AWS": "arn:aws:iam::123456789012:user/Shrayansh" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::sj-payment-prod/*"
}
```

A request for `GetObject(test.txt)` on `sj-payment-prod` arrives:

- The identity policy says **Allow**.
- The resource policy says **Deny**.
- **Result: DENY.** An explicit deny anywhere always wins.

#### Case 2 – Implicit Deny

No policy exists at all → no explicit deny, no allow → **implicit deny** (the default).

#### Case 3 – Allow

Only the identity policy `{"Effect":"Allow","Action":"s3:*","Resource":"*"}` exists → no explicit deny, but there is an allow → **ALLOW** ✅.

> 💡 **Same account vs cross-account:** within the same account, an allow in **either** the identity policy **or** the resource policy is enough. For **cross-account** access, **both** sides must allow it.

---

## 3. IAM Group

- A **group** is just a **container for users**.
- It is **not an identity**: you **can't sign in** as a group or create access keys for one.
- **Main advantage:** a group holds **policies that apply to every user in it**.

**Example:** you have 50 backend engineers. Instead of attaching policies to each user one by one, create a group `BackendEngineer`, attach the policies **once**, and add users to the group. Every user in the group **inherits** its policies.

```
        Group: BackendEngineer
        Policies attached:
          • S3:*
          • DynamoDB:*
                 │
     ┌───────────┼───────────┐
   User-1      User-2  ...  User-N      ← each user inherits the group's policies
```

Notes:

- A user can belong to **multiple groups** (permissions are combined).
- Groups **can't contain other groups** (no nesting).

### Create a group (console)

**Step 1:** Go to **IAM → User groups → Create group**.

![User groups – Create group](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-034.png)

**Step 2:** Enter a group name, optionally **add users**, **attach policies**, then click **Create group**.

![Create group – name, users, policies](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-035.png)

**Step 3:** If you didn't add a user while creating the group, go to **IAM → Users → (user) → Groups → Add user to groups**.

![Add user to groups](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-036.png)

---

## 4. IAM Role

An **IAM Role provides a temporary identity.**

Instead of storing **long-lived** access keys (a security risk if they leak), users or AWS services **assume** a role and receive **temporary credentials** from **STS (Security Token Service)**. These credentials expire automatically, by default after 1 hour.

**Common uses:**

- An **EC2 instance / Lambda function** accessing S3 or DynamoDB **without any access keys** in the code
- **Temporary elevated access** for a person
- **Cross-account access** (a user in Account A works in Account B)
- **Federation / SSO** (corporate login → AWS role)

**Example scenario:**

- An **intern** has **read-only** permission on S3.
- An **SDE-3** has **read + write** permission on S3.
- For **1 hour**, the intern needs the same permissions as the SDE-3. How do you give that?

**Via a role:**

1. Create a role: **`SeniorSDERole`**.
2. Attach all the permissions a senior SDE should have to `SeniorSDERole`.
3. Maintain the **list of identities allowed to use this role**. Without this whitelist, anyone could use the role.

### Trust policy vs Permissions policy

Every role has **two parts**:

![Role SeniorSDERole has two parts: Trust Policy and Permissions Policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-020.png)

| Part | Answers | Example |
|---|---|---|
| **Trust policy** | **Who** is allowed to assume (get) this role? | User `Shrayansh` in account `123456789012` may call `sts:AssumeRole` |
| **Permissions policy** | **What** can you do **after** assuming the role? | All S3 actions on all S3 resources |

**Trust policy**: who is allowed to get this role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/Shrayansh"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions policy**: what you can do after you get the role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

The **user** also needs permission to call `sts:AssumeRole` on that role, through a policy attached to the user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::123456789012:role/SeniorSDERole"
    }
  ]
}
```

![User's policy allowing sts:AssumeRole on SeniorSDERole](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/diagram-021.png)

> For an **AWS service** to assume a role (e.g. EC2), the trust policy's principal is the service: `"Principal": { "Service": "ec2.amazonaws.com" }`.

### Hands-on: create and assume a role

**Step 1:** Go to **IAM → Roles → Create role**.

![IAM Roles – Create role](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-037.png)

**Step 2:** Choose **Custom trust policy** and paste the trust policy.

![Custom trust policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-038.png)

![Trust policy JSON](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-040.png)

**Step 3:** Attach the **permissions policy**.

![Attach permissions policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-039.png)

**Step 4:** Enter the role name (`SeniorSDERole`), review the trust policy and permissions, then create the role.

![Name, review and create](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-041.png)

**Step 5:** Allow the user to assume the role: **IAM → Users → (user) → Permissions → Add permissions → Create inline policy**.

![Create inline policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-042.png)

Add the `sts:AssumeRole` policy document, name it and click **Create policy**.

![Inline policy document](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-043.png)

![Inline policy name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-044.png)

![Inline policy created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-045.png)

**Step 6:** Log in as the user and try S3. It's **still Access Denied!**

![Still access denied](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-046.png)

**Why?** The user is *allowed* to use the role but hasn't **assumed** it yet. The user has to call the **`AssumeRole`** endpoint, and only then gets the role's permissions for a limited time.

**Step 7: assume the role in the console.** Open the role and copy **"Link to switch roles in console"**.

![Role – Link to switch roles in console](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-047.png)

Paste that link into the browser where the user is logged in and click **Switch Role**.

![Switch Role page](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-048.png)

The user has now assumed `SeniorSDERole` for a limited time (the role name appears at the top right):

![User now working as SeniorSDERole](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/03-aws-iam/img-049.png)

S3 now works ✅.

**Assuming a role from the CLI:**

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/SeniorSDERole \
  --role-session-name intern-session
# Returns temporary AccessKeyId, SecretAccessKey and SessionToken (with an Expiration time)
```

---

## IAM best practices

| ✅ Do | ❌ Don't |
|---|---|
| Lock away the **root user** and enable **MFA** on it | Use root for daily work or create root access keys |
| Follow **least privilege**: grant only what's needed | Give `"Action": "*"` / `"Resource": "*"` casually |
| Use **groups** to manage permissions for people | Attach policies to each user individually |
| Use **roles** for apps on EC2, Lambda, ECS, etc. | Hard-code access keys in code or commit them to Git |
| Enable **MFA** for all human users | Share one IAM user between people |
| **Rotate** access keys regularly; delete unused ones | Keep old, unused credentials around |
| Use **IAM Access Analyzer** and **last-accessed** data to trim permissions | Guess which permissions are needed forever |

---

## Quick revision

- **Every AWS API call is denied by default.** IAM grants permissions explicitly.
- The request model: **Identity** + **Action** + **Resource** → Allow/Deny.
- **User** = long-lived identity (password for console, access keys for code). Has an **ARN**.
- **Policy** = JSON with `Version`, `Statement[]`, `Effect`, `Action`, `Resource` (+ `Principal` for resource-based policies, + optional `Condition`).
- **Identity-based** policies attach to a user/group/role. **Resource-based** policies attach to a resource and must name a **Principal**.
- Evaluation: **Explicit Deny > Explicit Allow > Implicit Deny.**
- The console bucket list needs `s3:ListAllMyBuckets`, which a bucket policy can't grant.
- **Group** = container of users that shares policies. It's not an identity, and groups can't be nested.
- **Role** = temporary identity via **STS AssumeRole**. **Trust policy** = who can assume it; **permissions policy** = what it can do. The user must actually **assume** the role (Switch Role / `aws sts assume-role`).

---

> ⬅️ Previous [02 · AWS Global Infrastructure](02-aws-global-infrastructure.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [04 · Networking Part 1](04a-aws-networking-part-1.md)
