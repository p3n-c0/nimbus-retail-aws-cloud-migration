# AWS IAM and Access Control Implementation

## 1. Overview

This document records the Identity and Access Management (IAM) configuration demonstrated during the Nimbus Retail Group AWS cloud migration prototype.

AWS Identity and Access Management enables administrators to manage access to AWS services and resources through users, groups, roles, and policies. The prototype included an IAM administrative user, IAM roles visible in the account, Multi-Factor Authentication (MFA) for the root user, and an IAM role provided to an Amazon Linux EC2 instance.

**Implementation status:** Partially implemented and evidenced. The available evidence confirms selected IAM resources and root-account MFA, but does not establish a complete least-privilege access-control design.

## 2. Implementation Objectives

The IAM work was intended to demonstrate how access to AWS resources could be managed centrally and how identities could be used to control access to cloud services.

The objectives were to:

- Use an IAM user for administrative access rather than relying on the root user for routine administration.
- Establish IAM roles for AWS resource access.
- Associate an IAM role with an Amazon Linux EC2 instance.
- Enable MFA for the AWS root user.
- Demonstrate the use of AWS identity controls as part of the proposed cloud-security approach.

## 3. Configuration and Implementation

### 3.1 IAM Administrative User

An IAM user with administrative permissions was created and used for the prototype's AWS administration activities.

This separated routine project administration from the root account. The project report identifies the IAM user as having administrator permissions.

Administrative access is highly privileged. In a production environment, it should be restricted to authorised personnel and protected with strong authentication controls.

The available screenshot shows one IAM user in the account dashboard. It does not expose enough policy detail to establish the full permission scope or prove that access was restricted according to least privilege.

### 3.2 IAM Roles

The IAM dashboard screenshot displays four roles in the AWS account.

The project report also records that an IAM role was provided to an Amazon Linux EC2 instance. This demonstrates the use of an instance role to provide an AWS identity to an EC2 workload.

An EC2 instance role can allow applications or processes running on the instance to obtain temporary credentials for authorised AWS API operations without embedding long-term access keys in application files.

The evidence confirms that an instance role was used, but does not provide the role's complete trust policy, attached permissions, or the exact AWS actions it allowed. Those details should not be inferred or invented in this portfolio.

### 3.3 Multi-Factor Authentication

MFA was enabled for the AWS root user.

MFA adds an authentication factor beyond the account password and is an important protective measure for highly privileged accounts.

The IAM dashboard screenshot in the project report displays the root user's MFA status as enabled.

The report does not establish that MFA was enabled for the IAM administrative user. The portfolio should therefore make the narrower, evidenced statement that **root-account MFA was enabled**.

### 3.4 IAM Dashboard Evidence

The IAM dashboard screenshot included in the report displays:

- One IAM user.
- Four IAM roles.
- Root-user MFA enabled.
- A security recommendation relating to the administrative user's access keys.

The dashboard provides a useful overview of the account's IAM resources. It is not a substitute for reviewing individual IAM policies, role trust relationships, or access-analysis results.

## 4. Evidence

The primary evidence is Figure 5 in the project report.

| Evidence item | What it demonstrates |
|---|---|
| IAM dashboard user count | One IAM user is displayed |
| IAM dashboard role count | Four IAM roles are displayed |
| Root-user MFA status | MFA is enabled for the root user |
| Project implementation description | An IAM role was provided to an Amazon Linux EC2 instance |
| Administrative-user description | An IAM user with administrator permissions was created |

Suggested repository location:

`evidence/iam/iam-dashboard-redacted.png`

If additional screenshots are available, useful supporting evidence would include:

- The IAM role details page showing the role associated with the EC2 instance.
- The EC2 instance's security or IAM role details showing the attached instance profile.
- The role's trust relationship.
- The role's permissions policies.
- The administrative user's permissions configuration.
- The root-account MFA configuration page.

Do not publish access keys, secret keys, passwords, MFA recovery information, session tokens, or other authentication material.

## 5. Security Assessment and Recommendations

The prototype demonstrates basic identity separation, role-based access concepts, an EC2 instance role, and root-account MFA.

For a production environment, Nimbus Retail Group should adopt a more comprehensive IAM governance model.

Recommended controls include:

### 5.1 Least-Privilege Permissions

Each user, role, and service should receive only the permissions required to perform its assigned functions.

The current evidence does not prove that the prototype's administrative permissions or role policies follow least privilege. A policy review is required before making that claim.

### 5.2 Privileged Account Protection

Privileged accounts should use MFA and be restricted to authorised administrators. Root-account credentials should be reserved for tasks that specifically require root access.

MFA should also be enforced for the IAM administrative identity or, where adopted, the organisation's federated identity provider.

### 5.3 Workload Identity

Applications hosted on EC2 should use appropriately scoped IAM roles rather than embedded long-term access keys.

The permissions attached to an instance role should be reviewed to ensure that compromise of one workload does not provide unnecessary access to unrelated resources.

### 5.4 Credential and Access Review

The organisation should periodically review:

- IAM users and their access requirements.
- Access keys and credential age.
- Role trust policies.
- Attached managed and inline policies.
- Unused permissions.
- Privileged access assignments.

### 5.5 Centralised Identity Governance

For a larger production environment, Nimbus Retail Group should evaluate centralised identity management and federation to improve account governance and reduce reliance on individually managed IAM users.

These are recommendations for the proposed production environment, not claims that these controls were fully implemented in the prototype.

## 6. Implementation Limitations

The available project evidence does not establish:

- The full permission policies attached to the IAM user or roles.
- Whether all four roles were created specifically for this project.
- Whether the administrative IAM user had MFA enabled.
- Whether a formal least-privilege review was completed.
- Whether unused permissions or access paths were assessed.
- Whether a centralised identity provider or federation was configured.

The portfolio should therefore describe the work as an IAM configuration demonstration, not a completed enterprise identity-governance implementation.

## 7. Outcome

The prototype demonstrates the use of an IAM administrative identity, IAM roles, an EC2 instance role, and MFA for the root account. These activities provide practical evidence of AWS identity and access-management concepts used in the Nimbus Retail Group migration proposal.

A production deployment would require further validation of permissions, stronger privileged-access governance, and documented least-privilege controls.
