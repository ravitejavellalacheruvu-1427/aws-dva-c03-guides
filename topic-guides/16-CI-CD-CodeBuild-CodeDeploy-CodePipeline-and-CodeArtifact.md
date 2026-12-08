# Section 16: CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 3.1, 3.2, 3.3, 2.1, 4.1.  
> **Legacy reading:** personal course slides, pages 701–732.

## 🆕 What changed in DVA-C03

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

AI testing, deployment approvals/provisioning/validation added; deployment strategy remains central. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

An assembly line checks code, builds a package, tests it and releases it in controlled stages. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

### CodePipeline

**Signal:** Pipeline orchestration. Stages/actions connect source, build, test, approval and deploy; artifacts transfer via configured artifact store.

### CodeBuild

**Signal:** Compile and test. buildspec defines install, pre_build, build, post_build, artifacts and reports; use service role and secret references.

### CodeArtifact

**Signal:** Private package dependencies. Authenticate package manager using temporary token; configure upstream/external connections and repository policies.

### CodeDeploy

**Signal:** Deploy revisions. AppSpec defines supported target deployment instructions and lifecycle hooks; EC2 agents required where applicable.

### Canary or linear deployment

**Signal:** Lambda traffic shift. CodeDeploy routes alias traffic over time; hooks and alarms validate release; all-at-once has largest immediate exposure.

### Deployment alarms

**Signal:** Rollback on bad metrics. Configure CloudWatch alarms and automatic rollback; database schema compatibility needs separate planning.

### ECS deployment strategy

**Signal:** Blue/green container release. New task set and health validation before traffic switch; verify supported controller/configuration.

### Approval action

**Signal:** Manual production gate. Explicit approval before production stage; AI recommendations must not silently bypass authority.

### Branch and artifact promotion

**Signal:** Separate environments. Promote same tested immutable artifact; keep env-specific configuration outside artifact; trace commit and image digest.

### CloudWatch build logs

**Signal:** Failed build. Locate failing phase, command exit code, dependency auth, network and runtime; don't retry deterministic build error blindly.

### Scoped roles and artifact KMS

**Signal:** Cross-account deploy. Pipeline role assumes target role; artifact bucket/key policies permit necessary access; use temporary credentials.

### Review and validation

**Signal:** AI-generated pipeline changes. Generate tests/config suggestions, scan security, review IaC diff and enforce approval; verify tool feature availability.

## 3. Developer deep dive

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws codepipeline get-pipeline-state --name ExamplePipeline
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html) |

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
| Pipeline orchestration | CodePipeline | Stages/actions connect source, build, test, approval and deploy; artifacts transfer via configured artifact store. |
| Compile and test | CodeBuild | buildspec defines install, pre_build, build, post_build, artifacts and reports; use service role and secret references. |
| Private package dependencies | CodeArtifact | Authenticate package manager using temporary token; configure upstream/external connections and repository policies. |
| Deploy revisions | CodeDeploy | AppSpec defines supported target deployment instructions and lifecycle hooks; EC2 agents required where applicable. |
| Lambda traffic shift | Canary or linear deployment | CodeDeploy routes alias traffic over time; hooks and alarms validate release; all-at-once has largest immediate exposure. |
| Rollback on bad metrics | Deployment alarms | Configure CloudWatch alarms and automatic rollback; database schema compatibility needs separate planning. |
| Blue/green container release | ECS deployment strategy | New task set and health validation before traffic switch; verify supported controller/configuration. |
| Manual production gate | Approval action | Explicit approval before production stage; AI recommendations must not silently bypass authority. |
| Separate environments | Branch and artifact promotion | Promote same tested immutable artifact; keep env-specific configuration outside artifact; trace commit and image digest. |
| Failed build | CloudWatch build logs | Locate failing phase, command exit code, dependency auth, network and runtime; don't retry deterministic build error blindly. |
| Cross-account deploy | Scoped roles and artifact KMS | Pipeline role assumes target role; artifact bucket/key policies permit necessary access; use temporary credentials. |
| AI-generated pipeline changes | Review and validation | Generate tests/config suggestions, scan security, review IaC diff and enforce approval; verify tool feature availability. |

## 5. Flow diagram

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

```mermaid
flowchart LR
    A["Source"] --> B["Build and test"] --> C["Deploy"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

- **Pipeline orchestration** → usually **CodePipeline**. Stages/actions connect source, build, test, approval and deploy; artifacts transfer via configured artifact store.
- **Compile and test** → usually **CodeBuild**. buildspec defines install, pre_build, build, post_build, artifacts and reports; use service role and secret references.
- **Private package dependencies** → usually **CodeArtifact**. Authenticate package manager using temporary token; configure upstream/external connections and repository policies.
- **Deploy revisions** → usually **CodeDeploy**. AppSpec defines supported target deployment instructions and lifecycle hooks; EC2 agents required where applicable.
- **Lambda traffic shift** → usually **Canary or linear deployment**. CodeDeploy routes alias traffic over time; hooks and alarms validate release; all-at-once has largest immediate exposure.
- **Rollback on bad metrics** → usually **Deployment alarms**. Configure CloudWatch alarms and automatic rollback; database schema compatibility needs separate planning.
- **Blue/green container release** → usually **ECS deployment strategy**. New task set and health validation before traffic switch; verify supported controller/configuration.
- **Manual production gate** → usually **Approval action**. Explicit approval before production stage; AI recommendations must not silently bypass authority.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Pipeline orchestration

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **pipeline orchestration**. Which mechanism best addresses it?

- A. Scoped roles and artifact KMS
- B. CodePipeline
- C. ECS deployment strategy
- D. Branch and artifact promotion

<details>
<summary>Answer and rationale</summary>

**B. CodePipeline.** Stages/actions connect source, build, test, approval and deploy; artifacts transfer via configured artifact store.

- **A** is not the best match here: it addresses cross-account deploy rather than the stated requirement.
- **C** is not the best match here: it addresses blue/green container release rather than the stated requirement.
- **D** is not the best match here: it addresses separate environments rather than the stated requirement.

</details>

### Q2. Compile and test

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **compile and test**. Which mechanism best addresses it?

- A. Branch and artifact promotion
- B. Approval action
- C. CodeBuild
- D. CodePipeline

<details>
<summary>Answer and rationale</summary>

**C. CodeBuild.** buildspec defines install, pre_build, build, post_build, artifacts and reports; use service role and secret references.

- **A** is not the best match here: it addresses separate environments rather than the stated requirement.
- **B** is not the best match here: it addresses manual production gate rather than the stated requirement.
- **D** is not the best match here: it addresses pipeline orchestration rather than the stated requirement.

</details>

### Q3. Private package dependencies

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **private package dependencies**. Which mechanism best addresses it?

- A. CodePipeline
- B. CodeArtifact
- C. Scoped roles and artifact KMS
- D. Deployment alarms

<details>
<summary>Answer and rationale</summary>

**B. CodeArtifact.** Authenticate package manager using temporary token; configure upstream/external connections and repository policies.

- **A** is not the best match here: it addresses pipeline orchestration rather than the stated requirement.
- **C** is not the best match here: it addresses cross-account deploy rather than the stated requirement.
- **D** is not the best match here: it addresses rollback on bad metrics rather than the stated requirement.

</details>

### Q4. Deploy revisions

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **deploy revisions**. Which mechanism best addresses it?

- A. CodeDeploy
- B. CodePipeline
- C. Deployment alarms
- D. Scoped roles and artifact KMS

<details>
<summary>Answer and rationale</summary>

**A. CodeDeploy.** AppSpec defines supported target deployment instructions and lifecycle hooks; EC2 agents required where applicable.

- **B** is not the best match here: it addresses pipeline orchestration rather than the stated requirement.
- **C** is not the best match here: it addresses rollback on bad metrics rather than the stated requirement.
- **D** is not the best match here: it addresses cross-account deploy rather than the stated requirement.

</details>

### Q5. Lambda traffic shift

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **lambda traffic shift**. Which mechanism best addresses it?

- A. Canary or linear deployment
- B. CodeArtifact
- C. CodePipeline
- D. Review and validation

<details>
<summary>Answer and rationale</summary>

**A. Canary or linear deployment.** CodeDeploy routes alias traffic over time; hooks and alarms validate release; all-at-once has largest immediate exposure.

- **B** is not the best match here: it addresses private package dependencies rather than the stated requirement.
- **C** is not the best match here: it addresses pipeline orchestration rather than the stated requirement.
- **D** is not the best match here: it addresses aI-generated pipeline changes rather than the stated requirement.

</details>

### Q6. Rollback on bad metrics

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **rollback on bad metrics**. Which mechanism best addresses it?

- A. ECS deployment strategy
- B. Deployment alarms
- C. CodeDeploy
- D. Canary or linear deployment

<details>
<summary>Answer and rationale</summary>

**B. Deployment alarms.** Configure CloudWatch alarms and automatic rollback; database schema compatibility needs separate planning.

- **A** is not the best match here: it addresses blue/green container release rather than the stated requirement.
- **C** is not the best match here: it addresses deploy revisions rather than the stated requirement.
- **D** is not the best match here: it addresses lambda traffic shift rather than the stated requirement.

</details>

### Q7. Blue/green container release

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **blue/green container release**. Which mechanism best addresses it?

- A. ECS deployment strategy
- B. Approval action
- C. Branch and artifact promotion
- D. Deployment alarms

<details>
<summary>Answer and rationale</summary>

**A. ECS deployment strategy.** New task set and health validation before traffic switch; verify supported controller/configuration.

- **B** is not the best match here: it addresses manual production gate rather than the stated requirement.
- **C** is not the best match here: it addresses separate environments rather than the stated requirement.
- **D** is not the best match here: it addresses rollback on bad metrics rather than the stated requirement.

</details>

### Q8. Manual production gate

A development team is implementing CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact. The specific requirement is **manual production gate**. Which mechanism best addresses it?

- A. CodePipeline
- B. Scoped roles and artifact KMS
- C. Canary or linear deployment
- D. Approval action

<details>
<summary>Answer and rationale</summary>

**D. Approval action.** Explicit approval before production stage; AI recommendations must not silently bypass authority.

- **A** is not the best match here: it addresses pipeline orchestration rather than the stated requirement.
- **B** is not the best match here: it addresses cross-account deploy rather than the stated requirement.
- **C** is not the best match here: it addresses lambda traffic shift rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **CodePipeline** and verify the expected behavior.
- [ ] Contrast it with **CodeBuild** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

| Signal | Answer |
|---|---|
| Pipeline orchestration | CodePipeline |
| Compile and test | CodeBuild |
| Private package dependencies | CodeArtifact |
| Deploy revisions | CodeDeploy |
| Lambda traffic shift | Canary or linear deployment |
| Rollback on bad metrics | Deployment alarms |
| Blue/green container release | ECS deployment strategy |
| Manual production gate | Approval action |
| Separate environments | Branch and artifact promotion |
| Failed build | CloudWatch build logs |
| Cross-account deploy | Scoped roles and artifact KMS |
| AI-generated pipeline changes | Review and validation |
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
- [CloudFormation, SAM and CDK](15-CloudFormation-SAM-and-CDK.md)
- [Testing, configuration and application resilience](17-Testing-configuration-and-application-resilience.md)
- [Cognito and application identity](18-Cognito-and-application-identity.md)
- [KMS, Secrets Manager, ACM and data protection](19-KMS-Secrets-Manager-ACM-and-data-protection.md)
- [CloudWatch, CloudTrail, X-Ray and observability](20-CloudWatch-CloudTrail-X-Ray-and-observability.md)
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 3.1, 3.2, 3.3, 2.1, 4.1.

- [CodePipeline User Guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
