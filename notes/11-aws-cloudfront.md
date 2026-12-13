# 11 · CloudFront (CDN) – Part 1 & 2

> ⬅️ Previous [10 · S3 Part 4 (Presigned URLs)](10d-aws-s3-part-4.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [12 · SQS](12-aws-sqs.md)

---

## Table of Contents

1. [Problems with serving files via S3 presigned URLs](#problems-with-serving-files-directly-from-s3)
2. [What is CloudFront?](#what-is-cloudfront)
3. [How caching works: edge → regional edge cache → origin](#how-a-cloudfront-request-flows)
4. [CloudFront is a second door to your bucket: 3 security questions](#cloudfront-is-a-second-door-to-your-bucket)
5. [Part 1 hands-on: distribution with a private S3 origin (OAC)](#part-1-hands-on-cloudfront-in-front-of-a-private-s3-bucket)
   - [CloudFront authorization (bucket policy)](#cloudfront-authorization--bucket-policy)
   - [CloudFront authentication (OAC + SigV4)](#cloudfront-authentication--oac-origin-access-control)
   - [Test: cache miss vs hit](#test-cache-miss-vs-cache-hit)
6. [Part 2: signed CloudFront URLs (who may access content)](#part-2-signed-cloudfront-urls)
   - [Generate a key pair](#step-1--generate-an-rsa-key-pair)
   - [Public keys and key groups](#step-2--upload-the-public-key-and-create-a-key-group)
   - [Behaviors: which paths need signed URLs](#step-3--behaviors-which-paths-require-signed-urls)
   - [Spring Boot: generating signed URLs](#step-4--spring-boot-generate-signed-cloudfront-urls)
7. [Custom domain (branding) with ACM](#custom-domain-branding)
8. [Extra: TTLs, invalidation, signed cookies](#extra-good-to-know)
9. [Quick revision](#quick-revision)

---

## Problems with serving files directly from S3

With S3 presigned URLs ([10 · S3 Part 4](10d-aws-s3-part-4.md)), a download looks like this:

![User in London gets presigned URL from server in Mumbai and downloads from S3 in Mumbai](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/diagram-001.png)

Your server and the private S3 bucket are in **Mumbai**, and the **user is in London**. The problems:

1. **High latency.** The London user has to fetch the file from infrastructure in Mumbai. It travels a **long network path**.
2. **Repeated downloads.** If 1,000 students download the same file, S3 serves it **1,000 times**, increasing origin load and **data-transfer costs**.
3. **S3 bucket details are exposed.** From a presigned URL like

   ```
   https://conceptsbyshrayansh-demo.s3.ap-south-1.amazonaws.com/testfile.mp4?X-Amz-Algorithm=...&X-Amz-Credential=AKIA.../20261002/ap-south-1/s3/aws4_request&...
   ```

   anyone can learn the **bucket name**, the **Region**, the **object key** and the **access key ID**.
4. **Limited branding control.** Your company is `xyzcompany`, but users see a long `…s3.ap-south-1.amazonaws.com…` URL on an **AWS-owned domain**, which looks unprofessional.

---

## What is CloudFront?

- **CloudFront is AWS's CDN (Content Delivery Network).**
- It **delivers content to users from servers near them**: hundreds of **edge locations (PoPs)** around the world (see [02 · Global Infrastructure](02-aws-global-infrastructure.md#4-edge-location--point-of-presence-pop)).
- It caches static files (images, videos, JS, CSS) and can also accelerate dynamic APIs.
- It supports **HTTPS**, **custom domains**, **signed URLs and cookies**, **AWS WAF** and **Shield** (DDoS protection).

---

## How a CloudFront request flows

(Without signatures first.)

```
User (London)   Edge location     Regional edge cache       Our server     Origin (S3 private
                (near the user)   (between edges and S3,    (Mumbai)       bucket in Mumbai)
                                  serves many edges)
 │ "I want images/photo1.jpg" ─────────────────────────────────►│
 │◄──────────────────── returns CloudFront URL (no signature) ──│
 │── GET CloudFront URL ─►│
 │                        │ Cache hit? ── YES ─► return content
 │                        │ NO (miss) ─────────►│
 │                        │                     │ Cache hit? ── YES ─► return content → edge updates its cache
 │                        │                     │ NO (miss) ── fetch from origin ──────────────────────►│
 │                        │                     │◄──────────────────────────────── return the content ──│
 │                        │                     │ update cache
 │                        │◄────────────────────│ return content
 │                        │ update cache
 │◄───────────────────────│ return content
```

![Sequence diagram: user → edge location → regional edge cache → origin with cache hit/miss](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/diagram-004.png)

- **First request (cache miss):** the data travels origin → regional edge cache → edge → user, and is cached along the way.
- **Next requests (cache hit):** served from the **nearby edge**, which is fast and doesn't touch S3.

---

## CloudFront is a second door to your bucket

```
            1st door                                     2nd door
Spring Boot app ──IAM user credentials──► private S3 ◄── CloudFront distribution
(access key + secret key)                                (once you give CloudFront access to the
                                                          bucket, users need NO other credentials)
```

Because CloudFront becomes a **second door** into your private bucket, three big security questions arise:

| # | Question | Answer |
|---|---|---|
| 1 | How does the private S3 bucket **verify a request really comes from CloudFront** and hasn't been tampered with? (**CloudFront authentication**) | **OAC (Origin Access Control)**: CloudFront signs origin requests with SigV4 |
| 2 | Is **this specific** CloudFront distribution **authorised** to access the bucket? (**CloudFront authorization**) | **S3 bucket policy** allowing `cloudfront.amazonaws.com`, conditioned on **this distribution's ARN** |
| 3 | **Who** is allowed to access content through CloudFront? | **Signed CloudFront URLs / cookies** (Part 2) |

---

## Part 1 hands-on: CloudFront in front of a private S3 bucket

### Step 1 – A private S3 bucket

The same bucket as before (`conceptsbyshrayansh-demo`), with **Block all public access = On**:

![Bucket objects: q3.csv, thumbnails/, video/](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-001.png)

![Block all public access – On](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-002.png)

### Step 2 – Create the distribution

**CloudFront → Distributions → Create distribution**

> A **distribution** is just the **configuration** for CloudFront. In simple words, **the distribution tells your CDN how to behave.**

Give the distribution a name (e.g. `cdn-demo`):

![Create distribution – name cdn-demo, single website](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-003.png)

**Choose the origin**, i.e. the source CloudFront fetches from on a **cache miss**: **Amazon S3** → your bucket.

![Specify origin – Amazon S3, bucket, optional origin path](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-004.png)

> **Origin path (optional):** if your files are under `java/image1.jpg` and you set origin path `/java`, clients just request `image1.jpg` and CloudFront automatically fetches `/java/image1.jpg`.

### CloudFront authorization – bucket policy

Tick **"Allow private S3 bucket access to CloudFront (Recommended)"**. This **adds a policy to the S3 bucket** saying that **this CloudFront distribution may perform GET** on that bucket.

![Settings – allow private S3 bucket access to CloudFront, recommended origin and cache settings](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-005.png)

### CloudFront authentication – OAC (Origin Access Control)

- **OAC configures how CloudFront authenticates its requests to the origin (S3).**
- It uses **AWS Signature Version 4 (SigV4)**, the same signing mechanism from [S3 Part 2](10b-aws-s3-part-2.md#what-s3client-hides-from-you-sigv4-request-signing), where the SDK uses credentials to sign each request.
- The difference: **with OAC you don't configure or manage any secret key**. AWS manages the signing credentials and process internally.

> OAC replaces the older **OAI (Origin Access Identity)**. Use OAC for new distributions.

**Web Application Firewall (WAF):** enable it if you want protection against common web attacks and bots (it's chargeable); otherwise leave it off for the demo.

![Enable security – WAF on/off](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-007.png)

**Review and create** the distribution:

![Review and create](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-008.png)

### Verify what was configured

**1. OAC (CloudFront authentication).** The distribution's origin shows the **origin access control**:

![Distribution origins – origin access OAC](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-009.png)

![OAC details – signing protocol SigV4, always sign requests](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-010.png)

**2. S3 bucket policy (CloudFront authorization).** Open the bucket → **Permissions → Bucket policy**:

![Bucket permissions – bucket policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-011.png)

```json
{
  "Version": "2008-10-17",
  "Id": "PolicyForCloudFrontPrivateContent",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipal",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::conceptsbyshrayansh-demo/*",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/E16VGS9OW87NJG"
        }
      }
    }
  ]
}
```

1. **Principal:** the **CloudFront service** (but there can be many CloudFront distributions…)
2. **Action:** only **GET** (`s3:GetObject`)
3. **Resource:** objects in **this bucket**
4. **Condition:** **only this particular distribution** (`AWS:SourceArn`). Someone else's distribution can't read your bucket.

### Test: cache miss vs cache hit

Copy the **distribution domain name** (e.g. `d2vjpg2avflny.cloudfront.net`):

![Distribution domain name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-013.png)

**1st call** to `https://d2vjpg2avflny.cloudfront.net/q3.csv` returns the file, with response header **`X-Cache: Miss from cloudfront`**:

![1st call – body q3 numbers1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-014.png)

![1st call headers – X-Cache: Miss from cloudfront, X-Amz-Cf-Pop DEL54-P6](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-015.png)

**2nd call** returns **`X-Cache: Hit from cloudfront`**, much faster (25 ms vs 136 ms), plus an `Age` header (seconds the object has been in the cache):

![2nd call – body](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-016.png)

![2nd call headers – X-Cache: Hit from cloudfront, Age 19](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-017.png)

> `X-Amz-Cf-Pop` shows **which edge location** served the request (e.g. `DEL54` = Delhi).

---

## Part 2: signed CloudFront URLs

Back to the three security questions. Questions **1** (OAC) and **2** (bucket policy) are solved, but question **3** is still open:

> **Who** is authorised to access content through CloudFront? Right now **anyone** with the CloudFront URL can download.

That's where **signed CloudFront URLs** come in:

1. **You** (the app owner) generate a **private key and public key**.
2. **Your server keeps the private key.**
3. **CloudFront holds the public key.**
4. Your server generates a **signed CloudFront URL** with the **private key**, and **CloudFront validates it with the public key**.

> Notice the difference from S3 presigned URLs: S3 uses **symmetric HMAC (SigV4)** with your AWS secret key. CloudFront signed URLs use **asymmetric RSA/ECDSA** key pairs that **you** create, so no AWS credentials are involved at all.

### Step 1 – Generate an RSA key pair

```bash
# Generate a 2048-bit RSA private key and save it to a file
openssl genrsa -out cloudfront_private_key.pem 2048

# Read the private key, output the matching public key, and save it to a file
openssl rsa -pubout -in cloudfront_private_key.pem -out cloudfront_public_key.pem
```

> 🔐 **Treat `cloudfront_private_key.pem` like a password.** Never commit it to Git, never paste it into notes or screenshots, and store it in a secrets manager in production.

### Step 2 – Upload the public key and create a key group

Copy the public key (`pbcopy < cloudfront_public_key.pem` on macOS), then go to **CloudFront → Key management → Public keys → Create public key** and paste it:

![Create public key – name client1, paste key](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-020.png)

![Public key created – ID K3H2XII545C5ZW](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-021.png)

Note the **public key ID** (e.g. `K3H2XII545C5ZW`). This is the **key pair ID** your app will use.

**Adding a public key isn't enough.** It must belong to a **key group**: **Key management → Key groups → Create key group** → select the public key:

![Create key group – client1 with public key](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-022.png)

![Key group created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-023.png)

A key group can hold **many public keys** (up to 5), and you can have **many key groups**:

```
Group 1: public key 1, public key 2, … public key N
Group 2: public key 3, public key 4, … public key N
```

When a signed URL arrives, **which group** does CloudFront use, and **which public key** in that group?

### Step 3 – Behaviors: which paths require signed URLs

**Which group?** That's decided by the distribution's **behaviors**: **CloudFront → your distribution → Behaviors**.

By default there's only the **Default (`*`)** behavior, the fallback when no other path pattern matches. It has **Restrict viewer access = No**, so **no signed URL is required**.

![Behaviors tab – only Default (*)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-024.png)

**Create a behavior:** **Behaviors → Create behavior**

- **Path pattern:** `/thumbnails/*`, the paths this behavior applies to
- Origin: your S3 bucket
- Viewer protocol policy: Redirect HTTP to HTTPS

![Create behavior – path pattern /thumbnails/*](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-025.png)

- **Restrict viewer access: Yes** → **Trusted key groups** → select your key group (`client1`), the group to use when this pattern matches:

![Restrict viewer access – Yes, trusted key groups client1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-026.png)

- Cache policy: `CachingOptimized` (recommended for S3)

![Cache key and origin requests – CachingOptimized](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-027.png)

Now the distribution has two behaviors, evaluated in order:

| Precedence | Path pattern | Signed URL required? |
|---|---|---|
| 0 (first priority) | `/thumbnails/*` | ✅ Yes (key group `client1`) |
| 1 (last, fallback) | `Default (*)` | ❌ No |

![Behaviors – /thumbnails/* then Default (*)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-028.png)

**Which public key in the group?** The signed URL carries a **`Key-Pair-Id`** parameter (the public key ID). CloudFront uses **that** public key from the trusted key group to verify the signature.

### Step 4 – Spring Boot: generate signed CloudFront URLs

**`pom.xml`**: brings the CloudFront utilities, including signed-URL generation:

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>cloudfront</artifactId>
    <version>2.28.11</version>
</dependency>
```

**`application.properties`**

```properties
# CloudFront distribution domain
cdn.domain=d2vjpg2avflny.cloudfront.net
# Public key ID (Key-Pair-Id)
cdn.key-pair-id=K3H2XII545C5ZW
cdn.signed-url-expiry-minutes=120
# In production: cdn.private-key=${STORED_SAFELY_IN_VAULT}
# For local testing only:
cdn.private-key-path=/Users/<you>/cloudfront_private_key.pem
```

![Distribution domain name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-029.png)

![Public key ID](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-030.png)

**Controller**

```java
@RestController
@RequestMapping("/api/cdn")
public class CloudFrontDemoController {

    @Autowired
    private CloudFrontService urls;

    @GetMapping("/signed-url")
    public String signedUrl(@RequestParam String key) {
        return urls.signedUrl(key);
    }
}
```

**Service**

```java
@Service
public class CloudFrontService {

    @Value("${cdn.domain}")                    private String domain;
    @Value("${cdn.key-pair-id}")               private String keyPairId;
    @Value("${cdn.signed-url-expiry-minutes}") private Long expiry;
    @Value("${cdn.private-key-path}")          private String privateKeyPath;

    // Exposes the CloudFront signed-URL methods
    private final CloudFrontUtilities signer = CloudFrontUtilities.create();
    private PrivateKey privateKey;

    @PostConstruct
    public void init() {
        this.privateKey = loadPrivateKey(privateKeyPath);   // load the private key once at startup
    }

    public String signedUrl(String key) {
        Instant expiresAt = Instant.now().plus(Duration.ofMinutes(expiry));

        // URL-encode each path segment (spaces → %20)
        String path = Arrays.stream(key.split("/"))
                .map(part -> URLEncoder.encode(part, StandardCharsets.UTF_8).replace("+", "%20"))
                .collect(Collectors.joining("/"));

        // Distribution URL + key
        String resourceUrl = "https://" + domain + "/" + path;

        CannedSignerRequest request = CannedSignerRequest.builder()
                .resourceUrl(resourceUrl)
                .privateKey(privateKey)
                .keyPairId(keyPairId)
                .expirationDate(expiresAt)
                .build();

        SignedUrl signed = signer.getSignedUrlWithCannedPolicy(request);
        return signed.url();
    }

    private static PrivateKey loadPrivateKey(String path) {
        try {
            String pem = Files.readString(Path.of(path));
            String base64 = pem.replace("-----BEGIN PRIVATE KEY-----", "")
                               .replace("-----END PRIVATE KEY-----", "")
                               .replaceAll("\\s", "");
            byte[] der = Base64.getDecoder().decode(base64);
            return KeyFactory.getInstance("RSA").generatePrivate(new PKCS8EncodedKeySpec(der));
        } catch (Exception e) {
            throw new IllegalStateException("Could not load CloudFront private key", e);
        }
    }
}
```

> ⚠️ The loader expects a **PKCS#8** key (`-----BEGIN PRIVATE KEY-----`). OpenSSL 3 produces this by default. Older OpenSSL versions write PKCS#1 (`-----BEGIN RSA PRIVATE KEY-----`), so convert it with
> `openssl pkcs8 -topk8 -nocrypt -in cloudfront_private_key.pem -out cloudfront_private_key_pkcs8.pem`.

**Test:** `GET /api/cdn/signed-url?key=thumbnails/image1.png` returns:

```
https://d2vjpg2avflny.cloudfront.net/thumbnails/image1.png
  ?Expires=1792190700
  &Signature=MYnXVFv~it8ui8cvyguZHHZycPIyvBeyJ2Svu8I~ZkXjAN-...
  &Key-Pair-Id=K3H2XII545C5ZW
```

![Postman – signed URL generated](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-031.png)

Opening it in the browser shows the image ✅. Without the signature (or after `Expires`), CloudFront returns **403 Access Denied**.

![Browser shows image via signed URL](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-032.png)

**Now access another file, `q3.csv`, without a signed URL:**

![q3.csv works without signature](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-033.png)

It works, because `q3.csv` doesn't match `/thumbnails/*`. It falls into the **Default (`*`)** behavior, which has **Restrict viewer access = No**, so no signed URL is needed.

> **Canned vs custom policy:** a *canned* policy (used above) restricts **one URL** until an **expiry time**. A *custom* policy can also use **wildcards** (e.g. `thumbnails/*`), a **start time** and **IP ranges**. Use `getSignedUrlWithCustomPolicy` for that.

---

## Custom domain (branding)

The URL `https://d2vjpg2avflny.cloudfront.net/...` doesn't reflect your brand. Here's how to use `https://cdn.xyzcompany.in` instead.

**1.** **CloudFront → your distribution → General → Add domain**:

![Distribution general settings – Add domain](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-034.png)

**2.** Enter the custom domain you want, e.g. `cdn.xyzcompany.in`:

![Configure domains – cdn-xyzcompany.in](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-035.png)

**3.** **Create a TLS certificate** with **ACM** (AWS Certificate Manager). For CloudFront the certificate **must be in `us-east-1`**, and the console handles that.

![Get TLS certificate – Create certificate](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/11-aws-cloudfront/img-036.png)

**4.** ACM gives you a **CNAME name and value**. Add that record at your **domain provider** (GoDaddy, Route 53, etc.). This proves to AWS that **you own the domain**. Once the record is added, validation happens automatically (until then it's **PENDING**).

**5.** Once the certificate is associated with the distribution, add a **CNAME** at your domain provider:

```
cdn.xyzcompany.in   CNAME   d2vjpg2avflny.cloudfront.net
```

Any call to `https://cdn.xyzcompany.in` is resolved by your DNS provider to the CloudFront distribution. (With Route 53 you'd use an **Alias A record** instead.)

---

## Extra: good to know

| Topic | Note |
|---|---|
| **TTL** | How long objects stay in the cache: controlled by the **cache policy** (min/default/max TTL) and the origin's `Cache-Control` / `Expires` headers |
| **Invalidation** | Force-remove cached objects before their TTL expires: **Invalidations → Create** with paths like `/thumbnails/*` (the first 1,000 paths per month are free). For frequently changing assets, prefer **versioned file names** (`app.v2.js`). |
| **Cache key** | Decides what counts as "the same object" (path + chosen headers, cookies and query strings). A smaller cache key gives a higher hit ratio. |
| **Signed cookies** | Like signed URLs but cover **many files** (e.g. all HLS video segments) without signing each URL |
| **Origins** | Not just S3: ALB, EC2, API Gateway, Lambda function URLs, any HTTP server. Multiple origins can be routed by path behaviors. |
| **Edge compute** | **CloudFront Functions** (lightweight JS for header and URL rewrites) and **Lambda@Edge** (full Lambda) run code at the edge |
| **Price class** | Limit which edge locations are used to reduce cost |
| **Security** | HTTPS everywhere, **AWS WAF** integration, **Shield Standard** (DDoS) included for free |

---

## Quick revision

- Serving directly from S3 → **high latency for far-away users**, **repeated origin downloads**, an **exposed bucket, Region and key**, and **no branding**.
- **CloudFront = CDN**: content served from **edge locations** near users. On a miss: edge → **regional edge cache** → **origin**, caching on the way back.
- A **distribution** = CloudFront's configuration (origins, behaviors, cache policies, security, domains).
- CloudFront is a **second door** to the bucket, which raises 3 questions:
  1. **Authentication** → **OAC** (CloudFront signs origin requests with SigV4; AWS manages the keys).
  2. **Authorization** → a **bucket policy** with principal `cloudfront.amazonaws.com` + `s3:GetObject` + condition `AWS:SourceArn` = this distribution.
  3. **Who may view** → **signed URLs/cookies** using **your RSA key pair** (private key on the server, public key in a **key group**).
- **Behaviors** map **path patterns** (`/thumbnails/*`) to settings, including **Restrict viewer access + trusted key groups**. `Default (*)` is the fallback.
- A signed URL contains `Expires`, `Signature` and `Key-Pair-Id` (which public key to verify with).
- Check `X-Cache: Miss/Hit from cloudfront` and `Age` to confirm caching.
- **Custom domain:** add the domain → **ACM certificate (us-east-1)** validated via a DNS CNAME → CNAME/Alias your domain to the distribution.

---

> ⬅️ Previous [10 · S3 Part 4 (Presigned URLs)](10d-aws-s3-part-4.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [12 · SQS](12-aws-sqs.md)
