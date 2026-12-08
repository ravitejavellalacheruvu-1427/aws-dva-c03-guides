# Section 17: Testing, configuration and application resilience

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 1.1, 3.1, 3.2, 3.3, 4.1.  
> **Legacy reading:** personal course slides, pages 238–247; 528–602; 657–757; 827–871.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

SAM tests and serialization relocated; new AI test generation and automation under 3.2. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

A rehearsal uses realistic props and checks failure paths before opening night. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

### Unit test

**Signal:** Isolate business logic. Mock external dependencies and test deterministic inputs/outputs; cloud integration test validates actual IAM and services.

### Mock API

**Signal:** Validate API contract without backend. Use API Gateway REST mock or local stub; test status, headers, validation and payload shape.

### JSON test fixture

**Signal:** Repeatable Lambda event. Include realistic source fields, malformed records and duplicate identifiers; use sam local invoke and cloud test events.

### Separate alias or tag

**Signal:** Deploy test alongside production. Use test-stage API, Lambda alias, container tag, Amplify branch or supported environment tooling; isolate data and permissions.

### AWS AppConfig

**Signal:** Runtime feature flag. Validate configuration, deploy gradually and monitor rollback alarms; use AppConfig Data sessions and polling token.

### Parameter Store

**Signal:** Simple hierarchical configuration. Use path and SecureString when appropriate; IAM scopes access; no automatic secret rotation equivalent by default.

### Secrets Manager

**Signal:** Rotating database credential. Use managed/supported or Lambda rotation as applicable; refresh cached values and avoid logging secrets.

### Bounded backoff and jitter

**Signal:** Transient network failure. Retry retryable errors within deadline; use SDK retries; avoid nested retry multiplication.

### Idempotency key

**Signal:** Duplicate payment. Persist key and outcome with atomic conditional write; separate retries from business side effects.

### Serialization

**Signal:** JSON and binary data. Encode/decode expected format; base64 is not encryption; Decimal and binary types need intentional mapping.

### Human-reviewed tests

**Signal:** AI-generated regression suite. Use requirements to generate positive, negative and boundary cases; inspect assertions and coverage, then execute independently.

### Graceful degradation

**Signal:** Downstream outage. Use timeouts, circuit breakers and fallback where safe; expose meaningful errors rather than silent success.

## 3. Developer deep dive

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws appconfig list-applications
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/appconfig/latest/userguide/what-is-appconfig.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Isolate business logic | Unit test | Mock external dependencies and test deterministic inputs/outputs; cloud integration test validates actual IAM and services. |
| Validate API contract without backend | Mock API | Use API Gateway REST mock or local stub; test status, headers, validation and payload shape. |
| Repeatable Lambda event | JSON test fixture | Include realistic source fields, malformed records and duplicate identifiers; use sam local invoke and cloud test events. |
| Deploy test alongside production | Separate alias or tag | Use test-stage API, Lambda alias, container tag, Amplify branch or supported environment tooling; isolate data and permissions. |
| Runtime feature flag | AWS AppConfig | Validate configuration, deploy gradually and monitor rollback alarms; use AppConfig Data sessions and polling token. |
| Simple hierarchical configuration | Parameter Store | Use path and SecureString when appropriate; IAM scopes access; no automatic secret rotation equivalent by default. |
| Rotating database credential | Secrets Manager | Use managed/supported or Lambda rotation as applicable; refresh cached values and avoid logging secrets. |
| Transient network failure | Bounded backoff and jitter | Retry retryable errors within deadline; use SDK retries; avoid nested retry multiplication. |
| Duplicate payment | Idempotency key | Persist key and outcome with atomic conditional write; separate retries from business side effects. |
| JSON and binary data | Serialization | Encode/decode expected format; base64 is not encryption; Decimal and binary types need intentional mapping. |
| AI-generated regression suite | Human-reviewed tests | Use requirements to generate positive, negative and boundary cases; inspect assertions and coverage, then execute independently. |
| Downstream outage | Graceful degradation | Use timeouts, circuit breakers and fallback where safe; expose meaningful errors rather than silent success. |

## 5. Flow diagram

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

```mermaid
flowchart LR
    A["Source code"] --> B["Test environment"] --> C["Release gate"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

- **Isolate business logic** → usually **Unit test**. Mock external dependencies and test deterministic inputs/outputs; cloud integration test validates actual IAM and services.
- **Validate API contract without backend** → usually **Mock API**. Use API Gateway REST mock or local stub; test status, headers, validation and payload shape.
- **Repeatable Lambda event** → usually **JSON test fixture**. Include realistic source fields, malformed records and duplicate identifiers; use sam local invoke and cloud test events.
- **Deploy test alongside production** → usually **Separate alias or tag**. Use test-stage API, Lambda alias, container tag, Amplify branch or supported environment tooling; isolate data and permissions.
- **Runtime feature flag** → usually **AWS AppConfig**. Validate configuration, deploy gradually and monitor rollback alarms; use AppConfig Data sessions and polling token.
- **Simple hierarchical configuration** → usually **Parameter Store**. Use path and SecureString when appropriate; IAM scopes access; no automatic secret rotation equivalent by default.
- **Rotating database credential** → usually **Secrets Manager**. Use managed/supported or Lambda rotation as applicable; refresh cached values and avoid logging secrets.
- **Transient network failure** → usually **Bounded backoff and jitter**. Retry retryable errors within deadline; use SDK retries; avoid nested retry multiplication.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Isolate business logic

A development team is implementing Testing, configuration and application resilience. The specific requirement is **isolate business logic**. Which mechanism best addresses it?

- A. Parameter Store
- B. Unit test
- C. Serialization
- D. Bounded backoff and jitter

<details>
<summary>Answer and rationale</summary>

**B. Unit test.** Mock external dependencies and test deterministic inputs/outputs; cloud integration test validates actual IAM and services.

- **A** is not the best match here: it addresses simple hierarchical configuration rather than the stated requirement.
- **C** is not the best match here: it addresses jSON and binary data rather than the stated requirement.
- **D** is not the best match here: it addresses transient network failure rather than the stated requirement.

</details>

### Q2. Validate API contract without backend

A development team is implementing Testing, configuration and application resilience. The specific requirement is **validate API contract without backend**. Which mechanism best addresses it?

- A. Parameter Store
- B. Serialization
- C. JSON test fixture
- D. Mock API

<details>
<summary>Answer and rationale</summary>

**D. Mock API.** Use API Gateway REST mock or local stub; test status, headers, validation and payload shape.

- **A** is not the best match here: it addresses simple hierarchical configuration rather than the stated requirement.
- **B** is not the best match here: it addresses jSON and binary data rather than the stated requirement.
- **C** is not the best match here: it addresses repeatable Lambda event rather than the stated requirement.

</details>

### Q3. Repeatable Lambda event

A development team is implementing Testing, configuration and application resilience. The specific requirement is **repeatable Lambda event**. Which mechanism best addresses it?

- A. JSON test fixture
- B. Bounded backoff and jitter
- C. Serialization
- D. Parameter Store

<details>
<summary>Answer and rationale</summary>

**A. JSON test fixture.** Include realistic source fields, malformed records and duplicate identifiers; use sam local invoke and cloud test events.

- **B** is not the best match here: it addresses transient network failure rather than the stated requirement.
- **C** is not the best match here: it addresses jSON and binary data rather than the stated requirement.
- **D** is not the best match here: it addresses simple hierarchical configuration rather than the stated requirement.

</details>

### Q4. Deploy test alongside production

A development team is implementing Testing, configuration and application resilience. The specific requirement is **deploy test alongside production**. Which mechanism best addresses it?

- A. Unit test
- B. Serialization
- C. Separate alias or tag
- D. JSON test fixture

<details>
<summary>Answer and rationale</summary>

**C. Separate alias or tag.** Use test-stage API, Lambda alias, container tag, Amplify branch or supported environment tooling; isolate data and permissions.

- **A** is not the best match here: it addresses isolate business logic rather than the stated requirement.
- **B** is not the best match here: it addresses jSON and binary data rather than the stated requirement.
- **D** is not the best match here: it addresses repeatable Lambda event rather than the stated requirement.

</details>

### Q5. Runtime feature flag

A development team is implementing Testing, configuration and application resilience. The specific requirement is **runtime feature flag**. Which mechanism best addresses it?

- A. Serialization
- B. AWS AppConfig
- C. Separate alias or tag
- D. Graceful degradation

<details>
<summary>Answer and rationale</summary>

**B. AWS AppConfig.** Validate configuration, deploy gradually and monitor rollback alarms; use AppConfig Data sessions and polling token.

- **A** is not the best match here: it addresses jSON and binary data rather than the stated requirement.
- **C** is not the best match here: it addresses deploy test alongside production rather than the stated requirement.
- **D** is not the best match here: it addresses downstream outage rather than the stated requirement.

</details>

### Q6. Simple hierarchical configuration

A development team is implementing Testing, configuration and application resilience. The specific requirement is **simple hierarchical configuration**. Which mechanism best addresses it?

- A. Mock API
- B. Graceful degradation
- C. Parameter Store
- D. AWS AppConfig

<details>
<summary>Answer and rationale</summary>

**C. Parameter Store.** Use path and SecureString when appropriate; IAM scopes access; no automatic secret rotation equivalent by default.

- **A** is not the best match here: it addresses validate API contract without backend rather than the stated requirement.
- **B** is not the best match here: it addresses downstream outage rather than the stated requirement.
- **D** is not the best match here: it addresses runtime feature flag rather than the stated requirement.

</details>

### Q7. Rotating database credential

A development team is implementing Testing, configuration and application resilience. The specific requirement is **rotating database credential**. Which mechanism best addresses it?

- A. Secrets Manager
- B. Graceful degradation
- C. Human-reviewed tests
- D. JSON test fixture

<details>
<summary>Answer and rationale</summary>

**A. Secrets Manager.** Use managed/supported or Lambda rotation as applicable; refresh cached values and avoid logging secrets.

- **B** is not the best match here: it addresses downstream outage rather than the stated requirement.
- **C** is not the best match here: it addresses aI-generated regression suite rather than the stated requirement.
- **D** is not the best match here: it addresses repeatable Lambda event rather than the stated requirement.

</details>

### Q8. Transient network failure

A development team is implementing Testing, configuration and application resilience. The specific requirement is **transient network failure**. Which mechanism best addresses it?

- A. Parameter Store
- B. Unit test
- C. Secrets Manager
- D. Bounded backoff and jitter

<details>
<summary>Answer and rationale</summary>

**D. Bounded backoff and jitter.** Retry retryable errors within deadline; use SDK retries; avoid nested retry multiplication.

- **A** is not the best match here: it addresses simple hierarchical configuration rather than the stated requirement.
- **B** is not the best match here: it addresses isolate business logic rather than the stated requirement.
- **C** is not the best match here: it addresses rotating database credential rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Unit test** and verify the expected behavior.
- [ ] Contrast it with **Mock API** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

| Signal | Answer |
|---|---|
| Isolate business logic | Unit test |
| Validate API contract without backend | Mock API |
| Repeatable Lambda event | JSON test fixture |
| Deploy test alongside production | Separate alias or tag |
| Runtime feature flag | AWS AppConfig |
| Simple hierarchical configuration | Parameter Store |
| Rotating database credential | Secrets Manager |
| Transient network failure | Bounded backoff and jitter |
| Duplicate payment | Idempotency key |
| JSON and binary data | Serialization |
| AI-generated regression suite | Human-reviewed tests |
| Downstream outage | Graceful degradation |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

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
- [Cognito and application identity](18-Cognito-and-application-identity.md)
- [KMS, Secrets Manager, ACM and data protection](19-KMS-Secrets-Manager-ACM-and-data-protection.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 1.1, 3.1, 3.2, 3.3, 4.1.

- [AppConfig User Guide](https://docs.aws.amazon.com/appconfig/latest/userguide/what-is-appconfig.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
