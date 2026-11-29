---
title: "Proposal"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 2. </b> "
---

# Proposal

### 1. Problem and solution overview

Move-in inspection reports and electricity and water meter readings are a common source of disputes between a boarding-house landlord and a tenant, because both rely on photos and numbers that one party can alter later. RoomLedger is a web application for managing rental rooms for three roles (administrator, landlord, tenant), built on AWS serverless services: CloudFront, API Gateway, Lambda (.NET 8), RDS PostgreSQL, Cognito, S3, Step Functions, Bedrock and SES. The core idea is that the photos in a move-in report are locked with S3 Object Lock once both parties confirm, with SHA-256 verification from upload to sealing. This is a team project with a backend (.NET 8), a frontend (Angular) and infrastructure as code (AWS CDK, C#).

### 2. Goals and scope

**Goals:** store move-in photos as evidence that cannot be modified or deleted once both parties confirm; record meter readings together with meter photos; issue transparent invoices; and provide an audit trail and monitoring for operators.

**In scope (based on the current APIs):** property and room management; versioned contracts, with tenants invited by link and confirming the terms together; move-in inspection (open a report, upload photos, remove photos before locking, enter opening meter readings, confirm and lock); monthly meter readings with AI reading of meter photos and landlord confirmation; invoices (bulk creation, sending, dispute, marking as paid) and the landlord's payment information; ending a tenancy and room transfer; email notifications through SES; CloudTrail, GuardDuty, CloudWatch and AWS Budgets.

**Out of scope:** the old move-out flow (move-out report, deposit-deduction review, settlement, PDF export) has been removed from the source code. PDF export of the move-in report is treated as a stretch goal if time allows.

### 3. The problem to solve

A move-in photo is easy to dispute: it may have been taken later, taken elsewhere or edited. A meter reading is written by one party, so the other has nothing to check it against. The solution stores photos write-once, verifies integrity with SHA-256, records every access and applies per-record authorization.

### 4. Preliminary solution architecture

[![RoomLedger architecture on AWS](/Internship-Report/images/2-Proposal/architecture-en.png)](/Internship-Report/images/2-Proposal/architecture-en.png)

CloudFront is the single entry point for the web app: a private S3 bucket readable only by CloudFront through OAC, and the `/api/*` path forwarded to API Gateway (not cached, Authorization header preserved). API Gateway uses a Cognito authorizer for both User Pools; only the health-check endpoint and the invitation preview need no token. AWS WAF Regional is attached to it. The `api` Lambda runs inside a VPC (two private subnets, no NAT, no Internet Gateway) and signs in to RDS PostgreSQL 16 with an IAM token.

Photos are uploaded directly to the incoming bucket with a presigned URL that includes the SHA-256, and S3 verifies the checksum on receipt. Business events travel through the outbox bucket and EventBridge: `photo-ingest` pushes photos to an SQS queue for `photo-derive` (HEIC to JPEG, thumbnail, GPS removal). When a report is locked, the `evidence-seal` Lambda verifies the SHA-256, copies the photo to the evidence bucket (Object Lock, versioning, KMS) and verifies it again. Meter photos go through Step Functions: `meter-prepare`, `read-document` (calls Bedrock Converse with Claude Haiku 5.5 through an `au.*` inference profile) and `meter-persist`. The `notify` Lambda sends email through SES. CloudTrail records data events of the evidence bucket, GuardDuty detects anomalies, CloudWatch collects logs and alarms, and AWS Budgets controls cost. Everything runs in ap-southeast-2. See section 5.2 for details.

### 5. Plan and timeline

The milestones below are taken from migration names and update notes in the source code.

| Phase | Output | Date |
| --- | --- | --- |
| Data schema | Initial migration | 06 Nov |
| Move-in inspection | Open a report, upload photos, remove photos before locking, enter opening meter readings, confirm and lock | 08 – 11 Nov |
| Monitoring | ObservabilityStack: dashboard and alarms | 17 Nov |
| AWS deployment | 8 `roomledger-dev-*` stacks deployed: network, data, auth, observability (20 Nov), security, storage (22 Nov), workflow (23 Nov), api (26 Nov); stacks were updated again on 27 Nov | 20 – 27 Nov |
| Contracts, payment and opening condition | Contract states ACTIVE, MOVING_OUT, SETTLED; landlord payment information; invoice payment proof, opening photos and readings of a tenancy (migrations `Md10_InvoicePaymentProof`, `Md11_TenancyOpeningPhotos`) | 26 – 29 Nov |
| AI meter reading and notifications | AiStack, notify Lambda; on 29 Nov the model changed to Claude Haiku 5.5, the prompts were tightened and an AI reading of zero is always sent for review | 27 – 29 Nov, not yet run for real, waiting for Bedrock model access and SES verification |
| Testing and finishing | Scenarios K1–K8, demo, report | 30 Nov – 14 Dec (planned) |

### 6. Budget and Cost Estimation

The estimate is for Region ap-southeast-2, in USD, before tax, for the `dev` stage at a scale of a few dozen users. The configuration comes from the team's infrastructure code: RDS PostgreSQL db.t4g.micro 20 GB in a single AZ, one Interface VPC endpoint (Cognito) in a single AZ, no NAT Gateway, AWS WAF Regional with 1 Web ACL and 5 rules, 14 CloudWatch alarms and 1 dashboard, 1 KMS key, 1 secret, .NET 8 Lambdas, API Gateway, Step Functions Standard, Bedrock (Claude Haiku 5.5), S3, CloudFront, CloudTrail and GuardDuty. **[TO BE FILLED]** Usage assumptions (requests, photos and AI calls per month).

| Item | Monthly cost (USD) |
| --- | --- |
| Workload estimate on AWS Pricing Calculator | **[TO BE FILLED]** |
| AWS Budgets limit set in the infrastructure (default) | 100 |

AWS Budgets alerts when actual spend reaches 20%, 50% and 80% of the limit and when the forecast exceeds 100%. The largest fixed hourly costs are RDS, the Interface VPC endpoint and WAF. The number of CloudWatch alarms exceeds the 10 free alarms, so they are billed. Step Functions Standard is charged per state transition of every uploaded photo, and Bedrock per meter photo; the team treats both as estimates, not yet measured. The prod stage uses Multi-AZ RDS and a two-AZ endpoint, so it costs more. Not included: large outbound data transfer, a custom domain and a paid support plan.

### 7. Risks and mitigation

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The account has no Bedrock model access, or an SCP blocks ap-southeast-4, where the `au.*` inference profile routes | The AI flow does not run | Submit the Anthropic use-case form, ask the mentor to open the region or change the profile; when AI fails, the reading goes to NEEDS_REVIEW so the landlord can enter it by hand |
| SES is still in sandbox mode | Email can only be sent to verified addresses | Verify the sender and test recipients, request production access when needed |
| Account and organization limits: policy blocks other regions, Lambda concurrency limit is 10 | WAF cannot be attached to CloudFront and reserved concurrency cannot be set | Fix the region to ap-southeast-2, attach WAF only to API Gateway; use the default concurrency limit until it is raised |
| EF Core or Npgsql silently upgrades to 9.x | A hard-to-detect runtime error, since it still installs on net8.0 | The `verify-toolchain.sh` script checks it and pins 8.x |
| Deployment permissions are too broad (CDK's default cfn-exec-role) | Large blast radius if a token leaks | Only the develop and main branches can obtain an OIDC token, CODEOWNERS covers the infrastructure folders, enable branch protection on the repo |
| Retained resources (evidence bucket, KMS key) | They keep incurring cost after the stack is deleted | Inventory and clean up manually, see section 5.5 |
| Authorization errors between landlords or tenants | Data exposure | Per-record checks in the API, test scenarios K5 and K6 |
