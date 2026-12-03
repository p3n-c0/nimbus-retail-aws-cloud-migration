# Amazon S3 Storage Implementation

## 1. Overview

This document records the Amazon Simple Storage Service (Amazon S3) component implemented during the Nimbus Retail Group AWS cloud migration prototype.

The prototype used Amazon S3 to demonstrate cloud-based object storage and selected data-protection features. The implementation included creating an S3 bucket, uploading objects, enabling bucket versioning, and configuring default server-side encryption using Amazon S3-managed encryption keys (SSE-S3).

**Implementation status:** Implemented and evidenced in the project report.

## 2. Implementation Objectives

The S3 implementation was intended to demonstrate how Nimbus Retail Group could:

- Store business-related files as objects in AWS.
- Make use of managed cloud storage rather than relying exclusively on local storage.
- Apply encryption at rest to newly stored objects by default.
- Retain object versions to support recovery from certain accidental changes or deletions.
- Establish a foundation for a more comprehensive production storage strategy.

## 3. Configuration and Implementation

### 3.1 S3 Bucket Creation

An S3 bucket was created through the AWS Management Console for the Nimbus Retail Group prototype.

The bucket provided the storage container for the demonstration objects. Four objects were visible in the S3 console screenshot included in the project report.

The portfolio repository should not expose the actual bucket name if it contains identifying information about the AWS account or environment. Use a generic reference such as `nimbus-retail-prototype-bucket` in explanatory examples rather than publishing an unredacted identifier.

### 3.2 Object Upload

Four demonstration objects were uploaded to the bucket. The console screenshot shows the objects in the bucket's object listing.

This demonstrates the basic object-storage workflow: creating a bucket and uploading files for storage in AWS.

The uploaded demonstration objects should not be described as a production dataset or as evidence of a complete business-data migration. The prototype demonstrates the storage mechanism, not a full migration of Nimbus Retail Group's operational data.

### 3.3 Server-Side Encryption

Default server-side encryption was enabled for the bucket using **SSE-S3**.

SSE-S3 uses Amazon S3-managed encryption keys to encrypt objects at rest. The S3 console screenshot shows the default encryption configuration as server-side encryption with Amazon S3 managed keys.

The screenshot also shows the S3 Bucket Key setting as enabled. This is a feature associated with SSE-KMS requests; its presence in the console should not be interpreted as evidence that the bucket uses a customer-managed AWS KMS key. The encryption type shown in the screenshot is SSE-S3.

The implementation therefore demonstrates default S3-managed server-side encryption, not a customer-managed key-management design.

### 3.4 Bucket Versioning

Bucket versioning was enabled. The S3 object listing displays the **Show versions** control and version identifiers for the listed objects.

Versioning allows S3 to retain multiple variants of an object under the same object key. This can support recovery from certain accidental overwrites or deletions, subject to the bucket's versioning state and the applicable delete-marker and retention behaviour.

The project evidence demonstrates that object versions are visible. It does not document a complete recovery exercise, retention policy, or lifecycle configuration.

## 4. Evidence

The primary evidence is the S3 console screenshot included as Figure 4 in the project report.

It supports the following observations:

| Evidence item | What it demonstrates |
|---|---|
| S3 bucket object listing | A bucket exists and contains four uploaded objects |
| Visible version identifiers | Object versions are displayed |
| Default encryption panel | SSE-S3 is configured as the default encryption method |
| Bucket Key setting | The console displays Bucket Key as enabled |

Before publishing the screenshot to GitHub, review and redact account identifiers, bucket names, object names, public URLs, and any other information that could expose the AWS environment.

Suggested repository location:

`evidence/s3/s3-bucket-configuration-redacted.png`

## 5. Security and Operational Considerations

The prototype demonstrates two useful storage-protection controls: encryption at rest and object versioning.

These controls should form part of a broader production storage-security strategy. For a production deployment, Nimbus Retail Group should also assess:

- S3 Block Public Access settings.
- Bucket policies and access permissions.
- IAM policies governing access to stored objects.
- Whether sensitive data requires additional encryption or key-management controls.
- S3 Lifecycle policies for managing older object versions and storage costs.
- Backup, retention, and recovery requirements.
- Logging and monitoring of relevant data-access activity.

These additional controls are recommendations for the target environment. They should not be represented as implemented unless configuration evidence is collected.

## 6. Implementation Limitations

The prototype was designed to demonstrate core S3 functionality rather than provide a complete production storage platform.

The available evidence does not establish that:

- A formal S3 Lifecycle policy was configured.
- A customer-managed AWS KMS key was created or used.
- A complete backup and recovery procedure was tested.
- A production bucket policy or comprehensive access-control model was implemented.
- All organisational data was migrated into S3.

These items remain areas for further design, verification, or implementation.

## 7. Outcome

The S3 component successfully demonstrates cloud object storage, the upload of demonstration files, default SSE-S3 encryption, and object versioning. It provides practical evidence of the storage capabilities considered in the Nimbus Retail Group migration proposal while leaving more advanced production controls clearly identified as future work.
