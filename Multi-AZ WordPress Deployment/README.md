# AWS Multi-AZ High-Availability WordPress Deployment

## Project Overview

Designed and deployed a highly available WordPress application on AWS
using a layered architecture across two Availability Zones. The
application runs on two private Amazon EC2 instances behind an
internet-facing Application Load Balancer (ALB). Amazon EFS provides
shared WordPress files across both instances, while Amazon RDS for MySQL
provides persistent database storage.

Amazon CloudFront acts as the public HTTPS delivery layer, with Amazon
Route 53 managing DNS and AWS Certificate Manager (ACM) providing the
TLS certificate. NAT Gateway supports outbound internet connectivity
from private subnets, while AWS Systems Manager Session Manager provides
administrative access without requiring public IP addresses on the EC2
instances.

The application was published through the custom domain
`https://dubyco.site`.

## Project Objectives and Scope

-   Deploy a WordPress application across two Availability Zones.
-   Place WordPress EC2 instances in private subnets without public IPv4
    addresses.
-   Distribute incoming application traffic through an Application Load
    Balancer.
-   Use Amazon EFS as shared storage so both WordPress instances access
    the same application files.
-   Use Amazon RDS for centralized MySQL database storage.
-   Publish the application through CloudFront using HTTPS.
-   Configure Route 53 DNS records and ACM certificate validation.
-   Provide controlled administration through Systems Manager Session
    Manager.
-   Restrict communication between the ALB, EC2, EFS, and RDS layers
    using Security Groups.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon VPC**                      Provides the isolated network
                                      boundary for the WordPress
                                      environment, with public and
                                      private subnets across two
                                      Availability Zones.

  **Amazon EC2**                      Hosts two Amazon Linux 2023
                                      WordPress application servers in
                                      private subnets, one in each
                                      Availability Zone.

  **Application Load Balancer (ALB)** Receives application traffic and
                                      distributes HTTP requests across
                                      the two healthy WordPress EC2
                                      targets.

  **Amazon EFS**                      Provides Regional shared file
                                      storage mounted by both EC2
                                      instances, allowing WordPress files
                                      to remain consistent across the
                                      application servers.

  **Amazon RDS for MySQL**            Provides managed, persistent
                                      database storage for WordPress. The
                                      documented database deployment is
                                      Single-AZ and is not itself
                                      Multi-AZ.

  **Amazon CloudFront**               Provides the public HTTPS edge for
                                      the WordPress site and forwards
                                      requests to the ALB origin.

  **Amazon Route 53**                 Hosts DNS records for `dubyco.site`
                                      and `www.dubyco.site`, directing
                                      users to the CloudFront
                                      distribution.

  **AWS Certificate Manager (ACM)**   Provides the DNS-validated TLS
                                      certificate used by CloudFront for
                                      HTTPS access.

  **NAT Gateway**                     Enables private EC2 instances to
                                      initiate outbound internet
                                      connections without public IP
                                      addresses.

  **Internet Gateway (IGW)**          Provides internet routing for
                                      public subnet resources, including
                                      the internet-facing ALB and NAT
                                      Gateway.

  **AWS IAM**                         Provides the EC2 instance role for
                                      Systems Manager and the permissions
                                      required for EFS mount-target
                                      discovery.

  **AWS Systems Manager -- Session    Provides administrative shell
  Manager**                           access to private EC2 instances
                                      without exposing SSH directly to
                                      the public internet.
  -----------------------------------------------------------------------

## Architecture

<img width="1101" height="581" alt="wordpress-2" src="https://github.com/user-attachments/assets/9db26854-d85f-4e6a-8c4f-4bf5e6b21cce" />


``` text
                         End Users
                             |
                             v
                    https://dubyco.site
                             |
                             v
                      Amazon Route 53
                         DNS records
                             |
                             v
                       Amazon CloudFront
                    HTTPS / ACM certificate
                             |
                     HTTP origin connection
                             |
                             v
                Internet-facing Application
                      Load Balancer
                             |
                 +-----------+-----------+
                 |                       |
                 v                       v
          Availability Zone A     Availability Zone B
          Private Subnet           Private Subnet
          +----------------+       +----------------+
          | WordPress EC2  |       | WordPress EC2  |
          | Instance 1     |       | Instance 2     |
          +----------------+       +----------------+
                 |                       |
                 +-----------+-----------+
                             |
                    Shared WordPress files
                             |
                             v
                       Amazon EFS
                    Regional file system

                 Both application servers
                             |
                             v
                    Amazon RDS for MySQL
                     Private DB subnet


      Private subnet outbound connectivity:
      Private EC2 --> NAT Gateway --> Internet Gateway --> Internet

      Administration:
      Administrator --> AWS Systems Manager Session Manager
                    --> Private EC2 instances
```

The architecture diagram in the uploaded project document (page 1) shows
the same layered design: Route 53 and CloudFront at the public edge, an
ALB distributing traffic to WordPress EC2 instances in two Availability
Zones, shared EFS storage, and RDS MySQL for persistent database data.

## Core Architecture Components

### Application Tier -- Amazon EC2 and ALB

-   Two Amazon Linux 2023 EC2 instances host the WordPress application.
-   Both instances are placed in private subnets across `ap-south-1a`
    and `ap-south-1b`.
-   Neither EC2 instance has a public IPv4 address.
-   The internet-facing ALB distributes traffic to the registered EC2
    targets.
-   The ALB target group uses HTTP on port `80` and checks the
    `/health.html` endpoint.

### Shared Storage -- Amazon EFS

-   EFS file system: `wordpress-ha-efs`.
-   Storage type: Regional.
-   Performance mode: General Purpose.
-   Throughput mode: Bursting.
-   Mount targets are placed in both private subnets.
-   Both WordPress EC2 instances mount the shared file system at
    `/var/www/html`.

This shared storage design allows both application instances to access
the same WordPress files and content.

### Database Tier -- Amazon RDS for MySQL

-   DB identifier: `wordpress-rds`.
-   Engine: MySQL `8.4.9`.
-   Instance class: `db.t3.micro`.
-   Storage: `20 GiB GP2`.
-   Database name: `wordpress`.
-   Public accessibility: Disabled.
-   Storage encryption: Enabled using the AWS-managed `aws/rds` key.
-   Deployment: Single-AZ.

**Availability clarification:** The WordPress application tier spans two
Availability Zones, and EFS is configured as a Regional file system.
However, the RDS instance documented in this project is Single-AZ.
Therefore, the application tier is distributed across two Availability
Zones, but the database tier is not configured for Multi-AZ failover.

### Public Delivery -- Route 53, CloudFront and ACM

-   Route 53 hosts the public DNS zone for `dubyco.site`.
-   The domain's DNS delegation is configured through GoDaddy nameserver
    settings.
-   CloudFront uses the ALB as its origin.
-   ACM provides the certificate for `dubyco.site` and
    `www.dubyco.site`.
-   CloudFront redirects viewer HTTP requests to HTTPS.
-   Route 53 A and AAAA alias records direct the domain names to
    CloudFront.

### Administration and Network Connectivity

-   Systems Manager Session Manager provides access to both private EC2
    instances.
-   NAT Gateway provides outbound internet connectivity for private
    instances.
-   Security Groups restrict traffic between the application, database,
    and shared-storage tiers.

## Security Controls

  -----------------------------------------------------------------------
  Security Group          Inbound access          Allowed source
  ----------------------- ----------------------- -----------------------
  `wordpress-alb-sg`      HTTP `80` and HTTPS     `0.0.0.0/0`
                          `443`                   

  `wordpress-ec2-sg`      HTTP `80`               `wordpress-alb-sg`

  `wordpress-ec2-sg`      SSH `22`                Temporary administrator
                                                  IP `/32` as documented

  `wordpress-rds-sg`      MySQL `3306`            `wordpress-ec2-sg`

  `wordpress-efs-sg`      NFS `2049`              `wordpress-ec2-sg`
  -----------------------------------------------------------------------

Additional security controls:

-   EC2 application instances have no public IP addresses.
-   RDS is not publicly accessible.
-   Database access is restricted to the WordPress EC2 security group.
-   EFS NFS access is restricted to the WordPress EC2 security group.
-   Systems Manager Session Manager is used for administration.
-   The database password is kept private and is not included in the
    project documentation.
-   Private subnet outbound connectivity is provided through NAT
    Gateway.

## Key Architecture Benefits

-   **Application-tier availability:** Two WordPress EC2 instances
    operate across separate Availability Zones.
-   **Traffic distribution:** ALB forwards requests to healthy
    application targets.
-   **Shared application files:** Regional EFS allows both WordPress
    instances to use the same file system.
-   **Centralized persistence:** RDS MySQL stores WordPress database
    content separately from the application servers.
-   **Private application tier:** EC2 instances are not directly exposed
    to the public internet.
-   **HTTPS delivery:** CloudFront and ACM provide secure public access
    using the custom domain.
-   **Controlled administration:** Session Manager enables access to
    private instances without relying on public SSH access.
-   **Layered network security:** Security Groups control communication
    between the ALB, EC2, EFS, and RDS.

## Skills Demonstrated

-   AWS high-availability application architecture
-   Multi-AZ VPC and subnet design
-   Amazon EC2 and private application hosting
-   Application Load Balancer and target-group health checks
-   Amazon EFS shared storage and mount targets
-   Amazon RDS for MySQL
-   Amazon CloudFront and origin configuration
-   Amazon Route 53 DNS management
-   AWS Certificate Manager and HTTPS
-   NAT Gateway and private subnet routing
-   AWS IAM roles and Security Groups
-   AWS Systems Manager Session Manager
-   WordPress deployment on Amazon Linux
-   Troubleshooting application delivery and storage integration

## Project Outcome

Successfully deployed a public WordPress website at
`https://dubyco.site` using a layered AWS architecture. The final
application uses two WordPress EC2 instances across two Availability
Zones, shared Regional EFS storage, private RDS MySQL, an
internet-facing ALB, CloudFront, ACM, Route 53, and NAT Gateway.

The project demonstrates the separation of public delivery, private
application hosting, shared file storage, and persistent database layers
in an AWS-hosted WordPress environment.

------------------------------------------------------------------------

**Architecture note:** This project uses a two-AZ application tier, but
the documented RDS database is Single-AZ. EFS automatic backups and
at-rest encryption were disabled in the documented lab configuration.
These details are stated as implemented rather than presented as
production recommendations.
