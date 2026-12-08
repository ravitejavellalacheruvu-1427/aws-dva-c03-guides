# Section 11: VPC, PrivateLink and Route 53

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** Medium (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.2, 2.1, 2.3, 4.1.  
> **Legacy reading:** personal course slides, pages 165–212.

## 🆕 What changed in DVA-C03

> Task mapping: 1.2, 2.1, 2.3, 4.1.

Private AI connectivity explicitly added to 2.3. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.2, 2.1, 2.3, 4.1.

A building has private rooms, exits and internal directory signs. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.2, 2.1, 2.3, 4.1.

### NAT gateway

**Signal:** Private subnet internet egress. Route outbound IPv4 through NAT in public subnet with internet gateway; no unsolicited inbound path.

### Gateway endpoint

**Signal:** Private S3 or DynamoDB access. Route table target for supported service; endpoint policy constrains access but does not replace IAM.

### Interface endpoint

**Signal:** Private API service connection. PrivateLink ENIs, security groups and private DNS; check service/region support and endpoint policy.

### VPC subnet and security group

**Signal:** Lambda private resource. Configure ENI access and routes; internet access requires appropriate egress, not simply public subnet attachment.

### Security group

**Signal:** Stateful network rule. Allow rules only; return traffic automatically allowed; scope database ingress to application security group.

### Network ACL

**Signal:** Stateless subnet filter. Allow and deny, rule order matters; configure return ephemeral ports explicitly.

### Route 53 alias

**Signal:** DNS name for AWS target. Alias supports eligible AWS resources including zone apex; CNAME cannot be used at apex.

### Failover DNS routing

**Signal:** Route by health. Health checks and record policy guide DNS answers; TTL and caching mean not instantaneous.

### Weighted routing

**Signal:** Gradual DNS traffic split. Distributes DNS responses according to weights; not precise per-request split due to caching.

### Private hosted zone

**Signal:** Private name resolution. Associate VPCs; verify DNS settings and resolver configuration.

### Network path debugging

**Signal:** Connection timeout. Check DNS, routes, endpoint security group, NACL, target port and application listener; timeout is not uniquely security group.

### Bedrock interface endpoint

**Signal:** Private AI model traffic. Restrict endpoint and identity policies; private network access does not replace input/output privacy controls.

## 3. Developer deep dive

> Task mapping: 1.2, 2.1, 2.3, 4.1.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws ec2 describe-vpc-endpoints
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.2, 2.1, 2.3, 4.1.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Private subnet internet egress | NAT gateway | Route outbound IPv4 through NAT in public subnet with internet gateway; no unsolicited inbound path. |
| Private S3 or DynamoDB access | Gateway endpoint | Route table target for supported service; endpoint policy constrains access but does not replace IAM. |
| Private API service connection | Interface endpoint | PrivateLink ENIs, security groups and private DNS; check service/region support and endpoint policy. |
| Lambda private resource | VPC subnet and security group | Configure ENI access and routes; internet access requires appropriate egress, not simply public subnet attachment. |
| Stateful network rule | Security group | Allow rules only; return traffic automatically allowed; scope database ingress to application security group. |
| Stateless subnet filter | Network ACL | Allow and deny, rule order matters; configure return ephemeral ports explicitly. |
| DNS name for AWS target | Route 53 alias | Alias supports eligible AWS resources including zone apex; CNAME cannot be used at apex. |
| Route by health | Failover DNS routing | Health checks and record policy guide DNS answers; TTL and caching mean not instantaneous. |
| Gradual DNS traffic split | Weighted routing | Distributes DNS responses according to weights; not precise per-request split due to caching. |
| Private name resolution | Private hosted zone | Associate VPCs; verify DNS settings and resolver configuration. |
| Connection timeout | Network path debugging | Check DNS, routes, endpoint security group, NACL, target port and application listener; timeout is not uniquely security group. |
| Private AI model traffic | Bedrock interface endpoint | Restrict endpoint and identity policies; private network access does not replace input/output privacy controls. |

## 5. Flow diagram

> Task mapping: 1.2, 2.1, 2.3, 4.1.

```mermaid
flowchart LR
    A["Private application"] --> B["VPC endpoint"] --> C["AWS service"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.2, 2.1, 2.3, 4.1.

- **Private subnet internet egress** → usually **NAT gateway**. Route outbound IPv4 through NAT in public subnet with internet gateway; no unsolicited inbound path.
- **Private S3 or DynamoDB access** → usually **Gateway endpoint**. Route table target for supported service; endpoint policy constrains access but does not replace IAM.
- **Private API service connection** → usually **Interface endpoint**. PrivateLink ENIs, security groups and private DNS; check service/region support and endpoint policy.
- **Lambda private resource** → usually **VPC subnet and security group**. Configure ENI access and routes; internet access requires appropriate egress, not simply public subnet attachment.
- **Stateful network rule** → usually **Security group**. Allow rules only; return traffic automatically allowed; scope database ingress to application security group.
- **Stateless subnet filter** → usually **Network ACL**. Allow and deny, rule order matters; configure return ephemeral ports explicitly.
- **DNS name for AWS target** → usually **Route 53 alias**. Alias supports eligible AWS resources including zone apex; CNAME cannot be used at apex.
- **Route by health** → usually **Failover DNS routing**. Health checks and record policy guide DNS answers; TTL and caching mean not instantaneous.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.2, 2.1, 2.3, 4.1.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Private subnet internet egress

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **private subnet internet egress**. Which mechanism best addresses it?

- A. Weighted routing
- B. NAT gateway
- C. Private hosted zone
- D. Bedrock interface endpoint

<details>
<summary>Answer and rationale</summary>

**B. NAT gateway.** Route outbound IPv4 through NAT in public subnet with internet gateway; no unsolicited inbound path.

- **A** is not the best match here: it addresses gradual DNS traffic split rather than the stated requirement.
- **C** is not the best match here: it addresses private name resolution rather than the stated requirement.
- **D** is not the best match here: it addresses private AI model traffic rather than the stated requirement.

</details>

### Q2. Private S3 or DynamoDB access

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **private S3 or DynamoDB access**. Which mechanism best addresses it?

- A. Private hosted zone
- B. Weighted routing
- C. Gateway endpoint
- D. VPC subnet and security group

<details>
<summary>Answer and rationale</summary>

**C. Gateway endpoint.** Route table target for supported service; endpoint policy constrains access but does not replace IAM.

- **A** is not the best match here: it addresses private name resolution rather than the stated requirement.
- **B** is not the best match here: it addresses gradual DNS traffic split rather than the stated requirement.
- **D** is not the best match here: it addresses lambda private resource rather than the stated requirement.

</details>

### Q3. Private API service connection

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **private API service connection**. Which mechanism best addresses it?

- A. Gateway endpoint
- B. Network ACL
- C. VPC subnet and security group
- D. Interface endpoint

<details>
<summary>Answer and rationale</summary>

**D. Interface endpoint.** PrivateLink ENIs, security groups and private DNS; check service/region support and endpoint policy.

- **A** is not the best match here: it addresses private S3 or DynamoDB access rather than the stated requirement.
- **B** is not the best match here: it addresses stateless subnet filter rather than the stated requirement.
- **C** is not the best match here: it addresses lambda private resource rather than the stated requirement.

</details>

### Q4. Lambda private resource

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **lambda private resource**. Which mechanism best addresses it?

- A. Weighted routing
- B. Interface endpoint
- C. Network path debugging
- D. VPC subnet and security group

<details>
<summary>Answer and rationale</summary>

**D. VPC subnet and security group.** Configure ENI access and routes; internet access requires appropriate egress, not simply public subnet attachment.

- **A** is not the best match here: it addresses gradual DNS traffic split rather than the stated requirement.
- **B** is not the best match here: it addresses private API service connection rather than the stated requirement.
- **C** is not the best match here: it addresses connection timeout rather than the stated requirement.

</details>

### Q5. Stateful network rule

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **stateful network rule**. Which mechanism best addresses it?

- A. VPC subnet and security group
- B. Security group
- C. Bedrock interface endpoint
- D. NAT gateway

<details>
<summary>Answer and rationale</summary>

**B. Security group.** Allow rules only; return traffic automatically allowed; scope database ingress to application security group.

- **A** is not the best match here: it addresses lambda private resource rather than the stated requirement.
- **C** is not the best match here: it addresses private AI model traffic rather than the stated requirement.
- **D** is not the best match here: it addresses private subnet internet egress rather than the stated requirement.

</details>

### Q6. Stateless subnet filter

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **stateless subnet filter**. Which mechanism best addresses it?

- A. Bedrock interface endpoint
- B. Network ACL
- C. Route 53 alias
- D. Weighted routing

<details>
<summary>Answer and rationale</summary>

**B. Network ACL.** Allow and deny, rule order matters; configure return ephemeral ports explicitly.

- **A** is not the best match here: it addresses private AI model traffic rather than the stated requirement.
- **C** is not the best match here: it addresses dNS name for AWS target rather than the stated requirement.
- **D** is not the best match here: it addresses gradual DNS traffic split rather than the stated requirement.

</details>

### Q7. DNS name for AWS target

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **dNS name for AWS target**. Which mechanism best addresses it?

- A. Bedrock interface endpoint
- B. Weighted routing
- C. Security group
- D. Route 53 alias

<details>
<summary>Answer and rationale</summary>

**D. Route 53 alias.** Alias supports eligible AWS resources including zone apex; CNAME cannot be used at apex.

- **A** is not the best match here: it addresses private AI model traffic rather than the stated requirement.
- **B** is not the best match here: it addresses gradual DNS traffic split rather than the stated requirement.
- **C** is not the best match here: it addresses stateful network rule rather than the stated requirement.

</details>

### Q8. Route by health

A development team is implementing VPC, PrivateLink and Route 53. The specific requirement is **route by health**. Which mechanism best addresses it?

- A. Route 53 alias
- B. Weighted routing
- C. Security group
- D. Failover DNS routing

<details>
<summary>Answer and rationale</summary>

**D. Failover DNS routing.** Health checks and record policy guide DNS answers; TTL and caching mean not instantaneous.

- **A** is not the best match here: it addresses dNS name for AWS target rather than the stated requirement.
- **B** is not the best match here: it addresses gradual DNS traffic split rather than the stated requirement.
- **C** is not the best match here: it addresses stateful network rule rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.2, 2.1, 2.3, 4.1.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **NAT gateway** and verify the expected behavior.
- [ ] Contrast it with **Gateway endpoint** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.2, 2.1, 2.3, 4.1.

| Signal | Answer |
|---|---|
| Private subnet internet egress | NAT gateway |
| Private S3 or DynamoDB access | Gateway endpoint |
| Private API service connection | Interface endpoint |
| Lambda private resource | VPC subnet and security group |
| Stateful network rule | Security group |
| Stateless subnet filter | Network ACL |
| DNS name for AWS target | Route 53 alias |
| Route by health | Failover DNS routing |
| Gradual DNS traffic split | Weighted routing |
| Private name resolution | Private hosted zone |
| Connection timeout | Network path debugging |
| Private AI model traffic | Bedrock interface endpoint |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.2, 2.1, 2.3, 4.1.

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

> Task mapping: 1.2, 2.1, 2.3, 4.1.

- [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.2** — Lambda development ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.3** — AI security ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
