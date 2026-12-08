# Source coverage and verification log

The supplied 908-page DVA-C02 slide deck was indexed by chapter headings. This table maps reading ranges to original notes; it is not a claim every slide detail was transcribed or verified.

| Slide pages | Guide |
|---|---|
| 21–38; 238–247; 805–826 | [IAM, STS and AWS SDK](topic-guides/01-IAM-STS-and-AWS-SDK.md) |
| 528–602 | [AWS Lambda](topic-guides/02-AWS-Lambda.md) |
| 603–656 | [Amazon DynamoDB](topic-guides/03-Amazon-DynamoDB.md) |
| 213–237; 248–281 | [Amazon S3 and Glacier](topic-guides/04-Amazon-S3-and-Glacier.md) |
| 657–700 | [Amazon API Gateway](topic-guides/05-Amazon-API-Gateway.md) |
| 428–469 | [Amazon SQS and SNS](topic-guides/06-Amazon-SQS-and-SNS.md) |
| 428–469 | [Kinesis Data Streams and Data Firehose](topic-guides/07-Kinesis-Data-Streams-and-Data-Firehose.md) |
| 428–469; 782–804 | [EventBridge and Step Functions](topic-guides/08-EventBridge-and-Step-Functions.md) |
| 138–164 | [RDS, Aurora and ElastiCache](topic-guides/09-RDS-Aurora-and-ElastiCache.md) |
| 39–137 | [EC2, EBS, EFS, ELB and Auto Scaling](topic-guides/10-EC2-EBS-EFS-ELB-and-Auto-Scaling.md) |
| 165–212 | [VPC, PrivateLink and Route 53](topic-guides/11-VPC-PrivateLink-and-Route-53.md) |
| 282–312 | [CloudFront, WAF and signed access](topic-guides/12-CloudFront-WAF-and-signed-access.md) |
| 313–354 | [ECR, Docker, ECS, EKS and Fargate](topic-guides/13-ECR-Docker-ECS-EKS-and-Fargate.md) |
| 355–379; 782–804 | [Elastic Beanstalk and Amplify](topic-guides/14-Elastic-Beanstalk-and-Amplify.md) |
| 380–427; 733–757 | [CloudFormation, SAM and CDK](topic-guides/15-CloudFormation-SAM-and-CDK.md) |
| 701–732 | [CI/CD, CodeBuild, CodeDeploy, CodePipeline and CodeArtifact](topic-guides/16-CI-CD-CodeBuild-CodeDeploy-CodePipeline-and-CodeArtifact.md) |
| 238–247; 528–602; 657–757; 827–871 | [Testing, configuration and application resilience](topic-guides/17-Testing-configuration-and-application-resilience.md) |
| 758–781; 805–826 | [Cognito and application identity](topic-guides/18-Cognito-and-application-identity.md) |
| 827–871; 261–281 | [KMS, Secrets Manager, ACM and data protection](topic-guides/19-KMS-Secrets-Manager-ACM-and-data-protection.md) |
| 470–527 | [CloudWatch, CloudTrail, X-Ray and observability](topic-guides/20-CloudWatch-CloudTrail-X-Ray-and-observability.md) |
| C03 extension; no dedicated legacy slide chapter | [Amazon Bedrock and AgentCore security](topic-guides/21-Amazon-Bedrock-and-AgentCore-security.md) |
| C03 extension; no dedicated legacy slide chapter | [AI-assisted development, Kiro and Amazon Quick](topic-guides/22-AI-assisted-development-Kiro-and-Amazon-Quick.md) |
| 872–888 | [Athena, OpenSearch and supporting analytics](topic-guides/23-Athena-OpenSearch-and-supporting-analytics.md) |

## Legacy supplementary material

Pages 11–20: AWS foundations (Region, AZ, edge, shared responsibility). Pages 889–908: general exam prep and course closing. Older slide coverage of services absent from the official non-exhaustive in-scope list (e.g., SES, CodeCommit, older developer tools and specialized security features) is not promoted to core C03 status. Verify against official scope before studying these in depth.

## Verified current discrepancies

- SQS message size is now 1 MiB; older 256 KB material is stale. [AWS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)
- S3 multipart upload headline maximum is now 50 TB; older 5 TB material is stale. [AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/upload-objects.html)
- Lambda current quota page lists 30 minutes and specific 90-minute Managed Instances cases; older 15-minute assumption is not universally current. [AWS](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- Prefer temporary credentials for humans and workloads rather than defaulting to long-term access keys.
- FIFO deduplication does not make arbitrary business side effects exactly once.

## Remaining gaps

Full slide-by-slide reconciliation, advanced service-specific quotas, current AI product-specific commands, fully executable labs, and longer multi-constraint exam scenarios require further authoring/validation. The files are a broad first-pass study repository, not a completed exhaustive replacement for the supplied notes.
