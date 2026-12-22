# 05 - AWS Fundamentals

## 1. Introduction to Amazon Web Services (AWS)

### What is AWS?

Amazon Web Services (AWS) is a cloud computing platform provided by Amazon. It offers computing, storage, networking, databases, security, analytics, artificial intelligence, and many other services over the internet.

AWS allows individuals, startups, and enterprises to access computing infrastructure without purchasing and maintaining all the physical hardware themselves.

AWS follows a pay-as-you-go pricing approach for many services, meaning customers pay according to their actual resource usage and selected pricing options.

### Why Do Organizations Use AWS?

Organizations use AWS for:

1. Website and application hosting.
2. Data storage and backup.
3. Database management.
4. Enterprise application infrastructure.
5. Disaster recovery.
6. Application development and testing.
7. Data analytics.
8. Machine learning and AI.
9. Network infrastructure.
10. Security monitoring.

### Major AWS Benefits

- Scalability: Adjust infrastructure capacity as workloads change.
- Elasticity: Dynamically increase or decrease resources.
- Availability: Design applications using multiple Availability Zones.
- Global reach: Deploy services in different geographic Regions.
- Security: Use identity, encryption, monitoring, and network controls.
- Agility: Provision resources quickly.
- Cost flexibility: Select suitable pricing and resource options.

## 2. History and Evolution of AWS

AWS was launched in 2006, initially offering services such as Amazon S3 and Amazon EC2.

Over time, AWS expanded into a large cloud platform with services covering:

- Compute
- Storage
- Networking
- Databases
- Security
- Analytics
- Artificial Intelligence
- Internet of Things (IoT)
- Application integration

AWS is now used by organizations across different industries, including healthcare, finance, education, retail, and technology.

## 3. AWS Global Infrastructure

AWS operates infrastructure across different geographic locations.

Understanding its global infrastructure is important when designing cloud applications.

### 3.1 AWS Regions

An AWS Region is a separate geographic area where AWS operates cloud infrastructure.

Each Region contains multiple Availability Zones.

Examples:

| AWS Region | Region Code |
|---|---|
| Asia Pacific (Mumbai) | ap-south-1 |
| Asia Pacific (Hyderabad) | ap-south-2 |
| Asia Pacific (Singapore) | ap-southeast-1 |
| US East (N. Virginia) | us-east-1 |
| Europe (Ireland) | eu-west-1 |

Why choose a particular Region?

- Proximity to customers.
- Data residency requirements.
- Availability of required services.
- Cost differences.
- Disaster recovery planning.
- Regulatory requirements.

Example:

If an Indian organization wants to deploy an application close to users in India, it may evaluate the Mumbai Region.

### 3.2 Availability Zones (AZs)

An Availability Zone is one or more discrete data centers with independent infrastructure within an AWS Region.

AWS designs Availability Zones to provide isolation from failures in other Availability Zones.

Benefits:

- Improved application availability.
- Infrastructure redundancy.
- Better fault isolation.
- Support for disaster recovery architecture.

Example:

An application runs EC2 instances in two Availability Zones. If one instance or an Availability Zone becomes unavailable, healthy instances in another Availability Zone can continue serving traffic, provided the application architecture supports failover.

### 3.3 Edge Locations

Edge Locations are sites used by AWS services such as Amazon CloudFront to deliver content closer to end users.

Benefits:

- Reduced content delivery latency.
- Faster delivery of cached content.
- Improved global content distribution.

### 3.4 AWS Local Zones

AWS Local Zones extend selected AWS services closer to major population and industry centers.

They are useful for workloads that need low latency to end users or local systems.

### 3.5 AWS Wavelength

AWS Wavelength brings selected AWS compute and storage services closer to 5G telecommunications networks.

It supports applications that require very low latency.

## 4. Main Categories of AWS Services

AWS provides hundreds of cloud services. For beginners, it is important to understand the major service categories.

### 4.1 Compute Services

Compute services provide processing power to run applications and workloads.

Important services:

| Service | Purpose |
|---|---|
| Amazon EC2 | Virtual servers |
| AWS Lambda | Serverless computing |
| Amazon ECS | Container management |
| Amazon EKS | Managed Kubernetes |
| AWS Elastic Beanstalk | Application deployment platform |

### 4.2 Storage Services

Storage services store files, objects, application data, and backups.

| Service | Purpose |
|---|---|
| Amazon S3 | Object storage |
| Amazon EBS | Block storage |
| Amazon EFS | Managed file storage |
| AWS Backup | Centralized backup management |

### 4.3 Networking Services

Networking services connect AWS resources and provide secure communication.

| Service | Purpose |
|---|---|
| Amazon VPC | Logically isolated virtual network |
| Amazon Route 53 | DNS and domain management |
| Elastic Load Balancing | Distributes incoming traffic |
| AWS Direct Connect | Dedicated network connection |
| AWS Site-to-Site VPN | Encrypted network connection |
| Amazon CloudFront | Content delivery network |

### 4.4 Database Services

Database services provide managed database infrastructure.

| Service | Purpose |
|---|---|
| Amazon RDS | Managed relational databases |
| Amazon Aurora | Relational database engine |
| Amazon DynamoDB | Managed NoSQL database |
| Amazon Redshift | Cloud data warehouse |
| Amazon ElastiCache | Managed in-memory caching |

### 4.5 Security Services

Security services help protect identities, applications, data, and infrastructure.

| Service | Purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS KMS | Encryption key management |
| AWS CloudTrail | Account activity logging |
| AWS Config | Resource configuration tracking |
| Amazon GuardDuty | Threat detection |
| AWS WAF | Web application firewall |
| AWS Security Hub | Centralized security findings |

### 4.6 Monitoring and Management

| Service | Purpose |
|---|---|
| Amazon CloudWatch | Metrics, logs, alarms and monitoring |
| AWS CloudTrail | API activity records |
| AWS Systems Manager | Infrastructure operations |
| AWS Trusted Advisor | Recommendations and checks |
| AWS CloudFormation | Infrastructure as Code |

## 5. Understanding Important AWS Services

### 5.1 Amazon EC2

Amazon Elastic Compute Cloud (EC2) provides virtual computing capacity in AWS.

It allows users to launch virtual servers called instances.

Common uses:

- Website hosting.
- Application hosting.
- Development environments.
- Enterprise workloads.
- Network tools and monitoring applications.

Important EC2 concepts:

- Instance: A virtual server.
- AMI: Amazon Machine Image used to launch an instance.
- Instance type: Defines available CPU, memory, networking and other characteristics.
- EBS: Persistent block storage for EC2.
- Key pair: Credentials used for supported instance login methods.
- Security group: Virtual firewall controlling allowed traffic.

### 5.2 Amazon S3

Amazon Simple Storage Service (S3) is an object storage service.

It stores data as objects inside buckets.

Important concepts:

- Bucket: Container for objects.
- Object: Data and its metadata.
- Key: Unique object identifier within a bucket.
- Versioning: Keeps multiple versions of objects.
- Lifecycle policies: Automates object transitions and expiration.
- Storage classes: Different storage options based on access patterns.

Common uses:

- Backup storage.
- Static website assets.
- Application files.
- Logs and datasets.
- Data archives.

### 5.3 Amazon VPC

Amazon Virtual Private Cloud (VPC) lets users create a logically isolated virtual network in AWS.

Important concepts:

- CIDR block.
- Subnets.
- Route tables.
- Internet Gateway.
- NAT Gateway.
- Security Groups.
- Network ACLs.

A VPC helps organize and control network communication between cloud resources.

### 5.4 AWS IAM

AWS Identity and Access Management (IAM) controls access to AWS resources.

Important components:

- Users.
- Groups.
- Roles.
- Policies.
- Permissions.
- Multi-Factor Authentication.

IAM helps implement the principle of least privilege.

### 5.5 Amazon CloudWatch

Amazon CloudWatch provides monitoring and observability for AWS resources and applications.

It supports:

- Metrics.
- Logs.
- Alarms.
- Dashboards.
- Monitoring and troubleshooting.

### 5.6 AWS CloudTrail

AWS CloudTrail records AWS account activity and API events.

It helps answer:

- Who performed an action?
- What action was performed?
- When did it happen?
- Which AWS resource was involved?

CloudTrail is useful for auditing, investigation, and security monitoring.

## 6. AWS Management Console

### What is AWS Management Console?

AWS Management Console is a web-based interface used to access and manage AWS services.

Users can create, configure, monitor, and manage cloud resources through a browser.

Official website:

https://console.aws.amazon.com/

### Common Activities in AWS Console

1. Create and configure EC2 instances.
2. Create S3 buckets.
3. Configure VPC networking.
4. Manage IAM users and roles.
5. Monitor resources using CloudWatch.
6. Review account billing.
7. Explore available AWS services.

### Basic Console Navigation

1. Open the AWS Management Console.
2. Sign in using your authorized AWS account.
3. Search for a service using the search bar.
4. Select the required service.
5. Explore its dashboard and available configurations.
6. Review the Region selector where applicable.

Important:

Always verify the selected AWS Region before creating resources.

## 7. AWS Command Line Interface (CLI)

### What is AWS CLI?

AWS Command Line Interface is a tool that allows users to interact with AWS services using commands in a terminal.

Instead of performing every operation manually through the web console, users can automate many tasks using AWS CLI.

### Why Use AWS CLI?

- Automate infrastructure tasks.
- Manage AWS resources.
- Retrieve resource information.
- Execute repeatable operations.
- Integrate AWS with scripts and DevOps workflows.

### Example Commands

Check AWS CLI version:

aws --version

Check configured identity:

aws sts get-caller-identity

List available S3 buckets:

aws s3 ls

List EC2 instances:

aws ec2 describe-instances

List available AWS Regions:

aws ec2 describe-regions --output table

Note: Commands that retrieve account information require suitable AWS credentials and permissions. Commands that create, modify, or delete resources require additional permissions.

### Installing AWS CLI

Official installation guide:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

For Windows, AWS provides an MSI installer.

After installation, verify it using:

aws --version

### AWS CLI Authentication

AWS CLI supports different credential mechanisms, including:

- IAM Identity Center.
- Role-based credentials.
- Temporary credentials.
- Shared credentials and configuration files.

For learning environments, prefer AWS IAM Identity Center or another supported role-based authentication method where available.

Never upload access keys, secret keys, session tokens, or credential files to GitHub.

## 8. AWS Account Structure

Understanding AWS account organization is important for enterprise cloud environments.

### 8.1 AWS Account

An AWS account is a fundamental security and resource boundary.

AWS resources are created and managed within accounts.

Organizations may use separate accounts for:

- Development.
- Testing.
- Production.
- Security.
- Logging.
- Shared infrastructure.

### 8.2 AWS Organizations

AWS Organizations helps centrally manage multiple AWS accounts.

Important capabilities:

- Central account management.
- Organizational Units (OUs).
- Service Control Policies (SCPs).
- Consolidated billing.
- Account governance.

### 8.3 Organizational Units (OUs)

OUs are logical groupings of AWS accounts within an organization.

Example:

Organization
  |
  |-- Development OU
  |     |-- Development Account
  |
  |-- Production OU
  |     |-- Production Account
  |
  |-- Security OU
        |-- Security Account

### 8.4 Service Control Policies (SCPs)

SCPs define the maximum available permissions for accounts in an AWS Organization.

They do not grant permissions by themselves.

Actual access still depends on applicable IAM permissions and other authorization controls.

## 9. AWS Pricing and Billing Fundamentals

AWS uses different pricing models depending on the service.

### 9.1 Pay-as-you-go

Customers pay for resources based on actual consumption and the applicable pricing model.

Example:

An EC2 instance may incur charges based on its instance type, operating system, Region, and running time.

### 9.2 On-Demand Pricing

On-Demand pricing allows users to consume eligible resources without long-term commitments.

### 9.3 Savings Plans

Savings Plans offer reduced prices in exchange for a commitment to a consistent amount of eligible usage over a specified period.

### 9.4 Reserved Instances

Reserved Instances provide pricing benefits for eligible services in exchange for a reservation commitment.

They are not always physical server reservations.

### 9.5 Spot Instances

Spot Instances use spare AWS compute capacity at discounted prices.

AWS can interrupt Spot Instances when capacity is needed or according to applicable service conditions.

### 9.6 AWS Free Tier

AWS offers free usage benefits for eligible services and accounts under applicable terms.

Important:

- Free usage is subject to service-specific limits and eligibility.
- Some services may still generate charges.
- Data transfer, storage, public IPv4 addresses, and other components can incur costs.
- Always review current pricing before launching resources.

Official pricing:

https://aws.amazon.com/pricing/

Free Tier information:

https://aws.amazon.com/free/

## 10. AWS Billing and Cost Management

AWS provides tools to help customers understand and control cloud spending.

### AWS Billing and Cost Management

Used to review:

- Current charges.
- Invoices.
- Payment information.
- Billing preferences.
- Cost reports.

### AWS Budgets

AWS Budgets helps set cost, usage, and other supported budgets.

Users can configure alerts when spending or usage approaches defined thresholds.

### AWS Cost Explorer

Cost Explorer helps visualize, analyze, and understand AWS spending over time.

### AWS Pricing Calculator

The AWS Pricing Calculator helps estimate expected costs before deploying infrastructure.

Official website:

https://calculator.aws/

### Cost Optimization Best Practices

1. Delete unused resources.
2. Stop development instances when not required.
3. Choose appropriate instance types.
4. Monitor storage usage.
5. Set budget alerts.
6. Review data transfer costs.
7. Use suitable storage classes.
8. Review cost reports regularly.

Important: Stopping an EC2 instance does not necessarily stop all related charges. For example, attached EBS volumes and certain public IPv4 resources can continue to incur charges.

## 11. AWS Shared Responsibility Model

The Shared Responsibility Model explains how security responsibilities are divided between AWS and its customers.

### AWS Responsibility: Security OF the Cloud

AWS is responsible for securing the underlying cloud infrastructure.

Examples:

- Physical data center security.
- Physical servers.
- Hardware infrastructure.
- Networking infrastructure.
- Virtualization infrastructure.

### Customer Responsibility: Security IN the Cloud

Customers are responsible for securing their workloads and configurations according to the AWS service model.

Examples:

- Data protection.
- IAM permissions.
- Application security.
- Operating system configuration where applicable.
- Network access configuration.
- Encryption settings.
- Resource configuration.

### Example

If an organization launches an EC2 instance:

AWS manages the underlying physical infrastructure and virtualization layer.

The customer is responsible for configuring the guest operating system, installed applications, identity permissions, and network security.

For managed services such as S3, AWS manages more of the underlying infrastructure, while customers still manage data, permissions, and applicable configurations.

## 12. AWS Best Practices for Beginners

1. Enable MFA for privileged accounts.
2. Avoid using the root user for daily activities.
3. Use IAM roles and temporary credentials where possible.
4. Follow least-privilege access.
5. Never expose credentials publicly.
6. Select the correct Region.
7. Configure billing alerts and budgets.
8. Monitor resource usage.
9. Use security groups carefully.
10. Delete resources after completing labs.
11. Keep software and operating systems updated.
12. Review AWS account activity.

## 13. Practical Hands-On Labs

### Lab 1: Explore AWS Management Console

Objective: Understand the AWS Console.

Steps:

1. Open https://console.aws.amazon.com/
2. Sign in using an authorized account.
3. Explore the AWS search bar.
4. Search for EC2.
5. Explore the EC2 dashboard.
6. Search for S3.
7. Explore the S3 dashboard.
8. Search for IAM.
9. Identify the current Region selector and understand which services are global or Regional.

Expected learning:

Understand the AWS Console and how to navigate its major services.

### Lab 2: Install AWS CLI

Objective: Install and verify AWS CLI.

Steps:

1. Visit the official AWS CLI installation documentation.
2. Install AWS CLI for Windows.
3. Open PowerShell.
4. Execute:

aws --version

Expected learning:

Understand how AWS CLI is installed and verified.

### Lab 3: Explore AWS Identity

Objective: Understand the identity associated with AWS CLI credentials.

Command:

aws sts get-caller-identity

Expected output includes:

- Account ID.
- User or role identity ARN.
- Principal identifier.

This command requires configured credentials and permission to call AWS STS.

### Lab 4: Explore AWS Regions

Objective: List AWS Regions available through the EC2 API.

Command:

aws ec2 describe-regions --output table

Expected learning:

Understand AWS geographic infrastructure and Region selection.

### Lab 5: Explore AWS Pricing

Objective: Learn how AWS resources are billed.

Steps:

1. Open https://calculator.aws/
2. Select Amazon EC2.
3. Choose a sample Region.
4. Explore instance types.
5. Review storage and data transfer options.
6. Generate an estimate without launching any resources.

Expected learning:

Understand the factors that affect cloud infrastructure costs.

## 14. Important AWS Terminology

| Term | Meaning |
|---|---|
| AWS | Amazon Web Services |
| EC2 | Elastic Compute Cloud |
| S3 | Simple Storage Service |
| VPC | Virtual Private Cloud |
| IAM | Identity and Access Management |
| AZ | Availability Zone |
| AMI | Amazon Machine Image |
| EBS | Elastic Block Store |
| RDS | Relational Database Service |
| CLI | Command Line Interface |
| ARN | Amazon Resource Name |
| MFA | Multi-Factor Authentication |
| SCP | Service Control Policy |
| CloudWatch | Monitoring and observability service |
| CloudTrail | Account activity and API event logging |
| AWS Organizations | Multi-account management service |

## 15. Interview Questions and Answers

### Q1. What is AWS?

AWS is a cloud computing platform that provides services such as compute, storage, networking, databases, security, and analytics.

### Q2. What is an AWS Region?

An AWS Region is a geographic area containing AWS infrastructure and multiple Availability Zones.

### Q3. What is an Availability Zone?

An Availability Zone consists of one or more discrete data centers with independent infrastructure within an AWS Region.

### Q4. What is the difference between EC2 and S3?

EC2 provides virtual computing capacity, while S3 provides object storage.

### Q5. What is AWS Management Console?

It is a web-based interface used to create, configure, monitor, and manage AWS resources.

### Q6. What is AWS CLI?

AWS CLI is a command-line tool that allows users to interact with AWS services using terminal commands.

### Q7. What is AWS IAM?

IAM is an AWS service used to manage identities and access permissions.

### Q8. What is AWS Organizations?

AWS Organizations helps centrally manage multiple AWS accounts.

### Q9. What is an SCP?

A Service Control Policy defines the maximum permissions available to accounts within an AWS Organization. It does not grant permissions.

### Q10. What is the AWS Shared Responsibility Model?

It defines the security responsibilities shared between AWS and its customers.

### Q11. What is AWS CloudWatch?

It is a monitoring and observability service for AWS resources and applications.

### Q12. What is AWS CloudTrail?

It records AWS account activity and API events for auditing and investigation.

### Q13. What is an AWS Spot Instance?

A Spot Instance uses spare AWS compute capacity at discounted prices and can be interrupted by AWS.

### Q14. What is AWS Cost Explorer?

It helps visualize and analyze AWS spending and usage.

### Q15. What is AWS Budgets?

It helps create budgets and configure alerts for cost and usage thresholds.

### Q16. What is the difference between AWS CloudWatch and CloudTrail?

CloudWatch focuses on metrics, logs, monitoring, and alarms. CloudTrail records account activity and API events.

### Q17. Why should we enable MFA?

MFA adds an additional authentication factor and helps protect accounts against unauthorized access.

### Q18. What is an ARN?

An Amazon Resource Name uniquely identifies an AWS resource within its applicable AWS context.

### Q19. What is the AWS Free Tier?

It provides eligible free usage benefits subject to applicable account eligibility, service limits, and current terms.

### Q20. Why should we choose an AWS Region carefully?

Region selection affects latency, service availability, regulatory requirements, data residency, and costs.

## 16. Quick Revision Notes

- AWS is Amazon's cloud computing platform.
- EC2 provides virtual servers.
- S3 provides object storage.
- VPC provides logically isolated virtual networking.
- IAM manages identities and permissions.
- CloudWatch provides monitoring and observability.
- CloudTrail records account activity and API events.
- AWS Regions are geographic infrastructure areas.
- Availability Zones provide infrastructure isolation within Regions.
- AWS Organizations manages multiple AWS accounts.
- SCPs define maximum available permissions in an organization.
- AWS CLI manages services through terminal commands.
- AWS Budgets helps monitor spending against thresholds.
- Cost Explorer analyzes cloud expenditure.
- The Shared Responsibility Model divides security responsibilities.
- MFA strengthens account security.
- Never upload AWS credentials to GitHub.

## 17. Learning Summary

In this chapter, I learned the fundamentals of Amazon Web Services and its global cloud infrastructure.

I explored AWS Regions, Availability Zones, Edge Locations, and major AWS service categories, including compute, storage, networking, databases, security, and monitoring.

I also studied Amazon EC2, S3, VPC, IAM, CloudWatch, and CloudTrail.

Additionally, I learned how to navigate the AWS Management Console, understand AWS CLI, explore AWS account organization, estimate cloud costs, and apply the Shared Responsibility Model.

These concepts provide a foundation for practical AWS administration, cloud infrastructure management, and cloud security.

## 18. Official Learning Resources

1. AWS Official Website:
   https://aws.amazon.com/

2. AWS Documentation:
   https://docs.aws.amazon.com/

3. AWS Global Infrastructure:
   https://aws.amazon.com/about-aws/global-infrastructure/

4. AWS Skill Builder:
   https://skillbuilder.aws/

5. AWS CLI Documentation:
   https://docs.aws.amazon.com/cli/latest/userguide/

6. AWS Pricing Calculator:
   https://calculator.aws/

7. AWS Free Tier:
   https://aws.amazon.com/free/

8. AWS Shared Responsibility Model:
   https://aws.amazon.com/compliance/shared-responsibility-model/

9. AWS Well-Architected Framework:
   https://aws.amazon.com/architecture/well-architected/
