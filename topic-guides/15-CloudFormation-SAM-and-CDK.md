# Section 15: CloudFormation, SAM and CDK

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 3.1, 3.2, 3.3, 2.1, 4.1.  
> **Legacy reading:** personal course slides, pages 380–427; 733–757.

## 🆕 What changed in DVA-C03

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

SAM testing relocated to 3.2; IaC remains 3.3; AI test generation added. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

A blueprint builds the same workshop repeatedly; SAM shorthand and CDK code produce the blueprint. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

### Change set

**Signal:** Preview resource changes. Review replacements and updates before execution; change set does not guarantee successful deployment.

### DeletionPolicy and UpdateReplacePolicy

**Signal:** Protect stateful resource. Retain or snapshot where supported; distinct deletion and replacement behavior.

### Ref and GetAtt

**Signal:** Reference another resource. Ref returns resource-specific identifier; GetAtt returns named attribute; Sub interpolates strings.

### Export and ImportValue

**Signal:** Share stack output. Cross-stack references within account/region; exported values in use cannot be freely changed/deleted.

### Parameters, Mappings, Conditions

**Signal:** Environment-specific template. Validate input; use conditions for optional resources; NoEcho is not a complete secret solution.

### Custom resource

**Signal:** Custom provisioning. Provider must respond to CloudFormation create/update/delete request; design idempotently and handle timeouts.

### AWS SAM

**Signal:** Serverless shorthand. Transform AWS::Serverless-2016-10-31 expands Function, Api and SimpleTable; sam build and sam deploy.

### sam local invoke

**Signal:** Local Lambda test. Uses event JSON and local container; does not emulate every AWS permission/service behavior; cloud integration tests remain necessary.

### sam sync --watch

**Signal:** Rapid dev sync. Accelerates development with direct service updates where possible; prefer repeatable deployment for production.

### AWS CDK

**Signal:** Infrastructure in TypeScript/Python. Constructs synthesize CloudFormation; bootstrap environment for asset deployment; diff before deploy.

### L1 L2 L3

**Signal:** CDK levels. L1 maps CloudFormation resources, L2 convenient resource constructs, L3 patterns; synthesized template is deployable artifact.

### Stack events and drift detection

**Signal:** Rollback or drift. Inspect first failure, permissions and replacement effects; drift detects supported resource changes, not all properties.

## 3. Developer deep dive

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws cloudformation describe-stack-events --stack-name ExampleStack
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Preview resource changes | Change set | Review replacements and updates before execution; change set does not guarantee successful deployment. |
| Protect stateful resource | DeletionPolicy and UpdateReplacePolicy | Retain or snapshot where supported; distinct deletion and replacement behavior. |
| Reference another resource | Ref and GetAtt | Ref returns resource-specific identifier; GetAtt returns named attribute; Sub interpolates strings. |
| Share stack output | Export and ImportValue | Cross-stack references within account/region; exported values in use cannot be freely changed/deleted. |
| Environment-specific template | Parameters, Mappings, Conditions | Validate input; use conditions for optional resources; NoEcho is not a complete secret solution. |
| Custom provisioning | Custom resource | Provider must respond to CloudFormation create/update/delete request; design idempotently and handle timeouts. |
| Serverless shorthand | AWS SAM | Transform AWS::Serverless-2016-10-31 expands Function, Api and SimpleTable; sam build and sam deploy. |
| Local Lambda test | sam local invoke | Uses event JSON and local container; does not emulate every AWS permission/service behavior; cloud integration tests remain necessary. |
| Rapid dev sync | sam sync --watch | Accelerates development with direct service updates where possible; prefer repeatable deployment for production. |
| Infrastructure in TypeScript/Python | AWS CDK | Constructs synthesize CloudFormation; bootstrap environment for asset deployment; diff before deploy. |
| CDK levels | L1 L2 L3 | L1 maps CloudFormation resources, L2 convenient resource constructs, L3 patterns; synthesized template is deployable artifact. |
| Rollback or drift | Stack events and drift detection | Inspect first failure, permissions and replacement effects; drift detects supported resource changes, not all properties. |

## 5. Flow diagram

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

```mermaid
flowchart LR
    A["Template or CDK"] --> B["CloudFormation stack"] --> C["AWS resources"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

- **Preview resource changes** → usually **Change set**. Review replacements and updates before execution; change set does not guarantee successful deployment.
- **Protect stateful resource** → usually **DeletionPolicy and UpdateReplacePolicy**. Retain or snapshot where supported; distinct deletion and replacement behavior.
- **Reference another resource** → usually **Ref and GetAtt**. Ref returns resource-specific identifier; GetAtt returns named attribute; Sub interpolates strings.
- **Share stack output** → usually **Export and ImportValue**. Cross-stack references within account/region; exported values in use cannot be freely changed/deleted.
- **Environment-specific template** → usually **Parameters, Mappings, Conditions**. Validate input; use conditions for optional resources; NoEcho is not a complete secret solution.
- **Custom provisioning** → usually **Custom resource**. Provider must respond to CloudFormation create/update/delete request; design idempotently and handle timeouts.
- **Serverless shorthand** → usually **AWS SAM**. Transform AWS::Serverless-2016-10-31 expands Function, Api and SimpleTable; sam build and sam deploy.
- **Local Lambda test** → usually **sam local invoke**. Uses event JSON and local container; does not emulate every AWS permission/service behavior; cloud integration tests remain necessary.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Preview resource changes

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **preview resource changes**. Which mechanism best addresses it?

- A. Parameters, Mappings, Conditions
- B. DeletionPolicy and UpdateReplacePolicy
- C. AWS CDK
- D. Change set

<details>
<summary>Answer and rationale</summary>

**D. Change set.** Review replacements and updates before execution; change set does not guarantee successful deployment.

- **A** is not the best match here: it addresses environment-specific template rather than the stated requirement.
- **B** is not the best match here: it addresses protect stateful resource rather than the stated requirement.
- **C** is not the best match here: it addresses infrastructure in TypeScript/Python rather than the stated requirement.

</details>

### Q2. Protect stateful resource

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **protect stateful resource**. Which mechanism best addresses it?

- A. Change set
- B. Export and ImportValue
- C. DeletionPolicy and UpdateReplacePolicy
- D. Stack events and drift detection

<details>
<summary>Answer and rationale</summary>

**C. DeletionPolicy and UpdateReplacePolicy.** Retain or snapshot where supported; distinct deletion and replacement behavior.

- **A** is not the best match here: it addresses preview resource changes rather than the stated requirement.
- **B** is not the best match here: it addresses share stack output rather than the stated requirement.
- **D** is not the best match here: it addresses rollback or drift rather than the stated requirement.

</details>

### Q3. Reference another resource

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **reference another resource**. Which mechanism best addresses it?

- A. Ref and GetAtt
- B. Stack events and drift detection
- C. AWS SAM
- D. sam sync --watch

<details>
<summary>Answer and rationale</summary>

**A. Ref and GetAtt.** Ref returns resource-specific identifier; GetAtt returns named attribute; Sub interpolates strings.

- **B** is not the best match here: it addresses rollback or drift rather than the stated requirement.
- **C** is not the best match here: it addresses serverless shorthand rather than the stated requirement.
- **D** is not the best match here: it addresses rapid dev sync rather than the stated requirement.

</details>

### Q4. Share stack output

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **share stack output**. Which mechanism best addresses it?

- A. L1 L2 L3
- B. Export and ImportValue
- C. AWS SAM
- D. Parameters, Mappings, Conditions

<details>
<summary>Answer and rationale</summary>

**B. Export and ImportValue.** Cross-stack references within account/region; exported values in use cannot be freely changed/deleted.

- **A** is not the best match here: it addresses cDK levels rather than the stated requirement.
- **C** is not the best match here: it addresses serverless shorthand rather than the stated requirement.
- **D** is not the best match here: it addresses environment-specific template rather than the stated requirement.

</details>

### Q5. Environment-specific template

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **environment-specific template**. Which mechanism best addresses it?

- A. Parameters, Mappings, Conditions
- B. sam local invoke
- C. AWS CDK
- D. Custom resource

<details>
<summary>Answer and rationale</summary>

**A. Parameters, Mappings, Conditions.** Validate input; use conditions for optional resources; NoEcho is not a complete secret solution.

- **B** is not the best match here: it addresses local Lambda test rather than the stated requirement.
- **C** is not the best match here: it addresses infrastructure in TypeScript/Python rather than the stated requirement.
- **D** is not the best match here: it addresses custom provisioning rather than the stated requirement.

</details>

### Q6. Custom provisioning

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **custom provisioning**. Which mechanism best addresses it?

- A. Custom resource
- B. sam local invoke
- C. sam sync --watch
- D. DeletionPolicy and UpdateReplacePolicy

<details>
<summary>Answer and rationale</summary>

**A. Custom resource.** Provider must respond to CloudFormation create/update/delete request; design idempotently and handle timeouts.

- **B** is not the best match here: it addresses local Lambda test rather than the stated requirement.
- **C** is not the best match here: it addresses rapid dev sync rather than the stated requirement.
- **D** is not the best match here: it addresses protect stateful resource rather than the stated requirement.

</details>

### Q7. Serverless shorthand

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **serverless shorthand**. Which mechanism best addresses it?

- A. L1 L2 L3
- B. AWS SAM
- C. sam sync --watch
- D. Custom resource

<details>
<summary>Answer and rationale</summary>

**B. AWS SAM.** Transform AWS::Serverless-2016-10-31 expands Function, Api and SimpleTable; sam build and sam deploy.

- **A** is not the best match here: it addresses cDK levels rather than the stated requirement.
- **C** is not the best match here: it addresses rapid dev sync rather than the stated requirement.
- **D** is not the best match here: it addresses custom provisioning rather than the stated requirement.

</details>

### Q8. Local Lambda test

A development team is implementing CloudFormation, SAM and CDK. The specific requirement is **local Lambda test**. Which mechanism best addresses it?

- A. Export and ImportValue
- B. sam local invoke
- C. Change set
- D. sam sync --watch

<details>
<summary>Answer and rationale</summary>

**B. sam local invoke.** Uses event JSON and local container; does not emulate every AWS permission/service behavior; cloud integration tests remain necessary.

- **A** is not the best match here: it addresses share stack output rather than the stated requirement.
- **C** is not the best match here: it addresses preview resource changes rather than the stated requirement.
- **D** is not the best match here: it addresses rapid dev sync rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Change set** and verify the expected behavior.
- [ ] Contrast it with **DeletionPolicy and UpdateReplacePolicy** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

| Signal | Answer |
|---|---|
| Preview resource changes | Change set |
| Protect stateful resource | DeletionPolicy and UpdateReplacePolicy |
| Reference another resource | Ref and GetAtt |
| Share stack output | Export and ImportValue |
| Environment-specific template | Parameters, Mappings, Conditions |
| Custom provisioning | Custom resource |
| Serverless shorthand | AWS SAM |
| Local Lambda test | sam local invoke |
| Rapid dev sync | sam sync --watch |
| Infrastructure in TypeScript/Python | AWS CDK |
| CDK levels | L1 L2 L3 |
| Rollback or drift | Stack events and drift detection |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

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
- [CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact](16-CI-CD-CodeBuild-CodeDeploy-CodePipeline-and-CodeArtifact.md)
- [Testing, configuration and application resilience](17-Testing-configuration-and-application-resilience.md)
- [Cognito and application identity](18-Cognito-and-application-identity.md)
- [KMS, Secrets Manager, ACM and data protection](19-KMS-Secrets-Manager-ACM-and-data-protection.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

- [CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
