---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Lambda in a VPC calling S3: why does the NAT Gateway bill go up even though the app never "goes to the internet"?

**Original post (AWS Study Group):** https://www.facebook.com/groups/660548818043427/?multi_permalinks=2353437465421212

While working on a project with RDS, I attached Lambda to the VPC so it could reach the database in a private subnet. After that, the Lambda function calling S3 timed out, and the quickest fix I found was to add a NAT Gateway. Everything worked until I looked at the cost page and asked myself: my application only talks to S3 and DynamoDB, both AWS services, so why does that traffic have to pass through NAT and get charged? That question led me to VPC Endpoints, specifically the Gateway Endpoint.

The first point is understanding why Lambda lost connectivity. By default, Lambda runs in an AWS-managed VPC that has internet access. When you attach the function to your own VPC, every outbound request goes through that VPC. Lambda is never given a public IP, so even a function placed in a public subnet cannot reach the internet. Calling S3 or DynamoDB through their public endpoints also counts as "going out", so the function hangs until it times out. The AWS-recommended approach is to place the function in a private subnet and send outbound traffic through a NAT Gateway located in a public subnet.

The second point is the cost of that fix. A NAT Gateway has two kinds of charges: an hourly charge (even with no traffic) and a processing charge for every GB of data passing through. The hourly charge is fixed and predictable. The per-GB charge is the part that grows quietly: every time Lambda reads or writes an S3 file, and every DynamoDB query, adds to it. Exact prices vary by region and may change, so check the Amazon VPC pricing page for your region instead of memorizing a number.

The third point is the Gateway Endpoint. It is a type of VPC Endpoint available only for S3 and DynamoDB, letting you reach these two services without an internet gateway or NAT, at no extra charge. A Gateway Endpoint is not a server or a network card; it is an entry in the route table: traffic to the IP ranges of S3 or DynamoDB (called a prefix list) goes through the endpoint, while the rest (`0.0.0.0/0`) still goes through NAT. The trade-off is that it only applies to these two services and within the same region. Other services such as Secrets Manager or SQS need an Interface Endpoint (charged per hour and per GB) or still have to go through NAT. One more note: if the application only needs S3 and DynamoDB and calls no external API, the NAT Gateway can be removed entirely.

The illustration below shows this idea: Lambda and RDS sit in a private subnet. The route table sends traffic to S3 and DynamoDB through the Gateway Endpoint (blue line, free), and only genuine internet traffic goes through the NAT Gateway (orange line). The dashed red line is the old path, where S3 and DynamoDB also had to detour through NAT.

![Diagram comparing NAT Gateway and Gateway Endpoint for Lambda in a VPC](/Internship-Report/images/nat_vs_endpoint.png)

I will verify this with a small lab rather than rely on conclusions from theory:

1. Create a VPC with one public subnet (NAT Gateway) and one private subnet (Lambda), with no endpoints yet.
2. Have Lambda call S3 (download a file of about 100 MB) and DynamoDB (a few hundred reads) several times, then record the NAT Gateway `BytesOutToDestination` metric in CloudWatch.
3. Add Gateway Endpoints for S3 and DynamoDB, attach them to the private subnet's route table, and re-run exactly the same script from step 2.
4. Remove the `0.0.0.0/0` route to NAT and run once more to see which calls still work (S3, DynamoDB) and which time out (external APIs, Secrets Manager).

The results of steps 2 and 3 show how much data NAT no longer has to process, and step 4 shows what the application really needs NAT for.

For operations, I will attach an endpoint policy to allow access only to the buckets and tables the application uses, and possibly add a bucket policy with the `aws:SourceVpce` condition so the bucket accepts requests only from this endpoint. I will also enable VPC Flow Logs for a short time to see which destinations generate the most traffic through NAT, and set AWS Budgets to alert on unusual cost increases. When the lab ends, the NAT Gateway must be deleted (it is charged hourly even when unused), the Elastic IP released, and only then the endpoint, Lambda and VPC deleted.

**My assessment:** A Gateway Endpoint cannot replace a NAT Gateway in every case, but for traffic to S3 and DynamoDB there is no reason to pay NAT processing fees. The real savings depend on how much data the application exchanges with these two services, so it should be measured as above before drawing conclusions.

**References:**

1. [Giving Lambda functions access to resources in an Amazon VPC](https://docs.aws.amazon.com/lambda/latest/dg/vpc.html)
2. [Enable internet access for VPC-connected Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html)
3. [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
4. [Gateway endpoints for Amazon DynamoDB](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints-ddb.html)
5. [AWS Startup Security Baseline - Use VPC endpoints to access supported services](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-startup-security-baseline/wkld-12.html)
6. [Amazon VPC pricing (NAT Gateway)](https://aws.amazon.com/vpc/pricing/)

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonVPC #CostOptimization #Lambda
