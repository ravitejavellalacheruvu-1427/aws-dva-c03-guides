# Section 02: AWS Lambda

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages 528–602.

## 🆕 What changed in DVA-C03

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

Performance tuning moved to 4.3; SAM unit testing moved to 3.2; container packaging and AI testing gain emphasis. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

A kitchen opens a workbench for each order, then may reuse it for another. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

### RequestResponse

**Signal:** Synchronous request. Caller waits; caller handles errors and retries. API response may be successful while FunctionError reports handler failure.

### Event invocation

**Signal:** Asynchronous event. Lambda queues event and retries function errors by default; configure event age, retries and failure destinations.

### Event source mapping

**Signal:** Queue or stream trigger. Lambda polls SQS, Kinesis or DynamoDB Streams, invokes batches and manages progress; source-specific retry behavior applies.

### ReportBatchItemFailures

**Signal:** Partial SQS batch failure. Return failed message identifiers and configure function response types to avoid retrying successful records.

### Idempotent handler

**Signal:** Duplicate event. Use a durable event key and conditional persistence; execution environment memory is not reliable deduplication.

### Provisioned concurrency

**Signal:** Cold start latency. Pre-initialize execution environments for a published version or alias; reserved concurrency alone does not prewarm.

### Reserved concurrency

**Signal:** Protect downstream database. Reserve and cap function concurrency; use pooling, RDS Proxy and backpressure as appropriate.

### VPC configuration

**Signal:** Private database access. Use subnets and security groups plus ENI permissions; public subnet alone does not give Lambda internet access.

### Lambda layers

**Signal:** Reusable dependencies. Package dependencies for ZIP functions; container images include dependencies in the image instead.

### Initialize outside handler

**Signal:** Reusable SDK connection. Execution environment may be reused; never store per-user sensitive state globally.

### Version and alias

**Signal:** Controlled release. Published version is immutable; alias points to version and may shift traffic between versions; $LATEST is mutable.

### CloudWatch Errors and logs

**Signal:** Failure investigation. Check request ID, timeout, memory, throttles, permissions and event shape; trace downstream calls.

### /tmp storage

**Signal:** Temporary scratch files. May persist across warm invocations but is not durable; use EFS or S3 when appropriate.

### On-failure destination

**Signal:** Async failure details. Invocation record contains request and response context; asynchronous DLQ primarily captures original event.

## 3. Developer deep dive

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws lambda get-function-configuration --function-name ExampleFunction
```

```python
import boto3, json
r = boto3.client('lambda').invoke(FunctionName='ExampleFunction',
    InvocationType='RequestResponse', Payload=json.dumps({'id':'42'}).encode())
if 'FunctionError' in r:
    raise RuntimeError(r['Payload'].read())
print(r['Payload'].read())
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Function timeout | 1,800 s; managed instances have specific longer async limits | [AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) |
| Memory | 128–10,240 MB | [AWS](https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html) |
| Payload | 6 MB synchronous request/response; 1 MB async; streaming response has separate limit | [AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) |
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) |

### Errors, retries and idempotency

TooManyRequestsException: inspect concurrency; function errors may appear in successful Invoke response. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Execution role controls outbound API calls; function resource policy controls service/cross-account invocation.

### Monitoring and troubleshooting

Errors, Duration, Throttles, ConcurrentExecutions, IteratorAge; REPORT lines show memory and duration.

### Deployment and configuration

Use SAM version/alias and DeploymentPreference for controlled releases.

## 4. Comparison table

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Synchronous request | RequestResponse | Caller waits; caller handles errors and retries. API response may be successful while FunctionError reports handler failure. |
| Asynchronous event | Event invocation | Lambda queues event and retries function errors by default; configure event age, retries and failure destinations. |
| Queue or stream trigger | Event source mapping | Lambda polls SQS, Kinesis or DynamoDB Streams, invokes batches and manages progress; source-specific retry behavior applies. |
| Partial SQS batch failure | ReportBatchItemFailures | Return failed message identifiers and configure function response types to avoid retrying successful records. |
| Duplicate event | Idempotent handler | Use a durable event key and conditional persistence; execution environment memory is not reliable deduplication. |
| Cold start latency | Provisioned concurrency | Pre-initialize execution environments for a published version or alias; reserved concurrency alone does not prewarm. |
| Protect downstream database | Reserved concurrency | Reserve and cap function concurrency; use pooling, RDS Proxy and backpressure as appropriate. |
| Private database access | VPC configuration | Use subnets and security groups plus ENI permissions; public subnet alone does not give Lambda internet access. |
| Reusable dependencies | Lambda layers | Package dependencies for ZIP functions; container images include dependencies in the image instead. |
| Reusable SDK connection | Initialize outside handler | Execution environment may be reused; never store per-user sensitive state globally. |
| Controlled release | Version and alias | Published version is immutable; alias points to version and may shift traffic between versions; $LATEST is mutable. |
| Failure investigation | CloudWatch Errors and logs | Check request ID, timeout, memory, throttles, permissions and event shape; trace downstream calls. |
| Temporary scratch files | /tmp storage | May persist across warm invocations but is not durable; use EFS or S3 when appropriate. |
| Async failure details | On-failure destination | Invocation record contains request and response context; asynchronous DLQ primarily captures original event. |

## 5. Flow diagram

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

```mermaid
flowchart LR
    A["Event source"] --> B["Lambda handler"] --> C["Downstream service"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

- **Synchronous request** → usually **RequestResponse**. Caller waits; caller handles errors and retries. API response may be successful while FunctionError reports handler failure.
- **Asynchronous event** → usually **Event invocation**. Lambda queues event and retries function errors by default; configure event age, retries and failure destinations.
- **Queue or stream trigger** → usually **Event source mapping**. Lambda polls SQS, Kinesis or DynamoDB Streams, invokes batches and manages progress; source-specific retry behavior applies.
- **Partial SQS batch failure** → usually **ReportBatchItemFailures**. Return failed message identifiers and configure function response types to avoid retrying successful records.
- **Duplicate event** → usually **Idempotent handler**. Use a durable event key and conditional persistence; execution environment memory is not reliable deduplication.
- **Cold start latency** → usually **Provisioned concurrency**. Pre-initialize execution environments for a published version or alias; reserved concurrency alone does not prewarm.
- **Protect downstream database** → usually **Reserved concurrency**. Reserve and cap function concurrency; use pooling, RDS Proxy and backpressure as appropriate.
- **Private database access** → usually **VPC configuration**. Use subnets and security groups plus ENI permissions; public subnet alone does not give Lambda internet access.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Synchronous request

A development team is implementing AWS Lambda. The specific requirement is **synchronous request**. Which mechanism best addresses it?

- A. /tmp storage
- B. Event invocation
- C. RequestResponse
- D. Event source mapping

<details>
<summary>Answer and rationale</summary>

**C. RequestResponse.** Caller waits; caller handles errors and retries. API response may be successful while FunctionError reports handler failure.

- **A** is not the best match here: it addresses temporary scratch files rather than the stated requirement.
- **B** is not the best match here: it addresses asynchronous event rather than the stated requirement.
- **D** is not the best match here: it addresses queue or stream trigger rather than the stated requirement.

</details>

### Q2. Asynchronous event

A development team is implementing AWS Lambda. The specific requirement is **asynchronous event**. Which mechanism best addresses it?

- A. Provisioned concurrency
- B. Idempotent handler
- C. Version and alias
- D. Event invocation

<details>
<summary>Answer and rationale</summary>

**D. Event invocation.** Lambda queues event and retries function errors by default; configure event age, retries and failure destinations.

- **A** is not the best match here: it addresses cold start latency rather than the stated requirement.
- **B** is not the best match here: it addresses duplicate event rather than the stated requirement.
- **C** is not the best match here: it addresses controlled release rather than the stated requirement.

</details>

### Q3. Queue or stream trigger

A development team is implementing AWS Lambda. The specific requirement is **queue or stream trigger**. Which mechanism best addresses it?

- A. Event source mapping
- B. VPC configuration
- C. On-failure destination
- D. CloudWatch Errors and logs

<details>
<summary>Answer and rationale</summary>

**A. Event source mapping.** Lambda polls SQS, Kinesis or DynamoDB Streams, invokes batches and manages progress; source-specific retry behavior applies.

- **B** is not the best match here: it addresses private database access rather than the stated requirement.
- **C** is not the best match here: it addresses async failure details rather than the stated requirement.
- **D** is not the best match here: it addresses failure investigation rather than the stated requirement.

</details>

### Q4. Partial SQS batch failure

A development team is implementing AWS Lambda. The specific requirement is **partial SQS batch failure**. Which mechanism best addresses it?

- A. RequestResponse
- B. Provisioned concurrency
- C. Initialize outside handler
- D. ReportBatchItemFailures

<details>
<summary>Answer and rationale</summary>

**D. ReportBatchItemFailures.** Return failed message identifiers and configure function response types to avoid retrying successful records.

- **A** is not the best match here: it addresses synchronous request rather than the stated requirement.
- **B** is not the best match here: it addresses cold start latency rather than the stated requirement.
- **C** is not the best match here: it addresses reusable SDK connection rather than the stated requirement.

</details>

### Q5. Duplicate event

A development team is implementing AWS Lambda. The specific requirement is **duplicate event**. Which mechanism best addresses it?

- A. /tmp storage
- B. Idempotent handler
- C. VPC configuration
- D. Reserved concurrency

<details>
<summary>Answer and rationale</summary>

**B. Idempotent handler.** Use a durable event key and conditional persistence; execution environment memory is not reliable deduplication.

- **A** is not the best match here: it addresses temporary scratch files rather than the stated requirement.
- **C** is not the best match here: it addresses private database access rather than the stated requirement.
- **D** is not the best match here: it addresses protect downstream database rather than the stated requirement.

</details>

### Q6. Cold start latency

A development team is implementing AWS Lambda. The specific requirement is **cold start latency**. Which mechanism best addresses it?

- A. On-failure destination
- B. Provisioned concurrency
- C. RequestResponse
- D. ReportBatchItemFailures

<details>
<summary>Answer and rationale</summary>

**B. Provisioned concurrency.** Pre-initialize execution environments for a published version or alias; reserved concurrency alone does not prewarm.

- **A** is not the best match here: it addresses async failure details rather than the stated requirement.
- **C** is not the best match here: it addresses synchronous request rather than the stated requirement.
- **D** is not the best match here: it addresses partial SQS batch failure rather than the stated requirement.

</details>

### Q7. Protect downstream database

A development team is implementing AWS Lambda. The specific requirement is **protect downstream database**. Which mechanism best addresses it?

- A. Event source mapping
- B. Reserved concurrency
- C. /tmp storage
- D. Initialize outside handler

<details>
<summary>Answer and rationale</summary>

**B. Reserved concurrency.** Reserve and cap function concurrency; use pooling, RDS Proxy and backpressure as appropriate.

- **A** is not the best match here: it addresses queue or stream trigger rather than the stated requirement.
- **C** is not the best match here: it addresses temporary scratch files rather than the stated requirement.
- **D** is not the best match here: it addresses reusable SDK connection rather than the stated requirement.

</details>

### Q8. Private database access

A development team is implementing AWS Lambda. The specific requirement is **private database access**. Which mechanism best addresses it?

- A. VPC configuration
- B. Lambda layers
- C. Initialize outside handler
- D. Reserved concurrency

<details>
<summary>Answer and rationale</summary>

**A. VPC configuration.** Use subnets and security groups plus ENI permissions; public subnet alone does not give Lambda internet access.

- **B** is not the best match here: it addresses reusable dependencies rather than the stated requirement.
- **C** is not the best match here: it addresses reusable SDK connection rather than the stated requirement.
- **D** is not the best match here: it addresses protect downstream database rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **RequestResponse** and verify the expected behavior.
- [ ] Contrast it with **Event invocation** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Synchronous request | RequestResponse |
| Asynchronous event | Event invocation |
| Queue or stream trigger | Event source mapping |
| Partial SQS batch failure | ReportBatchItemFailures |
| Duplicate event | Idempotent handler |
| Cold start latency | Provisioned concurrency |
| Protect downstream database | Reserved concurrency |
| Private database access | VPC configuration |
| Reusable dependencies | Lambda layers |
| Reusable SDK connection | Initialize outside handler |
| Controlled release | Version and alias |
| Failure investigation | CloudWatch Errors and logs |
| Temporary scratch files | /tmp storage |
| Async failure details | On-failure destination |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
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

> Task mapping: 1.2, 2.1, 3.1, 3.2, 3.3, 4.1, 4.3.

- [Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.2** — Lambda development ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
