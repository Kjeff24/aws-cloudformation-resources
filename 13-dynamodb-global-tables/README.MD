# 13 - DynamoDB Global Tables

This scenario creates a DynamoDB Global Table with active-active replication across two regions for low-latency access and disaster recovery.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| Global Table | `AWS::DynamoDB::GlobalTable` | Creates a table replicated across the current region and a backup region |
| Replication Role | `AWS::IAM::Role` | Role and permissions for global table replication operations |
| OwnerIndex | Global Secondary Index | Enables query access by `sk` |
| TypeIndex | Global Secondary Index | Enables query access by `type` |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `DynamoDBGlobalTable` | `dynamodb-global-table` | DynamoDB global table name |
| `BackupRegion` | `eu-west-1` | Backup region for cross-region replication |

## Outputs

| Output | Description |
|---|---|
| `GlobalTableName` | Name of the created DynamoDB global table |
| `BackupRegionName` | Backup region configured for replication |

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name dynamodb-global-table \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1
```

With parameter overrides:

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name dynamodb-global-table \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1 \
  --parameter-overrides DynamoDBGlobalTable=my-global-table BackupRegion=eu-west-1
```

## Verify

```bash
aws dynamodb describe-table \
  --table-name dynamodb-global-table \
  --region eu-central-1

aws dynamodb describe-table \
  --table-name dynamodb-global-table \
  --region eu-west-1
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name dynamodb-global-table --region eu-central-1
```

> Deleting the stack removes the global table and all replicas created by this template.
