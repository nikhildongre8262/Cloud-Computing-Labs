# 03 - Cloud Deployment Models

## 1. Introduction to Cloud Deployment Models

Cloud deployment models describe how cloud infrastructure is owned, managed, accessed, and made available to users or organizations.

They help organizations decide where their applications, databases, storage, and computing resources should run.

The choice of deployment model depends on several factors:

- Security requirements
- Business requirements
- Infrastructure costs
- Scalability
- Regulatory compliance
- Data privacy
- Performance
- Infrastructure management

According to the NIST cloud computing definition, there are four major cloud deployment models:

1. Public Cloud
2. Private Cloud
3. Hybrid Cloud
4. Community Cloud

## 2. Public Cloud

### What is Public Cloud?

Public cloud is a cloud deployment model in which computing resources are provided by a third-party cloud service provider over the internet.

The infrastructure is operated by the cloud provider and its services are made available to multiple customers.

Customers generally share the provider's underlying physical infrastructure while maintaining logically separated resources and access controls.

### Main Characteristics

- Infrastructure managed by a cloud provider.
- Resources accessed over the internet or supported private connections.
- Multiple customers use the provider's infrastructure.
- Flexible resource provisioning.
- Usage-based pricing options.
- Global infrastructure availability.
- Reduced need to purchase physical servers.

### Examples of Public Cloud Providers

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)
- Oracle Cloud Infrastructure (OCI)

### AWS Services Used in Public Cloud

- Amazon EC2 - Virtual computing.
- Amazon S3 - Object storage.
- Amazon RDS - Managed databases.
- Amazon VPC - Isolated virtual networking.
- AWS Lambda - Serverless computing.

### Real-World Example

An e-commerce company wants to host its online shopping website.

Instead of purchasing physical servers, it uses AWS EC2 for application hosting, Amazon S3 for storing product images, and Amazon RDS for database management.

The company can increase or decrease resources based on customer traffic.

This is an example of public cloud deployment.

### Advantages

1. Lower initial infrastructure investment.
2. Flexible scalability.
3. Global availability.
4. Reduced hardware maintenance.
5. Access to managed services.
6. Faster infrastructure deployment.

### Disadvantages

1. Dependence on the cloud provider.
2. Ongoing operational costs.
3. Internet or network connectivity requirements.
4. Potential compliance and data residency concerns.
5. Less direct control over physical infrastructure.

### Common Use Cases

- Website hosting.
- Mobile application backends.
- Development and testing environments.
- Data backup.
- Application deployment.
- Analytics workloads.

## 3. Private Cloud

### What is Private Cloud?

Private cloud is a cloud deployment model in which cloud infrastructure is dedicated to a single organization.

The infrastructure can be operated by the organization itself or by a third-party service provider.

It can be located within the organization's premises or hosted externally.

Unlike public cloud infrastructure, private cloud resources are not shared with unrelated organizations as a multi-tenant cloud environment.

### Main Characteristics

- Dedicated infrastructure for one organization.
- Greater control over infrastructure configuration.
- Custom security policies.
- Greater control over data placement.
- Can be hosted on-premises or externally.
- Requires infrastructure administration and maintenance.

### Technologies Used in Private Cloud

- VMware Cloud Foundation.
- OpenStack.
- Microsoft Azure Local.
- Private virtualization infrastructure.

### Real-World Example

A bank wants to host sensitive internal applications and financial systems on infrastructure dedicated to the organization.

It builds a private cloud using its own data center infrastructure and applies internal security and access-control policies.

This is an example of private cloud deployment.

### Advantages

1. Greater control over infrastructure.
2. Custom security configurations.
3. Greater control over data location.
4. Can support specific regulatory requirements.
5. Dedicated resources for the organization.

### Disadvantages

1. High initial investment.
2. Infrastructure maintenance responsibilities.
3. Need for skilled IT administrators.
4. Scaling may require additional infrastructure.
5. Hardware lifecycle management.

### Common Use Cases

- Banking infrastructure.
- Government applications.
- Sensitive enterprise workloads.
- Internal business applications.
- Organizations with specific regulatory requirements.

## 4. Hybrid Cloud

### What is Hybrid Cloud?

Hybrid cloud is a deployment model that combines two or more distinct cloud infrastructures, such as private cloud and public cloud, connected to enable data or application portability.

Organizations use hybrid cloud to combine the control of private infrastructure with the flexibility and scalability of public cloud services.

### Main Characteristics

- Combines private and public cloud environments.
- Supports integration between different infrastructures.
- Allows workloads to run in different environments.
- Can support disaster recovery.
- Offers workload placement flexibility.
- Requires secure connectivity and integration.

### Technologies Used in Hybrid Cloud

- AWS Direct Connect.
- AWS Site-to-Site VPN.
- Azure Arc.
- Google Distributed Cloud.
- Hybrid cloud management platforms.

### Real-World Example

A bank maintains sensitive customer databases in its private infrastructure.

However, it uses public cloud resources for website hosting, application development, and additional computing capacity.

Secure connectivity connects the environments.

This is an example of hybrid cloud deployment.

### Advantages

1. Flexible workload placement.
2. Combines private and public infrastructure.
3. Supports gradual cloud migration.
4. Can support disaster recovery strategies.
5. Allows organizations to retain selected on-premises systems.

### Disadvantages

1. Complex infrastructure management.
2. Requires secure network connectivity.
3. Integration can be challenging.
4. Monitoring across environments can be complicated.
5. Requires skilled cloud and infrastructure professionals.

### Common Use Cases

- Banking systems.
- Enterprise application migration.
- Disaster recovery.
- Sensitive data processing.
- Organizations with existing data centers.

## 5. Community Cloud

### What is Community Cloud?

Community cloud is a deployment model in which cloud infrastructure is shared by multiple organizations that have common requirements.

These requirements may include security, compliance, operational policies, or business objectives.

The infrastructure can be managed by one or more participating organizations, a third-party provider, or a combination of them.

### Main Characteristics

- Shared by organizations with common interests.
- Supports common security and compliance requirements.
- Infrastructure costs may be shared.
- Can be managed internally or externally.
- Designed for a specific organizational community.

### Real-World Example

Several government departments need a shared cloud environment to manage public-sector applications and information.

They use a community cloud that follows common security and governance policies.

This is an example of community cloud deployment.

### Advantages

1. Shared infrastructure costs.
2. Common security and compliance policies.
3. Collaboration between organizations.
4. Dedicated environment for a particular community.

### Disadvantages

1. Complex governance.
2. Coordination between organizations.
3. Shared infrastructure management.
4. May have less flexibility than a public cloud.

### Common Use Cases

- Government departments.
- Healthcare organizations.
- Educational institutions.
- Research organizations.
- Industry-specific communities.

## 6. Comparison of Cloud Deployment Models

| Feature | Public | Private | Hybrid | Community |
|---|---|---|---|---|
| Ownership | Provider or provider arrangements | Single organization or contracted operator | Multiple environments | Participating community or provider |
| Access | Multiple customers | One organization | Controlled across environments | Community members |
| Infrastructure | Provider infrastructure | Dedicated infrastructure | Combined environments | Shared community infrastructure |
| Initial cost | Usually lower | Usually higher | Varies | Shared among participants |
| Scalability | High | Depends on capacity | High across connected environments | Depends on capacity |
| Control | Less physical control | Greater control | Varies | Shared governance |
| Management | Provider-led | Organization or operator | Shared responsibilities | Community or operator |

## 7. Public Cloud vs Private Cloud

### Public Cloud

- Infrastructure is provided by a cloud provider.
- Multiple customers use the provider's infrastructure.
- Resources can be provisioned quickly.
- Physical infrastructure is managed by the provider.

### Private Cloud

- Infrastructure is dedicated to one organization.
- Greater infrastructure customization is possible.
- Organization or contracted operator manages the environment.
- Infrastructure costs and operational responsibilities may be higher.

Important: Public cloud does not automatically mean insecure, and private cloud does not automatically mean secure. Security depends on architecture, configuration, access controls, monitoring, and operational practices.

## 8. Cloud Deployment Models and AWS

AWS primarily provides public cloud services, but its services can also support hybrid and dedicated infrastructure architectures.

### AWS Public Cloud Examples

- Amazon EC2
- Amazon S3
- Amazon RDS
- AWS Lambda

### AWS Hybrid Cloud Examples

- AWS Direct Connect
- AWS Site-to-Site VPN
- AWS Outposts

### Important AWS Concept: Amazon VPC

Amazon Virtual Private Cloud (VPC) allows users to create a logically isolated virtual network within AWS.

A VPC can contain:

- Public subnets.
- Private subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Security groups.
- Network ACLs.

Important distinction:

An Amazon VPC is a logically isolated virtual network within AWS. It is not the same thing as a private cloud deployment model.

## 9. Factors to Consider When Selecting a Deployment Model

Organizations should evaluate the following:

### 1. Security

Does the organization need specific infrastructure isolation, security controls, or data-handling requirements?

### 2. Cost

Can the organization afford infrastructure purchases, maintenance, and ongoing cloud expenses?

### 3. Scalability

Does the application require resources that can grow or shrink based on demand?

### 4. Compliance

Are there regulatory, contractual, or data residency requirements?

### 5. Performance

Does the application require low latency or specific network connectivity?

### 6. Management

Does the organization have the technical team to operate its infrastructure?

## 10. Practical Scenarios

Choose the most suitable cloud deployment model for each scenario.

### Scenario 1: E-commerce Company

An online shopping company needs scalable website hosting and flexible computing resources.

Suggested model: Public Cloud.

### Scenario 2: Banking Organization

A bank wants dedicated infrastructure for selected sensitive internal workloads.

Suggested model: Private Cloud.

### Scenario 3: Large Enterprise

An organization wants to retain selected internal systems while migrating other applications to AWS.

Suggested model: Hybrid Cloud.

### Scenario 4: Government Departments

Several departments want to share infrastructure while following common security and governance requirements.

Suggested model: Community Cloud.

## 11. Hands-On Learning Exercise

### Exercise 1: Understand Public Cloud

1. Visit https://aws.amazon.com/
2. Explore the AWS service categories.
3. Identify three compute services.
4. Identify three storage services.
5. Identify three networking services.

### Exercise 2: Explore AWS Global Infrastructure

1. Visit https://aws.amazon.com/about-aws/global-infrastructure/
2. Understand AWS Regions.
3. Understand Availability Zones.
4. Understand how AWS distributes infrastructure geographically.

### Exercise 3: Architecture Understanding

Draw a basic hybrid cloud architecture containing:

- On-premises data center.
- AWS VPC.
- Public subnet.
- Private subnet.
- Secure connection between environments.

You can use draw.io: https://app.diagrams.net/

Note: These exercises can be completed without launching paid AWS resources.

## 12. Interview Questions and Answers

### Q1. What are cloud deployment models?

Cloud deployment models describe how cloud infrastructure is owned, managed, accessed, and shared.

### Q2. Name the four cloud deployment models.

Public Cloud, Private Cloud, Hybrid Cloud, and Community Cloud.

### Q3. What is public cloud?

Public cloud provides computing services through a third-party cloud provider to multiple customers using shared underlying infrastructure.

### Q4. What is private cloud?

Private cloud is cloud infrastructure dedicated to a single organization.

### Q5. What is hybrid cloud?

Hybrid cloud combines distinct cloud infrastructures, such as private and public environments, connected to support data or application portability.

### Q6. What is community cloud?

Community cloud is shared infrastructure for organizations with common requirements.

### Q7. Which deployment model is commonly used for scalable web hosting?

Public cloud is commonly used for scalable web hosting.

### Q8. What are the advantages of hybrid cloud?

It provides workload flexibility, supports cloud migration, and allows organizations to retain selected on-premises systems.

### Q9. Is Amazon VPC a private cloud?

No. Amazon VPC is a logically isolated virtual network within AWS public cloud infrastructure.

### Q10. Does private cloud always provide better security than public cloud?

No. Security depends on configuration, architecture, identity management, monitoring, and operational practices.

### Q11. What is AWS Outposts?

AWS Outposts is a family of managed services that brings AWS infrastructure and services to supported on-premises or edge locations.

### Q12. What is the main difference between hybrid cloud and community cloud?

Hybrid cloud combines distinct cloud environments, whereas community cloud is shared by organizations with common requirements.

## 13. Quick Revision Notes

| Term | Meaning |
|---|---|
| Public Cloud | Cloud infrastructure provided to multiple customers |
| Private Cloud | Cloud infrastructure dedicated to one organization |
| Hybrid Cloud | Combination of distinct cloud infrastructures |
| Community Cloud | Infrastructure shared by organizations with common requirements |
| AWS VPC | Logically isolated virtual network in AWS |
| AWS Outposts | AWS infrastructure and services at supported on-premises locations |
| AWS Direct Connect | Dedicated network connection to AWS |
| AWS Site-to-Site VPN | Encrypted network connection between networks and AWS |

## 14. Key Takeaways

- There are four major cloud deployment models.
- Public cloud offers provider-managed infrastructure and flexible resource provisioning.
- Private cloud provides dedicated infrastructure for one organization.
- Hybrid cloud connects different cloud environments.
- Community cloud supports organizations with shared requirements.
- AWS provides services that support public and hybrid cloud architectures.
- Deployment model selection depends on security, cost, compliance, scalability, and business needs.

## 15. My Learning Summary

In this chapter, I learned about the four major cloud deployment models: Public, Private, Hybrid, and Community Cloud.

I understood how organizations choose cloud infrastructure based on security requirements, costs, scalability, compliance, and business objectives.

I also explored AWS services such as Amazon VPC, AWS Direct Connect, AWS Site-to-Site VPN, and AWS Outposts.

## References

1. AWS Cloud Computing: https://aws.amazon.com/what-is-cloud-computing/
2. AWS Global Infrastructure: https://aws.amazon.com/about-aws/global-infrastructure/
3. AWS Outposts: https://aws.amazon.com/outposts/
4. AWS VPC Documentation: https://docs.aws.amazon.com/vpc/
5. NIST Cloud Computing: https://www.nist.gov/publications/nist-definition-cloud-computing
