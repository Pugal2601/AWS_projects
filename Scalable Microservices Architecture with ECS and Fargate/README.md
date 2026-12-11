# Scalable Microservices Architecture with Amazon ECS and AWS Fargate

## Project Overview

Designed and deployed a containerized Python Flask application on Amazon
ECS using AWS Fargate in a custom, isolated VPC. The application is
packaged as a Docker image and stored in a private Amazon Elastic
Container Registry (ECR) repository. ECS manages the application tasks,
while Fargate provides serverless container compute without requiring
management of underlying EC2 instances.

An internet-facing Application Load Balancer (ALB) receives client
requests and routes traffic to Fargate tasks running in private subnets.
Amazon RDS for MySQL provides persistent backend data storage, and
Amazon CloudWatch centralizes application logs for monitoring and
troubleshooting.

The project demonstrates a scalable container deployment model with
managed orchestration, network isolation, load balancing, persistent
database storage, and centralized logging.

## Project Objectives and Scope

-   Transition an application workload into a Docker-based container
    deployment.
-   Deploy the containerized Python Flask application using Amazon ECS
    and AWS Fargate.
-   Build a custom VPC with public and private subnets across two
    Availability Zones.
-   Store application container images in a private Amazon ECR
    repository.
-   Run ECS Fargate tasks in private subnets without public IP
    addresses.
-   Distribute incoming application traffic through an internet-facing
    Application Load Balancer.
-   Use Amazon RDS for MySQL as the persistent backend database.
-   Apply Security Group rules to restrict database access to the
    application tier.
-   Centralize container application logs in Amazon CloudWatch.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon ECS**                      Acts as the container orchestration
                                      service. Manages the ECS cluster,
                                      task definitions, and service that
                                      keeps the desired number of
                                      application tasks running.

  **AWS Fargate**                     Provides serverless compute for ECS
                                      tasks, removing the need to
                                      provision, patch, or manage the
                                      underlying EC2 container hosts.

  **Amazon ECR**                      Hosts the private Docker image
                                      repository `microservice-app`,
                                      storing the container image used by
                                      ECS task deployments.

  **Amazon VPC**                      Provides the isolated network
                                      environment with public and private
                                      subnets across two Availability
                                      Zones.

  **Amazon EC2**                      Listed among the project services
                                      as part of the AWS compute context;
                                      the application containers
                                      themselves run on Fargate rather
                                      than user-managed EC2 container
                                      instances.

  **Application Load Balancer (ALB)** Acts as the internet-facing entry
                                      point and distributes HTTP requests
                                      to the private Fargate application
                                      tasks through a target group.

  **Amazon RDS for MySQL**            Provides persistent relational
                                      database storage for application
                                      data, independent of the lifecycle
                                      of the stateless Fargate
                                      containers.

  **Amazon CloudWatch**               Collects application stdout/stderr
                                      logs from Fargate tasks into
                                      CloudWatch log streams for
                                      centralized monitoring and
                                      troubleshooting.

  **NAT Gateway**                     Provides outbound internet
                                      connectivity for resources in
                                      private subnets without assigning
                                      them public IP addresses.

  **AWS IAM**                         Controls permissions used to
                                      authenticate image publishing to
                                      ECR and to allow ECS task execution
                                      and related AWS service access.

  **Security Groups**                 Control network communication
                                      between the application containers
                                      and the database, including
                                      restricting MySQL access to the ECS
                                      application security group.

  -----------------------------------------------------------------------

## Architecture

``` text
                         Clients / Users
                                |
                         HTTP Requests
                                |
                                v
                 +-----------------------------+
                 |  Application Load Balancer  |
                 |       Public Subnets        |
                 +-----------------------------+
                                |
                       ALB Target Group
                                |
                +---------------+---------------+
                |                               |
                v                               v
         Availability Zone A             Availability Zone B
         Private Subnet                  Private Subnet
         +------------------+            +------------------+
         | Amazon ECS       |            | Amazon ECS       |
         | AWS Fargate Task |            | AWS Fargate Task |
         | Flask Container  |            | Flask Container  |
         +------------------+            +------------------+
                |                               |
                +---------------+---------------+
                                |
                         MySQL Connection
                                |
                                v
                       +------------------+
                       | Amazon RDS       |
                       | for MySQL        |
                       | Private Subnets  |
                       +------------------+

         Container image source:
         Docker image --> Amazon ECR --> ECS Fargate tasks

         Application logs:
         ECS Fargate tasks --> Amazon CloudWatch Logs

         Private subnet outbound access:
         Private resources --> NAT Gateway --> Internet Gateway
```

The architecture diagram on page 2 of the project document illustrates
the client request/JSON response flow to the ECS environment, with ECS
managing Fargate running tasks and ECR supplying the container image.
The deployed network design further places the internet-facing ALB in
public subnets and the Fargate tasks and RDS database in private
subnets.

## Infrastructure and Application Design

### Network Architecture

-   Custom VPC CIDR: `10.0.0.0/16`.
-   Two Availability Zones are used for the network design.
-   The VPC contains two public subnets and two private subnets.
-   The internet-facing ALB is deployed in the public subnets.
-   ECS Fargate tasks run in private subnets with public IP assignment
    disabled.
-   A NAT Gateway in one Availability Zone provides outbound internet
    connectivity for private resources.

### Container and Orchestration Layer

-   Application: Python Flask microservice.
-   Containerization: Docker.
-   Private ECR repository: `microservice-app`.
-   ECS cluster: `microservices-cluster`.
-   Compute platform: AWS Fargate, Linux/X86_64.
-   Task size: `0.25 vCPU` and `0.5 GB` memory.
-   Container port: `80`.
-   ECS service scheduling: Fargate Replica.
-   Desired task count: `2`.
-   ECS service integrates with the ALB target group, which registers
    the private container IP addresses.

### Database Layer

-   Database engine: Amazon RDS for MySQL.
-   Database identifier documented in the project: `microservices-db`.
-   Database is deployed in private subnets.
-   Public accessibility is disabled.
-   The application connects to the database using environment variables
    supplied to the container at runtime.
-   Database credentials are not included in this README.

### Monitoring and Logging

-   ECS task logging is configured to send container stdout and stderr
    to Amazon CloudWatch Logs.
-   CloudWatch log streams provide centralized access to Flask
    application output.
-   Centralized logs support troubleshooting without requiring SSH
    access to the underlying Fargate infrastructure.

## Security and Network Controls

  -----------------------------------------------------------------------
  Security Group          Inbound rule            Source / purpose
  ----------------------- ----------------------- -----------------------
  `ecs-fargate-sg`        HTTP, TCP `80`          Documented as allowing
                                                  inbound traffic from
                                                  `0.0.0.0/0` to the
                                                  containers.

  `rds-db-sg`             MySQL, TCP `3306`       Allowed only from
                                                  `ecs-fargate-sg`;
                                                  database access is not
                                                  opened directly to the
                                                  internet.
  -----------------------------------------------------------------------

Additional design controls documented in the project:

-   Fargate tasks run in private subnets with automatic public IP
    assignment disabled.
-   RDS is deployed in private subnets with public access disabled.
-   Database connectivity is restricted through Security Group
    referencing.
-   Container database connection settings are supplied at runtime
    through environment variables.
-   ECR uses a private repository for application image storage.

## Key Architecture Benefits

-   **Serverless container compute:** Fargate runs containers without
    requiring management of EC2 container hosts.
-   **Container portability:** Docker packages the application and its
    dependencies into a consistent image.
-   **Managed orchestration:** ECS manages task placement and maintains
    the configured desired task count.
-   **Scalable application tier:** Multiple Fargate tasks can serve
    requests behind an Application Load Balancer.
-   **Network isolation:** Private subnets keep application tasks and
    the database away from direct public addressing.
-   **Persistent data storage:** RDS retains application data
    independently of ephemeral container lifecycles.
-   **Centralized observability:** CloudWatch Logs provides a central
    location for application logs.
-   **Controlled database access:** Security Group rules restrict MySQL
    access to the application tier.

## Project Outcome

Successfully deployed the containerized Python Flask application on
Amazon ECS using AWS Fargate within a custom VPC. Two Fargate tasks ran
in private subnets and were registered with the ALB target group. The
application connected to the private Amazon RDS for MySQL database, and
the database connection status was displayed by the application.

The project also demonstrated centralized application logging through
Amazon CloudWatch. The resulting architecture separates the public
traffic entry point, private container application tier, and persistent
database tier while using managed AWS services for container
orchestration, compute, storage, and monitoring.

## Skills Demonstrated

-   Docker containerization
-   Amazon ECS cluster, task definition, and service concepts
-   AWS Fargate serverless container compute
-   Amazon ECR private image registry
-   Custom VPC and public/private subnet architecture
-   Application Load Balancer and target groups
-   Amazon RDS for MySQL
-   Security Groups and network access control
-   NAT Gateway and private subnet outbound connectivity
-   IAM permissions for AWS service access
-   Amazon CloudWatch Logs
-   Containerized application deployment and troubleshooting

------------------------------------------------------------------------

**Architecture note:** The project document describes two Fargate tasks
across two Availability Zones and a NAT Gateway provisioned in one
Availability Zone. It does not document an Auto Scaling policy or an RDS
Multi-AZ configuration, so neither is claimed here.
