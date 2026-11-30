---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Learn Amazon Cognito for user authentication.
* Learn AWS CloudTrail and apply it to the RoomLedger project.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| 2 | - Learn about Amazon Cognito <br>&emsp; + User pool <br>&emsp; + Identity pool <br>&emsp; + ... | 02/11/2026 | 02/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html> |
| 3 | - Learn how to deploy AWS Cognito across multiple websites (Cross Sites) | 03/11/2026 | 03/11/2026 | <https://000141.awsfcaj.com/> |
| 4 | - Learn about authentication with Amazon Cognito <br>&emsp; + Sign-up and sign-in <br>&emsp; + User authentication <br>&emsp; + ... | 04/11/2026 | 04/11/2026 | <https://000081.awsfcaj.com/> |
| 5 | - Learn about AWS CloudTrail <br>&emsp; + Event history <br>&emsp; + Creating a trail <br>&emsp; + Storing logs in S3 <br>&emsp; + ... | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-tutorial.html> |
| 6 | - Apply CloudTrail to RoomLedger <br>&emsp; + Record the access events of the evidence bucket | 06/11/2026 | 06/11/2026 | |

### Week 8 Achievements:

* Understood that Amazon Cognito is a service that manages sign-up, sign-in and authentication for applications:
  * A user pool manages the list of users and their sign-in
  * An identity pool issues temporary credentials to access AWS services
* Learned how to deploy Cognito across multiple websites and the user authentication flow with Cognito.
* Understood that AWS CloudTrail records activities and API calls in an AWS account, and learned how to view Event history and create a trail that stores logs in S3.
* Applied CloudTrail to RoomLedger to record the access events of the evidence bucket.
