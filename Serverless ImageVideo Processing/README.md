# Serverless Image Processing with AWS Lambda, Step Functions and Rekognition

## Project Overview

Designed and implemented an event-driven, serverless image-processing
platform using Amazon S3, AWS Lambda, Amazon EventBridge, AWS Step
Functions, Amazon Rekognition, and Amazon SNS. When a user uploads an
image to the original S3 bucket, EventBridge detects the object-created
event and starts a Step Functions workflow.

The workflow invokes Python Lambda functions to validate and resize the
uploaded image into three variants---thumbnail, medium, and large---and
to analyze the original image using Amazon Rekognition. The generated
image variants and JSON metadata are stored in a separate S3 bucket.
Amazon SNS sends email notifications to report successful or failed
processing.

The solution uses AWS managed services for event detection, compute,
workflow orchestration, image analysis, object storage, and
notifications, without requiring dedicated image-processing servers.

## Project Objectives and Scope

-   Build an event-driven image-processing pipeline using AWS serverless
    services.
-   Automatically initiate processing when an image is uploaded to an S3
    bucket.
-   Validate uploaded image events, file types, file sizes, and image
    integrity.
-   Resize uploaded images into thumbnail, medium, and large variants
    using Python and Pillow.
-   Analyze original images with Amazon Rekognition to identify labels
    and visual details.
-   Store resized images and extracted metadata in a dedicated S3
    bucket.
-   Save Rekognition results as structured JSON files.
-   Orchestrate processing tasks and error handling through AWS Step
    Functions.
-   Use Amazon SNS to send success and failure email notifications.
-   Apply IAM least-privilege permissions and secure S3 bucket
    configurations.

## AWS Services Used and Responsibilities

  -----------------------------------------------------------------------
  AWS service / component             Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon S3**                       Stores original image uploads,
                                      resized image variants, and JSON
                                      analysis results in separate
                                      buckets.

  **AWS Lambda**                      Runs the Python processing logic.
                                      `image-resizer-lambda` validates
                                      and resizes images;
                                      `image-analyzer-lambda` invokes
                                      Rekognition and stores analysis
                                      metadata.

  **AWS EventBridge**                 Detects S3 object-created events
                                      matching the configured source
                                      bucket and `uploads/` prefix, then
                                      starts the Step Functions state
                                      machine.

  **AWS Step Functions**              Orchestrates the processing
                                      workflow, controls task sequence
                                      and data flow, and manages retry,
                                      catch, success, and failure paths.

  **Amazon Rekognition**              Analyzes original images and
                                      detects labels, objects, and other
                                      visual information with confidence
                                      values.

  **Amazon SNS**                      Publishes processing success or
                                      failure notifications to subscribed
                                      endpoints, including email.

  **AWS IAM**                         Provides dedicated execution roles
                                      and scoped permissions for Lambda
                                      functions, Step Functions, and
                                      EventBridge.

  **Amazon CloudWatch**               Supports Lambda and workflow
                                      operational logging through AWS
                                      service integrations and execution
                                      monitoring.

  **Python and Pillow**               Implement image validation, image
                                      manipulation, and generation of
                                      multiple resized variants.

  **Boto3**                           Allows the Python analyzer Lambda
                                      to call Amazon Rekognition and
                                      interact with AWS services.

  -----------------------------------------------------------------------

## Architecture

<img width="1086" height="620" alt="workflow" src="https://github.com/user-attachments/assets/b54c3e0f-e26a-4fb7-9b2c-4cbfe3005899" />


``` text
                     User uploads an image
                              |
                              v
                 +--------------------------+
                 | Amazon S3                 |
                 | Original Images Bucket    |
                 | uploads/                  |
                 +--------------------------+
                              |
                    S3 Object-Created Event
                              |
                              v
                 +--------------------------+
                 | Amazon EventBridge       |
                 | s3-image-upload-trigger  |
                 +--------------------------+
                              |
                       StartExecution
                              |
                              v
                 +--------------------------+
                 | AWS Step Functions       |
                 | image-processing-        |
                 | workflow                 |
                 +--------------------------+
                              |
                              v
                 +--------------------------+
                 | image-resizer-lambda     |
                 | Python + Pillow          |
                 |                          |
                 | Validate and resize      |
                 +--------------------------+
                              |
                              v
                 +--------------------------+
                 | image-analyzer-lambda    |
                 | Python + Boto3           |
                 |                          |
                 | Amazon Rekognition       |
                 | DetectLabels             |
                 +--------------------------+
                              |
                 +------------+-------------+
                 |                          |
                 v                          v
       +--------------------+     +----------------------+
       | Amazon S3          |     | Amazon SNS            |
       | Processed Images   |     | Success / Failure     |
       | processed/         |     | Email Notifications   |
       +--------------------+     +----------------------+
                 |
                 v
       +--------------------+
       | Amazon S3          |
       | JSON Metadata     |
       | results/          |
       +--------------------+
```

The architecture diagram on page 3 of the project PDF shows the complete
event-driven flow: users upload images to the original S3 bucket,
EventBridge triggers the Step Functions workflow, Lambda functions
perform resizing and AI-based analysis, and outputs are stored in the
processed S3 bucket. SNS delivers workflow notifications.

## S3 Storage Architecture

Two dedicated S3 buckets separate source files from generated outputs.

  ------------------------------------------------------------------------------------
  Bucket                               Purpose                 Key prefixes
  ------------------------------------ ----------------------- -----------------------
  `serverless-original-images-2026`    Stores user-uploaded    `uploads/`
                                       source images.          

  `serverless-processed-images-2026`   Stores resized image    `processed/`,
                                       variants and analysis   `results/`
                                       metadata.               
  ------------------------------------------------------------------------------------

**Storage security and configuration:** - Block Public Access is
enabled. - Server-side encryption uses SSE-S3. - HTTPS-only bucket
policies are applied. - Versioning is enabled on the original images
bucket. - Original uploads and generated outputs are kept in separate
buckets.

## Image Processing and AI Analysis

### Image Resizing -- `image-resizer-lambda`

The Python Lambda function uses Pillow to process source images.

-   Validates the incoming S3 event and expected bucket/prefix.
-   Checks file extension and configured size limits.
-   Performs image integrity and pixel validation.
-   Generates three image variants: **thumbnail**, **medium**, and
    **large**.
-   Uploads the generated variants under the `processed/` prefix in the
    processed bucket.

Documented Lambda configuration: - Memory: `512 MB` - Timeout:
`30 seconds` - Ephemeral storage: `512 MB` - Environment variables:
`ORIGINAL_BUCKET`, `PROCESSED_BUCKET`, `MAX_IMAGE_SIZE_MB`

### Image Analysis -- `image-analyzer-lambda`

The analyzer Lambda uses Boto3 to call Amazon Rekognition's
`DetectLabels` API against the original S3 image.

-   Detects recognizable labels and objects in the image.
-   Collects detected label names and confidence values.
-   Serializes the analysis output as JSON.
-   Stores the JSON result under the `results/` prefix in the processed
    bucket.

Documented Lambda configuration: - Memory: `512 MB` - Timeout:
`30 seconds` - Ephemeral storage: `512 MB` - Uses the configured
original and processed bucket settings and a `10 MB` maximum input size
setting.

## Workflow Orchestration -- AWS Step Functions

The Standard state machine is named `image-processing-workflow`.

Its successful processing path is:

``` text
Start
  |
  v
ResizeImage
  |
  v
AnalyzeImage
  |
  v
SendSuccessNotification
  |
  v
ProcessingCompleted
```

The workflow also includes retry and catch handling for processing
failures. Handled failures are routed to the failure-notification task
and then to the `ProcessingFailed` state.

This separates individual processing responsibilities into independent
Lambda tasks while Step Functions coordinates their execution and
failure handling.

## Event-Driven Trigger -- Amazon EventBridge

-   S3 EventBridge event delivery is enabled on
    `serverless-original-images-2026`.
-   The EventBridge rule is named `s3-image-upload-trigger`.
-   The rule filters object-created events for the original bucket and
    `uploads/` prefix.
-   The rule targets the `image-processing-workflow` state machine.
-   An input transformer converts the EventBridge event into the S3
    Records structure expected by the Lambda event-handling code.
-   The EventBridge target role has permission to start the state
    machine execution.

## IAM and Security Design

Dedicated IAM execution roles are used to keep service permissions
separated by responsibility.

  -----------------------------------------------------------------------
  IAM role / permission area          Responsibility
  ----------------------------------- -----------------------------------
  **Image resizer Lambda role**       Read source objects from the
                                      original bucket and write resized
                                      objects under `processed/`.

  **Image analyzer Lambda role**      Read original images, call
                                      `rekognition:DetectLabels`, and
                                      write JSON metadata under
                                      `results/`.

  **Step Functions execution role**   Invoke both Lambda functions and
                                      publish messages to the SNS topic.

  **EventBridge target role**         Start executions of the
                                      `image-processing-workflow` state
                                      machine.
  -----------------------------------------------------------------------

Additional security controls include: - S3 Block Public Access. - SSE-S3
server-side encryption. - HTTPS-only bucket policies. - Prefix-scoped S3
access permissions. - Separate execution roles for individual processing
components.

## Notifications -- Amazon SNS

The SNS topic `image-processing-notifications` is used for workflow
notifications.

-   An email subscription receives processing notifications.
-   The subscription is confirmed before notification delivery.
-   The Step Functions execution role is permitted to publish to the
    topic.
-   The workflow uses notification states for both successful and failed
    processing.

## Key Architecture Benefits

-   **Event-driven processing:** Image processing starts automatically
    when a source image is uploaded.
-   **Serverless execution:** Lambda runs processing code without
    managing dedicated servers.
-   **Workflow orchestration:** Step Functions coordinates processing
    order, retries, and failure handling.
-   **Automated image transformation:** Pillow generates thumbnail,
    medium, and large image variants.
-   **AI-powered analysis:** Rekognition identifies labels and objects
    and returns confidence values.
-   **Structured metadata:** Image analysis results are stored as JSON
    objects in S3.
-   **Operational notifications:** SNS sends email notifications for
    successful and failed workflow executions.
-   **Security by design:** IAM roles, private S3 buckets, encryption,
    and HTTPS-only policies control access.
-   **Independent storage layers:** Original images and processed
    outputs are stored separately.

## Project Outcome

Implemented an automated serverless image-processing workflow across
Amazon S3, EventBridge, Step Functions, Lambda, Rekognition, and SNS.
Uploading an image to the `uploads/` prefix of the original bucket
automatically starts the workflow.

The processing pipeline generates thumbnail, medium, and large image
variants, analyzes the original image with Rekognition, and stores the
resulting image files and JSON metadata in the processed bucket. SNS
delivers success or failure email notifications based on the workflow
outcome.

The project documentation includes successful processing of uploaded
images and a configured invalid-input failure path. The screenshots on
pages 7--8 show the Step Functions execution completing the resize,
analysis, and notification states, along with generated image variants
and JSON metadata in the processed S3 bucket.

## Skills Demonstrated

-   AWS serverless architecture
-   Event-driven architecture with Amazon S3 and EventBridge
-   AWS Lambda with Python
-   Image processing using Pillow
-   AWS Step Functions and Amazon States Language (ASL)
-   Amazon Rekognition and `DetectLabels`
-   Boto3 integration with AWS services
-   Amazon SNS email notifications
-   S3 bucket security, encryption, and versioning
-   IAM execution roles and least-privilege policies
-   Workflow retries and failure handling
-   JSON metadata generation and S3 object management

------------------------------------------------------------------------

**Architecture note:** The implemented workflow uses EventBridge to
start Step Functions, which orchestrates the Lambda and SNS tasks. EC2
with cron jobs and S3-to-SQS processing are described in the source
document as alternative methodologies, not as components of the
implemented solution.
