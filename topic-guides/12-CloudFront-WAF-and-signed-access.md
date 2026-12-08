# Section 12: CloudFront, WAF and signed access

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** Medium (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 2.1, 2.2, 4.3.  
> **Legacy reading:** personal course slides, pages 282–312.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 2.1, 2.2, 4.3.

Time-limited CloudFront access explicitly added to 2.1. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 2.1, 2.2, 4.3.

A neighborhood pickup counter caches popular items and checks tickets for private items. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 2.1, 2.2, 4.3.

### Origin access control

**Signal:** Private S3 origin. OAC signs origin requests; configure bucket and KMS key policy if needed; use S3 REST origin rather than website endpoint.

### Signed URL

**Signal:** Single private object. Trusted key group public key verifies signature; signer uses private key; expiration and optional custom policy constraints.

### Signed cookies

**Signal:** Multiple private objects. Grant access to path pattern without modifying every URL; protect cookies.

### Cache policy

**Signal:** Cache correctness. Include necessary headers, cookies and query strings in cache key; avoid private data leakage across users.

### Origin request policy

**Signal:** Forward without cache variation. Forward selected request fields separately from cache key; only safe when responses do not vary on omitted values.

### Invalidation

**Signal:** Immediate cache removal. Invalidate selected paths; versioned filenames often improve release consistency.

### CloudFront Functions

**Signal:** Edge lightweight manipulation. Viewer request/response lightweight JavaScript; Lambda@Edge handles supported more complex origin/viewer events.

### ACM certificate

**Signal:** HTTPS custom domain. CloudFront viewer certificate in us-east-1; origin TLS certificate has separate requirements.

### AWS WAF

**Signal:** SQL injection or bad bots. Web ACL rules inspect HTTP requests; tune managed and custom rules, rate-based rules and logs.

### CloudFront 502/504 investigation

**Signal:** Origin errors. Inspect TLS, DNS, origin connectivity, timeouts and response behavior; 403 can be signed access or origin policy.

### Geo restriction

**Signal:** Geographic restriction. Allow/block viewer countries as appropriate; not identity authorization.

### Origin group

**Signal:** Origin failover. Configure supported failover status codes and request methods; cache behavior still matters.

## 3. Developer deep dive

> Task mapping: 1.1, 2.1, 2.2, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws cloudfront list-distributions
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.1, 2.1, 2.2, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Private S3 origin | Origin access control | OAC signs origin requests; configure bucket and KMS key policy if needed; use S3 REST origin rather than website endpoint. |
| Single private object | Signed URL | Trusted key group public key verifies signature; signer uses private key; expiration and optional custom policy constraints. |
| Multiple private objects | Signed cookies | Grant access to path pattern without modifying every URL; protect cookies. |
| Cache correctness | Cache policy | Include necessary headers, cookies and query strings in cache key; avoid private data leakage across users. |
| Forward without cache variation | Origin request policy | Forward selected request fields separately from cache key; only safe when responses do not vary on omitted values. |
| Immediate cache removal | Invalidation | Invalidate selected paths; versioned filenames often improve release consistency. |
| Edge lightweight manipulation | CloudFront Functions | Viewer request/response lightweight JavaScript; Lambda@Edge handles supported more complex origin/viewer events. |
| HTTPS custom domain | ACM certificate | CloudFront viewer certificate in us-east-1; origin TLS certificate has separate requirements. |
| SQL injection or bad bots | AWS WAF | Web ACL rules inspect HTTP requests; tune managed and custom rules, rate-based rules and logs. |
| Origin errors | CloudFront 502/504 investigation | Inspect TLS, DNS, origin connectivity, timeouts and response behavior; 403 can be signed access or origin policy. |
| Geographic restriction | Geo restriction | Allow/block viewer countries as appropriate; not identity authorization. |
| Origin failover | Origin group | Configure supported failover status codes and request methods; cache behavior still matters. |

## 5. Flow diagram

> Task mapping: 1.1, 2.1, 2.2, 4.3.

```mermaid
flowchart LR
    A["Viewer"] --> B["CloudFront"] --> C["Private origin"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 2.1, 2.2, 4.3.

- **Private S3 origin** → usually **Origin access control**. OAC signs origin requests; configure bucket and KMS key policy if needed; use S3 REST origin rather than website endpoint.
- **Single private object** → usually **Signed URL**. Trusted key group public key verifies signature; signer uses private key; expiration and optional custom policy constraints.
- **Multiple private objects** → usually **Signed cookies**. Grant access to path pattern without modifying every URL; protect cookies.
- **Cache correctness** → usually **Cache policy**. Include necessary headers, cookies and query strings in cache key; avoid private data leakage across users.
- **Forward without cache variation** → usually **Origin request policy**. Forward selected request fields separately from cache key; only safe when responses do not vary on omitted values.
- **Immediate cache removal** → usually **Invalidation**. Invalidate selected paths; versioned filenames often improve release consistency.
- **Edge lightweight manipulation** → usually **CloudFront Functions**. Viewer request/response lightweight JavaScript; Lambda@Edge handles supported more complex origin/viewer events.
- **HTTPS custom domain** → usually **ACM certificate**. CloudFront viewer certificate in us-east-1; origin TLS certificate has separate requirements.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 2.1, 2.2, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Private S3 origin

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **private S3 origin**. Which mechanism best addresses it?

- A. CloudFront 502/504 investigation
- B. AWS WAF
- C. Origin access control
- D. Invalidation

<details>
<summary>Answer and rationale</summary>

**C. Origin access control.** OAC signs origin requests; configure bucket and KMS key policy if needed; use S3 REST origin rather than website endpoint.

- **A** is not the best match here: it addresses origin errors rather than the stated requirement.
- **B** is not the best match here: it addresses sQL injection or bad bots rather than the stated requirement.
- **D** is not the best match here: it addresses immediate cache removal rather than the stated requirement.

</details>

### Q2. Single private object

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **single private object**. Which mechanism best addresses it?

- A. Signed URL
- B. Origin access control
- C. AWS WAF
- D. CloudFront Functions

<details>
<summary>Answer and rationale</summary>

**A. Signed URL.** Trusted key group public key verifies signature; signer uses private key; expiration and optional custom policy constraints.

- **B** is not the best match here: it addresses private S3 origin rather than the stated requirement.
- **C** is not the best match here: it addresses sQL injection or bad bots rather than the stated requirement.
- **D** is not the best match here: it addresses edge lightweight manipulation rather than the stated requirement.

</details>

### Q3. Multiple private objects

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **multiple private objects**. Which mechanism best addresses it?

- A. Geo restriction
- B. CloudFront 502/504 investigation
- C. Origin request policy
- D. Signed cookies

<details>
<summary>Answer and rationale</summary>

**D. Signed cookies.** Grant access to path pattern without modifying every URL; protect cookies.

- **A** is not the best match here: it addresses geographic restriction rather than the stated requirement.
- **B** is not the best match here: it addresses origin errors rather than the stated requirement.
- **C** is not the best match here: it addresses forward without cache variation rather than the stated requirement.

</details>

### Q4. Cache correctness

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **cache correctness**. Which mechanism best addresses it?

- A. AWS WAF
- B. Signed cookies
- C. Cache policy
- D. CloudFront Functions

<details>
<summary>Answer and rationale</summary>

**C. Cache policy.** Include necessary headers, cookies and query strings in cache key; avoid private data leakage across users.

- **A** is not the best match here: it addresses sQL injection or bad bots rather than the stated requirement.
- **B** is not the best match here: it addresses multiple private objects rather than the stated requirement.
- **D** is not the best match here: it addresses edge lightweight manipulation rather than the stated requirement.

</details>

### Q5. Forward without cache variation

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **forward without cache variation**. Which mechanism best addresses it?

- A. Origin request policy
- B. Geo restriction
- C. Signed URL
- D. Cache policy

<details>
<summary>Answer and rationale</summary>

**A. Origin request policy.** Forward selected request fields separately from cache key; only safe when responses do not vary on omitted values.

- **B** is not the best match here: it addresses geographic restriction rather than the stated requirement.
- **C** is not the best match here: it addresses single private object rather than the stated requirement.
- **D** is not the best match here: it addresses cache correctness rather than the stated requirement.

</details>

### Q6. Immediate cache removal

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **immediate cache removal**. Which mechanism best addresses it?

- A. Origin access control
- B. Geo restriction
- C. Invalidation
- D. Signed URL

<details>
<summary>Answer and rationale</summary>

**C. Invalidation.** Invalidate selected paths; versioned filenames often improve release consistency.

- **A** is not the best match here: it addresses private S3 origin rather than the stated requirement.
- **B** is not the best match here: it addresses geographic restriction rather than the stated requirement.
- **D** is not the best match here: it addresses single private object rather than the stated requirement.

</details>

### Q7. Edge lightweight manipulation

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **edge lightweight manipulation**. Which mechanism best addresses it?

- A. CloudFront Functions
- B. ACM certificate
- C. Signed URL
- D. AWS WAF

<details>
<summary>Answer and rationale</summary>

**A. CloudFront Functions.** Viewer request/response lightweight JavaScript; Lambda@Edge handles supported more complex origin/viewer events.

- **B** is not the best match here: it addresses hTTPS custom domain rather than the stated requirement.
- **C** is not the best match here: it addresses single private object rather than the stated requirement.
- **D** is not the best match here: it addresses sQL injection or bad bots rather than the stated requirement.

</details>

### Q8. HTTPS custom domain

A development team is implementing CloudFront, WAF and signed access. The specific requirement is **hTTPS custom domain**. Which mechanism best addresses it?

- A. Geo restriction
- B. Signed cookies
- C. CloudFront 502/504 investigation
- D. ACM certificate

<details>
<summary>Answer and rationale</summary>

**D. ACM certificate.** CloudFront viewer certificate in us-east-1; origin TLS certificate has separate requirements.

- **A** is not the best match here: it addresses geographic restriction rather than the stated requirement.
- **B** is not the best match here: it addresses multiple private objects rather than the stated requirement.
- **C** is not the best match here: it addresses origin errors rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 2.1, 2.2, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Origin access control** and verify the expected behavior.
- [ ] Contrast it with **Signed URL** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 2.1, 2.2, 4.3.

| Signal | Answer |
|---|---|
| Private S3 origin | Origin access control |
| Single private object | Signed URL |
| Multiple private objects | Signed cookies |
| Cache correctness | Cache policy |
| Forward without cache variation | Origin request policy |
| Immediate cache removal | Invalidation |
| Edge lightweight manipulation | CloudFront Functions |
| HTTPS custom domain | ACM certificate |
| SQL injection or bad bots | AWS WAF |
| Origin errors | CloudFront 502/504 investigation |
| Geographic restriction | Geo restriction |
| Origin failover | Origin group |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 2.1, 2.2, 4.3.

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
- [ECR, Docker, ECS, EKS and Fargate](13-ECR-Docker-ECS-EKS-and-Fargate.md)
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

> Task mapping: 1.1, 2.1, 2.2, 4.3.

- [CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.2** — Encryption and sensitive data ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
