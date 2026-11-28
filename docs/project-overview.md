# Project Overview

## 1. Introduction

Nimbus Retail Group is a fictional retail organisation used as the basis for an AWS cloud infrastructure design, deployment, and migration project.

The project examines how a traditional IT environment can be modernised using Amazon Web Services (AWS) to support business growth, improve infrastructure scalability, strengthen service availability, and establish a more manageable technology environment.

The work combines practical cloud infrastructure deployment with the design of a proposed production architecture. This approach provides an opportunity to demonstrate both hands-on AWS implementation skills and the ability to develop infrastructure solutions aligned with organisational requirements.

## 2. Project Background

Retail organisations increasingly depend on reliable digital infrastructure to support customer-facing applications, business operations, and data management. As workloads grow, traditional infrastructure can become difficult to scale, maintain, and protect.

For Nimbus Retail Group, the proposed transition to AWS represents an opportunity to move towards a more flexible infrastructure model. Rather than relying entirely on fixed-capacity infrastructure, the organisation can use cloud services to provision computing, networking, storage, and managed database resources according to operational requirements.

The project therefore focuses on establishing a practical cloud foundation while developing a target architecture that can support a broader production environment.

## 3. Project Aim

The primary aim is to design and demonstrate an AWS-based infrastructure solution that addresses the scalability, availability, security, and operational requirements of Nimbus Retail Group.

The project also aims to document a realistic migration approach, evaluate estimated infrastructure expenditure, and identify measures that can support the secure and sustainable operation of the proposed cloud environment.

## 4. Project Objectives

The project is guided by the following objectives:

1. Examine the infrastructure and operational challenges associated with the organisation's existing environment.
2. Identify the functional and non-functional requirements for the proposed cloud solution.
3. Design an AWS architecture that addresses the organisation's current and anticipated requirements.
4. Provision and configure core AWS networking and computing resources.
5. Deploy Linux-based web servers and host a demonstration web application using Nginx.
6. Evaluate relevant AWS storage, identity management, monitoring, and auditing services.
7. Develop a phased migration strategy for transitioning suitable workloads to AWS.
8. Estimate the projected cost of the proposed architecture and identify cost optimisation opportunities.
9. Document implementation activities, technical challenges, validation results, and recommendations.

## 5. Project Scope

The project is divided into two complementary workstreams.

### 5.1 Practical Implementation

The practical workstream focuses on establishing and validating a foundational AWS environment.

The confirmed implementation activities include:

- Creating an Amazon Virtual Private Cloud (VPC).
- Configuring a public subnet and internet connectivity.
- Launching Amazon Linux 2023 EC2 instances.
- Establishing remote administrative access through SSH.
- Installing and configuring the Nginx web server.
- Deploying a custom Nimbus Retail Group demonstration webpage.
- Verifying that the deployed web servers can serve the application.

Other services, including Amazon S3, AWS IAM, and Amazon CloudWatch, are considered within the broader solution. Their implementation status and configuration details are documented separately according to the available evidence.

### 5.2 Proposed Production Architecture

The second workstream develops a target AWS architecture intended to support a more comprehensive retail environment.

The proposed design considers:

- Network segmentation using public and private subnets.
- Application Load Balancer for application traffic distribution.
- EC2 Auto Scaling Groups for dynamic computing capacity.
- Amazon RDS for MySQL for managed relational database services.
- Amazon S3 for object storage.
- AWS IAM for identity and access management.
- Amazon CloudWatch for monitoring and alerting.
- AWS CloudTrail for account activity auditing.
- Encryption, backup, access control, and operational resilience measures.

These components represent the proposed target design and should not be interpreted as evidence of a complete production deployment.

## 6. Project Deliverables

The expected project deliverables are:

| Deliverable | Description |
|---|---|
| AWS prototype | Functional foundational AWS environment with deployed web servers. |
| Architecture design | Proposed production-oriented AWS architecture. |
| Implementation documentation | Technical explanations of the verified deployment activities. |
| Evidence collection | Redacted screenshots and relevant validation results. |
| Migration strategy | Phased approach for transitioning suitable workloads. |
| Security documentation | Proposed and verified security controls, clearly distinguished. |
| Cost analysis | AWS Pricing Calculator estimate and optimisation recommendations. |
| Lessons learned | Documented challenges, troubleshooting, and future improvements. |

## 7. Project Approach

The project follows a practical, documentation-driven approach:

1. **Requirements assessment:** Identify the organisation's infrastructure challenges and technical requirements.
2. **Architecture design:** Develop an AWS target architecture based on the identified requirements.
3. **Prototype implementation:** Configure core networking and computing resources and deploy the demonstration application.
4. **Validation:** Confirm the functionality of the implemented infrastructure and record supporting evidence.
5. **Migration planning:** Define a phased approach for moving suitable workloads into the proposed environment.
6. **Cost and risk evaluation:** Assess projected costs, operational risks, and optimisation measures.
7. **Documentation:** Consolidate the architecture, implementation, evidence, and recommendations into a professional technical portfolio.

## 8. Project Limitations and Assumptions

Nimbus Retail Group is a fictional organisation. The project therefore uses a representative retail scenario rather than confidential operational data from a real business.

The practical prototype demonstrates selected AWS infrastructure capabilities. It is not a complete production deployment and does not, by itself, establish production-grade availability, security, disaster recovery, or performance.

The proposed architecture contains additional services and controls that would require further implementation, testing, and operational validation before production adoption.

The cost analysis represents an estimate based on the selected AWS Pricing Calculator configuration. Actual expenditure may differ depending on deployment region, resource utilisation, storage consumption, data transfer, service configuration, and applicable pricing.

The prototype was developed with cost constraints in mind. Any further deployment or testing should account for potential AWS charges and should not assume that every service or usage level is covered by a free allowance.

## 9. Expected Outcome

The expected outcome is a documented AWS cloud infrastructure case study that demonstrates the relationship between business requirements, cloud architecture, practical implementation, and migration planning.

The project provides evidence of foundational AWS deployment and administration capabilities while demonstrating the ability to evaluate a broader cloud solution from an architectural, operational, security, and financial perspective.
