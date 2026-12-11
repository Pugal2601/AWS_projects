# Project: AWS Multi-Region Disaster Recovery -- Warm Standby Architecture

## Project Overview

Designed and implemented a Multi-Region Warm Standby Disaster Recovery
(DR) solution on AWS across Mumbai (`ap-south-1`) and Singapore
(`ap-southeast-1`). The solution runs a Python Flask application on
Amazon EC2 in both Regions, protects database credentials with AWS
Secrets Manager, and maintains a cross-Region Amazon RDS for MySQL read
replica in Singapore.

Amazon Route 53 health checks and DNS failover records provide
application traffic redirection from the Mumbai primary environment to
the Singapore recovery environment when the primary application becomes
unhealthy. During the DR exercise, the Singapore read replica was
manually promoted to a standalone writable database before application
writes were resumed.

The project demonstrates regional recovery, database replication,
health-based DNS failover, and secure application configuration in a
Warm Standby design.

## Project Objectives and Scope

-   Design a disaster recovery environment across two AWS Regions:
    Mumbai and Singapore.
-   Maintain a primary application and database environment in Mumbai.
-   Maintain a recovery application environment and cross-Region
    database replica in Singapore.
-   Deploy the Flask application on EC2 in both Regions, using Nginx as
    a reverse proxy to Gunicorn.
-   Replicate the Mumbai RDS MySQL database asynchronously to Singapore.
-   Store database connection details in AWS Secrets Manager rather than
    embedding credentials in application code.
-   Use IAM instance roles to grant each application server access to
    its Region-specific secret.
-   Configure Route 53 health checks and failover DNS records to direct
    application traffic to the healthy Region.
-   Demonstrate DR activation by stopping the Mumbai application,
    promoting the Singapore database replica manually, and validating
    reads and writes through the application endpoint.

**Scope limitation:** Database promotion is manual. Automated database
promotion/orchestration, automated failback, and re-establishing reverse
replication from Singapore to Mumbai are outside the completed project
scope.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon VPC**                      Provides isolated network
                                      environments in the Mumbai and
                                      Singapore Regions, with public and
                                      private subnets.

  **AWS CloudFormation**              Deploys reusable network
                                      infrastructure from a shared
                                      `templates/network.yaml` template
                                      in both Regions, including VPCs,
                                      subnets, Internet Gateways, NAT
                                      Gateways, Elastic IPs, and route
                                      tables.

  **Amazon EC2**                      Hosts the Python Flask application
                                      in both Regions. Mumbai acts as the
                                      primary application environment and
                                      Singapore provides the warm standby
                                      application environment.

  **Amazon RDS for MySQL**            Hosts the primary MySQL database in
                                      Mumbai and a cross-Region read
                                      replica in Singapore for disaster
                                      recovery.

  **Amazon Route 53**                 Hosts the public DNS zone and uses
                                      health checks with
                                      primary/secondary failover records
                                      to redirect the application
                                      hostname to the recovery Region
                                      when the primary endpoint becomes
                                      unhealthy.

  **AWS IAM**                         Provides EC2 instance roles and
                                      narrowly scoped permissions for
                                      retrieving the appropriate regional
                                      database secret. It also controls
                                      access to network deployment
                                      resources.

  **AWS Secrets Manager**             Stores database connection
                                      information separately in each
                                      Region, allowing the Flask
                                      application to retrieve its local
                                      database configuration securely.

  **AWS Key Management Service        Supports encryption of the RDS
  (KMS)**                             databases and Secrets Manager
                                      secrets using AWS-managed keys, as
                                      documented for the project.

  **Amazon CloudWatch**               Receives EC2 application-related
                                      monitoring data through the
                                      CloudWatch Agent policy attached to
                                      the EC2 roles.

  **Internet Gateway (IGW)**          Provides internet routing for
                                      resources that require public
                                      connectivity in each regional VPC.

  **NAT Gateway**                     Provides outbound internet access
                                      for resources in private subnets
                                      without requiring those resources
                                      to have direct public internet
                                      exposure.

  **Security Groups**                 Restrict application and database
                                      traffic, including allowing MySQL
                                      access only from the application
                                      security group in each Region.
                                      
  -----------------------------------------------------------------------

## Multi-Region Architecture

``` text
                         Users / Clients
                                |
                                v
                       app.dubyco.site
                         Amazon Route 53
                    Health checks + DNS failover
                                |
                 +--------------+--------------+
                 |                             |
          Primary: Mumbai              Secondary: Singapore
           ap-south-1                  ap-southeast-1
                 |                             |
                 v                             v
          Flask Application              Flask Application
             on EC2                         on EC2
                 |                             |
          Nginx reverse proxy           Nginx reverse proxy
                 |                             |
                 v                             v
          Gunicorn / Flask              Gunicorn / Flask
                 |                             |
                 v                             v
          Primary RDS MySQL  =======>  RDS MySQL Read Replica
                 |             Async           |
                 |          replication        |
                 v                             v
          Secrets Manager                Secrets Manager
          Mumbai DB secret              Singapore DB secret

        Regional VPC and network infrastructure in both Regions
        deployed using reusable AWS CloudFormation templates
```

The architecture illustration in the uploaded project document (page 2)
presents the Warm Standby concept with Route 53, application load
balancers, EC2 capacity, and cross-Region database replication. The
implemented failover configuration documented in the project uses Route
53 primary/secondary A records for `app.dubyco.site` pointing to the
regional application EC2 public IP addresses. The completed
configuration should therefore be understood as DNS failover to regional
EC2 application endpoints, rather than an implemented ALB-based failover
path.

## Regional Architecture and Responsibilities

  -------------------------------------------------------------------------
  Component               Mumbai -- Primary       Singapore -- Warm Standby
                          Region                  Region
  ----------------------- ----------------------- -------------------------
  AWS Region              `ap-south-1`            `ap-southeast-1`

  Network stack           `mumbai-dr-network`     `singapore-dr-network`

  Application             Flask application on    Flask application on EC2
                          EC2                     

  Application endpoint    Primary                 Secondary
                          `app.dubyco.site`       `app.dubyco.site`
                          failover record         failover record

  Database                `mumbai-dr-mysql`       `singapore-dr-mysql`
                                                  cross-Region read replica

  Database role           Primary, writable       Read-only before
                                                  promotion; standalone
                                                  writable after manual
                                                  promotion

  Secret                  `mumbai/drapp/mysql`    `singapore/drapp/mysql`
  -------------------------------------------------------------------------

### Application Layer

-   The Python Flask application is deployed on EC2 in both Regions.
-   Gunicorn runs the Flask application, while Nginx acts as the reverse
    proxy.
-   The Singapore application uses its own regional AWS configuration
    and retrieves the Singapore database secret.
-   The `/ready` endpoint checks application readiness together with
    database connectivity; `/health` checks only application process
    health.

### Database Replication and Recovery

-   Mumbai hosts the primary RDS for MySQL database, `mumbai-dr-mysql`.
-   Singapore hosts the cross-Region read replica, `singapore-dr-mysql`.
-   Replication is asynchronous, and the Singapore replica is read-only
    before promotion.
-   During the DR exercise, the Mumbai application was stopped to
    prevent further writes.
-   The Singapore replica was checked for availability and replication
    lag before it was manually promoted.
-   After promotion, Singapore became a standalone writable database and
    the original Mumbai-to-Singapore replication relationship ended.
-   The original Mumbai database was not automatically reconfigured as a
    replica of Singapore.

### DNS-Based Failover

-   Route 53 uses `app.dubyco.site` as the application hostname.
-   The Mumbai A record is configured as the Primary failover record.
-   The Singapore A record is configured as the Secondary failover
    record.
-   Both records use a 60-second TTL.
-   Health checks monitor the regional `/ready` endpoint over HTTP.
-   When the Mumbai readiness check becomes unhealthy while Singapore
    remains healthy, Route 53 DNS failover directs new DNS resolutions
    to the Singapore endpoint.

## Security and Resilience Design

-   RDS MySQL port `3306` is not exposed to the internet; database
    access is restricted to the corresponding regional application
    Security Group.
-   Application EC2 roles use instance profiles instead of embedding AWS
    access keys on the servers.
-   Each EC2 role has narrowly scoped `secretsmanager:GetSecretValue`
    permission for its Region's application secret.
-   Database connection details are stored in regional Secrets Manager
    secrets.
-   RDS databases are configured as non-public and encrypted.
-   The Singapore read replica uses its regional AWS-managed RDS
    encryption key.
-   Security Groups restrict SSH access to the administrator's IP and
    allow application HTTP/HTTPS traffic according to the documented
    rules.
-   Network infrastructure is deployed independently in both Regions
    using reusable CloudFormation templates.

## Key Architecture Benefits

-   **Regional disaster recovery:** A recovery environment is maintained
    in a separate AWS Region.
-   **Reduced recovery time compared with backup-only recovery:** The
    standby application and replicated database are already present in
    Singapore.
-   **Cross-Region data protection:** Asynchronous RDS replication
    maintains a copy of the primary database in the recovery Region.
-   **Health-based traffic redirection:** Route 53 health checks and
    failover records direct DNS resolutions to the healthy application
    endpoint.
-   **Credential separation:** Secrets Manager stores database
    connection information outside application code.
-   **Least-privilege access:** IAM instance roles grant regional
    applications access only to the secrets they require.
-   **Reusable infrastructure:** CloudFormation templates provide
    consistent network deployment across Regions.

## Disaster Recovery Outcome

The DR exercise successfully demonstrated application traffic failover
and database recovery:

-   The Mumbai application readiness check became unhealthy after the
    application service was stopped.
-   Singapore remained healthy, and Route 53 DNS resolution for
    `app.dubyco.site` switched to the Singapore endpoint.
-   The Singapore RDS read replica was manually promoted to a standalone
    writable database.
-   The application endpoint in Singapore returned the expected customer
    records.
-   A new record was inserted into the promoted Singapore database,
    confirming that application writes were working after promotion.

At the end of the documented exercise, Singapore was active and
writable, while the Mumbai application was stopped. The original Mumbai
database had not yet been re-established as a replica. Full steady-state
DR protection therefore requires a controlled recovery/failback process
and a new replication path.

## Skills Demonstrated

-   AWS Multi-Region architecture and Warm Standby DR design
-   Amazon VPC and regional network segmentation
-   AWS CloudFormation reusable infrastructure templates
-   Amazon EC2 application hosting
-   Python Flask application deployment
-   Nginx reverse proxy and Gunicorn
-   Amazon RDS for MySQL cross-Region read replicas
-   Database replication and manual replica promotion
-   Amazon Route 53 health checks and DNS failover
-   AWS IAM roles and least-privilege permissions
-   AWS Secrets Manager and KMS encryption
-   Security Groups and regional network security
-   Disaster recovery testing and recovery-state analysis

## Project Conclusion

Implemented and exercised a Warm Standby Multi-Region Disaster Recovery
solution across Mumbai and Singapore. The project combined reusable
CloudFormation network deployment, regional Flask application
environments, secure database credential management, cross-Region RDS
MySQL replication, and Route 53 health-checked DNS failover.

The recovery exercise demonstrated that application traffic could be
redirected to Singapore and that the replicated database could be
manually promoted to support writes. Automated database promotion,
failback, and reverse replication remain outside the completed scope and
are identified as the next steps required to restore full steady-state
disaster recovery protection.
