# Section 18: Cognito and application identity

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 2.1, 1.1, 3.2, 4.1.  
> **Legacy reading:** personal course slides, pages 758–781; 805–826.

## 🆕 What changed in DVA-C03

> Task mapping: 2.1, 1.1, 3.2, 4.1.

No major Cognito-specific change; authorization remains 2.1. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 2.1, 1.1, 3.2, 4.1.

A venue verifies your membership, then issues a ticket for allowed activities. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 2.1, 1.1, 3.2, 4.1.

### User pool

**Signal:** App user directory. Authenticate users, federation, MFA, hosted/managed login; issues JWTs.

### Identity pool

**Signal:** Direct access to AWS resources. Exchange trusted identity for temporary scoped AWS credentials; supports configured authenticated/guest flows.

### ID token

**Signal:** User identity claims. Contains identity claims; validate signature, issuer, expiry and intended audience; access token used for scopes/API authorization as appropriate.

### Access token

**Signal:** OAuth permissions. Authorize resource access based on scopes and claims; do not trust decoded JWT without verification.

### Refresh token

**Signal:** Renew session. Obtain new tokens within validity/configuration; securely store and revoke as applicable.

### Authorization code with PKCE

**Signal:** Public browser client. Avoid embedding app client secret in public frontend; validate state and redirect URI.

### Lambda triggers

**Signal:** Custom auth behavior. Pre-sign-up, post-confirmation, pre-token generation and other triggers have specific event contracts; check supported versions.

### Identity pool role mapping

**Signal:** Role-based direct AWS access. Map claims/groups to least-privilege roles; enforce per-user resource conditions where supported.

### JWT validation

**Signal:** API authorization failure. Check issuer, audience/client ID, expiry, token_use and scopes; distinguish 401 from 403.

### Federation

**Signal:** Social or enterprise login. User pools can federate SAML/OIDC and supported social IdPs; identity pool federation serves AWS credential use cases.

### Unauthenticated identity

**Signal:** Guest access. Only enable if required and grant narrow permissions; never expose private tenant data.

### Server-side authorization

**Signal:** Tenant separation. Verify user belongs to resource tenant; signed tokens establish identity but do not automatically authorize every record.

## 3. Developer deep dive

> Task mapping: 2.1, 1.1, 3.2, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws cognito-idp list-user-pools --max-results 10
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 2.1, 1.1, 3.2, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| App user directory | User pool | Authenticate users, federation, MFA, hosted/managed login; issues JWTs. |
| Direct access to AWS resources | Identity pool | Exchange trusted identity for temporary scoped AWS credentials; supports configured authenticated/guest flows. |
| User identity claims | ID token | Contains identity claims; validate signature, issuer, expiry and intended audience; access token used for scopes/API authorization as appropriate. |
| OAuth permissions | Access token | Authorize resource access based on scopes and claims; do not trust decoded JWT without verification. |
| Renew session | Refresh token | Obtain new tokens within validity/configuration; securely store and revoke as applicable. |
| Public browser client | Authorization code with PKCE | Avoid embedding app client secret in public frontend; validate state and redirect URI. |
| Custom auth behavior | Lambda triggers | Pre-sign-up, post-confirmation, pre-token generation and other triggers have specific event contracts; check supported versions. |
| Role-based direct AWS access | Identity pool role mapping | Map claims/groups to least-privilege roles; enforce per-user resource conditions where supported. |
| API authorization failure | JWT validation | Check issuer, audience/client ID, expiry, token_use and scopes; distinguish 401 from 403. |
| Social or enterprise login | Federation | User pools can federate SAML/OIDC and supported social IdPs; identity pool federation serves AWS credential use cases. |
| Guest access | Unauthenticated identity | Only enable if required and grant narrow permissions; never expose private tenant data. |
| Tenant separation | Server-side authorization | Verify user belongs to resource tenant; signed tokens establish identity but do not automatically authorize every record. |

## 5. Flow diagram

> Task mapping: 2.1, 1.1, 3.2, 4.1.

```mermaid
flowchart LR
    A["User pool"] --> B["Application"] --> C["Identity pool or API"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 2.1, 1.1, 3.2, 4.1.

- **App user directory** → usually **User pool**. Authenticate users, federation, MFA, hosted/managed login; issues JWTs.
- **Direct access to AWS resources** → usually **Identity pool**. Exchange trusted identity for temporary scoped AWS credentials; supports configured authenticated/guest flows.
- **User identity claims** → usually **ID token**. Contains identity claims; validate signature, issuer, expiry and intended audience; access token used for scopes/API authorization as appropriate.
- **OAuth permissions** → usually **Access token**. Authorize resource access based on scopes and claims; do not trust decoded JWT without verification.
- **Renew session** → usually **Refresh token**. Obtain new tokens within validity/configuration; securely store and revoke as applicable.
- **Public browser client** → usually **Authorization code with PKCE**. Avoid embedding app client secret in public frontend; validate state and redirect URI.
- **Custom auth behavior** → usually **Lambda triggers**. Pre-sign-up, post-confirmation, pre-token generation and other triggers have specific event contracts; check supported versions.
- **Role-based direct AWS access** → usually **Identity pool role mapping**. Map claims/groups to least-privilege roles; enforce per-user resource conditions where supported.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 2.1, 1.1, 3.2, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. App user directory

A development team is implementing Cognito and application identity. The specific requirement is **app user directory**. Which mechanism best addresses it?

- A. Access token
- B. JWT validation
- C. User pool
- D. ID token

<details>
<summary>Answer and rationale</summary>

**C. User pool.** Authenticate users, federation, MFA, hosted/managed login; issues JWTs.

- **A** is not the best match here: it addresses oAuth permissions rather than the stated requirement.
- **B** is not the best match here: it addresses aPI authorization failure rather than the stated requirement.
- **D** is not the best match here: it addresses user identity claims rather than the stated requirement.

</details>

### Q2. Direct access to AWS resources

A development team is implementing Cognito and application identity. The specific requirement is **direct access to AWS resources**. Which mechanism best addresses it?

- A. Identity pool
- B. Server-side authorization
- C. JWT validation
- D. Access token

<details>
<summary>Answer and rationale</summary>

**A. Identity pool.** Exchange trusted identity for temporary scoped AWS credentials; supports configured authenticated/guest flows.

- **B** is not the best match here: it addresses tenant separation rather than the stated requirement.
- **C** is not the best match here: it addresses aPI authorization failure rather than the stated requirement.
- **D** is not the best match here: it addresses oAuth permissions rather than the stated requirement.

</details>

### Q3. User identity claims

A development team is implementing Cognito and application identity. The specific requirement is **user identity claims**. Which mechanism best addresses it?

- A. Refresh token
- B. Server-side authorization
- C. Authorization code with PKCE
- D. ID token

<details>
<summary>Answer and rationale</summary>

**D. ID token.** Contains identity claims; validate signature, issuer, expiry and intended audience; access token used for scopes/API authorization as appropriate.

- **A** is not the best match here: it addresses renew session rather than the stated requirement.
- **B** is not the best match here: it addresses tenant separation rather than the stated requirement.
- **C** is not the best match here: it addresses public browser client rather than the stated requirement.

</details>

### Q4. OAuth permissions

A development team is implementing Cognito and application identity. The specific requirement is **oAuth permissions**. Which mechanism best addresses it?

- A. Access token
- B. Server-side authorization
- C. ID token
- D. Refresh token

<details>
<summary>Answer and rationale</summary>

**A. Access token.** Authorize resource access based on scopes and claims; do not trust decoded JWT without verification.

- **B** is not the best match here: it addresses tenant separation rather than the stated requirement.
- **C** is not the best match here: it addresses user identity claims rather than the stated requirement.
- **D** is not the best match here: it addresses renew session rather than the stated requirement.

</details>

### Q5. Renew session

A development team is implementing Cognito and application identity. The specific requirement is **renew session**. Which mechanism best addresses it?

- A. Federation
- B. Unauthenticated identity
- C. Refresh token
- D. Access token

<details>
<summary>Answer and rationale</summary>

**C. Refresh token.** Obtain new tokens within validity/configuration; securely store and revoke as applicable.

- **A** is not the best match here: it addresses social or enterprise login rather than the stated requirement.
- **B** is not the best match here: it addresses guest access rather than the stated requirement.
- **D** is not the best match here: it addresses oAuth permissions rather than the stated requirement.

</details>

### Q6. Public browser client

A development team is implementing Cognito and application identity. The specific requirement is **public browser client**. Which mechanism best addresses it?

- A. User pool
- B. Refresh token
- C. Authorization code with PKCE
- D. Lambda triggers

<details>
<summary>Answer and rationale</summary>

**C. Authorization code with PKCE.** Avoid embedding app client secret in public frontend; validate state and redirect URI.

- **A** is not the best match here: it addresses app user directory rather than the stated requirement.
- **B** is not the best match here: it addresses renew session rather than the stated requirement.
- **D** is not the best match here: it addresses custom auth behavior rather than the stated requirement.

</details>

### Q7. Custom auth behavior

A development team is implementing Cognito and application identity. The specific requirement is **custom auth behavior**. Which mechanism best addresses it?

- A. Lambda triggers
- B. Server-side authorization
- C. Federation
- D. Authorization code with PKCE

<details>
<summary>Answer and rationale</summary>

**A. Lambda triggers.** Pre-sign-up, post-confirmation, pre-token generation and other triggers have specific event contracts; check supported versions.

- **B** is not the best match here: it addresses tenant separation rather than the stated requirement.
- **C** is not the best match here: it addresses social or enterprise login rather than the stated requirement.
- **D** is not the best match here: it addresses public browser client rather than the stated requirement.

</details>

### Q8. Role-based direct AWS access

A development team is implementing Cognito and application identity. The specific requirement is **role-based direct AWS access**. Which mechanism best addresses it?

- A. Federation
- B. Identity pool role mapping
- C. Identity pool
- D. Refresh token

<details>
<summary>Answer and rationale</summary>

**B. Identity pool role mapping.** Map claims/groups to least-privilege roles; enforce per-user resource conditions where supported.

- **A** is not the best match here: it addresses social or enterprise login rather than the stated requirement.
- **C** is not the best match here: it addresses direct access to AWS resources rather than the stated requirement.
- **D** is not the best match here: it addresses renew session rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 2.1, 1.1, 3.2, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **User pool** and verify the expected behavior.
- [ ] Contrast it with **Identity pool** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 2.1, 1.1, 3.2, 4.1.

| Signal | Answer |
|---|---|
| App user directory | User pool |
| Direct access to AWS resources | Identity pool |
| User identity claims | ID token |
| OAuth permissions | Access token |
| Renew session | Refresh token |
| Public browser client | Authorization code with PKCE |
| Custom auth behavior | Lambda triggers |
| Role-based direct AWS access | Identity pool role mapping |
| API authorization failure | JWT validation |
| Social or enterprise login | Federation |
| Guest access | Unauthenticated identity |
| Tenant separation | Server-side authorization |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 2.1, 1.1, 3.2, 4.1.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
- [Amazon API Gateway](05-Amazon-API-Gateway.md)
- [Amazon SQS and SNS](06-Amazon-SQS-and-SNS.md)
- [Kinesis Data Streams and Data Firehose](07-Kinesis-Data-Streams-and-Data-Firehose.md)
- [EventBridge and Step Functions](08-EventBridge-and-Step-Functions.md)
- [RDS, Aurora and ElastiCache](09-RDS-Aurora-and-ElastiCache.md)
- [EC2, EBS, EFS, ELB and Auto Scaling](10-EC2-EBS-EFS-ELB-and-Auto-Scaling.md)
- [VPC, PrivateLink and Route 53](11-VPC-PrivateLink-and-Route-53.md)
- [CloudFront, WAF and signed access](12-CloudFront-WAF-and-signed-access.md)
- [ECR, Docker, ECS, EKS and Fargate](13-ECR-Docker-ECS-EKS-and-Fargate.md)
- [Elastic Beanstalk and Amplify](14-Elastic-Beanstalk-and-Amplify.md)
- [CloudFormation, SAM and CDK](15-CloudFormation-SAM-and-CDK.md)
- [CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact](16-CI-CD-CodeBuild-CodeDeploy-CodePipeline-and-CodeArtifact.md)
- [Testing, configuration and application resilience](17-Testing-configuration-and-application-resilience.md)
- [KMS, Secrets Manager, ACM and data protection](19-KMS-Secrets-Manager-ACM-and-data-protection.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 2.1, 1.1, 3.2, 4.1.

- [Cognito Developer Guide](https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
