# 01 - Basics

This scenario is designed to teach the CloudFormation building blocks you will see repeatedly on the exam.

## What This Template Teaches

### Parameters

Parameters let you make a template reusable. In this template:

- `EnvironmentName` lets you switch between `dev`, `test`, and `prod`.
- `BucketNamePrefix` lets you control the bucket name without editing the template.
- `EnableVersioning` turns versioning on or off.

Think of parameters as template inputs. If the same infrastructure should work in more than one environment, parameters are the first tool to consider.

### Mappings

Mappings are like a static dictionary in the template. Here, `EnvironmentMap` chooses an instance type based on the environment.

Why mappings matter:

- They avoid hardcoding values directly in resource definitions.
- They are useful for environment-specific or region-specific values.
- They are a common exam topic when the question asks for a built-in lookup table.

In this template, `Fn::FindInMap` retrieves the instance type for the selected environment.

### Conditions

Conditions control whether CloudFormation should apply a setting or create a resource.

This template uses:

- `VersioningEnabled` to decide whether the bucket should have versioning enabled.
- `IsProd` as an example of a deployment-time environment check.

Use conditions when a feature is optional or when prod should behave differently from dev/test.

### Outputs

Outputs are values returned by the stack after deployment.

In this example, outputs let you quickly verify:

- The bucket name that was created.
- The bucket ARN.
- The mapping-selected instance type.

Outputs are especially helpful when a later stack, script, or human needs a stack result.

### Pseudo Parameters

Pseudo parameters are AWS-provided values that you do not define yourself.

This template uses:

- `AWS::AccountId`
- `AWS::Region`

These values make the bucket name unique and automatically adapt to the account and region where the stack is deployed.

### Intrinsic Functions Used Here

- `Ref` returns a parameter value or resource name.
- `Fn::Sub` builds the bucket name and policy ARN string.
- `Fn::If` switches the versioning status.
- `Fn::FindInMap` returns the instance type from the mapping.
- `Fn::GetAtt` returns the bucket ARN.

## What To Practice

1. Change `EnvironmentName` and observe the output and mapping result.
2. Toggle `EnableVersioning` and see how the bucket configuration changes.
3. Change `BucketNamePrefix` and watch how `Fn::Sub` rebuilds the bucket name.
4. Compare the template sections to the deployed stack in the AWS console.

## Exam Angle

If a question says “use one template for multiple environments,” parameters and mappings are strong candidates.

If it says “create something only when a condition is met,” use a condition.

If it asks for a value from an existing resource or stack output, think `Ref`, `Fn::GetAtt`, or Outputs.