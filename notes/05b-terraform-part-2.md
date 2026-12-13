# 05 · Terraform – Part 2: Building the VPC with Terraform

> ⬅️ Previous [05 · Terraform Part 1 (IaC Basics)](05a-terraform-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [06 · EC2](06-aws-ec2.md)

---

## Table of Contents

1. [What you'll build](#what-youll-build)
2. [Project file layout](#project-file-layout)
3. [Step 1 – Set up Terraform (`provider.tf`, `variable.tf`)](#step-1--setting-up-terraform)
4. [Step 2 – VPC (`vpc.tf`)](#step-2--vpc)
5. [Step 3 – Subnets (`subnet.tf`)](#step-3--subnets)
6. [Step 4 – Internet Gateway (`internet-gateway.tf`)](#step-4--internet-gateway)
7. [Step 5 – NAT Gateway (`nat-gateway.tf`)](#step-5--nat-gateway)
8. [Step 6 – Route tables (`route-tables.tf`)](#step-6--route-tables)
9. [How to run the Terraform files](#how-to-run-the-terraform-files)
10. [Quick revision](#quick-revision)

---

## What you'll build

The same infrastructure you built **manually** in [Networking Part 2](04b-aws-networking-part-2.md), this time written as code:

![Target architecture: VPC, public subnet with NAT GW, private subnet with EC2, IGW, route tables](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-001.png)

- VPC `192.168.0.0/23`
- Public subnet `192.168.0.0/25` in AZ-1a (with auto-assign public IP)
- Private subnet `192.168.0.128/25` in AZ-1b
- Internet Gateway attached to the VPC
- NAT Gateway (with an Elastic IP) in the public subnet
- Public route table (`0.0.0.0/0 → IGW`) and private route table (`0.0.0.0/0 → NAT`)

---

## Project file layout

Technically, you could put **all Terraform blocks in a single `.tf` file**. Terraform loads every `.tf` file in the folder and merges them.

For **better organisation and maintainability**, split the configuration across multiple files by purpose:

```
terraform-vpc/
├── provider.tf          # terraform + provider blocks
├── variable.tf          # all input variables
├── vpc.tf               # VPC
├── subnet.tf            # public + private subnets
├── internet-gateway.tf  # IGW
├── nat-gateway.tf       # Elastic IP + NAT Gateway
├── route-tables.tf      # route tables, routes, associations
└── outputs.tf           # (optional) useful outputs
```

---

## Step 1 – Setting up Terraform

**`provider.tf`**

```hcl
terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

**`variable.tf`** (the final version, with every variable used in this note)

```hcl
variable "aws_region" {
  type    = string
  default = "ap-south-1"
}

variable "project_name" {
  type    = string
  default = "conceptsbyshrayansh"
}

variable "vpc_cidr" {
  type    = string
  default = "192.168.0.0/23"
}

variable "public_subnet_cidr" {
  type    = string
  default = "192.168.0.0/25"
}

variable "private_subnet_cidr" {
  type    = string
  default = "192.168.0.128/25"
}

variable "az_1a" {
  type    = string
  default = "ap-south-1a"
}

variable "az_1b" {
  type    = string
  default = "ap-south-1b"
}
```

---

## Step 2 – VPC

**Manually**, you went to VPC → Create VPC → *VPC only* → name → CIDR `192.168.0.0/23`:

![Manual VPC creation recap](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-002.png)

**In Terraform – `vpc.tf`:**

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = "vpc-${var.project_name}-prod"
  }
}
```

- `"${...}"` is **string interpolation**, so the name becomes `vpc-conceptsbyshrayansh-prod`.
- `tags.Name` is what appears in the **Name** column of the AWS console.

---

## Step 3 – Subnets

**Manually**, you created the subnet in the VPC (name, AZ, CIDR), then enabled **auto-assign public IPv4** for the public one:

![Manual subnet creation recap](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-004.png)

![Manual: enable auto-assign public IPv4](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-005.png)

**In Terraform – `subnet.tf`:**

```hcl
# Public Subnet in AZ-1a
resource "aws_subnet" "public_1a" {
  vpc_id                  = aws_vpc.main.id          # reference to the VPC created above
  cidr_block              = var.public_subnet_cidr
  availability_zone       = var.az_1a
  map_public_ip_on_launch = true                     # = "Enable auto-assign public IPv4 address"

  tags = {
    Name = "${var.project_name}-public-subnet-1a"
  }
}

# Private Subnet in AZ-1b
resource "aws_subnet" "private_1b" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.private_subnet_cidr
  availability_zone       = var.az_1b
  map_public_ip_on_launch = false

  tags = {
    Name = "${var.project_name}-private-subnet-1b"
  }
}
```

> 💡 `aws_vpc.main.id` is a **reference** to the VPC's `id` **attribute**. Terraform sees this reference and automatically knows it must **create the VPC before the subnet**. That's the dependency graph at work.

---

## Step 4 – Internet Gateway

**Manually:** create the IGW, then **Attach to VPC**:

![Manual IGW creation and attach recap](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-006.png)

**In Terraform – `internet-gateway.tf`:**

```hcl
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id      # setting vpc_id = "attach to VPC"

  tags = {
    Name = "${var.project_name}-igw"
  }
}
```

---

## Step 5 – NAT Gateway

**Manually:** you named it, placed it in the **public subnet** and **allocated an Elastic IP**:

![Manual NAT Gateway settings recap](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-007.png)

**In Terraform – `nat-gateway.tf`:**

```hcl
# Elastic IP for the NAT Gateway
resource "aws_eip" "nat" {
  domain = "vpc"
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id                # attach the Elastic IP
  subnet_id     = aws_subnet.public_1a.id       # NAT must live in the PUBLIC subnet

  tags = {
    Name = "${var.project_name}-nat-gateway"
  }

  # The Internet Gateway must exist before the NAT Gateway is created
  depends_on = [aws_internet_gateway.main]
}
```

> 💡 **`depends_on`** is an **explicit dependency**. The NAT Gateway doesn't reference the IGW in any argument, so Terraform can't infer the order. `depends_on` tells it: "create the IGW first."

---

## Step 6 – Route tables

**Manually:**

- **Public route table:** (1) add the internet gateway route, (2) associate it with the public subnet.
- **Private route table:** (1) add the NAT gateway route, (2) associate it with the private subnet.

![Manual: public route table – add IGW route](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-009.png)

![Manual: public route table – subnet association](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-008.png)

![Manual: private route table – add NAT route](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-011.png)

![Manual: private route table – subnet association](https://raw.githubusercontent.com/notnotnithin/AWS-Notes/main/notes/images/05b-terraform-part-2/img-010.png)

**In Terraform, three resource types do this job:**

| Terraform resource | Represents |
|---|---|
| `aws_route_table` | The **route table** itself |
| `aws_route` | **One entry** (row) in a route table |
| `aws_route_table_association` | The link between a **subnet** and a **route table** |

**`route-tables.tf`:**

```hcl
# ─────────────── PUBLIC ROUTE TABLE ───────────────
# Routes internet traffic (0.0.0.0/0) to the Internet Gateway
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route" "public_internet_access" {
  route_table_id         = aws_route_table.public.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.main.id
}

resource "aws_route_table_association" "public_1a" {
  subnet_id      = aws_subnet.public_1a.id
  route_table_id = aws_route_table.public.id
}

# ─────────────── PRIVATE ROUTE TABLE ───────────────
# Routes internet traffic (0.0.0.0/0) to the NAT Gateway
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id
}

resource "aws_route" "private_internet_access" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.main.id
}

resource "aws_route_table_association" "private_1b" {
  subnet_id      = aws_subnet.private_1b.id
  route_table_id = aws_route_table.private.id
}

# ─────────────── DEFAULT (MAIN) ROUTE TABLE ───────────────
# Brings the VPC's automatically created main route table under Terraform management
resource "aws_default_route_table" "default" {
  default_route_table_id = aws_vpc.main.default_route_table_id
}
```

> The `local` route (`192.168.0.0/23 → local`) is added **automatically** by AWS to every route table, so you don't write it.

**`outputs.tf`** (optional, but handy):

```hcl
output "vpc_id"            { value = aws_vpc.main.id }
output "public_subnet_id"  { value = aws_subnet.public_1a.id }
output "private_subnet_id" { value = aws_subnet.private_1b.id }
output "nat_public_ip"     { value = aws_eip.nat.public_ip }
```

---

## How to run the Terraform files

### 1. Install Terraform (prerequisite)

**macOS:**

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
terraform -version
```

**Windows:** download it from <https://developer.hashicorp.com/terraform/install> (formerly terraform.io/downloads).

This installs the latest stable Terraform version.

### 2. Give Terraform AWS credentials

Set the access key and secret as **environment variables** (from the IAM user you created in [03 · IAM](03-aws-iam.md)):

```bash
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=xXmO...
```

> Alternatively, run `aws configure` (AWS CLI) and Terraform will use that profile. Never write keys inside `.tf` files.

### 3. Initialise

```bash
terraform init
```

This:

- validates the Terraform version (`required_version`)
- **downloads the AWS provider plugin** into `.terraform/`
- sets up the backend (where state is stored)

### 4. Review the plan (optional, but always recommended)

```bash
terraform plan
```

It shows what will be **created (+)**, **changed (~)** and **destroyed (-)**, without touching anything.

### 5. Apply

```bash
terraform apply      # shows the plan again and asks for "yes"
```

### 6. Destroy everything when you're done

```bash
terraform destroy
```

> 💰 This is the easiest way to avoid paying for the NAT Gateway and Elastic IP after practice: a single command removes everything.

### Other handy commands

| Command | Use |
|---|---|
| `terraform fmt` | Auto-format `.tf` files |
| `terraform validate` | Check syntax and internal consistency |
| `terraform state list` | List the resources Terraform is tracking |
| `terraform output` | Print output values |
| `terraform apply -auto-approve` | Apply without the prompt (CI/CD only) |

---

## Quick revision

- Split code into files by purpose: `provider.tf`, `variable.tf`, `vpc.tf`, `subnet.tf`, `internet-gateway.tf`, `nat-gateway.tf`, `route-tables.tf`.
- Console action → Terraform:
  - Create VPC → `aws_vpc`
  - Create subnet + auto-assign public IP → `aws_subnet` with `map_public_ip_on_launch = true`
  - Create + attach IGW → `aws_internet_gateway` with `vpc_id`
  - Allocate Elastic IP → `aws_eip`; create NAT → `aws_nat_gateway` (`allocation_id`, `subnet_id` = public)
  - Route table → `aws_route_table`; route entry → `aws_route`; subnet link → `aws_route_table_association`
- **References** (`aws_vpc.main.id`) create **implicit dependencies**; **`depends_on`** creates **explicit** ones.
- Workflow: **`init` → `plan` → `apply` → `destroy`**.

---

> ⬅️ Previous [05 · Terraform Part 1 (IaC Basics)](05a-terraform-part-1.md) &nbsp;|&nbsp; 🏠 [Index](../README.md) &nbsp;|&nbsp; Next ➡️ [06 · EC2](06-aws-ec2.md)
