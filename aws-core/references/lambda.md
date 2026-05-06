# Lambda — Serverless Functions

## Create & Deploy a Function

```bash
# Package your code
zip -r function.zip index.js node_modules/
# or for Python:
pip install -r requirements.txt -t ./package && cd package && zip -r ../function.zip . && cd .. && zip function.zip lambda_function.py

# Create function
aws lambda create-function \
  --function-name myapp-prod-api \
  --runtime nodejs20.x \
  --role arn:aws:iam::123456789:role/myapp-prod-lambda-role \
  --handler index.handler \
  --zip-file fileb://function.zip \
  --timeout 30 \
  --memory-size 512 \
  --environment Variables='{
    "NODE_ENV":"production",
    "DB_SECRET_ARN":"arn:aws:secretsmanager:..."
  }' \
  --tracing-config Mode=Active \   # Enable X-Ray
  --tags '{"Project":"myapp","Environment":"prod"}'

# Update function code
aws lambda update-function-code \
  --function-name myapp-prod-api \
  --zip-file fileb://function.zip

# Publish a version (immutable snapshot)
aws lambda publish-version --function-name myapp-prod-api

# Create alias pointing to version
aws lambda create-alias \
  --function-name myapp-prod-api \
  --name prod \
  --function-version 5
```

---

## Runtimes Reference

| Runtime | Identifier | Notes |
|---|---|---|
| Node.js 20 | `nodejs20.x` | ✅ Recommended (LTS) |
| Python 3.12 | `python3.12` | ✅ Recommended |
| Java 21 | `java21` | For JVM workloads |
| Go 1.x | `provided.al2023` | Custom runtime |
| .NET 8 | `dotnet8` | |

---

## Configuration Best Practices

```bash
# Memory: 128MB–10,240MB (also affects CPU allocation)
# Timeout: max 15 minutes (900 seconds)
# Recommended starting point: 512MB, 30s

# Set reserved concurrency (prevent Lambda from consuming all quota)
aws lambda put-function-concurrency \
  --function-name myapp-prod-api \
  --reserved-concurrent-executions 100

# Set provisioned concurrency (eliminate cold starts for critical functions)
aws lambda put-provisioned-concurrency-config \
  --function-name myapp-prod-api \
  --qualifier prod \
  --provisioned-concurrent-executions 5
```

### Memory Sizing Rule of Thumb
- **128 MB** — simple data transforms, webhooks
- **512 MB** — typical APIs, CRUD operations
- **1024 MB** — image processing, PDF generation
- **3008+ MB** — ML inference, large data processing

---

## Triggers — Common Event Sources

### API Gateway HTTP API (recommended, cheapest)
```bash
aws apigatewayv2 create-api \
  --name myapp-prod-api \
  --protocol-type HTTP \
  --target arn:aws:lambda:us-east-1:123456789:function:myapp-prod-api

# Add CORS
aws apigatewayv2 update-api \
  --api-id xxxxxxxxxx \
  --cors-configuration AllowOrigins='["https://myapp.com"]',AllowMethods='["GET","POST"]',AllowHeaders='["Content-Type","Authorization"]'
```

### SQS Trigger (event-driven processing)
```bash
aws lambda create-event-source-mapping \
  --function-name myapp-prod-processor \
  --event-source-arn arn:aws:sqs:us-east-1:123456789:myapp-prod-queue \
  --batch-size 10 \
  --maximum-batching-window-in-seconds 5 \
  --function-response-types ReportBatchItemFailures  # Partial batch failure
```

### Schedule (EventBridge)
```bash
aws events put-rule \
  --name myapp-prod-daily-cleanup \
  --schedule-expression "cron(0 2 * * ? *)" \   # 2 AM UTC daily
  --state ENABLED

aws events put-targets \
  --rule myapp-prod-daily-cleanup \
  --targets Id=1,Arn=arn:aws:lambda:...:function:myapp-prod-cleanup
```

---

## Lambda Function Code Patterns

### Node.js — Standard Handler
```javascript
const { SecretsManagerClient, GetSecretValueCommand } = require("@aws-sdk/client-secrets-manager");

// Initialize outside handler (reuse across invocations)
const secretsClient = new SecretsManagerClient({ region: process.env.AWS_REGION });
let cachedSecret = null;

exports.handler = async (event, context) => {
  // Lazy-load secret (cached after first call)
  if (!cachedSecret) {
    const response = await secretsClient.send(
      new GetSecretValueCommand({ SecretId: process.env.DB_SECRET_ARN })
    );
    cachedSecret = JSON.parse(response.SecretString);
  }

  try {
    // Your logic here
    return {
      statusCode: 200,
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ message: "success" })
    };
  } catch (error) {
    console.error("Error:", error);
    return { statusCode: 500, body: JSON.stringify({ error: "Internal error" }) };
  }
};
```

### Python — Standard Handler
```python
import json
import boto3
import os
from functools import lru_cache

# Reuse clients across invocations
secrets_client = boto3.client("secretsmanager")

@lru_cache(maxsize=1)
def get_secret():
    response = secrets_client.get_secret_value(SecretId=os.environ["DB_SECRET_ARN"])
    return json.loads(response["SecretString"])

def handler(event, context):
    try:
        secret = get_secret()
        # Your logic here
        return {"statusCode": 200, "body": json.dumps({"message": "success"})}
    except Exception as e:
        print(f"Error: {e}")
        return {"statusCode": 500, "body": json.dumps({"error": "Internal error"})}
```

---

## Lambda Layers (Shared Dependencies)

```bash
# Create layer
zip -r layer.zip python/   # or nodejs/
aws lambda publish-layer-version \
  --layer-name myapp-common-libs \
  --zip-file fileb://layer.zip \
  --compatible-runtimes python3.12

# Attach layer to function
aws lambda update-function-configuration \
  --function-name myapp-prod-api \
  --layers arn:aws:lambda:us-east-1:123456789:layer:myapp-common-libs:1
```

---

## Monitoring & Debugging

```bash
# View logs (live tail)
aws logs tail /aws/lambda/myapp-prod-api --follow

# View last 100 log events
aws logs filter-log-events \
  --log-group-name /aws/lambda/myapp-prod-api \
  --limit 100 \
  --filter-pattern "ERROR"

# Invoke function manually (for testing)
aws lambda invoke \
  --function-name myapp-prod-api \
  --payload '{"httpMethod":"GET","path":"/health"}' \
  --cli-binary-format raw-in-base64-out \
  response.json && cat response.json
```

### Key CloudWatch Metrics to Monitor
| Metric | Alarm Threshold |
|---|---|
| `Errors` | > 0 for 5 minutes |
| `Throttles` | > 0 consistently |
| `Duration` | > 80% of timeout |
| `ConcurrentExecutions` | > 80% of reserved limit |
| `IteratorAge` (SQS/Kinesis) | > 60 seconds |

---

## Cost Optimization

- Lambda pricing: **$0.20 per 1M requests** + **$0.0000166667 per GB-second**
- 1M requests/month free tier (always free)
- **Optimize memory** — use AWS Lambda Power Tuning tool to find optimal setting
- **Minimize cold starts** — use Provisioned Concurrency for latency-sensitive functions
- **Avoid idle timeouts** — set timeout conservatively (not 900s for a 2s function)
- Use **ARM64 (Graviton2)** — 20% cheaper, 19% better performance
  ```bash
  aws lambda update-function-configuration \
    --function-name myapp-prod-api \
    --architectures arm64
  ```
