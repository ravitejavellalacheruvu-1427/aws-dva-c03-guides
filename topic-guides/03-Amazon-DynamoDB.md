# Section 03: Amazon DynamoDB

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.3, 1.2, 2.1, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages 603–656.

## 🆕 What changed in DVA-C03

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

Key design, consistency, query/scan and indexing consolidated into skill 1.3.4. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

A library catalog locates a book using its shelf address instead of inspecting every shelf. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

### GetItem

**Signal:** Known full key. Use partition key and sort key if present; a missing item is not an exception.

### Query

**Signal:** Range within one partition. Partition key equality is required; optional sort-key condition narrows reads before filters.

### Scan

**Signal:** Unknown key lookup. Reads across table or index; filters run after reads and do not save read capacity.

### Global secondary index

**Signal:** Alternate partition key. GSI has its own key schema and can be added later; reads are eventually consistent.

### Local secondary index

**Signal:** Alternate sort key on same partition. LSI shares partition key, created with table; supports strong reads.

### Conditional PutItem

**Signal:** Prevent overwriting existing order. Use attribute_not_exists on key; ConditionalCheckFailedException represents unmet condition.

### Optimistic locking

**Signal:** Concurrent update. Compare version attribute in ConditionExpression and increment on success; re-read and reconcile conflicts.

### TransactWriteItems

**Signal:** All-or-nothing multi-item change. Atomic transaction with condition checks; use ClientRequestToken for supported idempotency.

### UnprocessedItems

**Signal:** Retry partial batch. BatchWriteItem is not atomic; retry only returned unprocessed requests with backoff.

### LastEvaluatedKey

**Signal:** Pagination. Pass ExclusiveStartKey to continue even when filtered page returns no items.

### DAX

**Signal:** Repeated read-heavy workload. In-memory DynamoDB-compatible cache for eventually consistent reads; strong reads bypass cache.

### TTL

**Signal:** Expire old records. Epoch seconds attribute; removal is asynchronous, so exclude expired items in application logic when needed.

### DynamoDB Streams

**Signal:** Database change events. Choose keys/new/old/both image; Lambda polls stream; design consumers for duplicate records.

### On-demand capacity

**Signal:** Unpredictable workload. Pay per request; provisioned capacity uses configured units with optional auto scaling; either can throttle on hot keys.

### High-cardinality partition keys

**Signal:** Hot partition. Spread requests across keys; use write sharding when justified, not Scan or more retries alone.

## 3. Developer deep dive

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws dynamodb describe-table --table-name Orders
```

```python
import boto3
from botocore.exceptions import ClientError
t = boto3.resource('dynamodb').Table('Orders')
try:
    t.put_item(Item={'pk':'order#42','status':'NEW'},
               ConditionExpression='attribute_not_exists(pk)')
except ClientError as e:
    if e.response['Error']['Code'] != 'ConditionalCheckFailedException':
        raise
    print('Order already exists; reconcile previous result')
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Item | 400 KB including attribute names | [AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html) |
| Query/Scan page | 1 MB before filtering | [AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html) |
| BatchWriteItem | 25 operations; 16 MB request | [AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html) |
| BatchGetItem | 100 items; 16 MB response | [AWS](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html) |
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |

### Errors, retries and idempotency

ProvisionedThroughputExceededException / ThrottlingException: backoff; ConditionalCheckFailedException: business conflict, not transient. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Scope dynamodb actions to table and index ARNs; KMS key controls if using customer managed key.

### Monitoring and troubleshooting

ConsumedReadCapacityUnits, ConsumedWriteCapacityUnits, ThrottledRequests, SuccessfulRequestLatency.

### Deployment and configuration

AWS::DynamoDB::Table; explicitly set key schema, capacity mode, TTL and stream configuration.

## 4. Comparison table

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Known full key | GetItem | Use partition key and sort key if present; a missing item is not an exception. |
| Range within one partition | Query | Partition key equality is required; optional sort-key condition narrows reads before filters. |
| Unknown key lookup | Scan | Reads across table or index; filters run after reads and do not save read capacity. |
| Alternate partition key | Global secondary index | GSI has its own key schema and can be added later; reads are eventually consistent. |
| Alternate sort key on same partition | Local secondary index | LSI shares partition key, created with table; supports strong reads. |
| Prevent overwriting existing order | Conditional PutItem | Use attribute_not_exists on key; ConditionalCheckFailedException represents unmet condition. |
| Concurrent update | Optimistic locking | Compare version attribute in ConditionExpression and increment on success; re-read and reconcile conflicts. |
| All-or-nothing multi-item change | TransactWriteItems | Atomic transaction with condition checks; use ClientRequestToken for supported idempotency. |
| Retry partial batch | UnprocessedItems | BatchWriteItem is not atomic; retry only returned unprocessed requests with backoff. |
| Pagination | LastEvaluatedKey | Pass ExclusiveStartKey to continue even when filtered page returns no items. |
| Repeated read-heavy workload | DAX | In-memory DynamoDB-compatible cache for eventually consistent reads; strong reads bypass cache. |
| Expire old records | TTL | Epoch seconds attribute; removal is asynchronous, so exclude expired items in application logic when needed. |
| Database change events | DynamoDB Streams | Choose keys/new/old/both image; Lambda polls stream; design consumers for duplicate records. |
| Unpredictable workload | On-demand capacity | Pay per request; provisioned capacity uses configured units with optional auto scaling; either can throttle on hot keys. |
| Hot partition | High-cardinality partition keys | Spread requests across keys; use write sharding when justified, not Scan or more retries alone. |

## 5. Flow diagram

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

```mermaid
flowchart LR
    A["Application"] --> B["DynamoDB table"] --> C["Streams consumer"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

- **Known full key** → usually **GetItem**. Use partition key and sort key if present; a missing item is not an exception.
- **Range within one partition** → usually **Query**. Partition key equality is required; optional sort-key condition narrows reads before filters.
- **Unknown key lookup** → usually **Scan**. Reads across table or index; filters run after reads and do not save read capacity.
- **Alternate partition key** → usually **Global secondary index**. GSI has its own key schema and can be added later; reads are eventually consistent.
- **Alternate sort key on same partition** → usually **Local secondary index**. LSI shares partition key, created with table; supports strong reads.
- **Prevent overwriting existing order** → usually **Conditional PutItem**. Use attribute_not_exists on key; ConditionalCheckFailedException represents unmet condition.
- **Concurrent update** → usually **Optimistic locking**. Compare version attribute in ConditionExpression and increment on success; re-read and reconcile conflicts.
- **All-or-nothing multi-item change** → usually **TransactWriteItems**. Atomic transaction with condition checks; use ClientRequestToken for supported idempotency.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Known full key

A development team is implementing Amazon DynamoDB. The specific requirement is **known full key**. Which mechanism best addresses it?

- A. GetItem
- B. DAX
- C. LastEvaluatedKey
- D. Local secondary index

<details>
<summary>Answer and rationale</summary>

**A. GetItem.** Use partition key and sort key if present; a missing item is not an exception.

- **B** is not the best match here: it addresses repeated read-heavy workload rather than the stated requirement.
- **C** is not the best match here: it addresses pagination rather than the stated requirement.
- **D** is not the best match here: it addresses alternate sort key on same partition rather than the stated requirement.

</details>

### Q2. Range within one partition

A development team is implementing Amazon DynamoDB. The specific requirement is **range within one partition**. Which mechanism best addresses it?

- A. Scan
- B. DAX
- C. TTL
- D. Query

<details>
<summary>Answer and rationale</summary>

**D. Query.** Partition key equality is required; optional sort-key condition narrows reads before filters.

- **A** is not the best match here: it addresses unknown key lookup rather than the stated requirement.
- **B** is not the best match here: it addresses repeated read-heavy workload rather than the stated requirement.
- **C** is not the best match here: it addresses expire old records rather than the stated requirement.

</details>

### Q3. Unknown key lookup

A development team is implementing Amazon DynamoDB. The specific requirement is **unknown key lookup**. Which mechanism best addresses it?

- A. Scan
- B. LastEvaluatedKey
- C. Local secondary index
- D. On-demand capacity

<details>
<summary>Answer and rationale</summary>

**A. Scan.** Reads across table or index; filters run after reads and do not save read capacity.

- **B** is not the best match here: it addresses pagination rather than the stated requirement.
- **C** is not the best match here: it addresses alternate sort key on same partition rather than the stated requirement.
- **D** is not the best match here: it addresses unpredictable workload rather than the stated requirement.

</details>

### Q4. Alternate partition key

A development team is implementing Amazon DynamoDB. The specific requirement is **alternate partition key**. Which mechanism best addresses it?

- A. Scan
- B. Global secondary index
- C. TTL
- D. TransactWriteItems

<details>
<summary>Answer and rationale</summary>

**B. Global secondary index.** GSI has its own key schema and can be added later; reads are eventually consistent.

- **A** is not the best match here: it addresses unknown key lookup rather than the stated requirement.
- **C** is not the best match here: it addresses expire old records rather than the stated requirement.
- **D** is not the best match here: it addresses all-or-nothing multi-item change rather than the stated requirement.

</details>

### Q5. Alternate sort key on same partition

A development team is implementing Amazon DynamoDB. The specific requirement is **alternate sort key on same partition**. Which mechanism best addresses it?

- A. High-cardinality partition keys
- B. TransactWriteItems
- C. LastEvaluatedKey
- D. Local secondary index

<details>
<summary>Answer and rationale</summary>

**D. Local secondary index.** LSI shares partition key, created with table; supports strong reads.

- **A** is not the best match here: it addresses hot partition rather than the stated requirement.
- **B** is not the best match here: it addresses all-or-nothing multi-item change rather than the stated requirement.
- **C** is not the best match here: it addresses pagination rather than the stated requirement.

</details>

### Q6. Prevent overwriting existing order

A development team is implementing Amazon DynamoDB. The specific requirement is **prevent overwriting existing order**. Which mechanism best addresses it?

- A. On-demand capacity
- B. DAX
- C. Scan
- D. Conditional PutItem

<details>
<summary>Answer and rationale</summary>

**D. Conditional PutItem.** Use attribute_not_exists on key; ConditionalCheckFailedException represents unmet condition.

- **A** is not the best match here: it addresses unpredictable workload rather than the stated requirement.
- **B** is not the best match here: it addresses repeated read-heavy workload rather than the stated requirement.
- **C** is not the best match here: it addresses unknown key lookup rather than the stated requirement.

</details>

### Q7. Concurrent update

A development team is implementing Amazon DynamoDB. The specific requirement is **concurrent update**. Which mechanism best addresses it?

- A. Optimistic locking
- B. High-cardinality partition keys
- C. Local secondary index
- D. UnprocessedItems

<details>
<summary>Answer and rationale</summary>

**A. Optimistic locking.** Compare version attribute in ConditionExpression and increment on success; re-read and reconcile conflicts.

- **B** is not the best match here: it addresses hot partition rather than the stated requirement.
- **C** is not the best match here: it addresses alternate sort key on same partition rather than the stated requirement.
- **D** is not the best match here: it addresses retry partial batch rather than the stated requirement.

</details>

### Q8. All-or-nothing multi-item change

A development team is implementing Amazon DynamoDB. The specific requirement is **all-or-nothing multi-item change**. Which mechanism best addresses it?

- A. DynamoDB Streams
- B. Optimistic locking
- C. TransactWriteItems
- D. DAX

<details>
<summary>Answer and rationale</summary>

**C. TransactWriteItems.** Atomic transaction with condition checks; use ClientRequestToken for supported idempotency.

- **A** is not the best match here: it addresses database change events rather than the stated requirement.
- **B** is not the best match here: it addresses concurrent update rather than the stated requirement.
- **D** is not the best match here: it addresses repeated read-heavy workload rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **GetItem** and verify the expected behavior.
- [ ] Contrast it with **Query** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Known full key | GetItem |
| Range within one partition | Query |
| Unknown key lookup | Scan |
| Alternate partition key | Global secondary index |
| Alternate sort key on same partition | Local secondary index |
| Prevent overwriting existing order | Conditional PutItem |
| Concurrent update | Optimistic locking |
| All-or-nothing multi-item change | TransactWriteItems |
| Retry partial batch | UnprocessedItems |
| Pagination | LastEvaluatedKey |
| Repeated read-heavy workload | DAX |
| Expire old records | TTL |
| Database change events | DynamoDB Streams |
| Unpredictable workload | On-demand capacity |
| Hot partition | High-cardinality partition keys |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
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

> Task mapping: 1.3, 1.2, 2.1, 4.1, 4.3.

- [DynamoDB Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.3** — Application data stores ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **1.2** — Lambda development ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
