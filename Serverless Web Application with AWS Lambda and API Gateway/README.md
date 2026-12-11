# Serverless Web Application with AWS Lambda and API Gateway

## Project Overview

Designed and developed a secure, serverless file management application
that allows users to register, verify their email addresses, log in, and
manage files through a React-based web dashboard. The application uses
Amazon Cognito for user authentication, Amazon API Gateway and AWS
Lambda for backend APIs, Amazon S3 for private file storage, and Amazon
DynamoDB for file metadata.

The backend is implemented using Python 3.12 Lambda functions.
Authenticated frontend requests carry Cognito JWT access tokens, which
are validated by an API Gateway JWT authorizer. For file transfers, the
backend generates temporary S3 presigned URLs so browsers can upload and
download files directly without exposing AWS credentials or routing file
contents through API Gateway and Lambda.

The application supports user-isolated file storage and metadata, file
listing and search, secure downloads, and file deletion. The
architecture uses managed AWS services to provide a scalable serverless
application without maintaining application servers.

## Project Objectives and Scope

-   Develop a secure, serverless file management application with a
    React frontend.
-   Support user registration, email verification, login, and logout
    through Amazon Cognito.
-   Protect backend API routes using Cognito JWT access-token
    authorization.
-   Upload files directly from the browser to a private Amazon S3 bucket
    using presigned PUT URLs.
-   Store file metadata in Amazon DynamoDB.
-   Isolate file records and S3 objects by authenticated user identity.
-   List and search a user's uploaded files.
-   Generate temporary presigned GET URLs for secure file downloads.
-   Delete the selected S3 object and its corresponding DynamoDB
    metadata.
-   Use IAM execution roles and restricted permissions for backend
    access to AWS resources.

## AWS Services and Technologies Used

  -----------------------------------------------------------------------
  Service / technology                Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon Cognito**                  Provides user registration, email
                                      verification, login, logout, and
                                      JWT token generation through a User
                                      Pool and browser-based application
                                      client.

  **Amazon API Gateway (HTTP API)**   Exposes REST-style HTTP routes,
                                      integrates frontend requests with
                                      Lambda functions, and validates
                                      Cognito JWTs using a JWT
                                      authorizer.

  **AWS Lambda**                      Runs the Python backend functions
                                      for upload URL generation, metadata
                                      persistence, file listing, download
                                      URL generation, and file deletion.

  **Amazon S3**                       Stores uploaded files in a private
                                      bucket. Browser uploads and
                                      downloads use temporary presigned
                                      URLs.

  **Amazon DynamoDB**                 Stores file metadata, including
                                      user ID, file ID, file name, size,
                                      content type, S3 object key, ETag,
                                      and upload timestamp.

  **AWS IAM**                         Provides the Lambda execution role
                                      and scoped permissions to access
                                      S3, DynamoDB, and CloudWatch Logs
                                      without hard-coded AWS credentials.

  **Amazon CloudWatch**               Stores Lambda execution logs and
                                      supports backend troubleshooting
                                      and operational visibility.

  **React.js**                        Provides the web dashboard for
                                      authentication and file management.

  **Vite**                            Provides the React frontend
                                      development and build environment.

  **AWS Amplify**                     Integrates the React application
                                      with Cognito authentication and
                                      retrieves the current user's
                                      authentication session.

  **Python 3.12**                     Implements the backend Lambda
                                      functions.

  **AWS SDK for Python (Boto3)**      Enables Lambda functions to
                                      interact with S3 and DynamoDB.

  **Node.js and npm**                 Support the local frontend
                                      development environment and
                                      dependency management.
  -----------------------------------------------------------------------

## Architecture

<img width="1400" height="933" alt="serverless web app using aws lambda and api gateway" src="https://github.com/user-attachments/assets/6ac94d99-8c5d-4363-8aac-06cc0caa8443" />


``` text
                         User / Browser
                               |
                               v
                     React Web Application
                               |
                 +-------------+--------------+
                 |                            |
                 v                            v
        Amazon Cognito                 Amazon API Gateway
        User Pool                      HTTP API
        Registration / Login           JWT Authorizer
        Email Verification             Cognito Access Token
                                              |
                                       Authorized Requests
                                              |
                                              v
                                      AWS Lambda Functions
                                      (Python 3.12)
                                              |
                 +----------------------------+-------------------------+
                 |              |             |             |           |
                 v              v             v             v           v
          generate_upload   save_metadata  list_files  generate_    delete_file
          _url                                           download_url
                 |              |             |             |           |
                 |              +-------------+-------------+-----------+
                 |                            |
                 v                            v
          S3 Presigned PUT              Amazon DynamoDB
             URL                        File Metadata
                 |
          Browser uploads
          directly to S3
                 |
                 v
          +-----------------------------+
          | Amazon S3                   |
          | Private File Storage        |
          | User-specific object keys   |
          +-----------------------------+
                 ^
                 |
          S3 Presigned GET URL
          for authorized downloads

          Lambda execution logs --> Amazon CloudWatch
          Lambda permissions     --> AWS IAM
```

The architecture diagram on page 2 of the project PDF shows the main
integration between Cognito, API Gateway, Lambda, S3, and DynamoDB. The
implemented application adds JWT authorization to the API routes and
uses presigned S3 URLs for direct browser-to-S3 file transfers.

## Core AWS Architecture Components

### User Authentication -- Amazon Cognito

-   A Cognito User Pool in the Mumbai Region (`ap-south-1`) manages
    application users.
-   Email-based sign-in and self-registration are enabled.
-   Email verification is part of the registration flow.
-   A public application client is used for the browser-based React
    single-page application; it does not use a client secret.
-   Cognito issues JWT tokens after successful authentication.
-   AWS Amplify integrates Cognito authentication into the React
    frontend.

### API Layer -- Amazon API Gateway

-   HTTP API name: `ServerlessFileManagerAPI`.
-   Connects frontend requests to the corresponding Lambda functions.
-   Uses five Lambda integrations and their associated API routes.
-   A Cognito-based JWT authorizer protects all five routes.
-   Requests must include a valid Cognito access token in the
    `Authorization` header using the Bearer token format.
-   Payload format version: `2.0`.

### Backend Processing -- AWS Lambda

Five Python 3.12 Lambda functions handle the application's backend
operations.

  -----------------------------------------------------------------------
  Lambda function                     Responsibility
  ----------------------------------- -----------------------------------
  `generate_upload_url`               Reads the authenticated user's
                                      Cognito identity, generates a
                                      unique file ID and user-specific S3
                                      object key, and returns a temporary
                                      presigned S3 PUT URL.

  `save_metadata`                     Validates the authenticated user
                                      and uploaded S3 object, checks
                                      object details with S3
                                      `head_object`, and saves file
                                      metadata to DynamoDB. A conditional
                                      write prevents duplicate file
                                      records.

  `list_files`                        Queries DynamoDB using the
                                      authenticated user's `userId`
                                      partition key and returns that
                                      user's file records in JSON, with
                                      pagination support through
                                      `nextToken`.

  `generate_download_url`             Retrieves file metadata, verifies
                                      that the requested object belongs
                                      to the authenticated user, and
                                      generates a temporary S3 presigned
                                      GET URL.

  `delete_file`                       Validates file ownership, deletes
                                      the S3 object, and removes the
                                      corresponding DynamoDB metadata
                                      record.
  -----------------------------------------------------------------------

### File Storage -- Amazon S3

-   Bucket: `serverless-file-manager-7645`.
-   AWS Region: Mumbai (`ap-south-1`).
-   Stores user-uploaded files as private S3 objects.
-   Block Public Access is enabled.
-   Server-side encryption uses SSE-S3.
-   Bucket CORS permits browser-based upload and download requests from
    the React development origin.
-   User-specific object keys support separation of files between
    authenticated users.

### Metadata Management -- Amazon DynamoDB

-   Table: `ServerlessFileMetadata`.
-   Partition key: `userId` (String).
-   Sort key: `fileId` (String).
-   Capacity mode: On-demand.
-   Stores file name, content type, file size, S3 object key, ETag, and
    upload timestamp.
-   The `userId` partition key supports user-scoped file queries.

## API Routes and Lambda Integrations

  --------------------------------------------------------------------------------
  HTTP method       API route          Lambda function           Responsibility
  ----------------- ------------------ ------------------------- -----------------
  `POST`            `/upload-url`      `generate_upload_url`     Generates a
                                                                 temporary S3
                                                                 presigned PUT
                                                                 URL.

  `POST`            `/save-metadata`   `save_metadata`           Persists uploaded
                                                                 file metadata in
                                                                 DynamoDB.

  `GET`             `/files`           `list_files`              Lists the
                                                                 authenticated
                                                                 user's files.

  `POST`            `/download-url`    `generate_download_url`   Generates a
                                                                 temporary S3
                                                                 presigned GET URL
                                                                 after ownership
                                                                 validation.

  `DELETE`          `/files`           `delete_file`             Deletes the S3
                                                                 object and its
                                                                 DynamoDB
                                                                 metadata.
  --------------------------------------------------------------------------------

## Authentication and Authorization Design

The application uses Cognito authentication together with API Gateway
JWT authorization.

-   Users register with an email address and verify the email before
    signing in.
-   Cognito authenticates the user and issues JWT tokens.
-   The React frontend uses AWS Amplify's `fetchAuthSession` function to
    retrieve the current access token.
-   The frontend sends the token in the HTTP `Authorization` header as a
    Bearer token.
-   API Gateway validates the JWT using the configured Cognito issuer
    and app-client audience.
-   All five API routes are protected by the JWT authorizer.
-   Lambda functions use the authenticated Cognito identity to scope
    file operations to the correct user.

This design ensures that a user cannot access another user's file simply
by supplying a different file ID or S3 object key.

## Secure File Upload and Download

### File Upload -- Presigned S3 PUT URL

The upload workflow separates API processing from the actual file
transfer:

1.  The React frontend requests an upload URL from `POST /upload-url`.
2.  The Lambda function validates the authenticated user and generates a
    unique, user-specific S3 object key.
3.  The backend returns a temporary S3 presigned PUT URL.
4.  The browser uploads the file directly to the private S3 bucket using
    the presigned URL.
5.  After the upload succeeds, the frontend calls `POST /save-metadata`.
6.  The metadata Lambda verifies the S3 object and stores its details in
    DynamoDB.

The file payload does not pass through API Gateway or Lambda.

### File Download -- Presigned S3 GET URL

1.  The frontend requests a download URL using the file ID.
2.  The backend retrieves the corresponding metadata from DynamoDB.
3.  The Lambda function validates that the file belongs to the
    authenticated user.
4.  The backend generates a temporary S3 presigned GET URL.
5.  The frontend uses the URL to download the private S3 object.

### File Deletion

-   The frontend sends the selected file ID to `DELETE /files`.
-   The backend retrieves the file metadata and validates ownership.
-   The corresponding S3 object is deleted.
-   The associated DynamoDB metadata record is deleted.
-   The dashboard updates its displayed file list after successful
    deletion.

## IAM and Security Design

-   Lambda functions use the execution role
    `ServerlessFileManagerLambdaRole`.
-   The AWS-managed `AWSLambdaBasicExecutionRole` policy provides
    CloudWatch logging permissions.
-   A custom IAM policy grants the required S3 access under the
    `users/*` object prefix and access to the `ServerlessFileMetadata`
    DynamoDB table.
-   Lambda accesses AWS resources through its execution role rather than
    hard-coded AWS credentials.
-   The S3 bucket is private, with Block Public Access enabled and
    SSE-S3 encryption configured.
-   API Gateway's JWT authorizer protects all five backend routes.
-   User identity and ownership checks are applied to file operations.
-   Browser-to-S3 requests are supported through the configured bucket
    CORS policy.

## Frontend and Application Integration

-   Frontend framework: React.js.
-   Development and build tooling: Vite, Node.js, and npm.
-   AWS authentication integration: AWS Amplify.
-   Dashboard features include registration, email confirmation, login,
    logout, file upload, file listing, file-name search, download, and
    deletion.
-   A reusable React API service communicates with API Gateway.
-   The frontend obtains the Cognito access token through Amplify and
    includes it in authenticated API requests.
-   The documented local development CORS origin is
    `http://localhost:5173`.

## Key Architecture Benefits

-   **Serverless backend:** Lambda runs application logic without
    managing application servers.
-   **Managed API layer:** API Gateway exposes HTTP endpoints and
    integrates them with backend functions.
-   **Secure authentication:** Cognito handles user registration, email
    verification, and login.
-   **JWT-based API protection:** API Gateway validates access tokens
    before invoking protected backend operations.
-   **Private file storage:** S3 stores files without requiring public
    bucket access.
-   **Efficient file transfer:** Presigned URLs allow direct
    browser-to-S3 uploads and downloads.
-   **User data isolation:** Cognito identity and DynamoDB's `userId`
    partition key support user-scoped file access.
-   **Managed metadata storage:** DynamoDB stores file details
    independently of the file objects.
-   **Least-privilege access:** IAM execution roles provide the backend
    with the required AWS permissions.
-   **On-demand database capacity:** DynamoDB capacity is managed
    automatically through on-demand mode.

## Project Outcome

Implemented a secure serverless file management application that
integrates React, Amazon Cognito, API Gateway, AWS Lambda, Amazon S3,
and DynamoDB.

The application supports user registration, email verification, login,
authenticated API requests, direct file uploads using presigned S3 PUT
URLs, metadata storage, file listing and search, secure downloads using
presigned GET URLs, and file deletion. File records and object access
are scoped to the authenticated user.

The project PDF documents successful Cognito registration and login,
file uploads, DynamoDB metadata storage, file listing, download URL
generation, and JWT authorization. It also shows that API requests
without a valid token are rejected by API Gateway.

## Skills Demonstrated

-   AWS serverless application architecture
-   Amazon Cognito User Pools and authentication
-   JWT access-token integration and authorization
-   Amazon API Gateway HTTP APIs
-   API Gateway JWT authorizers
-   AWS Lambda with Python 3.12
-   Amazon S3 private object storage
-   S3 presigned PUT and GET URLs
-   Amazon DynamoDB data modelling and on-demand capacity
-   IAM execution roles and least-privilege permissions
-   React.js and Vite frontend development
-   AWS Amplify authentication integration
-   Boto3 and AWS SDK integration
-   CORS configuration
-   Secure file upload, download, listing, search, and deletion
-   User-level data isolation

------------------------------------------------------------------------

**Architecture note:** The implemented solution uses API Gateway HTTP
API, five Python Lambda functions, Cognito JWT authorization, S3
presigned URLs, and DynamoDB metadata storage. The traditional
three-tier and container-based approaches in the source PDF are
alternative methodologies, not components of this project.
