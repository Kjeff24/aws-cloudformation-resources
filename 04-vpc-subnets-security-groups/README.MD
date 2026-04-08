# 04 - VPC, Subnets, and Security Groups

This scenario builds a foundational network layer using a VPC with public and private subnets spread across two availability zones, an internet gateway, route tables, and security groups.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| VPC | `AWS::EC2::VPC` | Isolated network with a configurable CIDR block |
| Internet Gateway | `AWS::EC2::InternetGateway` | Allows outbound and inbound internet traffic for public subnets |
| IGW Attachment | `AWS::EC2::VPCGatewayAttachment` | Attaches the internet gateway to the VPC |
| Public Subnet 1 | `AWS::EC2::Subnet` | Public subnet in AZ1, assigns public IPs on launch |
| Public Subnet 2 | `AWS::EC2::Subnet` | Public subnet in AZ2, assigns public IPs on launch |
| Private Subnet 1 | `AWS::EC2::Subnet` | Private subnet in AZ1, no public IP assignment |
| Private Subnet 2 | `AWS::EC2::Subnet` | Private subnet in AZ2, no public IP assignment |
| Public Route Table | `AWS::EC2::RouteTable` | Routes public subnet traffic to the internet gateway |
| Private Route Table | `AWS::EC2::RouteTable` | Local routing only, no internet access |
| Public Security Group | `AWS::EC2::SecurityGroup` | Allows inbound HTTP and HTTPS from anywhere |
| Private Security Group | `AWS::EC2::SecurityGroup` | Allows inbound traffic only from the public security group |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `VpcCidr` | `10.0.0.0/16` | CIDR block for the VPC |
| `PublicSubnet1Cidr` | `10.0.1.0/24` | CIDR for public subnet in AZ1 |
| `PublicSubnet2Cidr` | `10.0.2.0/24` | CIDR for public subnet in AZ2 |
| `PrivateSubnet1Cidr` | `10.0.3.0/24` | CIDR for private subnet in AZ1 |
| `PrivateSubnet2Cidr` | `10.0.4.0/24` | CIDR for private subnet in AZ2 |

## Concepts Covered

**Public vs private subnets** — The difference is not the subnet itself but the route table attached to it. A public subnet has a route sending `0.0.0.0/0` traffic to an internet gateway. A private subnet has no such route.

**MapPublicIpOnLaunch** — When set to `true`, any instance launched into the subnet automatically gets a public IP. Public subnets use `true`, private subnets use `false`.

**Internet Gateway attachment** — The internet gateway must be explicitly attached to the VPC via `AWS::EC2::VPCGatewayAttachment`. The `PublicRoute` resource uses `DependsOn: InternetGatewayAttachment` to ensure the attachment exists before the route is created.

**Security group chaining** — The private security group references the public security group as its ingress source using `SourceSecurityGroupId`. This means only resources assigned to the public security group can reach resources in the private security group, regardless of IP address.

**Exported outputs** — All subnet and security group IDs are exported using `Export: Name`. Other stacks can import these values using `Fn::ImportValue` to build on top of this network layer without hardcoding IDs.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name vpc-subnets-sg \
  --parameter-overrides EnvironmentName=dev
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name vpc-subnets-sg
aws cloudformation wait stack-delete-complete --stack-name vpc-subnets-sg
```
