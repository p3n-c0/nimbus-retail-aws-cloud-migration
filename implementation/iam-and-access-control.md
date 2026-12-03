# AWS IAM and Access Control

## 1. Overview

AWS Identity and Access Management (IAM) provides the mechanisms used to manage identities and permissions within an AWS account.

For Nimbus Retail Group, IAM is an essential part of the proposed security architecture because cloud resources, administrators, and applications require controlled access.

The objective is to ensure that identities receive only the permissions necessary to perform their assigned responsibilities.

**Implementation status: Pending configuration verification.**

The project documentation identifies IAM as part of the solution. However, the specific users, groups, roles, policies, and authentication controls configured during the prototype must be verified before they are recorded as completed implementation work.

## 2. IAM Objectives

The IAM design aims to:

- Restrict access to authorised identities.
- Apply least-privilege permissions.
- Separate administrative and application permissions.
- Avoid unnecessary use of long-term credentials.
- Improve accountability for AWS resource access.
- Support secure administration of the cloud environment.

## 3. Proposed IAM Components

| Component | Purpose |
|---|---|
| IAM users | Individual identities where account-level user credentials are required. |
| IAM groups | Organise users with similar responsibilities. |
| IAM roles | Provide temporary permissions to trusted identities and AWS services. |
| IAM policies | Define permitted and denied actions on AWS resources. |
| Multi-factor authentication | Add an additional authentication factor for privileged access. |

The presence and configuration of each component must be confirmed from the AWS account.

## 4. Access-Control Principles

### 4.1 Least Privilege

Permissions should be limited to the actions and resources required for a specific task.

For example, an application component that needs to retrieve objects from an S3 bucket should not automatically receive broad administrative permissions across the AWS account.

### 4.2 Role-Based Access

Where appropriate, IAM roles should be used to grant temporary permissions to AWS services and workloads.

For EC2 applications, an instance profile can provide access to an associated IAM role without embedding long-term access keys in application code or configuration files.

### 4.3 Administrative Access

Privileged access should be restricted to authorised administrators.

The organisation should review administrative permissions regularly and enable MFA for privileged human identities where supported.

### 4.4 Credential Protection

Access keys, passwords, private keys, and other authentication secrets must not be committed to source control.

Credentials should be rotated or revoked when exposure is suspected or access is no longer required.

## 5. Verification Procedure

Review the AWS IAM console and record the actual configuration.

1. Open IAM in the AWS Management Console.
2. Review the Users section, if IAM users are used.
3. Inspect relevant groups and their attached policies.
4. Review Roles and identify any roles assigned to EC2 instances.
5. Inspect the permissions attached to relevant policies.
6. Review MFA configuration for privileged human identities.
7. Review access-key status without copying or publishing secret values.
8. Confirm whether EC2 instances use instance profiles and associated roles.

Do not include secret access keys, passwords, MFA recovery codes, or private credentials in screenshots or repository files.

## 6. Evidence Requirements

| Evidence | What it demonstrates |
|---|---|
| IAM identity overview | Configured identities, with sensitive details redacted |
| Policy summary | Permissions attached to relevant identities |
| Role configuration | Role purpose and trusted entity |
| EC2 instance profile | Whether an instance is assigned an IAM role |
| MFA configuration | MFA status for relevant privileged identities |

Screenshots should avoid exposing account identifiers and unnecessary personal information.

## 7. Production Recommendations

For the proposed production environment, Nimbus Retail Group should:

- Apply least-privilege permissions.
- Prefer IAM roles and temporary credentials for workloads.
- Protect privileged identities with MFA.
- Avoid using the root account for routine administration.
- Review policies and permissions periodically.
- Remove unused identities and credentials.
- Monitor relevant IAM and account changes through CloudTrail.
- Use a centralised identity approach where organisational requirements justify it.

## 8. Implementation Conclusion

IAM is a core part of the proposed Nimbus Retail Group security architecture.

The prototype documentation will be updated to identify the IAM identities and controls actually configured once they have been verified. Until then, the specific IAM implementation should not be represented as a validated prototype result.
