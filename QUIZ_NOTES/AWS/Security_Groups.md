---
title: "AWS Security groups"
description: "AWS Security Groups, Firewalls"
categories: [Network, Security]
tags: [firewalls, groups, least privilege]
---

# AWS Security Groups

**Security Groups** in AWS are **stateful, virtual firewalls** that control inbound and outbound traffic for EC2 instances (and other AWS resources). Since this page is the Security Groups management interface in the EC2 Console, here’s what they are and why they matter:

---

### **What Are Security Groups?**

Security Groups act as a **first line of defense** for your EC2 instances. They operate at the **instance level**, not the subnet level, and are attached to individual EC2 instances (or ENIs — Elastic Network Interfaces).

---

### **Key Characteristics**

1. **Stateful:** If you allow inbound traffic, the corresponding outbound response is automatically allowed — and vice versa. You don’t need to explicitly allow return traffic.

2. **Default deny:** By default, **all inbound traffic is blocked** and **all outbound traffic is allowed**. You must explicitly create rules to permit inbound access.

3. **Allow rules only:** Unlike traditional firewalls, Security Groups **only support allow rules** — you cannot create explicit deny rules. If traffic doesn’t match an allow rule, it is blocked.

4. **Elastic:** Rules can be added, modified, or removed at any time without stopping or restarting your instances.

5. **Can be associated with multiple instances:** A single Security Group can be attached to many EC2 instances, making it easy to apply consistent security policies across your infrastructure.

---

### **What Rules Do Security Groups Contain?**

Each rule specifies:

- **Type:** Common protocols (SSH, HTTP, HTTPS, RDP, MySQL, etc.)
- **Protocol:** TCP, UDP, ICMP, or All traffic
- **Port range:** The port or port range (e.g., 22 for SSH, 443 for HTTPS)
- **Source/Destination:** Where traffic comes from or goes to — specified by:
  - IP address (e.g., `192.168.1.0/24`)
  - CIDR block (e.g., `10.0.0.0/16`)
  - Another Security Group (enabling instance-to-instance communication)

---

### **Typical Use Cases**

| Scenario | Security Group Rules |
|---|---|
| **Web server** | Allow inbound HTTP (80) and HTTPS (443) from `0.0.0.0/0` |
| **SSH access** | Allow inbound SSH (22) from your specific IP only |
| **Database** | Allow inbound MySQL (3306) or PostgreSQL (5432) only from application Security Groups |
| **RDP access** | Allow inbound RDP (3389) from a restricted IP range |

---

### **Security Groups vs. Network ACLs**

It’s important to distinguish Security Groups from **Network ACLs (NACLs)**:

| Feature | Security Groups | Network ACLs |
|---|---|---|
| **Level** | Instance level | Subnet level |
| **Stateful** | Yes | No (stateless) |
| **Rules** | Allow only | Allow and deny |
| **Evaluation** | Evaluated by the instance | Evaluated by the subnet gateway |

A robust AWS security architecture typically uses **both**: Security Groups for instance-level control and NACLs for an additional subnet-level defense layer.

---

### **Best Practices**

- **Principle of least privilege:** Only open the ports and protocols you actually need.
- **Restrict sources:** Avoid `0.0.0.0/0` for sensitive services (SSH, databases). Use specific IPs or CIDR blocks.
- **Use Security Group references:** Allow traffic between instances by referencing other Security Groups instead of IP addresses — this is more resilient to IP changes.
- **Regular audits:** Periodically review Security Group rules to remove unnecessary access.
- **Tagging:** Tag Security Groups for easy identification and management.

---

### **On This Page**

Since this is the **Security Groups management page** in the AWS EC2 Console, you can:

- **View** all existing Security Groups in your N. Virginia region
- **Create** new Security Groups for different workloads
- **Edit** inbound and outbound rules
- **Attach or detach** Security Groups from EC2 instances
- **Delete** Security Groups that are no longer needed

This is a **critical administrative interface** for maintaining the security posture of your AWS infrastructure, especially for an organization like DejaVuAI, INC managing EC2 workloads.

--- 

> How do I configure security groups in AWS, and can I do it with a configuration file stored in a GIT repo I can update and push up through CI/CD?

Yes, absolutely. Configuring Security Groups via a Git repo and CI/CD is not just possible — it’s considered **best practice** in modern AWS infrastructure. This approach is called **Infrastructure as Code (IaC)**.

Here’s how it works:

---

## **The Core Concept**

Instead of manually clicking through the AWS Console to create and modify Security Groups, you define them in **configuration files** stored in Git. A CI/CD pipeline reads those files and applies the changes to your AWS account automatically.

This gives you:
- **Version control:** Every change is tracked, reviewed, and reversible
- **Consistency:** No manual drift or forgotten rules
- **Audit trail:** Clear history of who changed what and when
- **Collaboration:** Code reviews before changes go live

---

## **Popular Tools for This**

| Tool | Language | Description |
|---|---|---|
| **Terraform** (HashiCorp) | HCL | Most popular; widely used, large community |
| **AWS CloudFormation** | JSON/YAML | Native AWS solution |
| **AWS CDK** | TypeScript, Python, etc. | Define infrastructure using real programming languages |
| **Pulumi** | TypeScript, Python, Go, etc. | Similar to CDK but multi-cloud |

---

## **Example: Terraform Configuration**

Here’s what a Security Group defined in Terraform looks like:

```hcl
# main.tf

provider "aws" {
  region = "us-east-1"
}

resource "aws_security_group" "web_server" {
  name        = "web-server-sg"
  description = "Security group for web servers"
  vpc_id      = aws_vpc.main.id

  # Inbound rules
  ingress {
    description = "HTTPS from anywhere"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from my IP only"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["203.0.113.0/24"]
  }

  # Outbound rules (all outbound allowed by default, but you can restrict)
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "web-server-sg"
    Environment = "production"
    Team        = "DejaVuAI"
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "main-vpc"
  }
}
```

---

## **CI/CD Pipeline Setup**

Here’s a typical GitHub Actions workflow that applies Terraform changes:

```yaml
# .github/workflows/terraform.yml

name: Terraform Apply

on:
  push:
    branches: [main]
    paths:
      - "infrastructure/**"

jobs:
  terraform:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: "1.8.0"

      - name: Terraform Init
        run: terraform init
        working-directory: ./infrastructure

      - name: Terraform Plan
        run: terraform plan -out=tfplan
        working-directory: ./infrastructure
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
        working-directory: ./infrastructure
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

---

## **How the Workflow Works**

```
Developer pushes config to Git
        │
        ▼
CI/CD pipeline triggered
        │
        ▼
Terraform reads config files
        │
        ▼
terraform plan → shows what will change
        │
        ▼
Review (optional approval step)
        │
        ▼
terraform apply → changes applied to AWS
        │
        ▼
Security Groups updated automatically
```

---

## **Key Benefits of This Approach**

1. **Centralized configuration:** All Security Groups are defined in one place in Git
2. **Peer review:** Pull requests force code review before changes are applied
3. **Automated compliance:** You can enforce security policies (e.g., "no SSH from 0.0.0.0/0") via linting or policy tools like **Open Policy Agent (OPA)** or **Terraform Sentinel**
4. **Drift detection:** Regular `terraform plan` runs can alert you if someone manually changed a Security Group in the Console
5. **Environment parity:** Same config can be deployed to dev, staging, and production with minor variable changes

---

## **Getting Started Steps**

1. **Install Terraform** (or your chosen IaC tool)
2. **Create a Git repo** for your infrastructure (e.g., `infra-aws`)
3. **Write your first Security Group** in `main.tf`
4. **Set up AWS credentials** in your CI/CD pipeline (use IAM roles, not long-lived keys when possible)
5. **Create a CI/CD pipeline** (GitHub Actions, GitLab CI, Jenkins, etc.)
6. **Test in a non-production environment first**
7. **Add a `terraform state` backend** (e.g., S3 + DynamoDB for Terraform) to store state in AWS

---

## **Important Considerations**

- **State management:** Terraform stores state about your infrastructure. Store it remotely (S3 bucket with versioning and DynamoDB locking) rather than locally.
- **IAM permissions:** Your CI/CD pipeline needs AWS IAM permissions to create/modify Security Groups. Follow least privilege.
- **Breaking changes:** Terraform will show you exactly what will be destroyed or modified before applying — use this as a safety net.
- **Manual changes:** If someone manually edits a Security Group in the Console, Terraform will detect the drift on the next `plan` and want to revert it. Decide if that’s acceptable or if you need to disable Terraform management for certain groups.

This is the standard approach used by teams at scale. For DejaVuAI, INC, setting this up now will save significant time and reduce security risks as your AWS infrastructure grows.