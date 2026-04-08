# 05 - SNS and SQS

This scenario builds a fan-out messaging pattern using an SNS topic and an SQS queue. A message published to the SNS topic is automatically delivered to the subscribed SQS queue.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| SNS Topic | `AWS::SNS::Topic` | Receives published messages and fans them out to subscribers |
| SQS Queue | `AWS::SQS::Queue` | Holds messages delivered from the SNS topic |
| SQS Queue Policy | `AWS::SQS::QueuePolicy` | Grants SNS permission to send messages to the queue |
| SNS Subscription | `AWS::SNS::Subscription` | Subscribes the SQS queue to the SNS topic |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `TopicName` | `practice-topic` | Base name for the SNS topic |
| `QueueName` | `practice-queue` | Base name for the SQS queue |
| `MessageRetentionSeconds` | `345600` | How long messages stay in the queue (default 4 days) |

## Concepts Covered

**Fan-out pattern** — One SNS topic can have multiple subscribers (SQS queues, Lambda functions, HTTP endpoints). Publishing a single message to the topic delivers it to all subscribers simultaneously. This decouples the producer from the consumers.

**SQS queue policy** — SQS queues do not automatically trust SNS. You must attach a `AWS::SQS::QueuePolicy` that explicitly allows `sqs:SendMessage` from the SNS service. The `Condition` block with `aws:SourceArn` restricts access to only this specific topic, preventing other SNS topics from writing to the queue.

**Subscription protocol** — The `AWS::SNS::Subscription` uses `Protocol: sqs` and sets the `Endpoint` to the queue ARN. SNS wraps the original message in a JSON envelope before delivering it to SQS.

**VisibilityTimeout** — When a consumer reads a message from SQS, the message becomes invisible to other consumers for the duration of the visibility timeout (30 seconds here). If the consumer does not delete the message in time, it reappears in the queue for reprocessing.

**MessageRetentionPeriod** — Messages not consumed within this window are automatically deleted. The default is 4 days (345600 seconds). The maximum is 14 days.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name sns-sqs \
  --parameter-overrides EnvironmentName=dev
```

## Test the Fan-out

After deploying, publish a test message to the topic:

```bash
aws sns publish \
  --topic-arn <SNSTopicArn from outputs> \
  --message "hello from sns"
```

Then read it from the queue:

```bash
aws sqs receive-message --queue-url <SQSQueueUrl from outputs>
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name sns-sqs
aws cloudformation wait stack-delete-complete --stack-name sns-sqs
```
