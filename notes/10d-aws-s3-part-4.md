# 10 · S3 – Part 4: Presigned URLs

> ⬅️ Previous [10 · S3 Part 3 (S3 APIs)](10c-aws-s3-part-3.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [11 · CloudFront (CDN)](11-aws-cloudfront.md)

---

## Table of Contents

1. [The problem with the proxy approach](#the-problem-with-the-proxy-approach)
2. [Wrong solutions](#wrong-solutions)
3. [What a right solution needs](#what-a-right-solution-needs)
4. [Presigned URLs: the cinema-ticket analogy](#presigned-urls--the-cinema-ticket-analogy)
5. [Upload and download flows](#upload-and-download-flows-with-presigned-urls)
6. [Anatomy of a presigned URL](#anatomy-of-a-presigned-url)
7. [How the signature is built (SigV4 in the query string)](#how-the-signature-is-built)
8. [Demo: S3Presigner in Spring Boot](#demo-s3presigner-in-spring-boot)
9. [Gotchas and best practices](#gotchas-and-best-practices)
10. [Quick revision](#quick-revision)

---

## The problem with the proxy approach

In [Part 3](10c-aws-s3-part-3.md), every upload and download went **through your server**:

```
User ──Upload 5 GB──► Our Server ──Upload 5 GB──► S3
User ◄─Download 5 GB── Our Server ◄─Download 5 GB── S3
```

![User → Our server → S3 for both upload and download of a 5 GB file](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10d-aws-s3-part-4/diagram-003.png)

This is the **proxy approach**: your server is a **middleman for every byte**. It's simple and works well for **small files**, but for real applications with videos, photos and documents **it hurts**:

1. **Every byte crosses your server twice.** You pay for that bandwidth, and you need a server big enough to carry it.
2. **Your server is busy for minutes.** A few hundred slow uploads can use up **all your threads**, and then normal requests (login, search) stop working too.
3. **Timeouts.** Load balancers and API gateways close connections that stay open too long (often after about a minute of silence; API Gateway caps requests at 10 MB and ~29 s by default).
4. **It's slower for the user.** Two hops instead of one: user → your server → S3.

---

## Wrong solutions

| ❌ Wrong solution | Why it's wrong |
|---|---|
| **Make the bucket public** so users can access it directly | **Everyone on the internet** can read (or even write) every file. Private documents leak. |
| **Give the user your AWS access/secret key** | No control: the user could **delete the bucket**, read everything, or **run up your bill**. |

---

## What a right solution needs

1. The user **sends and receives the file directly with S3**, with no middleman.
2. **Your server stays in control**: it decides **who** may upload or download **which file**.
3. The permission is **limited**: **one file, one action** (upload *or* download), **for a few minutes**.
4. **No AWS keys ever reach the user.**

All of this is achieved with **PRESIGNED URLs**.

---

## Presigned URLs – the cinema-ticket analogy

Say a user wants to watch a show at the cinema:

- The user **doesn't own** the cinema.
- The **ticket office** gives the user a **ticket with a genuine mark**.
- The ticket is valid for **one show, one seat, at a particular time**.
- Once the time has passed, the ticket is **invalid**.
- It isn't valid for any other show.
- If you **lose** the ticket, **whoever finds it can use it** until the show starts.

| Cinema | Presigned URL |
|---|---|
| Ticket office | **Your Spring Boot server** (it holds the AWS keys) |
| The ticket | **A special URL** |
| One seat, one show | **One file, one action** (e.g. "download `report.pdf`") |
| Show time | **An expiry time** (e.g. 5 minutes from now) |
| The doorman | **S3**, which checks the ticket by itself |
| "Genuine" mark | **A signature** that only someone holding the secret key could have made |

> ⚠️ As with a lost ticket, **anyone who has the URL can use it until it expires**. Keep expiry times short and only hand URLs to authenticated users.

---

## Upload and download flows with presigned URLs

### Upload

```
User                         Our Server                               S3
 │  "I want to upload a file,    │                                     │
 │   key: xyz"                   │                                     │
 │──────────────────────────────►│ 1. Build request (PutObjectRequest) │
 │                               │ 2. Sign it with its AWS key (SigV4) │
 │                               │ 3. Create a URL with an expiry time │
 │◄──────────────────────────────│ "OK, here's the presigned URL"      │
 │                                                                     │
 │────────────── PUT file bytes directly using the URL ───────────────►│ S3 verifies the signature
 │                                                                     │
 │  "Hey, I'm done uploading"    │                                     │
 │──────────────────────────────►│── HeadObject (fetch metadata only) ►│
 │                               │◄────────────────────────────────────│
 │                               │ Validate the file really uploaded   │
 │                               │ (exists, size, type) → save to DB   │
```

### Download

```
User                         Our Server                               S3
 │  "I want to download a file,  │                                     │
 │   key: xyz"                   │                                     │
 │──────────────────────────────►│ (check this user may access xyz!)   │
 │                               │ 1. Build request (GetObjectRequest) │
 │                               │ 2. Sign it with its AWS key         │
 │                               │ 3. Create a URL with an expiry time │
 │◄──────────────────────────────│ "OK, here's the presigned URL"      │
 │                                                                     │
 │────────────── GET directly from S3 using the URL ──────────────────►│
 │◄─────────────────────────── file bytes ─────────────────────────────│
```

Your server only handles **tiny JSON requests**. The heavy bytes flow **directly between the user and S3**.

---

## Anatomy of a presigned URL

Sample presigned **upload** URL:

```
PUT https://conceptsbyshrayansh-demo.s3.ap-south-1.amazonaws.com/uploads/lecture.mp4
    ?X-Amz-Algorithm=AWS4-HMAC-SHA256
    &X-Amz-Credential=AKIAEXAMPLE%2F20260930%2Fap-south-1%2Fs3%2Faws4_request
    &X-Amz-Date=20260930T101500Z
    &X-Amz-Expires=300
    &X-Amz-SignedHeaders=host
    &X-Amz-Signature=9f8e0c4a…
```

| Part | Controls |
|---|---|
| Host + path | **Which bucket, Region and file (key)** |
| `X-Amz-Algorithm` | Signing algorithm (SigV4) |
| `X-Amz-Credential` | **Access key ID** + credential scope (date / Region / service). The **access key ID isn't secret**; the secret key never appears. |
| `X-Amz-Date` | When the URL was signed |
| `X-Amz-Expires` | **How long (in seconds)** the URL is valid, here 300 s = 5 minutes |
| `X-Amz-SignedHeaders` | Which headers were included in the signature (e.g. `host`, `content-type`) |
| `X-Amz-Signature` | The **signature** S3 recomputes to verify authenticity |

> 📝 **Notice: a presigned URL has no body.** The **client supplies the body** when it makes the actual `PUT` request.

---

## How the signature is built

The **authentication flow is the same SigV4** you saw in [Part 2](10b-aws-s3-part-2.md#what-s3client-hides-from-you-sigv4-request-signing), with two differences:

1. **Payload hash = `UNSIGNED-PAYLOAD`.** The file content isn't known when the URL is created, because the user will send it later.
2. **The signature goes in the query string**, not in an `Authorization` header. That's how S3 knows it's a presigned URL.

```
S3Presigner.presignPutObject( PutObjectRequest{ bucket="my-bucket", key="hello.txt" } )

Canonical request:
   PUT                                          ← HTTP method
   /hello.txt                                   ← URI
   host:my-bucket.s3.ap-south-1.amazonaws.com   ← headers
   UNSIGNED-PAYLOAD                             ← payload hash (body not known yet)

CANONICAL_HASH = SHA256(canonical_request)

String to sign = "AWS4-HMAC-SHA256" + timestamp + "20260919/ap-south-1/s3/aws4_request" + CANONICAL_HASH

Signing key (HMAC chain):
   kDate    = HMAC-SHA256("AWS4" + SecretAccessKey, "20260919")
   kRegion  = HMAC-SHA256(kDate,    "ap-south-1")
   kService = HMAC-SHA256(kRegion,  "s3")
   kSigning = HMAC-SHA256(kService, "aws4_request")

Signature = HMAC-SHA256(kSigning, string_to_sign)

Attach to URL:
   https://my-bucket.s3.ap-south-1.amazonaws.com/hello.txt
     ?X-Amz-Algorithm=AWS4-HMAC-SHA256
     &X-Amz-Credential=AKIA…/20260919/ap-south-1/s3/aws4_request
     &X-Amz-Date=20260919T000000Z
     &X-Amz-Expires=300
     &X-Amz-SignedHeaders=host
     &X-Amz-Signature=aeeed9bbccd4…
```

**When S3 receives it:** it reads the access key ID from the query, **fetches the secret key** on its side, recomputes the signature, checks the **expiry**, and compares. If the signature **received in the request** matches the one **computed by S3**, the request is **authenticated**. Then S3 checks that the **signer's IAM permissions** allow the action.

---

## Demo: S3Presigner in Spring Boot

### 1. `S3Presigner` bean

`S3Presigner` is part of the SDK. It **generates presigned URLs** for S3 operations like GET and PUT. It **doesn't call AWS**; it signs locally with your credentials.

```java
@Configuration
public class S3Config {

    @Value("${aws.region}")            private String region;
    @Value("${aws.access-key-id}")     private String accessKey;
    @Value("${aws.secret-access-key}") private String secretKey;

    @Bean
    public S3Presigner s3Presigner() {
        AwsBasicCredentials credentials = AwsBasicCredentials.create(accessKey, secretKey);
        return S3Presigner.builder()
                .region(Region.of(region))
                .credentialsProvider(StaticCredentialsProvider.create(credentials))
                .build();
    }
}
```

> On EC2/ECS, use `DefaultCredentialsProvider.create()` instead (see [Part 2](10b-aws-s3-part-2.md#spring-boot-config-with-defaultcredentialsprovider)).

### 2. Generate a presigned upload URL

```java
@RestController
@RequestMapping("/api")
public class PresignedController {

    @Autowired
    private S3Presigner presigner;

    @Value("${aws.s3.bucket-name}")
    private String bucket;

    @GetMapping("/presigned-upload")
    public String generateUploadUrl(@RequestParam String key) {

        // 1. A normal PutObject request
        PutObjectRequest putObjectRequest = PutObjectRequest.builder()
                .bucket(bucket)
                .key(key)
                .contentType("video/mp4")
                .build();

        // 2. Wrap it in a PutObjectPresignRequest with an expiry time
        PutObjectPresignRequest presignRequest = PutObjectPresignRequest.builder()
                .signatureDuration(Duration.ofMinutes(5))
                .putObjectRequest(putObjectRequest)
                .build();

        // 3. Pass it to the presigner, which generates the URL
        PresignedPutObjectRequest presignedRequest = presigner.presignPutObject(presignRequest);
        return presignedRequest.url().toString();
    }
}
```

Call `GET /api/presigned-upload?key=testfile.mp4`:

![Postman – GET presigned-upload?key=testfile.mp4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10d-aws-s3-part-4/img-002.png)

Output (access key ID replaced with a placeholder):

```
https://conceptsbyshrayansh-demo.s3.ap-south-1.amazonaws.com/testfile.mp4
  ?X-Amz-Algorithm=AWS4-HMAC-SHA256
  &X-Amz-Date=20261002T103109Z
  &X-Amz-SignedHeaders=content-type%3Bhost
  &X-Amz-Credential=AKIAEXAMPLE%2F20261002%2Fap-south-1%2Fs3%2Faws4_request
  &X-Amz-Expires=300
  &X-Amz-Signature=ce3a405639d7c71eef10301b935770334901ff8374810db7a3ab8ad1429de3ef
```

### 3. Upload directly to S3 with that URL

Use the presigned URL with **`PUT`** and attach the file as the **binary body**:

![Postman – PUT to presigned URL with binary body testfile.mp4 → 200 OK](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10d-aws-s3-part-4/img-003.png)

The file appears in the bucket, and your server never touched the bytes:

![Bucket shows testfile.mp4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10d-aws-s3-part-4/img-004.png)

Equivalent with `curl`:

```bash
curl -X PUT -H "Content-Type: video/mp4" --upload-file testfile.mp4 "<presigned-url>"
```

### 4. Generate a presigned download URL

```java
@GetMapping("/presigned-download")
public String generateDownloadUrl(@RequestParam String key) {

    GetObjectRequest getObjectRequest = GetObjectRequest.builder()
            .bucket(bucket)
            .key(key)
            .build();

    GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
            .signatureDuration(Duration.ofMinutes(5))
            .getObjectRequest(getObjectRequest)
            .build();

    PresignedGetObjectRequest presignedRequest = presigner.presignGetObject(presignRequest);
    return presignedRequest.url().toString();
}
```

Open the returned URL in a browser (or an `<img src>` / `<video src>`) and the file downloads straight from S3.

---

## Gotchas and best practices

| Topic | Note |
|---|---|
| **Signed headers must match** | If you set `.contentType("video/mp4")` when presigning, `content-type` becomes a **signed header**. The client **must send exactly** `Content-Type: video/mp4`, or S3 returns `403 SignatureDoesNotMatch`. |
| **Expiry** | Keep it short (minutes). SDK maximum is **7 days** with IAM user keys. With **role/temporary credentials**, the URL also dies when those credentials expire (e.g. ~6–12 h on EC2/ECS). |
| **Permissions** | A presigned URL can only do what the **signer's** IAM identity is allowed to do. If the signer lacks `s3:PutObject`, the URL fails. |
| **Authorise before signing** | Your server must check that the logged-in user is allowed to access that key **before** handing out a URL. |
| **Key naming** | Generate keys server-side (e.g. `uploads/{userId}/{uuid}.mp4`) so users can't overwrite each other's files. |
| **Verify after upload** | Use `HeadObject` to confirm the object exists and check its size and type before saving a DB record. |
| **Large files** | Presign each **UploadPart** of a multipart upload so the browser can upload big files in parallel parts ([Part 3](10c-aws-s3-part-3.md#2-multipart-upload)). |
| **Browser uploads** | Configure **CORS** on the bucket to allow `PUT`/`GET` from your web app's origin. |
| **Size limits** | A presigned PUT can't enforce a maximum size; use a **presigned POST** (with a policy such as `content-length-range`) if you need to. |
| **Downloads at scale** | For public-ish content served to many users, use **CloudFront signed URLs** instead (next note). |

---

## Quick revision

- **Proxy approach** (user → server → S3) wastes bandwidth and threads, hits timeouts and adds latency.
- ❌ Public buckets and ❌ sharing keys are wrong.
- **Presigned URL** = a time-limited, signed "ticket" for **one object + one action**, created by your server, verified by S3. No keys reach the user; the bytes flow directly between user and S3.
- Upload flow: ask the server → get a presigned PUT URL → PUT bytes to S3 → tell the server "done" → server calls **HeadObject** → saves to DB.
- The URL contains the bucket/key, `X-Amz-Algorithm`, `X-Amz-Credential`, `X-Amz-Date`, `X-Amz-Expires`, `X-Amz-SignedHeaders` and `X-Amz-Signature`, and **no body**.
- SigV4 with **`UNSIGNED-PAYLOAD`**, with the signature in the **query string**.
- SDK: `S3Presigner` → `presignPutObject(PutObjectPresignRequest)` / `presignGetObject(GetObjectPresignRequest)` with `signatureDuration`.
- Watch for **signed headers** (Content-Type must match), **short expiry**, **authorisation before signing** and **CORS**.

---

> ⬅️ Previous [10 · S3 Part 3 (S3 APIs)](10c-aws-s3-part-3.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [11 · CloudFront (CDN)](11-aws-cloudfront.md)
