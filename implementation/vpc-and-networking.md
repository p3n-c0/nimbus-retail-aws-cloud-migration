# VPC and Network Configuration

## 1. Overview

This document records the networking configuration performed during the Nimbus Retail Group AWS prototype.

The objective was to establish an isolated virtual network, configure a public subnet, provide internet connectivity, and prepare the environment for deploying Linux-based EC2 web servers.

The implementation used Amazon Virtual Private Cloud (Amazon VPC), a public subnet, an Internet Gateway, and route table configuration.

## 2. Networking Objectives

The networking implementation aimed to:

- Create a logically isolated AWS network.
- Establish a subnet for hosting the prototype web servers.
- Enable internet connectivity for the public-facing workload.
- Configure routing between the VPC and the internet.
- Provide the network foundation for EC2 deployment and remote administration.

## 3. AWS Components

| Component | Role in the prototype |
|---|---|
| Amazon VPC | Provides the isolated virtual networking environment. |
| Public subnet | Hosts the prototype EC2 web servers. |
| Internet Gateway | Provides a connection between the VPC and the internet. |
| Route table | Controls routing for resources associated with the subnet. |
| Security group | Controls permitted inbound and outbound traffic to the EC2 instances. |

## 4. Implementation Procedure

### 4.1 Creating the VPC

A VPC named `Nimbus-VPC` was created through the AWS Management Console.

The VPC provided the network boundary for the prototype infrastructure. Its CIDR range defined the private IPv4 address space available for subnet allocation.

The selected CIDR range should be recorded from the actual VPC configuration before publishing this document.

**Evidence to capture:**

- VPC details page.
- VPC name and CIDR block.
- VPC state showing that it is available.

### 4.2 Creating the Public Subnet

A subnet was created within `Nimbus-VPC` for the prototype web servers.

The subnet was intended to support public-facing EC2 instances. During configuration, the subnet's automatic public IPv4 address assignment setting and its route table association required attention.

A subnet is not made publicly reachable simply by naming it a public subnet. Its routing configuration must provide a route to an Internet Gateway, and the instance must have appropriate public addressing and security group rules.

**Evidence to capture:**

- Subnet details.
- Associated VPC.
- Subnet CIDR block.
- Availability Zone.
- Auto-assign public IPv4 setting.

### 4.3 Creating and Attaching the Internet Gateway

An Internet Gateway was created and attached to `Nimbus-VPC`.

The Internet Gateway provides the VPC with a target for internet-bound routes. It does not independently make every subnet or EC2 instance publicly accessible; routing, addressing, and security controls must also be configured correctly.

**Evidence to capture:**

- Internet Gateway details.
- Attachment to the correct VPC.
- Attachment state.

### 4.4 Configuring the Route Table

The route table associated with the public subnet was configured to include an internet route through the Internet Gateway.

The expected public-subnet routing pattern is:

| Destination | Target |
|---|---|
| VPC CIDR range | Local |
| `0.0.0.0/0` | Internet Gateway |

The local route supports communication within the VPC address space. The default route directs eligible IPv4 internet-bound traffic to the Internet Gateway.

During implementation, the subnet initially did not have the expected public routing configuration. The route table association and Internet Gateway route were reviewed and corrected.

**Evidence to capture:**

- Route table routes.
- Subnet association.
- Internet Gateway target.

### 4.5 Verifying Public Subnet Configuration

The initial configuration exposed an important distinction between a subnet's intended purpose and its actual network configuration.

For the prototype EC2 instances to communicate with the internet using public IPv4 addressing, the relevant conditions included:

- The subnet's route table had a default route to the Internet Gateway.
- The EC2 instance had a public IPv4 address.
- The instance security group allowed the required inbound traffic.
- The operating system and service configuration supported the requested connection.

The public subnet configuration was reviewed during troubleshooting before successful remote access to the deployed instances was established.

## 5. Troubleshooting and Resolution

### Issue 1: VPC Not Visible During EC2 Deployment

**Observed behaviour:** The VPC created during the initial configuration was not visible when selecting the network for an EC2 instance.

**Investigation:** The AWS account and region context were reviewed.

**Cause:** The initial VPC and EC2 activities were being performed under different account/region contexts.

**Resolution:** The EC2 deployment was performed using the IAM administrative account and the appropriate region in which the VPC was available.

**Lesson learned:** AWS resources are scoped to an account and region. Confirm both before creating or selecting infrastructure resources.

### Issue 2: Subnet Not Recognised as Public

**Observed behaviour:** The subnet was initially not recognised as a public subnet during connectivity troubleshooting.

**Investigation:** The subnet's public IPv4 assignment setting, route table association, and available routes were reviewed.

**Resolution:** The route table was associated with the intended subnet and configured with an Internet Gateway route. Public IPv4 assignment and instance-level network settings were also relevant to successful connectivity.

**Lesson learned:** Public subnet status depends on actual routing and addressing configuration, not the subnet name.

## 6. Validation Checklist

Before marking the networking implementation as complete, verify the following against the AWS console:

- [ ] The VPC exists and is available.
- [ ] The intended subnet is associated with the correct VPC.
- [ ] The Internet Gateway is attached to the VPC.
- [ ] The subnet is associated with the intended route table.
- [ ] The route table includes the local route.
- [ ] The public subnet has a default route to the Internet Gateway.
- [ ] Public IPv4 addressing is configured as intended.
- [ ] Security group rules permit only the required traffic.
- [ ] The deployed EC2 instances use the intended VPC and subnet.

## 7. Security Considerations

The prototype used a public subnet to demonstrate web hosting and remote administration.

For a production deployment, the application tier should generally be placed in private subnets behind an Application Load Balancer. Administrative access should be restricted to authorised users and should preferably use a managed access method such as AWS Systems Manager Session Manager where suitable.

Inbound access should be limited to explicitly required ports and trusted sources. SSH should not be exposed broadly to the internet.

## 8. Outcome

The networking configuration established the foundation for the Nimbus Retail Group AWS prototype. The VPC, subnet, Internet Gateway, and route table provided the network environment used by the EC2 web servers.

The implementation also demonstrated the importance of validating AWS account and region context, subnet routing, public addressing, and security controls when troubleshooting cloud connectivity.
