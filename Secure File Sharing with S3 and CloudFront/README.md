# Secure File Sharing with Amazon S3 and CloudFront

## Project Overview

Designed and developed a secure, full-stack file-sharing application
using React, Node.js (Fastify), Amazon S3, and Amazon CloudFront. The
solution stores uploaded files in a private S3 bucket and provides
controlled file access through temporary, time-limited URLs.

The Fastify backend generates S3 presigned URLs for direct browser-to-S3
uploads, while CloudFront signed URLs authorize file downloads through
the CDN. CloudFront Origin Access Control (OAC) allows the distribution
to retrieve objects from the private S3 bucket without making the bucket
publicly accessible. IAM policies restrict backend permissions to the
required S3 operations.

The project establishes the core cloud infrastructure, backend APIs, and
React upload interface. Backend upload, file-listing, and
signed-download APIs were implemented and tested. Full frontend download
integration, user authentication, and production deployment remain
future scope.

## Project Objectives and Scope

-   Build a secure file-sharing application with a React frontend and
    Node.js Fastify backend.
-   Store uploaded files in a private Amazon S3 bucket.
-   Use S3 presigned PUT URLs to allow clients to upload files directly
    to S3 without exposing AWS credentials.
-   Deliver private files through Amazon CloudFront using signed URLs.
-   Configure CloudFront Origin Access Control to securely access the
    private S3 origin.
-   Apply IAM policies with restricted S3 upload and listing
    permissions.
-   Organize user files under controlled S3 prefixes.
-   Implement backend APIs for upload URL generation, file listing, and
    signed download URL generation.
-   Integrate the React upload interface with the backend and S3.
-   Configure CORS to permit browser-based uploads from the React
    development origin.

**Current scope:** Core AWS infrastructure, IAM permissions, backend
APIs, and the React file-upload interface are implemented and tested.
Full React download-flow validation, user authentication, and production
deployment are identified as future enhancements.

## AWS Services and Technologies Used

  -----------------------------------------------------------------------
  Service / technology                Responsibility in this project
  ----------------------------------- -----------------------------------
  **Amazon S3**                       Provides private, durable object
                                      storage for uploaded files. Bucket
                                      versioning and SSE-S3 encryption
                                      are enabled.

  **Amazon CloudFront**               Delivers private S3 objects through
                                      a globally distributed CDN and
                                      validates signed URLs before
                                      granting viewer access.

  **CloudFront Origin Access Control  Allows the CloudFront distribution
  (OAC)**                             to access objects in the private S3
                                      bucket. The bucket policy restricts
                                      `s3:GetObject` access to the
                                      specified distribution.

  **AWS IAM**                         Controls backend permissions
                                      through restricted policies,
                                      including S3 object upload and
                                      listing permissions.

  **CloudFront Public Keys and Key    Store the public key used by
  Groups**                            CloudFront to verify signed URLs
                                      and associate trusted keys with the
                                      distribution's viewer-access
                                      restriction.

  **Node.js and Fastify**             Implement the backend APIs that
                                      generate upload URLs, generate
                                      CloudFront signed download URLs,
                                      and list user files.

  **React**                           Provides the browser-based file
                                      upload interface and the planned
                                      file listing and download
                                      interface.

  **AWS SDK for JavaScript**          Generates S3 presigned upload URLs
                                      and interacts with S3 operations
                                      such as listing objects.

  **CloudFront Signer                 Generates time-limited CloudFront
  (`@aws-sdk/cloudfront-signer`)**    signed URLs using the RSA private
                                      key.

  **AWS CLI named profile**           Separates local development
                                      credentials from the default AWS
                                      CLI credentials.
  -----------------------------------------------------------------------

**Lambda@Edge note:** Lambda@Edge appears in the project's initial
service list, but the implementation details document CloudFront OAC and
signed URL authorization rather than a deployed Lambda@Edge function. It
is therefore not represented as an implemented component in this README.

## Architecture

<img width="2238" height="1080" alt="secure filesharing" src="https://github.com/user-attachments/assets/d0c02958-4be2-4cab-b0de-6cb266444fe5" />


``` text
                         User / Browser
                               |
                   Authentication / Authorization
                    (application-level responsibility)
                               |
                               v
                    React Frontend Application
                               |
                         API Requests
                               |
                               v
                    Node.js / Fastify Backend
                         |             |
          POST /upload-url             | POST /download-url
          GET /files                   |
                         |             |
                         v             v
                  AWS SDK for S3   CloudFront Signer
                         |         RSA Private Key
                         |             |
                         v             v
                  S3 Presigned     CloudFront
                  Upload URL       Signed URL
                         |             |
             Direct HTTP PUT           | Authorized file request
                         |             |
                         v             v
                 +-----------------------------+
                 |       Amazon CloudFront     |
                 |       Signed URL Check      |
                 |       Edge Locations        |
                 +-----------------------------+
                               |
                         Origin via OAC
                               |
                               v
                 +-----------------------------+
                 |          Amazon S3          |
                 |         Private Bucket      |
                 |  secure-file-sharing-11-2026|
                 +-----------------------------+

          IAM policies restrict backend S3 operations.
          S3 Block Public Access remains enabled.
```

The architecture diagram on page 2 of the project PDF shows the client
receiving a signed URL from the application, accessing CloudFront, and
CloudFront retrieving the private object from S3 through OAC. The
backend uses the AWS SDK to generate signed URLs; the browser does not
need direct AWS credentials.

## Core Application Components

### Private File Storage -- Amazon S3

-   Bucket: `secure-file-sharing-11-2026`.
-   Block Public Access: Enabled.
-   Default encryption: SSE-S3.
-   Bucket versioning: Enabled.
-   Uploaded files are stored as private S3 objects.
-   User files are organized under the `users/local-dev/` prefix for the
    documented development workflow.
-   Direct access to private S3 objects is denied; CloudFront accesses
    the origin through OAC.

### Secure Upload -- S3 Presigned URLs

The backend exposes `POST /upload-url`.

The endpoint:

-   Accepts a file name and content type.
-   Validates supported file types.
-   Generates a unique S3 object key.
-   Uses the AWS SDK `PutObjectCommand` to create a presigned upload
    URL.
-   Generates a temporary S3 presigned URL with a five-minute validity
    period.
-   Returns the object key and upload URL to the frontend.

The React application uses the returned URL to upload the selected file
directly to S3 with an HTTP `PUT` request. This avoids routing the file
payload through the backend and avoids exposing AWS credentials to the
browser.

### Secure Download -- CloudFront Signed URLs

The backend exposes `POST /download-url`.

The endpoint:

-   Accepts an S3 object key.
-   Validates that the key belongs to the permitted development prefix.
-   Constructs the CloudFront object URL.
-   Uses the RSA private key and CloudFront public key ID to generate a
    signed URL.
-   Sets a five-minute validity period.
-   Returns the signed URL to the client.

CloudFront validates the signature against the configured trusted key
group before allowing access to the requested object.

### File Listing -- Fastify API

The backend exposes `GET /files`.

The endpoint uses `ListObjectsV2Command` to list objects under
`users/local-dev/` and returns file metadata including:

-   Object keys and file names.
-   File sizes.
-   Last-modified timestamps.

The API was tested and returned previously uploaded objects. The
complete React dashboard and browser download flow remain a future
frontend milestone.

## IAM and Access-Control Design

### Restricted S3 Permissions

The project uses a dedicated IAM policy named
`SecureFileSharing-S3Upload-Policy` for restricted S3 operations.

-   `s3:PutObject` permits uploads to the designated user prefix.
-   `s3:ListBucket` permits listing only under `users/local-dev/`.
-   The policy is scoped to the required bucket and object prefix rather
    than granting broad S3 access.

### Local Development Identity

A dedicated IAM user named `secure-file-sharing-local-dev` is used for
local development, with a separate AWS CLI profile named
`secure-file-sharing`. This keeps the project's development credentials
separate from the default AWS CLI profile.

The project also defines an EC2-trusted IAM role/policy for a future
EC2-hosted backend deployment.

### CloudFront-to-S3 Access

-   S3 Block Public Access remains enabled.
-   The S3 bucket policy grants the CloudFront service principal
    `s3:GetObject`.
-   Access is restricted using the CloudFront distribution's
    `SourceArn`.
-   CloudFront OAC signs origin requests using SigV4.
-   CloudFront viewer access is restricted using a trusted key group.

## CloudFront Signed URL Security

The project uses an RSA key pair for CloudFront signed URL
authorization:

-   A 2048-bit RSA private/public key pair is generated.
-   The public key is uploaded to CloudFront as
    `secure-file-sharing-public-key`.
-   The public key is associated with the
    `secure-file-sharing-key-group`.
-   The key group is associated with the distribution's default cache
    behavior.
-   Viewer access restriction is enabled for that behavior.
-   The backend uses the private key to generate signed URLs; CloudFront
    uses the public key to validate them.

The private key must remain securely stored and must never be committed
to source control or exposed to the frontend.

## Backend API Summary

  -----------------------------------------------------------------------
  Method                  Endpoint                Responsibility
  ----------------------- ----------------------- -----------------------
  `POST`                  `/upload-url`           Validates file details
                                                  and returns a
                                                  five-minute S3
                                                  presigned upload URL
                                                  and object key.

  `GET`                   `/files`                Lists objects under the
                                                  authorized
                                                  `users/local-dev/`
                                                  prefix and returns file
                                                  metadata.

  `POST`                  `/download-url`         Validates an object key
                                                  and returns a
                                                  five-minute CloudFront
                                                  signed download URL.

  `GET`                   `/health`               Exposes backend health
                                                  status.
  -----------------------------------------------------------------------

## Key Architecture Benefits

-   **Private object storage:** S3 objects are not exposed through
    public bucket access.
-   **Credential isolation:** AWS credentials remain on the backend
    side; the browser receives only temporary URLs.
-   **Controlled uploads:** Presigned URLs allow time-limited direct
    uploads to S3.
-   **Authorized downloads:** CloudFront signed URLs restrict file
    access to requests with valid signatures.
-   **Secure origin access:** OAC lets CloudFront retrieve objects
    without opening the S3 bucket to the public.
-   **Least-privilege IAM:** Backend permissions are limited to required
    S3 actions and user prefixes.
-   **Efficient content delivery:** CloudFront serves files through
    globally distributed edge locations.
-   **Separated application layers:** React handles the user interface,
    Fastify handles authorization and URL generation, and S3 stores the
    file objects.

## Project Outcome

Implemented the core secure file-sharing workflow using React, Node.js
Fastify, Amazon S3, and CloudFront. The private S3 bucket is protected
by Block Public Access, SSE-S3 encryption, versioning, and a bucket
policy that permits origin access through CloudFront OAC.

The backend generates five-minute S3 presigned upload URLs, lists files
under the authorized development prefix, and generates five-minute
CloudFront signed download URLs. The documented tests confirmed
successful presigned uploads and CloudFront signed URL access, while
unsigned CloudFront access and direct access to private S3 objects
returned HTTP 403 as expected.

The React upload interface was connected to the Fastify backend and S3.
Full frontend download integration, user authentication, and production
deployment remain future scope.

## Skills Demonstrated

-   Amazon S3 private bucket configuration
-   S3 presigned URL generation and direct browser uploads
-   Amazon CloudFront distribution configuration
-   CloudFront Origin Access Control (OAC)
-   CloudFront signed URLs, public keys, and trusted key groups
-   AWS IAM users, roles, policies, and least-privilege access
-   S3 bucket policies and prefix-level permissions
-   Node.js and Fastify backend API development
-   AWS SDK for JavaScript
-   React frontend integration
-   CORS configuration for browser-to-S3 uploads
-   RSA key-pair handling and secure key management
-   Secure file storage and controlled content delivery

## Future Enhancements

-   Complete the React file listing and signed-download user experience.
-   Implement user authentication and authorization so each user can
    access only their own files.
-   Deploy the backend and frontend to a production environment.
-   Replace the local development IAM user credentials with an
    appropriate workload identity, such as an EC2 instance role, when
    hosting the backend on EC2.
-   Evaluate a fully serverless backend using API Gateway and AWS Lambda
    if that architecture is selected for a future iteration.

------------------------------------------------------------------------

**Project status clarification:** The backend upload, listing, and
signed-download APIs are documented as implemented and tested. The React
upload interface is implemented, while the complete frontend download
flow, user authentication, and production deployment are not yet
complete.
