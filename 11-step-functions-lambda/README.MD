# 11 - Step Functions and Lambda

This scenario builds a Step Functions state machine that orchestrates two Lambda functions in sequence — a validate step and a process step — with error handling at each stage.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| Lambda Execution Role | `AWS::IAM::Role` | Grants both Lambda functions permission to write CloudWatch logs |
| Validate Function | `AWS::Lambda::Function` | First step — validates the input payload |
| Process Function | `AWS::Lambda::Function` | Second step — processes the validated payload |
| State Machine Role | `AWS::IAM::Role` | Grants Step Functions permission to invoke both Lambda functions |
| State Machine | `AWS::StepFunctions::StateMachine` | Orchestrates the workflow with success and failure states |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |

## State Machine Flow

```
StartAt: ValidateOrder
    │
    ▼
ValidateOrder (Task) ──error──► OrderFailed (Fail)
    │
    ▼
ProcessOrder (Task) ───error──► OrderFailed (Fail)
    │
    ▼
OrderSucceeded (Succeed)
```

## Concepts Covered

**STANDARD vs EXPRESS state machines** — `STANDARD` machines support long-running workflows up to 1 year, charge per state transition, and guarantee exactly-once execution. `EXPRESS` machines are for high-volume short-duration workflows, charge per duration, and support at-least-once execution. This template uses STANDARD.

**Task state** — A `Task` state invokes a resource (Lambda, ECS, SNS, etc.) and waits for it to complete. The `Resource` field takes the ARN of the Lambda function. The output of each task becomes the input to the next state.

**Catch block** — Each task has a `Catch` that listens for `States.ALL` (any error). If the Lambda raises an exception, the state machine transitions to `OrderFailed` instead of crashing silently. This is the Step Functions equivalent of a try/catch.

**Succeed and Fail states** — `Succeed` marks the execution as successful and terminates it. `Fail` marks the execution as failed with a custom `Error` and `Cause` string visible in the execution history.

**State machine role** — The `StateMachineRole` uses an inline policy scoped to only the two Lambda ARNs it needs to invoke. This is more restrictive than attaching a broad Lambda policy and follows least-privilege principles.

**Definition as YAML** — The `Definition` property accepts the state machine ASL (Amazon States Language) directly as a YAML object in CloudFormation. This keeps the workflow definition in the same file as the infrastructure, avoiding the need for a separate JSON file.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name step-functions-lambda \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides EnvironmentName=dev
```

## Test the Workflow

Start an execution with a valid payload:

```bash
aws stepfunctions start-execution \
  --state-machine-arn <StateMachineArn from outputs> \
  --input '{"orderId": "order-123", "amount": 99.99}'
```

Start an execution that triggers the error path (missing orderId):

```bash
aws stepfunctions start-execution \
  --state-machine-arn <StateMachineArn from outputs> \
  --input '{"amount": 99.99}'
```

List recent executions:

```bash
aws stepfunctions list-executions \
  --state-machine-arn <StateMachineArn from outputs>
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name step-functions-lambda
aws cloudformation wait stack-delete-complete --stack-name step-functions-lambda
```
