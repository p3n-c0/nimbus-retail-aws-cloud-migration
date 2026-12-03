# Monitoring and Auditing – Proposed Production Controls

## 1. Overview

This document describes the monitoring and auditing controls proposed for the Nimbus Retail Group AWS target architecture.

Amazon CloudWatch and AWS CloudTrail are included in the migration design to support operational visibility, performance monitoring, security investigation, and accountability.

**Implementation status:** Proposed; configuration not evidenced in the prototype report.

The project report discusses CloudWatch and CloudTrail as recommended services. However, the available implementation evidence does not show a configured CloudWatch dashboard, alarm, log group, CloudTrail trail, or event-history configuration. These services must therefore be documented as proposed production controls rather than completed prototype deployments.

## 2. Objectives

The proposed monitoring and auditing approach is intended to help Nimbus Retail Group:

- Monitor the health and performance of AWS resources.
- Observe resource utilisation and identify abnormal behaviour.
- Detect operational issues before they cause extended service disruption.
- Maintain records of relevant AWS account activity and API calls.
- Support security investigations and change accountability.
- Improve operational visibility and incident response.

## 3. Proposed AWS Services

### 3.1 Amazon CloudWatch

Amazon CloudWatch is proposed as the primary monitoring service for the AWS environment.

It can collect and present metrics from supported AWS services and workloads. Administrators can use these metrics to monitor resource utilisation, identify performance trends, and configure alarms when defined thresholds or conditions are met.

For the proposed Nimbus Retail Group environment, CloudWatch could be used to monitor:

- EC2 CPU utilisation and instance status.
- Application Load Balancer request and target-health metrics.
- RDS database performance and available storage.
- Auto Scaling activity and capacity changes.
- Relevant application and system logs where log collection is configured.

CloudWatch dashboards could provide administrators with a consolidated view of infrastructure health. Alarms could notify operational personnel when selected conditions require investigation.

These are proposed monitoring capabilities. The prototype report does not demonstrate that these dashboards, metrics configurations, alarms, or log integrations were created.

### 3.2 AWS CloudTrail

AWS CloudTrail is proposed to provide visibility into AWS account activity and API events.

CloudTrail records supported account and service activity, helping administrators understand which identities performed particular actions and when those actions occurred.

For Nimbus Retail Group, CloudTrail could support:

- Reviewing changes to AWS resources.
- Investigating suspicious or unexpected API activity.
- Supporting security incident investigations.
- Improving accountability for administrative actions.
- Providing an audit record for governance and compliance activities.

For production use, the organisation should define an appropriate event-logging strategy, protect access to audit records, and establish suitable retention and review procedures.

The prototype report does not provide evidence of a configured CloudTrail trail or a tested audit-log retrieval process.

## 4. Proposed Monitoring and Auditing Approach

The following approach is recommended for the production target environment:

| Area | Proposed control | Intended purpose |
|---|---|---|
| Compute | CloudWatch EC2 metrics | Monitor instance health and resource utilisation |
| Application | CloudWatch application and system logs, where configured | Support troubleshooting and application-level investigation |
| Load balancing | CloudWatch ALB metrics | Observe request patterns and target health |
| Database | CloudWatch RDS metrics | Monitor database performance and resource conditions |
| Infrastructure activity | AWS CloudTrail | Record supported account and API activity |
| Operational response | CloudWatch alarms and notification integration | Alert administrators to defined operational conditions |
| Audit protection | Restricted access and suitable retention for audit records | Protect records and support later investigation |

The exact metrics, thresholds, log sources, notification destinations, and retention periods should be established during production implementation. They should be based on business requirements and operational risk rather than assumed values.

## 5. Security and Governance Considerations

Monitoring and audit services are valuable only when their configuration and records are appropriately protected.

The production design should consider:

- Restricting access to monitoring dashboards and log data.
- Applying least-privilege permissions to monitoring and auditing roles.
- Protecting CloudTrail log storage against unauthorised modification or deletion.
- Establishing suitable log retention and review procedures.
- Defining alert ownership and escalation processes.
- Reviewing monitoring coverage as new AWS resources are introduced.
- Avoiding unnecessary collection of sensitive information in application logs.

Monitoring and auditing should form part of the organisation's wider security and incident-response processes. Merely enabling a service does not establish that alerts are effective or that security events will be detected.

## 6. Cost Considerations

CloudWatch and CloudTrail usage can be subject to service-specific pricing, usage levels, and configuration choices.

The project report's cost estimate lists CloudWatch and CloudTrail at USD 0.00 per month. This should be treated as an assumption within the submitted estimate, not a guarantee that all monitoring and auditing activity will remain free.

Before production deployment, Nimbus Retail Group should review the current AWS pricing for the selected metrics, alarms, log ingestion, storage, trail configuration, and any related data-processing features.

Monitoring coverage should be designed to meet operational and security requirements while avoiding unnecessary metric, log, and retention costs.

## 7. Implementation Status and Evidence Gap

The project report recommends CloudWatch for infrastructure and system-health monitoring and CloudTrail for recording account activity and API calls.

However, the report does not include configuration screenshots or test results demonstrating that either service was deployed and operational in the prototype.

Accordingly, this repository does not claim that:

- A CloudWatch dashboard was created.
- CloudWatch alarms were configured or tested.
- EC2, RDS, or application logs were integrated with CloudWatch.
- A CloudTrail trail was created or configured.
- CloudTrail log delivery or retention was tested.
- An alerting or incident-escalation workflow was implemented.

These items remain proposed production work and should be updated only when supported by implementation evidence.

## 8. Outcome

CloudWatch and CloudTrail form part of the proposed operational-monitoring and auditing design for Nimbus Retail Group. They are intended to improve infrastructure visibility, support troubleshooting, and provide an auditable record of relevant AWS activity.

Although these controls were not evidenced as configured in the prototype, documenting them establishes how monitoring and accountability would be addressed in a future production deployment.
