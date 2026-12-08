# Section 06: Amazon SQS and SNS

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 1.2, 2.1, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages 428–469.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

No major change; messaging optimization consolidated in 4.3. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

SQS is a work-ticket tray; SNS is a dispatcher that sends copies to subscribers. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

### SQS

**Signal:** Work queue. Consumers poll messages, process, then delete using receipt handle; standard delivers at least once with best-effort order.

### Visibility timeout

**Signal:** Message reappears during processing. Set longer than expected processing; extend with ChangeMessageVisibility when needed; not a guarantee against duplicates.

### Long polling

**Signal:** Reduce empty polls. WaitTimeSeconds up to 20 seconds; client HTTP timeout should exceed wait time.

### Dead-letter queue

**Signal:** Poison messages. Redrive policy sets maxReceiveCount; inspect and redrive only after fixing cause.

### FIFO message group

**Signal:** Ordered processing. Ordering within MessageGroupId; multiple groups permit parallelism; deduplication does not remove need for idempotent side effects.

### SNS to multiple SQS queues

**Signal:** Fan-out to independent workers. Each queue retains its own copy; subscription queue policy grants sns:Publish service path via sqs:SendMessage with source ARN.

### SNS subscription filter

**Signal:** Selective fan-out. Filter by message attributes or body depending on filter scope; subscribers receive matching publications.

### SQS batch result

**Signal:** Partial batch failures. Inspect Failed entries even if HTTP success; retry only failed items and protect side effects.

### ApproximateNumberOfMessagesVisible

**Signal:** Queue scaling. Monitor backlog and ApproximateAgeOfOldestMessage; scale workers relative to processing time and downstream capacity.

### SSE-SQS or SSE-KMS

**Signal:** Private queue encryption. KMS policies and permissions must allow service interactions; use queue policy and TLS.

### SNS delivery retry policy

**Signal:** HTTP subscription failures. Delivery policies and subscription DLQ handle failure; SNS is not a polling work queue.

### S3 pointer

**Signal:** Large message. Store payload separately and send reference when message exceeds supported size; confirm current quotas.

## 3. Developer deep dive

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names All
```

```python
import boto3, os
sqs=boto3.client('sqs'); q=os.environ['QUEUE_URL']
for m in sqs.receive_message(QueueUrl=q,WaitTimeSeconds=20,
                             MaxNumberOfMessages=10).get('Messages',[]):
    # Call your durable, idempotent business handler before deleting.
    print(m['MessageId'])
    # sqs.delete_message(QueueUrl=q, ReceiptHandle=m['ReceiptHandle'])
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| SQS message | 1 MiB, not older 256 KB | [AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html) |
| Long poll | 20 s max | [AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html) |
| Retention | 4 days default; 14 days max | [AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-queue-parameters.html) |
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |

### Errors, retries and idempotency

Inspect batch Failed entries; expired receipt handles and throttles require different remediation. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Queue policy permits SNS service principal with aws:SourceArn condition; worker needs receive/delete/change visibility.

### Monitoring and troubleshooting

Queue depth, age, in-flight messages and DLQ; SNS delivery failure metrics.

### Deployment and configuration

Declare queue, DLQ, redrive policy, topic subscriptions and queue policy in IaC.

## 4. Comparison table

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Work queue | SQS | Consumers poll messages, process, then delete using receipt handle; standard delivers at least once with best-effort order. |
| Message reappears during processing | Visibility timeout | Set longer than expected processing; extend with ChangeMessageVisibility when needed; not a guarantee against duplicates. |
| Reduce empty polls | Long polling | WaitTimeSeconds up to 20 seconds; client HTTP timeout should exceed wait time. |
| Poison messages | Dead-letter queue | Redrive policy sets maxReceiveCount; inspect and redrive only after fixing cause. |
| Ordered processing | FIFO message group | Ordering within MessageGroupId; multiple groups permit parallelism; deduplication does not remove need for idempotent side effects. |
| Fan-out to independent workers | SNS to multiple SQS queues | Each queue retains its own copy; subscription queue policy grants sns:Publish service path via sqs:SendMessage with source ARN. |
| Selective fan-out | SNS subscription filter | Filter by message attributes or body depending on filter scope; subscribers receive matching publications. |
| Partial batch failures | SQS batch result | Inspect Failed entries even if HTTP success; retry only failed items and protect side effects. |
| Queue scaling | ApproximateNumberOfMessagesVisible | Monitor backlog and ApproximateAgeOfOldestMessage; scale workers relative to processing time and downstream capacity. |
| Private queue encryption | SSE-SQS or SSE-KMS | KMS policies and permissions must allow service interactions; use queue policy and TLS. |
| HTTP subscription failures | SNS delivery retry policy | Delivery policies and subscription DLQ handle failure; SNS is not a polling work queue. |
| Large message | S3 pointer | Store payload separately and send reference when message exceeds supported size; confirm current quotas. |

## 5. Flow diagram

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

```mermaid
flowchart LR
    A["Producer"] --> B["SNS topic"] --> C["SQS worker"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

- **Work queue** → usually **SQS**. Consumers poll messages, process, then delete using receipt handle; standard delivers at least once with best-effort order.
- **Message reappears during processing** → usually **Visibility timeout**. Set longer than expected processing; extend with ChangeMessageVisibility when needed; not a guarantee against duplicates.
- **Reduce empty polls** → usually **Long polling**. WaitTimeSeconds up to 20 seconds; client HTTP timeout should exceed wait time.
- **Poison messages** → usually **Dead-letter queue**. Redrive policy sets maxReceiveCount; inspect and redrive only after fixing cause.
- **Ordered processing** → usually **FIFO message group**. Ordering within MessageGroupId; multiple groups permit parallelism; deduplication does not remove need for idempotent side effects.
- **Fan-out to independent workers** → usually **SNS to multiple SQS queues**. Each queue retains its own copy; subscription queue policy grants sns:Publish service path via sqs:SendMessage with source ARN.
- **Selective fan-out** → usually **SNS subscription filter**. Filter by message attributes or body depending on filter scope; subscribers receive matching publications.
- **Partial batch failures** → usually **SQS batch result**. Inspect Failed entries even if HTTP success; retry only failed items and protect side effects.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Work queue

A development team is implementing Amazon SQS and SNS. The specific requirement is **work queue**. Which mechanism best addresses it?

- A. SNS delivery retry policy
- B. ApproximateNumberOfMessagesVisible
- C. SQS
- D. Long polling

<details>
<summary>Answer and rationale</summary>

**C. SQS.** Consumers poll messages, process, then delete using receipt handle; standard delivers at least once with best-effort order.

- **A** is not the best match here: it addresses hTTP subscription failures rather than the stated requirement.
- **B** is not the best match here: it addresses queue scaling rather than the stated requirement.
- **D** is not the best match here: it addresses reduce empty polls rather than the stated requirement.

</details>

### Q2. Message reappears during processing

A development team is implementing Amazon SQS and SNS. The specific requirement is **message reappears during processing**. Which mechanism best addresses it?

- A. ApproximateNumberOfMessagesVisible
- B. Visibility timeout
- C. Dead-letter queue
- D. SNS delivery retry policy

<details>
<summary>Answer and rationale</summary>

**B. Visibility timeout.** Set longer than expected processing; extend with ChangeMessageVisibility when needed; not a guarantee against duplicates.

- **A** is not the best match here: it addresses queue scaling rather than the stated requirement.
- **C** is not the best match here: it addresses poison messages rather than the stated requirement.
- **D** is not the best match here: it addresses hTTP subscription failures rather than the stated requirement.

</details>

### Q3. Reduce empty polls

A development team is implementing Amazon SQS and SNS. The specific requirement is **reduce empty polls**. Which mechanism best addresses it?

- A. SNS to multiple SQS queues
- B. Long polling
- C. ApproximateNumberOfMessagesVisible
- D. FIFO message group

<details>
<summary>Answer and rationale</summary>

**B. Long polling.** WaitTimeSeconds up to 20 seconds; client HTTP timeout should exceed wait time.

- **A** is not the best match here: it addresses fan-out to independent workers rather than the stated requirement.
- **C** is not the best match here: it addresses queue scaling rather than the stated requirement.
- **D** is not the best match here: it addresses ordered processing rather than the stated requirement.

</details>

### Q4. Poison messages

A development team is implementing Amazon SQS and SNS. The specific requirement is **poison messages**. Which mechanism best addresses it?

- A. FIFO message group
- B. Dead-letter queue
- C. SSE-SQS or SSE-KMS
- D. SNS delivery retry policy

<details>
<summary>Answer and rationale</summary>

**B. Dead-letter queue.** Redrive policy sets maxReceiveCount; inspect and redrive only after fixing cause.

- **A** is not the best match here: it addresses ordered processing rather than the stated requirement.
- **C** is not the best match here: it addresses private queue encryption rather than the stated requirement.
- **D** is not the best match here: it addresses hTTP subscription failures rather than the stated requirement.

</details>

### Q5. Ordered processing

A development team is implementing Amazon SQS and SNS. The specific requirement is **ordered processing**. Which mechanism best addresses it?

- A. FIFO message group
- B. Visibility timeout
- C. SQS batch result
- D. SNS subscription filter

<details>
<summary>Answer and rationale</summary>

**A. FIFO message group.** Ordering within MessageGroupId; multiple groups permit parallelism; deduplication does not remove need for idempotent side effects.

- **B** is not the best match here: it addresses message reappears during processing rather than the stated requirement.
- **C** is not the best match here: it addresses partial batch failures rather than the stated requirement.
- **D** is not the best match here: it addresses selective fan-out rather than the stated requirement.

</details>

### Q6. Fan-out to independent workers

A development team is implementing Amazon SQS and SNS. The specific requirement is **fan-out to independent workers**. Which mechanism best addresses it?

- A. ApproximateNumberOfMessagesVisible
- B. Dead-letter queue
- C. SNS to multiple SQS queues
- D. Visibility timeout

<details>
<summary>Answer and rationale</summary>

**C. SNS to multiple SQS queues.** Each queue retains its own copy; subscription queue policy grants sns:Publish service path via sqs:SendMessage with source ARN.

- **A** is not the best match here: it addresses queue scaling rather than the stated requirement.
- **B** is not the best match here: it addresses poison messages rather than the stated requirement.
- **D** is not the best match here: it addresses message reappears during processing rather than the stated requirement.

</details>

### Q7. Selective fan-out

A development team is implementing Amazon SQS and SNS. The specific requirement is **selective fan-out**. Which mechanism best addresses it?

- A. SNS delivery retry policy
- B. Dead-letter queue
- C. SNS subscription filter
- D. SNS to multiple SQS queues

<details>
<summary>Answer and rationale</summary>

**C. SNS subscription filter.** Filter by message attributes or body depending on filter scope; subscribers receive matching publications.

- **A** is not the best match here: it addresses hTTP subscription failures rather than the stated requirement.
- **B** is not the best match here: it addresses poison messages rather than the stated requirement.
- **D** is not the best match here: it addresses fan-out to independent workers rather than the stated requirement.

</details>

### Q8. Partial batch failures

A development team is implementing Amazon SQS and SNS. The specific requirement is **partial batch failures**. Which mechanism best addresses it?

- A. SQS batch result
- B. SNS to multiple SQS queues
- C. S3 pointer
- D. Dead-letter queue

<details>
<summary>Answer and rationale</summary>

**A. SQS batch result.** Inspect Failed entries even if HTTP success; retry only failed items and protect side effects.

- **B** is not the best match here: it addresses fan-out to independent workers rather than the stated requirement.
- **C** is not the best match here: it addresses large message rather than the stated requirement.
- **D** is not the best match here: it addresses poison messages rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **SQS** and verify the expected behavior.
- [ ] Contrast it with **Visibility timeout** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Work queue | SQS |
| Message reappears during processing | Visibility timeout |
| Reduce empty polls | Long polling |
| Poison messages | Dead-letter queue |
| Ordered processing | FIFO message group |
| Fan-out to independent workers | SNS to multiple SQS queues |
| Selective fan-out | SNS subscription filter |
| Partial batch failures | SQS batch result |
| Queue scaling | ApproximateNumberOfMessagesVisible |
| Private queue encryption | SSE-SQS or SSE-KMS |
| HTTP subscription failures | SNS delivery retry policy |
| Large message | S3 pointer |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
- [Amazon API Gateway](05-Amazon-API-Gateway.md)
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

> Task mapping: 1.1, 1.2, 2.1, 4.1, 4.3.

- [SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **1.2** — Lambda development ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
