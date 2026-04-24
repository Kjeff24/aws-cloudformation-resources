# 14 - ACM Certificate with Route 53 DNS Validation

This scenario requests an ACM certificate and validates it through Route 53 DNS records managed by CloudFormation.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| Certificate | `AWS::CertificateManager::Certificate` | Requests a public ACM certificate with DNS validation |

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `DomainName` | String | Primary FQDN for the certificate, typically root domain (e.g., `photoblog.com`) |
| `HostedZoneId` | String | Route 53 hosted zone ID where validation records are created |
| `AdditionalDomainNames` | CommaDelimitedList | Optional SAN names, including wildcard and deeper wildcard domains |

## Notes on Domain Coverage

- `photoblog.com` covers only the root domain.
- `*.photoblog.com` covers one-level subdomains only (for example `api.photoblog.com`).
- Add each additional wildcard level explicitly using SANs (for example `*.api.photoblog.com`).

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name acm-certificate-route53 \
  --region us-east-1 \
  --parameter-overrides \
    DomainName=photoblog.com \
    HostedZoneId=Z1234567890ABC \
    AdditionalDomainNames="*.photoblog.com,*.api.photoblog.com"
```

## Outputs

| Output | Description |
|---|---|
| `CertificateArn` | ARN of the created ACM certificate |

## Destroy

```bash
aws cloudformation delete-stack --stack-name acm-certificate-route53 --region us-east-1
```
