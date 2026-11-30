---
title: "Week 4 Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Learn AWS Lambda and related configurations: recursive loop detection, VPC connection, Internet access.
* Learn monitoring with Amazon CloudWatch and Grafana.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Learn about Lambda <br>&emsp; + Creating a first Lambda function | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html> |
| 3 | - Learn about CloudWatch with Grafana <br>&emsp; + Metrics, logs and alarms <br>&emsp; + Grafana | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/GettingStarted.html> |
| 4 | - Learn about Lambda's recursive loop detection <br>&emsp; + How recursive loops are detected <br>&emsp; + SQS and SNS | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/invocation-recursion.html> |
| 5 | - Learn how to give Lambda functions access to resources in an Amazon VPC <br>&emsp; + Subnets and Security Groups <br>&emsp; + Reaching private resources such as databases | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html> |
| 6 | - Learn how to enable Internet access for Lambda functions connected to a VPC <br>&emsp; + NAT Gateway <br>&emsp; + VPC endpoint | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html> |

### Week 4 Achievements:

* Understood that AWS Lambda is a service that runs code without managing servers, and learned the basic steps to create and run a first Lambda function.
* Understood that Amazon CloudWatch is used to collect and monitor metrics, logs and alarms of AWS resources, and that Grafana can be used to visualize CloudWatch data.
* Understood Lambda's recursive loop detection:
  * Lambda can detect and stop recursive loops between a Lambda function and some services such as SQS and SNS
  * It helps avoid uncontrolled repeated invocations that cause unnecessary cost
* Understood how to give a Lambda function access to resources in an Amazon VPC: attach the function to the VPC's subnets and Security Group to reach private resources such as databases.
* Understood that a Lambda function connected to a VPC does not automatically have Internet access, and needs extra configuration to reach the Internet or AWS services.
