# 10 - IAM Roles and Policies

This scenario builds IAM managed policies and roles demonstrating least-privilege access patterns for Lambda and EC2, including an instance profile for EC2 role assignment.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| S3 Read Policy | `AWS::IAM::ManagedPolicy` | Custom policy granting read-only access to a specific S3 bucket |
| Lambda Execution Role | `AWS::IAM::Role` | Role for Lambda with S3 read access and CloudWatch log permissions |
| EC2 S3 Role | `AWS::IAM::Role` | Role for EC2 instances with S3 read access |
| EC2 Instance Profile | `AWS::IAM::InstanceProfile` | Wrapper that lets EC2 instances assume the EC2 S3 role |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `S3BucketArn` | — | ARN of the S3 bucket the policies will grant access to |

## Concepts Covered

**Least-privilege access** — The `S3ReadPolicy` grants only `s3:GetObject` and `s3:ListBucket` on a specific bucket ARN and its objects. Avoid using wildcards like `s3:*` or `arn:aws:s3:::*` unless absolutely necessary.

**Resource scoping** — The policy targets two resources: the bucket itself (`S3BucketArn`) for `ListBucket`, and all objects inside it (`S3BucketArn/*`) for `GetObject`. Both are needed because `ListBucket` operates on the bucket while `GetObject` operates on objects.

**Trust policy (AssumeRolePolicyDocument)** — Every IAM role has a trust policy that defines who can assume it. Lambda uses `Principal: Service: lambda.amazonaws.com` and EC2 uses `Principal: Service: ec2.amazonaws.com`. These are separate from the permission policies that define what the role can do.

**Reusing managed policies** — Both `LambdaExecutionRole` and `EC2S3Role` reference the same `S3ReadPolicy`. This avoids duplicating the policy document and means any update to the policy applies to both roles automatically.

**Instance profile** — EC2 instances cannot directly assume an IAM role. They require an `AWS::IAM::InstanceProfile` which wraps the role. When launching an EC2 instance, you specify the instance profile name, not the role name. Lambda and other services do not need this wrapper.

**AWSLambdaBasicExecutionRole** — This is an AWS-managed policy that grants permission to create log groups, log streams, and put log events in CloudWatch. It is the minimum policy every Lambda function needs to write logs.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name iam-roles-policies \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    EnvironmentName=dev \
    S3BucketArn=arn:aws:s3:::your-bucket-name
```

> `CAPABILITY_NAMED_IAM` is required whenever a template creates IAM resources with explicit names.

## Verify the Policies

Check what policies are attached to the Lambda role:

```bash
aws iam list-attached-role-policies \
  --role-name dev-lambda-s3-role
```

Simulate whether the Lambda role can read from the bucket:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn <LambdaExecutionRoleArn from outputs> \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::your-bucket-name/test.txt
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name iam-roles-policies
aws cloudformation wait stack-delete-complete --stack-name iam-roles-policies
```
