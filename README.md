# Nimbus Retail Group: AWS Cloud Infrastructure Design, Deployment & Migration Strategy

**A practical AWS cloud infrastructure project combining hands-on deployment, target architecture design, and cloud migration planning.**

---

## Project Overview

Nimbus Retail Group is a fictional retail organisation seeking to modernise its traditional IT infrastructure to improve scalability, availability, security, and operational efficiency.

This project explores how Amazon Web Services (AWS) can support that transformation through a combination of practical infrastructure deployment and production-oriented cloud architecture design.

The work consists of two complementary parts:

- **Practical AWS prototype:** Deployment and configuration of core AWS infrastructure, Linux-based EC2 web servers, and an Nginx-hosted web application.
- **Proposed production architecture:** Design of a more comprehensive AWS environment incorporating load balancing, auto scaling, managed database services, secure storage, monitoring, and operational controls.

The project demonstrates the process of translating business requirements into cloud infrastructure, implementing core AWS services, validating functionality, identifying deployment challenges, and developing recommendations for a future production environment.

## Project Objectives

The primary objectives were to:

1. Assess the infrastructure challenges facing a growing retail organisation.
2. Design a secure and scalable AWS cloud architecture.
3. Deploy and configure core AWS networking and compute resources.
4. Host a functional web application using Amazon EC2 and Nginx.
5. Evaluate AWS storage, identity management, and monitoring capabilities.
6. Develop a phased cloud migration strategy.
7. Estimate infrastructure expenditure and identify cost optimisation opportunities.
8. Document implementation decisions, technical challenges, and lessons learned.

## Technology Stack

| Technology | Purpose |
|---|---|
| Amazon VPC | Network isolation and infrastructure networking |
| Amazon EC2 | Virtual machine and web server hosting |
| Amazon Linux 2023 | Operating system for deployed instances |
| Nginx | Web server and application delivery |
| Amazon S3 | Object storage in the proposed solution |
| AWS IAM | Identity and access management |
| Amazon CloudWatch | Infrastructure monitoring |
| AWS CloudTrail | Account activity and API auditing |
| Application Load Balancer | Proposed production traffic distribution |
| EC2 Auto Scaling | Proposed production capacity management |
| Amazon RDS for MySQL | Proposed managed relational database |
| Windows Command Prompt / SSH | Remote server administration |

*The technology list includes both prototype components and services considered in the proposed architecture. Their implementation status is identified in the sections below.*

## Architecture Overview

The project uses a two-stage approach.

### 1. Implemented Prototype

The practical prototype established a foundational AWS environment and demonstrated core cloud deployment capabilities.

The confirmed implementation included:

- Creation of an Amazon VPC.
- Configuration of public subnet networking and internet connectivity.
- Deployment of Amazon Linux 2023 EC2 instances.
- Remote server administration using SSH.
- Installation and configuration of Nginx.
- Deployment of a custom Nimbus Retail Group demonstration webpage.
- Validation of the hosted website through the deployed web servers.

Additional AWS services, including S3, IAM, and CloudWatch, are documented according to their verified configuration and available evidence.

### 2. Proposed Production Architecture

The target architecture extends the prototype into a more comprehensive cloud environment suitable for a growing retail organisation.

The proposed design incorporates:

- Public and private network segmentation.
- Application Load Balancer for incoming application traffic.
- EC2 Auto Scaling Groups for elastic compute capacity.
- Amazon RDS for MySQL as the managed relational database.
- Amazon S3 for object and application data storage.
- IAM policies and role-based access control.
- CloudWatch monitoring and alerting.
- CloudTrail for account activity auditing.
- Encryption, backup, and operational security controls.

These production components are architectural recommendations, not claims that the complete production environment was deployed.

## Practical Implementation

The prototype provided hands-on experience with AWS infrastructure provisioning and Linux web server deployment.

| Area | Work performed |
|---|---|
| Networking | Created a VPC, configured a public subnet, and established internet connectivity. |
| Compute | Launched Amazon Linux 2023 EC2 instances. |
| Remote administration | Connected to Linux instances through SSH using a private key. |
| Web services | Installed and started Nginx. |
| Application deployment | Created and hosted a custom demonstration webpage. |
| Validation | Confirmed that the deployed web servers served the demonstration application. |

Implementation notes and supporting screenshots are organised in the `implementation/` and `evidence/` directories.

## Cloud Migration Strategy

The proposed migration follows a phased approach:

1. **Assessment:** Evaluate existing infrastructure, applications, dependencies, and business requirements.
2. **Planning:** Define the target architecture, security requirements, migration priorities, and cost assumptions.
3. **Foundation:** Establish AWS networking, access controls, and core infrastructure.
4. **Migration:** Move suitable workloads and application data into the AWS environment.
5. **Validation:** Test application functionality, security, availability, and performance.
6. **Optimisation:** Review resource utilisation, operational costs, resilience, and security controls.

## Cost Analysis

The proposed production architecture was evaluated using the AWS Pricing Calculator.

The latest recorded estimate is:

| Cost metric | Estimated amount |
|---|---:|
| Monthly AWS expenditure | **USD 115.85** |
| Annual AWS expenditure | **USD 1,390.20** |

These figures represent a pricing estimate for the proposed configuration, not verified actual AWS expenditure. Actual costs depend on deployment configuration, region, resource utilisation, storage, data transfer, and applicable pricing.

The project also considers cost optimisation through appropriate resource sizing, Auto Scaling, storage lifecycle policies, and longer-term pricing commitments where suitable.

## Challenges and Troubleshooting

The practical implementation involved resolving several infrastructure and deployment issues, including:

- AWS resource visibility issues caused by working across different regions.
- Public subnet and routing configuration challenges.
- Windows private-key permission restrictions when establishing SSH connections.
- SSH connectivity timeouts during instance troubleshooting.
- Linux resource utilisation issues caused by background processes.
- Nginx installation, service management, and webpage deployment.

These experiences informed the implementation notes and recommendations for more reliable infrastructure administration.

## Skills Demonstrated

- AWS cloud infrastructure provisioning
- Virtual Private Cloud (VPC) networking
- EC2 instance deployment and administration
- Linux server administration
- SSH remote access
- Nginx web server configuration
- Web application deployment
- Cloud architecture design
- Cloud migration planning
- AWS security and access management concepts
- Infrastructure troubleshooting
- Cloud cost estimation and optimisation
- Technical documentation

## Repository Structure

```text
nimbus-retail-aws-cloud-migration/
│
├── README.md
├── docs/
├── architecture/
├── implementation/
├── evidence/
└── .gitignore
```

Each directory contains supporting documentation, architecture material, implementation notes, or evidence relating to the project.

## Project Status

**Prototype:** Core networking, EC2 deployment, and Nginx web hosting implemented and validated.

**Target architecture:** Production-oriented AWS architecture designed and documented.

**Migration strategy:** Proposed and documented.

**Cost analysis:** AWS Pricing Calculator estimate prepared.

## Disclaimer

Nimbus Retail Group is a fictional organisation used for this cloud infrastructure case study. The project is intended for professional demonstration and educational purposes. The repository distinguishes between infrastructure actually implemented in the prototype and components proposed for a future production deployment.

No AWS credentials, private keys, account identifiers, sensitive infrastructure identifiers, or unredacted access information should be published in this repository.

---

**Project category:** Cloud Computing | AWS | Infrastructure Design | Cloud Migration

**Primary platform:** Amazon Web Services (AWS)

**Documentation:** Markdown

### Figure: 
Nimbus Retail Group AWS Prototype Architecture. A proof-of-concept implementation demonstrating two Amazon Linux 2023 EC2 web servers running Nginx, an S3 bucket with versioning and SSE-S3 encryption, and IAM-based access controls. Production high-availability and monitoring services are documented separately as proposed enhancements.

**Repository:** `nimbus-retail-aws-cloud-migration`
