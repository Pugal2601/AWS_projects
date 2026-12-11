# Scalable Web Application with Load Balancing on AWS

## Project Overview

Designed and deployed a scalable, highly available web application on
AWS using Amazon EC2, an Auto Scaling Group (ASG), and an
internet-facing Application Load Balancer (ALB). The application runs on
EC2 instances distributed across multiple Availability Zones, while the
ALB distributes incoming requests across healthy instances and the ASG
adjusts application capacity based on CPU utilization.

Amazon RDS for MySQL provides private relational database storage,
Amazon S3 hosts static application assets, and AWS Secrets Manager
securely stores database credentials. A custom domain, `dubyco.site`, is
configured to direct users to the application through the ALB.

The architecture combines load balancing, automatic scaling, private
database connectivity, static asset storage, and AWS identity and
network controls to support a resilient web application.

## Project Objectives and Scope

-   Deploy a web application within a custom AWS VPC.
-   Distribute application resources across multiple Availability Zones.
-   Use an internet-facing ALB to route requests to healthy EC2
    instances.
-   Configure an EC2 Auto Scaling Group to adjust capacity based on CPU
    utilization.
-   Maintain application data in a private Amazon RDS for MySQL
    database.
-   Store and serve static application assets from a private Amazon S3
    bucket.
-   Manage database credentials securely using AWS Secrets Manager.
-   Configure custom-domain DNS to reach the application through the
    ALB.
-   Apply Security Groups and IAM roles to control access between
    application, database, and storage resources.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon VPC**                      Provides the isolated network
                                      environment for the application,
                                      database, and supporting resources.
                                      The VPC uses CIDR `10.0.0.0/16`.

  **Public and Private Subnets**      Separate internet-facing components
                                      from application and database
                                      resources across Availability
                                      Zones.

  **Internet Gateway (IGW)**          Provides internet connectivity for
                                      resources in public subnets,
                                      including the internet-facing ALB.

  **NAT Gateway**                     Allows instances in private subnets
                                      to initiate outbound internet
                                      connections without requiring
                                      public IP addresses.

  **Amazon EC2**                      Runs the web application on
                                      application server instances in
                                      private subnets.

  **EC2 Auto Scaling Group (ASG)**    Maintains the desired EC2 capacity
                                      and automatically scales the
                                      application tier based on a
                                      target-tracking CPU utilization
                                      policy. The documented target is
                                      70% CPU utilization.

  **Launch Template**                 Defines the EC2 instance
                                      configuration and user data used to
                                      install application dependencies,
                                      retrieve required secrets,
                                      configure the web application, and
                                      start services.

  **Application Load Balancer (ALB)** Provides the public application
                                      entry point and distributes
                                      incoming HTTP/HTTPS requests across
                                      healthy EC2 instances.

  **ALB Target Group**                Registers instances managed by the
                                      ASG and uses the `/health` endpoint
                                      for application health checks.

  **Amazon RDS for MySQL**            Provides managed relational
                                      database storage in private
                                      subnets. The database is not
                                      publicly accessible.

  **Amazon S3**                       Stores static application assets in
                                      a private bucket, including files
                                      under prefixes such as `css/`,
                                      `documents/`, `images/`, and `js/`.

  **AWS Secrets Manager**             Stores database credentials
                                      securely so they are not hard-coded
                                      in the application or instance
                                      configuration.

  **Amazon Route 53 / DNS provider**  Supports custom-domain DNS
                                      configuration. The project points
                                      `dubyco.site` to the ALB DNS name
                                      using a DNS record.

  **AWS IAM**                         Provides instance-role permissions
                                      for application instances to
                                      retrieve database secrets and
                                      access the required S3 objects.

  **AWS Security Groups**             Restrict traffic between the ALB,
                                      EC2 application tier, and RDS
                                      database tier.
                                      
  -----------------------------------------------------------------------

## Architecture

``` text
                         Users / Clients
                                |
                                v
                         Custom Domain
                          dubyco.site
                                |
                         DNS record to ALB
                                |
                                v
                 +-----------------------------+
                 |  Application Load Balancer  |
                 |       Public Subnets        |
                 +-----------------------------+
                                |
                       ALB Target Group
                        Health check: /health
                                |
                                v
                  +---------------------------+
                  |    EC2 Auto Scaling Group |
                  |                           |
                  |  +---------------------+  |
                  |  | EC2 Application     |  |
                  |  | Instances           |  |
                  |  | Private Subnets     |  |
                  |  +---------------------+  |
                  |       Multi-AZ            |
                  +---------------------------+
                         |       |       |
             +-----------+       |       +------------+
             |                   |                    |
             v                   v                    v
       AWS Secrets          Amazon RDS             Amazon S3
       Manager              for MySQL              Static Assets
       DB credentials       Private Database       Private Bucket
             |                   |                    |
             +-------------------+--------------------+
                         Application access
                         controlled by IAM
                         and Security Groups

       Private subnet outbound connectivity:
       EC2 --> NAT Gateway --> Internet Gateway --> Internet
```

The architecture diagram on page 1 of the project PDF illustrates the
VPC boundary, public entry through the Internet Gateway and ALB, and EC2
instances distributed across multiple Availability Zones within the Auto
Scaling Group. The later architecture screenshots show the ALB target
group registering healthy EC2 instances and the application displaying
its RDS and S3 connectivity status.

## Core Architecture Components

### Application Tier -- EC2 and Auto Scaling

-   Application instances run in private subnets.
-   An EC2 Launch Template defines the instance configuration and
    startup user data.
-   The Auto Scaling Group manages application capacity.
-   Target tracking uses a documented CPU utilization target of **70%**.
-   The ASG registers its instances with the ALB target group.
-   The ALB health-check path is `/health`.

### Load Balancing -- Application Load Balancer

-   The ALB is internet-facing and deployed in public subnets.
-   It accepts application traffic and forwards requests to healthy EC2
    targets.
-   The target group uses HTTP on port `80`.
-   The ALB security group is the public entry point; the EC2 security
    group allows application traffic from the ALB security group.

### Database Tier -- Amazon RDS for MySQL

-   RDS for MySQL stores persistent application data.
-   The database is deployed in private subnets using a DB subnet group.
-   Public accessibility is disabled.
-   MySQL traffic on TCP port `3306` is allowed only from the
    application EC2 security group.

### Static Asset Storage -- Amazon S3

-   A private S3 bucket stores application static files.
-   The documented bucket is `dubyco-web-app-static-2026`.
-   Static content is organized under prefixes including `css/`,
    `documents/`, `images/`, and `js/`.
-   EC2 instances access the required bucket objects using IAM role
    permissions rather than public bucket access.

### Credential Management -- AWS Secrets Manager

-   Database credentials are stored in Secrets Manager.
-   Application instances retrieve the secret at runtime through their
    IAM instance role.
-   This separates sensitive database credentials from application
    source code.

### DNS and Custom Domain

-   The custom domain is `dubyco.site`.
-   DNS is configured to direct the domain to the ALB DNS endpoint.
-   The project document shows the DNS record managed through the domain
    provider.

## Network and Security Design

  -----------------------------------------------------------------------
  Security Group          Inbound access          Source / purpose
  ----------------------- ----------------------- -----------------------
  `web-app-alb-sg`        HTTP `80`; HTTPS `443`  Public application
                          when enabled            entry point.

  `web-app-ec2-sg`        HTTP `80`               Restricted to
                                                  `web-app-alb-sg`, so
                                                  application instances
                                                  receive web traffic
                                                  through the ALB.

  `web-app-rds-sg`        MySQL `3306`            Restricted to
                                                  `web-app-ec2-sg`, so
                                                  only the application
                                                  tier can connect to the
                                                  database.

  -----------------------------------------------------------------------

Additional security controls:

-   Application EC2 instances are placed in private subnets.
-   RDS is configured without public accessibility.
-   The S3 bucket is private, with application access granted through
    IAM roles and bucket permissions.
-   Database credentials are stored in Secrets Manager.
-   Security Group references control communication between the ALB,
    application, and database tiers.
-   NAT Gateway provides outbound connectivity for private resources
    without making them directly reachable from the internet.

## Key Architecture Benefits

-   **Automatic scaling:** EC2 capacity adjusts based on application
    load using target tracking.
-   **High availability:** Application instances are distributed across
    multiple Availability Zones.
-   **Traffic distribution:** ALB routes requests to healthy application
    instances.
-   **Fault tolerance:** Unhealthy instances can be replaced by the Auto
    Scaling Group, while the ALB routes traffic to healthy targets.
-   **Private database access:** RDS is isolated from direct public
    access and accepts connections from the application tier.
-   **Secure static storage:** S3 stores static assets privately and
    grants access through IAM.
-   **Credential protection:** Secrets Manager avoids hard-coded
    database credentials.
-   **Network segmentation:** Public and private subnets separate
    entry-point components from application and database resources.

## Project Outcome

Deployed a scalable web application accessible through the custom domain
`dubyco.site`. Application traffic is distributed by the ALB across EC2
instances managed by an Auto Scaling Group, with target tracking
configured around 70% CPU utilization. The application connects to a
private RDS MySQL database and accesses static assets stored in a
private S3 bucket.

The project demonstrates an AWS web application architecture combining
load balancing, automatic compute scaling, multi-AZ application
placement, secure database connectivity, managed secrets, and private
static asset storage.

## Skills Demonstrated

-   AWS VPC and public/private subnet architecture
-   Application Load Balancer and target groups
-   EC2 Launch Templates and Auto Scaling Groups
-   Target-tracking scaling policies
-   Multi-AZ application deployment
-   Amazon RDS for MySQL
-   Amazon S3 private object storage
-   AWS Secrets Manager
-   IAM roles and S3 access policies
-   Security Groups and network access control
-   Internet Gateway and NAT Gateway
-   Custom-domain DNS configuration
-   Application health checks and load distribution

------------------------------------------------------------------------

**Architecture note:** The project document describes automatic scaling
of the EC2 application tier and a private RDS database. It does not
specify an RDS Multi-AZ deployment, so this README does not claim
database Multi-AZ failover.
