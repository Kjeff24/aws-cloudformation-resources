# 12 - S3 Cross-Region Replication

This scenario builds a disaster recovery setup using S3 cross-region replication. A primary bucket in one region automatically replicates objects to a backup bucket in another region. Staging buckets are also provisioned in each region for temporary file handling.

## What Gets Created

Resources are condition-gated — deploy the same template in each region and only the relevant resources are created.

### Primary Region (eu-central-1)

| Resource | Type | Purpose |
|---|---|---|
| Primary Bucket | `AWS::S3::Bucket` | Source bucket with versioning and replication enabled |
| Primary Staging Bucket | `AWS::S3::Bucket` | Temporary staging area in the primary region |
| Primary Bucket Policy | `AWS::S3::BucketPolicy` | Allows put, get, and delete on the primary bucket |
| Primary Staging Bucket Policy | `AWS::S3::BucketPolicy` | Allows put, get, and delete on the primary staging bucket |
| Replication Role | `AWS::IAM::Role` | Grants S3 permission to read from primary and write to backup |

### Backup Region (eu-west-1)

| Resource | Type | Purpose |
|---|---|---|
| Backup Bucket | `AWS::S3::Bucket` | Replication destination with versioning enabled |
| Backup Staging Bucket | `AWS::S3::Bucket` | Temporary staging area in the backup region |
| Backup Bucket Policy | `AWS::S3::BucketPolicy` | Allows put, get, and delete on the backup bucket |
| Backup Staging Bucket Policy | `AWS::S3::BucketPolicy` | Allows put, get, and delete on the backup staging bucket |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `PrimaryBucket` | `photo-blog-app-primary-bucket-24` | Name of the primary bucket |
| `BackupBucket` | `photo-blog-app-backup-bucket-24` | Name of the backup bucket |
| `PrimaryStagingBucket` | `photo-blog-app-primary-staging-bucket-24` | Name of the primary staging bucket |
| `BackupStagingBucket` | `photo-blog-app-backup-staging-bucket-24` | Name of the backup staging bucket |
| `PrimaryRegion` | `eu-central-1` | Region where the primary bucket is deployed |
| `BackupRegion` | `eu-west-1` | Region where the backup bucket is deployed |

## Concepts Covered

**Condition-gated resources** — The same template is deployed twice, once per region. `IsPrimaryRegion` and `IsBackupRegion` conditions compare `AWS::Region` against the parameter values to determine which resources to create. This avoids maintaining two separate templates.

**Versioning requirement** — S3 replication requires versioning to be enabled on both the source and destination buckets. Without versioning, CloudFormation will reject the replication configuration.

**Replication IAM role** — The `S3ReplicationRole` is assumed by the S3 service (`s3.amazonaws.com`), not by a user or application. The inline policy grants two separate permission sets:
- Read permissions on the source bucket (GetObjectVersion, ListBucket)
- Write permissions on the destination bucket (ReplicateObject, ReplicateDelete)

**DeleteMarkerReplication** — Setting `Status: Enabled` on `DeleteMarkerReplication` means that when an object is deleted in the primary bucket, the delete marker is also replicated to the backup. Without this, deletions in the primary are not reflected in the backup.

**Replication filter with empty prefix** — `Filter: Prefix: ''` means all objects in the bucket are replicated. You can narrow this to a specific prefix (e.g. `uploads/`) to replicate only a subset of objects.

**Deployment order** — The backup bucket must exist before you deploy the primary region stack, because the replication configuration references the backup bucket ARN. Always deploy the backup region first.

## Deploy

**Step 1 — Deploy backup region first:**

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name s3-replication-backup \
  --capabilities CAPABILITY_IAM \
  --region eu-west-1
```

**Step 2 — Deploy primary region:**

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name s3-replication-primary \
  --capabilities CAPABILITY_IAM \
  --region eu-central-1
```

## Test Replication

Upload an object to the primary bucket and verify it appears in the backup:

```bash
echo "test" > test.txt

aws s3 cp test.txt s3://photo-blog-app-primary-bucket-24/ --region eu-central-1

aws s3 ls s3://photo-blog-app-backup-bucket-24/ --region eu-west-1
```

> Replication is asynchronous — it may take a few seconds to a minute for objects to appear in the backup bucket.

## Destroy

```bash
aws cloudformation delete-stack --stack-name s3-replication-primary --region eu-central-1
aws cloudformation delete-stack --stack-name s3-replication-backup --region eu-west-1
```

> Empty all buckets before deleting the stacks:
> ```bash
> aws s3 rm s3://photo-blog-app-primary-bucket-24 --recursive --region eu-central-1
> aws s3 rm s3://photo-blog-app-backup-bucket-24 --recursive --region eu-west-1
> ```
