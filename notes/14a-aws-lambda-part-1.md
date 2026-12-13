# 14 · AWS Lambda – Part 1: Serverless Concepts, Lifecycle & Concurrency

> ⬅️ Previous [13 · SNS](13-aws-sns.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [14 · Lambda Part 2 & 3 (Hands-on)](14b-aws-lambda-part-2-and-3.md)

---

## Table of Contents

1. [Introduction: normal server vs Lambda](#introduction)
2. [Why is it called serverless?](#why-is-it-called-serverless)
3. [Traditional app vs Lambda](#traditional-app-vs-lambda)
4. [Typical Lambda invocation flow](#typical-lambda-invocation-flow)
5. [The execution environment](#what-is-an-execution-environment)
6. [The 3 lifecycle phases: Init, Invoke, Shutdown](#lambda-execution-lifecycle-3-phases)
7. [Cold start vs warm start](#cold-start-vs-warm-start)
8. [Scenarios: sequential vs parallel events](#scenarios)
9. [Concurrency, limits and throttling](#concurrency-and-limits)
10. [Synchronous vs asynchronous invocation](#synchronous-vs-asynchronous-invocation)
11. [Push vs pull (event source mapping)](#push-vs-pull)
12. [Reserved concurrency](#reserved-concurrency)
13. [Provisioned concurrency](#provisioned-concurrency)
14. [How Lambda knows which function to run](#how-does-lambda-know-which-function-to-invoke)
15. [Quick revision](#quick-revision)

---

## Introduction

Imagine you have a **small piece of Java code that should run only when something happens** (a file is uploaded, a message arrives, an API is called).

| With a normal server | With AWS Lambda |
|---|---|
| Rent a machine | You **don't own, rent or manage** any machine |
| Install Java | You give AWS **your code** and tell it **what should trigger it** |
| Deploy your app | When that thing happens, AWS **finds a computer, runs your code**, and later **throws the computer away** |
| Keep it running **24 hours a day** | |
| **Pay for every hour**, even when nothing happens | **Pay only for the time your code actually runs** (per-millisecond duration × memory, plus a tiny per-request fee) |

Lambda is AWS's **FaaS (Function as a Service)**. See [01 · Service Models → FaaS](01-aws-account-setup.md#faas--function-as-a-service).

---

## Why is it called serverless?

AWS Lambda clearly **creates servers temporarily**, so why "serverless"?

- **Serverless doesn't mean "no servers".** There are servers, but they're **AWS's responsibility**, not yours.
- In simple terms, a service is **serverless** when:
  - you **never manage a machine**,
  - it **scales by itself** (including **down to zero**), and
  - you **pay for use**.

---

## Traditional app vs Lambda

| | **Traditional** (Spring Boot on EC2 or a container) | **Lambda** |
|---|---|---|
| What runs | One application, **always running** | **Small functions**, started by **events** |
| Scaling | **You** add servers | **Automatic**: one copy per concurrent event, in parallel |
| When idle | You **still pay** | You pay **nothing** |
| One run lasts | As long as you like | **At most 15 minutes** |
| State in memory | Reliable | **Not reliable** (environments come and go) |
| Startup | Always warm | **Cold starts** |

---

## Typical Lambda invocation flow

```
Event source                     Lambda service                       Execution environment
(S3, Spring Boot app, SNS …)     (managed by AWS, always on)          (think of it as a temporary machine)
   │── event happens, invokes ────►│
   │   "XYZ Lambda function"       │ Checks: is there a free, warmed-up
   │                               │ environment for this function?
   │                               │ If not, create one (a COLD START)
   │                               │── hand over the event ──────────────►│
   │                               │                                      │ function (your code) runs
   │                               │◄─────────────── result or an error ──│
   │◄── result goes back (only for a synchronous call)                    │
```

![Sequence: event source → Lambda service → execution environment → result](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14a-aws-lambda-part-1/img-001.png)

---

## What is an execution environment?

When "Lambda creates a new execution environment for your function", what exactly is created?

> An **execution environment** is an **isolated, temporary runtime environment** that AWS provisions to execute your Lambda function.

It includes:

- an **operating system** (Amazon Linux, on a lightweight Firecracker micro-VM)
- the **language runtime** (the **JVM** for Java)
- the **Lambda runtime**, the bridge between your function and the Lambda service
- **your application code and dependencies**

**One environment executes one invocation at a time.**

![Execution environment: OS → Java runtime → handler; /var/task (your JAR), /tmp (disk), memory (your setting), CPU grows with memory](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14a-aws-lambda-part-1/img-002.png)

| Inside the environment | Notes |
|---|---|
| `/var/task` | Your JAR/code (read-only) |
| `/tmp` | Scratch disk, 512 MB by default, configurable up to 10 GB |
| **Memory** | **Your setting** (128 MB – 10,240 MB) |
| **CPU** | **Grows with memory**: more memory means more CPU (≈ 1 vCPU at 1,769 MB) |
| Static fields and blocks | Run **once**, live as long as the environment |
| Constructor | Runs **once** (the handler object is created once) |
| `handleRequest(...)` | Runs **once per event** |

AWS manages its lifecycle, including **creation, reuse and termination**.

---

## Lambda execution lifecycle: 3 phases

```
INIT PHASE  ──►  INVOKE PHASE  ──►  SHUTDOWN PHASE
```

| **Init** | **Invoke** | **Shutdown** |
|---|---|---|
| Starts the execution environment | Receives the event | After being **idle** for some time |
| Starts the language runtime (JVM) | Calls `handleRequest(event, context)` | The runtime receives a **shutdown signal** |
| Loads your application classes | Executes your business logic | Resources are released |
| Runs **static blocks and static field initialisation** | Returns the response or reports an error | |
| Creates the **handler object** and initialises instance fields (constructor) | | |

> 💡 **Best practice:** put expensive setup (SDK clients, DB connection pools, config loading) in **Init** (static fields or the constructor), so it's done **once** and reused by every warm invocation. Keep **per-request** data inside `handleRequest`.

---

## Cold start vs warm start

| | **Cold start** | **Warm start** |
|---|---|---|
| What it is | A **new environment** had to be created for this event | An **existing environment** was **reused** |
| Extra time | **Init:** create the VM, start the JVM, load classes, run static setup, constructor | **None** |
| In the CloudWatch `REPORT` line | `Init Duration: 620 ms` appears | No `Init Duration` |
| When it happens | The **first event**, after a **quiet period**, when **more copies are needed** (scaling out), **after a deployment** | Events **soon after** a previous one |

```
Cold:  [Create VM] → [Load code] → [Start JVM] → [Load class] → [Static block] → [Constructor] → [handleRequest]
Warm:                                    (environment already running) ──────────────────────► [handleRequest]
```

> ⚠️ **During warm starts, be careful with static data and instance variables.** Their values **survive across invocations** when the same environment and handler instance are reused. Don't store per-request or per-user state in fields; it can leak into the next request.

> 🐢 Java cold starts can be slow (JVM + Spring). Mitigations: **SnapStart** (Java), **provisioned concurrency**, smaller JARs, avoiding heavy frameworks inside the function, or tuning memory.

---

## Scenarios

### Scenario 1 – events one after another (same function)

```
Lambda service                Environment A
  Event 1 ──────────────────► (COLD start: environment A created) → done
  Event 2, one second later ─► (WARM start: environment A reused) → done
```

Events arrive **one at a time**, each finishing before the next starts → **one environment, reused**. The first event is cold; the rest are warm.

### Scenario 2 – several events at the same moment (same function)

```
Lambda service       Environment A                  Environment B
  2 events arrive at the same time
  Event 1 ──────────► (COLD: A created) → done
  Event 2 ──────────────────────────────────────────► (COLD: B created) → done
```

![Two simultaneous events create two environments](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14a-aws-lambda-part-1/img-004.png)

Two events **overlapping in time** → **two environments**. An environment takes **one event at a time**, so a second one is created while the first is busy. Afterwards, both remain available for reuse.

---

## Concurrency and limits

**Concurrency** = the number of environments **busy right now**, since one environment handles one event at a time.

> What if **10,000 events** arrive suddenly? Are 10,000 environments created?

1. **Default maximum concurrency:** the AWS quota is **1,000 concurrent executions per Region** (all functions together).
2. **Can it be increased?** Yes. Request an increase through **AWS Service Quotas**. AWS can raise it to tens of thousands, depending on eligibility and approval.
3. **10,000 events with a limit of 1,000?** About **9,000 events can't start immediately** (assuming all 1,000 slots are busy). This is called **throttling**: Lambda's way of saying "no, the concurrency limit has been reached."

| Invocation type | What happens when concurrency is exhausted |
|---|---|
| **Synchronous** (API call, ALB, API Gateway, SDK `RequestResponse`) | The caller gets a **throttling error (HTTP 429, `TooManyRequestsException`)** and must retry |
| **Asynchronous** (S3, SNS, SDK `Event`) | Lambda keeps the events in its **internal queue** and **retries for up to 6 hours**. **Maximum event age** controls how long an event can stay (configurable from **60 s to 6 h**). |
| **SQS event source mapping** | Messages **stay in the queue**. The poller only takes what it can run, so **nothing is lost**. |

> Lambda also has a **scaling rate**: each function can add up to **1,000 concurrent executions every 10 seconds**, so very sudden bursts ramp up over a few moments.

---

## Synchronous vs asynchronous invocation

| **Synchronous** (`InvocationType = RequestResponse`) | **Asynchronous** (`InvocationType = Event`) |
|---|---|
| The caller invokes Lambda and **waits for it to finish** | The caller **doesn't wait** for the business logic |
| Spring Boot sends the request → Lambda executes → Spring Boot **waits** → Lambda returns the response | Spring Boot **submits the event** → Lambda accepts it into its async queue → Spring Boot gets an **acknowledgement (HTTP 202)** → Lambda processes it independently |
| If Lambda takes 3 s, the caller waits about 3 s | ⚠️ The acknowledgement **doesn't mean** the processing **succeeded** |
| Errors are returned to the caller | Errors → Lambda **retries (2 more times by default)** → then **on-failure destination / DLQ** |

---

## Push vs pull

| **Push** | **Pull (polling)** |
|---|---|
| The **event source sends** the event to Lambda when something happens | Lambda uses an AWS-managed component called an **Event Source Mapping (ESM)** to **poll** the source |
| Lambda doesn't continuously ask whether new events are available | Lambda **keeps checking** for new records |
| Examples: S3, SNS, API Gateway, EventBridge | Examples: **SQS**, Kinesis, DynamoDB Streams, Kafka/MSK |

**SQS → Lambda flow (pull):**

1. Spring Boot publishes a message to SQS.
2. The event source mapping **polls** SQS.
3. It **retrieves** messages (in batches).
4. It **invokes Lambda** with the event (the messages).
5. On **success**, the message is **deleted** from SQS.
6. On **failure**, the message becomes **visible again** after the visibility timeout and is retried (then goes to the queue's DLQ). See [12 · SQS](12-aws-sqs.md).

---

## Reserved concurrency

> **Problem:** you have several functions sharing the 1,000 account limit. How do you **guarantee** capacity for important ones?

Use **reserved concurrency**: it **reserves and caps** the concurrency available to a specific function.

| Function | Reserved |
|---|---|
| Function A | 50 |
| Function B | 300 |
| Function C | 150 |
| Function D | 400 |
| **Unreserved pool** (everyone else) | **100** |

- This **protects critical functions** from being starved by other functions.
- It's also a **cap**: if function A is reserved at 50, it **can't use 51**, even if the account has plenty of spare concurrency. (Useful to protect a downstream database from being overwhelmed.)
- A function **without** a reservation (e.g. function E needing 200) can only use the **unreserved** 100.
- Reserved concurrency is **free**.
- Setting reserved concurrency to **0** effectively **turns a function off**.

---

## Provisioned concurrency

> **Problem:** you want to **avoid cold-start time** in the Init phase.

Use **provisioned concurrency**: you ask AWS to **initialise execution environments in advance** (think of it as a **warm pool**).

- Example: **provisioned concurrency = 100** → 100 environments are initialised and **ready** to handle invocations with no cold start.
- It **mainly reduces cold-start latency**. It **doesn't increase** your account's total concurrency quota.
- 💰 You **pay for those 100 environments even when they're not used**.
- It can be **scheduled or auto-scaled** (Application Auto Scaling), e.g. raised only during business hours.

| | Reserved concurrency | Provisioned concurrency |
|---|---|---|
| Purpose | **Guarantee and cap** capacity for a function | **Pre-warm** environments, so there are no cold starts |
| Cost | Free | Paid (per hour) |
| Effect on cold starts | None | Removes them (up to the provisioned amount) |

---

## How does Lambda know which function to invoke?

```
Events from:  Spring Boot app ─┐       ┌─► Function A
              S3 ──────────────┼──?────┼─► Function B
              SNS ─────────────┘       └─► Function C
```

**Lambda never reads your event to decide which function to run.** The destination is **part of the request**, and **you set it up**:

| Who sends the event | How the function is chosen |
|---|---|
| **S3** | You configured the bucket's **event notification**: "send these events to function B" |
| **SQS** | You created an **event source mapping**: "poll this queue, call function E" |
| **SNS** | You **subscribed** function C to the topic |
| **Your Spring Boot app** | You wrote the **function name** in the `invoke` call |

---

## Quick revision

- **Lambda** = FaaS: upload code, choose a **trigger**, pay **per use**; it scales to zero. "Serverless" = no machines to manage + auto-scaling + pay per use.
- Limits: **15 min** max per run, memory **128 MB – 10 GB** (CPU scales with memory), `/tmp` up to 10 GB.
- **Execution environment** = micro-VM + OS + runtime (JVM) + Lambda runtime + your code. It handles **one event at a time**.
- **Lifecycle:** **Init** (JVM, classes, static, constructor) → **Invoke** (`handleRequest` per event) → **Shutdown** (when idle).
- **Cold start** = a new environment (Init cost, `Init Duration` in REPORT). **Warm start** = reused (fields and statics survive, so don't keep request state there).
- **Concurrency** = busy environments. Default **1,000 per Region** (can be raised). Over the limit → **throttling**: sync → **429**; async → queued and retried up to **6 h**; SQS → messages wait in the queue.
- **Sync** (`RequestResponse`, the caller waits) vs **async** (`Event`, 202 accepted, retries + DLQ/destination).
- **Push** (S3, SNS) vs **pull** via **event source mapping** (SQS, Kinesis, DynamoDB Streams).
- **Reserved concurrency** = guarantee + cap per function (free). **Provisioned concurrency** = pre-warmed environments, no cold starts (paid).
- The **trigger configuration** (S3 notification, ESM, SNS subscription, function name) decides which function runs.

---

> ⬅️ Previous [13 · SNS](13-aws-sns.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [14 · Lambda Part 2 & 3 (Hands-on)](14b-aws-lambda-part-2-and-3.md)
