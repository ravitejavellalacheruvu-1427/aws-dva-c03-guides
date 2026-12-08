# Section 01: IAM, STS and AWS SDK

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 2.1, 4.1.  
> **Legacy reading:** personal course slides, pages 21–38; 238–247; 805–826.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 2.1, 4.1.

No major change to role mechanics; C03 explicitly adds time-limited URLs under 2.1. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 2.1, 4.1.

A hotel keycard grants access to specific rooms for a limited time. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 2.1, 4.1.

### IAM role

**Signal:** Temporary application credentials. Use execution roles, EC2 instance profiles or ECS task roles; SDK credential providers refresh temporary credentials automatically.

### STS AssumeRole

**Signal:** Cross-account access. Caller needs authorization and target trust policy must allow assumption; session permissions cannot exceed role permissions.

### Policy evaluation

**Signal:** Explicit Deny. An explicit deny wins over an allow; check SCPs, boundaries, session and resource policies as applicable.

### iam:PassRole

**Signal:** Passing a role to Lambda. Deployment principal passes a role to a service; trust policy lets the service assume it. PassRole is not AssumeRole.

### sts get-caller-identity

**Signal:** Who am I?. Inspect actual principal and account before debugging missing permissions.

### Signature Version 4

**Signal:** Request signing. SDK signs requests with credentials, region, service and time; temporary credentials also need the session token.

### Standard retry mode

**Signal:** Retryable SDK errors. Use bounded exponential backoff and jitter; never blindly retry AccessDenied or invalid parameters.

### SDK paginator

**Signal:** Large result set. Follow service continuation tokens; pagination is different from retrying an unsuccessful request.

### Resource-scoped policy

**Signal:** Least privilege. Limit actions and ARN resources; use conditions where supported; groups contain users, not roles or nested groups.

### IAM Identity Center

**Signal:** Federated human login. Prefer federated temporary access for humans over long-lived IAM access keys; root is not an application identity.

### Maximum identity permissions

**Signal:** Permissions boundary. A boundary limits what identity policies can grant; it does not grant permissions by itself.

### Credential report and Access Advisor

**Signal:** Credential audit. Report credential status; last-accessed information helps refine permissions; use CloudTrail to inspect calls.

## 3. Developer deep dive

> Task mapping: 1.1, 2.1, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws iam get-role --role-name ExampleRole
```

```python
import boto3
from botocore.config import Config
sts = boto3.client('sts', config=Config(retries={'mode':'standard','total_max_attempts':4}))
print(sts.get_caller_identity()['Arn'])
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) |

### Errors, retries and idempotency

AccessDenied / ExpiredToken / SignatureDoesNotMatch: inspect identity, session expiry and signing region/time. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use role trust plus scoped permissions; deployment identity needs PassRole where appropriate.

### Monitoring and troubleshooting

CloudTrail caller identity and errorCode; SDK request ID.

### Deployment and configuration

Separate deployment and runtime roles in IaC.

## 4. Comparison table

> Task mapping: 1.1, 2.1, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Temporary application credentials | IAM role | Use execution roles, EC2 instance profiles or ECS task roles; SDK credential providers refresh temporary credentials automatically. |
| Cross-account access | STS AssumeRole | Caller needs authorization and target trust policy must allow assumption; session permissions cannot exceed role permissions. |
| Explicit Deny | Policy evaluation | An explicit deny wins over an allow; check SCPs, boundaries, session and resource policies as applicable. |
| Passing a role to Lambda | iam:PassRole | Deployment principal passes a role to a service; trust policy lets the service assume it. PassRole is not AssumeRole. |
| Who am I? | sts get-caller-identity | Inspect actual principal and account before debugging missing permissions. |
| Request signing | Signature Version 4 | SDK signs requests with credentials, region, service and time; temporary credentials also need the session token. |
| Retryable SDK errors | Standard retry mode | Use bounded exponential backoff and jitter; never blindly retry AccessDenied or invalid parameters. |
| Large result set | SDK paginator | Follow service continuation tokens; pagination is different from retrying an unsuccessful request. |
| Least privilege | Resource-scoped policy | Limit actions and ARN resources; use conditions where supported; groups contain users, not roles or nested groups. |
| Federated human login | IAM Identity Center | Prefer federated temporary access for humans over long-lived IAM access keys; root is not an application identity. |
| Permissions boundary | Maximum identity permissions | A boundary limits what identity policies can grant; it does not grant permissions by itself. |
| Credential audit | Credential report and Access Advisor | Report credential status; last-accessed information helps refine permissions; use CloudTrail to inspect calls. |

## 5. Flow diagram

> Task mapping: 1.1, 2.1, 4.1.

```mermaid
flowchart LR
    A["IAM role"] --> B["STS credentials"] --> C["AWS API"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 2.1, 4.1.

- **Temporary application credentials** → usually **IAM role**. Use execution roles, EC2 instance profiles or ECS task roles; SDK credential providers refresh temporary credentials automatically.
- **Cross-account access** → usually **STS AssumeRole**. Caller needs authorization and target trust policy must allow assumption; session permissions cannot exceed role permissions.
- **Explicit Deny** → usually **Policy evaluation**. An explicit deny wins over an allow; check SCPs, boundaries, session and resource policies as applicable.
- **Passing a role to Lambda** → usually **iam:PassRole**. Deployment principal passes a role to a service; trust policy lets the service assume it. PassRole is not AssumeRole.
- **Who am I?** → usually **sts get-caller-identity**. Inspect actual principal and account before debugging missing permissions.
- **Request signing** → usually **Signature Version 4**. SDK signs requests with credentials, region, service and time; temporary credentials also need the session token.
- **Retryable SDK errors** → usually **Standard retry mode**. Use bounded exponential backoff and jitter; never blindly retry AccessDenied or invalid parameters.
- **Large result set** → usually **SDK paginator**. Follow service continuation tokens; pagination is different from retrying an unsuccessful request.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 2.1, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Temporary application credentials

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **temporary application credentials**. Which mechanism best addresses it?

- A. Policy evaluation
- B. iam:PassRole
- C. IAM role
- D. Maximum identity permissions

<details>
<summary>Answer and rationale</summary>

**C. IAM role.** Use execution roles, EC2 instance profiles or ECS task roles; SDK credential providers refresh temporary credentials automatically.

- **A** is not the best match here: it addresses explicit Deny rather than the stated requirement.
- **B** is not the best match here: it addresses passing a role to Lambda rather than the stated requirement.
- **D** is not the best match here: it addresses permissions boundary rather than the stated requirement.

</details>

### Q2. Cross-account access

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **cross-account access**. Which mechanism best addresses it?

- A. Credential report and Access Advisor
- B. SDK paginator
- C. STS AssumeRole
- D. Resource-scoped policy

<details>
<summary>Answer and rationale</summary>

**C. STS AssumeRole.** Caller needs authorization and target trust policy must allow assumption; session permissions cannot exceed role permissions.

- **A** is not the best match here: it addresses credential audit rather than the stated requirement.
- **B** is not the best match here: it addresses large result set rather than the stated requirement.
- **D** is not the best match here: it addresses least privilege rather than the stated requirement.

</details>

### Q3. Explicit Deny

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **explicit Deny**. Which mechanism best addresses it?

- A. Maximum identity permissions
- B. IAM role
- C. SDK paginator
- D. Policy evaluation

<details>
<summary>Answer and rationale</summary>

**D. Policy evaluation.** An explicit deny wins over an allow; check SCPs, boundaries, session and resource policies as applicable.

- **A** is not the best match here: it addresses permissions boundary rather than the stated requirement.
- **B** is not the best match here: it addresses temporary application credentials rather than the stated requirement.
- **C** is not the best match here: it addresses large result set rather than the stated requirement.

</details>

### Q4. Passing a role to Lambda

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **passing a role to Lambda**. Which mechanism best addresses it?

- A. Signature Version 4
- B. STS AssumeRole
- C. iam:PassRole
- D. sts get-caller-identity

<details>
<summary>Answer and rationale</summary>

**C. iam:PassRole.** Deployment principal passes a role to a service; trust policy lets the service assume it. PassRole is not AssumeRole.

- **A** is not the best match here: it addresses request signing rather than the stated requirement.
- **B** is not the best match here: it addresses cross-account access rather than the stated requirement.
- **D** is not the best match here: it addresses who am I? rather than the stated requirement.

</details>

### Q5. Who am I?

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **who am I?**. Which mechanism best addresses it?

- A. IAM role
- B. sts get-caller-identity
- C. IAM Identity Center
- D. Credential report and Access Advisor

<details>
<summary>Answer and rationale</summary>

**B. sts get-caller-identity.** Inspect actual principal and account before debugging missing permissions.

- **A** is not the best match here: it addresses temporary application credentials rather than the stated requirement.
- **C** is not the best match here: it addresses federated human login rather than the stated requirement.
- **D** is not the best match here: it addresses credential audit rather than the stated requirement.

</details>

### Q6. Request signing

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **request signing**. Which mechanism best addresses it?

- A. Signature Version 4
- B. IAM role
- C. IAM Identity Center
- D. SDK paginator

<details>
<summary>Answer and rationale</summary>

**A. Signature Version 4.** SDK signs requests with credentials, region, service and time; temporary credentials also need the session token.

- **B** is not the best match here: it addresses temporary application credentials rather than the stated requirement.
- **C** is not the best match here: it addresses federated human login rather than the stated requirement.
- **D** is not the best match here: it addresses large result set rather than the stated requirement.

</details>

### Q7. Retryable SDK errors

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **retryable SDK errors**. Which mechanism best addresses it?

- A. Signature Version 4
- B. Standard retry mode
- C. iam:PassRole
- D. IAM Identity Center

<details>
<summary>Answer and rationale</summary>

**B. Standard retry mode.** Use bounded exponential backoff and jitter; never blindly retry AccessDenied or invalid parameters.

- **A** is not the best match here: it addresses request signing rather than the stated requirement.
- **C** is not the best match here: it addresses passing a role to Lambda rather than the stated requirement.
- **D** is not the best match here: it addresses federated human login rather than the stated requirement.

</details>

### Q8. Large result set

A development team is implementing IAM, STS and AWS SDK. The specific requirement is **large result set**. Which mechanism best addresses it?

- A. Resource-scoped policy
- B. SDK paginator
- C. sts get-caller-identity
- D. IAM role

<details>
<summary>Answer and rationale</summary>

**B. SDK paginator.** Follow service continuation tokens; pagination is different from retrying an unsuccessful request.

- **A** is not the best match here: it addresses least privilege rather than the stated requirement.
- **C** is not the best match here: it addresses who am I? rather than the stated requirement.
- **D** is not the best match here: it addresses temporary application credentials rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 2.1, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **IAM role** and verify the expected behavior.
- [ ] Contrast it with **STS AssumeRole** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 2.1, 4.1.

| Signal | Answer |
|---|---|
| Temporary application credentials | IAM role |
| Cross-account access | STS AssumeRole |
| Explicit Deny | Policy evaluation |
| Passing a role to Lambda | iam:PassRole |
| Who am I? | sts get-caller-identity |
| Request signing | Signature Version 4 |
| Retryable SDK errors | Standard retry mode |
| Large result set | SDK paginator |
| Least privilege | Resource-scoped policy |
| Federated human login | IAM Identity Center |
| Permissions boundary | Maximum identity permissions |
| Credential audit | Credential report and Access Advisor |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 2.1, 4.1.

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
- [Cognito and application identity](18-Cognito-and-application-identity.md)
- [KMS, Secrets Manager, ACM and data protection](19-KMS-Secrets-Manager-ACM-and-data-protection.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 1.1, 2.1, 4.1.

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
