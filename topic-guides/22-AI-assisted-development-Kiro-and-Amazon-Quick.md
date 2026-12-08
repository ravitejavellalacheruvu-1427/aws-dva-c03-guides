# Section 22: AI-assisted development, Kiro and Amazon Quick

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages C03 extension; no dedicated legacy slide chapter.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

New AI code generation/review, testing, CI/CD, troubleshooting and optimization skills. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

An AI pair programmer proposes patches; the developer owns the specification, tests and release. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

### Requirements and acceptance criteria

**Signal:** Spec-driven generation. Describe behavior, constraints, security and failure cases; review plan and patch rather than accepting blindly.

### AI-assisted editor

**Signal:** Code completion. Use suggestions as drafts; inspect dependencies, API names, handling of errors and credential flow.

### Security and quality checks

**Signal:** Automated review. Combine AI review with static analysis, dependency scanning and human review; generated code may contain vulnerabilities.

### AI-assisted test generation

**Signal:** Generate unit tests. Include positive, negative, edge, timeout, duplicate and authorization cases; ensure assertions actually detect regressions.

### CI test execution

**Signal:** Regression automation. Run deterministic tests independently of generated suggestions; review coverage gaps and flaky tests.

### AI-generated IaC

**Signal:** Environment provisioning. Validate template, inspect change set, enforce policy and scope credentials; do not auto-approve destructive changes.

### AI-assisted evidence analysis

**Signal:** Deployment approval support. Summarize build/test/health findings; authorized policy or human makes consequential decisions.

### Smoke tests and alarms

**Signal:** Post-deployment validation. Compare baseline, validate key routes and error rates; roll back based on defined criteria.

### AI-assisted root cause

**Signal:** Analyze errors. Supply sanitized evidence and ask for ranked hypotheses; verify each against logs/metrics/traces.

### Measured improvements

**Signal:** Optimize code. Profile first; compare latency, cost and correctness after change; don't assume generated refactor is faster.

### Scoped identity and data controls

**Signal:** AI service access. Never paste credentials or confidential code into unauthorized tools; verify organization policy and model data handling.

### Amazon Quick and Kiro

**Signal:** Product recognition. Both are listed in scope; ⚠️ Verify in AWS docs current product capabilities and integration details rather than memorize speculative commands.

## 3. Developer deep dive

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws sts get-caller-identity
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://kiro.dev/docs/) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Spec-driven generation | Requirements and acceptance criteria | Describe behavior, constraints, security and failure cases; review plan and patch rather than accepting blindly. |
| Code completion | AI-assisted editor | Use suggestions as drafts; inspect dependencies, API names, handling of errors and credential flow. |
| Automated review | Security and quality checks | Combine AI review with static analysis, dependency scanning and human review; generated code may contain vulnerabilities. |
| Generate unit tests | AI-assisted test generation | Include positive, negative, edge, timeout, duplicate and authorization cases; ensure assertions actually detect regressions. |
| Regression automation | CI test execution | Run deterministic tests independently of generated suggestions; review coverage gaps and flaky tests. |
| Environment provisioning | AI-generated IaC | Validate template, inspect change set, enforce policy and scope credentials; do not auto-approve destructive changes. |
| Deployment approval support | AI-assisted evidence analysis | Summarize build/test/health findings; authorized policy or human makes consequential decisions. |
| Post-deployment validation | Smoke tests and alarms | Compare baseline, validate key routes and error rates; roll back based on defined criteria. |
| Analyze errors | AI-assisted root cause | Supply sanitized evidence and ask for ranked hypotheses; verify each against logs/metrics/traces. |
| Optimize code | Measured improvements | Profile first; compare latency, cost and correctness after change; don't assume generated refactor is faster. |
| AI service access | Scoped identity and data controls | Never paste credentials or confidential code into unauthorized tools; verify organization policy and model data handling. |
| Product recognition | Amazon Quick and Kiro | Both are listed in scope; ⚠️ Verify in AWS docs current product capabilities and integration details rather than memorize speculative commands. |

## 5. Flow diagram

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

```mermaid
flowchart LR
    A["Specification"] --> B["AI-generated patch"] --> C["Reviewed CI/CD release"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

- **Spec-driven generation** → usually **Requirements and acceptance criteria**. Describe behavior, constraints, security and failure cases; review plan and patch rather than accepting blindly.
- **Code completion** → usually **AI-assisted editor**. Use suggestions as drafts; inspect dependencies, API names, handling of errors and credential flow.
- **Automated review** → usually **Security and quality checks**. Combine AI review with static analysis, dependency scanning and human review; generated code may contain vulnerabilities.
- **Generate unit tests** → usually **AI-assisted test generation**. Include positive, negative, edge, timeout, duplicate and authorization cases; ensure assertions actually detect regressions.
- **Regression automation** → usually **CI test execution**. Run deterministic tests independently of generated suggestions; review coverage gaps and flaky tests.
- **Environment provisioning** → usually **AI-generated IaC**. Validate template, inspect change set, enforce policy and scope credentials; do not auto-approve destructive changes.
- **Deployment approval support** → usually **AI-assisted evidence analysis**. Summarize build/test/health findings; authorized policy or human makes consequential decisions.
- **Post-deployment validation** → usually **Smoke tests and alarms**. Compare baseline, validate key routes and error rates; roll back based on defined criteria.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Spec-driven generation

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **spec-driven generation**. Which mechanism best addresses it?

- A. AI-assisted test generation
- B. CI test execution
- C. Requirements and acceptance criteria
- D. AI-assisted editor

<details>
<summary>Answer and rationale</summary>

**C. Requirements and acceptance criteria.** Describe behavior, constraints, security and failure cases; review plan and patch rather than accepting blindly.

- **A** is not the best match here: it addresses generate unit tests rather than the stated requirement.
- **B** is not the best match here: it addresses regression automation rather than the stated requirement.
- **D** is not the best match here: it addresses code completion rather than the stated requirement.

</details>

### Q2. Code completion

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **code completion**. Which mechanism best addresses it?

- A. AI-assisted evidence analysis
- B. AI-assisted editor
- C. Security and quality checks
- D. Amazon Quick and Kiro

<details>
<summary>Answer and rationale</summary>

**B. AI-assisted editor.** Use suggestions as drafts; inspect dependencies, API names, handling of errors and credential flow.

- **A** is not the best match here: it addresses deployment approval support rather than the stated requirement.
- **C** is not the best match here: it addresses automated review rather than the stated requirement.
- **D** is not the best match here: it addresses product recognition rather than the stated requirement.

</details>

### Q3. Automated review

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **automated review**. Which mechanism best addresses it?

- A. AI-assisted evidence analysis
- B. Security and quality checks
- C. Scoped identity and data controls
- D. AI-assisted test generation

<details>
<summary>Answer and rationale</summary>

**B. Security and quality checks.** Combine AI review with static analysis, dependency scanning and human review; generated code may contain vulnerabilities.

- **A** is not the best match here: it addresses deployment approval support rather than the stated requirement.
- **C** is not the best match here: it addresses aI service access rather than the stated requirement.
- **D** is not the best match here: it addresses generate unit tests rather than the stated requirement.

</details>

### Q4. Generate unit tests

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **generate unit tests**. Which mechanism best addresses it?

- A. AI-generated IaC
- B. AI-assisted test generation
- C. Scoped identity and data controls
- D. Requirements and acceptance criteria

<details>
<summary>Answer and rationale</summary>

**B. AI-assisted test generation.** Include positive, negative, edge, timeout, duplicate and authorization cases; ensure assertions actually detect regressions.

- **A** is not the best match here: it addresses environment provisioning rather than the stated requirement.
- **C** is not the best match here: it addresses aI service access rather than the stated requirement.
- **D** is not the best match here: it addresses spec-driven generation rather than the stated requirement.

</details>

### Q5. Regression automation

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **regression automation**. Which mechanism best addresses it?

- A. Measured improvements
- B. Security and quality checks
- C. AI-assisted editor
- D. CI test execution

<details>
<summary>Answer and rationale</summary>

**D. CI test execution.** Run deterministic tests independently of generated suggestions; review coverage gaps and flaky tests.

- **A** is not the best match here: it addresses optimize code rather than the stated requirement.
- **B** is not the best match here: it addresses automated review rather than the stated requirement.
- **C** is not the best match here: it addresses code completion rather than the stated requirement.

</details>

### Q6. Environment provisioning

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **environment provisioning**. Which mechanism best addresses it?

- A. AI-generated IaC
- B. AI-assisted evidence analysis
- C. CI test execution
- D. Scoped identity and data controls

<details>
<summary>Answer and rationale</summary>

**A. AI-generated IaC.** Validate template, inspect change set, enforce policy and scope credentials; do not auto-approve destructive changes.

- **B** is not the best match here: it addresses deployment approval support rather than the stated requirement.
- **C** is not the best match here: it addresses regression automation rather than the stated requirement.
- **D** is not the best match here: it addresses aI service access rather than the stated requirement.

</details>

### Q7. Deployment approval support

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **deployment approval support**. Which mechanism best addresses it?

- A. Security and quality checks
- B. AI-assisted evidence analysis
- C. Amazon Quick and Kiro
- D. Measured improvements

<details>
<summary>Answer and rationale</summary>

**B. AI-assisted evidence analysis.** Summarize build/test/health findings; authorized policy or human makes consequential decisions.

- **A** is not the best match here: it addresses automated review rather than the stated requirement.
- **C** is not the best match here: it addresses product recognition rather than the stated requirement.
- **D** is not the best match here: it addresses optimize code rather than the stated requirement.

</details>

### Q8. Post-deployment validation

A development team is implementing AI-assisted development, Kiro and Amazon Quick. The specific requirement is **post-deployment validation**. Which mechanism best addresses it?

- A. AI-generated IaC
- B. Requirements and acceptance criteria
- C. AI-assisted evidence analysis
- D. Smoke tests and alarms

<details>
<summary>Answer and rationale</summary>

**D. Smoke tests and alarms.** Compare baseline, validate key routes and error rates; roll back based on defined criteria.

- **A** is not the best match here: it addresses environment provisioning rather than the stated requirement.
- **B** is not the best match here: it addresses spec-driven generation rather than the stated requirement.
- **C** is not the best match here: it addresses deployment approval support rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Requirements and acceptance criteria** and verify the expected behavior.
- [ ] Contrast it with **AI-assisted editor** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Spec-driven generation | Requirements and acceptance criteria |
| Code completion | AI-assisted editor |
| Automated review | Security and quality checks |
| Generate unit tests | AI-assisted test generation |
| Regression automation | CI test execution |
| Environment provisioning | AI-generated IaC |
| Deployment approval support | AI-assisted evidence analysis |
| Post-deployment validation | Smoke tests and alarms |
| Analyze errors | AI-assisted root cause |
| Optimize code | Measured improvements |
| AI service access | Scoped identity and data controls |
| Product recognition | Amazon Quick and Kiro |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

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
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 1.1, 2.3, 3.2, 3.3, 4.1, 4.3.

- [Kiro documentation](https://kiro.dev/docs/)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.3** — AI security ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
