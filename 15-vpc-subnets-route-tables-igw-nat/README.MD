# 15 - VPC, Subnets, Route Tables, Internet Gateway, and Optional NAT

This scenario builds a reusable VPC network baseline with two public subnets and two private subnets across two Availability Zones. Public subnets route to an Internet Gateway, and private subnets can optionally route outbound traffic through a NAT Gateway.

## What Gets Created

| Resource Group | Resources |
|---|---|
| Core network | VPC, Internet Gateway, VPC Gateway Attachment |
| Subnets | PublicSubnet1, PublicSubnet2, PrivateSubnet1, PrivateSubnet2 |
| Public routing | PublicRouteTable, default route to Internet Gateway, subnet associations |
| Private routing | PrivateRouteTable, private subnet associations |
| Optional egress | Elastic IP, NAT Gateway, private default route via NAT (controlled by parameter) |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `VpcCidr` | `10.0.0.0/16` | CIDR block for the VPC |
| `PublicSubnet1Cidr` | `10.0.1.0/24` | CIDR for public subnet 1 |
| `PublicSubnet2Cidr` | `10.0.2.0/24` | CIDR for public subnet 2 |
| `PrivateSubnet1Cidr` | `10.0.11.0/24` | CIDR for private subnet 1 |
| `PrivateSubnet2Cidr` | `10.0.12.0/24` | CIDR for private subnet 2 |
| `AvailabilityZone1` | n/a | First AZ for subnet placement |
| `AvailabilityZone2` | n/a | Second AZ for subnet placement |
| `EnableNatGateway` | `true` | Whether NAT resources are created |

## Notes

- Public subnets have `MapPublicIpOnLaunch` enabled.
- Private subnets do not receive public IPs.
- NAT resources are created only when `EnableNatGateway=true`.
- With NAT disabled, private subnets will not have a default internet egress route.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name vpc-networking-baseline \
  --region eu-central-1 \
  --parameter-overrides \
    AvailabilityZone1=eu-central-1a \
    AvailabilityZone2=eu-central-1b \
    EnableNatGateway=true
```

## Outputs

The stack exports:

- VPC ID
- Internet Gateway ID
- Public and private subnet IDs
- Public and private route table IDs
- NAT Gateway ID (only when enabled)

## Destroy

```bash
aws cloudformation delete-stack --stack-name vpc-networking-baseline --region eu-central-1
```
