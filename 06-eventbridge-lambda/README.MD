# 06 - EventBridge and Lambda

This scenario builds a scheduled event-driven pattern using an EventBridge rule that triggers a Lambda function on a configurable schedule.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| IAM Role | `AWS::IAM::Role` | Grants the Lambda function permission to write logs to CloudWatch |
| Lambda Function | `AWS::Lambda::Function` | Handles events triggered by the EventBridge rule |
| EventBridge Rule | `AWS::Events::Rule` | Fires on a schedule and targets the Lambda function |
| Lambda Permission | `AWS::Lambda::Permission` | Grants EventBridge permission to invoke the Lambda function |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `FunctionName` | `eventbridge-handler` | Base name for the Lambda function and IAM role |
| `Runtime` | `python3.12` | Lambda runtime — python3.12, python3.11, or nodejs20.x |
| `ScheduleExpression` | `rate(1 hour)` | EventBridge schedule using `rate()` or `cron()` syntax |

## Concepts Covered

**Schedule expressions** — EventBridge supports two formats:
- `rate(1 hour)` — fires every hour
- `cron(0 12 * * ? *)` — fires at 12:00 UTC every day

The `cron()` format follows: `cron(minutes hours day-of-month month day-of-week year)`.

**Lambda permission vs IAM role** — Two separate permission mechanisms are at play here:
- The IAM role (`LambdaExecutionRole`) controls what the Lambda function can do (e.g. write to CloudWatch).
- The `AWS::Lambda::Permission` controls who can invoke the Lambda function. EventBridge needs explicit permission to call `lambda:InvokeFunction`.

Without the `AWS::Lambda::Permission`, EventBridge can create and enable the rule but all invocations will silently fail with an access denied error.

**SourceArn condition** — The `SourceArn` in the Lambda permission is scoped to the specific EventBridge rule ARN. This prevents any other EventBridge rule in the account from invoking the same function unintentionally.

**Inline code with ZipFile** — The `Code.ZipFile` property lets you embed small handler code directly in the template without needing an S3 bucket. This is useful for practice templates but is limited to a single file with no external dependencies.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name eventbridge-lambda \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides EnvironmentName=dev ScheduleExpression="rate(5 minutes)"
```

## Test

Manually trigger the Lambda function to verify it works before waiting for the schedule:

```bash
aws lambda invoke \
  --function-name eventbridge-handler-dev \
  --payload '{}' \
  response.json && cat response.json
```

Check logs in CloudWatch:

```bash
aws logs tail /aws/lambda/eventbridge-handler-dev --follow
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name eventbridge-lambda
aws cloudformation wait stack-delete-complete --stack-name eventbridge-lambda
```
