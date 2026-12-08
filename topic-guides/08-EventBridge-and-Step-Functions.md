# Section 08: EventBridge and Step Functions

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 1.2, 2.1, 4.1.  
> **Legacy reading:** personal course slides, pages 428–469; 782–804.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 1.2, 2.1, 4.1.

No major change; event-driven workflows explicitly appear under 1.1. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 1.2, 2.1, 4.1.

An event router sorts notices; a workflow controller follows a checklist with branches. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 1.2, 2.1, 4.1.

### EventBridge event pattern

**Signal:** Route by event content. Match source, detail-type and detail fields; rules target AWS services and other endpoints.

### EventBridge Scheduler

**Signal:** Scheduled invocation. Use schedule expression, execution role and target; configure flexible window and retries as appropriate.

### EventBridge archive and replay

**Signal:** Reprocess recorded events. Archive selected events for replay; replay may duplicate side effects; not a work queue.

### PutEvents entries

**Signal:** Publish partial failure. Inspect FailedEntryCount and individual entry results; retry failed events only.

### Step Functions

**Signal:** Orchestrate multiple steps. Amazon States Language supports Task, Choice, Wait, Parallel, Map, Pass, Succeed and Fail.

### Retry

**Signal:** Handle transient task errors. Configure ErrorEquals, IntervalSeconds, BackoffRate and MaxAttempts; Catch handles remaining error paths.

### Standard workflow

**Signal:** Long-running durable workflow. Durable execution history and long duration; service integration retries still require idempotency.

### Express workflow

**Signal:** High-volume short workflow. Short duration; asynchronous at-least-once, synchronous at-most-once execution semantics; monitor with logs.

### Task token callback

**Signal:** Wait for external approval. External worker returns token via SendTaskSuccess or SendTaskFailure; restrict token access.

### Input/output processing

**Signal:** Transform state payload. Use JSONPath InputPath, Parameters, ResultPath and OutputPath or JSONata where configured; avoid mixing syntaxes.

### Distributed Map

**Signal:** Large distributed item list. Process large datasets using child executions when appropriate; control concurrency to protect dependencies.

### Execution history and logs

**Signal:** Failed execution. Inspect state input/output, error and cause; execution role must allow integrated API actions.

## 3. Developer deep dive

> Task mapping: 1.1, 1.2, 2.1, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws stepfunctions list-state-machines
```

```python
import boto3, json
s=boto3.client('stepfunctions')
r=s.start_execution(stateMachineArn='arn:aws:states:us-east-1:123456789012:stateMachine:Example',
                    input=json.dumps({'orderId':'42'}))
print(r['executionArn'])
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html) |

### Errors, retries and idempotency

States.Timeout or task failure: use specific Retry/Catch, then investigate history; do not retry permanent validation errors. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

State machine execution role authorizes integrated tasks; restrict callback access.

### Monitoring and troubleshooting

ExecutionsFailed, ExecutionsTimedOut, rule FailedInvocations and DLQ.

### Deployment and configuration

Define AWS::StepFunctions::StateMachine and EventBridge rule targets with explicit roles.

## 4. Comparison table

> Task mapping: 1.1, 1.2, 2.1, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Route by event content | EventBridge event pattern | Match source, detail-type and detail fields; rules target AWS services and other endpoints. |
| Scheduled invocation | EventBridge Scheduler | Use schedule expression, execution role and target; configure flexible window and retries as appropriate. |
| Reprocess recorded events | EventBridge archive and replay | Archive selected events for replay; replay may duplicate side effects; not a work queue. |
| Publish partial failure | PutEvents entries | Inspect FailedEntryCount and individual entry results; retry failed events only. |
| Orchestrate multiple steps | Step Functions | Amazon States Language supports Task, Choice, Wait, Parallel, Map, Pass, Succeed and Fail. |
| Handle transient task errors | Retry | Configure ErrorEquals, IntervalSeconds, BackoffRate and MaxAttempts; Catch handles remaining error paths. |
| Long-running durable workflow | Standard workflow | Durable execution history and long duration; service integration retries still require idempotency. |
| High-volume short workflow | Express workflow | Short duration; asynchronous at-least-once, synchronous at-most-once execution semantics; monitor with logs. |
| Wait for external approval | Task token callback | External worker returns token via SendTaskSuccess or SendTaskFailure; restrict token access. |
| Transform state payload | Input/output processing | Use JSONPath InputPath, Parameters, ResultPath and OutputPath or JSONata where configured; avoid mixing syntaxes. |
| Large distributed item list | Distributed Map | Process large datasets using child executions when appropriate; control concurrency to protect dependencies. |
| Failed execution | Execution history and logs | Inspect state input/output, error and cause; execution role must allow integrated API actions. |

## 5. Flow diagram

> Task mapping: 1.1, 1.2, 2.1, 4.1.

```mermaid
flowchart LR
    A["EventBridge bus"] --> B["State machine"] --> C["Task service"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 1.2, 2.1, 4.1.

- **Route by event content** → usually **EventBridge event pattern**. Match source, detail-type and detail fields; rules target AWS services and other endpoints.
- **Scheduled invocation** → usually **EventBridge Scheduler**. Use schedule expression, execution role and target; configure flexible window and retries as appropriate.
- **Reprocess recorded events** → usually **EventBridge archive and replay**. Archive selected events for replay; replay may duplicate side effects; not a work queue.
- **Publish partial failure** → usually **PutEvents entries**. Inspect FailedEntryCount and individual entry results; retry failed events only.
- **Orchestrate multiple steps** → usually **Step Functions**. Amazon States Language supports Task, Choice, Wait, Parallel, Map, Pass, Succeed and Fail.
- **Handle transient task errors** → usually **Retry**. Configure ErrorEquals, IntervalSeconds, BackoffRate and MaxAttempts; Catch handles remaining error paths.
- **Long-running durable workflow** → usually **Standard workflow**. Durable execution history and long duration; service integration retries still require idempotency.
- **High-volume short workflow** → usually **Express workflow**. Short duration; asynchronous at-least-once, synchronous at-most-once execution semantics; monitor with logs.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 1.2, 2.1, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Route by event content

A development team is implementing EventBridge and Step Functions. The specific requirement is **route by event content**. Which mechanism best addresses it?

- A. Express workflow
- B. Standard workflow
- C. EventBridge event pattern
- D. Step Functions

<details>
<summary>Answer and rationale</summary>

**C. EventBridge event pattern.** Match source, detail-type and detail fields; rules target AWS services and other endpoints.

- **A** is not the best match here: it addresses high-volume short workflow rather than the stated requirement.
- **B** is not the best match here: it addresses long-running durable workflow rather than the stated requirement.
- **D** is not the best match here: it addresses orchestrate multiple steps rather than the stated requirement.

</details>

### Q2. Scheduled invocation

A development team is implementing EventBridge and Step Functions. The specific requirement is **scheduled invocation**. Which mechanism best addresses it?

- A. PutEvents entries
- B. EventBridge Scheduler
- C. Step Functions
- D. EventBridge archive and replay

<details>
<summary>Answer and rationale</summary>

**B. EventBridge Scheduler.** Use schedule expression, execution role and target; configure flexible window and retries as appropriate.

- **A** is not the best match here: it addresses publish partial failure rather than the stated requirement.
- **C** is not the best match here: it addresses orchestrate multiple steps rather than the stated requirement.
- **D** is not the best match here: it addresses reprocess recorded events rather than the stated requirement.

</details>

### Q3. Reprocess recorded events

A development team is implementing EventBridge and Step Functions. The specific requirement is **reprocess recorded events**. Which mechanism best addresses it?

- A. Execution history and logs
- B. EventBridge archive and replay
- C. Task token callback
- D. Distributed Map

<details>
<summary>Answer and rationale</summary>

**B. EventBridge archive and replay.** Archive selected events for replay; replay may duplicate side effects; not a work queue.

- **A** is not the best match here: it addresses failed execution rather than the stated requirement.
- **C** is not the best match here: it addresses wait for external approval rather than the stated requirement.
- **D** is not the best match here: it addresses large distributed item list rather than the stated requirement.

</details>

### Q4. Publish partial failure

A development team is implementing EventBridge and Step Functions. The specific requirement is **publish partial failure**. Which mechanism best addresses it?

- A. EventBridge Scheduler
- B. Task token callback
- C. PutEvents entries
- D. Express workflow

<details>
<summary>Answer and rationale</summary>

**C. PutEvents entries.** Inspect FailedEntryCount and individual entry results; retry failed events only.

- **A** is not the best match here: it addresses scheduled invocation rather than the stated requirement.
- **B** is not the best match here: it addresses wait for external approval rather than the stated requirement.
- **D** is not the best match here: it addresses high-volume short workflow rather than the stated requirement.

</details>

### Q5. Orchestrate multiple steps

A development team is implementing EventBridge and Step Functions. The specific requirement is **orchestrate multiple steps**. Which mechanism best addresses it?

- A. Input/output processing
- B. Step Functions
- C. Express workflow
- D. Task token callback

<details>
<summary>Answer and rationale</summary>

**B. Step Functions.** Amazon States Language supports Task, Choice, Wait, Parallel, Map, Pass, Succeed and Fail.

- **A** is not the best match here: it addresses transform state payload rather than the stated requirement.
- **C** is not the best match here: it addresses high-volume short workflow rather than the stated requirement.
- **D** is not the best match here: it addresses wait for external approval rather than the stated requirement.

</details>

### Q6. Handle transient task errors

A development team is implementing EventBridge and Step Functions. The specific requirement is **handle transient task errors**. Which mechanism best addresses it?

- A. EventBridge Scheduler
- B. Step Functions
- C. Execution history and logs
- D. Retry

<details>
<summary>Answer and rationale</summary>

**D. Retry.** Configure ErrorEquals, IntervalSeconds, BackoffRate and MaxAttempts; Catch handles remaining error paths.

- **A** is not the best match here: it addresses scheduled invocation rather than the stated requirement.
- **B** is not the best match here: it addresses orchestrate multiple steps rather than the stated requirement.
- **C** is not the best match here: it addresses failed execution rather than the stated requirement.

</details>

### Q7. Long-running durable workflow

A development team is implementing EventBridge and Step Functions. The specific requirement is **long-running durable workflow**. Which mechanism best addresses it?

- A. Retry
- B. Standard workflow
- C. EventBridge event pattern
- D. EventBridge Scheduler

<details>
<summary>Answer and rationale</summary>

**B. Standard workflow.** Durable execution history and long duration; service integration retries still require idempotency.

- **A** is not the best match here: it addresses handle transient task errors rather than the stated requirement.
- **C** is not the best match here: it addresses route by event content rather than the stated requirement.
- **D** is not the best match here: it addresses scheduled invocation rather than the stated requirement.

</details>

### Q8. High-volume short workflow

A development team is implementing EventBridge and Step Functions. The specific requirement is **high-volume short workflow**. Which mechanism best addresses it?

- A. PutEvents entries
- B. Express workflow
- C. Input/output processing
- D. Task token callback

<details>
<summary>Answer and rationale</summary>

**B. Express workflow.** Short duration; asynchronous at-least-once, synchronous at-most-once execution semantics; monitor with logs.

- **A** is not the best match here: it addresses publish partial failure rather than the stated requirement.
- **C** is not the best match here: it addresses transform state payload rather than the stated requirement.
- **D** is not the best match here: it addresses wait for external approval rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 1.2, 2.1, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **EventBridge event pattern** and verify the expected behavior.
- [ ] Contrast it with **EventBridge Scheduler** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 1.2, 2.1, 4.1.

| Signal | Answer |
|---|---|
| Route by event content | EventBridge event pattern |
| Scheduled invocation | EventBridge Scheduler |
| Reprocess recorded events | EventBridge archive and replay |
| Publish partial failure | PutEvents entries |
| Orchestrate multiple steps | Step Functions |
| Handle transient task errors | Retry |
| Long-running durable workflow | Standard workflow |
| High-volume short workflow | Express workflow |
| Wait for external approval | Task token callback |
| Transform state payload | Input/output processing |
| Large distributed item list | Distributed Map |
| Failed execution | Execution history and logs |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 1.2, 2.1, 4.1.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
- [Amazon API Gateway](05-Amazon-API-Gateway.md)
- [Amazon SQS and SNS](06-Amazon-SQS-and-SNS.md)
- [Kinesis Data Streams and Data Firehose](07-Kinesis-Data-Streams-and-Data-Firehose.md)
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

> Task mapping: 1.1, 1.2, 2.1, 4.1.

- [Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **1.2** — Lambda development ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
