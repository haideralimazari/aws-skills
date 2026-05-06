# ECS — Elastic Container Service

## Architecture Overview

```
Internet → ALB → ECS Service → Tasks (Fargate) → RDS / ElastiCache
                                      ↕
                                   ECR (images)
                                   Secrets Manager
                                   CloudWatch Logs
```

**Launch Types:**
- **Fargate** ✅ — Serverless, no EC2 management, pay per task (recommended)
- **EC2** — More control, cheaper at scale, manage your own instances

---

## ECR — Push Your Docker Image

```bash
# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS \
  --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# Create repository
aws ecr create-repository \
  --repository-name myapp/api \
  --image-scanning-configuration scanOnPush=true \
  --encryption-configuration encryptionType=AES256

# Build, tag, and push
docker build -t myapp-api .
docker tag myapp-api:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp/api:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp/api:latest

# Enable lifecycle policy (keep only last 10 images)
aws ecr put-lifecycle-policy \
  --repository-name myapp/api \
  --lifecycle-policy-text '{
    "rules": [{
      "rulePriority": 1,
      "description": "Keep last 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {"type": "expire"}
    }]
  }'
```

---

## Task Definition

```json
{
  "family": "myapp-prod-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789:role/myapp-prod-task-role",
  "containerDefinitions": [{
    "name": "api",
    "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp/api:latest",
    "portMappings": [{"containerPort": 3000, "protocol": "tcp"}],
    "environment": [
      {"name": "NODE_ENV", "value": "production"},
      {"name": "PORT", "value": "3000"}
    ],
    "secrets": [
      {
        "name": "DATABASE_URL",
        "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789:secret:myapp/prod/db"
      }
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/myapp-prod-api",
        "awslogs-region": "us-east-1",
        "awslogs-stream-prefix": "ecs"
      }
    },
    "healthCheck": {
      "command": ["CMD-SHELL", "curl -f http://localhost:3000/health || exit 1"],
      "interval": 30,
      "timeout": 5,
      "retries": 3,
      "startPeriod": 60
    },
    "essential": true,
    "readonlyRootFilesystem": true,
    "user": "1000"
  }]
}
```

```bash
# Register task definition
aws ecs register-task-definition --cli-input-json file://task-definition.json
```

---

## ECS Cluster & Service

```bash
# Create cluster (Fargate — no EC2 to manage)
aws ecs create-cluster \
  --cluster-name myapp-prod \
  --capacity-providers FARGATE FARGATE_SPOT \
  --default-capacity-provider-strategy \
    capacityProvider=FARGATE,weight=1,base=1 \
    capacityProvider=FARGATE_SPOT,weight=4

# Create service
aws ecs create-service \
  --cluster myapp-prod \
  --service-name myapp-prod-api \
  --task-definition myapp-prod-api:1 \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets": ["subnet-private-a", "subnet-private-b"],
      "securityGroups": ["sg-ecs-tasks"],
      "assignPublicIp": "DISABLED"
    }
  }' \
  --load-balancers '[{
    "targetGroupArn": "arn:aws:elasticloadbalancing:...:targetgroup/myapp-prod-api/...",
    "containerName": "api",
    "containerPort": 3000
  }]' \
  --deployment-configuration '{
    "minimumHealthyPercent": 100,
    "maximumPercent": 200,
    "deploymentCircuitBreaker": {"enable": true, "rollback": true}
  }' \
  --enable-execute-command   # Allows exec into running tasks (like SSH)
```

---

## Auto Scaling for ECS

```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --resource-id service/myapp-prod/myapp-prod-api \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 2 \
  --max-capacity 20

# Scale on CPU utilization
aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --resource-id service/myapp-prod/myapp-prod-api \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
    },
    "ScaleInCooldown": 300,
    "ScaleOutCooldown": 60
  }'
```

---

## Deploy New Image (Rolling Update)

```bash
# Force new deployment (pulls latest image tag)
aws ecs update-service \
  --cluster myapp-prod \
  --service myapp-prod-api \
  --force-new-deployment

# Watch deployment status
aws ecs describe-services \
  --cluster myapp-prod \
  --services myapp-prod-api \
  --query 'services[0].deployments'

# Execute command in running task (for debugging)
aws ecs execute-command \
  --cluster myapp-prod \
  --task arn:aws:ecs:...:task/... \
  --container api \
  --interactive \
  --command "/bin/sh"
```

---

## CPU & Memory Sizing

| Fargate CPU | Memory Options |
|---|---|
| 256 (.25 vCPU) | 512MB – 2GB |
| 512 (.5 vCPU) | 1GB – 4GB |
| 1024 (1 vCPU) | 2GB – 8GB |
| 2048 (2 vCPU) | 4GB – 16GB |
| 4096 (4 vCPU) | 8GB – 30GB |

**Rule:** Start with `512 CPU / 1024 MB`, monitor CloudWatch, and adjust.

---

## Cost Optimization

- Use **FARGATE_SPOT** for non-critical tasks (up to 70% cheaper; can be interrupted)
- Set capacity provider strategy: `FARGATE base=1, FARGATE_SPOT weight=4`
- Use **ARM64 images** (Graviton) — 20% cheaper on Fargate
- Right-size CPU/memory — Fargate charges for what you allocate, not what you use
- Use **ECR lifecycle policies** to delete old images and reduce storage costs
