<div align="center">

<img src="https://img.shields.io/badge/AWS-Expert_Skill-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Skill"/>
<img src="https://img.shields.io/badge/skills.sh-Listed-4F46E5?style=for-the-badge" alt="skills.sh"/>
<img src="https://img.shields.io/badge/Claude_Code-Compatible-CC785C?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code"/>
<img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="MIT License"/>

<br/><br/>

# 🟠 aws-core

### Expert AWS Skill for AI Agents

**Production-ready guidance for EC2 · S3 · Lambda · ECS · IAM · CloudFormation**

*Battle-tested patterns, CLI commands, security best practices, and IaC templates — all in one skill.*

<br/>

[Install](#-installation) · [What's Included](#-whats-included) · [Usage](#-usage) · [Contributing](#-contributing)

</div>

---

## ✨ Why This Skill?

Most AI agents know *about* AWS. This skill makes them know AWS **the right way**.

- ✅ **Security-first** — every pattern follows least-privilege, encryption by default, no hardcoded credentials
- ✅ **Production-grade** — not toy examples; real IaC templates, real CLI commands that work
- ✅ **Cost-aware** — every architecture recommendation includes cost implications and optimization tips
- ✅ **Well-Architected** — aligned with AWS Well-Architected Framework (all 6 pillars)
- ✅ **Always current** — covers modern AWS features (Graviton, OIDC, Fargate Spot, IMDSv2)

---

## 📦 What's Included

| Service | Coverage |
|---|---|
| **EC2** | Instance selection guide, launch templates, Auto Scaling Groups, key pairs, Security Groups, AMI baking, cost optimization (Spot, Reserved, Graviton) |
| **S3** | Secure bucket creation, bucket policies, lifecycle rules, storage classes, cross-region replication, event notifications, pre-signed URLs |
| **Lambda** | Function deployment, runtime comparison, triggers (API GW, SQS, EventBridge), layers, concurrency, cold start reduction, ARM64 support |
| **ECS** | ECR image management, Fargate task definitions, services, ALB integration, auto scaling, rolling deployments, exec into containers |
| **IAM** | Role creation for all services, least-privilege policies, MFA enforcement, OIDC for GitHub Actions (no access keys!), IAM Access Analyzer |
| **CloudFormation** | Full YAML templates, nested stacks, cross-stack references, change sets, drift detection, AWS CDK guidance |

---

## 🚀 Installation

### Claude Code
```bash
npx skills add your-username/aws-skills
```

### Cursor / Windsurf / Cline / Roo
```bash
npx skills add your-username/aws-skills
```

### Any Agent (manual)
Copy the `aws-core/` folder into your agent's skills directory.

---

## 🎯 Usage

Once installed, your AI agent will automatically use this skill when you ask about AWS. Just talk naturally:

```
"Set up an S3 bucket for storing user uploads, make it secure"
```
```
"Create a Lambda function that triggers on SQS messages"
```
```
"Write a CloudFormation template for a Fargate service behind an ALB"
```
```
"What IAM permissions does my ECS task need to read from S3?"
```
```
"Help me set up GitHub Actions to deploy to AWS without access keys"
```
```
"How do I reduce my EC2 costs for a workload that runs 24/7?"
```

The skill triggers automatically on any AWS, cloud infrastructure, or deployment-related query.

---

## 🏗️ Skill Structure

```
aws-core/
├── SKILL.md                    # Main skill — patterns, principles, CLI reference
└── references/
    ├── ec2.md                  # EC2 deep dive
    ├── s3.md                   # S3 deep dive
    ├── lambda.md               # Lambda deep dive
    ├── ecs.md                  # ECS + ECR deep dive
    ├── iam.md                  # IAM deep dive
    └── cloudformation.md       # CloudFormation + CDK deep dive
```

The skill uses **progressive disclosure** — only the relevant reference file is loaded into context, keeping responses fast and accurate.

---

## 🔒 Security Philosophy

Every recommendation in this skill follows these non-negotiables:

- **No hardcoded credentials** — IAM roles and instance profiles only
- **IMDSv2 required** on all EC2 instances (blocks SSRF attacks)
- **S3 public access blocked** by default on all bucket templates
- **Encryption at rest and in transit** in every storage pattern
- **Least-privilege IAM** — exact actions, exact resource ARNs, no wildcards
- **OIDC over access keys** for CI/CD pipelines (GitHub Actions, GitLab CI)
- **SSM Session Manager** over SSH (no port 22, fully audited)

---

## 🤖 Compatible Agents

<div align="center">

| Agent | Status |
|---|---|
| Claude Code | ✅ Fully supported |
| Cursor | ✅ Fully supported |
| Windsurf | ✅ Fully supported |
| Cline | ✅ Fully supported |
| GitHub Copilot | ✅ Fully supported |
| Roo | ✅ Fully supported |
| Any skills.sh agent | ✅ Fully supported |

</div>

---

## 📊 What the Skill Covers (Well-Architected Pillars)

```
Security              ████████████████████  100%
Cost Optimization     ███████████████████░   95%
Reliability           ██████████████████░░   90%
Performance           █████████████████░░░   85%
Operational Excellence████████████████░░░░   80%
Sustainability        ██████████████░░░░░░   70%
```

---

## 🗺️ Roadmap

- [ ] **VPC** — Subnets, NAT Gateway, VPC Endpoints, Transit Gateway
- [ ] **RDS** — Multi-AZ, read replicas, Aurora Serverless, RDS Proxy
- [ ] **DynamoDB** — Modeling, GSIs, streams, on-demand vs provisioned
- [ ] **CDK** — Full CDK patterns in TypeScript
- [ ] **Terraform** — AWS provider patterns (separate skill)
- [ ] **EKS** — Kubernetes on AWS (separate skill)

---

## 🤝 Contributing

Found a missing pattern? Have a better best practice? Contributions are welcome!

1. Fork the repo
2. Edit the relevant `references/*.md` file
3. Keep the CLI commands tested and working
4. Open a PR with a clear description

Please follow the existing format: tables for comparisons, code blocks for all commands, security warnings with ⚠️.

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

<div align="center">

Made with ☁️ for the AI agent ecosystem

**[skills.sh](https://skills.sh) · [Report Issue](../../issues) · [Request Feature](../../issues)**

<br/>

---

### 👨‍💻 Author

**Haider Ali Mazari**

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/haideralimazari)

*Building open tools for the AI agent ecosystem.*

</div>
