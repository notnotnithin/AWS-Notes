# 10 · S3 – Part 2: Spring Boot ↔ S3 Integration (Access Keys vs IAM Roles)

> ⬅️ Previous [10 · S3 Part 1 (Architecture)](10a-aws-s3-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 3 (S3 APIs)](10c-aws-s3-part-3.md)

---

## Table of Contents

1. [Two ways to authenticate](#two-ways-to-authenticate-a-spring-boot-app-with-s3)
2. [Approach 1: Access key / secret key](#approach-1-access-key--secret-key-authentication)
   1. [Flow](#flow)
   2. [Create the bucket](#step-1--create-an-s3-bucket)
   3. [Create an IAM user and access key](#step-2--create-an-iam-user-for-the-app)
   4. [Spring Boot integration (dependency, S3Client bean, properties)](#step-3--spring-boot-integration)
   5. [Test with an upload](#step-4--test-upload-an-object)
   6. [What S3Client hides: SigV4 request signing](#what-s3client-hides-from-you-sigv4-request-signing)
3. [Approach 2: IAM role (instance profile)](#approach-2-iam-role-based-authentication)
   1. [Recap: identities and roles](#recap-identities-and-roles)
   2. [Roles for EC2 and instance profiles](#what-about-ec2)
   3. [Spring Boot with DefaultCredentialsProvider](#spring-boot-config-with-defaultcredentialsprovider)
4. [Which approach when?](#which-approach-when)
5. [Quick revision](#quick-revision)

---

## Two ways to authenticate a Spring Boot app with S3

| | **Approach 1: access key / token** | **Approach 2: IAM role** |
|---|---|---|
| **Use when** | The application runs **outside AWS** (your laptop, on-premises servers, another cloud) | The application runs **inside AWS** (EC2, ECS, EKS, Lambda) |
| **Credentials** | Long-lived access key ID + secret access key | **Temporary** credentials, rotated automatically by AWS |
| **Risk** | Keys can leak (Git, logs, config files) | No keys stored anywhere ✅ |

---

## Approach 1: access key / secret key authentication

### Flow

![Spring Boot → AWS SDK → credentials provider → SigV4 → signed request → S3 verifies signature and IAM policies](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/diagram-001.png)

1. A Spring Boot controller calls the S3 interface, e.g. `putObject(...)`.
2. The **AWS SDK** asks the **credentials provider** for credentials and gets the **access key + secret key**.
3. **SigV4** uses them to generate a **signature**.
4. A **signed HTTP request** is sent. It contains the **access key** and the **signature**, but **never the secret key**.
5. The request reaches **AWS S3**, which:
   - uses the access key to **look up the secret key** on its side, recomputes the signature and **verifies** it → **authenticated**
   - checks the **IAM policies** → **authorized**
6. The S3 operation is allowed.

### Step 1 – Create an S3 bucket

You created a bucket in [Part 1](10a-aws-s3-part-1.md#creating-a-bucket-console): general purpose, unique name, ACLs disabled, block all public access, versioning as needed, default encryption.

![Create bucket](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-001.png)

![Object ownership and block public access](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-002.png)

![Default encryption and Create bucket](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-005.png)

### Step 2 – Create an IAM user for the app

(IAM is covered in depth in [03 · IAM](03-aws-iam.md).)

**AWS → IAM → Users → Create user**

- **Name:** `s3-demo-app-user`
- **Don't enable console access**: this user is for **API access only**
- **Attach policies directly** → for this demo, **`AmazonS3FullAccess`** (the *authorization* you're giving this user)
- **Create user**
- Open the user → **Security credentials** tab → **Create access key**

You'll get an **access key** (`AKIA…`) and a **secret key** (`kcHU…`).

> 🔐 **Production tip:** don't use `AmazonS3FullAccess`. Create a **custom policy** that allows only the needed operations (read, upload, download, delete) on **that one bucket**:
>
> ```json
> {
>   "Version": "2012-10-17",
>   "Statement": [
>     {
>       "Effect": "Allow",
>       "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject"],
>       "Resource": "arn:aws:s3:::my-part2-demo-bucket/*"
>     },
>     {
>       "Effect": "Allow",
>       "Action": "s3:ListBucket",
>       "Resource": "arn:aws:s3:::my-part2-demo-bucket"
>     }
>   ]
> }
> ```

### Step 3 – Spring Boot integration

#### 1. Add the AWS SDK dependency

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>s3</artifactId>
    <version>2.28.11</version>
</dependency>
```

The S3 SDK brings all the classes you need, such as `S3Client`, `PutObjectRequest` and `ListObjectsV2Request`: everything for building requests, connections, response handling, authentication and so on.

> Tip: import the **AWS SDK BOM** (`software.amazon.awssdk:bom`) in `<dependencyManagement>` so all AWS SDK modules share one version.

#### 2. Create the `S3Client` bean

- Think of **`S3Client`** as an object that **knows how to talk to S3**.
- It provides methods like `s3Client.putObject(...)`, `s3Client.getObject(...)`, `s3Client.deleteObject(...)`, … which ultimately send **HTTPS requests** to AWS.
- In simple words, `S3Client` gives you an interface to **upload, download and delete objects** while **hiding all the complexity**.

```java
@Configuration
public class S3Config {

    @Value("${aws.region}")
    private String region;

    @Value("${aws.access-key-id}")
    private String accessKey;

    @Value("${aws.secret-access-key}")
    private String secretKey;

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

#### 3. `application.properties`

```properties
aws.region=ap-south-1
aws.s3.bucket-name=my-part2-demo-bucket
# Read from environment variables – in real projects, store them safely in a VAULT / Secrets Manager
aws.access-key-id=${AWS_ACCESS_KEY_ID}
aws.secret-access-key=${AWS_SECRET_ACCESS_KEY}
```

That's all you need to integrate S3 with Spring Boot.

### Step 4 – Test: upload an object

(The S3 APIs are covered properly in [Part 3](10c-aws-s3-part-3.md). This controller just proves the integration works.)

```java
@RestController
@RequestMapping("/api/s3")
public class S3TestController {

    private final S3Client s3Client;

    @Value("${aws.s3.bucket-name}")
    private String bucketName;

    public S3TestController(S3Client s3Client) {
        this.s3Client = s3Client;
    }

    @PostMapping("/upload")
    public ResponseEntity<String> upload(@RequestParam("file") MultipartFile file) throws IOException {
        PutObjectRequest request = PutObjectRequest.builder()
                .bucket(bucketName)
                .key(file.getOriginalFilename())
                .build();

        s3Client.putObject(request, RequestBody.fromBytes(file.getBytes()));
        return ResponseEntity.ok("Uploaded: " + file.getOriginalFilename());
    }
}
```

Call it from Postman (`POST /api/s3/upload`, form-data `file`):

![Postman upload – 200 OK Uploaded: s3part1thumb.jpg](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-008.png)

Verify in the AWS console that the file was uploaded:

![Bucket objects – s3part1thumb.jpg uploaded](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-009.png)

### What S3Client hides from you: SigV4 request signing

The SDK hides **authentication**. Every request is signed with **AWS Signature Version 4 (SigV4)**. Rough flow for:

```java
s3Client.putObject(
    PutObjectRequest.builder().bucket("my-bucket").key("hello.txt").build(),
    RequestBody.fromString("Hello World")
);
```

**Step 1 – hash the payload**

```
PAYLOAD_HASH = SHA256("Hello World")
```

**Step 2 – build the canonical request** (a normalised text form of the request) and hash it

```
PUT                                                  ← 1st: HTTP method
/hello.txt                                           ← 2nd: URI
host:my-bucket.s3.ap-south-1.amazonaws.com           ← 3rd: headers
PAYLOAD_HASH                                         ← 4th: payload hash

CANONICAL_HASH = SHA256(canonical_request)
```

**Step 3 – build the string to sign** by wrapping the canonical hash with context:

```
AWS4-HMAC-SHA256                     ← which algorithm
20260919T000000Z                     ← timestamp
20260919/ap-south-1/s3/aws4_request  ← credential scope (date / region / service)
7344ae5b7ee6c3412a37625d1fbfff9…     ← canonical hash
```

- The **timestamp** lets S3 **reject old requests**: if a request was generated, say, 7 minutes ago, S3 can discard it because it's more than ~5 minutes old. This prevents **replay attacks**.
- The **credential scope** says on which **date**, for which **Region** and for which **service** the signature is valid.

**Step 4 – derive the signing key.** The **secret key** goes through a **chain of HMACs**:

```
kDate    = HMAC-SHA256("AWS4" + SecretAccessKey, "20260919")
kRegion  = HMAC-SHA256(kDate,    "ap-south-1")
kService = HMAC-SHA256(kRegion,  "s3")
kSigning = HMAC-SHA256(kService, "aws4_request")
```

Because the date is part of the chain, **a new signing key is created every day**, even for the same Region and service.

**Step 5 – final signature**

```
Signature = HMAC-SHA256(kSigning, string_to_sign) = f0e8bdb87c964420e857bd35…
```

**Step 6 – attach it to the request** (the `Authorization` header), together with the **access key**:

```
Authorization: AWS4-HMAC-SHA256
               Credential=AKIAIOSFODN…/20260919/ap-south-1/s3/aws4_request,
               SignedHeaders=host;x-amz-content-sha256;x-amz-date,
               Signature=f0e8bdb87c964420e857bd35b5d…
X-Amz-Date: 20260919T050000Z
```

**Step 7 – S3 verifies.** S3 receives the request, uses the **access key ID** to fetch the **secret key** on its side, **recomputes the signature** the same way, and compares:

> If the signature **received in the request** matches the signature **computed by S3**, the request is **authenticated**. Then IAM policies decide whether it's **authorized**.

**The secret key never travels over the network.** Only the signature does, and the signature is valid only for that exact request, at that time, in that Region, for that service.

---

## Approach 2: IAM role-based authentication

**Use when the application runs inside AWS.**

### Recap: identities and roles

(See [03 · IAM → Role](03-aws-iam.md#4-iam-role).)

- An **IAM role** provides a **temporary identity**. Instead of storing **long-lived** access keys (a security risk), users or services **assume** a role and get **temporary credentials**.
- An **identity** is an entity that can **authenticate itself** with credentials:
  - **IAM user** (e.g. Shrayansh, Raj): authenticates with an access key + secret key.
  - **IAM role**: when someone assumes the role, they get temporary credentials. While they use those credentials, **the role is the identity**, not the person who assumed it.
- A role has two parts:
  - **Trust policy**: **who** is allowed to get (assume) this role
  - **Permissions policy**: **what** you can do after you get the role
- If an **IAM user** (e.g. an intern) wants to assume a role, the user is an identity with its own policies, so the user **also** needs a policy allowing `sts:AssumeRole` on that role.

### What about EC2?

Create a role, e.g. **`AWS_S3_ACCESS_ROLE`**, for a **single EC2 instance** or for all EC2 instances in an **ASG**:

**Trust policy:** allow the **EC2 service** to assume the role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions policy:** what the instance can do:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:*", "Resource": "*" }
  ]
}
```

**Notice:** the trust policy doesn't trust a particular instance. It trusts the **EC2 service** itself.

- An EC2 instance **isn't an identity**: it can't authenticate itself and has **no IAM policies** of its own, so you can't add an "allowed to assume" policy to it the way you would for a user.

**So which EC2 instances are trusted?** AWS has millions of EC2 instances. The answer: you **associate the role with specific instances** through an **instance profile**, which is a container that passes the role to an EC2 instance. (When you create a role for EC2 in the console, AWS creates an instance profile with the same name automatically.)

- **Single EC2 instance:** EC2 → Instances → select the instance → **Actions → Security → Modify IAM role** → select the instance profile (role).
- **ASG:** **Launch template → Advanced details → IAM instance profile**, so every instance the ASG launches gets the role.

Behind the scenes, the instance fetches **temporary credentials** for the role from the **Instance Metadata Service (IMDS)**, and they're **rotated automatically**.

### Spring Boot config with DefaultCredentialsProvider

Remove the keys from your code and properties, and let the SDK find credentials itself:

```java
@Configuration
public class S3Config {

    @Value("${aws.region}")
    private String region;

    @Bean
    public S3Client s3Client() {
        return S3Client.builder()
                .region(Region.of(region))
                .credentialsProvider(DefaultCredentialsProvider.create())
                .build();
    }
}
```

```properties
aws.region=ap-south-1
aws.s3.bucket-name=my-part2-demo-bucket
# no access keys!
```

**`DefaultCredentialsProvider`** looks for credentials **in this order** and uses the first it finds:

1. Java system properties (`aws.accessKeyId` / `aws.secretAccessKey`)
2. **Environment variables** (`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`)
3. Web identity token (EKS/IRSA)
4. **Shared credentials/config file** (`~/.aws/credentials`, as written by `aws configure`)
5. Container credentials (ECS task role)
6. **Amazon EC2 instance profile credentials** ← used on EC2 with a role

So the **same code** works on your laptop (with `~/.aws/credentials`) **and** on EC2 (with the instance role). No code changes needed.

**Test:** deploy to an EC2 instance that has the role attached, then call the upload API on the EC2's IP:

![Postman → EC2 public IP /s3/upload – 200 OK](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-011.png)

![Bucket shows uploaded windowshortthumb.png](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10b-aws-s3-part-2/img-012.png)

---

## Which approach when?

| Situation | Use |
|---|---|
| App on EC2, ECS, EKS, Lambda | ✅ **IAM role** (instance profile / task role / execution role) |
| App on your laptop for development | `aws configure` profile + `DefaultCredentialsProvider` |
| App outside AWS (on-prem, other cloud) | Access keys stored in a vault, or better, **IAM Roles Anywhere** / OIDC federation |
| Anywhere | ❌ Never hard-code keys or commit them to Git |

---

## Quick revision

- Two auth approaches: **access keys** (outside AWS) and **IAM roles** (inside AWS, preferred).
- Integration: add the `software.amazon.awssdk:s3` dependency → build an `S3Client` bean (Region + credentials provider) → use `putObject`, `getObject`, `deleteObject`, …
- **SigV4:** payload hash → canonical request → string to sign (algorithm, timestamp, scope, canonical hash) → signing key (HMAC chain from the secret key, date, Region, service) → signature → `Authorization` header. S3 recomputes and compares. **The secret key never leaves the client**, and the timestamp blocks replays.
- **EC2 role:** the trust policy principal is `ec2.amazonaws.com`. Attach the role via an **instance profile** (Modify IAM role for one instance; launch template → IAM instance profile for an ASG).
- **`DefaultCredentialsProvider`** checks system properties → env vars → web identity → `~/.aws/credentials` → container → **instance profile**. The same code works everywhere.

---

> ⬅️ Previous [10 · S3 Part 1 (Architecture)](10a-aws-s3-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 3 (S3 APIs)](10c-aws-s3-part-3.md)
