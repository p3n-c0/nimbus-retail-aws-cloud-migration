# Amazon S3 Storage Configuration

## 1. Overview

Amazon Simple Storage Service (Amazon S3) is included in the Nimbus Retail Group cloud solution to provide scalable object storage.

The proposed use cases include storing application assets, uploaded files, backups, and other unstructured data that should not be stored directly on application server disks.

This document defines the intended S3 configuration and the evidence required to establish its implementation status.

**Implementation status: Pending configuration verification.**

The project report describes S3 storage with encryption and versioning. The exact bucket configuration and successful validation evidence must be confirmed before these features are presented as completed prototype work.

## 2. Objectives

The S3 storage design aims to:

- Provide scalable object storage.
- Protect stored data against unauthorised access.
- Support encryption at rest.
- Provide version recovery where required.
- Establish suitable data retention and lifecycle practices.
- Integrate storage access with controlled AWS identities and permissions.

## 3. Proposed Configuration

| Configuration | Intended setting | Verification required |
|---|---|---|
| S3 bucket | Dedicated Nimbus project bucket | Confirm bucket exists |
| Public access | Block public access unless explicitly required | Inspect bucket settings |
| Encryption | Server-side encryption enabled | Inspect default encryption |
| Versioning | Enabled where recovery requirements justify it | Inspect versioning status |
| Access control | Restricted IAM and bucket policies | Review effective permissions |
| Lifecycle | Policies based on data retention needs | Inspect lifecycle rules |

The bucket name, AWS region, encryption method, and versioning status should be recorded from the actual configuration.

## 4. Security Configuration

### 4.1 Block Public Access

S3 Block Public Access should be enabled to reduce the risk of accidental public exposure.

Public access should only be introduced where there is a clearly justified application requirement and an appropriate security review.

### 4.2 Encryption at Rest

Server-side encryption should be enabled to protect stored objects.

The selected encryption method should be documented accurately from the bucket's configuration. Do not claim customer-managed AWS KMS encryption unless a suitable KMS key was actually configured.

### 4.3 Versioning

S3 Versioning can preserve multiple versions of an object, allowing recovery from certain accidental overwrites or deletions.

If enabled, the configuration and a successful version-recovery test should be recorded.

Versioning is not a complete backup strategy. Retention, deletion protection, and recovery arrangements must also be considered.

### 4.4 Access Control

Access to the bucket should be restricted through suitable IAM permissions and, where necessary, bucket policies.

Application resources should use IAM roles rather than embedding long-term access keys in application files.

## 5. Verification Procedure

Use the AWS Management Console to verify:

1. Open Amazon S3.
2. Locate the project bucket.
3. Review the bucket's Properties tab.
4. Confirm the default encryption configuration.
5. Inspect the versioning setting.
6. Review Block Public Access settings.
7. Inspect bucket policies and permissions.
8. Review lifecycle rules, if configured.

Record only the settings that are actually present.

## 6. Evidence Requirements

The following evidence should be collected if the corresponding features are configured:

| Evidence | What it demonstrates |
|---|---|
| Bucket overview | Bucket existence and region |
| Encryption settings | Encryption configuration |
| Versioning settings | Versioning state |
| Block Public Access | Public-access protection |
| Lifecycle configuration | Object retention and transition rules |
| Object upload | Successful object storage operation |

Screenshots should be redacted to remove sensitive account and resource information.

## 7. Production Recommendations

For production use, Nimbus Retail Group should consider:

- Enabling Block Public Access by default.
- Enforcing encryption for stored objects.
- Applying least-privilege bucket access.
- Enabling versioning where appropriate.
- Defining retention and lifecycle policies.
- Monitoring access and configuration changes.
- Protecting backup and recovery data against accidental deletion.

## 8. Implementation Conclusion

Amazon S3 forms part of the proposed Nimbus Retail Group storage architecture. The final implementation record must be updated after the bucket configuration and relevant security controls have been verified.

Until that verification is complete, S3 encryption, versioning, and access-control settings should be treated as design requirements rather than confirmed prototype results.
