# 02 - Lambda and DynamoDB

This scenario is about connecting serverless resources with the right permissions.

## What This Template Teaches

### Lambda Function

The Lambda function is the compute layer. It runs code without managing servers.

In this template, notice:

- The runtime is parameterized.
- The handler points to the function entry point.
- The function gets an environment variable named `TABLE_NAME`.

For the exam, Lambda often appears in questions about permissions, environment variables, timeouts, or event-driven design.

### DynamoDB Table

The table stores data without provisioning capacity because it uses on-demand billing.

Important concepts here:

- `BillingMode: PAY_PER_REQUEST` means you do not manage read/write capacity.
- `KeySchema` defines the partition key.
- `AttributeDefinitions` describes the key type.
- `SSESpecification` turns on encryption at rest.

Know the difference between table definition, capacity mode, and key design.

### IAM Role

Lambda needs an execution role to call other AWS services and to write logs.

This template includes:

- A trust policy that allows Lambda to assume the role.
- The AWS managed policy for basic Lambda logging.
- An inline policy for DynamoDB access.

This is a common exam theme: give the function only the permissions it needs, not broad access.

### Intrinsic Functions Used Here

- `Ref` passes the table name into the environment and resolves parameter values.
- `Fn::GetAtt` gets the table ARN and the function ARN.

## What To Practice

1. Change the runtime and inspect how the template still keeps the same architecture.
2. Remove one DynamoDB action from the role and reason about what the function can no longer do.
3. Add an environment variable and think about when configuration belongs in code versus in CloudFormation.
4. Compare the execution role with the resource ARN to understand least privilege.

## Exam Angle

If the question asks for a function to read or write DynamoDB, focus on three things:

- The function's execution role.
- The DynamoDB table ARN.
- Environment variables or configuration values needed by the code.

If the question mentions logging failures, check that the Lambda role includes the basic execution policy.