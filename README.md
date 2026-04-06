# CloudFormation Practice Kit

This workspace is a study guide for AWS CloudFormation aimed at AWS Developer Associate preparation. It is organized into small scenarios so you can learn one concept at a time and connect the template syntax to what happens in AWS.

## How To Study

1. Read the concept explanation in the scenario README.
2. Open the matching `template.yml` file and identify the sections: `Parameters`, `Mappings`, `Conditions`, `Resources`, and `Outputs`.
3. Change one thing at a time, then deploy the stack in a sandbox account.
4. Observe how CloudFormation behaves during create, update, and delete operations.
5. Repeat the same scenario with different parameter values so you can see how templates become reusable.

## Template Structure You Should Know

### Parameters

Parameters make a template reusable. Instead of hardcoding values like an environment name, runtime, or bucket prefix, you can pass them in at deploy time.

Use parameters when:

- The same template should work in dev, test, and prod.
- You want the person deploying the stack to choose a value.
- You need to enforce allowed values or patterns.

In the exam, parameters are often the answer when a template should be flexible without changing the template code.

### Mappings

Mappings are static lookup tables inside the template. They let you return one value based on another value, such as a different instance type for each environment.

Use mappings when:

- You need a fixed set of environment-specific values.
- The value depends on region, environment, or account type.
- You do not want the user to type the value manually.

Mappings are common for choosing sizes, AMIs, or region-specific settings.

### Conditions

Conditions let a template create or configure resources only when a rule is true. They are useful for optional features and environment-specific behavior.

Use conditions when:

- A resource should exist only in prod.
- A property should be set only when a feature is enabled.
- You want one template to support multiple deployment modes.

### Resources

Resources are the actual AWS objects CloudFormation creates, such as S3 buckets, Lambda functions, IAM roles, and API Gateway methods.

For exam prep, pay attention to:

- Which resource depends on another resource.
- Which properties are mutable versus replacements.
- Which resources need IAM permissions.

### Outputs

Outputs export useful values from a stack, such as a bucket name, function ARN, or API URL.

Use outputs when:

- You want to confirm the deployment result.
- Another stack or person needs a reference value.
- You want to expose a connection point between templates.

### Intrinsic Functions

Intrinsic functions are built-in CloudFormation functions for referencing values and constructing strings.

Important ones for the exam:

- `Ref` returns a parameter value or resource identifier.
- `Fn::GetAtt` returns an attribute from a resource, such as an ARN.
- `Fn::Sub` performs string substitution.
- `Fn::Join` concatenates values into a string.
- `Fn::FindInMap` looks up a value in a mapping.
- `Fn::If` chooses between two values based on a condition.

### Pseudo Parameters

Pseudo parameters are built-in AWS values like `AWS::Region`, `AWS::AccountId`, and `AWS::StackName`.

They are useful when you want a template to adapt automatically to the account and region where it is deployed.

## Scenario Guide

- [01-s3-bucket-policy](01-s3-bucket-policy) teaches the core template sections and the most common intrinsic functions.
- [02-lambda-dynamodb](02-lambda-dynamodb) shows IAM roles, environment variables, and a simple serverless data pattern.
- [03-api-gateway-lambda](03-api-gateway-lambda) shows how API Gateway invokes Lambda through permissions and integration configuration.

## Exam Tips

- Read the question carefully for words like reusable, optional, environment-specific, or least privilege. Those terms usually map to parameters, conditions, mappings, or IAM.
- If you need one template to support multiple environments, look for parameterization instead of hardcoding.
- If a resource must exist only sometimes, a condition is usually the right tool.
- If the question asks for a value from another resource, think `Ref` or `Fn::GetAtt`.
- If the question asks for a simple API or Lambda setup, focus on permissions and dependencies, not just the resource types.

## Safety Note

These templates are intentionally small. If you deploy them, use a dedicated test account or sandbox and remove resources when finished to avoid charges.