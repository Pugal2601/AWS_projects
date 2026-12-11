# Automated Serverless EBS Snapshot Pipeline

## Project Overview

Designed and implemented an automated, serverless backup solution for
Amazon EC2 instance volumes using AWS Lambda and Amazon EventBridge
Scheduler. The pipeline runs a Python 3.12 Lambda function every five
minutes, identifies the EBS volumes attached to a configured target EC2
instance, and creates EBS snapshots without requiring a continuously
running backup server.

The Lambda function uses Boto3 to discover the target instance and its
attached block devices, then creates tagged snapshots of the associated
EBS volumes. Dedicated IAM policies restrict the deployment user, Lambda
execution role, and EventBridge Scheduler role to the permissions
required for their respective responsibilities.

The project demonstrates scheduled serverless automation, EC2 and EBS
resource discovery, automated snapshot creation, and least-privilege AWS
access control.

## Project Objectives and Scope

-   Automate EBS snapshot creation for a specific target EC2 instance.
-   Discover the target instance's attached EBS volumes dynamically.
-   Create snapshots of the attached volumes using a Python-based AWS
    Lambda function.
-   Trigger the backup function automatically at five-minute intervals
    using EventBridge Scheduler.
-   Apply tags to snapshots to identify and organize the automated
    backups.
-   Use dedicated IAM roles and restrictive policies for deployment,
    Lambda execution, and scheduled invocation.
-   Avoid maintaining a continuously running EC2 instance solely for
    backup scheduling.
-   Capture Lambda execution logs through Amazon CloudWatch.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **AWS IAM**                         Enforces least-privilege access. A
                                      restricted deployment-user policy
                                      controls setup operations, a Lambda
                                      execution role grants specific EC2
                                      and logging permissions, and an
                                      EventBridge role is authorized to
                                      invoke the function.

  **Amazon EC2**                      Provides the target virtual machine
                                      whose attached EBS volumes are
                                      selected for scheduled snapshot
                                      creation.

  **Amazon EBS**                      Provides persistent block storage
                                      for the target EC2 instance. EBS
                                      snapshots create point-in-time
                                      backups of the attached volumes.

  **AWS Lambda**                      Runs the Python 3.12 Boto3
                                      automation that reads the target
                                      instance ID, discovers attached
                                      block devices, and creates tagged
                                      EBS snapshots.

  **Amazon EventBridge Scheduler**    Invokes the Lambda function
                                      automatically every five minutes
                                      using a cron-based schedule.

  **Amazon CloudWatch**               Receives Lambda execution logs and
                                      provides visibility for
                                      troubleshooting scheduled backup
                                      activity.

  **Boto3**                           Allows the Lambda function to call
                                      EC2 APIs to describe instances and
                                      volumes, create EBS snapshots, and
                                      apply snapshot tags.
                                      
  -----------------------------------------------------------------------

## Architecture

``` text
                  Amazon EventBridge Scheduler
                    Schedule: every 5 minutes
                       Cron: 0/5 * * * ? *
                                |
                                | InvokeFunction
                                v
                    +--------------------------+
                    | AWS Lambda               |
                    | ebs-scheduled-snapshot   |
                    | Python 3.12 + Boto3      |
                    +--------------------------+
                                |
                     Read TARGET_INSTANCE_ID
                                |
                                v
                    +--------------------------+
                    | Amazon EC2 APIs          |
                    | DescribeInstances        |
                    | DescribeVolumes          |
                    +--------------------------+
                                |
                     Identify attached EBS
                         block devices
                                |
                                v
                    +--------------------------+
                    | Amazon EBS               |
                    | CreateSnapshot           |
                    | CreateTags               |
                    +--------------------------+
                                |
                    +-----------+-----------+
                    |           |           |
                    v           v           v
                Snapshot 1  Snapshot 2  Snapshot 3
                    |
                    v
             Amazon CloudWatch
             Lambda execution logs

       IAM controls permissions for:
       - Deployment and resource configuration
       - Lambda EC2 and CloudWatch operations
       - EventBridge Scheduler Lambda invocation
```

The architecture diagram on page 3 of the project PDF illustrates the
core event-driven flow: EventBridge triggers Lambda, and Lambda creates
multiple snapshots for the EBS volumes associated with the target EC2
instance.

## Core Architecture Components

### Target EC2 Instance

-   The project targets a specific running EC2 instance.
-   The target instance is configured through the Lambda environment
    variable `TARGET_INSTANCE_ID`.
-   The documented target instance ID is `i-041aca9bd1ed929e5`.
-   The Lambda function discovers the instance's attached block devices
    rather than relying on a hard-coded list of volume IDs.

### EBS Snapshot Automation -- AWS Lambda

-   Function name: `ebs-scheduled-snapshot`.
-   Runtime: Python 3.12.
-   Uses Boto3 and EC2 API operations to discover the target instance
    and its attached EBS volumes.
-   Creates snapshots for the discovered volumes.
-   Applies tags to the created snapshots for identification and
    organization.
-   Timeout: 30 seconds.
-   Environment variable: `TARGET_INSTANCE_ID`.

### Scheduled Execution -- EventBridge Scheduler

-   Schedule name: `ebs-snapshot-5min-rule`.
-   Schedule expression: `0/5 * * * ? *`.
-   Target: `ebs-scheduled-snapshot` Lambda function.
-   The scheduler invokes the function every five minutes, removing the
    need for manual snapshot initiation.

### Snapshot Storage -- Amazon EBS

-   EBS snapshots provide point-in-time backups of the target instance's
    attached volumes.
-   The Lambda function can create multiple snapshots during one
    execution when the instance has multiple attached EBS volumes.
-   Snapshot tags support identification of snapshots created by the
    automated pipeline.

## IAM and Least-Privilege Security Design

The project separates permissions according to the identity and service
performing each task.

  -----------------------------------------------------------------------
  IAM identity / policy               Responsibility
  ----------------------------------- -----------------------------------
  **Deployment user policy --         Restricts the deploying IAM user to
  `iamuser-lambda-policy`**           the specific setup, discovery, and
                                      management actions required for the
                                      Lambda and EventBridge resources.

  **Lambda execution role --          Allows the Lambda function to
  `EBSSnapshotLambdaRole`**           describe EC2 instances and EBS
                                      volumes, create snapshots, apply
                                      tags, and write execution logs.

  **Lambda inline policy --           Defines the restricted EC2 and
  `InlineEBSSnapshotPolicy`**         CloudWatch permissions used by the
                                      Lambda execution role.

  **EventBridge Scheduler execution   Allows the scheduler to invoke the
  role**                              designated Lambda function through
                                      `lambda:InvokeFunction`.

  **Scheduler inline policy --        Grants the explicit Lambda
  `AllowLambdaInvoke`**               invocation permission required by
                                      the EventBridge Scheduler role.
  -----------------------------------------------------------------------

### Restricted Lambda Permissions

The documented Lambda inline policy includes permissions for:

-   `ec2:DescribeInstances`
-   `ec2:DescribeVolumes`
-   Restricted `ec2:CreateSnapshot` and `ec2:CreateTags` operations
-   `logs:PutLogEvents`

The EventBridge Scheduler role separately receives
`lambda:InvokeFunction` permission for the target function. This
separates the permission to execute the backup logic from the permission
to schedule and invoke it.

## Key Architecture Benefits

-   **Automated backups:** EBS snapshots are created on a recurring
    schedule without manual intervention.
-   **Serverless execution:** Lambda performs the backup logic without a
    dedicated, continuously running backup server.
-   **Dynamic volume discovery:** The function identifies EBS volumes
    attached to the configured EC2 instance at runtime.
-   **Scheduled operation:** EventBridge Scheduler triggers the backup
    function every five minutes.
-   **Least-privilege security:** Separate IAM permissions restrict
    deployment, snapshot creation, logging, and scheduled invocation.
-   **Snapshot organization:** Tags help identify and manage snapshots
    generated by the automation.
-   **Operational visibility:** CloudWatch logs provide execution
    information for troubleshooting.

## Project Outcome

Implemented a scheduled serverless EBS backup pipeline using AWS Lambda
and EventBridge Scheduler. The `ebs-scheduled-snapshot` function runs
every five minutes, reads the configured target EC2 instance ID,
discovers its attached EBS volumes, and creates tagged snapshots.

The project also establishes separate IAM permissions for the deployment
user, Lambda execution role, and EventBridge Scheduler invocation role.
The project document records the creation of recurring snapshots and
describes resolving an invocation-permission issue by granting
`lambda:InvokeFunction` to the scheduler role.

## Skills Demonstrated

-   AWS serverless automation
-   AWS Lambda with Python 3.12
-   Boto3 and EC2 API integration
-   Amazon EC2 instance and EBS volume discovery
-   Amazon EBS snapshot management
-   Amazon EventBridge Scheduler and cron expressions
-   AWS IAM roles and inline policies
-   Principle of least privilege
-   Lambda environment configuration
-   CloudWatch logging and troubleshooting
-   Scheduled cloud backup architecture
-   Serverless operational automation

------------------------------------------------------------------------

**Architecture note:** The implemented solution uses EventBridge
Scheduler to invoke Lambda. The EC2, cron, and AWS CLI approach
described in the source PDF is an alternative methodology, not part of
the implemented pipeline. The documented schedule creates snapshots
every five minutes; the README does not claim snapshot retention,
lifecycle cleanup, cross-Region copying, or disaster-recovery
orchestration because these are not described as implemented features.
