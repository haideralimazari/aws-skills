# EC2 — Elastic Compute Cloud

## Instance Selection Guide

| Workload | Family | Example |
|---|---|---|
| General purpose web/app | `t3` / `m6i` | `t3.medium`, `m6i.large` |
| Compute-heavy (ML, HPC) | `c6i` / `c7g` | `c6i.2xlarge` |
| Memory-heavy (databases, Redis) | `r6i` / `x2idn` | `r6i.xlarge` |
| GPU (AI inference, rendering) | `g4dn` / `p3` | `g4dn.xlarge` |
| Burstable (dev/test) | `t3` / `t4g` | `t3.micro` (free tier) |
| ARM (cost savings ~20%) | `t4g` / `m7g` | `t4g.medium` |

**Rule:** Always start with `t3.medium` for dev, right-size with CloudWatch metrics after 2 weeks.

---

## Launch an EC2 Instance (CLI)

```bash
# Launch instance
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \        # Amazon Linux 2023 (us-east-1)
  --instance-type t3.medium \
  --key-name my-keypair \
  --subnet-id subnet-xxxxxxxx \
  --security-group-ids sg-xxxxxxxx \
  --iam-instance-profile Name=my-instance-profile \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=myapp-prod-web}]' \
  --metadata-options HttpTokens=required \   # IMDSv2 — ALWAYS enable
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":30,"Encrypted":true}}]'

# Get instance public IP
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=myapp-prod-web" \
  --query 'Reservations[].Instances[].PublicIpAddress' \
  --output text
```

---

## Key Pair Management

```bash
# Create key pair (save .pem immediately — AWS doesn't store it)
aws ec2 create-key-pair \
  --key-name my-keypair \
  --query 'KeyMaterial' \
  --output text > my-keypair.pem

chmod 400 my-keypair.pem

# SSH into instance
ssh -i my-keypair.pem ec2-user@<public-ip>

# Better alternative: Use SSM Session Manager (no SSH/key needed)
aws ssm start-session --target i-xxxxxxxxxxxxxxxxx
```

⚠️ **Prefer SSM Session Manager** over SSH — no port 22 needed, fully audited in CloudTrail.

---

## Security Groups — Best Practices

```bash
# Create security group
aws ec2 create-security-group \
  --group-name myapp-prod-web-sg \
  --description "Web tier security group" \
  --vpc-id vpc-xxxxxxxx

# Allow HTTPS from anywhere (web servers only)
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxxxxx \
  --protocol tcp --port 443 --cidr 0.0.0.0/0

# Allow HTTP → redirect to HTTPS only
aws ec2 authorize-security-group-ingress \
  --group-id sg-xxxxxxxx \
  --protocol tcp --port 80 --cidr 0.0.0.0/0

# Allow app tier to DB tier (source = security group, not CIDR)
aws ec2 authorize-security-group-ingress \
  --group-id sg-db-xxxxxxxx \
  --protocol tcp --port 5432 \
  --source-group sg-app-xxxxxxxx
```

**Rules:**
- ❌ Never open `0.0.0.0/0` on port 22 or 3389
- ✅ Use security group references (not CIDRs) between tiers
- ✅ Separate SGs for web, app, database, and bastion layers

---

## Auto Scaling Group

```bash
# Create launch template first
aws ec2 create-launch-template \
  --launch-template-name myapp-prod-lt \
  --version-description "v1" \
  --launch-template-data '{
    "ImageId": "ami-0c02fb55956c7d316",
    "InstanceType": "t3.medium",
    "IamInstanceProfile": {"Name": "myapp-instance-profile"},
    "SecurityGroupIds": ["sg-xxxxxxxx"],
    "MetadataOptions": {"HttpTokens": "required"},
    "UserData": "<base64-encoded-script>"
  }'

# Create ASG
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name myapp-prod-asg \
  --launch-template LaunchTemplateName=myapp-prod-lt,Version='$Latest' \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 2 \
  --vpc-zone-identifier "subnet-aaa,subnet-bbb" \
  --target-group-arns arn:aws:elasticloadbalancing:...
```

---

## AMI — Create Golden Image

```bash
# Create AMI from running instance (for baking configs)
aws ec2 create-image \
  --instance-id i-xxxxxxxxxxxxxxxxx \
  --name "myapp-prod-golden-$(date +%Y%m%d)" \
  --no-reboot

# Copy AMI to another region (for DR)
aws ec2 copy-image \
  --source-region us-east-1 \
  --source-image-id ami-xxxxxxxx \
  --name "myapp-prod-dr-copy" \
  --region eu-west-1
```

---

## Cost Optimization

| Strategy | Savings | Use When |
|---|---|---|
| Reserved Instances (1yr) | ~40% | Steady-state, predictable load |
| Reserved Instances (3yr) | ~60% | Long-running production workloads |
| Savings Plans | ~40-60% | Flexible across instance types |
| Spot Instances | ~70-90% | Batch jobs, fault-tolerant workloads |
| Graviton (ARM) | ~20% | Most workloads — just recompile |
| Right-sizing | Varies | Check CloudWatch CPU < 10% average |

```bash
# Find underutilized instances
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxxxxxxxxx \
  --start-time $(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 86400 \
  --statistics Average
```

---

## User Data Script (Bootstrap)

```bash
#!/bin/bash
# Amazon Linux 2023
yum update -y
yum install -y amazon-cloudwatch-agent

# Start CloudWatch agent
/opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s \
  -c ssm:/myapp/cloudwatch-agent-config

# Install app dependencies
yum install -y nodejs
npm install -g pm2
```
