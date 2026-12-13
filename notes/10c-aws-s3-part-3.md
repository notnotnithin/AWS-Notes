# 10 · S3 – Part 3: S3 APIs (Upload, Multipart Upload, Download)

> ⬅️ Previous [10 · S3 Part 2 (Spring Boot ↔ S3)](10b-aws-s3-part-2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 4 (Presigned URLs)](10d-aws-s3-part-4.md)

---

## Table of Contents

1. [Setup recap (bucket, IAM user, policy, SDK)](#setup-recap)
2. [Top 3 S3 operations](#top-3-s3-operations)
3. [1. Upload a file – PutObject](#1-upload-a-file--putobject)
   - [PutObjectRequest fields](#putobjectrequest)
   - [RequestBody: fromBytes vs fromFile vs fromInputStream](#requestbody-flavours)
   - [Example 1: upload text](#example-1--upload-a-text-string)
   - [ETag](#etag)
   - [Example 2: upload a file (temp file / InputStream)](#example-2--upload-a-file-from-a-multipart-request)
4. [2. Multipart upload](#2-multipart-upload)
   - [Why: problems with a single PutObject](#problem-with-a-single-putobject)
   - [The 3 phases](#multipart-upload-has-3-phases)
   - [Rules to remember](#rules-to-remember)
   - [Code: initiate, upload part, list parts, complete, abort](#multipart-upload-apis-in-spring-boot)
5. [3. Download – GetObject (with Range)](#3-download--getobject)
6. [Other useful APIs](#other-useful-s3-apis)
7. [Quick revision](#quick-revision)

---

## Setup recap

In [Part 2](10b-aws-s3-part-2.md) you covered:

- the **setup and integration** between Spring Boot and S3
- **authentication** (via access key / secret key, and via an IAM role)
- **authorization** (via IAM policies)

This part uses the same setup.

**Bucket:** `conceptsbyshrayansh-demo` (ARN `arn:aws:s3:::conceptsbyshrayansh-demo`) in `ap-south-1`.

![Bucket conceptsbyshrayansh-demo in ap-south-1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10c-aws-s3-part-3/img-002.png)

**IAM user** `S3-DEMO-USER` with an inline policy:

![S3-DEMO-USER with inline policy demoBucketAccess](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10c-aws-s3-part-3/img-003.png)

![Policy: ListAllMyBuckets on *, and s3:* on the bucket and its objects](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10c-aws-s3-part-3/img-004.png)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::conceptsbyshrayansh-demo",
        "arn:aws:s3:::conceptsbyshrayansh-demo/*"
      ]
    }
  ]
}
```

- **Statement 1:** `s3:ListAllMyBuckets` on `*` lets the user **list the buckets** in the account. It does **not** let the user access the objects inside those buckets; it only allows "show me the buckets".
- **Statement 2:** `s3:*` (all S3 operations) on the specified ARNs only.
  - `arn:aws:s3:::conceptsbyshrayansh-demo` → the **bucket** itself
  - `arn:aws:s3:::conceptsbyshrayansh-demo/*` → the **objects** in the bucket
  - **You need both**, because some S3 operations are **bucket-level** (e.g. `ListBucket`, `ListBucketMultipartUploads`) and others are **object-level** (e.g. `GetObject`, `PutObject`).

**Dependency, client bean and properties** (same as Part 2):

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>s3</artifactId>
    <version>2.28.11</version>
</dependency>
```

```java
@Configuration
public class S3Config {
    @Value("${aws.region}")            private String region;
    @Value("${aws.access-key-id}")     private String accessKey;
    @Value("${aws.secret-access-key}") private String secretKey;

    // S3Client is thread-safe: many requests can use it at the same time.
    // That's why it's created once as a @Bean.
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

```properties
aws.region=ap-south-1
aws.s3.bucket-name=conceptsbyshrayansh-demo
aws.access-key-id=${AWS_ACCESS_KEY_ID}         # store safely in a VAULT
aws.secret-access-key=${AWS_SECRET_ACCESS_KEY}
```

---

## Top 3 S3 operations

| Operation | API(s) |
|---|---|
| **1. Upload a file** | `PutObject` |
| **2. Multipart upload** | `CreateMultipartUpload`, `UploadPart`, `CompleteMultipartUpload`, `AbortMultipartUpload`, `ListParts`, `ListMultipartUploads` |
| **3. Download** | `GetObject` |

---

## 1. Upload a file – PutObject

**Stores one file (an object) in a bucket under a key you choose.**

```java
public PutObjectResponse putObject(PutObjectRequest putObjectRequest, RequestBody requestBody)
```

`putObject` takes **two parameters**: a **`PutObjectRequest`** (where and how to store it) and a **`RequestBody`** (the data).

### PutObjectRequest

| Field | Java builder | What it is | Why S3 needs it | Required? |
|---|---|---|---|---|
| **Bucket** | `.bucket(bucket)` | Name of the S3 bucket | Tells S3 **where** to store the object | ✅ Yes |
| **Key** | `.key(key)` | The object's unique key/name | **Identifies** the object inside the bucket | ✅ Yes |
| **Content-Type** | `.contentType(contentType)` | Type of content, e.g. `text/csv`, `image/png` | Stored as object **metadata** and **returned when downloading**. Without it, the content type is missing from S3's response, and clients like browsers need it to decide whether something is an image, video, audio, etc. | No (but recommended) |
| *Others* | `.metadata(map)`, `.storageClass(...)`, `.serverSideEncryption(...)`, `.contentDisposition(...)`, `.tagging(...)`, `.cacheControl(...)` … | | | No |

### RequestBody flavours

| Flavour | How it works | Memory impact |
|---|---|---|
| **`RequestBody.fromBytes(byte[])`** | The **entire data is already in memory** (a `byte[]` on the JVM heap): disk/source → `byte[]` (heap) → RequestBody → S3 | Whole file in heap ⚠️ fine for small payloads |
| **`RequestBody.fromFile(File)`** | Holds a **reference to a file on disk**. The SDK **reads it in chunks while sending** (read chunk → send chunk → read next chunk → …) | The whole file is **not** loaded into the heap ✅ |
| **`RequestBody.fromInputStream(stream, length)`** | Reads from a stream while sending. You must give the **content length** | Streaming ✅ |
| `RequestBody.fromString(String)` | Convenience for small text | In heap |

### Example 1 – upload a text string

```java
@PostMapping("/text")
public PutObjectResponseDTO uploadText(@RequestParam String key,
                                       @RequestParam String content,
                                       @RequestParam(defaultValue = "text/plain") String contentType) {

    PutObjectRequest putRequestObj = PutObjectRequest.builder()
            .bucket(bucket)
            .key(key)
            .contentType(contentType)
            .build();

    byte[] bytes = content.getBytes(StandardCharsets.UTF_8);
    PutObjectResponse response = s3Client.putObject(putRequestObj, RequestBody.fromBytes(bytes));

    return new PutObjectResponseDTO(key, response.eTag(), response.versionId());
}
```

**The client calls your Spring Boot API:**

```http
POST /text?key=reports/q3.csv&content=q3%20numbers&contentType=text/csv HTTP/1.1
Host: localhost:8080
```

**The AWS SDK turns it into this S3 request:**

```http
PUT /reports/q3.csv HTTP/1.1                                   ← key
Host: conceptsbyshrayansh-demo.s3.ap-south-1.amazonaws.com     ← bucket
Content-Type: text/csv
Content-Length: 10
Authorization: AWS4-HMAC-SHA256 Credential=...                 ← SigV4 (see Part 2)
x-amz-date: 20260930T102200Z

q3 numbers                                                     ← body
```

![Postman – upload text returns key, eTag, versionId](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10c-aws-s3-part-3/img-005.png)

### ETag

The **ETag** in the response is important.

```
Upload "q3 number"        to key reports/q3.csv  →  ETag: 12345
Upload "quarter3 number"  to key reports/q3.csv  →  ETag: 98765
```

- Think of the ETag as **a tag S3 assigns to a specific version of an object's content**. When the content changes, the ETag changes.
- Uses: **cache validation** (`If-None-Match`), **change detection**, **optimistic concurrency** (conditional writes with `If-Match`), and verifying multipart parts.
- ⚠️ **Never assume** that the same content on the same key produces the same ETag. It might or might not (multipart uploads and some encryption modes don't use a plain MD5).

### Example 2 – upload a file from a multipart request

**Option A: copy to a temporary file, then use `fromFile`.**

```java
@PostMapping("/thumbnail")
public String uploadThumbnail(@RequestParam("file") MultipartFile multipartFile) throws IOException {

    String key = "thumbnails/" + multipartFile.getOriginalFilename();

    // 1. Create a temporary file on the server
    File tempFile = File.createTempFile("thumbnail-", ".tmp");
    try {
        // 2. Copy the MultipartFile to the temp file (doesn't bring all bytes into memory)
        multipartFile.transferTo(tempFile);

        // 3. Build the S3 request
        PutObjectRequest putRequest = PutObjectRequest.builder()
                .bucket(bucket)
                .key(key)
                .contentType(multipartFile.getContentType())
                .build();

        // 4. Upload the temp file – bytes are read from disk in chunks
        s3Client.putObject(putRequest, RequestBody.fromFile(tempFile));
        return key;
    } finally {
        // 5. Always delete the temporary file
        tempFile.delete();
    }
}
```

**Option B: stream directly from the request's `InputStream`.**

```java
@PostMapping("/thumbnail")
public String uploadThumbnail(@RequestParam("file") MultipartFile multipartFile) throws IOException {

    String key = "thumbnails/" + multipartFile.getOriginalFilename();

    PutObjectRequest putRequest = PutObjectRequest.builder()
            .bucket(bucket)
            .key(key)
            .contentType(multipartFile.getContentType())
            .build();

    // The SDK uses the InputStream as the data source and reads from it while sending to S3
    s3Client.putObject(
            putRequest,
            RequestBody.fromInputStream(multipartFile.getInputStream(), multipartFile.getSize())
    );
    return key;
}
```

---

## 2. Multipart upload

### Problem with a single PutObject

Imagine uploading a **4 GB video** with one `PutObject`. At 90% your Wi-Fi drops. You have to **start again from zero**, because **S3 stores nothing until it has received the whole file**.

**Solution:** a **multipart upload** cuts the file into **parts**, like sending a large parcel as several small boxes.

| Single PutObject | Multipart upload |
|---|---|
| One failure loses everything | Only the **failed part** is re-sent |
| Limited to **5 GB** | Up to **5 TB** |
| One connection | Parts can go **in parallel** (faster) |
| Interrupted → the whole PUT must be retried | Interrupted → already-uploaded parts stay available; only failed parts are retried |

> AWS recommends multipart upload for objects **larger than ~100 MB**.

### Multipart upload has 3 phases

```
PHASE 1: START
   CreateMultipartUpload(key)
      → S3 returns an uploadId (a "ticket number" for this upload)

PHASE 2: SEND PARTS  (can be uploaded in parallel)
   UploadPart(uploadId, part 1) → returns ETag 1   (a "receipt" for each part)
   UploadPart(uploadId, part 2) → returns ETag 2
   UploadPart(uploadId, part 3) → returns ETag 3
        │
        ├── Any upload issue?  YES ─► ListMultipartUploads(bucket)
        │                               → which uploadIds are in progress (incomplete) in this bucket
        │                             ListParts(uploadId)
        │                               → which parts S3 has received (part 1 → ETag1, part 2 → ETag2 …)
        │                             → your app works out which part is missing and re-uploads just that part
        │
        └── NO, all parts uploaded
PHASE 3: FINISH
   CompleteMultipartUpload(uploadId, [part#, ETag] list) → S3 "glues" the parts together → the file now exists
   or
   AbortMultipartUpload(uploadId) → cancel and delete the uploaded parts
```

![Multipart upload flow: UploadPart in parallel, ListMultipartUploads and ListParts on issue](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/10c-aws-s3-part-3/diagram-012.png)

> ⚠️ **Notes**
> 1. **Until you call Complete, the file doesn't exist.** A half-uploaded video can't be downloaded or listed as a normal object.
> 2. **S3 keeps an unfinished upload forever, and you pay for the stored parts.** Always **complete or abort**. Add a **lifecycle rule** to "abort incomplete multipart uploads after N days" as a safety net.

### Rules to remember

| Rule | Value | Why |
|---|---|---|
| Part size | **At least 5 MiB** (except the last part), **at most 5 GiB** | Tiny parts would make gluing them expensive |
| Number of parts | **1 to 10,000** | S3 limit |
| Part numbers | Start at **1**; parts may arrive in **any order** | So you can upload in parallel |
| Sending the same part number again | **Replaces** the earlier part | So retrying a part is always safe |
| The last part | Can be **any size**, even 1 byte | Files rarely divide evenly |

### Multipart upload APIs in Spring Boot

**Initiate – `CreateMultipartUpload`**

```java
@PostMapping("/initiate")
public CreateMultipartResponseDTO initiate(@RequestParam String key) {
    CreateMultipartUploadRequest request = CreateMultipartUploadRequest.builder()
            .bucket(bucket)
            .key(key)
            .build();

    CreateMultipartUploadResponse response = s3Client.createMultipartUpload(request);
    return new CreateMultipartResponseDTO(response.key(), response.uploadId());
}
```

**Upload a part – `UploadPart`**

```java
@PostMapping("/{uploadId}/parts/{partNumber}")
public String uploadPart(@PathVariable String uploadId,
                         @PathVariable int partNumber,
                         @RequestParam String key,
                         @RequestParam int bytes) {

    byte[] data = new byte[bytes];
    // For testing: fill every position with the same byte.
    // In reality the client sends the file chunk (e.g. 5 MB each).
    Arrays.fill(data, (byte) ('A' + (partNumber % 26)));

    UploadPartRequest request = UploadPartRequest.builder()
            .bucket(bucket)
            .key(key)
            .uploadId(uploadId)
            .partNumber(partNumber)
            .build();

    UploadPartResponse response = s3Client.uploadPart(request, RequestBody.fromBytes(data));
    return response.eTag();
}
```

**List the parts received – `ListParts`**

```java
@GetMapping("/{uploadId}/parts")
public List<Map<String, Object>> listParts(@PathVariable String uploadId, @RequestParam String key) {

    ListPartsRequest request = ListPartsRequest.builder()
            .bucket(bucket)
            .key(key)
            .uploadId(uploadId)
            .build();

    // There can be up to 10,000 parts, but a single listParts call returns at most 1,000.
    // listPartsPaginator handles the pagination for you.
    SortedMap<Integer, Part> parts = new TreeMap<>();
    for (Part part : s3Client.listPartsPaginator(request).parts()) {
        parts.put(part.partNumber(), part);
    }

    return parts.values().stream()
            .map(p -> {
                Map<String, Object> map = new HashMap<>();
                map.put("partNumber", p.partNumber());
                map.put("size", p.size());
                map.put("eTag", p.eTag());
                return map;
            })
            .toList();
}
```

**Complete – `CompleteMultipartUpload`**

```java
@PostMapping("/{uploadId}/complete")
public Map<String, Object> complete(@PathVariable String uploadId, @RequestParam String key) {

    // 1. Fetch all the parts uploaded for this multipart upload
    //    and build a List<CompletedPart>, each holding the part number + ETag
    List<CompletedPart> completedParts = s3Client.listPartsPaginator(
                    ListPartsRequest.builder().bucket(bucket).key(key).uploadId(uploadId).build())
            .parts()
            .stream()
            .map(p -> CompletedPart.builder()
                    .partNumber(p.partNumber())
                    .eTag(p.eTag())
                    .build())
            .toList();

    // 2. Complete the multipart upload – S3 glues the parts together
    CompleteMultipartUploadRequest request = CompleteMultipartUploadRequest.builder()
            .bucket(bucket)
            .key(key)
            .uploadId(uploadId)
            .multipartUpload(m -> m.parts(completedParts))
            .build();

    CompleteMultipartUploadResponse response = s3Client.completeMultipartUpload(request);

    return Map.of("key", key, "parts", completedParts.size(), "eTag", response.eTag());
}
```

**Abort – `AbortMultipartUpload`**

```java
@DeleteMapping("/{uploadId}")
public void abort(@PathVariable String uploadId, @RequestParam String key) {
    AbortMultipartUploadRequest request = AbortMultipartUploadRequest.builder()
            .bucket(bucket)
            .key(key)
            .uploadId(uploadId)
            .build();
    s3Client.abortMultipartUpload(request);
}
```

> 💡 **Shortcut for production:** the SDK's **`S3TransferManager`** (built on the CRT-based `S3AsyncClient`) automatically splits large files into parts, uploads them in parallel, retries failed parts and completes the upload, with no manual multipart code.

---

## 3. Download – GetObject

- Returns a file's **bytes** together with its **details** (content type, size, ETag, metadata).
- It can also return **just part of a file** (using **Range**).

| Field | What it is | Required? |
|---|---|---|
| **Bucket** | Name of the S3 bucket | ✅ Yes |
| **Key** | The object's unique key/name | ✅ Yes |
| **Range** | Ask for **only part of the file**: used to **resume a broken download** or **jump to the middle of a video** | No |

**Range examples** for an object containing `q3 numbers` (10 bytes):

| Range value | Meaning | Returns |
|---|---|---|
| `bytes=0-1` | Byte 0 to byte 1 (both inclusive) | `q3` |
| `bytes=3-` | From byte 3 to the end | `numbers` |
| `bytes=-7` | The **last** 7 bytes | `numbers` |

```java
@GetMapping("/download")
public ResponseEntity<InputStreamResource> download(@RequestParam String key) {

    GetObjectRequest request = GetObjectRequest.builder()
            .bucket(bucket)
            .key(key)
            // .range("bytes=0-5242879")   // optional: first 5 MiB only
            .build();

    // A stream connected to S3 – the bytes are NOT all loaded into memory
    ResponseInputStream<GetObjectResponse> stream = s3Client.getObject(request);

    // The metadata: r.contentType(), r.contentLength(), r.eTag(), r.lastModified(),
    //               r.metadata(), r.storageClass(), ...
    GetObjectResponse r = stream.response();

    // Pass the stream to Spring: it reads from it, writes to the HTTP response body,
    // and closes it after copying to the browser.
    return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType(r.contentType()))
            .contentLength(r.contentLength())
            .header(HttpHeaders.ETAG, r.eTag())
            .body(new InputStreamResource(stream));
}
```

> Other variants: `s3Client.getObjectAsBytes(request)` (small files, loads them into memory) and `s3Client.getObject(request, Path)` (saves straight to a file).

---

## Other useful S3 APIs

| API | Purpose |
|---|---|
| `listObjectsV2` / `listObjectsV2Paginator` | List objects in a bucket, optionally by `prefix` (e.g. `thumbnails/`). Returns 1,000 keys per page. |
| `headObject` | Get **only the metadata** (size, type, ETag) without downloading the body. Also a cheap "does it exist?" check. |
| `deleteObject` / `deleteObjects` | Delete one object, or up to 1,000 in one call |
| `copyObject` | Copy/rename an object server-side (S3 has no "rename") |
| `putObjectTagging` / `getObjectTagging` | Manage object tags |
| `listBuckets` | List buckets in the account (needs `s3:ListAllMyBuckets`) |

---

## Quick revision

- The IAM policy needs **both** the bucket ARN (`…:::bucket`) for bucket-level actions and `…:::bucket/*` for object-level actions. `ListAllMyBuckets` only lists bucket names.
- `S3Client` is **thread-safe**, so create it once as a `@Bean`.
- **PutObject** = `PutObjectRequest` (bucket, key, contentType, …) + `RequestBody` (`fromBytes` = in heap; `fromFile` / `fromInputStream` = streamed in chunks).
- **ETag** = a fingerprint of an object's content version. Don't assume identical content gives an identical ETag.
- **Multipart upload:** Create (→ uploadId) → UploadPart (→ ETag per part, parallel, retry-safe) → **Complete** (glue) or **Abort**. Parts are 5 MiB–5 GiB, at most 10,000, giving objects up to 5 TB. An incomplete upload costs money until it's aborted.
- **GetObject** returns a stream plus metadata. **Range** (`bytes=0-1`, `bytes=3-`, `bytes=-7`) supports resuming downloads and video seeking.
- For big files in production, use **`S3TransferManager`**.

---

> ⬅️ Previous [10 · S3 Part 2 (Spring Boot ↔ S3)](10b-aws-s3-part-2.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [10 · S3 Part 4 (Presigned URLs)](10d-aws-s3-part-4.md)
