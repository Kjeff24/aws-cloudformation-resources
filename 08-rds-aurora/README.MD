# 08 - RDS Aurora

This scenario builds an Aurora MySQL cluster with a subnet group, cluster parameter group, and a single DB instance. The cluster is deployed into private subnets and is not publicly accessible.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| DB Subnet Group | `AWS::RDS::DBSubnetGroup` | Defines which private subnets the cluster can deploy into |
| Cluster Parameter Group | `AWS::RDS::DBClusterParameterGroup` | Configures cluster-level settings like charset and timezone |
| Aurora Cluster | `AWS::RDS::DBCluster` | The Aurora MySQL cluster with encryption enabled |
| Aurora Instance | `AWS::RDS::DBInstance` | A single writer instance attached to the cluster |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `PrivateSubnet1Id` | — | ID of the first private subnet |
| `PrivateSubnet2Id` | — | ID of the second private subnet |
| `VpcSecurityGroupId` | — | Security group controlling inbound access to the cluster |
| `DBMasterUsername` | `admin` | Master username for the cluster |
| `DBMasterPassword` | — | Master password, minimum 8 characters (hidden with NoEcho) |
| `DBInstanceClass` | `db.t3.medium` | Instance size for the Aurora DB instance |

## Concepts Covered

**Cluster vs instance** — Aurora separates the cluster from the instance. The `AWS::RDS::DBCluster` holds the configuration, storage, and endpoints. The `AWS::RDS::DBInstance` is the compute node attached to it. You can add read replicas by adding more instances to the same cluster.

**Writer and reader endpoints** — Aurora automatically provides two endpoints:
- `Endpoint.Address` — always routes to the current writer instance
- `ReadEndpoint.Address` — load balances across all read replicas

Applications should use the writer endpoint for writes and the reader endpoint for read-heavy queries.

**NoEcho** — The `DBMasterPassword` parameter uses `NoEcho: true`. This prevents the value from appearing in CloudFormation console outputs, stack events, or CLI responses. Always use `NoEcho` for secrets passed as parameters.

**StorageEncrypted** — Setting `StorageEncrypted: true` enables encryption at rest using AWS KMS. This cannot be changed after the cluster is created.

**DeletionProtection** — Set to `false` here for ease of practice. In production, set this to `true` to prevent accidental deletion via CloudFormation or the console.

**Subnet group requirement** — Aurora requires subnets in at least two availability zones. The subnet group tells Aurora which AZs are available for placing the cluster and instances.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name rds-aurora \
  --parameter-overrides \
    EnvironmentName=dev \
    PrivateSubnet1Id=<subnet-id-az1> \
    PrivateSubnet2Id=<subnet-id-az2> \
    VpcSecurityGroupId=<sg-id> \
    DBMasterUsername=admin \
    DBMasterPassword=<your-password>
```

> Aurora clusters take several minutes to become available after deployment.

## Destroy

```bash
aws cloudformation delete-stack --stack-name rds-aurora
aws cloudformation wait stack-delete-complete --stack-name rds-aurora
```

> Aurora clusters with `DeletionProtection: true` must have deletion protection disabled before the stack can be deleted.
