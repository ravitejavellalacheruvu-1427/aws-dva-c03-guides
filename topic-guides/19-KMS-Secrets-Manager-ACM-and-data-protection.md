# Section 19: KMS, Secrets Manager, ACM and data protection

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 2.2, 2.1, 2.3, 4.1.  
> **Legacy reading:** personal course slides, pages 827–871; 261–281.

## 🆕 What changed in DVA-C03

> Task mapping: 2.2, 2.1, 2.3, 4.1.

Encryption and sensitive-data tasks merged into 2.2; AI sensitive-data protection added under 2.3. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 2.2, 2.1, 2.3, 4.1.

A vault protects master keys; each document can have its own disposable envelope key. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 2.2, 2.1, 2.3, 4.1.

### Envelope encryption

**Signal:** Encrypt large application payload. GenerateDataKey yields plaintext and encrypted data key; encrypt locally, store encrypted key with ciphertext, discard plaintext key.

### KMS Encrypt

**Signal:** Direct small plaintext encryption. Symmetric KMS Encrypt accepts limited plaintext; use encryption SDK for larger data and authenticated encryption.

### Key policy and IAM

**Signal:** KMS permission failure. Check key policy, grants, identity permission, region and encryption context; explicit deny applies.

### Encryption context

**Signal:** Bind ciphertext to metadata. Non-secret authenticated key-value pairs; matching context required for decrypt where supplied; logged metadata must not contain secrets.

### Customer managed KMS key

**Signal:** Customer-controlled key. Control policy, rotation and lifecycle; disabling or deleting can break dependent applications.

### Secrets Manager

**Signal:** Automatic database secret rotation. Use supported rotation workflow; application fetches current value and caches appropriately.

### Parameter Store

**Signal:** Non-secret config or SecureString. Hierarchy and versioning; SecureString uses KMS; prefer AppConfig for controlled feature flag rollout.

### ACM

**Signal:** Public TLS certificate. Provision and validate certificate; attach to supported integration; renewal depends on validation/usage; private CA for internal trust.

### Encryption boundary

**Signal:** Client-side vs server-side encryption. Client-side encrypts before upload; server-side service encrypts at rest; TLS protects transit separately.

### CloudWatch data protection

**Signal:** Sensitive logs. Mask supported detected sensitive identifiers and restrict unmask permissions; avoid collecting sensitive data initially.

### Key pair

**Signal:** SSH development key. Protect private key, use secure algorithms and restrict access; never commit keys to source repository.

### TLS troubleshooting

**Signal:** Certificate mismatch. Check hostname/SAN, expiry, chain, trust and region-specific service constraints; never disable verification as fix.

## 3. Developer deep dive

> Task mapping: 2.2, 2.1, 2.3, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws kms describe-key --key-id alias/example
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 2.2, 2.1, 2.3, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Encrypt large application payload | Envelope encryption | GenerateDataKey yields plaintext and encrypted data key; encrypt locally, store encrypted key with ciphertext, discard plaintext key. |
| Direct small plaintext encryption | KMS Encrypt | Symmetric KMS Encrypt accepts limited plaintext; use encryption SDK for larger data and authenticated encryption. |
| KMS permission failure | Key policy and IAM | Check key policy, grants, identity permission, region and encryption context; explicit deny applies. |
| Bind ciphertext to metadata | Encryption context | Non-secret authenticated key-value pairs; matching context required for decrypt where supplied; logged metadata must not contain secrets. |
| Customer-controlled key | Customer managed KMS key | Control policy, rotation and lifecycle; disabling or deleting can break dependent applications. |
| Automatic database secret rotation | Secrets Manager | Use supported rotation workflow; application fetches current value and caches appropriately. |
| Non-secret config or SecureString | Parameter Store | Hierarchy and versioning; SecureString uses KMS; prefer AppConfig for controlled feature flag rollout. |
| Public TLS certificate | ACM | Provision and validate certificate; attach to supported integration; renewal depends on validation/usage; private CA for internal trust. |
| Client-side vs server-side encryption | Encryption boundary | Client-side encrypts before upload; server-side service encrypts at rest; TLS protects transit separately. |
| Sensitive logs | CloudWatch data protection | Mask supported detected sensitive identifiers and restrict unmask permissions; avoid collecting sensitive data initially. |
| SSH development key | Key pair | Protect private key, use secure algorithms and restrict access; never commit keys to source repository. |
| Certificate mismatch | TLS troubleshooting | Check hostname/SAN, expiry, chain, trust and region-specific service constraints; never disable verification as fix. |

## 5. Flow diagram

> Task mapping: 2.2, 2.1, 2.3, 4.1.

```mermaid
flowchart LR
    A["Application"] --> B["KMS or secret store"] --> C["Encrypted data"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 2.2, 2.1, 2.3, 4.1.

- **Encrypt large application payload** → usually **Envelope encryption**. GenerateDataKey yields plaintext and encrypted data key; encrypt locally, store encrypted key with ciphertext, discard plaintext key.
- **Direct small plaintext encryption** → usually **KMS Encrypt**. Symmetric KMS Encrypt accepts limited plaintext; use encryption SDK for larger data and authenticated encryption.
- **KMS permission failure** → usually **Key policy and IAM**. Check key policy, grants, identity permission, region and encryption context; explicit deny applies.
- **Bind ciphertext to metadata** → usually **Encryption context**. Non-secret authenticated key-value pairs; matching context required for decrypt where supplied; logged metadata must not contain secrets.
- **Customer-controlled key** → usually **Customer managed KMS key**. Control policy, rotation and lifecycle; disabling or deleting can break dependent applications.
- **Automatic database secret rotation** → usually **Secrets Manager**. Use supported rotation workflow; application fetches current value and caches appropriately.
- **Non-secret config or SecureString** → usually **Parameter Store**. Hierarchy and versioning; SecureString uses KMS; prefer AppConfig for controlled feature flag rollout.
- **Public TLS certificate** → usually **ACM**. Provision and validate certificate; attach to supported integration; renewal depends on validation/usage; private CA for internal trust.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 2.2, 2.1, 2.3, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Encrypt large application payload

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **encrypt large application payload**. Which mechanism best addresses it?

- A. TLS troubleshooting
- B. CloudWatch data protection
- C. KMS Encrypt
- D. Envelope encryption

<details>
<summary>Answer and rationale</summary>

**D. Envelope encryption.** GenerateDataKey yields plaintext and encrypted data key; encrypt locally, store encrypted key with ciphertext, discard plaintext key.

- **A** is not the best match here: it addresses certificate mismatch rather than the stated requirement.
- **B** is not the best match here: it addresses sensitive logs rather than the stated requirement.
- **C** is not the best match here: it addresses direct small plaintext encryption rather than the stated requirement.

</details>

### Q2. Direct small plaintext encryption

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **direct small plaintext encryption**. Which mechanism best addresses it?

- A. ACM
- B. KMS Encrypt
- C. CloudWatch data protection
- D. Parameter Store

<details>
<summary>Answer and rationale</summary>

**B. KMS Encrypt.** Symmetric KMS Encrypt accepts limited plaintext; use encryption SDK for larger data and authenticated encryption.

- **A** is not the best match here: it addresses public TLS certificate rather than the stated requirement.
- **C** is not the best match here: it addresses sensitive logs rather than the stated requirement.
- **D** is not the best match here: it addresses non-secret config or SecureString rather than the stated requirement.

</details>

### Q3. KMS permission failure

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **kMS permission failure**. Which mechanism best addresses it?

- A. Key policy and IAM
- B. KMS Encrypt
- C. Key pair
- D. Secrets Manager

<details>
<summary>Answer and rationale</summary>

**A. Key policy and IAM.** Check key policy, grants, identity permission, region and encryption context; explicit deny applies.

- **B** is not the best match here: it addresses direct small plaintext encryption rather than the stated requirement.
- **C** is not the best match here: it addresses sSH development key rather than the stated requirement.
- **D** is not the best match here: it addresses automatic database secret rotation rather than the stated requirement.

</details>

### Q4. Bind ciphertext to metadata

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **bind ciphertext to metadata**. Which mechanism best addresses it?

- A. Secrets Manager
- B. Parameter Store
- C. Encryption context
- D. KMS Encrypt

<details>
<summary>Answer and rationale</summary>

**C. Encryption context.** Non-secret authenticated key-value pairs; matching context required for decrypt where supplied; logged metadata must not contain secrets.

- **A** is not the best match here: it addresses automatic database secret rotation rather than the stated requirement.
- **B** is not the best match here: it addresses non-secret config or SecureString rather than the stated requirement.
- **D** is not the best match here: it addresses direct small plaintext encryption rather than the stated requirement.

</details>

### Q5. Customer-controlled key

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **customer-controlled key**. Which mechanism best addresses it?

- A. Encryption context
- B. Customer managed KMS key
- C. KMS Encrypt
- D. TLS troubleshooting

<details>
<summary>Answer and rationale</summary>

**B. Customer managed KMS key.** Control policy, rotation and lifecycle; disabling or deleting can break dependent applications.

- **A** is not the best match here: it addresses bind ciphertext to metadata rather than the stated requirement.
- **C** is not the best match here: it addresses direct small plaintext encryption rather than the stated requirement.
- **D** is not the best match here: it addresses certificate mismatch rather than the stated requirement.

</details>

### Q6. Automatic database secret rotation

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **automatic database secret rotation**. Which mechanism best addresses it?

- A. Envelope encryption
- B. KMS Encrypt
- C. ACM
- D. Secrets Manager

<details>
<summary>Answer and rationale</summary>

**D. Secrets Manager.** Use supported rotation workflow; application fetches current value and caches appropriately.

- **A** is not the best match here: it addresses encrypt large application payload rather than the stated requirement.
- **B** is not the best match here: it addresses direct small plaintext encryption rather than the stated requirement.
- **C** is not the best match here: it addresses public TLS certificate rather than the stated requirement.

</details>

### Q7. Non-secret config or SecureString

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **non-secret config or SecureString**. Which mechanism best addresses it?

- A. Parameter Store
- B. Customer managed KMS key
- C. Encryption boundary
- D. ACM

<details>
<summary>Answer and rationale</summary>

**A. Parameter Store.** Hierarchy and versioning; SecureString uses KMS; prefer AppConfig for controlled feature flag rollout.

- **B** is not the best match here: it addresses customer-controlled key rather than the stated requirement.
- **C** is not the best match here: it addresses client-side vs server-side encryption rather than the stated requirement.
- **D** is not the best match here: it addresses public TLS certificate rather than the stated requirement.

</details>

### Q8. Public TLS certificate

A development team is implementing KMS, Secrets Manager, ACM and data protection. The specific requirement is **public TLS certificate**. Which mechanism best addresses it?

- A. CloudWatch data protection
- B. ACM
- C. KMS Encrypt
- D. Encryption context

<details>
<summary>Answer and rationale</summary>

**B. ACM.** Provision and validate certificate; attach to supported integration; renewal depends on validation/usage; private CA for internal trust.

- **A** is not the best match here: it addresses sensitive logs rather than the stated requirement.
- **C** is not the best match here: it addresses direct small plaintext encryption rather than the stated requirement.
- **D** is not the best match here: it addresses bind ciphertext to metadata rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 2.2, 2.1, 2.3, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Envelope encryption** and verify the expected behavior.
- [ ] Contrast it with **KMS Encrypt** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 2.2, 2.1, 2.3, 4.1.

| Signal | Answer |
|---|---|
| Encrypt large application payload | Envelope encryption |
| Direct small plaintext encryption | KMS Encrypt |
| KMS permission failure | Key policy and IAM |
| Bind ciphertext to metadata | Encryption context |
| Customer-controlled key | Customer managed KMS key |
| Automatic database secret rotation | Secrets Manager |
| Non-secret config or SecureString | Parameter Store |
| Public TLS certificate | ACM |
| Client-side vs server-side encryption | Encryption boundary |
| Sensitive logs | CloudWatch data protection |
| SSH development key | Key pair |
| Certificate mismatch | TLS troubleshooting |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 2.2, 2.1, 2.3, 4.1.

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
- [Cognito and application identity](18-Cognito-and-application-identity.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 2.2, 2.1, 2.3, 4.1.

- [KMS Developer Guide](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **2.2** — Encryption and sensitive data ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.3** — AI security ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
