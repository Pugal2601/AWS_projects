# Cloud Infrastructure Automation Using Terraform and AWS

A Terraform-based Infrastructure as Code (IaC) project that provisions a
multi-tier AWS environment with a custom VPC, public and private
subnets, EC2 web servers running Nginx, an internet-facing Application
Load Balancer, and a private Amazon RDS for PostgreSQL database.

## Project Overview

**AWS services:** Amazon VPC, Subnets, Internet Gateway, NAT Gateway,
Elastic IP, Amazon EC2, Application Load Balancer (ALB), Amazon RDS for
PostgreSQL, and Security Groups.

**AWS Region:** `us-east-1` (US East -- N. Virginia)

The infrastructure is defined using HashiCorp Configuration Language
(HCL) and managed through Terraform's plan, apply, and destroy
lifecycle.

### Objectives

-   Automate AWS infrastructure provisioning using Terraform.
-   Build a custom VPC with public and private subnets across two
    Availability Zones.
-   Configure public internet access through an Internet Gateway and
    private-subnet egress through a NAT Gateway.
-   Deploy Amazon Linux 2023 EC2 instances and install Nginx using EC2
    user data.
-   Distribute HTTP traffic across EC2 instances using an Application
    Load Balancer.
-   Deploy PostgreSQL in private database subnets without public
    accessibility.
-   Restrict tier-to-tier communication using security-group references.
-   Use Terraform variables and outputs for reusable configuration and
    deployment information.

## Architecture

``` text
                           Internet
                              |
                              v
                    Internet-facing ALB
                         HTTP : 80
                              |
                 +------------+------------+
                 |                         |
                 v                         v
          Public EC2 target         Private EC2 target
          Amazon Linux 2023         Amazon Linux 2023
          Nginx                     Nginx
                 |                         |
                 +------------+------------+
                              |
                    Private application tier
                              |
                              v
                    Amazon RDS PostgreSQL
                         TCP : 5432


 VPC: 10.0.0.0/16
 |
 +-- Public subnet 1:  10.0.1.0/24  (us-east-1a)
 |      +-- Internet Gateway route
 |      +-- NAT Gateway
 |      +-- Public EC2
 |
 +-- Public subnet 2:  10.0.2.0/24  (us-east-1b)
 |
 +-- Private subnet 1: 10.0.11.0/24 (us-east-1a)
 |      +-- Private EC2
 |      +-- Private DB subnet group
 |
 +-- Private subnet 2: 10.0.12.0/24 (us-east-1b)
        +-- Private DB subnet group
```

### Traffic Flow

1.  A client sends an HTTP request to the ALB DNS endpoint.
2.  The ALB listener accepts traffic on port `80`.
3.  The ALB forwards requests to healthy EC2 instances registered in its
    target group.
4.  Nginx responds with a host-identifying message to show which
    instance handled the request.
5.  Private-subnet resources use the NAT Gateway for outbound internet
    access; the NAT Gateway does not permit unsolicited inbound
    connections.
6.  The PostgreSQL database remains private and accepts port `5432`
    traffic only from the EC2 security group.

## AWS Resources

  -----------------------------------------------------------------------
  Resource                            Configuration / purpose
  ----------------------------------- -----------------------------------
  VPC                                 Custom VPC, CIDR `10.0.0.0/16`, DNS
                                      support and hostnames enabled.

  Public subnets                      `10.0.1.0/24` in `us-east-1a`;
                                      `10.0.2.0/24` in `us-east-1b`.

  Private subnets                     `10.0.11.0/24` in `us-east-1a`;
                                      `10.0.12.0/24` in `us-east-1b`.

  Internet Gateway                    Provides internet routing for
                                      public subnets.

  NAT Gateway                         Elastic IP-backed NAT Gateway in
                                      the first public subnet for
                                      private-subnet outbound access.

  EC2                                 Two `t3.micro` Amazon Linux 2023
                                      instances, one public and one
                                      private, both running Nginx.

  Application Load Balancer           Internet-facing ALB accepting HTTP
                                      traffic on port `80`.

  Target Group                        `tf-alb-tg`, HTTP port `80`,
                                      health-check path `/`.

  Amazon RDS                          PostgreSQL engine version `17`,
                                      private DB subnet group, public
                                      accessibility disabled, storage
                                      encryption enabled.

  Security Groups                     Restrict ALB, EC2, and RDS traffic
                                      using security-group references.
  -----------------------------------------------------------------------

> **Availability note:** The VPC subnets span two Availability Zones,
> but the documented deployment uses one NAT Gateway and the RDS
> configuration has `multi_az = false`. The topology therefore does not
> provide multi-AZ redundancy for every component.

## Terraform Project Structure

``` text
terraform-aws-infrastructure/
│
├── provider.tf
├── variable.tf
├── terraform.tfvars
├── main.tf
├── output.tf
└── .gitignore
```

  -----------------------------------------------------------------------
  File                                Responsibility
  ----------------------------------- -----------------------------------
  `provider.tf`                       Declares the Terraform AWS provider
                                      and target Region.

  `variable.tf`                       Declares variables for network
                                      CIDRs, instance settings, and
                                      database configuration.

  `terraform.tfvars`                  Supplies values for the declared
                                      variables.

  `main.tf`                           Defines the AWS infrastructure
                                      resources.

  `output.tf`                         Exposes outputs such as ALB DNS,
                                      VPC ID, EC2 IDs, and RDS endpoint.

   `.gitignore`                       Excludes Terraform working files, 
                                      state files, and sensitive files 
                                      from Git.

  -----------------------------------------------------------------------

## Prerequisites

-   An AWS account with permissions to create the required resources.
-   AWS CLI installed and configured.
-   Terraform CLI installed.
-   A terminal or IDE such as Visual Studio Code.

Verify the configured AWS identity:

``` bash
aws sts get-caller-identity
```

Check installed tools:

``` bash
terraform version
aws --version
```

## Deployment Guide

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd terraform-aws-infrastructure
```

### 2. Configure AWS authentication

Configure the AWS CLI using an appropriate credentials method:

``` bash
aws configure
aws sts get-caller-identity
```

Never commit AWS access keys or credentials to the repository.

### 3. Configure Terraform variables

Update `terraform.tfvars` with values for the variables declared in
`variable.tf`, including:

-   AWS Region.
-   VPC and subnet CIDR blocks.
-   EC2 instance and AMI configuration.
-   PostgreSQL database and instance settings.
-   Database username and password.

Use a secure secret-management approach for database credentials. Do not
commit real passwords or secrets in `terraform.tfvars`.

### 4. Initialize Terraform

``` bash
terraform init
```

### 5. Format and validate

``` bash
terraform fmt -recursive
terraform validate
```

### 6. Review the execution plan

``` bash
terraform plan
```

Review the resources and proposed changes before provisioning.

### 7. Provision the infrastructure

``` bash
terraform apply
```

Review and confirm the operation when prompted.

### 8. Retrieve deployment outputs

``` bash
terraform output
```

Outputs include information such as the ALB DNS name, EC2 instance IDs,
RDS endpoint, and VPC ID.

### 9. Test the Application Load Balancer

Use the ALB DNS name from Terraform outputs:

``` bash
curl http://<ALB-DNS-NAME>
```

Repeated requests should show responses from the registered targets,
such as:

``` text
Hello from Public EC2
Hello from Private EC2
```

The response depends on which healthy target the ALB selects. Check
target health in the EC2 Target Groups console if a target does not
receive traffic.

## Security Group Rules

  -----------------------------------------------------------------------
  Security Group          Inbound rule            Allowed source
  ----------------------- ----------------------- -----------------------
  ALB Security Group      HTTP `80`               `0.0.0.0/0`

  EC2 Security Group      HTTP `80`               ALB Security Group

  RDS PostgreSQL Security PostgreSQL `5432`       EC2 Security Group
  Group                                           
  -----------------------------------------------------------------------

Security design:

-   Public HTTP traffic enters through the ALB.
-   EC2 HTTP ingress is restricted to the ALB security group.
-   RDS ingress is restricted to the EC2 security group.
-   RDS is configured with `publicly_accessible = false`.
-   Private-subnet outbound internet access uses the NAT Gateway.
-   RDS storage encryption is enabled.

For production, consider HTTPS with AWS Certificate Manager, secure
database-secret management, appropriate backup retention, and tightly
controlled administrative access.

## Troubleshooting

### Issue 1: Incorrect variable reference for the second private subnet

**Problem:** The second private subnet referenced
`var.private_subnet_1_cidr`, causing a CIDR collision during plan
compilation.

**Solution:** Correct the resource to use `var.private_subnet_2_cidr`,
mapped to `10.0.12.0/24`.

### Issue 2: Incorrect EC2 ingress security-group reference

**Problem:** The EC2 ingress rule used `cidr_blocks` instead of a
security-group reference for the ALB source.

**Solution:** Reference the ALB security group:

``` hcl
security_groups = [aws_security_group.alb.id]
```

This restricts EC2 HTTP access to traffic originating from the ALB
security group.

### Issue 3: RDS Free Tier backup-retention restriction

**Problem:** The initial RDS deployment returned
`FreeTierRestrictionError` because the configured backup retention
period exceeded the limit available to the account's Free Tier
configuration.

**Solution used in this project:**

``` hcl
backup_retention_period = 0
```

After changing the setting, run `terraform plan` and `terraform apply`
again.

> A zero-day backup retention setting disables automated backups. It was
> used to satisfy the constraint encountered in this project; production
> databases should have an appropriate backup-retention policy.

## Terraform Lifecycle Commands

  -----------------------------------------------------------------------
  Command                             Purpose
  ----------------------------------- -----------------------------------
  `terraform init`                    Initializes the working directory
                                      and downloads providers.

  `terraform fmt -recursive`          Formats Terraform configuration
                                      files.

  `terraform validate`                Checks configuration syntax and
                                      consistency.

  `terraform plan`                    Previews infrastructure changes.

  `terraform apply`                   Creates or updates infrastructure.

  `terraform output`                  Displays configured outputs.

  `terraform destroy`                 Destroys resources managed by the
                                      configuration.

  -----------------------------------------------------------------------

When the environment is no longer required, review the resources and
remove them to avoid ongoing AWS charges:

``` bash
terraform destroy
```

Only run this command when you intend to delete the deployed
infrastructure.

## State File and Git Best Practices

Terraform state can contain sensitive infrastructure details and values.
Protect it carefully.

Recommended `.gitignore` entries:

``` gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

Commit a sanitized `terraform.tfvars.example` if you want to share
example values. Do not commit real variable files containing secrets.

For team or production use, configure a secure remote state backend with
state locking and appropriate access controls.

## Skills Demonstrated

-   Infrastructure as Code (IaC) using Terraform
-   HashiCorp Configuration Language (HCL)
-   AWS provider configuration and resource provisioning
-   VPC design, subnetting, and route-table configuration
-   Internet Gateway, NAT Gateway, and Elastic IP
-   Public and private EC2 deployment
-   Linux administration and Nginx bootstrapping with EC2 user data
-   Application Load Balancer and target-group health checks
-   Amazon RDS for PostgreSQL
-   Security-group chaining and network isolation
-   Terraform variables, outputs, validation, and lifecycle management
-   Infrastructure troubleshooting and cost awareness

## Conclusion

This project demonstrates how Terraform automates the provisioning of a
multi-tier AWS environment. It combines network segmentation, controlled
internet connectivity, EC2-based Nginx web servers, ALB traffic
distribution, and a private PostgreSQL database.

By defining infrastructure as code, the environment can be reviewed,
version-controlled, reproduced, and managed through a consistent
Terraform workflow.

------------------------------------------------------------------------

**Before publishing:** Replace `<your-repository-url>` with your GitHub
repository URL. Add any repository-specific source-code paths or
deployment details that are not covered here. Never commit AWS
credentials, database passwords, Terraform state files, or sensitive
account information.
