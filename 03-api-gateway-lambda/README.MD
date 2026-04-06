# 03 - API Gateway and Lambda

This scenario demonstrates a common serverless pattern: API Gateway invokes Lambda through a permission and integration setup.

## What This Template Teaches

### API Gateway Rest API

The REST API is the front door for HTTP requests.

In this template, `HelloApi` creates the API, while `HelloResource` adds the `/hello` path.

Things to notice:

- Resources represent URI paths.
- Methods represent HTTP verbs such as GET or POST.
- A deployment is required before the API becomes callable.

### Lambda Integration

API Gateway uses a Lambda proxy integration here.

That means:

- API Gateway forwards the request to Lambda.
- Lambda returns a response shaped like HTTP output.
- The integration URI must point to the Lambda function ARN.

This pattern is common on the exam because it tests both routing and permissions.

### Lambda Permission

`AWS::Lambda::Permission` allows API Gateway to invoke the function.

Without this permission, the API exists but the invocation fails.

This is a key exam lesson: creating the service is not enough. You must also authorize the caller.

### Deployment and Stage

`AWS::ApiGateway::Deployment` publishes the API configuration to a stage.

In this template, the stage is `prod`, and the output builds a full invoke URL.

This is important because API Gateway changes do not become active until a deployment occurs.

## What To Practice

1. Change the resource path and update the output URL.
2. Remove the Lambda permission and reason about the failure mode.
3. Modify the deployment stage and observe the invoke URL change.
4. Compare the method, integration, and permission resources to understand how API Gateway and Lambda connect.

## Exam Angle

If the question asks how to expose Lambda over HTTP, look for:

- API Gateway as the front door.
- A Lambda integration.
- Permission for API Gateway to invoke Lambda.
- A deployment stage so the API is reachable.

If you remember nothing else, remember that integration and permission are separate concerns.