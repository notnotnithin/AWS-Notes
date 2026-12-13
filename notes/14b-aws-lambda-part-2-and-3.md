# 14 · AWS Lambda – Part 2 & 3: Writing, Deploying & Triggering Lambda (Java)

> ⬅️ Previous [14 · Lambda Part 1 (Concepts)](14a-aws-lambda-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md)

---

## Table of Contents

1. [Step 1: write the Lambda function (the handler)](#step-1--write-the-lambda-function)
   - [RequestHandler and (de)serialization](#the-requesthandler-interface)
   - [Input type option 1: Map](#option-1--mapstring-object-any-json)
   - [The Context object](#the-context-object)
   - [Input type option 2: your own POJO](#option-2--your-own-pojo)
   - [Input type option 3: AWS event classes](#option-3--existing-aws-event-classes)
2. [Step 2: package (fat JAR) and deploy](#step-2--package-and-deploy)
   - [Execution role](#create-the-function-and-execution-role)
   - [Upload JAR, set handler, memory and timeout](#upload-the-jar-and-set-the-handler)
   - [Test in the console and read CloudWatch logs (cold vs warm)](#test-from-the-console)
3. [Versions and aliases](#versions-and-aliases)
4. [Permissions: both directions](#permissions--two-directions)
5. [Invoking Lambda from Spring Boot (sync and async)](#spring-boot-client--synchronous-and-asynchronous-invocation)
6. [S3 trigger (asynchronous push)](#s3-trigger--asynchronous-push)
   - [Async retries and on-failure destination / DLQ](#asynchronous-retries-and-failure-handling)
7. [SQS trigger (polling / event source mapping)](#sqs-trigger--polling-via-event-source-mapping)
8. [Quick revision](#quick-revision)

---

> **Prerequisite:** [14 · Lambda Part 1](14a-aws-lambda-part-1.md) (execution environment, cold/warm start, concurrency, sync/async, push/pull).

---

## Step 1 – Write the Lambda function

- You write **one class with one method**.
- **There's no `main` method.**

So when an event arrives, how does the Lambda service know **which method to invoke**?

### The RequestHandler interface

```java
public interface RequestHandler<I, O> {
    O handleRequest(I input, Context context);
}
```

- This handler is the **entry point**, and you **implement this interface**.
- **`handleRequest(..)`** is invoked **for every event** that arrives.

```
Event JSON ──deserialize──► Java object of type I ──► handleRequest(..) ──► Java object of type O ──serialize──► Result JSON
```

**Lambda does the (de)serialization for you.** The type **`I`** decides what your input looks like. There are three common choices:

| `I` type | When |
|---|---|
| **`Map<String, Object>`** | Any JSON (shape unknown or flexible) |
| **Your POJO** | You know the object type |
| **An existing AWS event class** | When AWS services (S3, SNS, SQS, API Gateway, …) call your function |

### Option 1 – `Map<String, Object>` (any JSON)

**`pom.xml`**: brings the `RequestHandler` interface the Lambda service invokes:

```xml
<dependency>
    <groupId>com.amazonaws</groupId>
    <artifactId>aws-lambda-java-core</artifactId>
    <version>1.2.3</version>
</dependency>
```

```java
public class MapHandler implements RequestHandler<Map<String, Object>, String> {

    @Override
    public String handleRequest(Map<String, Object> event, Context context) {
        String name = (String) event.get("name");   // you must cast every value yourself
        return "Hello, " + name;
    }
}
```

Input `{ "name": "Shrayansh" }` → output `"Hello, Shrayansh"`.

### The Context object

`Context` holds information about the **current running invocation**:

| Method | Gives you |
|---|---|
| `context.getRemainingTimeInMillis()` | **How much time is left** before the timeout |
| `context.getFunctionName()` / `getFunctionVersion()` | Function name and version |
| `context.getLogger().log("text")` | Writes a log line. **Lambda puts these logs in CloudWatch Logs.** |
| `context.getAwsRequestId()` | **Unique ID** for this invocation |
| `context.getMemoryLimitInMB()`, `getLogGroupName()`, … | Other runtime information |

### Option 2 – your own POJO

```java
public class OrderRequest {
    private String orderId;
    // getters and setters
}

public class OrderResult {
    private String orderId;
    private String status;

    public OrderResult() { }
    public OrderResult(String orderId, String status) {
        this.orderId = orderId;
        this.status = status;
    }
    // getters and setters
}

public class PojoHandler implements RequestHandler<OrderRequest, OrderResult> {

    @Override
    public OrderResult handleRequest(OrderRequest order, Context context) {
        context.getLogger().log("Order " + order.getOrderId());
        return new OrderResult(order.getOrderId(), "ACCEPTED");
    }
}
```

- Input JSON: `{ "orderId": "1001" }`
- Result JSON: `{ "orderId": "1001", "status": "ACCEPTED" }`

> 📝 **Field name = JSON key.** **Extra JSON keys are ignored**, and a **missing key** stays `null` (or `0` for primitives). POJOs need a **no-args constructor** and getters/setters.

### Option 3 – existing AWS event classes

- Use these when an **AWS service** (S3, SQS, SNS, …) calls your function.
- AWS sends a **fixed JSON shape**, and the **`aws-lambda-java-events`** library already has a Java class for it, so you don't write POJOs yourself.

| The caller | The class |
|---|---|
| S3 | `S3Event` |
| SQS | `SQSEvent` |
| SNS | `SNSEvent` |
| HTTP request (API Gateway HTTP API / function URL) | `APIGatewayV2HTTPEvent` |
| (also) API Gateway REST, DynamoDB Streams, Kinesis, EventBridge… | `APIGatewayProxyRequestEvent`, `DynamodbEvent`, `KinesisEvent`, `ScheduledEvent` … |

```xml
<dependency>
    <groupId>com.amazonaws</groupId>
    <artifactId>aws-lambda-java-core</artifactId>
    <version>1.2.3</version>
</dependency>
<dependency>
    <groupId>com.amazonaws</groupId>
    <artifactId>aws-lambda-java-events</artifactId>
    <version>3.11.4</version>
</dependency>
```

```java
public class S3EventHandler implements RequestHandler<S3Event, String> {

    @Override
    public String handleRequest(S3Event event, Context context) {
        // process the event, e.g.:
        event.getRecords().forEach(r ->
            context.getLogger().log("New object: " + r.getS3().getBucket().getName()
                                    + "/" + r.getS3().getObject().getKey()));
        return "done";   // S3 ignores the result (asynchronous invocation)
    }
}
```

---

## Step 2 – Package and deploy

### Build a "fat" JAR with the Maven Shade plugin

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.5.1</version>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

- **`maven-shade-plugin`** builds **one "fat" JAR** with **your code and all libraries inside**. **Lambda needs a single file.**
- Without Shade, the generated JAR might contain **only your application classes**, but Lambda needs your code **and its runtime dependencies** available at execution time.

```bash
mvn clean package
```

![target/ folder: original-xxx.jar (only your classes) and xxx.jar (shaded: classes + dependencies)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-002.png)

- `original-lambda-function-0.0.1-SNAPSHOT.jar` → what Maven originally created (**only your classes**)
- `lambda-function-0.0.1-SNAPSHOT.jar` → what Shade generated (**your classes + `aws-lambda-java-core` + `aws-lambda-java-events`**). **Deploy this one.**

### Create the function and execution role

**Lambda → Functions → Create function**

![Lambda – Create function](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-003.png)

- **Author from scratch** → function name (e.g. `conceptsbyshrayansh-pojo`)
- **Runtime:** **Java 21**
- **Architecture:** x86_64 (or arm64/Graviton, which is cheaper)

Under **Additional settings** you'll find options like **custom execution role**, ARM64 architecture, function URL and VPC:

![Additional settings – custom execution role, architecture, function URL, VPC](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-004.png)

**Execution role:** by default AWS **automatically creates a role** with basic execution permissions, but you can create your own:

![Execution role – create a new role with basic Lambda permissions](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-005.png)

A role has two parts:

1. **Trust entity:** **who** can assume the role, here the **Lambda service** (`lambda.amazonaws.com`).
2. **Permissions:** what's allowed once the role is assumed. Here it's **minimal**: only **CloudWatch Logs** access to write logs (`AWSLambdaBasicExecutionRole`).

Double-check the role was created: **IAM → Roles**:

![IAM Roles – the new role](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-006.png)

![Role trust relationship – lambda.amazonaws.com](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-007.png)

![Role permissions](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-008.png)

![AWSLambdaBasicExecutionRole – CloudWatch Logs write](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-009.png)

### Upload the JAR and set the handler

Open the function you created:

![Functions list](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-010.png)

**Code → Upload from → .zip or .jar file** → select the **shaded** JAR:

![Code source – Update from .zip or .jar file](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-011.png)

![Upload the jar](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-012.png)

**Runtime settings → Edit → Handler.** Give the **handler path**, because one JAR can contain **multiple handlers**. The format is `package.ClassName::methodName`, e.g. `com.concepts.lambda.PojoHandler::handleRequest`.

![Runtime settings – handler example.Hello::handleRequest (default)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-013.png)

![Edit runtime settings – handler com.concepts.lambda.PojoHandler::handleRequest](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-014.png)

**Update memory and timeout:** **Configuration → General configuration → Edit** (e.g. 512 MB, 15 s). Defaults are 128 MB and 3 s, which is usually too low for Java.

![General configuration – memory 512 MB, timeout 15 s](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-015.png)

### Test from the console

**Test** tab → create a test event `{"orderId": "1001"}` → invocation type **Synchronous** → **Test**:

![Test event JSON {"orderId":"1001"}](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-016.png)

Check the response: `{"orderId":"1001","status":"ACCEPTED"}`, plus a summary (duration, billed duration, memory used, **init duration**):

![Execution succeeded – response and summary with Init duration](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-017.png)

**CloudWatch logs:** **Monitor → View CloudWatch logs** → log group `/aws/lambda/<function>` → log stream:

![Monitor tab – View CloudWatch logs](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-018.png)

![Log group and log streams](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-019.png)

![Log events: INIT_START, START, Order 1001, END, REPORT with Init Duration](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-020.png)

- `INIT_START` → a **cold start** happened (a new environment was initialised)
- `Order 1001` → what your code printed
- `REPORT … Init Duration: 402 ms` → the cold-start cost

Now wait a while, then send **two events back to back**: `{"orderId":"1002"}` and `{"orderId":"1003"}`:

![Logs: first event has INIT_START (cold), second reuses environment (warm, no Init Duration)](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-021.png)

- `1002` → **cold start** (`INIT_START`, `Init Duration` present)
- `1003` → **warm start**: the same environment was reused, with **no `INIT_START`** and **much lower duration** (1.56 ms vs 65 ms)

You may also have noticed **`Version: $LATEST`** in the logs. More on that next.

---

## Versions and aliases

| Term | What it is |
|---|---|
| **`$LATEST`** | The **default**: the **current working copy**. Every upload **overwrites** it (**mutable**). |
| **Version** (1, 2, 3…) | A **frozen snapshot** of the code and settings, created when you **publish**. It **never changes** (**immutable**). |
| **Alias** (`prod`, `uat`, `dev`) | A **name that points to one version** (it can be repointed, or split traffic between two versions) |

```
$LATEST (mutable) ──publish──► Version 1 (frozen) ◄── Alias: UAT
                  ──publish──► Version 2 (frozen) ◄── Alias: prod
```

**Create a version:** **Versions → Publish new version** → optional description → **Publish**:

![Versions tab – Publish new version](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-022.png)

![Publish new version from $LATEST](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-023.png)

![Version 1 created](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-024.png)

**Create an alias:** **Aliases → Create alias** → name `prod` → **select the version** it points to (1):

![Aliases tab – Create alias](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-025.png)

![Create alias prod → version 1](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-026.png)

**Invoking a specific variant:**

| You invoke | Runs |
|---|---|
| `conceptsbyshrayansh-pojo` | `$LATEST` |
| `conceptsbyshrayansh-pojo:1` | Version 1 |
| `conceptsbyshrayansh-pojo:prod` | Whatever version the `prod` alias points to |

> 💡 Point clients and triggers at an **alias** (`:prod`). To release, publish a new version and **move the alias**; to roll back, move it back. Aliases also support **weighted routing** (e.g. 90% v2 / 10% v3) for canary releases.

---

## Permissions – two directions

```
   WHO can invoke the Lambda function?          WHAT can the Lambda function do / invoke?
   (inbound)                                    (outbound)
          │                                              │
          ▼                                              ▼
 ┌────────────────────────────────┐             EXECUTION ROLE
 │ An identity, e.g. IAM user /    │             (created with the function; add
 │ role (Spring Boot): add an      │              permissions such as s3:GetObject,
 │ identity-based policy allowing  │              sqs:ReceiveMessage, dynamodb:PutItem)
 │ lambda:InvokeFunction           │
 ├────────────────────────────────┤
 │ An AWS service (S3, SNS): not   │
 │ an identity, so a RESOURCE-BASED│
 │ policy on the function allows it│
 │ (added automatically when you   │
 │ create a trigger)               │
 └────────────────────────────────┘
```

**Identity-based policy** (on the IAM user/role that calls the function):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "LAMBDA_FUNCTION_ARN"
    }
  ]
}
```

**Resource-based policy** (stored on the Lambda function, allowing an AWS service to invoke it):

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "s3.amazonaws.com" },
  "Action": "lambda:InvokeFunction",
  "Resource": "LAMBDA_FUNCTION_ARN",
  "Condition": {
    "ArnLike": { "AWS:SourceArn": "S3_BUCKET_ARN" }
  }
}
```

---

## Spring Boot client – synchronous and asynchronous invocation

### Step 1 – Permission

Your Spring Boot app uses the IAM user's access keys, so the **user must be allowed to invoke the function**:
**IAM → Users → (user) → Add permissions → Create inline policy → JSON**, e.g. `LambdaInvokeAccess`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:ap-southeast-2:123456789012:function:conceptsbyshrayansh-pojo*"
    }
  ]
}
```

The trailing `*` also covers qualified ARNs like `…:pojo:prod` and `…:pojo:1`.

![IAM user with LambdaInvokeAccess inline policy](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-027.png)

### Step 2 – Dependency

```xml
<dependency>
    <groupId>software.amazon.awssdk</groupId>
    <artifactId>lambda</artifactId>   <!-- brings LambdaClient: the class that calls Lambda -->
    <version>2.28.11</version>
</dependency>
```

### Step 3 – `application.properties`

```properties
server.port=8081
aws.region=ap-southeast-2
aws.access-key-id=${ACCESS_KEY}
aws.secret-access-key=${SECRET_KEY}
# Function name + alias
lambda.function=conceptsbyshrayansh-pojo:prod
```

### Step 4 – `LambdaClient` bean (create one, share it)

```java
@Configuration
public class LambdaConfig {

    @Value("${aws.region}")            private String region;
    @Value("${aws.access-key-id}")     private String accessKey;
    @Value("${aws.secret-access-key}") private String secretKey;

    @Bean
    public LambdaClient lambdaClient() {
        AwsBasicCredentials credentials = AwsBasicCredentials.create(accessKey, secretKey);
        return LambdaClient.builder()
                .region(Region.of(region))
                .credentialsProvider(StaticCredentialsProvider.create(credentials))
                .build();
    }
}
```

### Step 5 – Controller and service

**Controller** (receives the order request from the client):

```java
@RestController
@RequestMapping("/lambda")
public class LambdaController {

    @Autowired
    private LambdaInvokerService invokerService;

    @Value("${lambda.function}")
    private String pojoFunction;

    // Sync call
    @PostMapping("/orders")
    public OrderResult placeOrder(@RequestBody OrderRequest order) throws Exception {
        return invokerService.invokeSync(pojoFunction, order);
    }

    // Async call
    @PostMapping("/orders/async")
    public ResponseEntity<String> placeOrderAsync(@RequestBody OrderRequest order) throws Exception {
        int status = invokerService.invokeAsync(pojoFunction, order);
        return ResponseEntity.accepted()
                .body("Order " + order.getOrderId() + " queued, status " + status);
    }
}
```

**Service** (the logic to invoke Lambda):

```java
@Service
public class LambdaInvokerService {

    @Autowired private LambdaClient lambdaClient;
    @Autowired private ObjectMapper objectMapper;

    public OrderResult invokeSync(String functionName, OrderRequest payload) throws Exception {
        InvokeRequest request = InvokeRequest.builder()
                .functionName(functionName)
                .invocationType(InvocationType.REQUEST_RESPONSE)   // sync (the default)
                .payload(SdkBytes.fromUtf8String(objectMapper.writeValueAsString(payload)))  // object → JSON
                .build();

        InvokeResponse response = lambdaClient.invoke(request);        // call and WAIT
        String body = response.payload().asUtf8String();               // response JSON
        // Note: if the function threw, response.functionError() is non-null and body holds the error JSON
        return objectMapper.readValue(body, OrderResult.class);       // JSON → object
    }

    public int invokeAsync(String functionName, OrderRequest payload) throws Exception {
        InvokeRequest request = InvokeRequest.builder()
                .functionName(functionName)
                .invocationType(InvocationType.EVENT)              // async
                .payload(SdkBytes.fromUtf8String(objectMapper.writeValueAsString(payload)))
                .build();

        InvokeResponse response = lambdaClient.invoke(request);
        return response.statusCode();   // 202 = accepted for async processing (NOT "succeeded")
    }
}
```

**Try it:**

- `POST /lambda/orders` with `{"orderId":"1001"}` → waits and returns `{"orderId":"1001","status":"ACCEPTED"}`.
- `POST /lambda/orders/async` → returns immediately: `Order 1001 queued, status 202`.

---

## S3 trigger – asynchronous push

### Step 1 – Create a function for S3

Create a new Lambda function (e.g. `conceptsbyshrayansh-s3`), upload the JAR and set the handler to the **`S3EventHandler`** (`com.concepts.lambda.S3EventHandler::handleRequest`):

![Create function conceptsbyshrayansh-s3](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-028.png)

![Runtime settings – S3EventHandler::handleRequest](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-029.png)

### Step 2 – Create the trigger

**Lambda function → Configuration → Triggers → Add trigger**:

![Configuration – Triggers – Add trigger](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-030.png)

- **Source:** S3
- **Bucket:** your bucket (must be in the **same Region** as the function)
- **Event types:** *All object create events*
- **Prefix:** `uploads/`, so only objects created in this folder start the function
- **Recursive invocation:** acknowledge the warning. If your function **writes back** to the same bucket/prefix, it would trigger itself in an **infinite loop**, so write outputs to a different bucket or prefix.

![Add trigger – S3 bucket, all object create events, prefix uploads/, recursive invocation acknowledgement](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-031.png)

That's it. Two things were configured automatically:

**At the Lambda function → Configuration → Permissions:** a **resource-based policy** letting **S3 invoke** this function (only from your bucket and account):

![Resource-based policy: s3.amazonaws.com may lambda:InvokeFunction, conditions SourceAccount and SourceArn](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-032.png)

**At the S3 bucket → Properties → Event notifications:** S3 now **knows where to push** the event:

![S3 bucket event notification → Lambda function, prefix uploads/](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-033.png)

**Test:** upload any object into the bucket's `uploads/` folder:

![Upload object into uploads/](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-034.png)

The Lambda logs show the function ran:

![Logs: INIT_START, START, inside S3EventHandler, END, REPORT](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-035.png)

### Asynchronous retries and failure handling

**Asynchronous means Lambda retries by itself.** If `handleRequest` **throws**, Lambda **retries (2 more times by default)**, then **drops the event**, unless you configure an **on-failure destination** (SQS, SNS, Lambda, EventBridge) or a **DLQ**.

**Lambda function → Configuration → Asynchronous invocation**:

![Asynchronous invocation – default values: max age 6h, retry attempts 2, no DLQ](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-036.png)

| Setting | Default | Meaning |
|---|---|---|
| Maximum age of event | **6 h** | How long an event may wait in Lambda's internal async queue (60 s – 6 h) |
| Retry attempts | **2** | Extra attempts after a failure (0–2) |
| Dead-letter queue | None | An SQS/SNS target for events that ultimately failed |

Click **Edit** and configure the **DLQ** (creating an SQS queue is covered in [12 · SQS](12-aws-sqs.md#aws-console-setup)). Remember to give the **execution role** permission to send to that queue.

![Edit asynchronous invocation – choose DLQ](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-037.png)

---

## SQS trigger – polling via event source mapping

Set up the trigger the same way as for S3, but internally the **Lambda poller (event source mapping)** reads the queue and calls your function with a **batch of messages**.

**1. Add the trigger:** **Lambda → your function → Add trigger → SQS → select the queue → Add.**
Options: **batch size** (e.g. 10), **batch window**, **Report batch item failures** ✅, maximum concurrency.

![Add trigger – SQS queue, batch size](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-038.png)

**2. Handle the batch.** Lambda receives messages **in batches**, so **always iterate** in your handler. Return **partial failures** so only failed messages are retried:

```java
import com.amazonaws.services.lambda.runtime.Context;
import com.amazonaws.services.lambda.runtime.RequestHandler;
import com.amazonaws.services.lambda.runtime.events.SQSEvent;
import com.amazonaws.services.lambda.runtime.events.SQSBatchResponse;
import java.util.ArrayList;
import java.util.List;

public class SqsHandler implements RequestHandler<SQSEvent, SQSBatchResponse> {

    @Override
    public SQSBatchResponse handleRequest(SQSEvent event, Context context) {
        List<SQSBatchResponse.BatchItemFailure> failures = new ArrayList<>();

        for (SQSEvent.SQSMessage message : event.getRecords()) {
            try {
                context.getLogger().log("Processing: " + message.getBody());
                // process the message
            } catch (Exception e) {
                context.getLogger().log("Failed message: " + message.getMessageId());
                failures.add(new SQSBatchResponse.BatchItemFailure(message.getMessageId()));
            }
        }
        // Only the failed message IDs go back to the queue; successful ones are deleted
        return new SQSBatchResponse(failures);
    }
}
```

> ⚠️ Returning `SQSBatchResponse` only works if **"Report batch item failures"** is **enabled** on the trigger. Otherwise any exception makes the **whole batch** reappear and be retried.
> 💡 Set the queue's **visibility timeout ≥ 6 × the function timeout** (AWS recommendation), and attach a **DLQ** to the queue for poison messages.

**3. Permissions.** The Lambda function (via its **execution role**) must be able to **receive** and **delete** messages:

- `sqs:ReceiveMessage`
- `sqs:DeleteMessage`
- `sqs:GetQueueAttributes`

(The AWS managed policy **`AWSLambdaSQSQueueExecutionRole`** contains exactly these, plus CloudWatch Logs.)

![Execution role with SQS permissions](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/14b-aws-lambda-part-2-and-3/img-039.png)

> For SQS, it's the **execution role** (outbound: "what the Lambda can do") that needs permissions, because **Lambda pulls** from the queue. For S3/SNS (push), the **resource-based policy** (inbound: "who can invoke") is what matters.

---

## Quick revision

- Implement **`RequestHandler<I, O>`**; `handleRequest(I, Context)` runs per event. There's no `main`. Lambda (de)serializes JSON ↔ `I`/`O`.
- Input choices: **`Map<String,Object>`** (any JSON), **your POJO** (field = key, extras ignored), **AWS event classes** (`S3Event`, `SQSEvent`, `SNSEvent`, `APIGatewayV2HTTPEvent`) from `aws-lambda-java-events`.
- **`Context`**: remaining time, function name/version, logger (→ CloudWatch), request ID.
- Package a **fat JAR** with **maven-shade-plugin** and upload the shaded JAR (not `original-…`).
- Handler string: `package.Class::handleRequest`. Raise **memory and timeout** for Java.
- Logs: `INIT_START` / `Init Duration` = **cold start**; missing = **warm**.
- **`$LATEST`** (mutable) → **publish** → **Version N** (immutable) ← **Alias** (`prod`). Invoke `fn`, `fn:1` or `fn:prod`.
- **Permissions:** inbound = identity policy (`lambda:InvokeFunction`) for users/apps, or a **resource-based policy** for services (auto-added by triggers); outbound = the **execution role**.
- Spring Boot `LambdaClient.invoke(...)`: **`REQUEST_RESPONSE`** (sync, waits for the result) vs **`EVENT`** (async, **202 Accepted ≠ success**).
- **S3 trigger** (push, async): event notification + resource policy. Beware **recursive loops**. Async = **2 retries**, then an **on-failure destination/DLQ** (max event age up to 6 h).
- **SQS trigger** (pull, ESM): **batches**, iterate, return **`SQSBatchResponse`** with **Report batch item failures** enabled. The execution role needs `ReceiveMessage`, `DeleteMessage` and `GetQueueAttributes`.

---

> ⬅️ Previous [14 · Lambda Part 1 (Concepts)](14a-aws-lambda-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md)
