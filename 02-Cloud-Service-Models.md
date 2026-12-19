# 02 - Cloud Service Models

## 1. Introduction

Cloud service models describe how cloud computing resources and services are delivered to users.

There are three major cloud service models:

1. IaaS - Infrastructure as a Service
2. PaaS - Platform as a Service
3. SaaS - Software as a Service

Each model provides a different level of control and management.

## 2. Infrastructure as a Service (IaaS)

### What is IaaS?

IaaS provides virtualized computing infrastructure over the internet.

Users can rent virtual machines, storage, networking, and other infrastructure resources instead of purchasing physical hardware.

### Features

- Virtual machines
- Networking infrastructure
- Storage resources
- Flexible resource scaling
- Pay-as-you-go pricing options
- Greater control over the operating system and applications

### Examples

- AWS EC2
- Azure Virtual Machines
- Google Compute Engine

### Real-World Example

A company wants to host its website but does not want to purchase physical servers.

It creates an Amazon EC2 virtual machine, installs Linux, configures a web server, and hosts the application.

This is an example of IaaS.

## 3. Platform as a Service (PaaS)

### What is PaaS?

PaaS provides a managed platform that allows developers to build, test, deploy, and manage applications without managing the underlying infrastructure.

The cloud provider manages the infrastructure and much of the platform environment.

### Features

- Application development environment
- Managed runtime
- Deployment tools
- Infrastructure management by provider
- Simplified application development

### Examples

- AWS Elastic Beanstalk
- Google App Engine
- Azure App Service

### Real-World Example

A developer wants to deploy a Python web application without manually configuring servers and operating systems.

The developer uses AWS Elastic Beanstalk to deploy and manage the application environment.

This is an example of PaaS.

## 4. Software as a Service (SaaS)

### What is SaaS?

SaaS delivers ready-to-use software applications over the internet.

Users can access applications through a web browser or application without installing and maintaining the underlying infrastructure.

### Features

- Ready-to-use software
- Browser-based access
- Provider-managed infrastructure and application
- Subscription-based or usage-based pricing
- Automatic software updates

### Examples

- Gmail
- Microsoft 365
- Salesforce
- Dropbox

### Real-World Example

A company uses Salesforce to manage customer relationships, sales activities, and customer information without developing its own CRM software.

This is an example of SaaS.

## 5. Difference Between IaaS, PaaS and SaaS

| Feature | IaaS | PaaS | SaaS |
|---|---|---|---|
| Full form | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Provides | Infrastructure | Application platform | Ready-to-use software |
| User control | High | Medium | Low |
| Main users | IT administrators | Developers | End users |
| Management effort | Higher | Medium | Lower |
| Example | AWS EC2 | AWS Elastic Beanstalk | Salesforce |

## 6. Responsibility in Cloud Service Models

The responsibility shared between the provider and customer differs by service model.

### IaaS
- Provider manages physical infrastructure and virtualization.
- Customer manages operating system, applications, data, and access configuration.

### PaaS
- Provider manages infrastructure, operating system, and runtime platform.
- Customer manages applications, data, and access configuration.

### SaaS
- Provider manages the software and underlying infrastructure.
- Customer remains responsible for appropriate data handling, user access, and account configuration.

Note: Exact responsibilities depend on the service and provider agreement.

## 7. Easy Way to Remember

- IaaS: Rent infrastructure.
- PaaS: Rent a development platform.
- SaaS: Use ready-made software.

Example:

- IaaS: Renting a computer.
- PaaS: Getting a ready development environment.
- SaaS: Using a ready-made application.

## 8. AWS Service Examples

| AWS Service | Service Model |
|---|---|
| Amazon EC2 | IaaS |
| Amazon EBS | Infrastructure component |
| AWS Elastic Beanstalk | PaaS |
| Amazon RDS | Managed database service |
| Amazon WorkMail | SaaS-style managed application |

Note: Some AWS services do not fit neatly into only one traditional service model.

## 9. Interview Questions

1. What are cloud service models?
2. What is IaaS?
3. What is PaaS?
4. What is SaaS?
5. What is the difference between IaaS, PaaS, and SaaS?
6. Give three examples of SaaS applications.
7. Is Amazon EC2 an example of IaaS?
8. What is the main benefit of PaaS for developers?
9. Which cloud service model provides the most infrastructure control?
10. Who manages the underlying infrastructure in SaaS?

## 10. Practical Learning Exercise

Identify the correct service model for each example:

1. Hosting a Linux server using Amazon EC2.
2. Deploying an application using AWS Elastic Beanstalk.
3. Using Gmail to send emails.
4. Using Salesforce for customer management.
5. Creating a virtual machine using Azure Virtual Machines.

Try answering these questions without looking at the notes.

## 11. Learning Summary

Cloud computing has three major service models: IaaS, PaaS, and SaaS.

IaaS provides infrastructure resources, PaaS provides a managed application development platform, and SaaS provides ready-to-use software applications.

Understanding these models helps identify how cloud providers deliver computing services and how much responsibility customers retain.

## References

- https://aws.amazon.com/types-of-cloud-computing/
- https://aws.amazon.com/what-is/iaas/
- https://aws.amazon.com/what-is/paas/
- https://aws.amazon.com/what-is/saas/
- https://www.nist.gov/publications/nist-definition-cloud-computing
