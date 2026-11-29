---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# How can you optimize Amazon S3 storage costs with S3 Lifecycle?

**Original post (AWS Study Group):** https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352327772198848

When using Amazon S3 to store data on AWS, one thing I noticed that beginners often overlook is that not all data needs to be accessed frequently. For example, log files, backups or old reports may still sit in S3 Standard even though they are rarely used. This makes storage costs grow over time without necessarily delivering matching value.

So how can we reduce storage costs while still keeping data available when needed? One solution I learned about is combining Amazon S3 Storage Classes with S3 Lifecycle Rules to tier data automatically.

### 1. Choose a Storage Class that matches the access frequency

Instead of keeping all data in S3 Standard, you can choose a Storage Class based on how often the data is needed:

- **S3 Standard:** Suitable for frequently accessed data, such as files currently used by the application or newly uploaded data.
- **S3 Standard-IA (Infrequent Access):** For data that is accessed less often but still needs fast retrieval when required. This class has a retrieval fee and a minimum storage duration of 30 days.
- **S3 Glacier Flexible Retrieval:** Suitable for long-term archival data that is rarely needed. To access it, you must run a Restore to temporarily recover the data.
- **S3 Glacier Deep Archive:** Suitable for data that must be kept for a very long time and is rarely accessed, such as backups or long-term records.

The key point is not to choose a Storage Class based only on the storage price per GB. You also need to consider retrieval frequency and how long you can wait to get the data back.

### 2. Automate transitions with S3 Lifecycle Rules

One feature I found quite useful is S3 Lifecycle, which lets you define rules so Amazon S3 automatically transitions or deletes objects over time.

There are two main actions:

- **Transition Actions:** Automatically move objects to another Storage Class when the configured time is reached.
- **Expiration Actions:** Automatically delete objects when the retention period defined by the rule expires.

For example, for a system that constantly generates log files, you could set up the following strategy:

- **Day 0–30:** Keep data in S3 Standard for frequent access.
- **After 30 days:** Move to S3 Standard-IA as the data is used less.
- **After 120 days from object creation:** Move to S3 Glacier Flexible Retrieval for long-term storage.
- **After 365 days from object creation:** Delete the data if it has passed the retention period of the system's policy.

*Note: The day thresholds in the example are counted from the object creation date, not from the moment the previous transition completed.*

![S3 Lifecycle flow: S3 Standard, S3 Standard-IA, S3 Glacier Flexible Retrieval, Expiration](/Internship-Report/images/s3_lifecycle_infographic.png)

### 3. Costs to watch when using Lifecycle

A mistake I noticed while learning about S3 cost optimization is assuming that moving data to a Storage Class with a lower storage price will definitely save money.

In practice, there are several charges to consider:

- **Transition Request Cost:** Every object moved to another Storage Class through Lifecycle may incur a request charge. With millions of small files, the total can be significant.
- **Retrieval Cost:** S3 Standard-IA has a data retrieval fee. With Glacier Flexible Retrieval, restoring data also costs money and takes time.
- **Minimum Storage Duration:** Standard-IA has a minimum storage duration of 30 days and Glacier Flexible Retrieval 90 days. If you delete or transition an object before this period, you may be charged for the remaining time.
- **Small Object Overhead:** By default, S3 Lifecycle does not transition objects smaller than 128 KB to another Storage Class. In addition, each object stored in Glacier Flexible Retrieval carries 40 KB of metadata that is charged as storage.

Therefore, for systems with many small log files, it can sometimes make more sense to combine the files into larger objects before storing them.

### 4. Verify with a small lab

To understand how S3 Lifecycle works, I plan to run an experiment with these steps:

1. Create a dedicated S3 bucket for the lab and upload some sample log files under the `logs/` prefix.
2. Go to Management → Lifecycle rules and create a rule that applies only to the `logs/` prefix.
3. Configure Transition Actions to move data to S3 Standard-IA and S3 Glacier Flexible Retrieval at the defined time thresholds.
4. Configure an Expiration Action to delete data after 365 days if it fits the retention policy.
5. Check the Lifecycle Rule configuration and the Storage Class of the objects, and watch the transitions as objects become eligible.
6. Use the AWS Pricing Calculator to estimate and compare costs between keeping all data in S3 Standard and tiering the data.

For a bucket with Versioning enabled, you also need to check the rule for managing old versions (Noncurrent Versions), because deleting the current version does not mean all old data has been permanently deleted.

### In summary

Optimizing Amazon S3 cost is not simply moving all data to the cheapest Storage Class, but storing the right kind of data in the right Storage Class according to real usage needs. Combining S3 Lifecycle Rules automates tiering and retention management, which limits the cost of keeping unnecessary data in a high-priced storage class.

In my view, this is a solution worth considering for small and medium projects that regularly produce logs, reports or backup data. Once the access frequency and retention policy are clearly defined, we can build a more efficient data management strategy without changing the application much.

**References:**

1. AWS Documentation, [Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
2. AWS Documentation, [Transitioning objects using Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)
3. AWS Documentation, [Lifecycle configuration elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
4. AWS Documentation, [Troubleshooting Amazon S3 Lifecycle issues](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-lifecycle.html)
5. AWS, [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
6. AWS, [AWS Pricing Calculator](https://calculator.aws/)

#AWS #AmazonS3 #CostOptimization #S3Lifecycle #CloudComputing #FCAJ #AWSStudyGroup
