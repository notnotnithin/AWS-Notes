# 13 · SNS – Simple Notification Service

> ⬅️ Previous [12 · SQS](12-aws-sqs.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [14 · Lambda Part 1](14a-aws-lambda-part-1.md)

---

## Table of Contents

1. [The problem with an app sending to many queues](#the-problem-an-app-talking-to-many-queues-directly)
2. [What is SNS?](#what-is-sns)
3. [High-level SNS flow (fan-out)](#high-level-sns-flow-fan-out)
4. Doubts answered
   1. [What if a subscriber can't receive a message? (retries + subscription DLQ)](#doubt-1--what-if-a-subscriber-cant-receive-the-message)
   2. [Does every subscriber get every message? (filter policies)](#doubt-2--does-every-subscriber-get-every-message-filter-policies)
   3. [Ordering and duplicates (Standard vs FIFO topics)](#doubt-3--does-sns-keep-order-and-avoid-duplicates)
5. [Hands-on: AWS console setup](#aws-console-setup)
6. [Spring Boot integration](#spring-boot-integration)
7. [Extra: SNS + SQS fan-out pattern, other subscriber types](#extra-good-to-know)
8. [Quick revision](#quick-revision)

---

## The problem: an app talking to many queues directly

So far, an application sends messages **straight to SQS queues**:

```
Application ──► SQS queue 1
            └─► SQS queue 2
```

**Problems:**

1. **Adding or removing a queue needs an application code change.** A new "SQS queue 3" means redeploying the app; deleting queue 1 means another code change.
2. **Publishing to all queues** means the app calls `send(...)` **one by one** for each queue (slow and error-prone, with partial failures).
3. **Smart routing logic lives in the app:**

```
if (condition1) send → queue1
if (condition2) send → queue2
if (condition3) send → queue1 and queue2
...
```

![Application with conditional send logic to 3 queues](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/diagram-004.png)

The producer becomes **tightly coupled** to every consumer.

---

## What is SNS?

**SNS (Simple Notification Service)** is a fully managed **pub/sub** (publish/subscribe) service.

- Think of it as a **loudspeaker for messages**.
- The **sender publishes one message to a topic**, and **everyone subscribed gets a copy**.
- **The sender doesn't know, or care, who is listening.**

```
                                   ┌──► Billing SQS queue   (Order-1001)
Producer ── announcement ──► SNS topic "order-events" ──► Shipping SQS queue  (Order-1001)
                                   └──► Xyz SQS queue       (Order-1001)
                     (anyone listening to the topic gets a copy)
```

| Term | Meaning |
|---|---|
| **Topic** | A named channel you publish to (e.g. `order-events`) |
| **Publisher** | Whoever sends messages to the topic |
| **Subscription** | A link from the topic to an **endpoint** |
| **Subscriber endpoints** | SQS queues, Lambda functions, HTTP/HTTPS webhooks, email, SMS, mobile push, Kinesis Data Firehose |

Adding a new consumer now means **adding a subscription**, with **no producer code change**.

---

## High-level SNS flow (fan-out)

```
Producer          SNS topic                     Subscribers
   │── publish an order ──►│
   │                       │ SNS looks at its subscriptions
   │                       │── push a copy ──► Billing SQS queue
   │                       │── push a copy ──► Shipping SQS queue
   │                       │
   Each queue keeps its own copy until its own worker reads it.
```

![Sequence: producer publishes → SNS pushes a copy to billing and shipping queues](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/diagram-006.png)

> **SNS pushes** to subscribers (unlike SQS, where consumers **pull**). SNS **doesn't store** messages for later reading. Pairing SNS with SQS queues gives each consumer a **durable buffer** of its own.

---

## Doubt 1 – What if a subscriber can't receive the message?

Is the message lost? **Not immediately.** The SNS topic doesn't discard an undelivered message straight away:

```
SNS topic tries to publish to a subscriber
        │
   message failed
        │
  check the retry policy ──(retries left)──► try again
        │
  all retries finished
        │
  subscription DLQ enabled? ── NO ──► message discarded ❌
        │ YES
        ▼
  put the message in THAT subscriber's DLQ (an SQS queue)
```

![Flow: retry policy then subscription DLQ or discard](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/diagram-007.png)

> ⚠️ **This DLQ isn't the same as an SQS DLQ:**
> - **SQS DLQ:** the message lands there when a **worker can't process** it ([12 · SQS](12-aws-sqs.md#5-poison-messages--dead-letter-queue-dlq)).
> - **Subscription (SNS) DLQ:** the message lands there when the **SNS topic can't deliver** it to a particular subscriber (e.g. the queue was deleted, permissions are wrong, or the HTTP endpoint is down).

The DLQ is configured **per subscription** (**Redrive policy (dead-letter queue)**). For SQS/Lambda endpoints AWS retries several times quickly; for HTTP/S endpoints you can customise the **delivery retry policy**.

---

## Doubt 2 – Does every subscriber get every message? (filter policies)

**By default, yes** (pure **fan-out**). But you can add a **filter policy** to a subscription, so that **a subscriber only gets messages that match**.

**Example:**

- **Billing** queue: **no filter**, so it gets **everything**.
- **Shipping** queue: filter `{"type": ["physical"]}`, so it gets **only physical orders**.

```
Publish order (attribute type = physical)
   → Billing:  pushed (no filter, everything passes)
   → Shipping: pushed (filter matches) ✅

Publish order (attribute type = digital)
   → Billing:  pushed (no filter)
   → Shipping: NOT pushed (filter doesn't match) ❌
```

![Sequence: physical order goes to both, digital order only to billing](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/diagram-008.png)

### Filter policy syntax

| Kind | Example | Matches |
|---|---|---|
| **Exact value** | `{"type": ["physical"], "amount": [100]}` | `type = physical` **and** `amount = 100` |
| **Any of** | `{"type": ["physical", "digital"]}` | either one |
| **Anything but** | `{"type": [{"anything-but": ["test", "debug"]}]}` | everything except those |
| **Prefix** | `{"orderId": [{"prefix": "EU-"}]}` | `EU-1001` |
| **Suffix** | `{"orderId": [{"suffix": "-RUSH"}]}` | `1001-RUSH` |
| **Equals ignore case** | `{"type": [{"equals-ignore-case": "Physical"}]}` | `physical`, `PHYSICAL` |
| **Numeric** | `{"amount": [{"numeric": [">=", 1000, "<=", 5000]}]}` | 1000 to 5000 |
| **Exists** | `{"coupon": [{"exists": true}]}` | the attribute is present |
| **OR across keys** | `{"$or": [{"type": ["physical"]}, {"amount": [{"numeric": [">", 5000]}]}]}` | either rule |

> Different **keys** in one policy are combined with **AND**; values in one key's array are **OR**.

### Two places to filter on (filter policy scope)

| Scope | Filters on |
|---|---|
| **MessageAttributes** *(default)* | The **attributes you attach when publishing** (the "header" part) |
| **MessageBody** | **Fields inside the JSON body** |

What a subscriber receives (the SNS **envelope**):

```json
{
  "MessageId": "6f1c2b8a-3d4e-4f5a-9b6c-7d8e9f0a1b2c",
  "TopicArn": "arn:aws:sns:ap-south-1:123456789012:conceptsbyshrayansh-order-events",
  "Subject": "optional subject",
  "Message": "{\"orderId\":\"1001\",\"amount\":1500}",
  "Timestamp": "2026-10-21T09:00:00.000Z",
  "MessageAttributes": { "type": { "Type": "String", "Value": "physical" } }
}
```

---

## Doubt 3 – Does SNS keep order and avoid duplicates?

| **Standard topic** | **FIFO topic** (name ends in `.fifo`) |
|---|---|
| **No ordering** guarantee | **Order is maintained per message group** |
| The **same message can be delivered twice** | **Duplicates** sent by publishers are **removed** within a **5-minute window** (dedup ID) |
| Supports all subscriber types | Subscribers are **SQS FIFO queues** (and SQS standard queues, without order guarantees) |
| Very high throughput | Lower throughput |

**FIFO end to end:**

```
Producer ── publish Msg-A1 (group A, dedup D1) ──► SNS FIFO topic ── push Msg-A1 then Msg-A2 ──► SQS FIFO queue ──► Worker
         ── publish Msg-A2 (group A, dedup D2) ──►                    (in order)                   receives A1, then A2
Order is kept per message group, all the way from the topic to the queue.
```

---

## AWS console setup

**Target setup:**

```
                                              ┌──(all events)──────────► Conceptsbyshrayansh-billing-queue
Spring Boot app ──► SNS topic                 │
                    Conceptsbyshrayansh-order-events ──(only physical)──► Conceptsbyshrayansh-shipping-queue

Spring Boot app ──► SNS FIFO topic Conceptsbyshrayansh-order-events.fifo ──► Conceptsbyshrayansh-billing-queue.fifo
```

### Step 1 – Create the SQS queues

As covered in [12 · SQS](12-aws-sqs.md#aws-console-setup), create `Conceptsbyshrayansh-billing-queue`, `Conceptsbyshrayansh-shipping-queue` and `Conceptsbyshrayansh-billing-queue.fifo`:

![SQS queues list](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-002.png)

### Step 2 – Create a Standard topic

**SNS → Topics → Create topic** → type **Standard** → name `Conceptsbyshrayansh-order-events` → leave everything else as default → **Create topic**.

![Create topic – Standard, name](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-003.png)

![Topic created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-004.png)

### Step 3 – Subscribe the queues to the topic

**SQS → choose the queue (`Conceptsbyshrayansh-billing-queue`) → SNS subscriptions → Subscribe to Amazon SNS topic** → select the topic → **Save**.

![Queue – SNS subscriptions tab](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-005.png)

![Subscribe to Amazon SNS topic](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-006.png)

![Select the topic ARN and save](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-007.png)

Do the same for `Conceptsbyshrayansh-shipping-queue`:

![Shipping queue subscribed](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-008.png)

**Check the SQS queue's access policy.** Subscribing from the SQS console **automatically adds a statement** giving **this specific SNS topic** permission to send messages to the queue:

![Queue access policy – allows SNS topic to SendMessage](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-009.png)

```json
{
  "Sid": "topic-subscription-arn:aws:sns:ap-south-1:123456789012:Conceptsbyshrayansh-order-events",
  "Effect": "Allow",
  "Principal": { "AWS": "*" },
  "Action": "SQS:SendMessage",
  "Resource": "arn:aws:sqs:ap-south-1:123456789012:Conceptsbyshrayansh-shipping-queue",
  "Condition": {
    "ArnLike": { "aws:SourceArn": "arn:aws:sns:ap-south-1:123456789012:Conceptsbyshrayansh-order-events" }
  }
}
```

- **What** operation is allowed: `SQS:SendMessage`
- **On which** resource: the shipping queue
- **Who** can perform it: only the topic given in `aws:SourceArn`

> If you subscribe from the **SNS** side instead, you must add this queue policy yourself, or SNS can't deliver.

### Step 4 – Add a filter to the shipping subscription

**SNS → Topics → choose the topic → Subscriptions → choose the shipping subscription**:

![Topic subscriptions list](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-010.png)

![Subscription details – no filter policy configured](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-011.png)

**Edit → Subscription filter policy → turn it on** → scope **Message attributes** → JSON `{"type": ["physical"]}` → **Save**:

![Subscription filter policy – {"type":["physical"]}](images/13-aws-sns/img-012.png)

> ⏳ Filter changes can take a little while (up to ~15 min) to take full effect, so wait before testing.

### Step 5 – Repeat for the FIFO topic

| Where | Value |
|---|---|
| SNS → Topics → Create topic | Type **FIFO** |
| Name | `conceptsbyshrayansh-order-events.fifo` |
| Content-based deduplication | **Off** → Create topic |
| Attach SQS to SNS | SQS → `conceptsbyshrayansh-billing-queue.fifo` → SNS subscriptions → **Subscribe to Amazon SNS topic** → the FIFO topic → Save |

**Test from the console:** **Topic → Publish message**, add a message attribute `type = physical` (or `digital`), publish, then poll each queue in SQS to see who received it.

---

## Spring Boot integration

### Step 1 – IAM permission

Attach **`AmazonSNSFullAccess`** to the IAM user (demo):

![IAM user with AmazonSNSFullAccess](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/13-aws-sns/img-013.png)

Or a least-privilege inline policy:

```json
{
  "Effect": "Allow",
  "Action": "sns:Publish",
  "Resource": "arn:aws:sns:ap-south-1:*:Conceptsbyshrayansh-*"
}
```

### Step 2 – Dependencies (`pom.xml`)

```xml
<dependencies>
    <!-- SNS support: SnsTemplate etc. -->
    <dependency>
        <groupId>io.awspring.cloud</groupId>
        <artifactId>spring-cloud-aws-starter-sns</artifactId>
    </dependency>
    <!-- The worker listens to SQS queues, so SQS support is needed too -->
    <dependency>
        <groupId>io.awspring.cloud</groupId>
        <artifactId>spring-cloud-aws-starter-sqs</artifactId>
    </dependency>
</dependencies>

<dependencyManagement>
    <dependencies>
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

# The two topics (compulsory): use the topic ARN
sns.topic.standard=arn:aws:sns:ap-south-1:123456789012:Conceptsbyshrayansh-order-events
sns.topic.fifo=arn:aws:sns:ap-south-1:123456789012:conceptsbyshrayansh-order-events.fifo

# The three subscriber queues (compulsory): use the queue names
sqs.queue.billing=Conceptsbyshrayansh-billing-queue
sqs.queue.shipping=Conceptsbyshrayansh-shipping-queue
sqs.queue.billing-fifo=Conceptsbyshrayansh-billing-queue.fifo
```

### Step 4 – Beans: `SnsClient` and `SnsTemplate` (to publish to a topic)

```java
@Bean
public SnsClient snsClient() {
    AwsBasicCredentials credentials = AwsBasicCredentials.create(accessKey, secretKey);
    return SnsClient.builder()
            .region(Region.of(region))
            .credentialsProvider(StaticCredentialsProvider.create(credentials))
            .build();
}

@Bean
public SnsTemplate snsTemplate(SnsClient snsClient) {
    return new SnsTemplate(snsClient);
}
```

(You also need the `SqsAsyncClient` bean from [12 · SQS](12-aws-sqs.md#step-4--beans-sqsasyncclient-and-sqstemplate-for-sending) for the listeners.)

### Step 5 – Producer

```java
@RestController
@RequestMapping("/api/sns")
public class SNSController {

    @Autowired
    private SnsTemplate snsTemplate;

    @Value("${sns.topic.standard}")
    private String standardTopic;

    @Value("${sns.topic.fifo}")
    private String fifoTopic;

    @PostMapping("/standard")
    public String publish(@RequestParam String order, @RequestParam String type) {
        // The headers map is sent as MESSAGE ATTRIBUTES → used by the "type" filter policy
        snsTemplate.convertAndSend(standardTopic, order, Map.of("type", type));
        return "published successfully";
    }

    @PostMapping("/fifo")
    public String publishFifo(@RequestParam String order, @RequestParam String groupId) {
        // FIFO topics need a message group ID and a dedup ID
        snsTemplate.convertAndSend(fifoTopic, order, Map.of(
                SnsHeaders.MESSAGE_GROUP_ID_HEADER, groupId,
                SnsHeaders.MESSAGE_DEDUPLICATION_ID_HEADER, UUID.randomUUID().toString()));
        return "published successfully";
    }
}
```

### Step 6 – Worker (SQS listeners)

When SNS delivers to SQS, the queue message is by default the **SNS envelope** (the JSON shown earlier), and your actual payload is in its `"Message"` field.

- **`@SnsNotificationMessage`** extracts the `Message` from the envelope for you.
- Alternatively, enable **Raw message delivery** on the subscription (**SNS → Topic → Subscriptions → the subscription → Edit → Enable raw message delivery → Save**), so SQS receives **only the message body**.

```java
@SqsListener("${sqs.queue.billing}")
public void onBilling(@SnsNotificationMessage String order) {
    System.out.println("STANDARD queue: " + order);
}

@SqsListener("${sqs.queue.shipping}")
public void onShipping(String envelope) {
    // Without @SnsNotificationMessage (and without raw delivery),
    // parse the envelope JSON yourself and read the "Message" field
}

@SqsListener("${sqs.queue.billing-fifo}")
public void onBillingFifo(@SnsNotificationMessage String order,
                          @Header(SqsHeaders.MessageSystemAttributes.SQS_MESSAGE_GROUP_ID_HEADER) String groupId) {
    // business logic here
}
```

**Try it:**

- `POST /api/sns/standard?order=Order-1001&type=physical` → **both** billing and shipping receive it.
- `POST /api/sns/standard?order=Order-1002&type=digital` → **only billing** receives it.

---

## Extra: good to know

### SNS vs SQS at a glance

| | **SNS** | **SQS** |
|---|---|---|
| Model | **Pub/sub** (one → many) | **Queue** (one → one consumer group) |
| Delivery | **Push** to subscribers | Consumers **pull** (poll) |
| Persistence | No message storage (retries, then the subscription DLQ) | Stores messages up to 14 days |
| Typical use | Broadcast events, notifications, fan-out | Buffering work, decoupling, retries |

**Best of both:** the **SNS → multiple SQS queues** ("fan-out") pattern. Each service gets its own durable queue, processes at its own pace, has its own DLQ, and can be added or removed without touching the producer.

### Other subscriber types

- **Lambda**: run a function for each message
- **HTTP/HTTPS**: webhooks (must confirm the subscription)
- **Email / SMS / mobile push**: notifications to people and devices
- **Kinesis Data Firehose**: archive events to S3 or analytics

> Maximum SNS message size is **256 KB**. Use the extended client library and S3 for larger payloads. For complex event routing across many sources, also look at **Amazon EventBridge**.

---

## Quick revision

- Without SNS, the producer is **coupled** to every queue: code changes for new queues, sequential sends, routing logic in the app.
- **SNS** = a pub/sub **loudspeaker**: publish **once** to a **topic**, and every **subscription** gets a copy (**fan-out**). The publisher doesn't know who's listening.
- Delivery failures → **retry policy** → **subscription DLQ** (if enabled), otherwise discarded. A subscription DLQ ≠ an SQS consumer DLQ.
- **Filter policies** per subscription (on **message attributes** by default, or the **message body**): exact, any-of, anything-but, prefix, suffix, equals-ignore-case, numeric, exists, `$or`.
- **Standard topic** = no order, possible duplicates. **FIFO topic** (`.fifo`) = order per message group + 5-minute dedup, delivered to SQS FIFO queues.
- SQS subscriptions need a **queue access policy** allowing `SQS:SendMessage` from the topic (`aws:SourceArn`), which is added automatically when subscribing from the SQS console.
- Spring: `SnsTemplate.convertAndSend(topicArn, payload, headers)` (headers → message attributes; FIFO needs group and dedup IDs). Consume via `@SqsListener` + **`@SnsNotificationMessage`**, or enable **raw message delivery**.

---

> ⬅️ Previous [12 · SQS](12-aws-sqs.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [14 · Lambda Part 1](14a-aws-lambda-part-1.md)
