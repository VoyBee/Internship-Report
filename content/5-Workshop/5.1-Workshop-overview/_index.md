---
title: "Overview and prerequisites"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Overview and prerequisites

RoomLedger is a web application for managing rental rooms for three roles (administrator, landlord, tenant). This workshop rebuilds the part that protects the evidence of a move-in inspection: photos are stored immutably, the infrastructure is deployed with AWS CDK, GitHub Actions deploys through OIDC instead of access keys, and every access to the evidence is recorded. You deploy only two lightweight stacks, with no RDS or VPC.

**Technologies**

- Frontend: Angular.
- Backend: .NET 8 on Lambda (arm64) behind API Gateway.
- Database: RDS PostgreSQL 16 (not deployed in the workshop).
- Storage and encryption: S3 (4 buckets) and AWS KMS.
- Authentication: Amazon Cognito.
- Infrastructure as code: AWS CDK written in C#.
- Deployment: GitHub Actions authenticating with OIDC.
- Audit and monitoring: CloudTrail, GuardDuty, CloudWatch, AWS Budgets.

**Business rule**

When both parties confirm a move-in report, the report is locked. The photos are copied to the evidence bucket and cannot be modified or deleted until the retention period ends. If a photo's SHA-256 does not match, the photo is not sealed.

**Completion criteria (expected output)**

- `roomledger-dev-storage` and `roomledger-dev-security` are deployed.
- The GitHub OIDC role has a `sub` condition naming the right repo and branch, and a direct `assume-role` call is denied.
- Deleting the exact photo version in the evidence bucket gives `AccessDenied`; uploading a file with a wrong checksum gives `BadDigest`.
- CloudTrail records these actions, including the blocked one.
- The CDK test suite passes.

**Known limitations**

The workshop does not deploy RDS, Lambda, API Gateway or the AI flow, so it cannot test the end-to-end business flow. Object Lock's Governance mode can still be bypassed by an identity that holds the bypass permission (see section 5.4). The estimated time is 1.5 to 2 hours and has not been measured in practice. Cost is small, mainly from the KMS key, CloudTrail data events and GuardDuty; clean up afterwards (section 5.7).

### Prerequisites

**Account and access**

- A test AWS account in the **ap-southeast-2** region, with AWS Budgets set up and no real data.
- An identity with administrator permissions for the first bootstrap and deployment.
- If your organization has an SCP, check that this region is allowed.
- Access to the team's repository, or a fork of your own.

**Tools**

- AWS CLI v2, signed in (`aws sts get-caller-identity` works).
- Node.js LTS (22 or 24). The CDK CLI warns about versions it has not tested, for example Node 26.
- .NET SDK 8 (the CDK code is written in C#).
- AWS CDK CLI (`npm i -g aws-cdk`).
- Git and PowerShell (the commands in section 5.3 are written for Windows PowerShell).

**Rules**

Do not put real AWS account IDs, ARNs, email addresses or access keys in screenshots, source code or public content.
