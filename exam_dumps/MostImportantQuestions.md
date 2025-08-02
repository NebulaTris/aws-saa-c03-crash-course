# AWS Certified Solutions Architect Associate (SAA-C03) - Most Important and Recurring Exam Questions

## Overview

Based on research of actual exam experiences, practice tests, and expert analysis, these questions present the most important and frequently recurring question patterns in the AWS SAA-C03 exam. These questions represent the core concepts and scenarios that consistently appear across all four exam domains.

## Domain 1: Design Secure Architectures (30% of exam)

### IAM Database Authentication

**Question**: A financial application must ensure that Amazon RDS database is only accessible using an authentication token specific to the profile credentials of EC2 instances. Which action should be taken?

**Options**:
- A. Enable the IAM DB Authentication
- B. Configure SSL in your application to encrypt the database connection to RDS
- C. Create an IAM Role and assign it to your EC2 instances
- D. Use a combination of IAM and STS to enforce restricted access

**Answer**: A

**Explanation**: IAM database authentication allows you to authenticate to your DB instance using AWS Identity and Access Management (IAM) database authentication. With this method, you use an authentication token instead of a password. Authentication tokens are generated using AWS Signature Version 4 and have a lifetime of 15 minutes.

### Client-Side Encryption

**Question**: An online medical system stores sensitive PII in S3. Both master keys and unencrypted data should never be sent to AWS. Which S3 encryption technique should be used?

**Options**:
- A. S3 client-side encryption with an AWS KMS key
- B. S3 client-side encryption with a client-side master key
- C. S3 server-side encryption with an AWS KMS key
- D. S3 server-side encryption with customer provided key

**Answer**: B

**Explanation**: Client-side encryption with a client-side master key ensures that your client-side master keys and unencrypted data are never sent to AWS. The client encrypts data locally before sending to S3.

### Redis Authentication

**Question**: A company needs to secure Redis commands including MULTI EXEC commands and require users to enter a password. What should be implemented?

**Options**:
- A. Generate an IAM authentication token using AWS credentials
- B. Set up a Redis replication group and enable AtRestEncryptionEnabled parameter
- C. Authenticate users using Redis AUTH by creating a Redis Cluster with --transit-encryption-enabled and --auth-token parameters
- D. Enable in-transit encryption for Redis replication groups

**Answer**: C

**Explanation**: Redis AUTH command improves data security by requiring users to enter a password before executing Redis commands. Both transit encryption and auth token are needed for complete security.

### VPC Private Connectivity

**Question**: An EC2 instance in a VPC needs to access S3 without internet connectivity. Which solution provides private network connectivity?

**Options**:
- A. Create a gateway VPC endpoint for S3
- B. Stream logs to CloudWatch Logs then export to S3
- C. Create an instance profile on EC2 to allow S3 access
- D. Create an API Gateway API with private link

**Answer**: A

**Explanation**: A gateway VPC endpoint for S3 allows EC2 instances to access S3 privately without going through the internet. It routes traffic through AWS's private network.

### Application Load Balancer Configuration

**Question**: A web application needs to be accessible from the internet but EC2 instances are in private subnets behind an Application Load Balancer. What is the most operationally efficient solution?

**Options**:
- A. Set up a NAT gateway in a public subnet
- B. Move EC2 instances to public subnets
- C. Add outbound traffic rules to security groups
- D. Launch public subnets in each AZ and associate them with the ALB

**Answer**: D

**Explanation**: For internet-facing ALBs, you need public subnets in each AZ where the ALB operates. The ALB nodes in public subnets can route requests to targets in private subnets using private IP addresses.

## Domain 2: Design Resilient Architectures (26% of exam)

### Scheduled Scaling

**Question**: A CRM application experiences slow performance at the start of the day (9 AM) but works normally after a couple of hours. What is the most operationally efficient solution?

**Options**:
- A. Configure Dynamic scaling policy based on CPU utilization
- B. Configure Dynamic scaling policy based on Memory utilization
- C. Configure Scheduled scaling policy to launch instances before start of day
- D. Configure Predictive scaling policy to automatically adjust instances

**Answer**: C

**Explanation**: Scheduled scaling allows you to scale your application in response to predictable load changes. Since the pattern is known (slow performance at start of day), scheduled scaling is most efficient to pre-scale before peak hours.

### Target Tracking Scaling

**Question**: A company wants to avoid over-provisioning resources while maintaining application performance. Which dynamic scaling policy should be used?

**Options**:
- A. Use simple scaling
- B. Use scheduled scaling
- C. Use suspend and resume scaling
- D. Use target tracking scaling

**Answer**: D

**Explanation**: Target tracking scaling policy increases or decreases capacity based on a target value for a specific metric. It helps resolve over-provisioning by keeping metrics close to target values and adjusts to changing load patterns automatically.

### Shared File Storage

**Question**: Users report seeing different subsets of documents when refreshing a website with two EC2 instances behind an ALB, each with separate EBS volumes. What should be done?

**Options**:
- A. Copy data so both EBS volumes contain all documents
- B. Configure ALB to direct users to server with their documents
- C. Copy data from both EBS volumes to Amazon EFS and modify application
- D. Configure ALB to send requests to both servers

**Answer**: C

**Explanation**: Amazon EFS provides shared file storage that can be mounted by multiple EC2 instances simultaneously, ensuring all instances can access the same documents regardless of which instance serves the request.

### S3 Data Protection

**Question**: A company needs to protect S3 objects from both accidental deletion and overwriting. What combination provides the best protection? (Select TWO)

**Options**:
- A. Enable Versioning
- B. Provide access through pre-signed URLs only
- C. Disallow S3 Delete using IAM bucket policy
- D. Enable S3 Intelligent-Tiering
- E. Enable Multi-Factor Authentication Delete

**Answer**: A, E

**Explanation**: S3 Versioning allows recovery from accidental deletion or overwrite by keeping multiple versions. MFA Delete adds an extra security layer requiring multi-factor authentication for changing versioning state or permanently deleting object versions.

## Domain 3: Design High-Performing Architectures (24% of exam)

### High IOPS Storage

**Question**: A database workload requires a single EBS volume that can support up to 20,000 IOPS. Which EBS volume type meets this requirement?

**Options**:
- A. Throughput Optimized HDD
- B. Provisioned IOPS SSD
- C. General Purpose SSD
- D. Cold HDD

**Answer**: B

**Explanation**: Provisioned IOPS SSD (io1/io2) volumes are designed for I/O-intensive applications that require sustained IOPS performance and can provide up to 64,000 IOPS per volume.

### CloudWatch Custom Metrics

**Question**: A company monitors EC2 instances and needs to track a specific metric not readily available in CloudWatch. Which is a custom metric requiring manual setup?

**Options**:
- A. Memory Utilization of EC2 instance
- B. CPU Utilization of EC2 instance
- C. Disk Read activity of EC2 instance
- D. Network packets out of EC2 instance

**Answer**: A

**Explanation**: Memory utilization is not available by default in CloudWatch and requires custom metric setup using CloudWatch Agent or custom monitoring scripts. CPU, disk read, and network metrics are available by default.

### Cross-Origin Resource Sharing (CORS)

**Question**: A website hosted in S3 bucket needs JavaScript to make authenticated HTTP GET requests to the same bucket using S3 API endpoint, but browser blocks the requests. What should be implemented?

**Options**:
- A. Enable cross-account access
- B. Enable Cross-Zone Load Balancing
- C. Enable Cross-origin resource sharing (CORS) configuration
- D. Enable Cross-Region Replication (CRR)

**Answer**: C

**Explanation**: CORS (Cross-Origin Resource Sharing) defines how client web applications loaded in one domain can interact with resources in a different domain. It's needed when JavaScript from S3 website endpoint needs to access S3 API endpoint.

### S3 Intelligent Tiering

**Question**: A company exports database data daily to S3 (2-5 GB files). Access patterns are variable and data must be immediately available for up to 3 months. Which S3 storage class is most cost-effective?

**Options**:
- A. S3 Standard
- B. S3 Standard-IA
- C. S3 One Zone-IA
- D. S3 Intelligent-Tiering

**Answer**: D

**Explanation**: S3 Intelligent-Tiering automatically moves objects between access tiers based on changing access patterns, making it ideal when access patterns are variable and unpredictable.

## Domain 4: Design Cost-Optimized Architectures (20% of exam)

### Multipart Upload

**Question**: A company has large files (20-30 GB) uploaded to S3 but experiences intermittent network failures. The solution must minimize operational overhead. What should be implemented?

**Options**:
- A. Enable S3 Transfer Acceleration
- B. Copy files to EC2 then use S3 Lifecycle policies
- C. Use multipart upload to Amazon S3
- D. Upload to two regions with Cross-Region Replication

**Answer**: C

**Explanation**: Multipart upload divides large files into smaller parts that can be uploaded independently and in parallel. If any part fails, only that part needs to be retransmitted, making it resilient to network failures with minimal operational overhead.

### VPC Endpoint Cost Optimization

**Question**: To avoid regional data transfer charges when EC2 instances download/upload images from/to S3 through NAT gateway, what is the most cost-effective solution?

**Options**:
- A. Launch NAT gateway in each Availability Zone
- B. Replace NAT gateway with NAT instance
- C. Deploy a gateway VPC endpoint for S3
- D. Provision EC2 Dedicated Host

**Answer**: C

**Explanation**: Gateway VPC endpoint for S3 allows EC2 instances to access S3 directly through AWS's private network without going through NAT gateway, eliminating data transfer charges and improving performance.

## Additional High-Frequency Question Types

### AWS Lambda Security

**Question**: A software development company uses Lambda functions that connect to MongoDB and third-party APIs. Environment variables store sensitive credentials. How can this information be secured to prevent developers from seeing credentials in plain text?

**Options**:
- A. Lambda already encrypts environment variables using AWS KMS by default
- B. Enable SSL encryption that leverages AWS CloudHSM
- C. Lambda does not provide encryption - deploy to EC2 instead
- D. Create a new AWS KMS key and use encryption helpers with AWS KMS

**Answer**: D

**Explanation**: While Lambda encrypts environment variables by default, the credentials would still be visible to users with Lambda console access. Creating your own KMS key and using encryption helpers provides better security by encrypting variables after function creation.

### RDS Secure Data Sharing

**Question**: A company wants to share accounting data with an external auditor. The data is in an RDS instance in a private subnet. What is the MOST secure way to share the database?

**Options**:
- A. Create a read replica and configure IAM database authentication
- B. Export database contents to text files in S3
- C. Copy a snapshot to S3 and create an IAM user
- D. Create an encrypted snapshot and share it with the auditor's AWS account

**Answer**: D

**Explanation**: Creating an encrypted snapshot and sharing it with the auditor's AWS account is the most secure approach. The auditor gets their own copy of the data in their own account, and encryption ensures data protection.

### CloudFront for Global Performance

**Question**: A company runs a website with both static and dynamic content. Website users are experiencing slow page loads globally. What solution will improve performance MOST effectively?

**Options**:
- A. Use CloudFront only for static content
- B. Deploy ALB with cross-zone load balancing
- C. Implement CloudFront for both static and dynamic content
- D. Use ElastiCache for database caching

**Answer**: C

**Explanation**: CloudFront can cache both static and dynamic content at edge locations globally. For dynamic content, CloudFront can use techniques like connection multiplexing and TCP optimization to improve performance even for non-cacheable content.

### Dynamic vs Predictive Scaling

**Question**: A company's applications experience sudden traffic increases on random days. They want to maintain performance during these increases cost-effectively. Which solution is MOST appropriate?

**Options**:
- A. Use manual scaling
- B. Use predictive scaling
- C. Use dynamic scaling
- D. Use scheduled scaling

**Answer**: C

**Explanation**: Dynamic scaling automatically adjusts capacity based on actual demand metrics (CPU, requests, etc.). Since traffic increases are on random days, dynamic scaling is most cost-effective as it responds to actual demand rather than predicting or scheduling.

## Key Study Focus Areas

Based on the recurring question patterns, focus your preparation on these critical topics:

1. IAM Database Authentication – Understanding how to secure database access with IAM tokens
2. S3 Security and Encryption – Client-side vs server-side encryption scenarios
3. VPC Endpoints – Gateway and interface endpoints for private connectivity
4. Auto Scaling Policies – When to use scheduled, dynamic, predictive, and target tracking
5. EFS for Shared Storage – Multi-instance file sharing scenarios
6. S3 Storage Classes – Intelligent tiering for variable access patterns
7. CloudFront Configuration – CORS, geo-restriction, and performance optimization
8. Lambda Security – Environment variable encryption and secrets management
9. RDS Management – Backups, snapshots, and secure data sharing
10. Cost Optimization – VPC endpoints, multipart uploads, and data transfer charges

These questions represent the core knowledge areas that consistently appear in the SAA-C03 exam, covering real-world scenarios that AWS Solutions Architects encounter daily.
