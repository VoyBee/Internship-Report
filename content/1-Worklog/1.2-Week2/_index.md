---
title: "Week 2 Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Connect and get acquainted with members of First Cloud AI Journey.
* Learn more about AWS services

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - First time at the office, getting acquainted with FCAJ members <br> - Read and take note of the internship unit's rules and regulations | 21/09/2026 | 21/09/2026 | <https://hcm-rules.awsfcaj.com/> |
| 3 | - Learn the basics of IAM Role <br>&emsp; + Trust policy and permission policy <br>&emsp; + Temporary credentials <br>&emsp; + IAM Role versus IAM User | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| 4 | - Learn about the EC2 service <br>&emsp; + Instance type <br>&emsp; + AMI <br>&emsp; + Key pair and Security Group | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| 5 | - Learn about the VPC service <br>&emsp; + Subnet <br>&emsp; + Route table <br>&emsp; + Gateways and endpoints | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html> |
| 6 | - Learn about the AWS CLI <br>&emsp; + Installation <br>&emsp; + Configuring credentials and region | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html> |

### Week 2 Achievements:

* Went to the office for the first time.
* Understood the concept of an IAM Role:
  * An IAM identity with specific permissions that is not tied to one fixed person; an allowed user or service "assumes" the role to receive temporary credentials
  * Can tell an IAM Role apart from an IAM User (an IAM User uses long-term credentials)
* Learned the basic concepts of Amazon EC2 (virtual servers on AWS) and its common components.
* Learned the basic concepts of Amazon VPC (a private virtual network on AWS) and its common components.
* Understood that the AWS CLI is a command-line tool for managing AWS services, and the basic steps to use it.

* Understood how the services studied relate to each other: EC2 runs inside a VPC, and an IAM Role can be attached to EC2 so it can access other AWS services without storing an access key on the server.
