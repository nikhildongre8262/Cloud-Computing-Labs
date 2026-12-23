# AWS IAM and Security

## 1. Introduction to AWS IAM

AWS Identity and Access Management (IAM) is a global AWS service that helps securely control access to AWS resources.

IAM allows you to decide:
- Who can access your AWS account and resources.
- Which AWS services and resources they can access.
- What actions they are allowed or denied.
- Under which conditions access is permitted.

### Example

Suppose an organization has:
- An administrator who manages AWS resources.
- A developer who works with EC2.
- A storage engineer who manages S3.
- An application running on an EC2 instance that needs access to S3.

IAM helps provide each identity with only the permissions it requires.

### Main purpose of IAM

1. Authentication
2. Authorization
3. Access control
4. Identity management
5. Security and compliance

---

## 2. Authentication vs Authorization

These are two important concepts in cloud security.

### Authentication

Authentication verifies the identity of a person or system.

It answers: **Who are you?**

Examples:
- Signing in with an AWS account.
- Entering a username and password.
- Using MFA.
- Authenticating through an identity provider.

### Authorization

Authorization determines what an authenticated identity is allowed to do.

It answers: **What are you allowed to do?**

Examples:
- Viewing EC2 instances.
- Creating an S3 bucket.
- Deleting an object.
- Managing IAM policies.

| Authentication | Authorization |
|---|---|
| Verifies identity | Checks permissions |
| Who are you? | What can you do? |
| Login and MFA | IAM policies |
| Happens before access decisions | Determines permitted actions |

---

## 3. Important IAM Components

The main IAM components are:

1. IAM Users
2. IAM Groups
3. IAM Roles
4. IAM Policies
5. IAM Identity Center

### 3.1 IAM Users

An IAM user is an identity created in an AWS account for a person or application that needs long-term credentials.

An IAM user can have:
- Console password.
- Access keys.
- Permissions through policies.
- MFA configuration.

Example:

An organization creates an IAM user named Developer01 and grants permissions to view and manage selected EC2 resources.

**Important:** For workforce access, AWS generally recommends federation through an identity provider and IAM Identity Center rather than creating individual long-term IAM users.

### 3.2 IAM Groups

An IAM group is a collection of IAM users.

Groups make permission management easier because policies can be attached to a group and inherited by its users.

Example:

A company creates:
- Developers group
- Administrators group
- Security group
- Support group

A developer who belongs to the Developers group receives the permissions assigned to that group.

Important points:
- Groups contain IAM users.
- Groups cannot contain other groups.
- IAM roles cannot be members of groups.
- Permissions assigned to a group apply to its users.

### 3.3 IAM Roles

An IAM role is an identity with permissions that can be assumed by a trusted person, application, AWS service, or another account.

Roles provide temporary security credentials.

Examples:
- An EC2 instance accessing an S3 bucket.
- A Lambda function accessing DynamoDB.
- A user accessing another AWS account.
- A federated employee accessing AWS.

**Why use IAM roles?**

Roles help avoid storing permanent access keys inside applications or servers.

Example:

An EC2 instance needs to read files from S3.

Instead of putting AWS access keys in the EC2 application, attach an IAM role to the EC2 instance with the required S3 permissions.

### 3.4 IAM Policies

An IAM policy is a document that defines permissions.

Policies specify:
- Which actions are allowed or denied.
- Which resources those actions apply to.
- Optional conditions for access.

Example:

A policy can allow a user to list objects in a particular S3 bucket but prevent deletion.

### 3.5 IAM Identity Center

AWS IAM Identity Center helps centrally manage workforce access to AWS accounts and supported applications.

It supports:
- Single sign-on (SSO).
- Centralized user access.
- Permission sets.
- Integration with external identity providers.
- Access to multiple AWS accounts.

It is useful for organizations managing many employees and AWS accounts.

---

## 4. IAM Users vs Groups vs Roles

| Feature | IAM User | IAM Group | IAM Role |
|---|---|---|---|
| Purpose | Individual identity | Collection of users | Assumable identity |
| Credentials | Can have long-term credentials | No credentials | Temporary credentials when assumed |
| Permissions | Policies | Policies for group members | Policies attached to role |
| Main use | Specific IAM identity | Organizing users | AWS services, federation, cross-account access |

### Interview point

An IAM user represents an identity, a group organizes IAM users, and a role provides permissions that a trusted identity or service can temporarily assume.

---

## 5. Types of IAM Policies

IAM policies define permissions in AWS.

Important policy types include:

### 5.1 Identity-Based Policies

These policies are attached to:
- IAM users.
- IAM groups.
- IAM roles.

They define what actions the identity can perform.

Example: Allow a developer to describe EC2 instances.

### 5.2 Resource-Based Policies

These policies are attached directly to supported AWS resources.

Examples:
- S3 bucket policies.
- SQS queue policies.
- SNS topic policies.
- AWS KMS key policies.

They define who can access the resource and what actions are permitted.

### 5.3 AWS Managed Policies

AWS creates and maintains these policies.

Example:
- ReadOnlyAccess
- AdministratorAccess
- AmazonS3ReadOnlyAccess

Managed policies can be attached to multiple identities.

Always check the permissions included in a managed policy before assigning it.

### 5.4 Customer Managed Policies

These policies are created and managed by the AWS customer.

Advantages:
- Reusable across identities.
- Customizable permissions.
- Centralized policy management.
- Version management.

### 5.5 Inline Policies

Inline policies are directly embedded in one IAM identity.

They have a one-to-one relationship with that identity.

For reusable permissions, customer managed policies are generally easier to maintain.

---

## 6. Structure of an IAM JSON Policy

IAM policies are commonly written in JSON.

Example of a read-only policy for EC2:

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "ec2:DescribeInstances"
          ],
          "Resource": "*"
        }
      ]
    }

### Explanation

| Element | Meaning |
|---|---|
| Version | Policy language version |
| Statement | Contains permission statements |
| Effect | Allow or Deny |
| Action | AWS API operations |
| Resource | Resources the statement applies to |
| Condition | Optional conditions for permission evaluation |

Important:
- The policy language version commonly used is 2012-10-17.
- Effect can be Allow or Deny.
- Action specifies an AWS operation.
- Resource specifies the target resource.
- Resource-based policies can also include Principal.
- Condition can restrict access based on specified criteria.

### Another example: S3 read access

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Action": [
            "s3:GetObject"
          ],
          "Resource": "arn:aws:s3:::example-bucket/*"
        }
      ]
    }

This policy allows reading objects from the specified bucket. It does not automatically allow listing the bucket or uploading and deleting objects.

---

## 7. Understanding IAM Policy Evaluation

AWS evaluates applicable policies to determine whether an action is allowed.

Important rules:

1. By default, access is implicitly denied.
2. An applicable explicit Deny overrides an Allow.
3. An Allow is required for access.
4. Other policy controls can limit permissions.

### Example

Suppose a user has:
- Policy A: Allow access to S3.
- Policy B: Deny access to a particular S3 bucket.

The explicit Deny takes priority for the denied bucket.

### Important policy controls

**Permissions boundaries:** Set the maximum permissions that an IAM user or role can receive through identity-based policies.

**Service Control Policies (SCPs):** In AWS Organizations, define the maximum available permissions for accounts or organizational units. SCPs do not grant permissions.

**Session policies:** Can restrict the permissions available during an assumed-role session.

Remember: An Allow in one policy does not automatically override restrictions imposed by other applicable controls.

---

## 8. Principle of Least Privilege

Least privilege is one of the most important security principles.

It means granting only the permissions required to perform a particular task.

Example:

A developer only needs to view EC2 instances.

Do not grant AdministratorAccess.

Instead, grant the required EC2 read permissions.

### Benefits

- Reduces security risks.
- Limits accidental changes.
- Reduces the impact of compromised credentials.
- Improves access management.
- Supports compliance.

### Best practices

- Avoid unnecessary administrator permissions.
- Review permissions regularly.
- Use specific actions and resources.
- Remove unused credentials.
- Use temporary credentials where possible.
- Apply conditions when appropriate.

---

## 9. Multi-Factor Authentication (MFA)

MFA adds another verification factor during authentication.

It provides an additional layer of account security beyond a password.

Common MFA methods include:
- Authenticator applications.
- Hardware security keys.
- Supported passkey-based methods.

### Why MFA is important

If a password is stolen, MFA can help prevent unauthorized access.

### AWS MFA best practices

1. Enable MFA on the AWS account root user.
2. Enable MFA for privileged identities.
3. Prefer phishing-resistant MFA methods where supported.
4. Keep recovery methods secure.
5. Do not share MFA codes with anyone.

---

## 10. AWS Root User Security

The root user is the original identity created when an AWS account is established.

It has extensive access to the account.

### Root user best practices

- Do not use the root user for everyday administration.
- Enable MFA.
- Use a strong and unique password.
- Do not create root access keys.
- Store recovery information securely.
- Use IAM roles or IAM Identity Center for routine work.
- Monitor root user activity.

The root user should be reserved for tasks that specifically require root credentials.

---

## 11. AWS Security Token Service (STS)

AWS Security Token Service (STS) provides temporary security credentials.

These credentials typically include:
- Access key ID.
- Secret access key.
- Session token.

### Common STS operations

- AssumeRole
- AssumeRoleWithSAML
- AssumeRoleWithWebIdentity
- GetSessionToken

### Example: AssumeRole

A user in Account A needs temporary access to resources in Account B.

The user assumes a role in Account B, provided the trust relationship and permissions allow it.

### Benefits of STS

- Temporary credentials.
- Reduced dependence on long-term access keys.
- Cross-account access.
- Federation support.
- Improved security.

---

## 12. IAM Access Keys and Credential Security

Access keys are used for programmatic access to AWS services.

An access key generally contains:
- Access Key ID.
- Secret Access Key.

### Security rules

- Never upload access keys to GitHub.
- Never paste secret keys into public websites.
- Do not hardcode credentials in source code.
- Do not share credentials through email or messaging applications.
- Prefer IAM roles and temporary credentials.
- Use secure credential providers.
- Remove unused access keys.
- Rotate long-term credentials when required by your security policy.

### AWS CLI credential configuration

AWS CLI supports configuration through secure credential providers.

For local development, use an appropriate AWS CLI profile or IAM Identity Center login.

Example:

    aws configure

This command can prompt for credentials and configuration. Do not put real credentials in public notes or screenshots.

For IAM Identity Center:

    aws configure sso

Then authenticate using the configured SSO profile.

---

## 13. IAM and AWS Shared Responsibility

AWS follows a shared responsibility model.

AWS is responsible for security of the cloud, while customers are responsible for security in the cloud.

### AWS responsibilities

- Physical data center security.
- Physical hardware.
- Infrastructure facilities.
- Underlying networking infrastructure.
- Security of managed cloud infrastructure.

### Customer responsibilities

- IAM users, roles and policies.
- Account credentials.
- Resource permissions.
- Data protection.
- Configuration of supported security controls.
- Operating system security for customer-managed EC2 instances.

The exact division of responsibility depends on the AWS service being used.

---

## 14. Important AWS Security Services and Tools

### 14.1 AWS CloudTrail

CloudTrail records AWS account activity and API events.

It helps answer:
- Who performed an action?
- What action was performed?
- When did it happen?
- Which resource was affected?

Example: Investigating who changed an IAM policy.

### 14.2 Amazon CloudWatch

CloudWatch monitors AWS resources and applications using metrics, logs, and alarms.

Example:
- Monitoring EC2 CPU utilization.
- Creating alarms.
- Reviewing application logs.

### 14.3 IAM Access Analyzer

IAM Access Analyzer helps identify resources that are shared with external entities and supports policy validation and analysis.

It can help identify unintended external access.

### 14.4 AWS Security Hub

Security Hub provides a centralized view of security findings and helps assess security posture across supported AWS services and standards.

### 14.5 Amazon GuardDuty

GuardDuty is a threat detection service that analyzes supported data sources to identify potentially malicious activity.

### 14.6 AWS Key Management Service (KMS)

KMS helps create and manage cryptographic keys used to protect data.

It integrates with supported AWS services for encryption and decryption operations.

### Quick comparison

| Service | Main purpose |
|---|---|
| IAM | Identity and permissions |
| CloudTrail | Account activity and API events |
| CloudWatch | Monitoring, metrics and logs |
| IAM Access Analyzer | Analyze access and policies |
| Security Hub | Centralized security findings |
| GuardDuty | Threat detection |
| KMS | Cryptographic key management |

---

## 15. AWS Security Best Practices

Follow these practices when working with AWS:

1. Enable MFA for the root user.
2. Avoid daily use of root credentials.
3. Apply least privilege.
4. Prefer temporary credentials.
5. Use IAM roles for AWS workloads.
6. Avoid storing secrets in source code.
7. Never publish credentials on GitHub.
8. Review IAM policies regularly.
9. Remove unused users and access keys.
10. Use CloudTrail to monitor account activity.
11. Use CloudWatch for monitoring.
12. Use IAM Access Analyzer to review external access.
13. Encrypt sensitive data where appropriate.
14. Review security findings.
15. Use strong account and credential protection practices.

---

## 16. Practical Hands-On Labs

These exercises help build beginner-level AWS IAM and security experience.

### Lab 1: Explore the IAM Dashboard

Objective: Understand the IAM console.

Steps:
1. Sign in to the AWS Management Console using an authorized identity.
2. Search for IAM.
3. Open the IAM dashboard.
4. Explore the sections for users, groups, roles and policies.
5. Review the security recommendations.
6. Understand the account security information.

Expected learning:
- IAM console navigation.
- IAM components.
- Account security overview.

### Lab 2: Explore IAM Users and Groups

Objective: Understand user and group management.

Steps:
1. Open IAM.
2. Select Users.
3. Review the user list if your account has users.
4. Open Groups.
5. Review group membership and attached policies.
6. Do not change or remove existing identities.

Expected learning:
- User management.
- Group management.
- Permission assignment.

### Lab 3: Understand IAM Policies

Objective: Learn how IAM permissions are defined.

Steps:
1. Open IAM.
2. Select Policies.
3. Search for an AWS-managed read-only policy.
4. Open the policy.
5. Review its JSON document.
6. Identify Effect, Action and Resource.
7. Explain what the policy permits.

Expected learning:
- JSON policy structure.
- AWS-managed policies.
- Permission evaluation.

### Lab 4: Use the IAM Policy Simulator

Objective: Understand whether a policy allows or denies an action.

Steps:
1. Open the IAM Policy Simulator if available in your account.
2. Select an authorized test identity.
3. Choose an AWS service such as EC2.
4. Select an action such as DescribeInstances.
5. Evaluate the permission.
6. Review the decision and its explanation.

Expected learning:
- Permission testing.
- Allow and Deny evaluation.
- Troubleshooting access issues.

### Lab 5: Explore IAM Roles for EC2

Objective: Understand how an EC2 instance can access AWS services without embedded access keys.

Steps:
1. Open IAM Roles.
2. Review the trusted entity type for an EC2 role.
3. Inspect its attached permissions.
4. Understand how an instance profile connects a role to an EC2 instance.
5. Review the EC2 documentation for attaching an IAM role.

Do not attach or change roles on production instances without authorization.

Expected learning:
- IAM roles.
- Trust relationships.
- Temporary credentials.
- EC2 instance profiles.

### Lab 6: Review MFA Security

Objective: Understand MFA configuration.

Steps:
1. Open the AWS account security settings.
2. Review the root user MFA status if you have authorized access.
3. Review MFA options for your own identity.
4. Understand the recovery requirements.
5. Enable MFA only on an account you own or are authorized to manage.

Never disable existing MFA or change another person's security settings.

### Lab 7: Explore IAM Access Analyzer

Objective: Understand external access analysis.

Steps:
1. Open IAM Access Analyzer.
2. Review available analyzers.
3. Explore any existing findings.
4. Understand the resource and access details.
5. Learn how findings can help identify unintended external sharing.

Expected learning:
- External access.
- Security findings.
- Resource access analysis.

### Lab 8: Explore IAM Using AWS CLI

Objective: Learn basic IAM-related commands.

Check AWS CLI version:

    aws --version

Check the identity used by the CLI:

    aws sts get-caller-identity

List IAM users, if your identity has permission:

    aws iam list-users

List IAM roles:

    aws iam list-roles

Get account-level IAM summary:

    aws iam get-account-summary

Important:
- These commands require appropriate permissions.
- Do not share sensitive output publicly.
- Do not run commands that modify or delete identities unless you have authorization.

---

## 17. Common IAM Security Scenarios

### Scenario 1: Developer needs access to EC2

Requirement: A developer needs to view EC2 instances but should not modify or terminate them.

Solution: Assign the necessary read-only EC2 permissions.

### Scenario 2: EC2 needs access to S3

Requirement: An application on EC2 needs to read objects from a particular S3 bucket.

Solution:
1. Create an IAM role trusted by EC2.
2. Attach a policy allowing the required S3 read actions.
3. Attach the role to the EC2 instance.
4. Let the application use temporary role credentials.

### Scenario 3: Employee needs access to multiple AWS accounts

Requirement: Employees need controlled access to development and production accounts.

Solution: Use IAM Identity Center with suitable permission sets and account assignments.

### Scenario 4: An access key is exposed

Requirement: An AWS access key is accidentally published on GitHub.

Solution:
1. Treat the key as compromised.
2. Disable or deactivate the exposed key promptly.
3. Investigate activity using CloudTrail.
4. Replace it through an approved secure process if still required.
5. Remove the secret from the repository and its history where appropriate.
6. Review related permissions and resources.

Deleting the visible GitHub file alone does not make an exposed credential safe.

### Scenario 5: User receives AccessDenied

Possible causes:
- Missing Allow permission.
- Explicit Deny.
- Incorrect resource ARN.
- Incorrect trust relationship.
- Permissions boundary restriction.
- SCP restriction.
- Session policy restriction.
- Resource policy restriction.

Troubleshooting:
1. Identify the exact denied action.
2. Check the identity's policies.
3. Review resource policies.
4. Check applicable boundaries and organization policies.
5. Review CloudTrail events when available.
6. Use the IAM Policy Simulator where appropriate.

---

## 18. Important IAM Terminology

| Term | Meaning |
|---|---|
| IAM | Identity and Access Management |
| MFA | Multi-Factor Authentication |
| SSO | Single Sign-On |
| STS | Security Token Service |
| ARN | Amazon Resource Name |
| Principal | Identity making a request |
| Policy | Document defining permissions |
| Role | Assumable identity with permissions |
| Trust policy | Defines who can assume a role |
| Access key | Credential for programmatic access |
| Least privilege | Minimum permissions required |
| SCP | Service Control Policy |
| Permissions boundary | Maximum permissions for a user or role |
| Federation | Using an external identity system for access |
| Session token | Part of temporary security credentials |

---

## 19. AWS IAM Interview Questions and Answers

### Q1. What is AWS IAM?

AWS IAM is a service that manages identities and controls access to AWS resources.

### Q2. What are the main components of IAM?

IAM users, groups, roles and policies are core IAM components.

### Q3. What is an IAM user?

An IAM user is an identity in an AWS account that can be assigned permissions and, where needed, long-term credentials.

### Q4. What is an IAM group?

An IAM group is a collection of IAM users used to manage permissions collectively.

### Q5. What is an IAM role?

An IAM role is an identity with permissions that can be assumed by a trusted entity and provides temporary credentials.

### Q6. What is an IAM policy?

An IAM policy is a JSON document that defines permissions for AWS identities or resources.

### Q7. What is the principle of least privilege?

It means granting only the permissions needed to complete a specific task.

### Q8. What is MFA?

MFA is an additional authentication factor that helps protect accounts beyond passwords.

### Q9. Why should we avoid using the root user regularly?

The root user has extensive account privileges. Using it for everyday activities increases the impact of credential compromise or accidental changes.

### Q10. What is AWS STS?

AWS Security Token Service provides temporary security credentials for authorized access.

### Q11. What is the difference between an IAM user and an IAM role?

An IAM user can have long-term credentials, while a role is assumed by a trusted entity and provides temporary credentials.

### Q12. What is an identity-based policy?

A policy attached to an IAM user, group or role that defines the identity's permissions.

### Q13. What is a resource-based policy?

A policy attached to a supported AWS resource that defines which principals can access it and what they can do.

### Q14. What is an explicit Deny?

An explicit Deny is a policy statement that specifically denies an action and overrides an applicable Allow.

### Q15. What is an SCP?

A Service Control Policy defines the maximum permissions available to accounts or organizational units in AWS Organizations. It does not grant permissions.

### Q16. What is IAM Identity Center?

It is a service for centrally managing workforce access to AWS accounts and supported applications.

### Q17. What is the purpose of CloudTrail?

CloudTrail records AWS account activity and API events for auditing and investigation.

### Q18. What is IAM Access Analyzer?

It helps identify external access to resources and analyze access policies.

### Q19. Why should access keys not be uploaded to GitHub?

Exposed access keys can allow unauthorized access to AWS resources and may lead to data exposure or financial loss.

### Q20. How can an EC2 instance access S3 securely?

Attach an appropriately permissioned IAM role to the EC2 instance and use temporary role credentials.

---

## 20. Revision Checklist

Use this checklist to check your understanding:

- [ ] Understand AWS IAM.
- [ ] Understand authentication and authorization.
- [ ] Understand IAM users.
- [ ] Understand IAM groups.
- [ ] Understand IAM roles.
- [ ] Understand IAM policies.
- [ ] Understand identity-based and resource-based policies.
- [ ] Understand policy JSON structure.
- [ ] Understand explicit Deny and implicit Deny.
- [ ] Understand least privilege.
- [ ] Understand MFA.
- [ ] Understand root user security.
- [ ] Understand STS.
- [ ] Understand access key protection.
- [ ] Understand IAM Identity Center.
- [ ] Understand CloudTrail and CloudWatch.
- [ ] Understand IAM Access Analyzer.
- [ ] Complete the practical exercises safely.

---

## 21. Final Summary

AWS IAM is an essential part of AWS security. It manages identities and permissions and helps ensure that only authorized people, applications and services can access AWS resources.

Important concepts to remember:

- IAM controls access to AWS resources.
- Authentication verifies identity.
- Authorization determines permissions.
- Users represent identities.
- Groups organize IAM users.
- Roles provide temporary credentials to trusted entities.
- Policies define permissions.
- Least privilege reduces security risks.
- MFA adds an additional authentication factor.
- STS provides temporary credentials.
- CloudTrail records account activity.
- IAM Access Analyzer helps identify unintended external access.

Understanding IAM is important for Cloud Support Engineers, Cloud Engineers, System Administrators, DevOps Engineers and Cybersecurity professionals.

---

## 22. Official AWS Learning References

1. AWS IAM Documentation: https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html
2. IAM Best Practices: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
3. IAM Policies: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html
4. IAM Roles: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
5. AWS STS: https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html
6. IAM Identity Center: https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html
7. AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
8. IAM Access Analyzer: https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
9. AWS Security Best Practices: https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html

---

**End of File 06 — AWS IAM and Security**
