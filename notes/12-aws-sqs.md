# 12 · SQS – Simple Queue Service

> ⬅️ Previous [11 · CloudFront (CDN)](11-aws-cloudfront.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [13 · SNS](13-aws-sns.md)

---

## Table of Contents

1. [What is SQS?](#what-is-sqs)
2. [High-level flow and message states](#high-level-sqs-flow)
3. Common doubts, answered one by one
   1. [Continuous polling: short vs long polling](#1-continuous-polling--short-vs-long-polling)
   2. [Worker failure: visibility timeout](#2-worker-failure--visibility-timeout)
   3. [Ordering and duplicates: Standard vs FIFO](#3-message-ordering-and-duplicates--standard-vs-fifo)
   4. [One worker, multiple queues](#4-one-worker-multiple-queues)
   5. [Poison messages: Dead Letter Queue (DLQ)](#5-poison-messages--dead-letter-queue-dlq)
   6. [Long-running processing: heartbeat](#6-long-running-processing--heartbeat-changemessagevisibility)
   7. [Batch processing](#7-batch-processing)
4. [Hands-on: AWS Console setup (DLQs + main queues)](#aws-console-setup)
5. [Testing from the console (polling, failure → DLQ, redrive)](#testing-from-the-console)
6. [Spring Boot integration (Spring Cloud AWS)](#spring-boot-integration)
7. [Quick revision](#quick-revision)

---

## What is SQS?

**SQS (Simple Queue Service)** is a fully managed **message queuing service**.

- It lets different applications **communicate asynchronously** by **sending, storing and receiving messages**, **without both being available at the same time**.
- The **producer** puts messages in the queue, and the **worker (consumer)** reads them **at its own pace**.

```
Producer ──► [ SQS queue: Message1 | Message2 | Message3 ] ◄── Worker (consumer) reads at its own pace
```

![Producer → SQS queue with messages → worker reads at its own pace](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/diagram-001.png)

A **message** is a small piece of data (usually JSON), **up to 1 MiB** (2²⁰ bytes):

```json
{
  "job": "make-thumbnail",
  "videoKey": "videos/lecture-01.mp4"
}
```

> For bigger payloads, store the data in S3 and put only the **S3 key** in the message.

Because it's managed by AWS, SQS promises:

- **Durability:** messages are **stored redundantly across multiple AZs** and stay until they're **deleted**, **expire** (retention: 1 minute – 14 days, default 4 days) or are **moved to a DLQ**.
- **Scalability:** SQS **scales automatically**. You never provision queue capacity.
- **Every message arrives:** each message is handed to a worker **at least once**.

**Why use a queue?** To **decouple** services (the producer doesn't wait for the consumer), **absorb traffic spikes** (the queue buffers work), **retry** failed work safely, and **scale workers** independently.

---

## High-level SQS flow

```
Producer               SQS Queue                     Worker
   │── sendMessage ──────►│ status = AVAILABLE
   │                      │◄──────── poll (ReceiveMessage)
   │                      │ status = IN-FLIGHT ──message──►│
   │                      │                                │ process it
   │                      │◄──────── DeleteMessage ────────│
   │                      │ (deleted)
```

![Sequence: sendMessage → AVAILABLE → poll → IN-FLIGHT → process → delete](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/diagram-002.png)

### 1. Message states

| State | Meaning |
|---|---|
| **Available** | Ready to be received by a worker |
| **In-flight** | Received by a worker and **temporarily invisible** to other workers |
| **Delayed** | Stored in the queue but invisible until a **delay timer** expires, then becomes available |
| **Deleted** | Removed from the queue after a successful **delete** request |

### 2. Polling

Workers **poll** the queue using **`ReceiveMessage`**. SQS **doesn't push** messages to consumers; consumers **pull**.

This simple flow raises many doubts. Let's resolve them one by one.

---

## 1. Continuous polling – short vs long polling

> **Doubt:** do workers keep polling even when no messages are available? Isn't that wasteful?

| **Short polling** | **Long polling** (e.g. `WaitTimeSeconds = 20`) |
|---|---|
| `ReceiveMessage` → nothing → `ReceiveMessage` → nothing → `ReceiveMessage` → a message | `ReceiveMessage` → SQS **holds the call open** until **20 s pass** *or* **a message arrives** → a message |
| Returns immediately, even if empty. Many empty responses = **wasted calls and cost** | Far fewer empty responses, **cheaper**, and messages are delivered as soon as they arrive |

- Configure **`WaitTimeSeconds` between 1 and 20 seconds** (**20 s is the maximum**). `0` = short polling.
- Choose the wait time based on your expected **message arrival rate** and **latency** requirements.
- When a message arrives, SQS returns it; otherwise, the request returns empty when the wait time expires.
- Set it per queue (**Receive message wait time**) or per request.

---

## 2. Worker failure – visibility timeout

> **Doubt:** what if a message stays in-flight because the worker crashes or never finishes?

**Scenario:** two workers consume from the same queue.

```
Producer sends M1, M2                          → M1 AVAILABLE, M2 AVAILABLE
Worker1 polls → gets M1                        → M1 IN-FLIGHT (visibility timeout = 30 s): hidden from everyone else
Worker2 polls → gets M2                        → M2 IN-FLIGHT (30 s): hidden from everyone else
Worker1 finishes M1 within 30 s → deletes M1   → M1 DELETED ✅
Worker2 CRASHES 💥
30 s expire with no delete for M2              → M2 goes back to AVAILABLE
Any worker polls → gets M2                     → M2 IN-FLIGHT again (30 s)
```

![Sequence with two workers: M1 processed and deleted, worker2 crashes, M2 becomes available again](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/diagram-004.png)

- **Workers don't coordinate with each other.** The **visibility timeout alone** ensures that two workers don't normally get the same message at the same time.
- That's why you must **delete a message only when the job is finished**, **not when the worker accepts it**. If you delete first and then crash, the work is lost.
- Visibility timeout: **0 s – 12 hours** (default **30 s**). Set it longer than your typical processing time.

---

## 3. Message ordering and duplicates – Standard vs FIFO

> **Doubt:** do messages come out in the order the producer sent them? How are duplicates handled?

| | **Standard queue** | **FIFO queue** (name must end in **`.fifo`**) |
|---|---|---|
| **Ordering** | **No order guaranteed** (best-effort) | Messages with the **same `MessageGroupId`** are processed **in order**. **Different groups** can be processed **concurrently**. |
| **Deduplication** | The queue **can hold duplicates** (e.g. the publisher sends the same message twice) | **Suppresses duplicate sends** with the same **`MessageDeduplicationId`** within a fixed **5-minute deduplication window** |
| **Delivery** | **At-least-once** | **Exactly-once processing** (within the dedup window) |
| **Throughput** | **Very high**, nearly unlimited | Lower by default: **300 msg/s** without batching, **3,000 msg/s** with batches of 10 (the *high-throughput FIFO* mode goes much higher) |

### FIFO message groups in action

```
Producer sends: M1 (Group-A), M2 (Group-A), M3 (Group-B)    → all AVAILABLE

Worker1 polls → gets M1 (Group-A)   → M1 IN-FLIGHT. Group-A is now LOCKED to Worker1:
                                       no other worker can receive Group-A messages
Worker2 polls → gets M3 (Group-B)   → a different group, so it's allowed. M2 (Group-A) is NOT handed out
                                       until M1 is deleted (or leaves the queue)
Worker1 deletes M1                  → M1 DELETED
Worker polls → gets M2 (Group-A)    → now M2 can be processed, in order ✅
```

> ⚠️ **Head-of-line blocking:** if the first message in a group keeps failing, later messages **in that group** wait behind it until it succeeds or goes to the DLQ. **Other groups aren't affected.**
>
> 💡 Choose group IDs carefully, e.g. `orderId` or `customerId`, so ordering is kept **per entity** while different entities still process in parallel.

### The 5-minute deduplication window

```
10:00  Producer sends dedup ID "ord-11" → accepted and STORED (dedup ID ord-11 recorded at 10:00)
10:04  Network issue → producer resends "ord-11" → accepted but NOT stored (within 5 minutes) ✅
10:06  Network issue → producer resends "ord-11" → accepted and STORED AGAIN (window expired) → duplicate! ⚠️
```

- **Content-based deduplication** (queue setting): SQS creates the `MessageDeduplicationId` by **hashing the message body**.
- Turn it **off** if you want dedup based on a **specific field** (e.g. `orderId`). Then set `MessageDeduplicationId` explicitly.

> ✅ **Golden rule:** whether the queue is Standard or FIFO, **always assume a message can arrive twice**. Your worker must be **idempotent**: processing the same message twice must have the same effect as processing it once (e.g. check a processed-IDs table, or use upserts and conditional writes).

---

## 4. One worker, multiple queues

> **Doubt:** can one worker fetch from multiple queues?

**Yes**, but **one `ReceiveMessage` call reads from one queue only.** Two common designs:

| | **One thread per queue** | **One thread for all queues** (in order) |
|---|---|---|
| How | The worker app has multiple threads, each handling a different queue | One thread fetches from each queue in turn |
| Do queues block each other? | **No** | **Yes**: one slow job holds up all queues |
| Priority between queues | None (each runs freely) | **Strict** (first queue first) |
| Number of threads | Queues × concurrency (e.g. 2 queues × 3 = 6 threads) | 1 |

---

## 5. Poison messages – Dead Letter Queue (DLQ)

> **Doubt:** what if a message **keeps failing**? Will it retry forever?

No. Configure a **Dead Letter Queue** with a **`maxReceiveCount`**:

```
Main queue                           Worker                      DLQ
M1 AVAILABLE ── ReceiveMessage ──► attempt 1 → job fails
  (after visibility timeout) M1 AVAILABLE
           ── ReceiveMessage ──► attempt 2 → job fails
  (after visibility timeout) M1 AVAILABLE
           ── ReceiveMessage ──► attempt 3 → job fails
  maxReceiveCount = 3 reached → SQS MOVES M1 ───────────────────────► M1 in DLQ
```

- A developer finds the cause, **fixes it**, then **redrives** the message back to the main queue.
- **The DLQ type must match the main queue type** (Standard ↔ Standard, FIFO ↔ FIFO).
- Set a **longer retention** on the DLQ so you have time to investigate, and add a **CloudWatch alarm** on the DLQ's message count.

---

## 6. Long-running processing – heartbeat (ChangeMessageVisibility)

> **Doubt:** what if processing takes **longer** than the visibility timeout? Could another worker receive the same message?

**Yes, it could:**

```
Worker1 receives M1 (hidden for 30 s) → the job needs 90 s
30 s pass → M1 becomes AVAILABLE again
Worker2 receives M1 → also processes it → BOTH workers process the same message ❌
```

**Solutions:**

1. **Increase the visibility timeout** (queue-level, or per receive) to more than the maximum processing time.
2. If that's not an option, use a **heartbeat**: keep **extending** the visibility while you're still working.

```
10:00:00  ReceiveMessage → M1 hidden for 30 s → visible again at 10:00:30
          job starts (needs 90 s)
10:00:15  ChangeMessageVisibility(30 s) → new visible-again time: 10:00:45
10:00:30  ChangeMessageVisibility(30 s) → new visible-again time: 10:01:00
          … repeat every 15 s …
          done → DeleteMessage
```

![Heartbeat: ChangeMessageVisibility every 15 seconds](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/diagram-010.png)

> 📝 Each `ChangeMessageVisibility` call **resets** the deadline to *N seconds **from the call***. It **doesn't add** N seconds to the previous deadline. (The total can't exceed 12 hours from the original receive.)

---

## 7. Batch processing

> **Doubt:** can a worker fetch **multiple** messages in one request?

Yes, SQS supports **batch APIs** (up to **10** messages per request):

```
Producer ── SendMessageBatch (max 10) ──► Queue
         ◄── HTTP 200 OK: "9 accepted, 1 failed"   ← always read the per-entry results!
                                                     A partial failure is NOT an HTTP error
Worker ── ReceiveMessage (MaxNumberOfMessages = 10) ──► Queue
       ◄── up to 10 messages
Worker ── DeleteMessageBatch (only the ones that succeeded) ──► Queue
```

![Batch APIs: SendMessageBatch, ReceiveMessage up to 10, DeleteMessageBatch](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/diagram-012.png)

Batching **reduces API calls and cost** and **increases throughput** (especially for FIFO).

---

## AWS Console setup

You'll build two pairs of queues, each with a DLQ that receives messages after 3 failed tries:

```
                    ┌─► conceptsbyshrayansh-orders-queue   ──after 3 failed tries──► conceptsbyshrayansh-orders-dlq       (Standard)
App (Spring Boot) ──┤
                    └─► conceptsbyshrayansh-orders.fifo    ──after 3 failed tries──► conceptsbyshrayansh-orders-dlq.fifo  (FIFO)
```

![App → standard queue → DLQ, and FIFO queue → FIFO DLQ](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/diagram-011.png)

> A FIFO queue name **must end with `.fifo`**.

### Step 1 – Create the DLQs first

The main queue can only point to a DLQ that **already exists**.

Select the right Region → **SQS → Create queue**: choose the type (**Standard** or **FIFO**) and name (`conceptsbyshrayansh-orders-dlq` / `conceptsbyshrayansh-orders-dlq.fifo`).

> ⚠️ You **can't change the queue type** after creating it.

![Create queue – FIFO type, name ...-dlq.fifo](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-001.png)

![Create queue – Standard type and configuration](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-002.png)

**Configuration fields:**

| Setting | Meaning |
|---|---|
| **Visibility timeout** | How long an in-flight message stays hidden from others (default 30 s) |
| **Message retention period** | How long a message can stay in the queue (1 min – 14 days) |
| **Delivery delay** | A new message only becomes available after this delay (0–15 min) |
| **Maximum message size** | Up to 1 MiB |
| **Receive message wait time** | Short polling (0) or long polling (1–20 s) |
| **Content-based deduplication** *(FIFO)* | **On**: SQS generates `MessageDeduplicationId` by **hashing the body**. **Off** (default): set the dedup ID yourself (e.g. `orderId`) |

![FIFO configuration incl. content-based deduplication](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-003.png)

![Queue configuration settings](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-004.png)

![More configuration](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-005.png)

![Encryption / access policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-006.png)

**Redrive allow policy & DLQ settings** (both must be satisfied, like an **AND** condition):

1. **Redrive allow policy:** **which source queues** may use **this queue as their DLQ**. Default: **allow all**. To restrict it, enable it and select the specific queue (the main queue doesn't exist yet, so keep the default).
2. **Dead-letter queue:** (on the main queue) select the DLQ to use.

![Redrive allow policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-007.png)

Both DLQs are created:

![Both DLQs listed](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-008.png)

### Step 2 – Create the main queues and attach the DLQs

**SQS → Create queue** → `conceptsbyshrayansh-orders-queue` (Standard) and `conceptsbyshrayansh-orders.fifo` (FIFO). Use **long polling** (e.g. receive wait time 20 s).

![Create main FIFO queue](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-009.png)

![Create main Standard queue](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-011.png)

![Main queue configuration – long polling](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-010.png)

![Main queue configuration](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-012.png)

**Dead-letter queue → Enabled** → choose the matching DLQ → **Maximum receives = 3**:

![Attach DLQ with maximum receives 3](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-013.png)

---

## Testing from the console

Open the Standard main queue → **Send and receive messages**:

![Queue page – Send and receive messages](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-014.png)

![Send message / receive messages panels](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-015.png)

### Use case 1 – no messages, polling happens

Click **Poll for messages**. The console **keeps waiting for the polling duration**, then says there are no messages (long polling in action).

![Polling with no messages](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-016.png)

### Use case 2 – worker failure → DLQ

Send `{"orderId":1001}` → **poll** → **don't delete** → wait for the visibility timeout → **poll again**. The undeleted message **reappears**, and its **receive count** goes up.

![Send {"orderId":1001}](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-017.png)

**1st poll** (receive count 1):

![1st poll – receive count 1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-018.png)

**2nd poll**, not deleted (receive count 2):

![2nd poll – receive count 2](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-019.png)

**3rd poll**, not deleted (receive count 3):

![3rd poll – receive count 3](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-020.png)

Finally the message is **moved to the DLQ** (receive limit crossed):

![Message now in DLQ](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-021.png)

### Redrive from the DLQ

Open the **DLQ → Start DLQ redrive**:

![DLQ – Start DLQ redrive](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-022.png)

Choose **redrive to source queue(s)** (back where it came from) or to a **custom destination** queue:

![DLQ redrive options](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-023.png)

Check the **main (source) queue**: the message is back ✅

![Main queue has the message again](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-024.png)

The FIFO queue can be tested from the console the same way (you must enter a **message group ID**, and a dedup ID if content-based dedup is off).

---

## Spring Boot integration

### Step 1 – Give the IAM user permission

Attach **`AmazonSQSFullAccess`** (for the demo):

![IAM user – add permissions](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-025.png)

![Attach AmazonSQSFullAccess](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/12-aws-sqs/img-026.png)

Or, better, an **inline least-privilege policy**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage", "sqs:ReceiveMessage", "sqs:DeleteMessage",
        "sqs:ChangeMessageVisibility", "sqs:GetQueueAttributes",
        "sqs:GetQueueUrl", "sqs:PurgeQueue"
      ],
      "Resource": ["arn:aws:sqs:ap-south-1:*:conceptsbyshrayansh-*"]
    }
  ]
}
```

### Step 2 – Dependencies (`pom.xml`)

```xml
<dependencies>
    <!-- Spring Cloud AWS integration for SQS, e.g. @SqsListener to consume messages -->
    <dependency>
        <groupId>io.awspring.cloud</groupId>
        <artifactId>spring-cloud-aws-starter-sqs</artifactId>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
        <!-- Manages compatible versions of Spring Cloud AWS modules,
             so you don't specify a version for the starter -->
        <dependency>
            <groupId>io.awspring.cloud</groupId>
            <artifactId>spring-cloud-aws-dependencies</artifactId>
            <version>3.4.2</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### Step 3 – `application.properties`

```properties
aws.region=ap-south-1
aws.access-key-id=${ACCESS_KEY}
aws.secret-access-key=${SECRET_KEY}

sqs.queue.standard=conceptsbyshrayansh-orders-queue
sqs.queue.fifo=conceptsbyshrayansh-orders.fifo
```

### Step 4 – Beans: `SqsAsyncClient` and `SqsTemplate` (for sending)

```java
@Bean
public SqsAsyncClient sqsAsyncClient() {
    AwsBasicCredentials credentials = AwsBasicCredentials.create(accessKey, secretKey);
    return SqsAsyncClient.builder()
            .region(Region.of(region))
            .credentialsProvider(StaticCredentialsProvider.create(credentials))
            .build();
}

@Bean
public SqsTemplate sqsTemplate(SqsAsyncClient sqsAsyncClient) {
    return SqsTemplate.builder()
            .sqsAsyncClient(sqsAsyncClient)
            .build();
}
```

> Spring Cloud AWS can also auto-configure these from `spring.cloud.aws.region.static` and `spring.cloud.aws.credentials.*`, or use the default credentials chain or an IAM role on AWS.

### Step 5 – Producer

```java
@RestController
@RequestMapping("/api/sqs")
public class SQSController {

    @Autowired
    private SqsTemplate sqsTemplate;

    @Value("${sqs.queue.standard}")
    private String standardQueue;

    @Value("${sqs.queue.fifo}")
    private String fifoQueue;

    /** Standard queue: just send the order. */
    @PostMapping("/standard")
    public String sendOrder(@RequestParam String order) {
        sqsTemplate.send(standardQueue, order);
        return "msg sent successfully";
    }

    /** FIFO queue: send the order with a group ID (and a dedup ID). */
    @PostMapping("/fifo")
    public String sendFifoOrder(@RequestParam String order, @RequestParam String groupId) {
        sqsTemplate.send(to -> to
                .queue(fifoQueue)
                .payload(order)
                .messageGroupId(groupId)
                .messageDeduplicationId(UUID.randomUUID().toString()));
        return "msg sent successfully";
    }
}
```

> ⚠️ A **random** dedup ID means retries of the same order won't be deduplicated. In real code, use a **business key** (e.g. the order ID) as the `messageDeduplicationId`.

### Step 6 – Listener (worker)

```java
@Component
public class SqsListeners {

    /** Standard queue. Runs for every message. Returning normally means the message is deleted. */
    @SqsListener("${sqs.queue.standard}")
    public void onOrder(String order) {
        System.out.println("STANDARD queue: " + order);
    }

    /** FIFO queue. The framework keeps the order inside each group. */
    @SqsListener("${sqs.queue.fifo}")
    public void onFifoOrder(String order,
                            @Header(SqsHeaders.MessageSystemAttributes.SQS_MESSAGE_GROUP_ID_HEADER) String groupId) {
        System.out.println("FIFO queue: " + order + " group id: " + groupId);
    }
}
```

**How `@SqsListener` works:**

- Spring Cloud AWS detects `@SqsListener` and creates an **`SqsMessageListenerContainer`**.
- **Background threads** in that container **poll** the queue, **call your method**, and **delete the message** when the method completes successfully.
- If the method **throws an exception**, the message is **not deleted**: it becomes visible again after the visibility timeout and is retried (eventually going to the **DLQ**).

**Overriding queue settings on the listener:**

```java
@SqsListener(
        value = "${sqs.queue.standard}",
        maxMessagesPerPoll = "5",        // request up to 5 messages per poll
        maxConcurrentMessages = "5",     // process up to 5 messages concurrently
        pollTimeoutSeconds = "10",       // long-poll: wait up to 10 s for messages
        messageVisibilitySeconds = "60"  // request a 60 s visibility timeout for received messages
)
public void onOrder(String order) {
    // business logic
}
```

(These values are hard-coded here for the demo, but they can be read from `application.properties`.)

---

## Quick revision

- **SQS** = managed message queue for **asynchronous, decoupled** communication. Messages are up to 1 MiB, durable (multi-AZ), auto-scaling, and delivered **at least once**.
- **Flow:** send → AVAILABLE → ReceiveMessage → IN-FLIGHT → process → **DeleteMessage**. Consumers **poll**.
- **Long polling** (`WaitTimeSeconds` 1–20) avoids wasteful empty responses.
- **Visibility timeout** hides an in-flight message (default 30 s, max 12 h). If it isn't deleted in time, it reappears. **Delete only after processing.**
- **Standard** = unordered, possible duplicates, huge throughput. **FIFO** (`.fifo`) = ordered **per MessageGroupId**, **5-minute dedup window**, 300/3,000 msg/s. Watch for head-of-line blocking per group.
- **Always make consumers idempotent.**
- **DLQ** + `maxReceiveCount` handles poison messages. The DLQ type must match the main queue. Fix the problem, then **redrive**.
- **Heartbeat:** `ChangeMessageVisibility` resets the deadline from *now* for long jobs.
- **Batch APIs:** up to 10 per request. Always check **per-entry** results.
- **Spring Cloud AWS:** `SqsTemplate.send(...)` to produce; `@SqsListener` to consume (auto poll/delete; an exception means a retry).

---

> ⬅️ Previous [11 · CloudFront (CDN)](11-aws-cloudfront.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [13 · SNS](13-aws-sns.md)
