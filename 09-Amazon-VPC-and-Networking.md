# Amazon VPC and AWS Networking

## 1. Introduction to AWS Networking

Networking is one of the most important components of cloud computing.

It allows computers, servers, applications and services to communicate with one another.

In AWS, networking services help organizations build secure, scalable and reliable network environments.

### Why is networking important in AWS?

Organizations use cloud networking to:

- Connect EC2 instances and applications.
- Provide secure communication between resources.
- Connect cloud infrastructure to the internet.
- Connect on-premises data centers to AWS.
- Separate public and private workloads.
- Control incoming and outgoing traffic.
- Build highly available architectures.
- Connect multiple AWS accounts and VPCs.

### Important AWS networking services

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated virtual network |
| Subnet | Network subdivision inside a VPC |
| Internet Gateway | Internet connectivity for a VPC |
| NAT Gateway | Outbound internet access for private subnet resources |
| Route Tables | Control network traffic routing |
| Security Groups | Stateful resource-level traffic filtering |
| Network ACLs | Stateless subnet-level traffic filtering |
| VPC Peering | Private connectivity between VPCs |
| Transit Gateway | Centralized network connectivity |
| VPC Endpoints | Private connectivity to supported services |
| AWS Site-to-Site VPN | Encrypted connection over the internet |
| AWS Direct Connect | Dedicated network connection to AWS |
| Route 53 | DNS and domain management |

---

## 2. What is Amazon VPC?

Amazon Virtual Private Cloud (VPC) is a logically isolated virtual network in AWS.

It allows you to launch AWS resources, such as EC2 instances, inside a network environment that you control.

You can configure:

- IP address ranges.
- Subnets.
- Route tables.
- Network gateways.
- Security groups.
- Network ACLs.
- Network connectivity.

### Real-world example

Suppose a company wants to deploy an application in AWS.

It creates a VPC with:

- A public subnet for an internet-facing load balancer.
- Private subnets for application servers.
- Private subnets for databases.
- Security groups to control communication.
- Route tables to direct network traffic.

This provides network isolation and controlled connectivity.

### Important VPC characteristics

1. A VPC belongs to one AWS Region.
2. A VPC can span multiple Availability Zones in that Region.
3. A VPC has an IPv4 CIDR block and can optionally have IPv6 addressing.
4. A VPC contains one or more subnets.
5. Resources in a VPC communicate according to routing and security configuration.
6. VPCs are logically isolated from other VPCs by default.

---

## 3. Default VPC vs Custom VPC

AWS can provide a default VPC in supported Regions.

### Default VPC

A default VPC is created automatically for an AWS account in a Region where one is available.

It generally includes:

- A default IPv4 CIDR block.
- Default subnets in Availability Zones.
- An Internet Gateway.
- A main route table.
- Default network configuration.

It makes it easier for beginners to launch instances quickly.

### Custom VPC

A custom VPC is created and configured according to an organization's requirements.

You choose:

- IPv4 and IPv6 address ranges.
- Subnets.
- Route tables.
- Gateways.
- Network security.
- Connectivity options.

### Comparison

| Default VPC | Custom VPC |
|---|---|
| Created automatically where available | Created by the customer |
| Preconfigured networking | Configurable networking |
| Useful for quick experiments | Useful for tailored architectures |
| Uses default networking components | Designed around workload requirements |

For production environments, network design should be planned carefully rather than relying on default settings.

---

## 4. Understanding CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

CIDR notation represents an IP address range using an IP address and a prefix length.

Example:

    10.0.0.0/16

Explanation:

- 10.0.0.0 is the network address.
- /16 represents the network prefix length.
- The remaining bits represent host address space.

### IPv4 address structure

An IPv4 address contains 32 bits.

Example:

    192.168.1.10

It consists of four octets, each containing 8 bits.

Each octet has a value from 0 to 255.

### Common CIDR ranges

| CIDR | Total IPv4 addresses |
|---|---:|
| /16 | 65,536 |
| /20 | 4,096 |
| /24 | 256 |
| /25 | 128 |
| /26 | 64 |
| /27 | 32 |
| /28 | 16 |

These counts include all addresses in the CIDR block.

### AWS subnet reserved addresses

For an IPv4 subnet, AWS reserves five IP addresses:

1. Network address.
2. VPC router address.
3. DNS address.
4. Reserved for future use.
5. Last address in the subnet range.

Therefore, the number of usable IPv4 addresses is generally:

    Usable addresses = Total addresses - 5

Example:

For a /24 subnet:

    Total addresses = 256
    Reserved addresses = 5
    Usable addresses = 251

### Example VPC design

Suppose the VPC uses:

    10.0.0.0/16

It can be divided into smaller subnets:

    Public Subnet A:  10.0.1.0/24
    Public Subnet B:  10.0.2.0/24

    Private App A:    10.0.11.0/24
    Private App B:    10.0.12.0/24

    Private DB A:     10.0.21.0/24
    Private DB B:     10.0.22.0/24

These subnet ranges do not overlap and are contained within the VPC CIDR.

### Important CIDR rules

- Subnet CIDR ranges must be inside the VPC address range.
- Subnets in the same VPC cannot have overlapping IPv4 CIDR blocks.
- Plan sufficient address space for future growth.
- Avoid conflicts with on-premises network ranges when planning hybrid connectivity.
- AWS imposes supported CIDR size limits; check current VPC quotas and documentation.

---

## 5. Public Subnets and Private Subnets

A subnet is a range of IP addresses inside a VPC.

Subnets are created within a single Availability Zone.

There are two common subnet designs.

### 5.1 Public Subnet

A public subnet has a route to an Internet Gateway for IPv4 internet connectivity.

Example resources:

- Internet-facing load balancers.
- Public web servers when required.
- NAT Gateways.
- Bastion hosts, when used.

A resource also needs suitable addressing and security configuration to communicate directly with the internet.

### 5.2 Private Subnet

A private subnet does not have a direct route to an Internet Gateway for general IPv4 internet access.

Example resources:

- Application servers.
- Database servers.
- Internal services.
- Private workloads.

A private subnet can use a NAT Gateway for outbound IPv4 internet connectivity, or VPC endpoints for private access to supported AWS services.

### Comparison

| Public Subnet | Private Subnet |
|---|---|
| Route to Internet Gateway | No direct general internet route |
| Can host internet-facing resources | Commonly hosts internal resources |
| May contain a NAT Gateway | May route outbound traffic through NAT |
| Public IP may be assigned to instances | Usually uses private IP addressing |

Important: A subnet is not public merely because its name contains the word public. Its route table determines whether it has a route to an Internet Gateway.

---

## 6. Availability Zones and Subnets

An Availability Zone (AZ) is an isolated location within an AWS Region.

A subnet belongs to one Availability Zone.

A VPC can contain subnets in multiple Availability Zones.

### Example

A VPC in an AWS Region can have:

    Availability Zone A
      - Public Subnet A
      - Private Application Subnet A
      - Private Database Subnet A

    Availability Zone B
      - Public Subnet B
      - Private Application Subnet B
      - Private Database Subnet B

### Why use multiple Availability Zones?

- Improved availability.
- Better fault isolation.
- Support for highly available architectures.
- Workload distribution.
- Resilience against an Availability Zone disruption.

### Important distinction

- Region: A separate geographic AWS area.
- Availability Zone: An isolated location within a Region.
- Subnet: An IP address range inside one Availability Zone.
- VPC: A virtual network that can span multiple Availability Zones in one Region.

---

## 7. Route Tables

A route table contains rules that determine where network traffic is directed.

Each route includes:

- Destination CIDR.
- Target.

### Example route table

| Destination | Target | Purpose |
|---|---|---|
| 10.0.0.0/16 | local | Internal VPC traffic |
| 0.0.0.0/0 | Internet Gateway | IPv4 internet route |

### Local Route

Every VPC route table includes a local route for communication within the VPC's address ranges.

Example:

    10.0.0.0/16 -> local

This enables routing between subnets in the VPC, subject to security controls.

### Default Route

A default route is commonly written as:

    0.0.0.0/0

It matches IPv4 destinations not covered by a more specific route.

For an internet-connected public subnet:

    0.0.0.0/0 -> Internet Gateway

For a private subnet using a NAT Gateway:

    0.0.0.0/0 -> NAT Gateway

### Route Table Association

A subnet is associated with a route table.

The routes in that table determine how traffic from resources in that subnet is directed.

### Main Route Table

Every VPC has a main route table.

A subnet without an explicit route table association uses the VPC's main route table.

---

## 8. Internet Gateway (IGW)

An Internet Gateway is a VPC component that enables communication between a VPC and the internet.

It is horizontally scaled, redundant and highly available.

### Main purpose

- Enables internet connectivity for appropriately configured VPC resources.
- Supports inbound and outbound internet communication.
- Works with route tables and public IP addressing.

### How does it work?

For a public EC2 instance to communicate with the internet over IPv4, the network generally needs:

1. An Internet Gateway attached to the VPC.
2. A route to the Internet Gateway.
3. A public IPv4 address or Elastic IP.
4. Appropriate security group rules.
5. Appropriate Network ACL rules.
6. A running service listening on the expected port.

### Example

    EC2 Instance
         |
         v
    Public Subnet
         |
         v
    Route Table
         |
         v
    Internet Gateway
         |
         v
       Internet

Important: An Internet Gateway alone does not make every instance in a VPC publicly accessible.

---

## 9. NAT Gateway

A NAT Gateway enables resources in a private subnet to initiate outbound IPv4 connections to external networks without allowing unsolicited inbound internet connections to those resources.

NAT stands for Network Address Translation.

### Why use a NAT Gateway?

Suppose an application server is located in a private subnet.

It needs to download software updates from the internet, but it should not be directly reachable from the internet.

A NAT Gateway can provide outbound IPv4 internet access.

### NAT Gateway architecture

    Private EC2 Instance
            |
            v
      Private Route Table
            |
            v
        NAT Gateway
            |
            v
      Public Route Table
            |
            v
       Internet Gateway
            |
            v
          Internet

### Important NAT Gateway characteristics

- A public NAT Gateway is placed in a public subnet.
- It uses an Elastic IP address.
- The public subnet has a route to an Internet Gateway.
- Private subnet route tables point to the NAT Gateway.
- It supports outbound IPv4 connectivity.
- It does not allow unsolicited inbound connections to private instances.

### NAT Gateway vs Internet Gateway

| NAT Gateway | Internet Gateway |
|---|---|
| Enables outbound IPv4 access for private resources | Enables internet connectivity for a VPC |
| Used as a route target for private subnet traffic | Used as a route target for public subnet traffic |
| Uses network address translation | Provides VPC internet connectivity |
| Public NAT Gateway requires a public subnet and Elastic IP | Attached to a VPC |

### NAT Gateway vs NAT Instance

| NAT Gateway | NAT Instance |
|---|---|
| AWS managed service | EC2 instance configured for NAT |
| Managed scaling and availability within service design | Customer manages the instance |
| No operating system administration | Requires OS and network configuration |
| Preferred for most modern use cases | Used for specialized or legacy scenarios |

Important: NAT Gateways have hourly and data-processing charges. A public NAT Gateway in one Availability Zone can also introduce cross-AZ data charges and a single-AZ dependency for other AZs. Production architectures often consider NAT Gateways in multiple Availability Zones.

---

## 10. Security Groups

A security group acts as a virtual firewall for associated resources, such as EC2 network interfaces.

It controls inbound and outbound traffic.

### Important characteristics

- Stateful.
- Supports allow rules.
- No explicit deny rules.
- Associated with network interfaces and supported resources.
- Rules can specify protocols, ports, CIDR ranges or other security groups.

### Example security group rules

| Direction | Protocol | Port | Source/Destination |
|---|---|---:|---|
| Inbound | TCP | 443 | Approved client range |
| Inbound | TCP | 22 | Trusted administrator IP |
| Outbound | Required protocol | Required port | Required destination |

### Why are security groups stateful?

If an inbound connection is allowed, the response traffic for that connection is automatically permitted, even if there is no matching outbound rule for the response.

### Security group best practices

- Open only required ports.
- Avoid unrestricted SSH and RDP access.
- Use security group references where appropriate.
- Avoid unnecessary broad CIDR ranges.
- Review permissions regularly.
- Separate web, application and database security groups.

### Example three-tier security design

Web security group:
- Allow HTTPS from approved internet sources.

Application security group:
- Allow application traffic only from the web security group.

Database security group:
- Allow database traffic only from the application security group.

This reduces unnecessary network exposure.

---

## 11. Network Access Control Lists (NACLs)

A Network ACL is a subnet-level network traffic filter.

It controls inbound and outbound traffic for associated subnets.

### Important characteristics

- Stateless.
- Supports Allow and Deny rules.
- Uses numbered rules.
- Processes rules in ascending numerical order.
- The first matching rule determines the result.
- Uses a default rule when no earlier rule matches.

### Example

Inbound rules:

| Rule Number | Protocol | Port | Source | Action |
|---|---|---|---|---|
| 100 | TCP | 443 | Approved CIDR | Allow |
| 110 | TCP | 22 | Untrusted CIDR | Deny |
| * | All | All | All | Deny |

This is an illustrative example. Ensure rule ordering and subnet requirements are considered before applying changes.

### Why is NACL stateless?

For a permitted inbound connection, the return traffic must also be permitted by the outbound rules.

For example, if inbound HTTPS traffic is allowed, outbound ephemeral ports may also need to be allowed for responses.

### Security Group vs NACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Resource/network interface | Subnet |
| Stateful | Yes | No |
| Rules | Allow | Allow and Deny |
| Rule evaluation | All applicable rules | Lowest numbered matching rule |
| Return traffic | Automatically allowed for tracked connections | Must be explicitly permitted |
| Common purpose | Resource-level firewall | Subnet-level traffic filtering |

### Interview point

Security groups provide stateful resource-level filtering, while Network ACLs provide stateless subnet-level filtering.

---

## 12. Public IP and Private IP Addresses in AWS

### Private IP Address

A private IP address is used for communication within private networks.

It is commonly assigned to resources inside a VPC.

Private IP addresses are not directly routable over the public internet.

### Public IPv4 Address

A public IPv4 address can provide internet reachability when the required routing and security settings are configured.

### Elastic IP Address

An Elastic IP is a static public IPv4 address that can be associated with supported AWS resources.

It is useful when a stable public IPv4 address is required.

### Important notes

- Public IPv4 addresses can incur charges.
- Elastic IPs can incur charges depending on allocation and usage.
- Private IP addresses are generally used for internal communication.
- A public IP does not automatically bypass security groups or NACLs.

---

## 13. DNS and Amazon Route 53

DNS stands for Domain Name System.

It translates human-readable domain names into IP addresses or other DNS records.

Example:

    www.example.com

DNS helps clients locate the destination of a service.

### Amazon Route 53

Amazon Route 53 is an AWS DNS and domain registration service.

Main capabilities include:

- Domain registration.
- DNS hosting.
- Health checks.
- Routing policies.
- DNS record management.

### Common DNS record types

| Record | Purpose |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Maps a name to another DNS name |
| MX | Defines mail exchange servers |
| TXT | Stores text information |
| NS | Identifies authoritative name servers |
| PTR | Supports reverse DNS lookups |
| SRV | Identifies services and ports |

### Common Route 53 routing policies

- Simple routing.
- Weighted routing.
- Latency-based routing.
- Failover routing.
- Geolocation routing.
- Geoproximity routing.
- IP-based routing.
- Multivalue answer routing.

### DNS resolution inside a VPC

VPC DNS settings help resources resolve domain names.

Important VPC attributes include:

- enableDnsSupport.
- enableDnsHostnames.

Their configuration affects DNS resolution and hostname behavior in a VPC.

---

## 14. VPC Peering

VPC Peering connects two VPCs privately so resources can communicate using private IP addresses.

The VPCs can be in:
- The same AWS account.
- Different AWS accounts.
- The same Region.
- Different Regions, where supported.

### Example

A company has:

    VPC A: Development
    VPC B: Testing

It creates a VPC peering connection to enable private communication between selected resources.

### Requirements

1. Create a peering request.
2. Accept the request.
3. Update route tables on both sides.
4. Configure security groups and NACLs.
5. Ensure the VPC CIDR ranges do not overlap.

### Important limitations

- VPC peering is not transitive.
- Overlapping IPv4 CIDR ranges prevent normal peering connectivity.
- A peering connection does not automatically update route tables.
- DNS resolution settings may need to be configured.
- Security controls still apply.

### Non-transitive example

If:

    VPC A <-> VPC B
    VPC B <-> VPC C

VPC A cannot automatically communicate with VPC C through VPC B.

A separate connection or another network architecture is needed.

---

## 15. AWS Transit Gateway

AWS Transit Gateway acts as a centralized network hub.

It can connect multiple VPCs and supported on-premises networks through attachments.

### Why use Transit Gateway?

Suppose an organization has 20 VPCs.

Managing individual peering connections can become complicated.

Transit Gateway provides a centralized way to manage connectivity.

### Example architecture

    VPC A ----    VPC B -----    VPC C ------> Transit Gateway ----> On-premises Network
    VPC D -----/
    VPC E ----/

### Benefits

- Centralized network connectivity.
- Easier management of multiple VPCs.
- Support for hybrid connectivity.
- Network segmentation through route tables.
- Reduced complexity compared with extensive peering meshes.

### VPC Peering vs Transit Gateway

| VPC Peering | Transit Gateway |
|---|---|
| Direct connection between two VPCs | Centralized connectivity hub |
| Not transitive | Can provide transitive routing through configured attachments |
| Suitable for simpler connections | Suitable for larger network environments |
| Route configuration on each VPC | Centralized routing options |

---

## 16. VPC Endpoints

VPC endpoints allow private connectivity from a VPC to supported AWS services without requiring an Internet Gateway, NAT Gateway or VPN for that service connection.

### Why use VPC Endpoints?

Suppose an EC2 instance in a private subnet needs to access Amazon S3.

Without a suitable private endpoint, the instance may need another network path to reach the service.

An S3 VPC endpoint can provide private connectivity.

### Main types

1. Gateway Endpoint.
2. Interface Endpoint.

### 16.1 Gateway Endpoint

Gateway endpoints are supported for:

- Amazon S3.
- Amazon DynamoDB.

They are configured as route table targets.

### 16.2 Interface Endpoint

Interface endpoints use AWS PrivateLink and create network interfaces with private IP addresses in selected subnets.

They support many AWS services and endpoint services.

### Comparison

| Gateway Endpoint | Interface Endpoint |
|---|---|
| Supports S3 and DynamoDB | Supports many AWS services |
| Route-table based | Uses private network interfaces |
| No hourly endpoint charge for gateway endpoint itself | Generally has hourly and data-processing charges |
| No endpoint ENI in your subnet | Creates endpoint network interfaces |

### Benefits

- Private service connectivity.
- Reduced need for NAT-based access to supported services.
- Improved network isolation.
- Better control over service access.

Important: A VPC endpoint does not automatically grant permission to use the service. IAM and resource policies still apply.

---

## 17. AWS Site-to-Site VPN

AWS Site-to-Site VPN creates an encrypted connection between an on-premises network and an AWS network.

It commonly uses IPsec tunnels over the internet.

### Common components

- Customer Gateway.
- Virtual Private Gateway or Transit Gateway.
- VPN connection.
- IPsec tunnels.
- Routing configuration.

### Real-world example

A company has an office network and an AWS VPC.

It uses Site-to-Site VPN to securely connect the office network to AWS.

### Benefits

- Encrypted connectivity.
- Faster setup than a dedicated physical connection.
- Hybrid cloud networking.
- Support for dynamic or static routing configurations.

### Important terms

**Customer Gateway:** Represents the customer-side VPN device or software endpoint configuration in AWS.

**Virtual Private Gateway:** A VPN gateway attached to a VPC.

**Transit Gateway:** Can act as a central gateway for multiple VPC and VPN connections.

---

## 18. AWS Direct Connect

AWS Direct Connect provides a dedicated network connection between an organization's network and AWS.

It is used for private connectivity and more predictable network performance.

### Common use cases

- Large data transfers.
- Hybrid cloud architecture.
- Enterprise networking.
- Consistent network performance requirements.
- Private connectivity to AWS.

### Direct Connect vs Site-to-Site VPN

| Direct Connect | Site-to-Site VPN |
|---|---|
| Dedicated network connection | Encrypted tunnels over the internet |
| Requires connectivity provider or Direct Connect location | Uses compatible customer gateway device/software |
| Suitable for predictable network needs | Suitable for encrypted hybrid connectivity |
| Provisioning can take longer | Often faster to deploy |
| Encryption is not automatic for the underlying connection | IPsec provides encryption |

Direct Connect itself does not automatically encrypt traffic. Additional encryption, such as VPN over Direct Connect, may be used when required.

---

## 19. IPv6 Networking in AWS

IPv6 uses 128-bit addresses.

It provides a much larger address space than IPv4.

### IPv4 vs IPv6

| IPv4 | IPv6 |
|---|---|
| 32-bit address | 128-bit address |
| Example: 192.168.1.10 | Example: 2001:db8::10 |
| Uses dotted-decimal notation | Uses hexadecimal notation |
| Smaller address space | Very large address space |

### IPv6 in VPC

AWS VPC supports IPv6 configuration.

Important concepts:
- IPv6 CIDR blocks.
- IPv6 subnet addressing.
- Route table IPv6 routes.
- Egress-only Internet Gateway.
- Security group IPv6 rules.
- Dual-stack networking.

### Egress-Only Internet Gateway

An egress-only Internet Gateway allows outbound IPv6 communication from a VPC while preventing the internet from initiating IPv6 connections back to resources through that gateway.

It is conceptually similar to a NAT Gateway's outbound-only purpose, but it is specific to IPv6 and does not perform IPv6 address translation.

---

## 20. AWS Network Troubleshooting

Cloud Support and Network Engineers should understand how to troubleshoot network connectivity.

### Problem 1: EC2 instance cannot access the internet

Possible causes:

- Missing Internet Gateway.
- Incorrect route table.
- Missing public IPv4 address.
- Incorrect security group rules.
- NACL restrictions.
- DNS resolution failure.
- Incorrect subnet configuration.

Troubleshooting steps:

1. Check whether the instance is running.
2. Verify its subnet.
3. Check the associated route table.
4. Confirm the Internet Gateway is attached.
5. Verify the default route.
6. Check public IPv4 addressing.
7. Review security groups.
8. Review Network ACL rules.
9. Check DNS settings.
10. Test connectivity from the instance.

### Problem 2: Private EC2 instance cannot download updates

Possible causes:

- NAT Gateway missing.
- Incorrect private route table.
- NAT Gateway unavailable.
- NAT subnet has no Internet Gateway route.
- Security rules block traffic.
- DNS resolution problem.

Troubleshooting:

1. Check private subnet routing.
2. Verify the default route points to the NAT Gateway.
3. Check the NAT Gateway state.
4. Verify the NAT Gateway's public subnet route.
5. Check its Elastic IP configuration.
6. Review security groups and NACLs.
7. Check DNS resolution.

### Problem 3: Two EC2 instances cannot communicate

Possible causes:

- Security group restrictions.
- NACL restrictions.
- Incorrect route table.
- Incorrect IP address.
- Overlapping or incorrect network ranges.
- Host firewall rules.
- Application not listening on the required port.

Troubleshooting:

1. Confirm both instance IP addresses.
2. Check whether they are in the same VPC.
3. Check subnet routes.
4. Review source and destination security groups.
5. Review NACL rules.
6. Check operating system firewall settings.
7. Test the required application port.

### Problem 4: VPC Peering connection is active but traffic fails

Possible causes:

- Missing routes on one side.
- Incorrect CIDR ranges.
- Security group restrictions.
- NACL restrictions.
- Incorrect peering configuration.
- DNS resolution settings.

Troubleshooting:

1. Verify peering connection status.
2. Check both VPC route tables.
3. Confirm destination CIDR routes.
4. Review security groups.
5. Review NACLs.
6. Check DNS settings if name resolution is required.

### Problem 5: DNS resolution is not working

Possible causes:

- Incorrect DNS configuration.
- Incorrect DNS record.
- Resolver reachability issue.
- Application using an incorrect DNS server.
- Missing private hosted zone association.

Troubleshooting:

1. Verify the domain name.
2. Test DNS resolution.
3. Check VPC DNS support.
4. Review Route 53 records.
5. Check private hosted zone associations.
6. Review DNS resolver configuration.

### Useful Linux networking commands

Display IP configuration:

    ip addr

Display routes:

    ip route

Check connectivity:

    ping 8.8.8.8

Test DNS resolution:

    nslookup example.com

Alternative DNS tool:

    dig example.com

Test TCP connectivity:

    nc -vz example.com 443

Display listening ports:

    ss -tuln

Trace network path:

    traceroute example.com

On systems without traceroute:

    tracepath example.com

Note: Some networks block ICMP or traceroute traffic. A failed ping alone does not prove that a service is unavailable.

---

## 21. AWS Networking Monitoring and Diagnostic Tools

### 21.1 VPC Flow Logs

VPC Flow Logs capture information about IP traffic to and from network interfaces, subnets or VPCs.

They are useful for:

- Network troubleshooting.
- Security analysis.
- Traffic monitoring.
- Investigating rejected traffic.
- Understanding communication patterns.

Flow Logs are not full packet captures. They contain summarized traffic metadata.

### 21.2 Reachability Analyzer

Reachability Analyzer helps analyze whether a network path between supported source and destination components is reachable based on configuration.

It can help identify network configuration issues.

### 21.3 Network Access Analyzer

Network Access Analyzer helps identify network paths that may not meet defined network access requirements.

### 21.4 CloudWatch

CloudWatch can monitor supported networking metrics and alarms.

### 21.5 AWS Network Manager

AWS Network Manager helps monitor and manage supported global networks built using AWS networking infrastructure.

### Tool comparison

| Tool | Purpose |
|---|---|
| VPC Flow Logs | Capture IP traffic metadata |
| Reachability Analyzer | Analyze network path reachability |
| Network Access Analyzer | Analyze network access paths |
| CloudWatch | Monitor metrics and alarms |
| Network Manager | Manage and monitor supported networks |

---

## 22. AWS CLI Commands for VPC and Networking

AWS CLI can be used to inspect VPC networking resources.

### Check AWS CLI version

    aws --version

### Check current AWS identity

    aws sts get-caller-identity

### List VPCs

    aws ec2 describe-vpcs

### List subnets

    aws ec2 describe-subnets

### List route tables

    aws ec2 describe-route-tables

### List Internet Gateways

    aws ec2 describe-internet-gateways

### List NAT Gateways

    aws ec2 describe-nat-gateways

### List security groups

    aws ec2 describe-security-groups

### List Network ACLs

    aws ec2 describe-network-acls

### List VPC peering connections

    aws ec2 describe-vpc-peering-connections

### List VPC endpoints

    aws ec2 describe-vpc-endpoints

### List VPN connections

    aws ec2 describe-vpn-connections

### List network interfaces

    aws ec2 describe-network-interfaces

### List VPC Flow Logs

    aws ec2 describe-flow-logs

### Display resources in a particular Region

    aws ec2 describe-vpcs --region ap-south-1

Important:
- Configure an authorized AWS CLI identity first.
- These commands require suitable read permissions.
- Output can contain sensitive infrastructure information.
- Avoid publishing private network details or security configurations publicly.
- Do not run resource creation or deletion commands without authorization.

---

## 23. Practical Hands-On Labs

Use an authorized AWS account and review current pricing before creating resources.

Some networking components, particularly NAT Gateways, public IPv4 addresses and data transfer, can incur charges.

### Lab 1: Explore the VPC Dashboard

Objective: Understand VPC console navigation.

Steps:

1. Sign in to AWS Management Console.
2. Search for VPC.
3. Open the VPC dashboard.
4. Explore Your VPCs.
5. Explore Subnets.
6. Explore Route Tables.
7. Explore Internet Gateways.
8. Explore NAT Gateways.
9. Explore Security Groups.
10. Explore Network ACLs.

Expected learning:

- VPC navigation.
- Networking components.
- Network architecture overview.

### Lab 2: Inspect a VPC

Objective: Understand VPC configuration.

Steps:

1. Open Your VPCs.
2. Select an authorized VPC.
3. Review its IPv4 CIDR.
4. Review its IPv6 configuration if present.
5. Check DNS settings.
6. Review associated route tables.
7. Identify attached gateways.

Expected learning:

- CIDR.
- VPC attributes.
- Routing.
- Gateway configuration.

### Lab 3: Explore Public and Private Subnets

Objective: Understand subnet design.

Steps:

1. Open Subnets.
2. Select an authorized VPC.
3. Review subnet CIDR ranges.
4. Identify the Availability Zone of each subnet.
5. Check associated route tables.
6. Identify which subnets have a route to an Internet Gateway.
7. Identify which subnets have a NAT Gateway route.

Expected learning:

- Public subnet.
- Private subnet.
- Availability Zones.
- Route table association.

### Lab 4: Understand Route Tables

Objective: Learn how AWS routes traffic.

Steps:

1. Open Route Tables.
2. Select an authorized route table.
3. Review its routes.
4. Identify the local route.
5. Identify any default route.
6. Review subnet associations.
7. Explain where internet-bound traffic is directed.

Expected learning:

- Destination CIDR.
- Route targets.
- Local routing.
- Route table association.

### Lab 5: Explore Security Groups

Objective: Understand resource-level traffic control.

Steps:

1. Open Security Groups.
2. Select an authorized security group.
3. Review inbound rules.
4. Review outbound rules.
5. Identify protocol and port numbers.
6. Identify allowed CIDR ranges.
7. Understand security group references.

Expected learning:

- Stateful filtering.
- Inbound and outbound rules.
- Port security.

### Lab 6: Explore Network ACLs

Objective: Understand subnet-level traffic filtering.

Steps:

1. Open Network ACLs.
2. Select an authorized ACL.
3. Review inbound rules.
4. Review outbound rules.
5. Identify rule numbers.
6. Identify Allow and Deny actions.
7. Understand stateless behavior.

Expected learning:

- NACL rules.
- Rule order.
- Ephemeral ports.
- Stateless traffic filtering.

### Lab 7: Design a VPC on Paper

Objective: Build a basic AWS network architecture.

Design a VPC using:

    VPC CIDR: 10.0.0.0/16

    Public Subnet A: 10.0.1.0/24
    Public Subnet B: 10.0.2.0/24

    Private App A: 10.0.11.0/24
    Private App B: 10.0.12.0/24

    Private DB A: 10.0.21.0/24
    Private DB B: 10.0.22.0/24

Tasks:

1. Draw the VPC.
2. Place subnets in two Availability Zones.
3. Add an Internet Gateway.
4. Design public route tables.
5. Design private route tables.
6. Decide where NAT Gateways would be placed.
7. Design web, application and database security groups.
8. Explain how traffic flows through the architecture.

Expected learning:

- CIDR planning.
- Subnet design.
- Routing.
- Network security.
- High availability.

### Lab 8: Explore VPC Flow Logs

Objective: Understand network traffic monitoring.

Steps:

1. Open VPC.
2. Select an authorized VPC or network interface.
3. Explore Flow Logs.
4. Review available destination options.
5. Understand log fields.
6. Explore how accepted and rejected traffic can be analyzed.

Do not enable paid logging destinations without checking charges and authorization.

Expected learning:

- Traffic metadata.
- Network investigation.
- Rejected traffic analysis.

### Lab 9: Explore VPC Endpoints

Objective: Understand private AWS service connectivity.

Steps:

1. Open VPC.
2. Select Endpoints.
3. Explore endpoint types.
4. Review Gateway Endpoint support for S3 and DynamoDB.
5. Explore Interface Endpoints.
6. Understand endpoint policies and security groups.

Expected learning:

- PrivateLink.
- Gateway endpoints.
- Interface endpoints.
- Private service access.

### Lab 10: Explore VPC Peering

Objective: Understand communication between VPCs.

Steps:

1. Open VPC Peering Connections.
2. Explore the creation workflow.
3. Review requester and accepter VPCs.
4. Understand the acceptance process.
5. Review route table requirements.
6. Understand CIDR overlap restrictions.
7. Review security requirements.

You can complete this as a console walkthrough without creating a peering connection.

### Lab 11: Explore Hybrid Connectivity

Objective: Understand how on-premises infrastructure connects to AWS.

Steps:

1. Open the Site-to-Site VPN documentation.
2. Identify Customer Gateway.
3. Identify Virtual Private Gateway.
4. Understand VPN tunnels.
5. Review Transit Gateway integration.
6. Explore Direct Connect architecture.
7. Compare VPN and Direct Connect.

Expected learning:

- Hybrid networking.
- IPsec VPN.
- Dedicated connectivity.
- Enterprise architecture.

### Lab 12: Clean Up Lab Resources

Objective: Avoid unexpected AWS costs.

Steps:

1. Identify resources created for your lab.
2. Check EC2 instances and network interfaces.
3. Check NAT Gateways.
4. Check Elastic IP allocations.
5. Check VPC endpoints.
6. Check VPN and Transit Gateway resources.
7. Remove temporary resources only when safe and authorized.
8. Review AWS Billing and Cost Management.

Important: Deleting a VPC may require removing dependencies first. Do not delete shared or production networking resources.

---

## 24. Real-World AWS Three-Tier Network Architecture

A three-tier application separates an application into three logical layers.

### Tier 1: Presentation Layer

Contains web-facing components.

Examples:
- Application Load Balancer.
- Web servers, where required.

### Tier 2: Application Layer

Contains application processing resources.

Examples:
- EC2 application servers.
- Internal services.
- Containers.

### Tier 3: Database Layer

Contains data storage systems.

Examples:
- Amazon RDS.
- Amazon Aurora.
- Database servers in private subnets.

### Conceptual architecture

    Users
      |
      v
    Internet
      |
      v
    Internet Gateway
      |
      v
    Public Subnets
      |
      v
    Application Load Balancer
      |
      v
    Private Application Subnets
      |
      v
    Application EC2 Instances
      |
      v
    Private Database Subnets
      |
      v
    Database Service

### Security design

- Only the load balancer receives required public traffic.
- Application instances accept traffic from the load balancer.
- Database resources accept traffic only from the application tier.
- IAM roles control AWS service access.
- CloudWatch monitors infrastructure.
- VPC Flow Logs support network investigation.

### High availability

Deploy supported resources across multiple Availability Zones.

This helps reduce dependency on a single Availability Zone.

---

## 25. Important AWS Networking Interview Questions and Answers

### Q1. What is Amazon VPC?

Amazon VPC is a logically isolated virtual network in AWS where resources can be launched with configurable networking.

### Q2. What is a subnet?

A subnet is a range of IP addresses inside a VPC and belongs to one Availability Zone.

### Q3. What is CIDR?

CIDR stands for Classless Inter-Domain Routing. It represents an IP address range using a prefix length.

### Q4. What is the difference between public and private subnets?

A public subnet has a route to an Internet Gateway, while a private subnet does not have a direct general internet route through an Internet Gateway.

### Q5. What is a route table?

A route table contains routing rules that direct network traffic to its destination.

### Q6. What is an Internet Gateway?

An Internet Gateway enables internet communication for a VPC when addressing, routing and security settings are configured correctly.

### Q7. What is a NAT Gateway?

A NAT Gateway enables private subnet resources to initiate outbound IPv4 connections without being directly reachable through unsolicited inbound internet connections.

### Q8. What is the difference between NAT Gateway and Internet Gateway?

An Internet Gateway enables VPC internet connectivity, while a NAT Gateway provides outbound IPv4 connectivity for private subnet resources.

### Q9. What is a security group?

A security group is a stateful virtual firewall that controls traffic for associated resources.

### Q10. What is a Network ACL?

A Network ACL is a stateless subnet-level network traffic filter supporting Allow and Deny rules.

### Q11. What is the difference between security groups and NACLs?

Security groups are stateful and operate at the resource/network interface level. NACLs are stateless and operate at the subnet level.

### Q12. What is VPC Peering?

VPC Peering connects two VPCs privately using their private IP addresses.

### Q13. Is VPC Peering transitive?

No. VPC Peering does not automatically provide transitive connectivity.

### Q14. What is AWS Transit Gateway?

Transit Gateway is a centralized network hub for connecting multiple VPCs and supported on-premises networks.

### Q15. What is a VPC Endpoint?

A VPC Endpoint provides private connectivity between a VPC and supported AWS services or endpoint services.

### Q16. What is the difference between Gateway and Interface Endpoints?

Gateway endpoints use route tables and support S3 and DynamoDB. Interface endpoints use private network interfaces and AWS PrivateLink.

### Q17. What is AWS Site-to-Site VPN?

It provides encrypted connectivity between an on-premises network and AWS over IPsec tunnels.

### Q18. What is AWS Direct Connect?

It provides a dedicated network connection from an organization to AWS.

### Q19. What is VPC Flow Logs?

VPC Flow Logs capture metadata about IP traffic to and from VPC resources.

### Q20. What is Amazon Route 53?

Route 53 is an AWS DNS and domain registration service.

### Q21. What is an Egress-Only Internet Gateway?

It allows outbound IPv6 communication while preventing the internet from initiating connections back through that gateway.

### Q22. Can a VPC span multiple Availability Zones?

Yes. A VPC belongs to one Region and can contain subnets across multiple Availability Zones in that Region.

### Q23. Can two subnets in the same VPC have overlapping IPv4 CIDRs?

No. Their IPv4 CIDR ranges must not overlap.

### Q24. Why use multiple Availability Zones?

To improve availability, resilience and fault isolation.

### Q25. How do you troubleshoot an EC2 internet connectivity issue?

Check the instance, subnet, route table, Internet Gateway or NAT Gateway, IP addressing, security groups, NACLs and DNS configuration.

---

## 26. Important AWS Networking Terminology

| Term | Meaning |
|---|---|
| VPC | Virtual Private Cloud |
| CIDR | Classless Inter-Domain Routing |
| AZ | Availability Zone |
| IGW | Internet Gateway |
| NAT | Network Address Translation |
| NACL | Network Access Control List |
| SG | Security Group |
| EIP | Elastic IP |
| ENI | Elastic Network Interface |
| DNS | Domain Name System |
| VPN | Virtual Private Network |
| IPsec | Internet Protocol Security |
| DX | AWS Direct Connect |
| TGW | Transit Gateway |
| SRV | Service Record |
| VPC Peering | Private connectivity between two VPCs |
| PrivateLink | Private connectivity to supported services |
| Flow Logs | IP traffic metadata records |
| Route Table | Collection of network routing rules |

---

## 27. Revision Checklist

- [ ] Understand Amazon VPC.
- [ ] Understand default and custom VPCs.
- [ ] Understand IPv4 and IPv6.
- [ ] Understand CIDR notation.
- [ ] Calculate subnet address ranges.
- [ ] Understand public and private subnets.
- [ ] Understand Availability Zones.
- [ ] Understand route tables.
- [ ] Understand local and default routes.
- [ ] Understand Internet Gateway.
- [ ] Understand NAT Gateway.
- [ ] Understand public and private IP addresses.
- [ ] Understand security groups.
- [ ] Understand Network ACLs.
- [ ] Understand DNS and Route 53.
- [ ] Understand VPC Peering.
- [ ] Understand Transit Gateway.
- [ ] Understand VPC Endpoints.
- [ ] Understand Site-to-Site VPN.
- [ ] Understand Direct Connect.
- [ ] Understand IPv6 and Egress-Only Internet Gateway.
- [ ] Understand VPC Flow Logs.
- [ ] Practice AWS networking CLI commands.
- [ ] Troubleshoot basic connectivity issues.
- [ ] Complete the VPC design exercise.

---

## 28. Final Summary

Amazon VPC is one of the most important AWS networking services. It allows organizations to create isolated virtual networks and control how resources communicate.

Key concepts:

- VPC provides an isolated virtual network.
- CIDR defines IP address ranges.
- Subnets divide the VPC address space.
- Public subnets have routes to an Internet Gateway.
- Private subnets do not have direct general internet routes through an Internet Gateway.
- Route tables control traffic direction.
- Internet Gateways enable VPC internet connectivity.
- NAT Gateways provide outbound IPv4 access for private resources.
- Security groups provide stateful resource-level filtering.
- Network ACLs provide stateless subnet-level filtering.
- VPC Peering connects two VPCs.
- Transit Gateway provides centralized network connectivity.
- VPC Endpoints provide private access to supported services.
- VPN and Direct Connect support hybrid networking.
- Flow Logs support network troubleshooting and security analysis.

Understanding AWS networking is essential for Cloud Support Engineers, Network Engineers, System Administrators, Cloud Engineers, DevOps Engineers and Cybersecurity professionals.

---

## 29. Official AWS Learning References

1. Amazon VPC Documentation: https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html
2. VPC CIDR Blocks: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html
3. Subnets: https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html
4. Route Tables: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.html
5. Internet Gateways: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
6. NAT Gateways: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html
7. Security Groups: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html
8. Network ACLs: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html
9. VPC Peering: https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html
10. Transit Gateway: https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html
11. VPC Endpoints: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html
12. Site-to-Site VPN: https://docs.aws.amazon.com/vpn/latest/s2svpn/VPC_VPN.html
13. AWS Direct Connect: https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html
14. VPC Flow Logs: https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html
15. Amazon Route 53: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html

---

**End of File 09 — Amazon VPC and AWS Networking**
