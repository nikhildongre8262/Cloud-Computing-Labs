# Amazon EC2 and Compute Services

## 1. Introduction to AWS Compute Services

Compute services provide the processing power required to run applications, websites, software, databases and other workloads.

In cloud computing, compute resources can be provisioned when required and scaled according to application demand.

AWS provides multiple compute services, including:

- Amazon EC2
- AWS Lambda
- Amazon ECS
- Amazon EKS
- AWS Fargate
- AWS Elastic Beanstalk
- AWS Batch

### What is Amazon EC2?

Amazon Elastic Compute Cloud (EC2) is an AWS service that provides resizable virtual servers in the cloud.

An EC2 instance is a virtual server that can run an operating system and applications.

You can use EC2 to:
- Host websites.
- Run applications.
- Configure web servers.
- Perform development and testing.
- Run backend services.
- Host business applications.
- Perform computing workloads.

### Real-world example

Suppose a company wants to host an e-commerce website.

It can launch an EC2 instance, install a web server, deploy the application and make it accessible through the internet or a private network.

The company can increase or decrease its compute capacity based on demand.

---

## 2. Important Features of Amazon EC2

Key features include:

1. Resizable compute capacity.
2. Multiple operating system options.
3. Different instance families and sizes.
4. Integration with Amazon EBS.
5. Network configuration using VPC.
6. Security through security groups and IAM roles.
7. Monitoring through Amazon CloudWatch.
8. Automated scaling through Auto Scaling.
9. Flexible pricing options.
10. Integration with load balancing services.

### Benefits of EC2

- No need to purchase physical servers.
- Faster infrastructure deployment.
- Flexible compute capacity.
- Multiple pricing options.
- Integration with other AWS services.
- Control over operating systems and software.

---

## 3. Understanding EC2 Instances

An EC2 instance is a virtual machine running on AWS infrastructure.

When launching an instance, you generally select:

- Amazon Machine Image (AMI).
- Instance type.
- Key pair.
- Network and subnet.
- Security group.
- Storage configuration.
- IAM role, if required.
- Instance purchasing option.

### Example

A small web application might use a general-purpose EC2 instance with Linux, an EBS root volume and a security group allowing the required web traffic.

### Common instance lifecycle states

| State | Meaning |
|---|---|
| Pending | Instance is starting |
| Running | Instance is operating |
| Stopping | Instance is shutting down |
| Stopped | Instance is powered off |
| Shutting-down | Instance is being terminated |
| Terminated | Instance has been deleted |

Important:
- Stopped instances can generally be started again.
- Terminated instances cannot be restarted.
- Some associated resources can continue generating charges even after an instance is stopped.

---

## 4. Amazon Machine Image (AMI)

An AMI is a template used to launch EC2 instances.

It contains information required to launch an instance, such as:
- Operating system.
- Root volume configuration.
- Software and application configuration.
- Launch permissions.
- Block device mappings.

### Examples of AMIs

- Amazon Linux.
- Ubuntu Server.
- Red Hat Enterprise Linux.
- Microsoft Windows Server.

### Why are AMIs useful?

AMIs help organizations launch multiple instances using a consistent configuration.

Example:

A company creates a custom AMI containing its web server software and required configuration. It can use that AMI to launch additional application servers.

### AMI types

- AWS-provided AMIs.
- AWS Marketplace AMIs.
- Community AMIs.
- Custom AMIs created by customers.

Always verify the publisher and security of an AMI before using it.

---

## 5. EC2 Instance Types

AWS offers different EC2 instance families for different workloads.

An instance type determines the compute resources available, including CPU, memory, storage and networking capabilities.

### Main EC2 instance families

| Family | Purpose | Example workloads |
|---|---|---|
| General purpose | Balanced CPU and memory | Web servers, application servers |
| Compute optimized | High CPU performance | Batch processing, high-performance computing |
| Memory optimized | Large memory capacity | In-memory databases, analytics |
| Storage optimized | High local storage performance | Data-intensive applications |
| Accelerated computing | GPU or specialized hardware | Machine learning, graphics processing |

### General-purpose examples

T family and M family instances are common examples.

### Compute-optimized examples

C family instances are designed for compute-intensive workloads.

### Memory-optimized examples

R and X family instances are examples of memory-focused compute options.

### Storage-optimized examples

I and D family instances are examples of storage-focused options.

### Accelerated computing examples

G and P family instances provide GPU capabilities for supported workloads.

Note: Exact availability and specifications depend on the instance generation and AWS Region.

---

## 6. EC2 Instance Naming Convention

Example:

    t3.micro

Explanation:

- t: Instance family.
- 3: Generation.
- micro: Instance size.

Another example:

    m7i.large

- m: General-purpose family.
- 7: Generation.
- i: Instance variant.
- large: Instance size.

### Common instance sizes

- nano
- micro
- small
- medium
- large
- xlarge
- 2xlarge
- 4xlarge

The exact sizes available depend on the instance family.

---

## 7. EC2 Key Pairs

A key pair is used to authenticate access to supported EC2 instances.

It consists of:
- Public key.
- Private key.

AWS stores or associates the public key with the instance configuration, while the user securely keeps the private key.

### Key pair usage

For many Linux EC2 instances, SSH authentication uses the private key.

Example:

    ssh -i my-key.pem ec2-user@PUBLIC_IP_ADDRESS

For Windows EC2 instances, the key pair is commonly used to decrypt the initial administrator password before connecting through Remote Desktop Protocol (RDP).

### Security best practices

- Keep private keys secure.
- Never upload private keys to GitHub.
- Do not share private keys.
- Restrict file permissions where supported.
- Use approved access methods.
- Remove or replace compromised credentials.

---

## 8. EC2 Security Groups

A security group is a virtual firewall that controls inbound and outbound traffic for associated resources.

Security groups are stateful.

This means response traffic for an allowed connection is automatically permitted, subject to the connection state.

### Inbound rules

Inbound rules control incoming traffic.

Examples:

| Type | Protocol | Port | Purpose |
|---|---|---|---|
| SSH | TCP | 22 | Linux remote administration |
| HTTP | TCP | 80 | Web traffic |
| HTTPS | TCP | 443 | Secure web traffic |
| RDP | TCP | 3389 | Windows remote administration |

### Outbound rules

Outbound rules control traffic leaving the associated resource.

### Important security practices

- Avoid allowing SSH from anywhere.
- Avoid allowing RDP from anywhere.
- Restrict administrative access to trusted IP ranges or approved network paths.
- Open only the required ports.
- Review rules regularly.
- Prefer private connectivity and managed access methods when appropriate.

### Security groups vs Network ACLs

| Security Group | Network ACL |
|---|---|
| Operates at resource/ENI level | Operates at subnet level |
| Stateful | Stateless |
| Supports allow rules | Supports allow and deny rules |
| Return traffic is automatically allowed for tracked connections | Return traffic must be permitted by rules in both directions |

---

## 9. EC2 Networking Basics

EC2 instances run inside an Amazon Virtual Private Cloud (VPC).

Important networking components include:

- VPC.
- Subnet.
- Private IP address.
- Public IP address.
- Elastic IP address.
- Internet Gateway.
- Route Table.
- Security Group.
- Network Interface.

### Private IP address

A private IP address is used for communication within private networks and connected networks.

### Public IP address

A public IP address allows communication over the internet when the required routing and security configuration is present.

### Elastic IP address

An Elastic IP address is a static public IPv4 address designed for dynamic cloud computing.

It can be associated and reassociated with supported resources.

Important: Public IPv4 addresses and Elastic IP addresses can incur charges. Review current AWS pricing before allocating them.

### Internet Gateway

An Internet Gateway allows communication between a VPC and the internet when routes and security rules are configured appropriately.

---

## 10. Amazon EBS (Elastic Block Store)

Amazon EBS provides block storage volumes for EC2 instances.

An EBS volume behaves like a virtual hard disk.

It can store:
- Operating system files.
- Application files.
- Databases.
- Logs.
- Other persistent data.

### Important EBS features

- Persistent block storage.
- Volume resizing for supported configurations.
- Snapshots.
- Encryption.
- Multiple volume types.

### Common EBS volume types

| Type | Description |
|---|---|
| gp3 | General-purpose SSD |
| gp2 | Previous-generation general-purpose SSD |
| io2 | Provisioned IOPS SSD |
| st1 | Throughput-optimized HDD |
| sc1 | Cold HDD |

Use the current AWS documentation to verify volume availability and performance characteristics.

### EBS snapshots

An EBS snapshot is a point-in-time backup of an EBS volume.

Benefits:
- Backup and recovery.
- Disaster recovery.
- Data migration.
- Creating volumes from snapshots.

### EBS vs Instance Store

| EBS | Instance Store |
|---|---|
| Network-attached block storage | Physically attached storage on the host |
| Designed for persistence | Ephemeral storage |
| Can persist independently of instance lifecycle when configured | Data can be lost when the instance is stopped, hibernated or terminated, depending on the event and instance type |
| Supports snapshots | No direct EBS-style snapshots |

---

## 11. EC2 Pricing Models

AWS offers different purchasing options for EC2.

### 11.1 On-Demand Instances

Pay for compute capacity based on usage without a long-term commitment.

Suitable for:
- Development.
- Testing.
- Unpredictable workloads.
- Short-term workloads.

### 11.2 Reserved Instances

Reserved Instances provide a pricing benefit in exchange for a commitment, generally for a one-year or three-year term, depending on the offering.

They are suitable for predictable workloads.

Important: Reserved Instances are a billing discount model and are not necessarily a physical reservation of a specific instance.

### 11.3 Savings Plans

Savings Plans provide discounted compute pricing in exchange for committing to a consistent amount of eligible compute usage over a one-year or three-year term.

### 11.4 Spot Instances

Spot Instances use spare AWS compute capacity at discounted prices.

They can be interrupted by AWS.

Suitable for:
- Batch jobs.
- Fault-tolerant workloads.
- Distributed processing.
- Flexible workloads.

Avoid using Spot Instances for workloads that cannot tolerate interruptions unless an appropriate recovery strategy is implemented.

### Pricing comparison

| Pricing option | Commitment | Best use |
|---|---|---|
| On-Demand | No long-term commitment | Flexible workloads |
| Reserved Instances | Term commitment | Predictable workloads |
| Savings Plans | Usage commitment | Consistent compute usage |
| Spot | Interruptible spare capacity | Fault-tolerant workloads |

---

## 12. EC2 Auto Scaling

Amazon EC2 Auto Scaling automatically adjusts the number of EC2 instances based on defined conditions and policies.

### Why use Auto Scaling?

Application traffic changes over time.

For example:
- A website receives normal traffic during the day.
- Traffic increases during a sale.
- Traffic decreases at night.

Auto Scaling can help add instances during increased demand and remove unnecessary instances when demand falls.

### Main components

1. Launch Template.
2. Auto Scaling Group.
3. Minimum capacity.
4. Desired capacity.
5. Maximum capacity.
6. Scaling policies.
7. Health checks.

### Example

Suppose an application has:
- Minimum capacity: 2 instances.
- Desired capacity: 2 instances.
- Maximum capacity: 6 instances.

When demand increases, a scaling policy may increase the number of instances up to the maximum capacity.

### Benefits

- Improved availability.
- Flexible capacity.
- Better resource utilization.
- Automatic recovery by replacing unhealthy instances when configured.

---

## 13. Elastic Load Balancing (ELB)

Elastic Load Balancing distributes incoming traffic across multiple targets, such as EC2 instances.

### Why use a load balancer?

Suppose a website runs on three EC2 instances.

Instead of sending all users directly to one server, a load balancer distributes requests across healthy targets.

### Main types of load balancers

| Load Balancer | Main purpose |
|---|---|
| Application Load Balancer (ALB) | HTTP and HTTPS application traffic |
| Network Load Balancer (NLB) | High-performance Layer 4 traffic |
| Gateway Load Balancer (GWLB) | Deploying and scaling virtual network appliances |
| Classic Load Balancer (CLB) | Previous-generation load balancing |

### Application Load Balancer

ALB operates at the application layer and supports features such as:
- Host-based routing.
- Path-based routing.
- HTTP and HTTPS traffic.
- Target groups.
- Health checks.

### Network Load Balancer

NLB operates at the transport layer and supports TCP, UDP and TLS traffic.

### Benefits of load balancing

- Distributes incoming traffic.
- Supports high availability.
- Performs health checks.
- Helps improve application scalability.
- Reduces dependency on a single application server.

---

## 14. AWS Lambda vs Amazon EC2

AWS Lambda and EC2 are both compute services, but they use different execution models.

| Feature | Amazon EC2 | AWS Lambda |
|---|---|---|
| Model | Virtual servers | Serverless functions |
| Server management | Customer manages guest OS and instance configuration | AWS manages underlying infrastructure |
| Execution | Runs continuously or as configured | Runs in response to events or invocation |
| Scaling | Configured using scaling mechanisms | Automatically scales within service limits |
| Billing | Based on selected resources and usage | Based on requests and execution duration, subject to pricing rules |
| Best use | Long-running applications and server control | Event-driven workloads |

### Example

EC2: Hosting a website with a continuously running web server.

Lambda: Running a function when a file is uploaded to an S3 bucket.

---

## 15. EC2 Monitoring with Amazon CloudWatch

Amazon CloudWatch helps monitor EC2 instances and applications.

Important metrics include:

- CPUUtilization.
- NetworkIn.
- NetworkOut.
- DiskReadBytes.
- DiskWriteBytes.
- StatusCheckFailed.

### CloudWatch Alarms

A CloudWatch alarm watches a metric and can perform configured actions when a threshold is reached.

Example:

If EC2 CPU utilization remains above a defined threshold, CloudWatch can trigger an alarm or notify an operations team through an integrated service.

### EC2 Status Checks

EC2 performs status checks to identify certain instance and system problems.

Common categories:
- System status checks.
- Instance status checks.
- Attached EBS status checks, where supported.

These help troubleshoot infrastructure and instance-level problems.

---

## 16. EC2 Troubleshooting Guide

Cloud Support and System Engineers should understand common EC2 problems.

### Problem 1: Cannot connect to Linux EC2 using SSH

Possible causes:
- Incorrect public IP address.
- Instance is not running.
- SSH port 22 is not permitted.
- Incorrect private key.
- Incorrect username.
- Routing issue.
- Network ACL restriction.

Troubleshooting:
1. Check instance state.
2. Verify the correct public or private IP.
3. Check the security group inbound rules.
4. Check subnet routing.
5. Check network ACLs.
6. Verify the SSH key and username.
7. Review instance system and network status checks.

### Problem 2: Cannot connect to Windows EC2 using RDP

Possible causes:
- Port 3389 is blocked.
- Incorrect credentials.
- Incorrect network route.
- Instance is not running.
- Windows firewall restrictions.

Troubleshooting:
1. Check the instance state.
2. Verify RDP connectivity requirements.
3. Review security group rules.
4. Check network connectivity.
5. Verify the correct administrator credentials.
6. Check Windows firewall and operating system health.

### Problem 3: Website hosted on EC2 is not accessible

Possible causes:
- Web server is stopped.
- Port 80 or 443 is blocked.
- Instance has no suitable route.
- DNS configuration is incorrect.
- Application is listening on the wrong interface or port.

Troubleshooting:
1. Check EC2 status.
2. Verify security group rules.
3. Verify route table and Internet Gateway configuration where required.
4. Check web server service status.
5. Check application logs.
6. Test connectivity locally and remotely.

### Problem 4: EC2 instance is running slowly

Possible causes:
- High CPU utilization.
- Insufficient memory.
- Disk performance limitations.
- Network bottlenecks.
- Application errors.

Troubleshooting:
1. Review CloudWatch metrics.
2. Check operating system resource usage.
3. Review disk utilization and I/O.
4. Inspect application logs.
5. Review instance sizing.
6. Consider scaling or optimization.

---

## 17. AWS CLI Commands for EC2

AWS CLI allows you to interact with AWS services from a terminal.

Check AWS CLI version:

    aws --version

Check the current identity:

    aws sts get-caller-identity

List EC2 instances:

    aws ec2 describe-instances

List instances in a specific Region:

    aws ec2 describe-instances --region ap-south-1

List available EC2 instance types in a Region:

    aws ec2 describe-instance-types --region ap-south-1

List EC2 key pairs:

    aws ec2 describe-key-pairs

List security groups:

    aws ec2 describe-security-groups

List EBS volumes:

    aws ec2 describe-volumes

List snapshots owned by your account:

    aws ec2 describe-snapshots --owner-ids self

List available Regions:

    aws ec2 describe-regions --output table

Important:
- Configure an authorized AWS CLI identity first.
- Commands require appropriate permissions.
- Output can contain infrastructure information; protect it.
- Avoid commands that create, modify or delete paid resources unless authorized.

---

## 18. Practical Hands-On Labs

Complete these labs using an authorized AWS account.

Always check current AWS pricing before creating resources. Free Tier eligibility and allowances depend on the account, service and current AWS terms.

### Lab 1: Explore the EC2 Dashboard

Objective: Understand the EC2 console.

Steps:
1. Sign in to the AWS Management Console.
2. Search for EC2.
3. Open the EC2 dashboard.
4. Explore Instances.
5. Explore AMIs.
6. Explore Instance Types.
7. Explore Key Pairs.
8. Explore Security Groups.
9. Explore Volumes and Snapshots.

Expected learning:
- EC2 console navigation.
- Compute resource management.
- Instance configuration.

### Lab 2: Launch a Linux EC2 Instance

Objective: Understand the instance launch process.

Steps:
1. Open EC2.
2. Select Launch Instance.
3. Enter a descriptive instance name.
4. Select a trusted Linux AMI.
5. Select an instance type suitable for your learning task.
6. Create or select a key pair.
7. Choose an appropriate VPC and subnet.
8. Configure a restrictive security group.
9. Review storage settings.
10. Check pricing and launch the instance only if authorized.

Expected learning:
- Instance creation.
- AMI selection.
- Instance type selection.
- Networking configuration.

### Lab 3: Connect to Linux EC2

Objective: Understand SSH access.

Steps:
1. Confirm that the instance is running.
2. Review its connection details.
3. Check the security group and network configuration.
4. Use the EC2 Instance Connect feature where supported, or SSH using the private key.
5. Verify the operating system after connecting.

Example command:

    ssh -i my-key.pem ec2-user@PUBLIC_IP_ADDRESS

The SSH username depends on the selected AMI.

Expected learning:
- SSH.
- Linux remote access.
- Key-based authentication.

### Lab 4: Install a Web Server

Objective: Understand application hosting.

On a supported Amazon Linux AMI, an example installation process is:

    sudo dnf update -y
    sudo dnf install httpd -y
    sudo systemctl enable httpd
    sudo systemctl start httpd

Create a simple test page:

    echo "Welcome to my AWS EC2 lab" | sudo tee /var/www/html/index.html

Then:
1. Verify that the web server is running.
2. Allow HTTP traffic only as needed in the security group.
3. Test the website using the instance's reachable public address.
4. Stop the web server when finished if appropriate.

Expected learning:
- Linux package installation.
- Service management.
- Web server configuration.
- Network troubleshooting.

### Lab 5: Explore Security Groups

Objective: Understand inbound and outbound traffic.

Steps:
1. Open EC2.
2. Select Security Groups.
3. Open the security group associated with your lab instance.
4. Review inbound rules.
5. Review outbound rules.
6. Identify which ports are open.
7. Understand the source and destination restrictions.

Do not open SSH or RDP to the entire internet for convenience.

### Lab 6: Explore EBS Volumes

Objective: Understand EC2 block storage.

Steps:
1. Open EC2.
2. Select Volumes.
3. Review the volume attached to your lab instance.
4. Inspect its size and type.
5. Explore the snapshot feature.
6. Review encryption settings.

Do not delete a volume or snapshot unless you understand the impact and have authorization.

### Lab 7: Explore CloudWatch Metrics

Objective: Monitor an EC2 instance.

Steps:
1. Open CloudWatch.
2. Select Metrics.
3. Find EC2 metrics.
4. Explore CPUUtilization.
5. Explore NetworkIn and NetworkOut.
6. Review available status-check metrics.
7. Understand how alarms can be configured.

Expected learning:
- Infrastructure monitoring.
- Metrics.
- Alarms.
- Performance analysis.

### Lab 8: Explore Auto Scaling and Load Balancing

Objective: Understand high availability and scaling architecture.

Steps:
1. Open EC2.
2. Explore Launch Templates.
3. Review Auto Scaling Groups.
4. Explore Load Balancers.
5. Review Target Groups and health checks.
6. Understand how an Auto Scaling Group can register instances with a load balancer.

You can perform this lab as a console architecture walkthrough without creating paid infrastructure.

### Lab 9: Clean Up Lab Resources

Objective: Avoid unnecessary AWS charges.

Steps:
1. Identify resources created for your lab.
2. Back up any required information.
3. Terminate lab instances when no longer needed.
4. Check associated EBS volumes and snapshots.
5. Review allocated Elastic IP addresses.
6. Review load balancers and Auto Scaling resources.
7. Check AWS Billing and Cost Management.

Important: Stopping an instance does not automatically remove every charge. EBS storage, public IPv4 addresses and other associated services may continue to incur charges.

---

## 19. EC2 Architecture Example

### Basic web application architecture

A simple AWS web application can use:

1. Amazon VPC for networking.
2. Public subnet for an internet-facing load balancer.
3. Private subnets for application EC2 instances.
4. Application Load Balancer to distribute requests.
5. Auto Scaling Group to manage application capacity.
6. Amazon EBS for instance block storage.
7. Amazon CloudWatch for monitoring.
8. IAM roles for secure access to AWS services.

### Request flow

    User
      |
      v
    Internet
      |
      v
    Application Load Balancer
      |
      v
    EC2 Instance 1 / EC2 Instance 2
      |
      v
    Application Services
      |
      v
    Database Service

This is a conceptual architecture. A production design also requires appropriate routing, security controls, availability planning, and database configuration.

---

## 20. Important EC2 Interview Questions and Answers

### Q1. What is Amazon EC2?

Amazon EC2 is an AWS compute service that provides resizable virtual servers in the cloud.

### Q2. What is an EC2 instance?

An EC2 instance is a virtual server running on AWS infrastructure.

### Q3. What is an AMI?

An Amazon Machine Image is a template used to launch EC2 instances.

### Q4. What is an instance type?

An instance type defines the compute resources and hardware capabilities of an EC2 instance.

### Q5. What is a key pair?

A key pair contains a public key and private key used for supported EC2 authentication methods.

### Q6. What is a security group?

A security group is a stateful virtual firewall controlling inbound and outbound traffic for associated resources.

### Q7. What is the difference between a security group and a Network ACL?

A security group is stateful and applies at the resource network interface level, while a Network ACL is stateless and applies at the subnet level.

### Q8. What is Amazon EBS?

Amazon EBS provides persistent block storage volumes for EC2 instances.

### Q9. What is an EBS snapshot?

An EBS snapshot is a point-in-time backup of an EBS volume.

### Q10. What is an Elastic IP?

An Elastic IP is a static public IPv4 address that can be associated with supported AWS resources.

### Q11. What is EC2 Auto Scaling?

It automatically adjusts the number of EC2 instances based on configured scaling policies and conditions.

### Q12. What is Elastic Load Balancing?

It distributes incoming traffic across multiple targets.

### Q13. What is the difference between ALB and NLB?

ALB handles application-layer traffic such as HTTP and HTTPS, while NLB handles transport-layer traffic such as TCP and UDP.

### Q14. What is a Spot Instance?

A Spot Instance uses spare AWS compute capacity at discounted prices and can be interrupted by AWS.

### Q15. What happens when an EC2 instance is stopped?

The instance is powered off and can generally be restarted. Some associated resources may continue to incur charges.

### Q16. What happens when an EC2 instance is terminated?

The instance is permanently deleted. The handling of attached storage depends on its deletion settings and configuration.

### Q17. What is the difference between EC2 and Lambda?

EC2 provides virtual servers, while Lambda provides event-driven serverless function execution.

### Q18. How can an EC2 instance access S3 securely?

Attach an appropriately permissioned IAM role to the EC2 instance.

### Q19. How do you troubleshoot an EC2 SSH connection failure?

Check instance state, IP address, key pair, SSH username, security group, routing, network ACL and instance health.

### Q20. How do you monitor EC2 performance?

Use Amazon CloudWatch metrics, logs where configured, alarms and operating system monitoring tools.

---

## 21. Important EC2 Terminology

| Term | Meaning |
|---|---|
| EC2 | Elastic Compute Cloud |
| AMI | Amazon Machine Image |
| EBS | Elastic Block Store |
| EIP | Elastic IP |
| SSH | Secure Shell |
| RDP | Remote Desktop Protocol |
| VPC | Virtual Private Cloud |
| SG | Security Group |
| NACL | Network Access Control List |
| ELB | Elastic Load Balancing |
| ALB | Application Load Balancer |
| NLB | Network Load Balancer |
| ASG | Auto Scaling Group |
| CPU | Central Processing Unit |
| RAM | Random Access Memory |
| IOPS | Input/Output Operations Per Second |
| EBS Snapshot | Point-in-time volume backup |

---

## 22. Revision Checklist

- [ ] Understand AWS compute services.
- [ ] Understand Amazon EC2.
- [ ] Understand EC2 instance lifecycle.
- [ ] Understand AMIs.
- [ ] Understand EC2 instance families.
- [ ] Understand instance naming.
- [ ] Understand key pairs.
- [ ] Understand security groups.
- [ ] Understand VPC and subnet basics.
- [ ] Understand Elastic IP addresses.
- [ ] Understand Amazon EBS.
- [ ] Understand EBS snapshots.
- [ ] Understand EC2 pricing options.
- [ ] Understand Auto Scaling.
- [ ] Understand Elastic Load Balancing.
- [ ] Understand ALB and NLB.
- [ ] Understand CloudWatch monitoring.
- [ ] Practice AWS CLI commands.
- [ ] Understand basic EC2 troubleshooting.
- [ ] Complete safe hands-on labs and clean up resources.

---

## 23. Final Summary

Amazon EC2 is one of the most important AWS compute services. It allows organizations to run virtual servers without purchasing and maintaining physical hardware.

Key concepts:
- EC2 provides virtual servers.
- AMIs are templates for launching instances.
- Instance types determine compute capacity.
- Key pairs support secure access.
- Security groups control network traffic.
- EBS provides persistent block storage.
- Auto Scaling adjusts instance capacity.
- Load Balancers distribute application traffic.
- CloudWatch supports infrastructure monitoring.
- IAM roles provide secure access to other AWS services.

Understanding EC2 is valuable for Cloud Support Engineers, Junior Cloud Engineers, System Administrators, Network Engineers and DevOps Engineers.

---

## 24. Official AWS Learning References

1. Amazon EC2 Documentation: https://docs.aws.amazon.com/ec2/
2. EC2 Instance Types: https://aws.amazon.com/ec2/instance-types/
3. Amazon Machine Images: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html
4. EC2 Security Groups: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html
5. Amazon EBS: https://docs.aws.amazon.com/ebs/
6. EC2 Auto Scaling: https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html
7. Elastic Load Balancing: https://docs.aws.amazon.com/elasticloadbalancing/
8. Amazon CloudWatch: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html
9. AWS CLI EC2 Reference: https://docs.aws.amazon.com/cli/latest/reference/ec2/

---

**End of File 07 — Amazon EC2 and Compute Services**
