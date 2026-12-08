# Section 07: Kinesis Data Streams and Data Firehose

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 4 (22%).  
> **Tasks:** 1.1, 1.2, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages 428–469.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 1.2, 4.1, 4.3.

No major change to streaming fundamentals. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 1.2, 4.1, 4.3.

A conveyor belt retains records so multiple readers can revisit them. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 1.2, 4.1, 4.3.

### Kinesis Data Streams

**Signal:** Replay records. Records retained for configurable period; consumers track positions independently.

### Partition key

**Signal:** Ordering by customer. Same partition key maps to shard; ordering is shard-specific, not global; concurrent retries can affect producer order.

### Shard distribution

**Signal:** Write throttling. Check partition skew and throughput; increase capacity or distribute keys; retry failed records with jitter.

### PutRecords result

**Signal:** Batch producer failure. Inspect each record ErrorCode; only retry failures, preserving ordering requirements.

### Enhanced fan-out

**Signal:** Independent low-latency consumers. Dedicated consumer read throughput per shard rather than shared GetRecords throughput.

### Kinesis Client Library

**Signal:** Checkpointing. Tracks shard progress and worker leases; checkpoint after successful processing.

### Amazon Data Firehose

**Signal:** Managed delivery to S3. Buffers and delivers to configured destination; optional transformation and format conversion; not a replayable stream API.

### Batch retry configuration

**Signal:** Lambda stream consumer failure. Use bisect, record age/retry bounds and partial failures as applicable; poison record can block shard progress.

### IteratorAgeMilliseconds

**Signal:** Consumer backlog. Growing iterator age indicates lag; check throttles, batch duration and downstream processing.

### On-demand vs provisioned

**Signal:** Capacity choice. Provisioned shards require capacity management; on-demand manages capacity but still has quotas.

### KMS and IAM

**Signal:** Secure stream data. Grant producer PutRecord(s), consumer read operations, required KMS rights; do not grant wildcard unnecessarily.

### PutRecord

**Signal:** Ordered single writes. Use appropriate sequencing controls; PutRecords optimizes batching but does not guarantee strict ordering across retries.

## 3. Developer deep dive

> Task mapping: 1.1, 1.2, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws kinesis describe-stream-summary --stream-name ExampleStream
```

```python
import boto3
k=boto3.client('kinesis')
r=k.put_records(StreamName='ExampleStream',Records=[
    {'Data':b'{"id":42}','PartitionKey':'customer-1'}])
print(r['FailedRecordCount']) # Retry only corresponding failed records.
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) |

### Errors, retries and idempotency

ProvisionedThroughputExceededException and per-record failures: jitter and partition review. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Scope producer/consumer and KMS permissions separately.

### Monitoring and troubleshooting

IncomingBytes, WriteProvisionedThroughputExceeded, IteratorAgeMilliseconds.

### Deployment and configuration

Configure stream mode, retention, encryption and event source mapping.

## 4. Comparison table

> Task mapping: 1.1, 1.2, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Replay records | Kinesis Data Streams | Records retained for configurable period; consumers track positions independently. |
| Ordering by customer | Partition key | Same partition key maps to shard; ordering is shard-specific, not global; concurrent retries can affect producer order. |
| Write throttling | Shard distribution | Check partition skew and throughput; increase capacity or distribute keys; retry failed records with jitter. |
| Batch producer failure | PutRecords result | Inspect each record ErrorCode; only retry failures, preserving ordering requirements. |
| Independent low-latency consumers | Enhanced fan-out | Dedicated consumer read throughput per shard rather than shared GetRecords throughput. |
| Checkpointing | Kinesis Client Library | Tracks shard progress and worker leases; checkpoint after successful processing. |
| Managed delivery to S3 | Amazon Data Firehose | Buffers and delivers to configured destination; optional transformation and format conversion; not a replayable stream API. |
| Lambda stream consumer failure | Batch retry configuration | Use bisect, record age/retry bounds and partial failures as applicable; poison record can block shard progress. |
| Consumer backlog | IteratorAgeMilliseconds | Growing iterator age indicates lag; check throttles, batch duration and downstream processing. |
| Capacity choice | On-demand vs provisioned | Provisioned shards require capacity management; on-demand manages capacity but still has quotas. |
| Secure stream data | KMS and IAM | Grant producer PutRecord(s), consumer read operations, required KMS rights; do not grant wildcard unnecessarily. |
| Ordered single writes | PutRecord | Use appropriate sequencing controls; PutRecords optimizes batching but does not guarantee strict ordering across retries. |

## 5. Flow diagram

> Task mapping: 1.1, 1.2, 4.1, 4.3.

```mermaid
flowchart LR
    A["Producer"] --> B["Kinesis stream"] --> C["Consumer"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 1.2, 4.1, 4.3.

- **Replay records** → usually **Kinesis Data Streams**. Records retained for configurable period; consumers track positions independently.
- **Ordering by customer** → usually **Partition key**. Same partition key maps to shard; ordering is shard-specific, not global; concurrent retries can affect producer order.
- **Write throttling** → usually **Shard distribution**. Check partition skew and throughput; increase capacity or distribute keys; retry failed records with jitter.
- **Batch producer failure** → usually **PutRecords result**. Inspect each record ErrorCode; only retry failures, preserving ordering requirements.
- **Independent low-latency consumers** → usually **Enhanced fan-out**. Dedicated consumer read throughput per shard rather than shared GetRecords throughput.
- **Checkpointing** → usually **Kinesis Client Library**. Tracks shard progress and worker leases; checkpoint after successful processing.
- **Managed delivery to S3** → usually **Amazon Data Firehose**. Buffers and delivers to configured destination; optional transformation and format conversion; not a replayable stream API.
- **Lambda stream consumer failure** → usually **Batch retry configuration**. Use bisect, record age/retry bounds and partial failures as applicable; poison record can block shard progress.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 1.2, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Replay records

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **replay records**. Which mechanism best addresses it?

- A. Amazon Data Firehose
- B. PutRecords result
- C. Batch retry configuration
- D. Kinesis Data Streams

<details>
<summary>Answer and rationale</summary>

**D. Kinesis Data Streams.** Records retained for configurable period; consumers track positions independently.

- **A** is not the best match here: it addresses managed delivery to S3 rather than the stated requirement.
- **B** is not the best match here: it addresses batch producer failure rather than the stated requirement.
- **C** is not the best match here: it addresses lambda stream consumer failure rather than the stated requirement.

</details>

### Q2. Ordering by customer

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **ordering by customer**. Which mechanism best addresses it?

- A. Kinesis Data Streams
- B. KMS and IAM
- C. Partition key
- D. Amazon Data Firehose

<details>
<summary>Answer and rationale</summary>

**C. Partition key.** Same partition key maps to shard; ordering is shard-specific, not global; concurrent retries can affect producer order.

- **A** is not the best match here: it addresses replay records rather than the stated requirement.
- **B** is not the best match here: it addresses secure stream data rather than the stated requirement.
- **D** is not the best match here: it addresses managed delivery to S3 rather than the stated requirement.

</details>

### Q3. Write throttling

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **write throttling**. Which mechanism best addresses it?

- A. PutRecord
- B. Partition key
- C. Shard distribution
- D. Batch retry configuration

<details>
<summary>Answer and rationale</summary>

**C. Shard distribution.** Check partition skew and throughput; increase capacity or distribute keys; retry failed records with jitter.

- **A** is not the best match here: it addresses ordered single writes rather than the stated requirement.
- **B** is not the best match here: it addresses ordering by customer rather than the stated requirement.
- **D** is not the best match here: it addresses lambda stream consumer failure rather than the stated requirement.

</details>

### Q4. Batch producer failure

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **batch producer failure**. Which mechanism best addresses it?

- A. Partition key
- B. PutRecords result
- C. KMS and IAM
- D. Kinesis Data Streams

<details>
<summary>Answer and rationale</summary>

**B. PutRecords result.** Inspect each record ErrorCode; only retry failures, preserving ordering requirements.

- **A** is not the best match here: it addresses ordering by customer rather than the stated requirement.
- **C** is not the best match here: it addresses secure stream data rather than the stated requirement.
- **D** is not the best match here: it addresses replay records rather than the stated requirement.

</details>

### Q5. Independent low-latency consumers

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **independent low-latency consumers**. Which mechanism best addresses it?

- A. KMS and IAM
- B. PutRecord
- C. Batch retry configuration
- D. Enhanced fan-out

<details>
<summary>Answer and rationale</summary>

**D. Enhanced fan-out.** Dedicated consumer read throughput per shard rather than shared GetRecords throughput.

- **A** is not the best match here: it addresses secure stream data rather than the stated requirement.
- **B** is not the best match here: it addresses ordered single writes rather than the stated requirement.
- **C** is not the best match here: it addresses lambda stream consumer failure rather than the stated requirement.

</details>

### Q6. Checkpointing

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **checkpointing**. Which mechanism best addresses it?

- A. On-demand vs provisioned
- B. Shard distribution
- C. Kinesis Client Library
- D. Enhanced fan-out

<details>
<summary>Answer and rationale</summary>

**C. Kinesis Client Library.** Tracks shard progress and worker leases; checkpoint after successful processing.

- **A** is not the best match here: it addresses capacity choice rather than the stated requirement.
- **B** is not the best match here: it addresses write throttling rather than the stated requirement.
- **D** is not the best match here: it addresses independent low-latency consumers rather than the stated requirement.

</details>

### Q7. Managed delivery to S3

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **managed delivery to S3**. Which mechanism best addresses it?

- A. On-demand vs provisioned
- B. Enhanced fan-out
- C. Amazon Data Firehose
- D. KMS and IAM

<details>
<summary>Answer and rationale</summary>

**C. Amazon Data Firehose.** Buffers and delivers to configured destination; optional transformation and format conversion; not a replayable stream API.

- **A** is not the best match here: it addresses capacity choice rather than the stated requirement.
- **B** is not the best match here: it addresses independent low-latency consumers rather than the stated requirement.
- **D** is not the best match here: it addresses secure stream data rather than the stated requirement.

</details>

### Q8. Lambda stream consumer failure

A development team is implementing Kinesis Data Streams and Data Firehose. The specific requirement is **lambda stream consumer failure**. Which mechanism best addresses it?

- A. Kinesis Client Library
- B. On-demand vs provisioned
- C. Partition key
- D. Batch retry configuration

<details>
<summary>Answer and rationale</summary>

**D. Batch retry configuration.** Use bisect, record age/retry bounds and partial failures as applicable; poison record can block shard progress.

- **A** is not the best match here: it addresses checkpointing rather than the stated requirement.
- **B** is not the best match here: it addresses capacity choice rather than the stated requirement.
- **C** is not the best match here: it addresses ordering by customer rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 1.2, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Kinesis Data Streams** and verify the expected behavior.
- [ ] Contrast it with **Partition key** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 1.2, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Replay records | Kinesis Data Streams |
| Ordering by customer | Partition key |
| Write throttling | Shard distribution |
| Batch producer failure | PutRecords result |
| Independent low-latency consumers | Enhanced fan-out |
| Checkpointing | Kinesis Client Library |
| Managed delivery to S3 | Amazon Data Firehose |
| Lambda stream consumer failure | Batch retry configuration |
| Consumer backlog | IteratorAgeMilliseconds |
| Capacity choice | On-demand vs provisioned |
| Secure stream data | KMS and IAM |
| Ordered single writes | PutRecord |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 1.2, 4.1, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
- [Amazon API Gateway](05-Amazon-API-Gateway.md)
- [Amazon SQS and SNS](06-Amazon-SQS-and-SNS.md)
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

> Task mapping: 1.1, 1.2, 4.1, 4.3.

- [Kinesis Developer Guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **1.2** — Lambda development ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
