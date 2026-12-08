# Section 04: Amazon S3 and Glacier

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 1.3, 2.1, 2.2, 4.1.  
> **Legacy reading:** personal course slides, pages 213–237; 248–281.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

Presigned URLs explicitly added to 2.1; data protection consolidated in 2.2. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

A warehouse stores labeled packages; a signed collection ticket grants temporary access. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

### Presigned URL

**Signal:** Temporary private download or upload. Signature inherits signer permissions and credential expiry; bearer URL must be protected.

### Strong consistency

**Signal:** Read immediately after write. S3 provides strong read-after-write and list consistency for object changes; replication remains asynchronous.

### Multipart upload

**Signal:** Large upload retry. Upload parts independently; complete with part ETags; abort incomplete uploads or lifecycle cleanup.

### SSE-S3

**Signal:** Default object encryption. New uploads encrypted by default; choose SSE-KMS for key controls and audit; SSE-C uses customer-supplied key.

### Block Public Access

**Signal:** Prevent public exposure. Keep enabled for private buckets; bucket policies and identity policies must permit required requests.

### Distinct ARN scopes

**Signal:** Bucket vs object permission. ListBucket applies to bucket ARN; GetObject and PutObject apply to object ARN with prefix if needed.

### CORS

**Signal:** Browser cross-origin request. Configure allowed origins, methods and headers; CORS does not grant IAM access.

### Versioning

**Signal:** Recover overwritten object. Old versions remain; deleting without version ID typically adds delete marker; lifecycle can expire noncurrent versions.

### Lifecycle transitions

**Signal:** Move old files to archive. Choose storage class based on access and retrieval needs; Glacier Flexible/Deep Archive require restore for retrieval.

### Replication

**Signal:** Copy across regions. Enable versioning on source and destination, permissions and encryption configuration; existing objects need separate handling.

### S3 Event Notifications

**Signal:** Object creation workflow. Send supported events to Lambda, SQS, SNS or EventBridge; duplicates and ordering issues require idempotency.

### Separate prefix or bucket

**Signal:** Upload event loop. Filter trigger to source objects; avoid writing outputs back into trigger scope.

### Checksums

**Signal:** Object integrity. Use supported checksum algorithms; multipart ETag is not generally an MD5 digest.

### Range GET

**Signal:** Large range download. Parallel byte ranges can improve throughput; retry ranges independently.

## 3. Developer deep dive

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws s3api head-object --bucket example-bucket --key reports/a.json
```

```python
import boto3
s3 = boto3.client('s3')
url = s3.generate_presigned_url('put_object',
    Params={'Bucket':'example-bucket','Key':'uploads/a.txt'}, ExpiresIn=300)
# Return URL to authorized client; do not log it.
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Multipart object | Up to 50 TB (AWS documentation headline; precise binary maximum differs) | [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html) |
| Multipart parts | 10,000; 5 MiB minimum except last; 5 GiB maximum | [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html) |
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |

### Errors, retries and idempotency

AccessDenied: check IAM, bucket policy, KMS and ownership; SlowDown: bounded retry; NoSuchKey: check exact key/version. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Keep bucket private; scope signed URL key, expiry and method; enforce TLS.

### Monitoring and troubleshooting

S3 request metrics if enabled, CloudTrail data events if configured, server access logs.

### Deployment and configuration

CloudFormation bucket versioning, lifecycle, encryption and notification configuration; avoid cyclic permission dependencies.

## 4. Comparison table

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Temporary private download or upload | Presigned URL | Signature inherits signer permissions and credential expiry; bearer URL must be protected. |
| Read immediately after write | Strong consistency | S3 provides strong read-after-write and list consistency for object changes; replication remains asynchronous. |
| Large upload retry | Multipart upload | Upload parts independently; complete with part ETags; abort incomplete uploads or lifecycle cleanup. |
| Default object encryption | SSE-S3 | New uploads encrypted by default; choose SSE-KMS for key controls and audit; SSE-C uses customer-supplied key. |
| Prevent public exposure | Block Public Access | Keep enabled for private buckets; bucket policies and identity policies must permit required requests. |
| Bucket vs object permission | Distinct ARN scopes | ListBucket applies to bucket ARN; GetObject and PutObject apply to object ARN with prefix if needed. |
| Browser cross-origin request | CORS | Configure allowed origins, methods and headers; CORS does not grant IAM access. |
| Recover overwritten object | Versioning | Old versions remain; deleting without version ID typically adds delete marker; lifecycle can expire noncurrent versions. |
| Move old files to archive | Lifecycle transitions | Choose storage class based on access and retrieval needs; Glacier Flexible/Deep Archive require restore for retrieval. |
| Copy across regions | Replication | Enable versioning on source and destination, permissions and encryption configuration; existing objects need separate handling. |
| Object creation workflow | S3 Event Notifications | Send supported events to Lambda, SQS, SNS or EventBridge; duplicates and ordering issues require idempotency. |
| Upload event loop | Separate prefix or bucket | Filter trigger to source objects; avoid writing outputs back into trigger scope. |
| Object integrity | Checksums | Use supported checksum algorithms; multipart ETag is not generally an MD5 digest. |
| Large range download | Range GET | Parallel byte ranges can improve throughput; retry ranges independently. |

## 5. Flow diagram

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

```mermaid
flowchart LR
    A["Client"] --> B["S3 bucket"] --> C["Event consumer"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

- **Temporary private download or upload** → usually **Presigned URL**. Signature inherits signer permissions and credential expiry; bearer URL must be protected.
- **Read immediately after write** → usually **Strong consistency**. S3 provides strong read-after-write and list consistency for object changes; replication remains asynchronous.
- **Large upload retry** → usually **Multipart upload**. Upload parts independently; complete with part ETags; abort incomplete uploads or lifecycle cleanup.
- **Default object encryption** → usually **SSE-S3**. New uploads encrypted by default; choose SSE-KMS for key controls and audit; SSE-C uses customer-supplied key.
- **Prevent public exposure** → usually **Block Public Access**. Keep enabled for private buckets; bucket policies and identity policies must permit required requests.
- **Bucket vs object permission** → usually **Distinct ARN scopes**. ListBucket applies to bucket ARN; GetObject and PutObject apply to object ARN with prefix if needed.
- **Browser cross-origin request** → usually **CORS**. Configure allowed origins, methods and headers; CORS does not grant IAM access.
- **Recover overwritten object** → usually **Versioning**. Old versions remain; deleting without version ID typically adds delete marker; lifecycle can expire noncurrent versions.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Temporary private download or upload

A development team is implementing Amazon S3 and Glacier. The specific requirement is **temporary private download or upload**. Which mechanism best addresses it?

- A. Distinct ARN scopes
- B. Presigned URL
- C. Block Public Access
- D. Multipart upload

<details>
<summary>Answer and rationale</summary>

**B. Presigned URL.** Signature inherits signer permissions and credential expiry; bearer URL must be protected.

- **A** is not the best match here: it addresses bucket vs object permission rather than the stated requirement.
- **C** is not the best match here: it addresses prevent public exposure rather than the stated requirement.
- **D** is not the best match here: it addresses large upload retry rather than the stated requirement.

</details>

### Q2. Read immediately after write

A development team is implementing Amazon S3 and Glacier. The specific requirement is **read immediately after write**. Which mechanism best addresses it?

- A. Strong consistency
- B. Multipart upload
- C. Range GET
- D. Presigned URL

<details>
<summary>Answer and rationale</summary>

**A. Strong consistency.** S3 provides strong read-after-write and list consistency for object changes; replication remains asynchronous.

- **B** is not the best match here: it addresses large upload retry rather than the stated requirement.
- **C** is not the best match here: it addresses large range download rather than the stated requirement.
- **D** is not the best match here: it addresses temporary private download or upload rather than the stated requirement.

</details>

### Q3. Large upload retry

A development team is implementing Amazon S3 and Glacier. The specific requirement is **large upload retry**. Which mechanism best addresses it?

- A. Block Public Access
- B. Multipart upload
- C. Range GET
- D. Presigned URL

<details>
<summary>Answer and rationale</summary>

**B. Multipart upload.** Upload parts independently; complete with part ETags; abort incomplete uploads or lifecycle cleanup.

- **A** is not the best match here: it addresses prevent public exposure rather than the stated requirement.
- **C** is not the best match here: it addresses large range download rather than the stated requirement.
- **D** is not the best match here: it addresses temporary private download or upload rather than the stated requirement.

</details>

### Q4. Default object encryption

A development team is implementing Amazon S3 and Glacier. The specific requirement is **default object encryption**. Which mechanism best addresses it?

- A. Block Public Access
- B. Strong consistency
- C. Distinct ARN scopes
- D. SSE-S3

<details>
<summary>Answer and rationale</summary>

**D. SSE-S3.** New uploads encrypted by default; choose SSE-KMS for key controls and audit; SSE-C uses customer-supplied key.

- **A** is not the best match here: it addresses prevent public exposure rather than the stated requirement.
- **B** is not the best match here: it addresses read immediately after write rather than the stated requirement.
- **C** is not the best match here: it addresses bucket vs object permission rather than the stated requirement.

</details>

### Q5. Prevent public exposure

A development team is implementing Amazon S3 and Glacier. The specific requirement is **prevent public exposure**. Which mechanism best addresses it?

- A. Block Public Access
- B. Distinct ARN scopes
- C. SSE-S3
- D. Range GET

<details>
<summary>Answer and rationale</summary>

**A. Block Public Access.** Keep enabled for private buckets; bucket policies and identity policies must permit required requests.

- **B** is not the best match here: it addresses bucket vs object permission rather than the stated requirement.
- **C** is not the best match here: it addresses default object encryption rather than the stated requirement.
- **D** is not the best match here: it addresses large range download rather than the stated requirement.

</details>

### Q6. Bucket vs object permission

A development team is implementing Amazon S3 and Glacier. The specific requirement is **bucket vs object permission**. Which mechanism best addresses it?

- A. CORS
- B. Separate prefix or bucket
- C. Checksums
- D. Distinct ARN scopes

<details>
<summary>Answer and rationale</summary>

**D. Distinct ARN scopes.** ListBucket applies to bucket ARN; GetObject and PutObject apply to object ARN with prefix if needed.

- **A** is not the best match here: it addresses browser cross-origin request rather than the stated requirement.
- **B** is not the best match here: it addresses upload event loop rather than the stated requirement.
- **C** is not the best match here: it addresses object integrity rather than the stated requirement.

</details>

### Q7. Browser cross-origin request

A development team is implementing Amazon S3 and Glacier. The specific requirement is **browser cross-origin request**. Which mechanism best addresses it?

- A. Replication
- B. Versioning
- C. CORS
- D. Separate prefix or bucket

<details>
<summary>Answer and rationale</summary>

**C. CORS.** Configure allowed origins, methods and headers; CORS does not grant IAM access.

- **A** is not the best match here: it addresses copy across regions rather than the stated requirement.
- **B** is not the best match here: it addresses recover overwritten object rather than the stated requirement.
- **D** is not the best match here: it addresses upload event loop rather than the stated requirement.

</details>

### Q8. Recover overwritten object

A development team is implementing Amazon S3 and Glacier. The specific requirement is **recover overwritten object**. Which mechanism best addresses it?

- A. Strong consistency
- B. Lifecycle transitions
- C. Versioning
- D. Block Public Access

<details>
<summary>Answer and rationale</summary>

**C. Versioning.** Old versions remain; deleting without version ID typically adds delete marker; lifecycle can expire noncurrent versions.

- **A** is not the best match here: it addresses read immediately after write rather than the stated requirement.
- **B** is not the best match here: it addresses move old files to archive rather than the stated requirement.
- **D** is not the best match here: it addresses prevent public exposure rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Presigned URL** and verify the expected behavior.
- [ ] Contrast it with **Strong consistency** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

| Signal | Answer |
|---|---|
| Temporary private download or upload | Presigned URL |
| Read immediately after write | Strong consistency |
| Large upload retry | Multipart upload |
| Default object encryption | SSE-S3 |
| Prevent public exposure | Block Public Access |
| Bucket vs object permission | Distinct ARN scopes |
| Browser cross-origin request | CORS |
| Recover overwritten object | Versioning |
| Move old files to archive | Lifecycle transitions |
| Copy across regions | Replication |
| Object creation workflow | S3 Event Notifications |
| Upload event loop | Separate prefix or bucket |
| Object integrity | Checksums |
| Large range download | Range GET |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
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

> Task mapping: 1.1, 1.3, 2.1, 2.2, 4.1.

- [S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **1.3** — Application data stores ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.2** — Encryption and sensitive data ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
