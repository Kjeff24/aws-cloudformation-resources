# 09 - Cognito User Pool

This scenario builds a Cognito User Pool with an app client and a hosted UI domain, enabling OAuth2 authorization code flow for user authentication.

## What Gets Created

| Resource | Type | Purpose |
|---|---|---|
| User Pool | `AWS::Cognito::UserPool` | Manages user identities with email sign-in and password policy |
| User Pool Client | `AWS::Cognito::UserPoolClient` | App client that enables OAuth2 authorization code flow |
| User Pool Domain | `AWS::Cognito::UserPoolDomain` | Provides a hosted UI for sign-in without building a custom login page |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `EnvironmentName` | `dev` | Tags all resources and is used in resource names |
| `UserPoolName` | `practice-user-pool` | Base name for the User Pool |
| `CallbackUrl` | `https://localhost:3000/callback` | URL Cognito redirects to after successful sign-in |
| `LogoutUrl` | `https://localhost:3000/logout` | URL Cognito redirects to after sign-out |
| `DomainPrefix` | `practice-auth` | Globally unique prefix for the hosted UI domain |

## Concepts Covered

**UsernameAttributes vs aliases** — Setting `UsernameAttributes: [email]` means users sign in with their email address. Cognito uses the email as the primary identifier instead of a separate username.

**AutoVerifiedAttributes** — Setting `AutoVerifiedAttributes: [email]` tells Cognito to send a verification code to the email address during sign-up. Users must verify their email before they can sign in.

**Authorization code flow** — The app client uses `AllowedOAuthFlows: [code]`. This is the recommended flow for web and mobile apps. After sign-in, Cognito returns a short-lived authorization code which the app exchanges for tokens via a backend call. This keeps tokens out of the browser URL.

**GenerateSecret: false** — Public clients (SPAs, mobile apps) cannot securely store a client secret, so this is set to `false`. Backend clients (server-side apps) should set this to `true`.

**Hosted UI domain** — The `AWS::Cognito::UserPoolDomain` creates a Cognito-managed domain at `https://<prefix>.auth.<region>.amazoncognito.com`. This gives you a ready-made login page without building one. The domain prefix must be globally unique across all AWS accounts.

**HostedUiLoginUrl output** — The output constructs the full login URL using `!Sub` with the domain, client ID, scopes, and callback URL. Copy this URL into a browser after deployment to test the sign-in flow.

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yml \
  --stack-name cognito-userpool \
  --parameter-overrides \
    EnvironmentName=dev \
    DomainPrefix=<your-unique-prefix> \
    CallbackUrl=https://localhost:3000/callback \
    LogoutUrl=https://localhost:3000/logout
```

## Test the Hosted UI

After deploying, grab the `HostedUiLoginUrl` from the stack outputs and open it in a browser:

```bash
aws cloudformation describe-stacks \
  --stack-name cognito-userpool \
  --query 'Stacks[0].Outputs'
```

## Destroy

```bash
aws cloudformation delete-stack --stack-name cognito-userpool
aws cloudformation wait stack-delete-complete --stack-name cognito-userpool
```
