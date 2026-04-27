
# CloudFormation Learning Guide

A hands-on guide for learning AWS CloudFormation. Each scenario focuses on a specific set of AWS resources so you can understand how templates are structured and how CloudFormation manages the lifecycle of your infrastructure.

## How To Use This Guide

1. Read the README in the scenario folder to understand what is being built.
2. Open the `template.yml` and read through each section before deploying.
3. Deploy the stack using the commands below.
4. Explore the created resources in the AWS Console or CLI.
5. Try changing a parameter value and update the stack to see how CloudFormation handles changes.
6. Destroy the stack when you are done to avoid unnecessary charges.

## Template Structure

### Parameters

Parameters make a template reusable. Instead of hardcoding values like an environment name or bucket prefix, you pass them in at deploy time.

```yaml
Parameters:
  EnvironmentName:
    Type: String
    Default: dev
    AllowedValues:
      - dev
      - prod
```

### Mappings

Mappings are static lookup tables inside the template. They return a value based on a key, such as a different instance type per environment.

```yaml
Mappings:
  EnvironmentMap:
    dev:
      InstanceType: t3.micro
    prod:
      InstanceType: t3.small
```

### Conditions

Conditions control whether a resource or property is included based on a rule.

```yaml
Conditions:
  IsProd: !Equals [!Ref EnvironmentName, prod]
```

### Resources

Resources are the AWS objects CloudFormation creates and manages — S3 buckets, Lambda functions, IAM roles, API Gateway endpoints, and more.

### Outputs

Outputs expose useful values after a stack is deployed, such as a bucket name, function ARN, or API URL.

```yaml
Outputs:
  BucketName:
    Value: !Ref MyBucket
```

### Intrinsic Functions

| Function | What it does |
|---|---|
| `!Ref` | Returns a parameter value or resource identifier |
| `!GetAtt` | Returns an attribute from a resource (e.g. ARN) |
| `!Sub` | Substitutes variables into a string |
| `!Join` | Concatenates a list of values into a string |
| `!FindInMap` | Looks up a value from a mapping |
| `!If` | Returns one of two values based on a condition |

### Pseudo Parameters

Built-in AWS values you can use anywhere in a template without declaring them.

| Pseudo Parameter | Value |
|---|---|
| `AWS::AccountId` | The AWS account ID |
| `AWS::Region` | The region the stack is deployed in |
| `AWS::StackName` | The name of the current stack |

---

## Deploying a Stack

**Create a new stack:**

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name <stack-name> \
  --capabilities CAPABILITY_NAMED_IAM
```

**Pass parameter overrides:**

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name <stack-name> \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides EnvironmentName=prod EnableVersioning=true
```

**Check stack status:**

```bash
aws cloudformation describe-stacks --stack-name <stack-name>
```

**View stack events (useful for debugging):**

```bash
aws cloudformation describe-stack-events --stack-name <stack-name>
```

---

## Destroying a Stack

**Delete a stack:**

```bash
aws cloudformation delete-stack --stack-name <stack-name>
```

**Watch deletion progress:**

```bash
aws cloudformation wait stack-delete-complete --stack-name <stack-name>
```

> **Note:** If a stack has an S3 bucket with objects in it, deletion will fail. Empty the bucket first before deleting the stack.
>
> ```bash
> aws s3 rm s3://<bucket-name> --recursive
> aws cloudformation delete-stack --stack-name <stack-name>
> ```

---

## Scenarios

| Scenario | Resources |
|---|---|
| [01-s3-bucket-policy](01-s3-bucket-policy) | S3 Bucket, Bucket Policy |
| [02-lambda-dynamodb](02-lambda-dynamodb) | Lambda Function, DynamoDB Table, IAM Role |
| [03-api-gateway-lambda](03-api-gateway-lambda) | API Gateway, Lambda Function, IAM Permission |
| [04-vpc-subnets-security-groups](04-vpc-subnets-security-groups) | VPC, Subnets, Internet Gateway, Route Tables, Security Groups |
| [05-sns-sqs](05-sns-sqs) | SNS Topic, SQS Queue, Queue Policy, Subscription |
| [06-eventbridge-lambda](06-eventbridge-lambda) | EventBridge Rule, Lambda Function, IAM Role, Lambda Permission |
| [07-cloudfront-s3](07-cloudfront-s3) | S3 Bucket, Bucket Policy, CloudFront Distribution, Origin Access Control |
| [08-rds-aurora](08-rds-aurora) | Aurora Cluster, DB Instance, Subnet Group, Parameter Group |
| [09-cognito-userpool](09-cognito-userpool) | User Pool, App Client, Hosted UI Domain |
| [10-iam-roles-policies](10-iam-roles-policies) | Managed Policy, Lambda Role, EC2 Role, Instance Profile |
| [11-step-functions-lambda](11-step-functions-lambda) | State Machine, Lambda Functions, IAM Roles |
| [12-s3-replication](12-s3-replication) | S3 Buckets, Cross-Region Replication, Replication IAM Role, Bucket Policies |
| [13-dynamodb-global-tables](13-dynamodb-global-tables) | DynamoDB Global Table, Cross-Region Replication, IAM Role, Global Secondary Indexes |
| [14-acm-route53-certificate](14-acm-route53-certificate) | ACM Certificate, Route 53 DNS Validation, Subject Alternative Names |
| [15-vpc-subnets-route-tables-igw-nat](15-vpc-subnets-route-tables-igw-nat) | VPC, Public/Private Subnets, Route Tables, Internet Gateway, Optional NAT Gateway |
