# Automated AWS Cost Monitoring & Enriched Budget Alerts

A serverless AWS cost-monitoring solution that tracks monthly cloud
spending and sends enriched email alerts when actual costs cross a
configured budget threshold. Instead of sending only a basic threshold
notification, the workflow queries AWS Cost Explorer and includes a
service-level spending breakdown in an HTML email.

## Project Overview

This project uses **AWS Budgets, Amazon SNS, AWS Lambda, AWS Cost
Explorer, Amazon SES, and AWS IAM** to automate budget monitoring and
billing notifications.

When actual AWS spending reaches the configured threshold (80% in the
documented implementation), AWS Budgets publishes an alert to an SNS
topic. SNS invokes the Lambda function, which processes the
notification, retrieves billing details from Cost Explorer, formats the
information into an HTML email, and sends it to the configured
recipients through SES.

### Objectives

-   Monitor actual AWS spending against a predefined monthly budget.
-   Trigger an automated workflow when a budget threshold is breached.
-   Decouple alert delivery from processing logic using Amazon SNS.
-   Retrieve contextual billing information from AWS Cost Explorer.
-   Send structured, readable HTML email notifications using Amazon SES.
-   Apply least-privilege IAM permissions to the Lambda execution role.
-   Validate the end-to-end flow from budget threshold to email
    delivery.

## AWS Services Used

  -----------------------------------------------------------------------
  AWS service                         Purpose
  ----------------------------------- -----------------------------------
  **AWS Budgets**                     Tracks actual spending against the
                                      configured monthly budget and
                                      triggers a notification when the
                                      threshold is reached.

  **Amazon SNS**                      Provides the pub/sub notification
                                      bridge between AWS Budgets and
                                      Lambda.

  **AWS Lambda**                      Runs the Python 3.14 function to
                                      process the alert, query billing
                                      data, and prepare the email.

  **AWS Cost Explorer**               Provides programmatic cost and
                                      usage information, including
                                      breakdowns by dimensions such as
                                      service and tags.

  **Amazon SES**                      Sends the enriched HTML
                                      budget-alert email to verified
                                      recipients.

  **AWS IAM**                         Controls the Lambda execution role
                                      and the permissions required to
                                      access the AWS services.
  -----------------------------------------------------------------------

## Architecture and Workflow

### Primary event-driven workflow

<img width="620" height="322" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/3ce187ed-6f43-408c-81f3-112c3a67e044" />

``` text
                 Monthly AWS spending
                          |
                          v
                     AWS Budgets
                  (80% threshold alert)
                          |
                          v
                     Amazon SNS
                  (Budget-Alert-Topic)
                          |
                          v
                     AWS Lambda
                    (Python 3.14)
                      /       \
                     v         v
            AWS Cost Explorer  Format HTML report
             (cost breakdown)       |
                     \              /
                      v            v
                       Amazon SES
                           |
                           v
                  Stakeholder email
             (enriched budget notification)
```

### Workflow steps

1.  AWS Budgets monitors actual spending against the monthly budget.
2.  When the configured threshold is reached, AWS Budgets publishes a
    notification to the SNS topic.
3.  The SNS topic invokes the subscribed Lambda function.
4.  Lambda processes the incoming budget notification and queries Cost
    Explorer for billing details.
5.  Lambda formats the relevant cost information into an HTML email.
6.  Amazon SES sends the enriched notification to the configured
    recipient.

## Implementation

The following steps reflect the implementation documented for this
project.

### 1. Configure Amazon SES

-   Open the Amazon SES console in the AWS Region used by the Lambda
    function.
-   Verify the sender email identity.
-   Verify the recipient email identity when the SES account is in the
    sandbox.
-   Use these verified identities when configuring the email-sending
    logic.

> **Important:** In the SES sandbox, recipients must be verified in the
> same Region. Production access may be required to send to unverified
> recipients.

### 2. Create the SNS topic

-   Create a standard SNS topic named `Budget-Alert-Topic`.
-   Configure its access policy to allow AWS Budgets to publish
    notifications.
-   Create a Lambda subscription for the topic.
-   Confirm that the subscription is active.

### 3. Create the IAM execution role

Create an IAM role named `AWS-Cost-Monitor-Lambda-Role` for the Lambda
function.

Attach a custom policy that grants only the permissions needed by the
function. The documented policy covers:

-   Cost Explorer read access, including `ce:GetCostAndUsage`.
-   SES email sending, including `ses:SendEmail`.
-   CloudWatch Logs permissions for creating log streams and writing log
    events.

Review the exact resources and actions required by your implementation
before deployment. Avoid granting broad permissions that the function
does not need.

### 4. Create the Lambda function

-   Create a Lambda function using the Python 3.14 runtime.
-   Configure it to use the `AWS-Cost-Monitor-Lambda-Role` execution
    role.
-   Add the Python code that parses the SNS budget notification, queries
    Cost Explorer, builds the HTML report, and sends the email through
    SES.
-   Configure the SNS topic as a Lambda trigger.

### 5. Test the Lambda function

-   Run a test event from the Lambda console.
-   Verify that the function can process the event and retrieve Cost
    Explorer data.
-   Check the Lambda execution result and CloudWatch logs.
-   Confirm that the formatted email reaches the verified recipient's
    inbox.

### 6. Configure AWS Budgets

-   Create a monthly cost budget.
-   Configure an alert based on **actual cost**.
-   Set the threshold to **80% of the budget** for the documented setup.
-   Select the SNS topic `Budget-Alert-Topic` as the notification
    target.
-   Save the budget and alert configuration.

### 7. Validate the end-to-end workflow

Confirm each integration:

-   AWS Budgets is configured with the intended threshold.
-   The budget notification is published to SNS.
-   SNS invokes the Lambda function.
-   Lambda successfully queries Cost Explorer.
-   SES sends the enriched HTML email.
-   The recipient receives the notification.

## Example Notification

The email is intended to provide more context than a basic threshold
alert. It can include:

-   The budget-alert status.
-   The spending information retrieved from Cost Explorer.
-   A breakdown of costs by AWS service and, where configured, tags.

The exact fields and layout depend on the Lambda function's
implementation and the Cost Explorer query.

## Alternative Reporting Approaches

The project document also describes two alternative approaches:

### Native AWS Budgets email notifications

AWS Budgets can send its built-in email notification directly to
recipients. This is simpler and does not require Lambda or SNS
integration, but it does not provide the same customized Cost Explorer
breakdown.

### Scheduled reporting with EventBridge and Lambda

An EventBridge schedule can invoke Lambda at a fixed interval (for
example, weekly) to query Cost Explorer and send a regular spending
report. This is a proactive scheduled report rather than an alert that
depends on a budget threshold breach.

These are alternatives to, or possible extensions of, the primary
SNS-triggered budget-alert workflow.

## Troubleshooting

  -----------------------------------------------------------------------
  Issue                               Possible resolution
  ----------------------------------- -----------------------------------
  **SES `MessageRejected` error**     Verify the sender and recipient
                                      email identities in the exact SES
                                      Region used by the Lambda function.
                                      If SES is in the sandbox,
                                      recipients must also be verified.

  **Lambda succeeds but no email      Check the Junk or Spam folder. Also
  appears in the inbox**              review SES sending activity and the
                                      Lambda/CloudWatch logs.

  **Lambda cannot retrieve cost       Confirm that the execution role
  data**                              grants the required Cost Explorer
                                      read permissions and that the
                                      function is calling the intended
                                      billing period and dimensions.

  **Budget alert does not invoke      Check the AWS Budgets notification
  Lambda**                            threshold, SNS topic selection, SNS
                                      access policy, and Lambda
                                      subscription status.
  -----------------------------------------------------------------------

## Security Considerations

-   Follow the principle of least privilege for the Lambda execution
    role.
-   Restrict SES sending permissions to the identities and resources
    required by the implementation where supported.
-   Keep the SNS topic policy limited to the required publisher.
-   Do not hard-code credentials, access keys, or sensitive account
    information in the Lambda code.
-   Review CloudWatch logs to ensure sensitive billing or account
    information is not unnecessarily exposed.

## Skills Demonstrated

-   AWS serverless architecture
-   Event-driven automation
-   AWS Budgets and cloud cost monitoring
-   Amazon SNS pub/sub integration
-   AWS Lambda and Python scripting
-   AWS Cost Explorer API usage with `boto3`
-   Amazon SES email notifications
-   IAM roles and least-privilege permissions
-   CloudWatch logging and troubleshooting

## Conclusion

This project demonstrates an automated, serverless approach to AWS cost
monitoring. By connecting AWS Budgets with SNS and Lambda, enriching
alerts with Cost Explorer data, and delivering the result through SES,
it provides stakeholders with actionable billing context when spending
reaches a configured threshold.

------------------------------------------------------------------------

**Note:** This README documents the architecture and implementation
described in the project document. Add your repository-specific
source-code paths, deployment instructions, screenshots, and any
environment variables after publishing those materials to the
repository. Do not commit AWS credentials, account identifiers, or other
secrets.
