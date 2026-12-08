# Section 14: Elastic Beanstalk and Amplify

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** Medium (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 3.1, 3.2, 3.3, 4.1.  
> **Legacy reading:** personal course slides, pages 355–379; 782–804.

## 🆕 What changed in DVA-C03

> Task mapping: 3.1, 3.2, 3.3, 4.1.

Environment testing includes Amplify branches explicitly; no major Beanstalk-specific change. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 3.1, 3.2, 3.3, 4.1.

A managed workshop sets up the infrastructure around your application package. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 3.1, 3.2, 3.3, 4.1.

### Elastic Beanstalk

**Signal:** Deploy app without manually wiring infrastructure. Application versions deployed to environments; platform manages underlying resources; developer retains application responsibility.

### Environment configuration

**Signal:** Single instance vs load-balanced. Choose based on need; production commonly uses load-balanced environment with health checks.

### All at once

**Signal:** Fast release with downtime. Deploy to all instances simultaneously; rollback by redeploying prior version.

### Rolling with additional batch

**Signal:** Keep capacity during update. Launch extra batch before replacing existing batches; extra temporary capacity.

### Immutable deployment

**Signal:** Isolate new version. Launch fresh instances and shift after healthy; more capacity but isolation from old version.

### Blue/green CNAME swap

**Signal:** Separate environment switch. Deploy and test new environment, then swap URLs; account for DNS caching and shared database compatibility.

### Traffic splitting

**Signal:** Gradual release. Canary-style fraction of traffic when supported; inspect health before completing.

### Platform hooks and .ebextensions

**Signal:** Instance customization. Use supported files and platform lifecycle; examine hook failures and deployment logs.

### SQS worker tier

**Signal:** Worker environment. Consumes jobs from queue and forwards to app; handle retries and idempotency.

### AWS Amplify Hosting

**Signal:** Branch-based web deployment. Connect repository and configure build settings, branch environments and variables; verify frontend output.

### Build and deployment logs

**Signal:** Failed build. Check runtime, dependencies, artifact directory, permissions, environment configuration.

### External database

**Signal:** Database lifecycle. Decouple database from disposable environment where data must survive termination.

## 3. Developer deep dive

> Task mapping: 3.1, 3.2, 3.3, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws elasticbeanstalk describe-environments
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 3.1, 3.2, 3.3, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Deploy app without manually wiring infrastructure | Elastic Beanstalk | Application versions deployed to environments; platform manages underlying resources; developer retains application responsibility. |
| Single instance vs load-balanced | Environment configuration | Choose based on need; production commonly uses load-balanced environment with health checks. |
| Fast release with downtime | All at once | Deploy to all instances simultaneously; rollback by redeploying prior version. |
| Keep capacity during update | Rolling with additional batch | Launch extra batch before replacing existing batches; extra temporary capacity. |
| Isolate new version | Immutable deployment | Launch fresh instances and shift after healthy; more capacity but isolation from old version. |
| Separate environment switch | Blue/green CNAME swap | Deploy and test new environment, then swap URLs; account for DNS caching and shared database compatibility. |
| Gradual release | Traffic splitting | Canary-style fraction of traffic when supported; inspect health before completing. |
| Instance customization | Platform hooks and .ebextensions | Use supported files and platform lifecycle; examine hook failures and deployment logs. |
| Worker environment | SQS worker tier | Consumes jobs from queue and forwards to app; handle retries and idempotency. |
| Branch-based web deployment | AWS Amplify Hosting | Connect repository and configure build settings, branch environments and variables; verify frontend output. |
| Failed build | Build and deployment logs | Check runtime, dependencies, artifact directory, permissions, environment configuration. |
| Database lifecycle | External database | Decouple database from disposable environment where data must survive termination. |

## 5. Flow diagram

> Task mapping: 3.1, 3.2, 3.3, 4.1.

```mermaid
flowchart LR
    A["Source revision"] --> B["Managed environment"] --> C["Application endpoint"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 3.1, 3.2, 3.3, 4.1.

- **Deploy app without manually wiring infrastructure** → usually **Elastic Beanstalk**. Application versions deployed to environments; platform manages underlying resources; developer retains application responsibility.
- **Single instance vs load-balanced** → usually **Environment configuration**. Choose based on need; production commonly uses load-balanced environment with health checks.
- **Fast release with downtime** → usually **All at once**. Deploy to all instances simultaneously; rollback by redeploying prior version.
- **Keep capacity during update** → usually **Rolling with additional batch**. Launch extra batch before replacing existing batches; extra temporary capacity.
- **Isolate new version** → usually **Immutable deployment**. Launch fresh instances and shift after healthy; more capacity but isolation from old version.
- **Separate environment switch** → usually **Blue/green CNAME swap**. Deploy and test new environment, then swap URLs; account for DNS caching and shared database compatibility.
- **Gradual release** → usually **Traffic splitting**. Canary-style fraction of traffic when supported; inspect health before completing.
- **Instance customization** → usually **Platform hooks and .ebextensions**. Use supported files and platform lifecycle; examine hook failures and deployment logs.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 3.1, 3.2, 3.3, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Deploy app without manually wiring infrastructure

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **deploy app without manually wiring infrastructure**. Which mechanism best addresses it?

- A. Elastic Beanstalk
- B. Build and deployment logs
- C. AWS Amplify Hosting
- D. All at once

<details>
<summary>Answer and rationale</summary>

**A. Elastic Beanstalk.** Application versions deployed to environments; platform manages underlying resources; developer retains application responsibility.

- **B** is not the best match here: it addresses failed build rather than the stated requirement.
- **C** is not the best match here: it addresses branch-based web deployment rather than the stated requirement.
- **D** is not the best match here: it addresses fast release with downtime rather than the stated requirement.

</details>

### Q2. Single instance vs load-balanced

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **single instance vs load-balanced**. Which mechanism best addresses it?

- A. Environment configuration
- B. SQS worker tier
- C. Blue/green CNAME swap
- D. All at once

<details>
<summary>Answer and rationale</summary>

**A. Environment configuration.** Choose based on need; production commonly uses load-balanced environment with health checks.

- **B** is not the best match here: it addresses worker environment rather than the stated requirement.
- **C** is not the best match here: it addresses separate environment switch rather than the stated requirement.
- **D** is not the best match here: it addresses fast release with downtime rather than the stated requirement.

</details>

### Q3. Fast release with downtime

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **fast release with downtime**. Which mechanism best addresses it?

- A. All at once
- B. Environment configuration
- C. Blue/green CNAME swap
- D. Platform hooks and .ebextensions

<details>
<summary>Answer and rationale</summary>

**A. All at once.** Deploy to all instances simultaneously; rollback by redeploying prior version.

- **B** is not the best match here: it addresses single instance vs load-balanced rather than the stated requirement.
- **C** is not the best match here: it addresses separate environment switch rather than the stated requirement.
- **D** is not the best match here: it addresses instance customization rather than the stated requirement.

</details>

### Q4. Keep capacity during update

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **keep capacity during update**. Which mechanism best addresses it?

- A. Traffic splitting
- B. AWS Amplify Hosting
- C. Rolling with additional batch
- D. Blue/green CNAME swap

<details>
<summary>Answer and rationale</summary>

**C. Rolling with additional batch.** Launch extra batch before replacing existing batches; extra temporary capacity.

- **A** is not the best match here: it addresses gradual release rather than the stated requirement.
- **B** is not the best match here: it addresses branch-based web deployment rather than the stated requirement.
- **D** is not the best match here: it addresses separate environment switch rather than the stated requirement.

</details>

### Q5. Isolate new version

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **isolate new version**. Which mechanism best addresses it?

- A. Environment configuration
- B. All at once
- C. Elastic Beanstalk
- D. Immutable deployment

<details>
<summary>Answer and rationale</summary>

**D. Immutable deployment.** Launch fresh instances and shift after healthy; more capacity but isolation from old version.

- **A** is not the best match here: it addresses single instance vs load-balanced rather than the stated requirement.
- **B** is not the best match here: it addresses fast release with downtime rather than the stated requirement.
- **C** is not the best match here: it addresses deploy app without manually wiring infrastructure rather than the stated requirement.

</details>

### Q6. Separate environment switch

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **separate environment switch**. Which mechanism best addresses it?

- A. Blue/green CNAME swap
- B. Environment configuration
- C. Immutable deployment
- D. Elastic Beanstalk

<details>
<summary>Answer and rationale</summary>

**A. Blue/green CNAME swap.** Deploy and test new environment, then swap URLs; account for DNS caching and shared database compatibility.

- **B** is not the best match here: it addresses single instance vs load-balanced rather than the stated requirement.
- **C** is not the best match here: it addresses isolate new version rather than the stated requirement.
- **D** is not the best match here: it addresses deploy app without manually wiring infrastructure rather than the stated requirement.

</details>

### Q7. Gradual release

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **gradual release**. Which mechanism best addresses it?

- A. Environment configuration
- B. Build and deployment logs
- C. SQS worker tier
- D. Traffic splitting

<details>
<summary>Answer and rationale</summary>

**D. Traffic splitting.** Canary-style fraction of traffic when supported; inspect health before completing.

- **A** is not the best match here: it addresses single instance vs load-balanced rather than the stated requirement.
- **B** is not the best match here: it addresses failed build rather than the stated requirement.
- **C** is not the best match here: it addresses worker environment rather than the stated requirement.

</details>

### Q8. Instance customization

A development team is implementing Elastic Beanstalk and Amplify. The specific requirement is **instance customization**. Which mechanism best addresses it?

- A. Platform hooks and .ebextensions
- B. Environment configuration
- C. SQS worker tier
- D. All at once

<details>
<summary>Answer and rationale</summary>

**A. Platform hooks and .ebextensions.** Use supported files and platform lifecycle; examine hook failures and deployment logs.

- **B** is not the best match here: it addresses single instance vs load-balanced rather than the stated requirement.
- **C** is not the best match here: it addresses worker environment rather than the stated requirement.
- **D** is not the best match here: it addresses fast release with downtime rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 3.1, 3.2, 3.3, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Elastic Beanstalk** and verify the expected behavior.
- [ ] Contrast it with **Environment configuration** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 3.1, 3.2, 3.3, 4.1.

| Signal | Answer |
|---|---|
| Deploy app without manually wiring infrastructure | Elastic Beanstalk |
| Single instance vs load-balanced | Environment configuration |
| Fast release with downtime | All at once |
| Keep capacity during update | Rolling with additional batch |
| Isolate new version | Immutable deployment |
| Separate environment switch | Blue/green CNAME swap |
| Gradual release | Traffic splitting |
| Instance customization | Platform hooks and .ebextensions |
| Worker environment | SQS worker tier |
| Branch-based web deployment | AWS Amplify Hosting |
| Failed build | Build and deployment logs |
| Database lifecycle | External database |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 3.1, 3.2, 3.3, 4.1.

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
- [ECR, Docker, ECS, EKS and Fargate](13-ECR-Docker-ECS-EKS-and-Fargate.md)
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

> Task mapping: 3.1, 3.2, 3.3, 4.1.

- [Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
