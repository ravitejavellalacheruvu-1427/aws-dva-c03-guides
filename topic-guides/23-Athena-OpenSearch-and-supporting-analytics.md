# Section 23: Athena, OpenSearch and supporting analytics

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** Medium (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 1.3, 2.1, 4.1.  
> **Legacy reading:** personal course slides, pages 872–888.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 1.3, 2.1, 4.1.

No major change identified in comparison; use current scope list. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 1.3, 2.1, 4.1.

A search index finds text quickly; a query engine reads files where they already live. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 1.3, 2.1, 4.1.

### Athena

**Signal:** SQL over files. Run SQL against data in S3 and catalog metadata; query results use configured storage/workgroup behavior.

### StartQueryExecution

**Signal:** Asynchronous query. Poll GetQueryExecution until terminal state; then paginate GetQueryResults; inspect failure reason.

### Partitioning and columnar files

**Signal:** Reduce scanned data. Use partition predicates and formats such as Parquet; avoid SELECT * when unnecessary.

### OpenSearch

**Signal:** Full-text search. Index documents and search text/fields; complement source-of-truth database, not replace it by default.

### Streams and indexing consumer

**Signal:** Synchronize database changes. Transform change events to index updates; handle deletes, duplicates and eventual lag.

### Bulk API item results

**Signal:** Bulk indexing partial failures. Inspect individual operation status; retry transient failures only; use stable document IDs.

### IAM and fine-grained access

**Signal:** Secure search endpoint. Use signed requests or supported auth, TLS, encryption and resource/data policies as applicable.

### Data Firehose

**Signal:** Managed streaming delivery. Buffer and deliver logs/events to supported destinations; inspect delivery errors and backups.

### Index and query diagnostics

**Signal:** Search latency. Inspect cluster/service health, rejected requests, query complexity and shard configuration as applicable.

### S3 result permissions

**Signal:** Result data protection. Athena query authorization alone is insufficient; protect result bucket and KMS keys.

### Athena workgroup

**Signal:** Workgroup control. Configure query settings and controls; use scoped workgroups for environments.

### Athena vs OpenSearch

**Signal:** Service selection. Ad hoc SQL on S3 versus indexed low-latency search; choose based on access pattern.

## 3. Developer deep dive

> Task mapping: 1.1, 1.3, 2.1, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws athena list-work-groups
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.1, 1.3, 2.1, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| SQL over files | Athena | Run SQL against data in S3 and catalog metadata; query results use configured storage/workgroup behavior. |
| Asynchronous query | StartQueryExecution | Poll GetQueryExecution until terminal state; then paginate GetQueryResults; inspect failure reason. |
| Reduce scanned data | Partitioning and columnar files | Use partition predicates and formats such as Parquet; avoid SELECT * when unnecessary. |
| Full-text search | OpenSearch | Index documents and search text/fields; complement source-of-truth database, not replace it by default. |
| Synchronize database changes | Streams and indexing consumer | Transform change events to index updates; handle deletes, duplicates and eventual lag. |
| Bulk indexing partial failures | Bulk API item results | Inspect individual operation status; retry transient failures only; use stable document IDs. |
| Secure search endpoint | IAM and fine-grained access | Use signed requests or supported auth, TLS, encryption and resource/data policies as applicable. |
| Managed streaming delivery | Data Firehose | Buffer and deliver logs/events to supported destinations; inspect delivery errors and backups. |
| Search latency | Index and query diagnostics | Inspect cluster/service health, rejected requests, query complexity and shard configuration as applicable. |
| Result data protection | S3 result permissions | Athena query authorization alone is insufficient; protect result bucket and KMS keys. |
| Workgroup control | Athena workgroup | Configure query settings and controls; use scoped workgroups for environments. |
| Service selection | Athena vs OpenSearch | Ad hoc SQL on S3 versus indexed low-latency search; choose based on access pattern. |

## 5. Flow diagram

> Task mapping: 1.1, 1.3, 2.1, 4.1.

```mermaid
flowchart LR
    A["S3 or change stream"] --> B["Query engine or search index"] --> C["Application"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 1.3, 2.1, 4.1.

- **SQL over files** → usually **Athena**. Run SQL against data in S3 and catalog metadata; query results use configured storage/workgroup behavior.
- **Asynchronous query** → usually **StartQueryExecution**. Poll GetQueryExecution until terminal state; then paginate GetQueryResults; inspect failure reason.
- **Reduce scanned data** → usually **Partitioning and columnar files**. Use partition predicates and formats such as Parquet; avoid SELECT * when unnecessary.
- **Full-text search** → usually **OpenSearch**. Index documents and search text/fields; complement source-of-truth database, not replace it by default.
- **Synchronize database changes** → usually **Streams and indexing consumer**. Transform change events to index updates; handle deletes, duplicates and eventual lag.
- **Bulk indexing partial failures** → usually **Bulk API item results**. Inspect individual operation status; retry transient failures only; use stable document IDs.
- **Secure search endpoint** → usually **IAM and fine-grained access**. Use signed requests or supported auth, TLS, encryption and resource/data policies as applicable.
- **Managed streaming delivery** → usually **Data Firehose**. Buffer and deliver logs/events to supported destinations; inspect delivery errors and backups.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 1.3, 2.1, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. SQL over files

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **sQL over files**. Which mechanism best addresses it?

- A. Athena
- B. StartQueryExecution
- C. Bulk API item results
- D. Partitioning and columnar files

<details>
<summary>Answer and rationale</summary>

**A. Athena.** Run SQL against data in S3 and catalog metadata; query results use configured storage/workgroup behavior.

- **B** is not the best match here: it addresses asynchronous query rather than the stated requirement.
- **C** is not the best match here: it addresses bulk indexing partial failures rather than the stated requirement.
- **D** is not the best match here: it addresses reduce scanned data rather than the stated requirement.

</details>

### Q2. Asynchronous query

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **asynchronous query**. Which mechanism best addresses it?

- A. StartQueryExecution
- B. IAM and fine-grained access
- C. OpenSearch
- D. S3 result permissions

<details>
<summary>Answer and rationale</summary>

**A. StartQueryExecution.** Poll GetQueryExecution until terminal state; then paginate GetQueryResults; inspect failure reason.

- **B** is not the best match here: it addresses secure search endpoint rather than the stated requirement.
- **C** is not the best match here: it addresses full-text search rather than the stated requirement.
- **D** is not the best match here: it addresses result data protection rather than the stated requirement.

</details>

### Q3. Reduce scanned data

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **reduce scanned data**. Which mechanism best addresses it?

- A. Athena
- B. Streams and indexing consumer
- C. Index and query diagnostics
- D. Partitioning and columnar files

<details>
<summary>Answer and rationale</summary>

**D. Partitioning and columnar files.** Use partition predicates and formats such as Parquet; avoid SELECT * when unnecessary.

- **A** is not the best match here: it addresses sQL over files rather than the stated requirement.
- **B** is not the best match here: it addresses synchronize database changes rather than the stated requirement.
- **C** is not the best match here: it addresses search latency rather than the stated requirement.

</details>

### Q4. Full-text search

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **full-text search**. Which mechanism best addresses it?

- A. Data Firehose
- B. OpenSearch
- C. Index and query diagnostics
- D. Athena

<details>
<summary>Answer and rationale</summary>

**B. OpenSearch.** Index documents and search text/fields; complement source-of-truth database, not replace it by default.

- **A** is not the best match here: it addresses managed streaming delivery rather than the stated requirement.
- **C** is not the best match here: it addresses search latency rather than the stated requirement.
- **D** is not the best match here: it addresses sQL over files rather than the stated requirement.

</details>

### Q5. Synchronize database changes

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **synchronize database changes**. Which mechanism best addresses it?

- A. IAM and fine-grained access
- B. Streams and indexing consumer
- C. Athena
- D. OpenSearch

<details>
<summary>Answer and rationale</summary>

**B. Streams and indexing consumer.** Transform change events to index updates; handle deletes, duplicates and eventual lag.

- **A** is not the best match here: it addresses secure search endpoint rather than the stated requirement.
- **C** is not the best match here: it addresses sQL over files rather than the stated requirement.
- **D** is not the best match here: it addresses full-text search rather than the stated requirement.

</details>

### Q6. Bulk indexing partial failures

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **bulk indexing partial failures**. Which mechanism best addresses it?

- A. Bulk API item results
- B. IAM and fine-grained access
- C. Athena vs OpenSearch
- D. Athena workgroup

<details>
<summary>Answer and rationale</summary>

**A. Bulk API item results.** Inspect individual operation status; retry transient failures only; use stable document IDs.

- **B** is not the best match here: it addresses secure search endpoint rather than the stated requirement.
- **C** is not the best match here: it addresses service selection rather than the stated requirement.
- **D** is not the best match here: it addresses workgroup control rather than the stated requirement.

</details>

### Q7. Secure search endpoint

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **secure search endpoint**. Which mechanism best addresses it?

- A. IAM and fine-grained access
- B. Index and query diagnostics
- C. StartQueryExecution
- D. Athena workgroup

<details>
<summary>Answer and rationale</summary>

**A. IAM and fine-grained access.** Use signed requests or supported auth, TLS, encryption and resource/data policies as applicable.

- **B** is not the best match here: it addresses search latency rather than the stated requirement.
- **C** is not the best match here: it addresses asynchronous query rather than the stated requirement.
- **D** is not the best match here: it addresses workgroup control rather than the stated requirement.

</details>

### Q8. Managed streaming delivery

A development team is implementing Athena, OpenSearch and supporting analytics. The specific requirement is **managed streaming delivery**. Which mechanism best addresses it?

- A. Index and query diagnostics
- B. Partitioning and columnar files
- C. Data Firehose
- D. Athena workgroup

<details>
<summary>Answer and rationale</summary>

**C. Data Firehose.** Buffer and deliver logs/events to supported destinations; inspect delivery errors and backups.

- **A** is not the best match here: it addresses search latency rather than the stated requirement.
- **B** is not the best match here: it addresses reduce scanned data rather than the stated requirement.
- **D** is not the best match here: it addresses workgroup control rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 1.3, 2.1, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Athena** and verify the expected behavior.
- [ ] Contrast it with **StartQueryExecution** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 1.3, 2.1, 4.1.

| Signal | Answer |
|---|---|
| SQL over files | Athena |
| Asynchronous query | StartQueryExecution |
| Reduce scanned data | Partitioning and columnar files |
| Full-text search | OpenSearch |
| Synchronize database changes | Streams and indexing consumer |
| Bulk indexing partial failures | Bulk API item results |
| Secure search endpoint | IAM and fine-grained access |
| Managed streaming delivery | Data Firehose |
| Search latency | Index and query diagnostics |
| Result data protection | S3 result permissions |
| Workgroup control | Athena workgroup |
| Service selection | Athena vs OpenSearch |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 1.3, 2.1, 4.1.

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
- [KMS, Secrets Manager, ACM and data protection](19-KMS-Secrets-Manager-ACM-and-data-protection.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)

## 11. References and coverage check

> Task mapping: 1.1, 1.3, 2.1, 4.1.

- [Athena User Guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **1.3** — Application data stores ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
