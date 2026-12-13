# 05 · Terraform – Part 1: Infrastructure as Code Basics

> ⬅️ Previous [04 · Networking Part 3 (Security Groups & NACL)](04c-aws-networking-part-3.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [05 · Terraform Part 2 (VPC with Terraform)](05b-terraform-part-2.md)

---

## Table of Contents

1. [The problem Terraform solves](#the-problem-terraform-solves)
2. [Infrastructure as Code (IaC)](#infrastructure-as-code-iac)
3. [Declarative vs Imperative](#declarative-vs-imperative)
4. [Terraform architecture](#terraform-architecture)
5. [Blocks – the building units of Terraform](#blocks)
   - [`terraform` block](#1-terraform-block)
   - [`provider` block](#2-provider-block)
   - [`resource` block](#3-resource-block)
   - [Finding resource names and arguments (Terraform Registry)](#how-do-i-know-the-resource-names-and-arguments)
   - [`variable` block](#4-variable-block)
   - [Common variable types](#common-variable-types)
   - [`output` block](#5-output-block)
6. [The Terraform state file](#the-terraform-state-file)
7. [Quick revision](#quick-revision)

---

## The problem Terraform solves

So far you've created AWS resources **manually**, by clicking through the AWS Console. That's fine for learning, but:

- It's **slow** and **error-prone**: one wrong click and prod differs from staging.
- It's **not repeatable**: can you recreate the exact same VPC in another Region tomorrow?
- There's **no history**: who changed the route table, and why?

**Terraform** (by HashiCorp) lets you **write instructions** for creating AWS resources, instead of clicking:

```
You write instructions (.tf) ──► Terraform reads them ──► Terraform calls AWS APIs ──► AWS creates resources
```

---

## Infrastructure as Code (IaC)

- Terraform uses files with the **`.tf`** extension. These are **plain text files** where you define your **desired infrastructure**.
- Because they're just text, you can store them in **Git** and keep version history: **what** changed, **when**, **who** changed it and **why** (via commit messages and PR reviews).
- The same code can create **identical environments** (dev, staging, prod) every time.

---

## Declarative vs Imperative

**Terraform is a declarative IaC tool.**

| Imperative ❌ (not Terraform) | Declarative ✅ (Terraform) |
|---|---|
| You give **step-by-step instructions**: what happens first, what happens second, when to wait, which API to call | You **just say what you want**: "I want a VPC and subnets inside that VPC." |
| You write and maintain the API call sequence yourself (see below) | No steps are written in `.tf` files. You describe only the **desired end state**. Terraform figures out the steps. |

```
Imperative                                  Declarative
──────────                                  ───────────
CreateVpc();                                resource "aws_vpc" "main" { ... }
  ↓ WaitUntilVpcCreated();                  resource "aws_subnet" "public" { ... }
CreateSubnet();                             resource "aws_internet_gateway" "igw" { ... }
  ↓ WaitUntilSubnetCreated();
AttachSubnetToVPC();                        → "This is what should exist."
CreateInternetGateway();                      Terraform works out the order.
AttachInternetGatewayToVPC();
```

---

## Terraform architecture

![Terraform architecture: config files → Terraform Core → provider plugins → SDK → cloud APIs → resources](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05a-terraform-part-1/diagram-006.png)

### 1. Configuration files (`.tf`)

This is where you write **declarative** instructions.

### 2. Terraform Core

Terraform Core does the following:

1. **Reads and parses** all `.tf` files in the folder.
2. **Validates syntax**, such as a missing bracket or duplicate blocks.
3. **Builds a dependency graph** to work out the **order** in which resources must be created. For example, a subnet needs the VPC's ID, so the VPC is created first.
4. **State Manager**: finds out which resources **already exist** (from the **`.tfstate`** file), so that each run doesn't create duplicates:
   1. Read `.tfstate` and find the resource ID.
   2. Ask the provider (e.g. AWS) to describe the resource with that ID.
   3. Compare the stored configuration (from the previous run) with what's actually in AWS.
   4. If they match, the resource already exists and nothing new is created.
5. **Plan Generator**: compares the current `.tf` files (the **desired state**) with the State Manager's information (the **current state**) and generates a **plan**:
   - which resources it will **create**
   - which resources it will **update**
   - which resources it will **delete**

### 3. Provider plugin interface and provider plugins

![Provider plugin interface with Azure, Google and AWS provider plugins](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05a-terraform-part-1/diagram-004.png)

- **Terraform Core knows nothing about AWS, Azure or Google.** It only talks to a **provider plugin interface**, roughly like this:

```java
interface ProviderPlugin {
    ResourceState create(ResourceConfig config);
    ResourceState read(String id);
    ResourceState update(ResourceConfig config);
    void delete(String id);
}
```

- **Provider plugins** (AWS, Azure, Google, Kubernetes, GitHub, …) provide the **actual implementation**:

```java
class AwsProviderPlugin implements ProviderPlugin {
    @Override
    public ResourceState create(ResourceConfig config) {
        // call AWS SDK
    }
    // ...
}
```

- A provider plugin's job:
  - **Validate arguments.** For example, is the mandatory `cidr_block` present for VPC creation?
  - Decide **which API to invoke** to create, read, update or delete each resource.
- **Cloud SDK** (embedded in the plugin): makes the **actual API calls**, building requests, parsing responses and handling **rate limiting** and retries.
- **Cloud API** → creates the **cloud resources**.

```
.tf files ─► Terraform Core ─► Provider Plugin Interface ─► AWS Provider Plugin ─► AWS SDK ─► AWS API ─► AWS Resources
                                                        └─► Azure Provider Plugin ─► Azure SDK ─► Azure API ─► Azure Resources
```

---

## Blocks

> **Everything in Terraform is written in blocks.** A block is a container that holds information.

```hcl
block_type "label1" "label2" {
  key = value
  key = value
}
```

The language is called **HCL (HashiCorp Configuration Language)**. There are several block types. This note covers the ones needed to automate the VPC you built manually in [Networking Part 2](04b-aws-networking-part-2.md):

![Target VPC infrastructure to automate](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05a-terraform-part-1/img-001.png)

### 1. `terraform` block

- **Configures Terraform itself.**
- It **doesn't create any resources**. It only sets Terraform settings.

```hcl
terraform {
  required_version = ">= 1.0"          # which version of Terraform Core you need

  required_providers {                  # which cloud provider plugin(s) to download
    aws = {                             # we want to use AWS
      source  = "hashicorp/aws"         # where to download the plugin from (Terraform Registry)
      version = "~> 5.0"                # which version of the AWS plugin (any 5.x)
    }
  }
}
```

![terraform block explained against the architecture](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05a-terraform-part-1/diagram-007.png)

- `required_version` → the **Terraform Core** version (the provider plugin interface is part of Core).
- `required_providers` → which **provider plugin** to download. The **AWS SDK is embedded inside the provider plugin**.

> 💡 **Version constraints:** `"~> 5.0"` means `>= 5.0` and `< 6.0`. `">= 1.0"` means any version from 1.0 upwards.

### 2. `provider` block

- Configures the provider. For AWS this mainly means the **Region** where resources will be created.
- It **doesn't create any AWS resources** either.

```hcl
provider "aws" {
  region = "us-east-1"
}
```

- `provider "aws"` → tells Terraform to use the **AWS provider plugin**.
- When connecting to AWS, use the given **Region**.

> 🔐 **Credentials** don't go in this block. The AWS provider picks them up from environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`), `~/.aws/credentials` / AWS CLI profiles, or an IAM role. See [Part 2 → Run it](05b-terraform-part-2.md#how-to-run-the-terraform-files).

### 3. `resource` block

The `resource` block says: **"I want this resource to exist."**

```hcl
resource "<resource_type>" "<custom_local_name>" {
  <argument_1> = <value>
  <argument_2> = <value>
}
```

Example:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "192.168.0.0/23"
}
```

- `aws_vpc` → the **resource type**, defined by the AWS provider
- `main` → **your own name** for it, used to reference it elsewhere: `aws_vpc.main.id`

> ⚠️ **Very important:** a resource block **doesn't say "CREATE this resource"**. It says **"this resource should exist."**
> Terraform first checks whether the resource already exists. If it does, nothing is created. If it doesn't, Terraform creates it.

**Deleting a resource:** just **remove its block**.

```hcl
# Previously                               # Now changed to
resource "aws_vpc" "main" { }              resource "aws_vpc" "main" { }
resource "aws_subnet" "public" { }
```

The **State Manager** compares the current `.tfstate` with the `.tf` files, sees that `aws_subnet.public` is no longer wanted, and the plan **deletes** it.

### How do I know the resource names and arguments?

You might wonder:

- **Resource name:** is it `aws_vpc` or something else? What's the name for a subnet or an internet gateway?
- **Arguments:** which arguments can I provide? Are they **optional or mandatory**? Do they take a **string or a number**?

**Answer: the Terraform Registry.** For example, <https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc>

The left-hand menu lists every resource type (`aws_subnet`, `aws_route_table`, `aws_security_group`, `aws_vpc`, …). Select one:

![Terraform Registry – list of AWS resources](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05a-terraform-part-1/img-002.png)

The resource page shows you:

1. **Argument reference**: the inputs you can give, for example:
   - `region` – *(Optional)* Region where this resource will be managed.
   - `cidr_block` – *(Optional)* The IPv4 CIDR block for the VPC.
   - …
2. **Attribute reference**: the **outputs** you can read from the resource after it's created, for example:
   - `arn` – the Amazon Resource Name (ARN) of the VPC
   - `id` – the ID of the VPC
   - …

### 4. `variable` block

**The problem:** the same value is repeated in many places.

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_subnet" "public" {
  region = "us-east-1"
}

resource "aws_subnet" "private" {
  region = "us-east-1"
}
```

To change the Region, you'd have to update **all three places**.

**The solution: define a variable once and reference it with `var.<name>`.**

```hcl
variable "aws_region" {
  description = "region where resources will be created"
  type        = string
  default     = "us-east-1"
}

provider "aws" {
  region = var.aws_region
}

resource "aws_subnet" "public" {
  region = var.aws_region
}

resource "aws_subnet" "private" {
  region = var.aws_region
}
```

Now any change to the Region happens in **one place**.

**Ways to set a variable's value** (later ones override earlier ones):

1. The `default` in the variable block
2. A `terraform.tfvars` file, e.g. `aws_region = "ap-south-1"`
3. Environment variables, e.g. `export TF_VAR_aws_region=ap-south-1`
4. The command line: `terraform apply -var="aws_region=ap-south-1"`

### Common variable types

| Type | Example | Notes |
|---|---|---|
| `string` | `"us-east-1"` | |
| `number` | `20` | |
| `bool` | `true` / `false` | |
| `list(type)` e.g. `list(string)` | `["a", "b"]` | Ordered, allows duplicates |
| `set(type)` e.g. `set(string)` | `["a", "b", "a"]` → `{"a", "b"}` | **Removes duplicates**; order isn't maintained |
| `map(type)` e.g. `map(string)` | `{ name1 = "value1", name2 = "value2" }` | Key → value pairs |
| `object({...})` | `{ name = "web", port = 80 }` | Fixed structure with named attributes of different types |

### 5. `output` block

An `output` block prints useful values after `terraform apply`, such as a VPC ID or a load balancer's DNS name. Other configurations can also read it.

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

---

## The Terraform state file

- After `terraform apply`, Terraform writes **`terraform.tfstate`**, a JSON file that maps each resource in your code to the **real resource ID** in AWS.
- This is how Terraform knows "`aws_vpc.main` = `vpc-0e288bbc…`" on the next run.
- ⚠️ The state can contain **sensitive values**. **Don't commit it to Git.**
- For teams, store the state remotely (e.g. an **S3 bucket**, with **state locking** so two people can't apply at the same time):

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state-bucket"
    key          = "vpc/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true    # S3-native locking (older setups use a DynamoDB table)
  }
}
```

Typical `.gitignore` for Terraform projects:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars        # if they contain secrets
crash.log
```

---

## Quick revision

- **Terraform** = IaC tool: write `.tf` files → Terraform calls cloud APIs → resources exist. Keep the files in Git.
- **Declarative**: describe the **end state**, not the steps.
- **Core**: parse → validate → dependency graph → state comparison → **plan** (create/update/delete).
- **Provider plugins** (AWS, Azure, …) implement CRUD through the cloud SDKs. Core is cloud-agnostic.
- **Blocks:** `terraform` (settings and provider versions), `provider` (Region and config), `resource` ("this should exist"), `variable` (reusable inputs, `var.x`), `output` (print values).
- **Terraform Registry** = the documentation for resource names, **arguments** (inputs) and **attributes** (outputs).
- Removing a resource block → Terraform **deletes** that resource on the next apply.
- **`terraform.tfstate`** maps code to real resource IDs. Keep it out of Git and use a remote backend for teams.

---

> ⬅️ Previous [04 · Networking Part 3 (Security Groups & NACL)](04c-aws-networking-part-3.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [05 · Terraform Part 2 (VPC with Terraform)](05b-terraform-part-2.md)
