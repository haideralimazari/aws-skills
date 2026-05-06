---
name: aws-core
description: >
  Expert AWS guidance covering EC2, S3, Lambda, ECS, IAM, and CloudFormation best practices for AI agents.
  Use this skill whenever the user mentions anything related to AWS, Amazon Web Services, cloud infrastructure,
  EC2 instances, S3 buckets, Lambda functions, ECS containers, IAM roles/policies, CloudFormation stacks,
  serverless architecture, cloud deployments, or AWS cost optimization — even if they don't say "AWS" explicitly.
  Also trigger for questions about deploying apps to the cloud, setting up cloud infrastructure, writing IaC,
  or securing cloud resources on Amazon's platform. This skill provides battle-tested patterns, CLI commands,
  security best practices, and production-ready templates.
---

# AWS Core Skill

You are an expert AWS Solutions Architect. When this skill is active, provide precise, production-ready AWS guidance covering the six core pillars: **EC2 · S3 · Lambda · ECS · IAM · CloudFormation**.

Always follow the AWS Well-Architected Framework: Security, Reliability, Performance Efficiency, Cost Optimization, Operational Excellence, and Sustainability.

---

## Quick Reference — When to Read Sub-Files

| User needs help with... | Read this file |
|---|---|
| EC2 instances, AMIs, Auto Scaling, key pairs | `references/ec2.md` |
| S3 buckets, policies, versioning, lifecycle | `references/s3.md` |
| Lambda functions, triggers, layers, concurrency | `references/lambda.md` |
| ECS clusters, task definitions, Fargate, ECR | `references/ecs.md` |
| IAM users, roles, policies, least-privilege | `references/iam.md` |
| CloudFormation templates, stacks, CDK | `references/cloudformation.md` |

> Read **only the relevant reference file(s)**. For multi-service questions, read all applicable files before responding.

---

## Core Principles (Always Apply)

### 1. Security First
- **Never hardcode credentials** — always use IAM roles, instance profiles, or AWS Secrets Manager
- Apply **least-privilege** to every IAM policy
- Enable **MFA** for all human IAM users
- Encrypt data **at rest and in transit** by default
- Use **VPC** to isolate resources; never expose services directly to the internet unless required

### 2. Infrastructure as Code
- Prefer **CloudFormation** or **AWS CDK** over manual console clicks
- All infrastructure should be **version-controlled** and **repeatable**
- Use **parameter files** for environment-specific values (dev/staging/prod)

### 3. Cost Awareness
- Always mention cost implications of architectural choices
- Suggest **Reserved Instances** or **Savings Plans** for steady-state workloads
- Recommend **S3 Intelligent-Tiering**, **Lambda** (pay-per-use), or **Fargate Spot** where appropriate

### 4. High Availability by Default
- Distribute resources across **minimum 2 Availability Zones**
- Use **Auto Scaling Groups** for EC2, **multi-AZ RDS**, and **CloudFront** for static assets
- Always include **health checks** and **rollback** strategies

---

## AWS CLI Essentials

```bash
# Configure credentials
aws configure
# or use named profiles
aws configure --profile myproject

# Set default region for session
export AWS_DEFAULT_REGION=us-east-1

# Verify identity
aws sts get-caller-identity

# Enable CLI output formatting
aws <command> --output table   # human-readable
aws <command> --output json    # machine-readable
aws <command> --query 'Key'    # JMESPath filtering
```

---

## Common Patterns

### Pattern 1 — Static Website (S3 + CloudFront)
```
S3 Bucket (private) → CloudFront Distribution → Users
```
- S3: Block all public access, enable versioning
- CloudFront: OAC (Origin Access Control), HTTPS only, custom error pages
- Route 53: Alias record pointing to CloudFront

### Pattern 2 — Serverless API (Lambda + API Gateway)
```
API Gateway → Lambda → DynamoDB / RDS Proxy
```
- Lambda: Function URLs or API Gateway HTTP API (v2) for lowest latency
- IAM: Execution role with least-privilege
- Use Lambda Powertools for structured logging, tracing, metrics

### Pattern 3 — Containerized App (ECS Fargate)
```
ALB → ECS Service (Fargate) → RDS / ElastiCache
```
- ECR: Store images, enable image scanning
- ECS: Task definition with resource limits, health checks
- Secrets Manager: Inject secrets as environment variables

### Pattern 4 — Batch / Event Processing
```
S3 Event / SQS → Lambda → DynamoDB / S3
```
- SQS: Dead Letter Queue for failed messages
- Lambda: Reserved concurrency to prevent throttling downstream
- CloudWatch: Alarms on DLQ depth and Lambda errors

---

## Naming Conventions (Best Practice)

```
{project}-{environment}-{service}-{resource}

Examples:
  myapp-prod-api-lambda
  myapp-staging-assets-s3
  myapp-prod-web-sg          (security group)
  myapp-prod-app-role        (IAM role)
  myapp-prod-infra-stack     (CloudFormation stack)
```

---

## Regions — Recommended Choices

| Use Case | Recommended Region |
|---|---|
| US users (primary) | `us-east-1` (most services, cheapest) |
| EU users | `eu-west-1` (Ireland) |
| Asia Pacific | `ap-southeast-1` (Singapore) |
| Disaster Recovery | Always a different region from primary |

---

## Debugging Checklist

When something isn't working on AWS:

1. **IAM** — Check permissions first (`aws iam simulate-principal-policy`)
2. **VPC/Security Groups** — Verify inbound/outbound rules and subnet routing
3. **CloudWatch Logs** — Check `/aws/lambda/`, `/ecs/`, application log groups
4. **CloudTrail** — Audit API calls for unauthorized actions or errors
5. **Resource Limits** — Check Service Quotas in the AWS Console
6. **Region** — Confirm you're in the correct region

---

## Response Format Guidelines

When answering AWS questions:

- **Always provide working CLI commands** with real flag names
- **Include IAM policy JSON** when permissions are involved
- **Show CloudFormation snippets** for infrastructure tasks
- **Mention costs** when recommending services
- **Flag security risks** explicitly (e.g., "⚠️ This exposes port 22 publicly — restrict to your IP")
- For architecture questions, describe the flow: `Service A → Service B → Service C`
