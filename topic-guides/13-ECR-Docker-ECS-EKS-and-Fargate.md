# Section 13: ECR, Docker, ECS, EKS and Fargate

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.  
> **Legacy reading:** personal course slides, pages 313–354.

## 🆕 What changed in DVA-C03

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

New image build/tag/lifecycle skill 3.1.2 and explicit orchestration deployment 3.3.2. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

An image is a sealed recipe; the orchestrator keeps the requested number of running kitchens. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

### Container image digest

**Signal:** Reproducible deployment artifact. Use immutable tags or digest; avoid mutable latest in production; multi-stage builds reduce image size.

### ECR authentication

**Signal:** Push private image. Get login password and docker login; CI role needs ECR upload and PutImage permissions; repository lifecycle cleans older images.

### ECS task role

**Signal:** App AWS API permissions. Application uses task role; task execution role is for ECS agent image pulls, logs and referenced secrets.

### Fargate

**Signal:** No server management. Run supported ECS tasks or EKS pods without managing EC2 workers; task/pod sizing and networking still matter.

### Task definition

**Signal:** ECS deployment configuration. Immutable revision defines image, CPU/memory, ports, environment, secrets and roles; service maintains desired tasks.

### Deployment circuit breaker

**Signal:** Rolling update safety. ECS rolling deployment can detect failures and roll back when configured; watch events and health checks.

### Deployment manifest

**Signal:** Kubernetes deployment. Desired replicas, image, rolling update parameters; Service exposes pods; readiness controls traffic.

### Pod Identity or IRSA

**Signal:** Kubernetes AWS credentials. Associate workload with scoped IAM permissions; verify supported environment; never reuse node role unnecessarily.

### Execution role and network

**Signal:** Image pull failure. Inspect image URI/tag, ECR permissions, platform architecture and NAT/endpoints; check stopped task reason or pod events.

### Secrets configuration

**Signal:** Secret injection. Reference secret rather than embedding in image; restart/redeploy to refresh environment-injected values.

### CPU/memory and probes

**Signal:** Resource pressure. Inspect OOM kills, throttling, health checks and logs; distinguish readiness from liveness.

### ECR image scanning

**Signal:** Container vulnerability. Scan and fix dependencies, rebuild and redeploy; do not put secrets in build layers.

## 3. Developer deep dive

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws ecs describe-services --cluster example --services api
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Reproducible deployment artifact | Container image digest | Use immutable tags or digest; avoid mutable latest in production; multi-stage builds reduce image size. |
| Push private image | ECR authentication | Get login password and docker login; CI role needs ECR upload and PutImage permissions; repository lifecycle cleans older images. |
| App AWS API permissions | ECS task role | Application uses task role; task execution role is for ECS agent image pulls, logs and referenced secrets. |
| No server management | Fargate | Run supported ECS tasks or EKS pods without managing EC2 workers; task/pod sizing and networking still matter. |
| ECS deployment configuration | Task definition | Immutable revision defines image, CPU/memory, ports, environment, secrets and roles; service maintains desired tasks. |
| Rolling update safety | Deployment circuit breaker | ECS rolling deployment can detect failures and roll back when configured; watch events and health checks. |
| Kubernetes deployment | Deployment manifest | Desired replicas, image, rolling update parameters; Service exposes pods; readiness controls traffic. |
| Kubernetes AWS credentials | Pod Identity or IRSA | Associate workload with scoped IAM permissions; verify supported environment; never reuse node role unnecessarily. |
| Image pull failure | Execution role and network | Inspect image URI/tag, ECR permissions, platform architecture and NAT/endpoints; check stopped task reason or pod events. |
| Secret injection | Secrets configuration | Reference secret rather than embedding in image; restart/redeploy to refresh environment-injected values. |
| Resource pressure | CPU/memory and probes | Inspect OOM kills, throttling, health checks and logs; distinguish readiness from liveness. |
| Container vulnerability | ECR image scanning | Scan and fix dependencies, rebuild and redeploy; do not put secrets in build layers. |

## 5. Flow diagram

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

```mermaid
flowchart LR
    A["ECR image"] --> B["ECS or EKS workload"] --> C["Load balancer"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

- **Reproducible deployment artifact** → usually **Container image digest**. Use immutable tags or digest; avoid mutable latest in production; multi-stage builds reduce image size.
- **Push private image** → usually **ECR authentication**. Get login password and docker login; CI role needs ECR upload and PutImage permissions; repository lifecycle cleans older images.
- **App AWS API permissions** → usually **ECS task role**. Application uses task role; task execution role is for ECS agent image pulls, logs and referenced secrets.
- **No server management** → usually **Fargate**. Run supported ECS tasks or EKS pods without managing EC2 workers; task/pod sizing and networking still matter.
- **ECS deployment configuration** → usually **Task definition**. Immutable revision defines image, CPU/memory, ports, environment, secrets and roles; service maintains desired tasks.
- **Rolling update safety** → usually **Deployment circuit breaker**. ECS rolling deployment can detect failures and roll back when configured; watch events and health checks.
- **Kubernetes deployment** → usually **Deployment manifest**. Desired replicas, image, rolling update parameters; Service exposes pods; readiness controls traffic.
- **Kubernetes AWS credentials** → usually **Pod Identity or IRSA**. Associate workload with scoped IAM permissions; verify supported environment; never reuse node role unnecessarily.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Reproducible deployment artifact

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **reproducible deployment artifact**. Which mechanism best addresses it?

- A. Fargate
- B. Container image digest
- C. ECR image scanning
- D. Deployment circuit breaker

<details>
<summary>Answer and rationale</summary>

**B. Container image digest.** Use immutable tags or digest; avoid mutable latest in production; multi-stage builds reduce image size.

- **A** is not the best match here: it addresses no server management rather than the stated requirement.
- **C** is not the best match here: it addresses container vulnerability rather than the stated requirement.
- **D** is not the best match here: it addresses rolling update safety rather than the stated requirement.

</details>

### Q2. Push private image

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **push private image**. Which mechanism best addresses it?

- A. Task definition
- B. CPU/memory and probes
- C. Fargate
- D. ECR authentication

<details>
<summary>Answer and rationale</summary>

**D. ECR authentication.** Get login password and docker login; CI role needs ECR upload and PutImage permissions; repository lifecycle cleans older images.

- **A** is not the best match here: it addresses eCS deployment configuration rather than the stated requirement.
- **B** is not the best match here: it addresses resource pressure rather than the stated requirement.
- **C** is not the best match here: it addresses no server management rather than the stated requirement.

</details>

### Q3. App AWS API permissions

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **app AWS API permissions**. Which mechanism best addresses it?

- A. Pod Identity or IRSA
- B. ECS task role
- C. Container image digest
- D. Deployment circuit breaker

<details>
<summary>Answer and rationale</summary>

**B. ECS task role.** Application uses task role; task execution role is for ECS agent image pulls, logs and referenced secrets.

- **A** is not the best match here: it addresses kubernetes AWS credentials rather than the stated requirement.
- **C** is not the best match here: it addresses reproducible deployment artifact rather than the stated requirement.
- **D** is not the best match here: it addresses rolling update safety rather than the stated requirement.

</details>

### Q4. No server management

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **no server management**. Which mechanism best addresses it?

- A. Fargate
- B. ECR authentication
- C. Deployment circuit breaker
- D. ECS task role

<details>
<summary>Answer and rationale</summary>

**A. Fargate.** Run supported ECS tasks or EKS pods without managing EC2 workers; task/pod sizing and networking still matter.

- **B** is not the best match here: it addresses push private image rather than the stated requirement.
- **C** is not the best match here: it addresses rolling update safety rather than the stated requirement.
- **D** is not the best match here: it addresses app AWS API permissions rather than the stated requirement.

</details>

### Q5. ECS deployment configuration

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **eCS deployment configuration**. Which mechanism best addresses it?

- A. Task definition
- B. Deployment circuit breaker
- C. Deployment manifest
- D. ECS task role

<details>
<summary>Answer and rationale</summary>

**A. Task definition.** Immutable revision defines image, CPU/memory, ports, environment, secrets and roles; service maintains desired tasks.

- **B** is not the best match here: it addresses rolling update safety rather than the stated requirement.
- **C** is not the best match here: it addresses kubernetes deployment rather than the stated requirement.
- **D** is not the best match here: it addresses app AWS API permissions rather than the stated requirement.

</details>

### Q6. Rolling update safety

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **rolling update safety**. Which mechanism best addresses it?

- A. ECR image scanning
- B. Deployment circuit breaker
- C. Pod Identity or IRSA
- D. Deployment manifest

<details>
<summary>Answer and rationale</summary>

**B. Deployment circuit breaker.** ECS rolling deployment can detect failures and roll back when configured; watch events and health checks.

- **A** is not the best match here: it addresses container vulnerability rather than the stated requirement.
- **C** is not the best match here: it addresses kubernetes AWS credentials rather than the stated requirement.
- **D** is not the best match here: it addresses kubernetes deployment rather than the stated requirement.

</details>

### Q7. Kubernetes deployment

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **kubernetes deployment**. Which mechanism best addresses it?

- A. Deployment circuit breaker
- B. Deployment manifest
- C. CPU/memory and probes
- D. Task definition

<details>
<summary>Answer and rationale</summary>

**B. Deployment manifest.** Desired replicas, image, rolling update parameters; Service exposes pods; readiness controls traffic.

- **A** is not the best match here: it addresses rolling update safety rather than the stated requirement.
- **C** is not the best match here: it addresses resource pressure rather than the stated requirement.
- **D** is not the best match here: it addresses eCS deployment configuration rather than the stated requirement.

</details>

### Q8. Kubernetes AWS credentials

A development team is implementing ECR, Docker, ECS, EKS and Fargate. The specific requirement is **kubernetes AWS credentials**. Which mechanism best addresses it?

- A. ECR image scanning
- B. Pod Identity or IRSA
- C. Secrets configuration
- D. Execution role and network

<details>
<summary>Answer and rationale</summary>

**B. Pod Identity or IRSA.** Associate workload with scoped IAM permissions; verify supported environment; never reuse node role unnecessarily.

- **A** is not the best match here: it addresses container vulnerability rather than the stated requirement.
- **C** is not the best match here: it addresses secret injection rather than the stated requirement.
- **D** is not the best match here: it addresses image pull failure rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Container image digest** and verify the expected behavior.
- [ ] Contrast it with **ECR authentication** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

| Signal | Answer |
|---|---|
| Reproducible deployment artifact | Container image digest |
| Push private image | ECR authentication |
| App AWS API permissions | ECS task role |
| No server management | Fargate |
| ECS deployment configuration | Task definition |
| Rolling update safety | Deployment circuit breaker |
| Kubernetes deployment | Deployment manifest |
| Kubernetes AWS credentials | Pod Identity or IRSA |
| Image pull failure | Execution role and network |
| Secret injection | Secrets configuration |
| Resource pressure | CPU/memory and probes |
| Container vulnerability | ECR image scanning |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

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

> Task mapping: 2.1, 3.1, 3.2, 3.3, 4.1, 4.2.

- [ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.2** — Observability ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
