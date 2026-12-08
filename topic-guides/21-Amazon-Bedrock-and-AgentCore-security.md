# Section 21: Amazon Bedrock and AgentCore security

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.  
> **Legacy reading:** personal course slides, pages C03 extension; no dedicated legacy slide chapter.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

New task 2.3 and managed AI integration skill 1.1.10; all five AI security skills are covered. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

A model is a consultant that can suggest actions, but the application controls which doors it can open. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

### Bedrock Runtime Converse

**Signal:** Invoke managed foundation model. Send model ID, messages and inference config; grant bedrock:InvokeModel and streaming permission as required; model access varies.

### Model access and IAM check

**Signal:** Model unavailable or access denied. Check region, model/inference profile, authorization, provider requirements and quotas; do not blindly retry AccessDenied.

### Interface VPC endpoint

**Signal:** Private model invocation. Use supported runtime endpoint and private DNS; scope policies; verify model data-use terms separately from network privacy.

### Bedrock Guardrails

**Signal:** Sensitive input/output. Configure sensitive information detection, filters, denied topics and prompt attack checks where supported; test false positives/negatives.

### Treat retrieved text as untrusted

**Signal:** Prompt injection through documents. Separate instructions from data, validate tool arguments, enforce authorization outside model, restrict permitted actions.

### Human-in-the-loop approval

**Signal:** Agent performs sensitive operation. Require explicit trusted approval for consequential actions; validate user identity, scope, arguments and current state before execution.

### Session isolation

**Signal:** Cross-user session leakage. Bind session to authenticated tenant/user; scope memory and retrieval; never trust model-provided tenant IDs.

### Least-privilege tool role

**Signal:** Tool uses AWS resources. Give each tool only required actions/resources; AgentCore identity/runtime/gateway concepts support controlled agent execution; verify specific features.

### Data minimization

**Signal:** Sensitive invocation logs. Disable unnecessary raw input/output logging, redact PII/PHI, encrypt logs, restrict access and retention.

### Validate output schema

**Signal:** AI output unreliable. Parse structured results, check types/ranges/allowlists and business rules; reject unsupported actions; don't treat generated output as truth.

### Backoff and quotas

**Signal:** Throttled model calls. Retry transient throttling with bounded jitter; token/requests quotas depend on model/region/profile; avoid duplicate downstream operations.

### Latency, token usage and quality

**Signal:** Model performance. Measure latency, errors, token use and task success; optimize prompts/model choice only against representative tests.

## 3. Developer deep dive

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws bedrock list-foundation-models
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Invoke managed foundation model | Bedrock Runtime Converse | Send model ID, messages and inference config; grant bedrock:InvokeModel and streaming permission as required; model access varies. |
| Model unavailable or access denied | Model access and IAM check | Check region, model/inference profile, authorization, provider requirements and quotas; do not blindly retry AccessDenied. |
| Private model invocation | Interface VPC endpoint | Use supported runtime endpoint and private DNS; scope policies; verify model data-use terms separately from network privacy. |
| Sensitive input/output | Bedrock Guardrails | Configure sensitive information detection, filters, denied topics and prompt attack checks where supported; test false positives/negatives. |
| Prompt injection through documents | Treat retrieved text as untrusted | Separate instructions from data, validate tool arguments, enforce authorization outside model, restrict permitted actions. |
| Agent performs sensitive operation | Human-in-the-loop approval | Require explicit trusted approval for consequential actions; validate user identity, scope, arguments and current state before execution. |
| Cross-user session leakage | Session isolation | Bind session to authenticated tenant/user; scope memory and retrieval; never trust model-provided tenant IDs. |
| Tool uses AWS resources | Least-privilege tool role | Give each tool only required actions/resources; AgentCore identity/runtime/gateway concepts support controlled agent execution; verify specific features. |
| Sensitive invocation logs | Data minimization | Disable unnecessary raw input/output logging, redact PII/PHI, encrypt logs, restrict access and retention. |
| AI output unreliable | Validate output schema | Parse structured results, check types/ranges/allowlists and business rules; reject unsupported actions; don't treat generated output as truth. |
| Throttled model calls | Backoff and quotas | Retry transient throttling with bounded jitter; token/requests quotas depend on model/region/profile; avoid duplicate downstream operations. |
| Model performance | Latency, token usage and quality | Measure latency, errors, token use and task success; optimize prompts/model choice only against representative tests. |

## 5. Flow diagram

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

```mermaid
flowchart LR
    A["Validated input"] --> B["Bedrock model and guardrail"] --> C["Authorized application tool"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

- **Invoke managed foundation model** → usually **Bedrock Runtime Converse**. Send model ID, messages and inference config; grant bedrock:InvokeModel and streaming permission as required; model access varies.
- **Model unavailable or access denied** → usually **Model access and IAM check**. Check region, model/inference profile, authorization, provider requirements and quotas; do not blindly retry AccessDenied.
- **Private model invocation** → usually **Interface VPC endpoint**. Use supported runtime endpoint and private DNS; scope policies; verify model data-use terms separately from network privacy.
- **Sensitive input/output** → usually **Bedrock Guardrails**. Configure sensitive information detection, filters, denied topics and prompt attack checks where supported; test false positives/negatives.
- **Prompt injection through documents** → usually **Treat retrieved text as untrusted**. Separate instructions from data, validate tool arguments, enforce authorization outside model, restrict permitted actions.
- **Agent performs sensitive operation** → usually **Human-in-the-loop approval**. Require explicit trusted approval for consequential actions; validate user identity, scope, arguments and current state before execution.
- **Cross-user session leakage** → usually **Session isolation**. Bind session to authenticated tenant/user; scope memory and retrieval; never trust model-provided tenant IDs.
- **Tool uses AWS resources** → usually **Least-privilege tool role**. Give each tool only required actions/resources; AgentCore identity/runtime/gateway concepts support controlled agent execution; verify specific features.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Invoke managed foundation model

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **invoke managed foundation model**. Which mechanism best addresses it?

- A. Backoff and quotas
- B. Bedrock Runtime Converse
- C. Bedrock Guardrails
- D. Least-privilege tool role

<details>
<summary>Answer and rationale</summary>

**B. Bedrock Runtime Converse.** Send model ID, messages and inference config; grant bedrock:InvokeModel and streaming permission as required; model access varies.

- **A** is not the best match here: it addresses throttled model calls rather than the stated requirement.
- **C** is not the best match here: it addresses sensitive input/output rather than the stated requirement.
- **D** is not the best match here: it addresses tool uses AWS resources rather than the stated requirement.

</details>

### Q2. Model unavailable or access denied

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **model unavailable or access denied**. Which mechanism best addresses it?

- A. Bedrock Guardrails
- B. Validate output schema
- C. Model access and IAM check
- D. Data minimization

<details>
<summary>Answer and rationale</summary>

**C. Model access and IAM check.** Check region, model/inference profile, authorization, provider requirements and quotas; do not blindly retry AccessDenied.

- **A** is not the best match here: it addresses sensitive input/output rather than the stated requirement.
- **B** is not the best match here: it addresses aI output unreliable rather than the stated requirement.
- **D** is not the best match here: it addresses sensitive invocation logs rather than the stated requirement.

</details>

### Q3. Private model invocation

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **private model invocation**. Which mechanism best addresses it?

- A. Session isolation
- B. Backoff and quotas
- C. Least-privilege tool role
- D. Interface VPC endpoint

<details>
<summary>Answer and rationale</summary>

**D. Interface VPC endpoint.** Use supported runtime endpoint and private DNS; scope policies; verify model data-use terms separately from network privacy.

- **A** is not the best match here: it addresses cross-user session leakage rather than the stated requirement.
- **B** is not the best match here: it addresses throttled model calls rather than the stated requirement.
- **C** is not the best match here: it addresses tool uses AWS resources rather than the stated requirement.

</details>

### Q4. Sensitive input/output

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **sensitive input/output**. Which mechanism best addresses it?

- A. Bedrock Guardrails
- B. Treat retrieved text as untrusted
- C. Bedrock Runtime Converse
- D. Least-privilege tool role

<details>
<summary>Answer and rationale</summary>

**A. Bedrock Guardrails.** Configure sensitive information detection, filters, denied topics and prompt attack checks where supported; test false positives/negatives.

- **B** is not the best match here: it addresses prompt injection through documents rather than the stated requirement.
- **C** is not the best match here: it addresses invoke managed foundation model rather than the stated requirement.
- **D** is not the best match here: it addresses tool uses AWS resources rather than the stated requirement.

</details>

### Q5. Prompt injection through documents

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **prompt injection through documents**. Which mechanism best addresses it?

- A. Bedrock Runtime Converse
- B. Treat retrieved text as untrusted
- C. Session isolation
- D. Validate output schema

<details>
<summary>Answer and rationale</summary>

**B. Treat retrieved text as untrusted.** Separate instructions from data, validate tool arguments, enforce authorization outside model, restrict permitted actions.

- **A** is not the best match here: it addresses invoke managed foundation model rather than the stated requirement.
- **C** is not the best match here: it addresses cross-user session leakage rather than the stated requirement.
- **D** is not the best match here: it addresses aI output unreliable rather than the stated requirement.

</details>

### Q6. Agent performs sensitive operation

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **agent performs sensitive operation**. Which mechanism best addresses it?

- A. Bedrock Runtime Converse
- B. Human-in-the-loop approval
- C. Session isolation
- D. Latency, token usage and quality

<details>
<summary>Answer and rationale</summary>

**B. Human-in-the-loop approval.** Require explicit trusted approval for consequential actions; validate user identity, scope, arguments and current state before execution.

- **A** is not the best match here: it addresses invoke managed foundation model rather than the stated requirement.
- **C** is not the best match here: it addresses cross-user session leakage rather than the stated requirement.
- **D** is not the best match here: it addresses model performance rather than the stated requirement.

</details>

### Q7. Cross-user session leakage

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **cross-user session leakage**. Which mechanism best addresses it?

- A. Session isolation
- B. Data minimization
- C. Bedrock Runtime Converse
- D. Model access and IAM check

<details>
<summary>Answer and rationale</summary>

**A. Session isolation.** Bind session to authenticated tenant/user; scope memory and retrieval; never trust model-provided tenant IDs.

- **B** is not the best match here: it addresses sensitive invocation logs rather than the stated requirement.
- **C** is not the best match here: it addresses invoke managed foundation model rather than the stated requirement.
- **D** is not the best match here: it addresses model unavailable or access denied rather than the stated requirement.

</details>

### Q8. Tool uses AWS resources

A development team is implementing Amazon Bedrock and AgentCore security. The specific requirement is **tool uses AWS resources**. Which mechanism best addresses it?

- A. Interface VPC endpoint
- B. Least-privilege tool role
- C. Data minimization
- D. Session isolation

<details>
<summary>Answer and rationale</summary>

**B. Least-privilege tool role.** Give each tool only required actions/resources; AgentCore identity/runtime/gateway concepts support controlled agent execution; verify specific features.

- **A** is not the best match here: it addresses private model invocation rather than the stated requirement.
- **C** is not the best match here: it addresses sensitive invocation logs rather than the stated requirement.
- **D** is not the best match here: it addresses cross-user session leakage rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Bedrock Runtime Converse** and verify the expected behavior.
- [ ] Contrast it with **Model access and IAM check** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

| Signal | Answer |
|---|---|
| Invoke managed foundation model | Bedrock Runtime Converse |
| Model unavailable or access denied | Model access and IAM check |
| Private model invocation | Interface VPC endpoint |
| Sensitive input/output | Bedrock Guardrails |
| Prompt injection through documents | Treat retrieved text as untrusted |
| Agent performs sensitive operation | Human-in-the-loop approval |
| Cross-user session leakage | Session isolation |
| Tool uses AWS resources | Least-privilege tool role |
| Sensitive invocation logs | Data minimization |
| AI output unreliable | Validate output schema |
| Throttled model calls | Backoff and quotas |
| Model performance | Latency, token usage and quality |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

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
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 1.1, 2.1, 2.2, 2.3, 4.1, 4.2, 4.3.

- [Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.2** — Encryption and sensitive data ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.3** — AI security ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.2** — Observability ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
