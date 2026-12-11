# Project 17: Custom VPC Setup with Bastion Host and NAT Gateway

## Project Overview

Designed and implemented a secure AWS network architecture using a
custom Virtual Private Cloud (VPC), with separate public and private
subnets across two Availability Zones. The architecture hosts
application workloads in private subnets without assigning them public
IP addresses, while providing controlled administrative access through a
Bastion Host and outbound internet connectivity through a NAT Gateway.

The design applies network isolation, route-table segmentation, and
restrictive Security Group rules to reduce the attack surface and
protect private resources.

## Project Objectives and Scope

-   Establish an isolated AWS network using a custom VPC.
-   Separate public-facing and private workloads using dedicated
    subnets.
-   Provide internet connectivity to public resources through an
    Internet Gateway.
-   Enable private instances to access external services through a NAT
    Gateway without exposing them to direct inbound internet traffic.
-   Provide controlled SSH access to private instances through a Bastion
    Host.
-   Enforce least-privilege network access using Security Groups.
-   Distribute network resources across two Availability Zones.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon VPC**                      Provides the isolated network
                                      boundary for hosting public and
                                      private AWS resources.

  **Amazon EC2**                      Hosts the Bastion Host in a public
                                      subnet and application instances in
                                      private subnets.

  **Public and Private Subnets**      Segment the VPC into separate
                                      network tiers and isolate private
                                      workloads from direct internet
                                      exposure.

  **Internet Gateway (IGW)**          Provides internet routing for
                                      resources in public subnets.

  **NAT Gateway**                     Allows instances in private subnets
                                      to initiate outbound internet
                                      connections without requiring
                                      public IP addresses.

  **Route Tables**                    Control traffic paths: public
                                      subnet default routes point to the
                                      Internet Gateway, while private
                                      subnet default routes point to the
                                      NAT Gateway.

  **AWS Security Groups**             Restrict SSH access to the Bastion
                                      Host from a trusted administrator
                                      IP and allow private-instance SSH
                                      access only from the Bastion Host
                                      security group.
  -----------------------------------------------------------------------

## Network Architecture

`<AsyncImage query="AWS VPC public private subnet bastion host NAT gateway internet gateway architecture diagram" aspectRatio="16:9" width="100%" />`{=html}

``` text
                         Administrator
                         Trusted Public IP
                                |
                         SSH (TCP 22)
                                |
                                v
                       +----------------+
                       |  Bastion Host  |
                       |  Public Subnet |
                       +----------------+
                                |
                         SSH (TCP 22)
                         Private IP
                                |
                                v
                 +--------------------------+
                 |       Private EC2        |
                 |      Private Subnet      |
                 |   No Public IPv4 Address |
                 +--------------------------+
                                |
                       Outbound internet
                                |
                                v
                         NAT Gateway
                         Public Subnet
                                |
                                v
                         Internet Gateway
                                |
                                v
                             Internet


                  Custom VPC: 10.0.0.0/16
                  |
                  +-- Public Subnets
                  |      +-- Bastion Host
                  |      +-- NAT Gateway
                  |
                  +-- Private Subnets
                         +-- Private EC2 workloads
```

The architecture uses four subnets distributed across `us-east-1a` and
`us-east-1b`, with separate public and private routing domains.

## Network and Security Design

### Public Network

-   Hosts the Bastion Host with a public IPv4 address.
-   Hosts the NAT Gateway for private-subnet outbound connectivity.
-   Uses a public route table with the default route (`0.0.0.0/0`)
    directed to the Internet Gateway.

### Private Network

-   Hosts EC2 workloads without public IPv4 addresses.
-   Uses a private route table with the default route (`0.0.0.0/0`)
    directed to the NAT Gateway.
-   Prevents direct inbound internet access to private instances.

### Bastion Host Access Control

-   The `Bastion-SG` Security Group permits SSH (TCP port `22`) only
    from the administrator's trusted public IP using a `/32` CIDR.
-   The `Private-EC2-SG` Security Group permits SSH (TCP port `22`) only
    from `Bastion-SG`.
-   Administrators connect to the Bastion Host first and then access
    private EC2 instances using their private IP addresses.

## Key Architecture Benefits

-   **Network isolation:** Private workloads are separated from
    internet-facing resources.
-   **Controlled administration:** SSH access to private instances is
    routed through a restricted Bastion Host.
-   **Reduced attack surface:** Private EC2 instances do not require
    public IP addresses or direct inbound internet access.
-   **Controlled outbound connectivity:** NAT Gateway provides internet
    egress for private workloads.
-   **Network segmentation:** Separate route tables and Security Groups
    define traffic boundaries.
-   **Multi-AZ network layout:** Public and private subnets are
    distributed across two Availability Zones.

## Skills Demonstrated

-   AWS VPC architecture and network segmentation
-   Public and private subnet design
-   IPv4 CIDR planning
-   Internet Gateway and NAT Gateway
-   Route-table configuration and traffic routing
-   Amazon EC2 networking
-   Bastion Host and SSH administration
-   Security Group rules and security-group referencing
-   Private network connectivity
-   AWS network security and least-privilege access

## Project Outcome

Implemented a secure AWS network foundation in which private EC2
workloads remain isolated from direct public internet access.
Administrative SSH connectivity is controlled through a Bastion Host,
while the NAT Gateway provides outbound internet access for private
resources. The combination of VPC segmentation, route-table controls,
and Security Group restrictions establishes a secure foundation for
hosting application workloads in AWS.
