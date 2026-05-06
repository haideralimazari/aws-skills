# CloudFormation — Infrastructure as Code

## Template Structure

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'MyApp production infrastructure'

Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, staging, prod]
    Default: dev
  AppName:
    Type: String
    Default: myapp

Mappings:
  EnvironmentMap:
    dev:
      InstanceType: t3.small
    prod:
      InstanceType: t3.medium

Conditions:
  IsProd: !Equals [!Ref Environment, prod]

Resources:
  # Your resources here

Outputs:
  BucketName:
    Value: !Ref AssetsBucket
    Export:
      Name: !Sub '${AppName}-${Environment}-bucket'
```

---

## Complete Production Example — S3 + Lambda + API Gateway

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Serverless API stack'

Parameters:
  AppName:
    Type: String
  Environment:
    Type: String
    AllowedValues: [dev, staging, prod]

Resources:

  # S3 Bucket
  AssetsBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub '${AppName}-${Environment}-assets-${AWS::AccountId}'
      VersioningConfiguration:
        Status: Enabled
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        IgnorePublicAcls: true
        BlockPublicPolicy: true
        RestrictPublicBuckets: true
      Tags:
        - Key: Project
          Value: !Ref AppName
        - Key: Environment
          Value: !Ref Environment

  # Lambda IAM Role
  LambdaRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: !Sub '${AppName}-${Environment}-lambda-role'
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
      Policies:
        - PolicyName: AppPermissions
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - s3:GetObject
                  - s3:PutObject
                Resource: !Sub '${AssetsBucket.Arn}/*'

  # Lambda Function
  ApiFunction:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: !Sub '${AppName}-${Environment}-api'
      Runtime: nodejs20.x
      Handler: index.handler
      Role: !GetAtt LambdaRole.Arn
      Timeout: 30
      MemorySize: 512
      Architectures: [arm64]
      TracingConfig:
        Mode: Active
      Environment:
        Variables:
          NODE_ENV: !Ref Environment
          BUCKET_NAME: !Ref AssetsBucket
      Code:
        ZipFile: |
          exports.handler = async (event) => {
            return { statusCode: 200, body: JSON.stringify({ status: 'ok' }) };
          };
      Tags:
        - Key: Project
          Value: !Ref AppName

  # API Gateway
  HttpApi:
    Type: AWS::ApiGatewayV2::Api
    Properties:
      Name: !Sub '${AppName}-${Environment}-api'
      ProtocolType: HTTP
      CorsConfiguration:
        AllowOrigins:
          - 'https://myapp.com'
        AllowMethods: [GET, POST, PUT, DELETE, OPTIONS]
        AllowHeaders: [Content-Type, Authorization]

  ApiIntegration:
    Type: AWS::ApiGatewayV2::Integration
    Properties:
      ApiId: !Ref HttpApi
      IntegrationType: AWS_PROXY
      IntegrationUri: !GetAtt ApiFunction.Arn
      PayloadFormatVersion: '2.0'

  ApiRoute:
    Type: AWS::ApiGatewayV2::Route
    Properties:
      ApiId: !Ref HttpApi
      RouteKey: '$default'
      Target: !Sub 'integrations/${ApiIntegration}'

  ApiStage:
    Type: AWS::ApiGatewayV2::Stage
    Properties:
      ApiId: !Ref HttpApi
      StageName: '$default'
      AutoDeploy: true

  LambdaApiPermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref ApiFunction
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub 'arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${HttpApi}/*'

  # CloudWatch Log Group with retention
  LambdaLogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: !Sub '/aws/lambda/${AppName}-${Environment}-api'
      RetentionInDays: 30

Outputs:
  ApiEndpoint:
    Description: API Gateway endpoint URL
    Value: !GetAtt HttpApi.ApiEndpoint
    Export:
      Name: !Sub '${AppName}-${Environment}-api-endpoint'

  BucketName:
    Value: !Ref AssetsBucket
    Export:
      Name: !Sub '${AppName}-${Environment}-bucket'
```

---

## Stack Management CLI

```bash
# Deploy (create or update)
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name myapp-prod-api \
  --parameter-overrides AppName=myapp Environment=prod \
  --capabilities CAPABILITY_NAMED_IAM \
  --tags Project=myapp Environment=prod

# Validate template before deploy
aws cloudformation validate-template --template-body file://template.yaml

# Preview changes before applying (Change Set)
aws cloudformation create-change-set \
  --stack-name myapp-prod-api \
  --template-body file://template.yaml \
  --change-set-name preview-changes \
  --capabilities CAPABILITY_NAMED_IAM

aws cloudformation describe-change-set \
  --stack-name myapp-prod-api \
  --change-set-name preview-changes

# Describe stack events (debugging failures)
aws cloudformation describe-stack-events \
  --stack-name myapp-prod-api \
  --query 'StackEvents[?ResourceStatus==`CREATE_FAILED` || ResourceStatus==`UPDATE_FAILED`]'

# List all stack resources
aws cloudformation list-stack-resources --stack-name myapp-prod-api

# Delete stack
aws cloudformation delete-stack --stack-name myapp-prod-api

# Wait for operation to complete
aws cloudformation wait stack-create-complete --stack-name myapp-prod-api
aws cloudformation wait stack-update-complete --stack-name myapp-prod-api
```

---

## Nested Stacks (Large Infrastructures)

```yaml
# Parent stack references child stacks
Resources:
  NetworkStack:
    Type: AWS::CloudFormation::Stack
    Properties:
      TemplateURL: https://s3.amazonaws.com/myapp-templates/network.yaml
      Parameters:
        Environment: !Ref Environment

  AppStack:
    Type: AWS::CloudFormation::Stack
    DependsOn: NetworkStack
    Properties:
      TemplateURL: https://s3.amazonaws.com/myapp-templates/app.yaml
      Parameters:
        VpcId: !GetAtt NetworkStack.Outputs.VpcId
        SubnetIds: !GetAtt NetworkStack.Outputs.PrivateSubnets
```

---

## Cross-Stack References

```yaml
# Stack A — Export
Outputs:
  VpcId:
    Value: !Ref MyVPC
    Export:
      Name: myapp-prod-vpc-id

# Stack B — Import
Resources:
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      VpcId: !ImportValue myapp-prod-vpc-id
```

---

## CloudFormation Best Practices

1. **Use parameters** for environment-specific values, never hardcode
2. **Add DeletionPolicy: Retain** to stateful resources (RDS, S3)
   ```yaml
   MyDatabase:
     Type: AWS::RDS::DBInstance
     DeletionPolicy: Retain
     UpdateReplacePolicy: Retain
   ```
3. **Use Stack Policies** to prevent accidental deletion of critical resources
4. **Tag everything** at the stack level — all resources inherit tags
5. **Store templates in S3** for large templates (>51KB limit for local files)
6. **Use AWS CDK** for complex logic (loops, conditionals, type safety):
   ```bash
   npm install -g aws-cdk
   cdk init app --language typescript
   cdk deploy MyAppStack
   cdk diff MyAppStack  # Preview changes
   cdk destroy MyAppStack
   ```

---

## Rollback & Drift Detection

```bash
# Enable termination protection (prevents accidental deletion)
aws cloudformation update-termination-protection \
  --stack-name myapp-prod-api \
  --enable-termination-protection

# Detect drift (find manual changes made outside CloudFormation)
aws cloudformation detect-stack-drift --stack-name myapp-prod-api

# Check drift results
aws cloudformation describe-stack-resource-drifts \
  --stack-name myapp-prod-api \
  --stack-resource-drift-status-filters MODIFIED DELETED
```
