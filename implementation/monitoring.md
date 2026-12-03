# AWS Infrastructure Monitoring and Auditing

## 1. Overview

Monitoring and auditing are important operational requirements for the Nimbus Retail Group cloud environment.

Amazon CloudWatch and AWS CloudTrail provide complementary capabilities:

- **Amazon CloudWatch** supports infrastructure and application monitoring through metrics, logs, dashboards, and alarms.
- **AWS CloudTrail** records relevant AWS account activity and API events, supporting auditing and investigation of configuration changes.

Both services form part of the proposed production architecture.

**Implementation status: Pending configuration verification.**

The project report refers to initial CloudWatch monitoring and CloudTrail auditing. The actual monitoring configuration, enabled metrics, alarms, log destinations, and CloudTrail trail settings must be confirmed before they are described as completed prototype work.

## 2. Monitoring Objectives

The proposed monitoring approach aims to:

- Provide visibility into EC2 instance performance.
- Identify abnormal resource utilisation.
- Monitor application availability and errors.
- Support investigation of operational incidents.
- Record relevant AWS account activity.
- Improve the organisation's ability to detect and respond to infrastructure problems.

## 3. Amazon CloudWatch

### 3.1 Purpose

CloudWatch provides monitoring capabilities for supported AWS resources and applications.

For Nimbus Retail Group, the proposed monitoring scope includes EC2 instances, application components, and the future load-balanced environment.

### 3.2 Proposed Monitoring Metrics

| Resource | Relevant monitoring information |
|---|---|
| EC2 | CPU utilisation, network activity, and instance status checks |
| Application Load Balancer | Request volume, target health, and response-related metrics |
| RDS MySQL | Database connections, CPU utilisation, and storage capacity |
| Application | Application errors, response behaviour, and log events |

The availability of metrics and the need for additional agents or configuration depend on the service and monitoring requirements.

### 3.3 Logs

Application and operating system logs can be collected in CloudWatch Logs when the appropriate log collection configuration is deployed.

For example, Nginx access and error logs can provide useful information about web requests and server-side failures.

The project should only claim centralised log collection if the relevant agent, permissions, log groups, and delivery configuration have been verified.

### 3.4 Alarms

CloudWatch alarms can be configured to evaluate metrics against defined thresholds.

Potential production alarms include:

- Sustained high EC2 CPU utilisation.
- Failed EC2 instance status checks.
- Unhealthy application targets.
- Unusual database resource utilisation.
- Low available database storage.

Alarm thresholds should be based on workload behaviour and operational requirements rather than arbitrary values.

## 4. AWS CloudTrail

### 4.1 Purpose

CloudTrail provides a record of AWS account activity and API events.

It can help administrators investigate who performed an action, which event occurred, and which AWS resource was involved.

For Nimbus Retail Group, CloudTrail is proposed as an auditing mechanism for relevant account and infrastructure changes.

### 4.2 Proposed Configuration

A production deployment should consider:

- Creating an appropriately configured CloudTrail trail.
- Recording the required management events.
- Delivering trail logs to a protected S3 bucket.
- Applying appropriate log retention.
- Restricting access to audit records.
- Monitoring changes to the logging configuration.

Additional data-event logging should be enabled where justified by the required level of visibility and the associated cost.

## 5. Verification Procedure

### 5.1 CloudWatch Verification

In the AWS Management Console:

1. Open CloudWatch.
2. Review available metrics.
3. Locate the EC2 namespace and inspect the relevant instances.
4. Check whether any dashboards have been created.
5. Inspect configured alarms.
6. Review CloudWatch Logs for relevant log groups.
7. Confirm whether Nginx or operating system logs are being collected centrally.

### 5.2 CloudTrail Verification

In the AWS Management Console:

1. Open CloudTrail.
2. Review the Trails section.
3. Inspect whether a trail exists and is enabled.
4. Review its configured management-event settings.
5. Inspect the configured S3 destination, if present.
6. Review recent event history.

The existence of CloudTrail Event History alone should not be presented as proof that a dedicated trail, S3 log delivery, or long-term audit retention has been configured.

## 6. Evidence Requirements

| Evidence | What it demonstrates |
|---|---|
| CloudWatch metrics | Availability of resource monitoring data |
| EC2 monitoring view | Instance monitoring information |
| CloudWatch alarms | Configured alert thresholds |
| CloudWatch log groups | Centralised log collection, if configured |
| CloudTrail trail details | Trail configuration and status |
| CloudTrail event record | Recorded AWS account activity |
| S3 audit destination | Log delivery configuration, if configured |

Redact account identifiers, sensitive resource identifiers, IP addresses, and any information that could expose the environment.

## 7. Production Recommendations

Nimbus Retail Group should implement a monitoring and auditing strategy that includes:

- Monitoring infrastructure and application performance.
- Defining actionable alarms for critical services.
- Collecting relevant application and system logs.
- Retaining audit records according to organisational requirements.
- Restricting access to monitoring and audit information.
- Reviewing alerts and events as part of routine operational processes.
- Evaluating monitoring costs and retention settings.

## 8. Implementation Conclusion

CloudWatch and CloudTrail are important components of the proposed Nimbus Retail Group production architecture.

CloudWatch provides operational monitoring, while CloudTrail supports account-level auditing. Their final implementation records should be completed only after the actual configuration and supporting evidence have been verified.
