# Section 09: RDS, Aurora and ElastiCache

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** Medium (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 1.3, 2.1, 2.2, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages 138–164.

## 🆕 What changed in DVA-C03

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

Caching and concurrency optimization consolidated in 4.3. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

A database is a ledger; a cache keeps frequently requested copies near the counter. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

### RDS or Aurora

**Signal:** Relational transactions. Use SQL drivers, connection pooling, parameterized queries and transactions; SDK manages resources rather than ordinary SQL queries.

### Read replica or Aurora reader endpoint

**Signal:** Read scaling. Replicas can lag; use writer for read-after-write requirements; ordinary Multi-AZ standby is not a read replica.

### Multi-AZ

**Signal:** Failover resilience. Use stable endpoint and reconnect with backoff; do not hardcode IPs; Multi-AZ DB cluster differs from instance standby.

### RDS Proxy

**Signal:** Lambda connection storm. Pool and reuse backend connections; transaction or session pinning can reduce multiplexing.

### IAM DB authentication

**Signal:** Temporary database authentication. Generate token and use TLS on supported engines; user must be configured for IAM auth and policy grants rds-db:connect.

### RDS Data API

**Signal:** Aurora HTTP SQL. Supported clusters use HTTPS API and Secrets Manager; check engine/version/region compatibility.

### Lazy loading

**Signal:** Cache miss. Read cache, fetch database on miss and populate cache; stale values require TTL/invalidation.

### Write-through

**Signal:** Fresh cache after write. Update cache along with database write; handle consistency failures; often combine with lazy loading.

### TTL jitter and locking

**Signal:** Cache stampede. Avoid many concurrent misses for same key; use request coalescing and randomized expiration.

### Redis OSS or Valkey

**Signal:** Sorted sets and atomic operations. Use appropriate data structures and expiry; Memcached is a simpler key-value cache.

### Secrets Manager

**Signal:** Secret rotation. Refresh cached credentials on rotation or auth failure; use TLS and restrict secret access.

### Connection and query diagnostics

**Signal:** Slow database. Inspect connections, CPU, latency, locks, query plans and pool saturation; avoid increasing pool indiscriminately.

## 3. Developer deep dive

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws rds describe-db-instances
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) |

### Errors, retries and idempotency

Inspect the service error code and request ID. Correct access, invalid input and missing resources before retrying; use bounded retries for transient failures. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use the workload role, narrowly scoped actions/resources and any relevant resource or KMS policies. Avoid static credentials and secret-bearing logs.

### Monitoring and troubleshooting

Start with service metrics and application logs; correlate request IDs, timestamps and deployment revisions. Trace supported downstream calls.

### Deployment and configuration

Store configuration separately from code; version the artifact and infrastructure, test in isolation, and review changes before rollout.

## 4. Comparison table

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Relational transactions | RDS or Aurora | Use SQL drivers, connection pooling, parameterized queries and transactions; SDK manages resources rather than ordinary SQL queries. |
| Read scaling | Read replica or Aurora reader endpoint | Replicas can lag; use writer for read-after-write requirements; ordinary Multi-AZ standby is not a read replica. |
| Failover resilience | Multi-AZ | Use stable endpoint and reconnect with backoff; do not hardcode IPs; Multi-AZ DB cluster differs from instance standby. |
| Lambda connection storm | RDS Proxy | Pool and reuse backend connections; transaction or session pinning can reduce multiplexing. |
| Temporary database authentication | IAM DB authentication | Generate token and use TLS on supported engines; user must be configured for IAM auth and policy grants rds-db:connect. |
| Aurora HTTP SQL | RDS Data API | Supported clusters use HTTPS API and Secrets Manager; check engine/version/region compatibility. |
| Cache miss | Lazy loading | Read cache, fetch database on miss and populate cache; stale values require TTL/invalidation. |
| Fresh cache after write | Write-through | Update cache along with database write; handle consistency failures; often combine with lazy loading. |
| Cache stampede | TTL jitter and locking | Avoid many concurrent misses for same key; use request coalescing and randomized expiration. |
| Sorted sets and atomic operations | Redis OSS or Valkey | Use appropriate data structures and expiry; Memcached is a simpler key-value cache. |
| Secret rotation | Secrets Manager | Refresh cached credentials on rotation or auth failure; use TLS and restrict secret access. |
| Slow database | Connection and query diagnostics | Inspect connections, CPU, latency, locks, query plans and pool saturation; avoid increasing pool indiscriminately. |

## 5. Flow diagram

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

```mermaid
flowchart LR
    A["Application"] --> B["Cache or RDS Proxy"] --> C["Database"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

- **Relational transactions** → usually **RDS or Aurora**. Use SQL drivers, connection pooling, parameterized queries and transactions; SDK manages resources rather than ordinary SQL queries.
- **Read scaling** → usually **Read replica or Aurora reader endpoint**. Replicas can lag; use writer for read-after-write requirements; ordinary Multi-AZ standby is not a read replica.
- **Failover resilience** → usually **Multi-AZ**. Use stable endpoint and reconnect with backoff; do not hardcode IPs; Multi-AZ DB cluster differs from instance standby.
- **Lambda connection storm** → usually **RDS Proxy**. Pool and reuse backend connections; transaction or session pinning can reduce multiplexing.
- **Temporary database authentication** → usually **IAM DB authentication**. Generate token and use TLS on supported engines; user must be configured for IAM auth and policy grants rds-db:connect.
- **Aurora HTTP SQL** → usually **RDS Data API**. Supported clusters use HTTPS API and Secrets Manager; check engine/version/region compatibility.
- **Cache miss** → usually **Lazy loading**. Read cache, fetch database on miss and populate cache; stale values require TTL/invalidation.
- **Fresh cache after write** → usually **Write-through**. Update cache along with database write; handle consistency failures; often combine with lazy loading.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Relational transactions

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **relational transactions**. Which mechanism best addresses it?

- A. TTL jitter and locking
- B. Lazy loading
- C. RDS or Aurora
- D. Secrets Manager

<details>
<summary>Answer and rationale</summary>

**C. RDS or Aurora.** Use SQL drivers, connection pooling, parameterized queries and transactions; SDK manages resources rather than ordinary SQL queries.

- **A** is not the best match here: it addresses cache stampede rather than the stated requirement.
- **B** is not the best match here: it addresses cache miss rather than the stated requirement.
- **D** is not the best match here: it addresses secret rotation rather than the stated requirement.

</details>

### Q2. Read scaling

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **read scaling**. Which mechanism best addresses it?

- A. Connection and query diagnostics
- B. Read replica or Aurora reader endpoint
- C. RDS or Aurora
- D. Lazy loading

<details>
<summary>Answer and rationale</summary>

**B. Read replica or Aurora reader endpoint.** Replicas can lag; use writer for read-after-write requirements; ordinary Multi-AZ standby is not a read replica.

- **A** is not the best match here: it addresses slow database rather than the stated requirement.
- **C** is not the best match here: it addresses relational transactions rather than the stated requirement.
- **D** is not the best match here: it addresses cache miss rather than the stated requirement.

</details>

### Q3. Failover resilience

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **failover resilience**. Which mechanism best addresses it?

- A. Redis OSS or Valkey
- B. Lazy loading
- C. Multi-AZ
- D. RDS or Aurora

<details>
<summary>Answer and rationale</summary>

**C. Multi-AZ.** Use stable endpoint and reconnect with backoff; do not hardcode IPs; Multi-AZ DB cluster differs from instance standby.

- **A** is not the best match here: it addresses sorted sets and atomic operations rather than the stated requirement.
- **B** is not the best match here: it addresses cache miss rather than the stated requirement.
- **D** is not the best match here: it addresses relational transactions rather than the stated requirement.

</details>

### Q4. Lambda connection storm

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **lambda connection storm**. Which mechanism best addresses it?

- A. Secrets Manager
- B. Multi-AZ
- C. RDS Proxy
- D. Write-through

<details>
<summary>Answer and rationale</summary>

**C. RDS Proxy.** Pool and reuse backend connections; transaction or session pinning can reduce multiplexing.

- **A** is not the best match here: it addresses secret rotation rather than the stated requirement.
- **B** is not the best match here: it addresses failover resilience rather than the stated requirement.
- **D** is not the best match here: it addresses fresh cache after write rather than the stated requirement.

</details>

### Q5. Temporary database authentication

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **temporary database authentication**. Which mechanism best addresses it?

- A. Multi-AZ
- B. IAM DB authentication
- C. Redis OSS or Valkey
- D. Read replica or Aurora reader endpoint

<details>
<summary>Answer and rationale</summary>

**B. IAM DB authentication.** Generate token and use TLS on supported engines; user must be configured for IAM auth and policy grants rds-db:connect.

- **A** is not the best match here: it addresses failover resilience rather than the stated requirement.
- **C** is not the best match here: it addresses sorted sets and atomic operations rather than the stated requirement.
- **D** is not the best match here: it addresses read scaling rather than the stated requirement.

</details>

### Q6. Aurora HTTP SQL

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **aurora HTTP SQL**. Which mechanism best addresses it?

- A. RDS Proxy
- B. IAM DB authentication
- C. RDS Data API
- D. Secrets Manager

<details>
<summary>Answer and rationale</summary>

**C. RDS Data API.** Supported clusters use HTTPS API and Secrets Manager; check engine/version/region compatibility.

- **A** is not the best match here: it addresses lambda connection storm rather than the stated requirement.
- **B** is not the best match here: it addresses temporary database authentication rather than the stated requirement.
- **D** is not the best match here: it addresses secret rotation rather than the stated requirement.

</details>

### Q7. Cache miss

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **cache miss**. Which mechanism best addresses it?

- A. RDS Proxy
- B. IAM DB authentication
- C. Lazy loading
- D. Write-through

<details>
<summary>Answer and rationale</summary>

**C. Lazy loading.** Read cache, fetch database on miss and populate cache; stale values require TTL/invalidation.

- **A** is not the best match here: it addresses lambda connection storm rather than the stated requirement.
- **B** is not the best match here: it addresses temporary database authentication rather than the stated requirement.
- **D** is not the best match here: it addresses fresh cache after write rather than the stated requirement.

</details>

### Q8. Fresh cache after write

A development team is implementing RDS, Aurora and ElastiCache. The specific requirement is **fresh cache after write**. Which mechanism best addresses it?

- A. Lazy loading
- B. Write-through
- C. RDS or Aurora
- D. Connection and query diagnostics

<details>
<summary>Answer and rationale</summary>

**B. Write-through.** Update cache along with database write; handle consistency failures; often combine with lazy loading.

- **A** is not the best match here: it addresses cache miss rather than the stated requirement.
- **C** is not the best match here: it addresses relational transactions rather than the stated requirement.
- **D** is not the best match here: it addresses slow database rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **RDS or Aurora** and verify the expected behavior.
- [ ] Contrast it with **Read replica or Aurora reader endpoint** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Relational transactions | RDS or Aurora |
| Read scaling | Read replica or Aurora reader endpoint |
| Failover resilience | Multi-AZ |
| Lambda connection storm | RDS Proxy |
| Temporary database authentication | IAM DB authentication |
| Aurora HTTP SQL | RDS Data API |
| Cache miss | Lazy loading |
| Fresh cache after write | Write-through |
| Cache stampede | TTL jitter and locking |
| Sorted sets and atomic operations | Redis OSS or Valkey |
| Secret rotation | Secrets Manager |
| Slow database | Connection and query diagnostics |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
- [Amazon API Gateway](05-Amazon-API-Gateway.md)
- [Amazon SQS and SNS](06-Amazon-SQS-and-SNS.md)
- [Kinesis Data Streams and Data Firehose](07-Kinesis-Data-Streams-and-Data-Firehose.md)
- [EventBridge and Step Functions](08-EventBridge-and-Step-Functions.md)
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

> Task mapping: 1.3, 2.1, 2.2, 4.1, 4.3.

- [RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.3** — Application data stores ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.2** — Encryption and sensitive data ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
