# AWS Certified CloudOps Engineer – Associate (SOA-C03) Study Guide

## Exam Overview

| Detail | Value |
|---|---|
| **Exam code** | SOA-C03 (renamed from SysOps Administrator – Associate, SOA-C02 retired Sept 29, 2025) |
| **Duration** | 130 minutes |
| **Questions** | 65 (50 scored + 15 unscored, not identified) |
| **Format** | Multiple choice (1 correct of 4) and multiple response (2+ correct of 5+) |
| **Passing score** | **720** on a 100–1,000 scaled scale |
| **Cost** | $150 USD |
| **Delivery** | Pearson VUE test center or online proctored |
| **Validity** | 3 years |
| **Scoring model** | Compensatory — you pass the exam as a whole; no per-domain minimum |

> **Key change from SOA-C02:** The "Cost & Performance Optimization" domain was folded into Monitoring. **Containers (ECS/EKS) are now in scope**, along with AWS CDK and stronger compliance emphasis.

---

## The Five Domains & What to Study

### 1. Monitoring, Logging, Analysis, Remediation & Performance Optimization — **22%**

- **CloudWatch:** metrics, custom metrics, alarms (including composite alarms), dashboards, CloudWatch Agent on EC2, **ECS, and EKS**, Lambda Insights
- **CloudTrail:** log file integrity validation, trail management, event history
- **EventBridge:** routing, enriching, and delivering events; troubleshooting event bus rules
- **Remediation:** Lambda, **AWS Systems Manager** (Automation runbooks, Run Command, Patch Manager), AWS DevOps Agent
- **Performance optimization:** EC2 instance sizing & placement groups, **EBS volume types** and IOPS/throughput tuning, **S3** (multipart uploads, Transfer Acceleration, lifecycle policies, DataSync), **EFS/FSx** shared storage, **RDS** Performance Insights & RDS Proxy
- **Cost analysis** (absorbed from the old Domain 6): cost allocation tags, AWS Cost Explorer, Trusted Advisor cost checks

### 2. Reliability & Business Continuity — **22%**

- **Auto Scaling:** scaling policies (target tracking, step scaling), scaling mechanisms for compute and managed databases
- **Caching:** **CloudFront**, **ElastiCache** for dynamic scalability
- **High availability:** **ELB** (ALB/NLB) + **Route 53** health checks, **Multi-AZ** deployments, read replicas
- **Backup & restore:** **AWS Backup**, automated snapshots (EC2, EBS, RDS, S3, DynamoDB), **point-in-time restore**, S3 versioning, RTO/RPO
- **Disaster recovery strategies:** backup & restore, pilot light, warm standby, active/active

### 3. Deployment, Provisioning & Automation — **22%**

- **Infrastructure as Code:** **CloudFormation** (stacks, change sets, **StackSets**), **AWS CDK**, **Terraform**, Git
- **IMDs & images:** **EC2 Image Builder**, AMIs, container images
- **Multi-account / multi-Region:** **AWS RAM**, CloudFormation StackSets
- **Deployment strategies:** blue/green, canary, rolling
- **Operational automation:** **Systems Manager** (Session Manager, Run Command, Patch Manager, Automation), **Lambda** + **S3 Event Notifications** + **EventBridge** for event-driven automation

### 4. Security & Compliance — **16%**

- **IAM:** roles, policies, MFA, password policies, federated identity, resource policies, policy conditions
- **Access auditing:** **CloudTrail**, **IAM Access Analyzer**, IAM policy simulator
- **Multi-account security:** **AWS Organizations**, **Service Control Policies (SCPs)**, **IAM Identity Center**
- **Encryption:** **KMS** (at rest), **ACM** (in transit), secret storage
- **Compliance & monitoring:** **AWS Config** conformance packs, **Security Hub**, **GuardDuty**, **Inspector**, Trusted Advisor security checks

### 5. Networking & Content Delivery — **18%**

- **VPC:** subnets, route tables, **NAT gateways**, internet gateway, egress-only IGW, network ACLs, security groups, **VPC endpoints**, **PrivateLink**, VPC peering, transit gateways
- **DNS:** **Route 53** routing policies (geolocation, latency, failover, weighted), Resolver, query logging
- **Content delivery:** **CloudFront** (caching, real-time logs, additional metrics), **Global Accelerator**
- **Network security:** **WAF**, **Shield**, **Network Firewall**, Route 53 Resolver DNS Firewall
- **Troubleshooting:** VPC flow logs, ELB access logs, WAF logs, CloudFront logs, hybrid connectivity issues

---

## Recommended Study Plan

| Phase | Duration (if ~3 hrs/day) | Focus |
|---|---|---|
| **Week 1** | ~3 days | Read the **official exam guide** (free PDF). Build a topic checklist. Cover **Monitoring** (CloudWatch, CloudTrail, EventBridge, Systems Manager) and **Performance Optimization** (EBS, S3, EFS, RDS). |
| **Week 2** | ~4 days | **Reliability & Business Continuity** (Auto Scaling, ELB, Multi-AZ, AWS Backup, DR strategies) and **Deployment & Automation** (CloudFormation, CDK, StackSets, Systems Manager, Lambda). |
| **Week 3** | ~3 days | **Security & Compliance** (IAM, KMS, ACM, Organizations, SCPs, Config, GuardDuty) and **Networking** (VPC, Route 53, CloudFront, WAF, endpoints, PrivateLink). |
| **Week 4** | ~3–4 days | **Hands-on labs** in a free-tier account (CloudWatch alarms, SSM runbooks, CloudFormation stacks, VPC setup, AWS Backup). Take **full-length practice exams** under timed conditions. |
| **Final days** | 2–3 days | Review weak areas from practice exams. Re-read the exam guide's task statements. Take one more practice exam. Aim for **≥80%** consistently before booking. |

> **Prep-time estimates by background:**
> - Active AWS experience + prior associate cert: **~2 weeks**
> - Some AWS experience, no prior cert: **2–3 weeks**
> - Learning from scratch: **4–6 weeks**

---

## Top Resources

| Resource | Type | Notes |
|---|---|---|
| **Official SOA-C03 Exam Guide** (PDF) | Free | Your single most important reference — every domain, task, and service is listed here |
| **AWS Skill Builder** | Free / Paid ($29/mo) | Official courses, **free 20-question practice set**, Builder Labs, Jam activities, official pretest (paid tier) |
| **AWS Official Practice Question Set** | Free (20 Qs) | Exam-style questions with explanations; good first touch |
| **TutorialsDojo** | Paid | Highly recommended practice exams with detailed explanations; AWS Authorized Training Partner |
| **Video courses** (Udemy, etc.) | Paid | **Stephane Maarek**, **Adrian Cantrill**, **Neil Davis**, **Andrew Brown** — pick one that matches your learning style |
| **Official study book:** *AWS Certified CloudOps Engineer Study Guide: Associate (SOA-C03)* by Dario Cabianca & Justin Roberts | Book | Covers all five domains aligned to official objectives |
| **AWS Builder Labs / Workshops** | Free | Hands-on, self-paced labs for CloudWatch, SSM, CloudFormation, VPC, etc. |
| **AWS Free Tier** | Free | 12-month free tier for hands-on practice |

---

## Exam-Day Tips

- **No penalty for guessing** — answer every question.
- **Multiple-response questions** require you to select *all* correct answers; partial credit is **not** awarded.
- Use the **flag** feature to mark questions you're unsure about and revisit them.
- Watch for **scenario-based questions** that combine two or more domains (e.g., a CloudWatch alarm triggering a Systems Manager Automation runbook to remediate an EBS performance issue).
- The exam is **compensatory**: you don't need to pass each domain individually, but the three 22% domains together make up 66% of your score, so don't neglect any of them.

