---
title: "Workshop"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop

### Building and verifying the security and evidence storage of RoomLedger on AWS

This workshop uses **RoomLedger**, a rental-room management application built by the team, as the subject of the exercises. It walks through the part of the system that protects the evidence of a move-in inspection: S3 buckets with Object Lock and KMS, a GitHub OIDC role that deploys without access keys, CloudTrail, GuardDuty and AWS Budgets, all defined as code with AWS CDK in the region ap-southeast-2. You deploy two stacks, try to tamper with a locked photo, read the audit trail of those attempts, run the test suite and finally clean up the resources.

The source code and templates belong to the team project RoomLedger.

1. [Overview and prerequisites](5.1-workshop-overview/)
2. [Detailed architecture and data flow](5.2-architecture/)
3. [Hands-on deployment steps](5.3-lab-guide/)
4. [Testing and measurement](5.4-testing-validation/)
5. [Resource cleanup](5.5-cleanup/)
6. [Evidence of the running product](5.6-demo/)
