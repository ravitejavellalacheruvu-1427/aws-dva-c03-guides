# Section 05: Amazon API Gateway

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 1 (30%); Domain 2 (26%); Domain 3 (22%); Domain 4 (22%).  
> **Tasks:** 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.  
> **Legacy reading:** personal course slides, pages 657–700.

## 🆕 What changed in DVA-C03

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

Stages and custom domains moved to 3.1; test events and mocked dependencies under 3.2. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

A receptionist checks the request before forwarding it to the appropriate department. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

### HTTP API

**Signal:** Simple low-overhead HTTP endpoint. Choose HTTP API for supported simpler integrations; REST API has broader features such as API keys and usage plans.

### Lambda proxy integration

**Signal:** Full Lambda control of HTTP response. Handler returns expected statusCode, headers and string body for REST proxy; malformed format commonly causes 502.

### Mapping template

**Signal:** Transform legacy request. REST non-proxy integration uses VTL mapping and integration responses; validate request before backend when supported.

### JWT or Cognito authorizer

**Signal:** Public client JWT. HTTP API JWT authorizer validates issuer/audience; REST API Cognito authorizer or Lambda authorizer as appropriate.

### IAM authorization

**Signal:** AWS credential-based caller. Sign with SigV4 and allow execute-api:Invoke on appropriate stage/method/resource.

### Lambda authorizer

**Signal:** Custom authentication logic. Return authorization response in correct format; consider cached policies and identity sources.

### Throttling and usage plans

**Signal:** Rate limit clients. REST usage plan API keys meter clients, not authentication; quotas are best effort.

### Mock integration

**Signal:** Mock external dependency. REST API can respond without backend; useful for contract tests.

### Stages

**Signal:** Separate dev and prod. Deploy REST API changes to intended stage; stage variables can select integration configuration.

### CORS configuration

**Signal:** Browser preflight failure. Configure OPTIONS and response headers, including error responses; distinguish CORS from authorization.

### WebSocket API

**Signal:** Persistent bidirectional connection. Routes include connect, disconnect and message routing; backend can post via management API.

### Stage cache

**Signal:** Repeated REST reads. Cache selected responses with correct cache keys and TTL; never mix users' private responses.

## 3. Developer deep dive

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws apigateway get-rest-apis
```

```python
def handler(event, context):
    import json
    return {'statusCode':200,'headers':{'Content-Type':'application/json'},
            'body':json.dumps({'ok':True})}
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |

### Errors, retries and idempotency

429: throttle/backoff; 502: inspect integration response and Lambda logs; 403: check authorization or route/stage. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Use authorizer or IAM; Lambda resource policy grants API Gateway invocation; API key is not auth.

### Monitoring and troubleshooting

Count, 4XXError, 5XXError, Latency, IntegrationLatency for REST; access logs with request IDs.

### Deployment and configuration

SAM AWS::Serverless::Api; stage-specific configuration and deploy changes.

## 4. Comparison table

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Simple low-overhead HTTP endpoint | HTTP API | Choose HTTP API for supported simpler integrations; REST API has broader features such as API keys and usage plans. |
| Full Lambda control of HTTP response | Lambda proxy integration | Handler returns expected statusCode, headers and string body for REST proxy; malformed format commonly causes 502. |
| Transform legacy request | Mapping template | REST non-proxy integration uses VTL mapping and integration responses; validate request before backend when supported. |
| Public client JWT | JWT or Cognito authorizer | HTTP API JWT authorizer validates issuer/audience; REST API Cognito authorizer or Lambda authorizer as appropriate. |
| AWS credential-based caller | IAM authorization | Sign with SigV4 and allow execute-api:Invoke on appropriate stage/method/resource. |
| Custom authentication logic | Lambda authorizer | Return authorization response in correct format; consider cached policies and identity sources. |
| Rate limit clients | Throttling and usage plans | REST usage plan API keys meter clients, not authentication; quotas are best effort. |
| Mock external dependency | Mock integration | REST API can respond without backend; useful for contract tests. |
| Separate dev and prod | Stages | Deploy REST API changes to intended stage; stage variables can select integration configuration. |
| Browser preflight failure | CORS configuration | Configure OPTIONS and response headers, including error responses; distinguish CORS from authorization. |
| Persistent bidirectional connection | WebSocket API | Routes include connect, disconnect and message routing; backend can post via management API. |
| Repeated REST reads | Stage cache | Cache selected responses with correct cache keys and TTL; never mix users' private responses. |

## 5. Flow diagram

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

```mermaid
flowchart LR
    A["Client"] --> B["API Gateway"] --> C["Lambda integration"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

- **Simple low-overhead HTTP endpoint** → usually **HTTP API**. Choose HTTP API for supported simpler integrations; REST API has broader features such as API keys and usage plans.
- **Full Lambda control of HTTP response** → usually **Lambda proxy integration**. Handler returns expected statusCode, headers and string body for REST proxy; malformed format commonly causes 502.
- **Transform legacy request** → usually **Mapping template**. REST non-proxy integration uses VTL mapping and integration responses; validate request before backend when supported.
- **Public client JWT** → usually **JWT or Cognito authorizer**. HTTP API JWT authorizer validates issuer/audience; REST API Cognito authorizer or Lambda authorizer as appropriate.
- **AWS credential-based caller** → usually **IAM authorization**. Sign with SigV4 and allow execute-api:Invoke on appropriate stage/method/resource.
- **Custom authentication logic** → usually **Lambda authorizer**. Return authorization response in correct format; consider cached policies and identity sources.
- **Rate limit clients** → usually **Throttling and usage plans**. REST usage plan API keys meter clients, not authentication; quotas are best effort.
- **Mock external dependency** → usually **Mock integration**. REST API can respond without backend; useful for contract tests.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Simple low-overhead HTTP endpoint

A development team is implementing Amazon API Gateway. The specific requirement is **simple low-overhead HTTP endpoint**. Which mechanism best addresses it?

- A. Lambda authorizer
- B. Throttling and usage plans
- C. WebSocket API
- D. HTTP API

<details>
<summary>Answer and rationale</summary>

**D. HTTP API.** Choose HTTP API for supported simpler integrations; REST API has broader features such as API keys and usage plans.

- **A** is not the best match here: it addresses custom authentication logic rather than the stated requirement.
- **B** is not the best match here: it addresses rate limit clients rather than the stated requirement.
- **C** is not the best match here: it addresses persistent bidirectional connection rather than the stated requirement.

</details>

### Q2. Full Lambda control of HTTP response

A development team is implementing Amazon API Gateway. The specific requirement is **full Lambda control of HTTP response**. Which mechanism best addresses it?

- A. JWT or Cognito authorizer
- B. HTTP API
- C. Stage cache
- D. Lambda proxy integration

<details>
<summary>Answer and rationale</summary>

**D. Lambda proxy integration.** Handler returns expected statusCode, headers and string body for REST proxy; malformed format commonly causes 502.

- **A** is not the best match here: it addresses public client JWT rather than the stated requirement.
- **B** is not the best match here: it addresses simple low-overhead HTTP endpoint rather than the stated requirement.
- **C** is not the best match here: it addresses repeated REST reads rather than the stated requirement.

</details>

### Q3. Transform legacy request

A development team is implementing Amazon API Gateway. The specific requirement is **transform legacy request**. Which mechanism best addresses it?

- A. IAM authorization
- B. CORS configuration
- C. Mock integration
- D. Mapping template

<details>
<summary>Answer and rationale</summary>

**D. Mapping template.** REST non-proxy integration uses VTL mapping and integration responses; validate request before backend when supported.

- **A** is not the best match here: it addresses aWS credential-based caller rather than the stated requirement.
- **B** is not the best match here: it addresses browser preflight failure rather than the stated requirement.
- **C** is not the best match here: it addresses mock external dependency rather than the stated requirement.

</details>

### Q4. Public client JWT

A development team is implementing Amazon API Gateway. The specific requirement is **public client JWT**. Which mechanism best addresses it?

- A. Mock integration
- B. HTTP API
- C. JWT or Cognito authorizer
- D. IAM authorization

<details>
<summary>Answer and rationale</summary>

**C. JWT or Cognito authorizer.** HTTP API JWT authorizer validates issuer/audience; REST API Cognito authorizer or Lambda authorizer as appropriate.

- **A** is not the best match here: it addresses mock external dependency rather than the stated requirement.
- **B** is not the best match here: it addresses simple low-overhead HTTP endpoint rather than the stated requirement.
- **D** is not the best match here: it addresses aWS credential-based caller rather than the stated requirement.

</details>

### Q5. AWS credential-based caller

A development team is implementing Amazon API Gateway. The specific requirement is **aWS credential-based caller**. Which mechanism best addresses it?

- A. Mapping template
- B. Lambda proxy integration
- C. IAM authorization
- D. Stage cache

<details>
<summary>Answer and rationale</summary>

**C. IAM authorization.** Sign with SigV4 and allow execute-api:Invoke on appropriate stage/method/resource.

- **A** is not the best match here: it addresses transform legacy request rather than the stated requirement.
- **B** is not the best match here: it addresses full Lambda control of HTTP response rather than the stated requirement.
- **D** is not the best match here: it addresses repeated REST reads rather than the stated requirement.

</details>

### Q6. Custom authentication logic

A development team is implementing Amazon API Gateway. The specific requirement is **custom authentication logic**. Which mechanism best addresses it?

- A. JWT or Cognito authorizer
- B. Stage cache
- C. Lambda authorizer
- D. HTTP API

<details>
<summary>Answer and rationale</summary>

**C. Lambda authorizer.** Return authorization response in correct format; consider cached policies and identity sources.

- **A** is not the best match here: it addresses public client JWT rather than the stated requirement.
- **B** is not the best match here: it addresses repeated REST reads rather than the stated requirement.
- **D** is not the best match here: it addresses simple low-overhead HTTP endpoint rather than the stated requirement.

</details>

### Q7. Rate limit clients

A development team is implementing Amazon API Gateway. The specific requirement is **rate limit clients**. Which mechanism best addresses it?

- A. JWT or Cognito authorizer
- B. Lambda authorizer
- C. Throttling and usage plans
- D. IAM authorization

<details>
<summary>Answer and rationale</summary>

**C. Throttling and usage plans.** REST usage plan API keys meter clients, not authentication; quotas are best effort.

- **A** is not the best match here: it addresses public client JWT rather than the stated requirement.
- **B** is not the best match here: it addresses custom authentication logic rather than the stated requirement.
- **D** is not the best match here: it addresses aWS credential-based caller rather than the stated requirement.

</details>

### Q8. Mock external dependency

A development team is implementing Amazon API Gateway. The specific requirement is **mock external dependency**. Which mechanism best addresses it?

- A. HTTP API
- B. Mock integration
- C. Throttling and usage plans
- D. IAM authorization

<details>
<summary>Answer and rationale</summary>

**B. Mock integration.** REST API can respond without backend; useful for contract tests.

- **A** is not the best match here: it addresses simple low-overhead HTTP endpoint rather than the stated requirement.
- **C** is not the best match here: it addresses rate limit clients rather than the stated requirement.
- **D** is not the best match here: it addresses aWS credential-based caller rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **HTTP API** and verify the expected behavior.
- [ ] Contrast it with **Lambda proxy integration** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

| Signal | Answer |
|---|---|
| Simple low-overhead HTTP endpoint | HTTP API |
| Full Lambda control of HTTP response | Lambda proxy integration |
| Transform legacy request | Mapping template |
| Public client JWT | JWT or Cognito authorizer |
| AWS credential-based caller | IAM authorization |
| Custom authentication logic | Lambda authorizer |
| Rate limit clients | Throttling and usage plans |
| Mock external dependency | Mock integration |
| Separate dev and prod | Stages |
| Browser preflight failure | CORS configuration |
| Persistent bidirectional connection | WebSocket API |
| Repeated REST reads | Stage cache |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

- [IAM, STS and AWS SDK](01-IAM-STS-and-AWS-SDK.md)
- [AWS Lambda](02-AWS-Lambda.md)
- [Amazon DynamoDB](03-Amazon-DynamoDB.md)
- [Amazon S3 and Glacier](04-Amazon-S3-and-Glacier.md)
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
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 1.1, 2.1, 3.1, 3.2, 4.1, 4.3.

- [API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **1.1** — Application code and integration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain1.html)).
- **2.1** — Authentication and authorization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **3.1** — Deployment artifacts and configuration ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **3.2** — Application testing and automation ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain3.html)).
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
