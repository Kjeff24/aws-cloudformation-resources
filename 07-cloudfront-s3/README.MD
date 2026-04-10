# 07 - CloudFront and S3

This scenario builds a static website hosting setup using a private S3 bucket as the origin and a CloudFront distribution as the public-facing layer. All traffic is served over HTTPS and access to the bucket is locked down to CloudFront only.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| S3 Bucket | `AWS::S3::Bucket` | Stores static website files with all public access blocked |
| S3 Bucket Policy | `AWS::S3::BucketPolicy` | Grants CloudFront OAC permission to read objects |
| CloudFront OAC | `AWS::CloudFront::OriginAccessControl` | Authenticates CloudFront requests to the private S3 bucket |
| CloudFront Distribution | `AWS::CloudFront::Distribution` | Serves content globally over HTTPS with caching |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `BucketNamePrefix` | `cf-static-site` | Prefix for the S3 bucket name |

## Concepts Covered

**Origin Access Control (OAC)** — OAC is the modern way to let CloudFront access a private S3 bucket. It replaces the older Origin Access Identity (OAI). With OAC, CloudFront signs requests to S3 using SigV4, and the bucket policy restricts access to only the specific CloudFront distribution via `AWS:SourceArn`.

**All public access blocked** — The bucket has `BlockPublicAcls`, `BlockPublicPolicy`, `IgnorePublicAcls`, and `RestrictPublicBuckets` all set to `true`. Users cannot reach the bucket directly — all requests must go through CloudFront.

**ViewerProtocolPolicy: redirect-to-https** — Any HTTP request to the CloudFront distribution is automatically redirected to HTTPS. This enforces encryption in transit without requiring the user to type `https://`.

**CachePolicyId** — The value `658327ea-f89d-4fab-a63d-7e88639e58f6` is the AWS-managed `CachingOptimized` policy. It caches based on the path and is recommended for S3 static site origins.

**SPA error handling** — The `CustomErrorResponses` block maps 403 and 404 errors back to `index.html` with a 200 response. This is the standard pattern for single-page applications where client-side routing handles paths that do not exist as actual S3 objects.

**RegionalDomainName** — The origin uses `StaticSiteBucket.RegionalDomainName` instead of `StaticSiteBucket.DomainName`. The regional endpoint is required when using OAC to avoid redirect issues during bucket creation propagation.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name cloudfront-s3 \
  --parameter-overrides EnvironmentName=dev
```

> CloudFront distributions take 5–10 minutes to deploy as changes propagate to edge locations globally.

## Upload and Test

After deploying, upload a file to the bucket and access it through CloudFront:

```bash
echo "<h1>Hello from CloudFront</h1>" > index.html

aws s3 cp index.html s3://<BucketName from outputs>/index.html

curl https://<CloudFrontDomainName from outputs>
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name cloudfront-s3
aws cloudformation wait stack-delete-complete --stack-name cloudfront-s3
```

> If the bucket has objects, empty it first:
> ```bash
> aws s3 rm s3://<BucketName> --recursive
> ```
