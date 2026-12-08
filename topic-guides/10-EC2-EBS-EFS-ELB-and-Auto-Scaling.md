# Section 10: EC2, EBS, EFS, ELB and Auto Scaling

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** Medium (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.  
> **Legacy reading:** personal course slides, pages 39–137.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

No major change; health checks and concurrency optimization explicitly mapped to 4.2/4.3. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

A workshop rents machines, disks and shared shelves; a receptionist routes jobs to healthy workers. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

### Instance profile

**Signal:** EC2 app AWS credentials. Attach role rather than access keys; IMDSv2 uses session token and provides temporary credentials.

### User data

**Signal:** First boot setup. Bootstrap software and configuration; inspect cloud-init logs; default behavior usually first boot only.

### EBS

**Signal:** Persistent block storage. Volume is AZ-scoped; snapshots support restoration; instance store is ephemeral local storage.

### EFS

**Signal:** Shared POSIX filesystem. Mount via NFS and mount targets; security group permits NFS; use access points for application isolation.

### Application Load Balancer

**Signal:** HTTP routing by path. Layer 7 listener rules route to target groups; inspect target health and health-check paths.

### Network Load Balancer

**Signal:** TCP or UDP service. Layer 4 connection routing; choose ALB when HTTP application routing is required.

### Health checks

**Signal:** Unhealthy targets. Check port, path, security groups, response codes and application readiness; ALB 503 may indicate no usable targets.

### Target tracking

**Signal:** Scale fleet on demand. ASG adjusts desired capacity from metric; queue backlog per instance can be more meaningful than CPU.

### External session store

**Signal:** Session loss on scaling. Keep app stateless or store sessions in shared cache/database; stickiness alone does not ensure durability.

### Systems Manager Session Manager

**Signal:** SSH-free troubleshooting. Requires managed instance connectivity and role; avoid exposing SSH when possible.

### Launch template

**Signal:** Launch version control. Specify AMI, instance type, profile, security and user data; roll out updates deliberately.

### CloudWatch and agent

**Signal:** Storage/CPU metrics. Default EC2 metrics do not include guest memory/filesystem utilization; install/configure agent if needed.

## 3. Developer deep dive

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws ec2 describe-instances
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| EC2 app AWS credentials | Instance profile | Attach role rather than access keys; IMDSv2 uses session token and provides temporary credentials. |
| First boot setup | User data | Bootstrap software and configuration; inspect cloud-init logs; default behavior usually first boot only. |
| Persistent block storage | EBS | Volume is AZ-scoped; snapshots support restoration; instance store is ephemeral local storage. |
| Shared POSIX filesystem | EFS | Mount via NFS and mount targets; security group permits NFS; use access points for application isolation. |
| HTTP routing by path | Application Load Balancer | Layer 7 listener rules route to target groups; inspect target health and health-check paths. |
| TCP or UDP service | Network Load Balancer | Layer 4 connection routing; choose ALB when HTTP application routing is required. |
| Unhealthy targets | Health checks | Check port, path, security groups, response codes and application readiness; ALB 503 may indicate no usable targets. |
| Scale fleet on demand | Target tracking | ASG adjusts desired capacity from metric; queue backlog per instance can be more meaningful than CPU. |
| Session loss on scaling | External session store | Keep app stateless or store sessions in shared cache/database; stickiness alone does not ensure durability. |
| SSH-free troubleshooting | Systems Manager Session Manager | Requires managed instance connectivity and role; avoid exposing SSH when possible. |
| Launch version control | Launch template | Specify AMI, instance type, profile, security and user data; roll out updates deliberately. |
| Storage/CPU metrics | CloudWatch and agent | Default EC2 metrics do not include guest memory/filesystem utilization; install/configure agent if needed. |

## 5. Flow diagram

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

```mermaid
flowchart LR
    A["Load balancer"] --> B["EC2 application"] --> C["EBS or EFS"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

- **EC2 app AWS credentials** → usually **Instance profile**. Attach role rather than access keys; IMDSv2 uses session token and provides temporary credentials.
- **First boot setup** → usually **User data**. Bootstrap software and configuration; inspect cloud-init logs; default behavior usually first boot only.
- **Persistent block storage** → usually **EBS**. Volume is AZ-scoped; snapshots support restoration; instance store is ephemeral local storage.
- **Shared POSIX filesystem** → usually **EFS**. Mount via NFS and mount targets; security group permits NFS; use access points for application isolation.
- **HTTP routing by path** → usually **Application Load Balancer**. Layer 7 listener rules route to target groups; inspect target health and health-check paths.
- **TCP or UDP service** → usually **Network Load Balancer**. Layer 4 connection routing; choose ALB when HTTP application routing is required.
- **Unhealthy targets** → usually **Health checks**. Check port, path, security groups, response codes and application readiness; ALB 503 may indicate no usable targets.
- **Scale fleet on demand** → usually **Target tracking**. ASG adjusts desired capacity from metric; queue backlog per instance can be more meaningful than CPU.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. EC2 app AWS credentials

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **eC2 app AWS credentials**. Which mechanism best addresses it?

- A. Launch template
- B. Instance profile
- C. User data
- D. Target tracking

<details>
<summary>Answer and rationale</summary>

**B. Instance profile.** Attach role rather than access keys; IMDSv2 uses session token and provides temporary credentials.

- **A** is not the best match here: it addresses launch version control rather than the stated requirement.
- **C** is not the best match here: it addresses first boot setup rather than the stated requirement.
- **D** is not the best match here: it addresses scale fleet on demand rather than the stated requirement.

</details>

### Q2. First boot setup

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **first boot setup**. Which mechanism best addresses it?

- A. Application Load Balancer
- B. User data
- C. Launch template
- D. External session store

<details>
<summary>Answer and rationale</summary>

**B. User data.** Bootstrap software and configuration; inspect cloud-init logs; default behavior usually first boot only.

- **A** is not the best match here: it addresses hTTP routing by path rather than the stated requirement.
- **C** is not the best match here: it addresses launch version control rather than the stated requirement.
- **D** is not the best match here: it addresses session loss on scaling rather than the stated requirement.

</details>

### Q3. Persistent block storage

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **persistent block storage**. Which mechanism best addresses it?

- A. Instance profile
- B. External session store
- C. EBS
- D. Systems Manager Session Manager

<details>
<summary>Answer and rationale</summary>

**C. EBS.** Volume is AZ-scoped; snapshots support restoration; instance store is ephemeral local storage.

- **A** is not the best match here: it addresses eC2 app AWS credentials rather than the stated requirement.
- **B** is not the best match here: it addresses session loss on scaling rather than the stated requirement.
- **D** is not the best match here: it addresses sSH-free troubleshooting rather than the stated requirement.

</details>

### Q4. Shared POSIX filesystem

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **shared POSIX filesystem**. Which mechanism best addresses it?

- A. EFS
- B. Target tracking
- C. Instance profile
- D. Health checks

<details>
<summary>Answer and rationale</summary>

**A. EFS.** Mount via NFS and mount targets; security group permits NFS; use access points for application isolation.

- **B** is not the best match here: it addresses scale fleet on demand rather than the stated requirement.
- **C** is not the best match here: it addresses eC2 app AWS credentials rather than the stated requirement.
- **D** is not the best match here: it addresses unhealthy targets rather than the stated requirement.

</details>

### Q5. HTTP routing by path

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **hTTP routing by path**. Which mechanism best addresses it?

- A. Network Load Balancer
- B. Application Load Balancer
- C. Target tracking
- D. CloudWatch and agent

<details>
<summary>Answer and rationale</summary>

**B. Application Load Balancer.** Layer 7 listener rules route to target groups; inspect target health and health-check paths.

- **A** is not the best match here: it addresses tCP or UDP service rather than the stated requirement.
- **C** is not the best match here: it addresses scale fleet on demand rather than the stated requirement.
- **D** is not the best match here: it addresses storage/CPU metrics rather than the stated requirement.

</details>

### Q6. TCP or UDP service

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **tCP or UDP service**. Which mechanism best addresses it?

- A. Application Load Balancer
- B. Network Load Balancer
- C. Health checks
- D. CloudWatch and agent

<details>
<summary>Answer and rationale</summary>

**B. Network Load Balancer.** Layer 4 connection routing; choose ALB when HTTP application routing is required.

- **A** is not the best match here: it addresses hTTP routing by path rather than the stated requirement.
- **C** is not the best match here: it addresses unhealthy targets rather than the stated requirement.
- **D** is not the best match here: it addresses storage/CPU metrics rather than the stated requirement.

</details>

### Q7. Unhealthy targets

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **unhealthy targets**. Which mechanism best addresses it?

- A. External session store
- B. Target tracking
- C. Launch template
- D. Health checks

<details>
<summary>Answer and rationale</summary>

**D. Health checks.** Check port, path, security groups, response codes and application readiness; ALB 503 may indicate no usable targets.

- **A** is not the best match here: it addresses session loss on scaling rather than the stated requirement.
- **B** is not the best match here: it addresses scale fleet on demand rather than the stated requirement.
- **C** is not the best match here: it addresses launch version control rather than the stated requirement.

</details>

### Q8. Scale fleet on demand

A development team is implementing EC2, EBS, EFS, ELB and Auto Scaling. The specific requirement is **scale fleet on demand**. Which mechanism best addresses it?

- A. Target tracking
- B. EFS
- C. CloudWatch and agent
- D. EBS

<details>
<summary>Answer and rationale</summary>

**A. Target tracking.** ASG adjusts desired capacity from metric; queue backlog per instance can be more meaningful than CPU.

- **B** is not the best match here: it addresses shared POSIX filesystem rather than the stated requirement.
- **C** is not the best match here: it addresses storage/CPU metrics rather than the stated requirement.
- **D** is not the best match here: it addresses persistent block storage rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **Instance profile** and verify the expected behavior.
- [ ] Contrast it with **User data** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

| Signal | Answer |
|---|---|
| EC2 app AWS credentials | Instance profile |
| First boot setup | User data |
| Persistent block storage | EBS |
| Shared POSIX filesystem | EFS |
| HTTP routing by path | Application Load Balancer |
| TCP or UDP service | Network Load Balancer |
| Unhealthy targets | Health checks |
| Scale fleet on demand | Target tracking |
| Session loss on scaling | External session store |
| SSH-free troubleshooting | Systems Manager Session Manager |
| Launch version control | Launch template |
| Storage/CPU metrics | CloudWatch and agent |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
- [Amazon API Gateway](05-Amazon-API-Gateway.md)
- [Amazon SQS and SNS](06-Amazon-SQS-and-SNS.md)
- [Kinesis Data Streams and Data Firehose](07-Kinesis-Data-Streams-and-Data-Firehose.md)
- [EventBridge and Step Functions](08-EventBridge-and-Step-Functions.md)
- [RDS, Aurora and ElastiCache](09-RDS-Aurora-and-ElastiCache.md)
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

> Task mapping: 1.1, 2.1, 3.1, 3.3, 4.2, 4.3.

- [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.3** — CI/CD and releases ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.2** — Observability ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
