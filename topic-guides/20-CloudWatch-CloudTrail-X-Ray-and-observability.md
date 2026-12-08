# Section 20: CloudWatch, CloudTrail, X-Ray and observability

[← Topic index](README.md) · [Exam map](../EXAM-MAP.md)

> **Exam relevance:** High (editorial priority, not AWS service-level weight).  
> **Domains:** Domain 2 (26%); Domain 4 (22%).  
> **Tasks:** 4.1, 4.2, 4.3, 2.2, 2.3.  
> **Legacy reading:** personal course slides, pages 470–527.

## 🆕 What changed in DVA-C03

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

Observability skills consolidated; AI error analysis and optimization added; sensitive AI logs explicitly in 2.3. See the [official comparison](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-comparison.html).

## 1. The idea

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

Metrics are dashboard gauges, logs are incident notes, traces follow one order across departments. In exam questions, identify the operation, the caller identity, the expected failure behavior and the observable result before picking a feature.

## 2. Core concepts

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

### CloudTrail

**Signal:** Who changed a resource?. Records API activity; event history focuses management events; enable relevant data events/trails for additional auditing.

### CloudWatch Logs Insights

**Signal:** Find errors in logs. Query structured logs by time, request ID and error; avoid exposing secret values.

### CloudWatch alarm

**Signal:** Alert on error rate. Choose metric, statistic, period, evaluation datapoints and missing-data behavior; notify SNS or supported action.

### PutMetricData or EMF

**Signal:** Custom application metrics. Use meaningful dimensions and units; avoid uncontrolled cardinality and cost.

### Metric filter

**Signal:** Convert log pattern to metric. Create metric from matching ingested log events; use alarm for threshold.

### X-Ray traces

**Signal:** Distributed request latency. Segments/subsegments identify downstream latency and errors; annotations indexed, metadata supplementary; use supported instrumentation.

### OpenTelemetry

**Signal:** Modern instrumentation. Instrument traces and metrics using supported AWS/OpenTelemetry tools; verify X-Ray SDK lifecycle and migration guidance.

### Health checks and canaries

**Signal:** Detect application availability. Synthetic requests test endpoint behavior; readiness and liveness differ; alarm on relevant failures.

### Service events and build logs

**Signal:** Troubleshoot deployment. Correlate commit/revision, first failure, configuration and health; roll back if necessary.

### Structured request IDs

**Signal:** Log correlation. Propagate correlation IDs across API, queue and worker; include safe metadata rather than raw sensitive payload.

### Evidence-based suggestions

**Signal:** AI-assisted root cause. Use sanitized metrics/logs to generate hypotheses; corroborate with traces and change history before remediation.

### Percentiles and saturation

**Signal:** Optimization bottleneck. Compare p95/p99 latency, errors, queue age, concurrency, CPU, memory and dependencies; averages can hide spikes.

## 3. Developer deep dive

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

### API / CLI

Run in a sandbox with AWS CLI v2 configured for the intended account and Region. Example resource names must be replaced. This command is a read-only inspection starting point.

```bash
aws logs filter-log-events --log-group-name /aws/lambda/example --filter-pattern ERROR
```

```python
import boto3
r=boto3.client('bedrock-runtime',region_name='us-east-1').converse(
    modelId='REPLACE_WITH_SUPPORTED_MODEL_OR_PROFILE',
    messages=[{'role':'user','content':[{'text':'Summarize this public text.'}]}],
    inferenceConfig={'maxTokens':100})
print(r['output']['message']['content'])
```

### Limits, quotas and defaults

| Item | Value / behavior | Reference |
|---|---|---|
| Account/Region-specific limits | ⚠️ Verify in AWS docs and Service Quotas; do not assume a universal default | [Service guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |

### Errors, retries and idempotency

AccessDeniedException / ValidationException: correct model access or input; ThrottlingException: bounded retry. A retry can repeat a successful side effect if the response was lost. Use stable request identifiers or conditional state updates where supported; cap retries by the request deadline.

### Security

Scope model and tool role access; use guardrails plus external authorization and approval.

### Monitoring and troubleshooting

Track latency, token use and errors; redact sensitive input/output and restrict invocation logs.

### Deployment and configuration

Keep model ID and guardrail version in environment configuration; test safety before rollout.

## 4. Comparison table

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

| Requirement | Mechanism | Decision detail |
|---|---|---|
| Who changed a resource? | CloudTrail | Records API activity; event history focuses management events; enable relevant data events/trails for additional auditing. |
| Find errors in logs | CloudWatch Logs Insights | Query structured logs by time, request ID and error; avoid exposing secret values. |
| Alert on error rate | CloudWatch alarm | Choose metric, statistic, period, evaluation datapoints and missing-data behavior; notify SNS or supported action. |
| Custom application metrics | PutMetricData or EMF | Use meaningful dimensions and units; avoid uncontrolled cardinality and cost. |
| Convert log pattern to metric | Metric filter | Create metric from matching ingested log events; use alarm for threshold. |
| Distributed request latency | X-Ray traces | Segments/subsegments identify downstream latency and errors; annotations indexed, metadata supplementary; use supported instrumentation. |
| Modern instrumentation | OpenTelemetry | Instrument traces and metrics using supported AWS/OpenTelemetry tools; verify X-Ray SDK lifecycle and migration guidance. |
| Detect application availability | Health checks and canaries | Synthetic requests test endpoint behavior; readiness and liveness differ; alarm on relevant failures. |
| Troubleshoot deployment | Service events and build logs | Correlate commit/revision, first failure, configuration and health; roll back if necessary. |
| Log correlation | Structured request IDs | Propagate correlation IDs across API, queue and worker; include safe metadata rather than raw sensitive payload. |
| AI-assisted root cause | Evidence-based suggestions | Use sanitized metrics/logs to generate hypotheses; corroborate with traces and change history before remediation. |
| Optimization bottleneck | Percentiles and saturation | Compare p95/p99 latency, errors, queue age, concurrency, CPU, memory and dependencies; averages can hide spikes. |

## 5. Flow diagram

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

```mermaid
flowchart LR
    A["Application"] --> B["Telemetry"] --> C["Alarm or investigator"]
    B -. telemetry .-> D["Logs / metrics"]
```

Conceptual flow; actual service permissions and failure paths depend on the integration.

## 6. Exam traps and signal keywords

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

- **Who changed a resource?** → usually **CloudTrail**. Records API activity; event history focuses management events; enable relevant data events/trails for additional auditing.
- **Find errors in logs** → usually **CloudWatch Logs Insights**. Query structured logs by time, request ID and error; avoid exposing secret values.
- **Alert on error rate** → usually **CloudWatch alarm**. Choose metric, statistic, period, evaluation datapoints and missing-data behavior; notify SNS or supported action.
- **Custom application metrics** → usually **PutMetricData or EMF**. Use meaningful dimensions and units; avoid uncontrolled cardinality and cost.
- **Convert log pattern to metric** → usually **Metric filter**. Create metric from matching ingested log events; use alarm for threshold.
- **Distributed request latency** → usually **X-Ray traces**. Segments/subsegments identify downstream latency and errors; annotations indexed, metadata supplementary; use supported instrumentation.
- **Modern instrumentation** → usually **OpenTelemetry**. Instrument traces and metrics using supported AWS/OpenTelemetry tools; verify X-Ray SDK lifecycle and migration guidance.
- **Detect application availability** → usually **Health checks and canaries**. Synthetic requests test endpoint behavior; readiness and liveness differ; alarm on relevant failures.

## 7. Question patterns — 8 original practice scenarios

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

These are original study questions, not recalled AWS exam questions. Select the best match for the stated requirement.

### Q1. Who changed a resource?

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **who changed a resource?**. Which mechanism best addresses it?

- A. PutMetricData or EMF
- B. X-Ray traces
- C. Percentiles and saturation
- D. CloudTrail

<details>
<summary>Answer and rationale</summary>

**D. CloudTrail.** Records API activity; event history focuses management events; enable relevant data events/trails for additional auditing.

- **A** is not the best match here: it addresses custom application metrics rather than the stated requirement.
- **B** is not the best match here: it addresses distributed request latency rather than the stated requirement.
- **C** is not the best match here: it addresses optimization bottleneck rather than the stated requirement.

</details>

### Q2. Find errors in logs

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **find errors in logs**. Which mechanism best addresses it?

- A. CloudTrail
- B. Health checks and canaries
- C. Evidence-based suggestions
- D. CloudWatch Logs Insights

<details>
<summary>Answer and rationale</summary>

**D. CloudWatch Logs Insights.** Query structured logs by time, request ID and error; avoid exposing secret values.

- **A** is not the best match here: it addresses who changed a resource? rather than the stated requirement.
- **B** is not the best match here: it addresses detect application availability rather than the stated requirement.
- **C** is not the best match here: it addresses aI-assisted root cause rather than the stated requirement.

</details>

### Q3. Alert on error rate

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **alert on error rate**. Which mechanism best addresses it?

- A. OpenTelemetry
- B. Service events and build logs
- C. CloudWatch alarm
- D. Evidence-based suggestions

<details>
<summary>Answer and rationale</summary>

**C. CloudWatch alarm.** Choose metric, statistic, period, evaluation datapoints and missing-data behavior; notify SNS or supported action.

- **A** is not the best match here: it addresses modern instrumentation rather than the stated requirement.
- **B** is not the best match here: it addresses troubleshoot deployment rather than the stated requirement.
- **D** is not the best match here: it addresses aI-assisted root cause rather than the stated requirement.

</details>

### Q4. Custom application metrics

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **custom application metrics**. Which mechanism best addresses it?

- A. Percentiles and saturation
- B. OpenTelemetry
- C. PutMetricData or EMF
- D. Evidence-based suggestions

<details>
<summary>Answer and rationale</summary>

**C. PutMetricData or EMF.** Use meaningful dimensions and units; avoid uncontrolled cardinality and cost.

- **A** is not the best match here: it addresses optimization bottleneck rather than the stated requirement.
- **B** is not the best match here: it addresses modern instrumentation rather than the stated requirement.
- **D** is not the best match here: it addresses aI-assisted root cause rather than the stated requirement.

</details>

### Q5. Convert log pattern to metric

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **convert log pattern to metric**. Which mechanism best addresses it?

- A. PutMetricData or EMF
- B. CloudWatch Logs Insights
- C. Metric filter
- D. Health checks and canaries

<details>
<summary>Answer and rationale</summary>

**C. Metric filter.** Create metric from matching ingested log events; use alarm for threshold.

- **A** is not the best match here: it addresses custom application metrics rather than the stated requirement.
- **B** is not the best match here: it addresses find errors in logs rather than the stated requirement.
- **D** is not the best match here: it addresses detect application availability rather than the stated requirement.

</details>

### Q6. Distributed request latency

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **distributed request latency**. Which mechanism best addresses it?

- A. X-Ray traces
- B. CloudWatch Logs Insights
- C. PutMetricData or EMF
- D. Percentiles and saturation

<details>
<summary>Answer and rationale</summary>

**A. X-Ray traces.** Segments/subsegments identify downstream latency and errors; annotations indexed, metadata supplementary; use supported instrumentation.

- **B** is not the best match here: it addresses find errors in logs rather than the stated requirement.
- **C** is not the best match here: it addresses custom application metrics rather than the stated requirement.
- **D** is not the best match here: it addresses optimization bottleneck rather than the stated requirement.

</details>

### Q7. Modern instrumentation

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **modern instrumentation**. Which mechanism best addresses it?

- A. Percentiles and saturation
- B. Metric filter
- C. CloudWatch alarm
- D. OpenTelemetry

<details>
<summary>Answer and rationale</summary>

**D. OpenTelemetry.** Instrument traces and metrics using supported AWS/OpenTelemetry tools; verify X-Ray SDK lifecycle and migration guidance.

- **A** is not the best match here: it addresses optimization bottleneck rather than the stated requirement.
- **B** is not the best match here: it addresses convert log pattern to metric rather than the stated requirement.
- **C** is not the best match here: it addresses alert on error rate rather than the stated requirement.

</details>

### Q8. Detect application availability

A development team is implementing CloudWatch, CloudTrail, X-Ray and observability. The specific requirement is **detect application availability**. Which mechanism best addresses it?

- A. Percentiles and saturation
- B. PutMetricData or EMF
- C. Evidence-based suggestions
- D. Health checks and canaries

<details>
<summary>Answer and rationale</summary>

**D. Health checks and canaries.** Synthetic requests test endpoint behavior; readiness and liveness differ; alarm on relevant failures.

- **A** is not the best match here: it addresses optimization bottleneck rather than the stated requirement.
- **B** is not the best match here: it addresses custom application metrics rather than the stated requirement.
- **C** is not the best match here: it addresses aI-assisted root cause rather than the stated requirement.

</details>

## 8. Hands-on practice checklist

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

- [ ] Read the linked service guide and set a budget in a disposable account or environment.
- [ ] Run the read-only CLI example against an existing test resource.
- [ ] Implement or configure **CloudTrail** and verify the expected behavior.
- [ ] Contrast it with **CloudWatch Logs Insights** using an isolated test.
- [ ] Simulate missing permission, invalid input and a transient failure without affecting production.
- [ ] Capture sanitized logs and verify cleanup; delete only resources you created.

## 9. Pocket card — rapid revision

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

| Signal | Answer |
|---|---|
| Who changed a resource? | CloudTrail |
| Find errors in logs | CloudWatch Logs Insights |
| Alert on error rate | CloudWatch alarm |
| Custom application metrics | PutMetricData or EMF |
| Convert log pattern to metric | Metric filter |
| Distributed request latency | X-Ray traces |
| Modern instrumentation | OpenTelemetry |
| Detect application availability | Health checks and canaries |
| Troubleshoot deployment | Service events and build logs |
| Log correlation | Structured request IDs |
| AI-assisted root cause | Evidence-based suggestions |
| Optimization bottleneck | Percentiles and saturation |
| Unexpected failure | Inspect actual error code, identity and request ID |
| Retry after ambiguous success | Check idempotency before repeating side effects |
| Uncertain service quota | Verify current AWS documentation |

## 10. Related guides

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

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
- [Amazon Bedrock and AgentCore security](21-Amazon-Bedrock-and-AgentCore-security.md)
- [AI-assisted development, Kiro and Amazon Quick](22-AI-assisted-development-Kiro-and-Amazon-Quick.md)
- [Athena, OpenSearch and supporting analytics](23-Athena-OpenSearch-and-supporting-analytics.md)

## 11. References and coverage check

> Task mapping: 4.1, 4.2, 4.3, 2.2, 2.3.

- [CloudWatch User Guide](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Official C03 scope](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/dva-03-in-scope-services.html)
- **4.1** — Root cause analysis ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.2** — Observability ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **4.3** — Optimization ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain4.html)).
- **2.2** — Encryption and sensitive data ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).
- **2.3** — AI security ([domain guide](https://docs.aws.amazon.com/aws-certification/latest/developer-associate-03/developer-associate-03-domain2.html)).

**Gap:** this is a first-pass topic guide; detailed API parameter matrices, full slide-by-slide reconciliation, and service-specific executable labs have not been exhaustively validated. Task mapping is editorial; a topic does not cover every skill in each mapped task.
