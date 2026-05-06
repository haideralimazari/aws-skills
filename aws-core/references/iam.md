# IAM — Identity and Access Management

## Core Concepts

| Concept | Description |
|---|---|
| **User** | A person or application with long-term credentials (avoid for apps) |
| **Group** | Collection of users with shared permissions |
| **Role** | Temporary credentials assumed by services, Lambda, EC2, etc. |
| **Policy** | JSON document defining Allow/Deny permissions |
| **Permission Boundary** | Max permissions a principal can have (for delegation) |

**Golden Rule:** Never use root account. Never use access keys on EC2/Lambda. Always use IAM roles.

---

## Least-Privilege Policy Pattern

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadSpecificBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::myapp-prod-assets-123456",
        "arn:aws:s3:::myapp-prod-assets-123456/*"
      ]
    },
    {
      "Sid": "AllowSecretsRead",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789:secret:myapp/prod/*"
    }
  ]
}
```

**Always specify:**
- Exact `Action` — never use `*` unless absolutely necessary
- Exact `Resource` ARNs — never use `*` on sensitive resources
- Add `Condition` keys to restrict by IP, MFA, SSL, etc.

---

## IAM Roles for Services

### Lambda Execution Role
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "lambda.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
```

```bash
# Create role
aws iam create-role \
  --role-name myapp-prod-lambda-role \
  --assume-role-policy-document file://lambda-trust-policy.json

# Attach managed policy for basic Lambda execution (CloudWatch logs)
aws iam attach-role-policy \
  --role-name myapp-prod-lambda-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

# Attach inline policy for app-specific permissions
aws iam put-role-policy \
  --role-name myapp-prod-lambda-role \
  --policy-name myapp-prod-lambda-policy \
  --policy-document file://lambda-policy.json
```

### EC2 Instance Profile
```bash
# Create role with EC2 trust
aws iam create-role \
  --role-name myapp-prod-ec2-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach SSM policy (enables Session Manager — no SSH needed)
aws iam attach-role-policy \
  --role-name myapp-prod-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

# Create and attach instance profile
aws iam create-instance-profile --instance-profile-name myapp-prod-ec2-profile
aws iam add-role-to-instance-profile \
  --instance-profile-name myapp-prod-ec2-profile \
  --role-name myapp-prod-ec2-role
```

### ECS Task Role & Execution Role
```bash
# Task Execution Role (ECS infrastructure — pull images, write logs)
aws iam attach-role-policy \
  --role-name myapp-prod-ecs-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

# Task Role (your application code permissions)
# Custom inline policy with only what your app needs
```

---

## IAM Users & Groups (for humans)

```bash
# Create user (only for humans who need console/API access)
aws iam create-user --user-name jane.doe

# Create group
aws iam create-group --group-name developers

# Add user to group
aws iam add-user-to-group --user-name jane.doe --group-name developers

# Attach policy to group (not individual users)
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Enable console access with temp password
aws iam create-login-profile \
  --user-name jane.doe \
  --password 'TempPass123!' \
  --password-reset-required

# Force MFA — add this condition to sensitive policies
```

### Force MFA Policy (attach to all human users)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyWithoutMFA",
    "Effect": "Deny",
    "NotAction": [
      "iam:CreateVirtualMFADevice",
      "iam:EnableMFADevice",
      "iam:GetUser",
      "iam:ListMFADevices",
      "iam:ListVirtualMFADevices",
      "iam:ResyncMFADevice",
      "sts:GetSessionToken"
    ],
    "Resource": "*",
    "Condition": {
      "BoolIfExists": {"aws:MultiFactorAuthPresent": "false"}
    }
  }]
}
```

---

## Access Keys (for CLI/API — use sparingly)

```bash
# Create access key for a user (avoid; prefer roles)
aws iam create-access-key --user-name ci-deploy-user

# Rotate access key
aws iam create-access-key --user-name ci-deploy-user   # Create new
# Update in CI/CD system
aws iam delete-access-key \
  --user-name ci-deploy-user \
  --access-key-id AKIAIOSFODNN7EXAMPLE  # Delete old

# Audit: list all access keys and last used
aws iam generate-credential-report
aws iam get-credential-report --query 'Content' --output text | base64 -d
```

⚠️ **For CI/CD:** Use OIDC (GitHub Actions → AWS) instead of long-lived access keys.

### GitHub Actions OIDC (No Access Keys Needed)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::123456789:oidc-provider/token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:myorg/myrepo:*"
      }
    }
  }]
}
```

---

## Auditing & Compliance

```bash
# Simulate policy — test before applying
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789:role/myapp-prod-lambda-role \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::myapp-prod-assets-123456/file.txt

# List all policies attached to a role
aws iam list-attached-role-policies --role-name myapp-prod-lambda-role
aws iam list-role-policies --role-name myapp-prod-lambda-role  # inline

# Find who has access to a resource (use IAM Access Analyzer)
aws accessanalyzer create-analyzer \
  --analyzer-name myapp-prod-analyzer \
  --type ACCOUNT

# List findings (externally accessible resources)
aws accessanalyzer list-findings --analyzer-name myapp-prod-analyzer
```

---

## Common Managed Policies Reference

| Policy ARN | Use Case |
|---|---|
| `AWSLambdaBasicExecutionRole` | Lambda → CloudWatch Logs |
| `AmazonECSTaskExecutionRolePolicy` | ECS pull images, write logs |
| `AmazonSSMManagedInstanceCore` | EC2 Session Manager access |
| `AmazonS3ReadOnlyAccess` | Read-only S3 (broad) |
| `ReadOnlyAccess` | Read-only all services (for developers) |
| `PowerUserAccess` | Everything except IAM (for senior devs) |
| `AdministratorAccess` | Full access — only for break-glass |
