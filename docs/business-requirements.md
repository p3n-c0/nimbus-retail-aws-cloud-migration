# Business Requirements and Infrastructure Assessment

## 1. Business Context

Nimbus Retail Group is modelled as a growing retail organisation that depends on digital infrastructure to support its business operations and customer-facing services.

As the organisation expands, its technology environment must be capable of supporting changing workloads, maintaining reliable access to applications, protecting business information, and accommodating future operational requirements.

For this case study, the existing environment is assumed to rely on traditional infrastructure with limited elasticity and a greater dependence on internally managed computing resources. These assumptions provide the basis for identifying the business challenges and defining the requirements for the proposed AWS solution.

## 2. Identified Business Challenges

The following challenges form the scenario-based requirements assessment.

### 2.1 Limited Scalability

Traditional infrastructure commonly requires computing capacity to be provisioned in advance. When application demand increases unexpectedly, existing resources may become insufficient, potentially affecting application responsiveness and service delivery.

Nimbus Retail Group therefore requires an infrastructure model that can accommodate changes in workload demand without requiring extensive manual hardware provisioning.

### 2.2 Service Availability and Reliability

Dependence on individual infrastructure components can introduce single points of failure. Hardware faults, service interruptions, or infrastructure maintenance may affect application availability.

The organisation requires an architecture that reduces unnecessary service dependencies and supports improved application resilience.

### 2.3 Infrastructure Maintenance

Maintaining physical infrastructure can involve hardware management, operating system administration, capacity planning, and ongoing maintenance activities.

A cloud-based approach can reduce the organisation's dependence on physical infrastructure management while providing access to managed services and centralised administration capabilities.

### 2.4 Data Storage and Protection

Retail operations can involve application data, business records, and other digital assets that require reliable storage and appropriate protection.

Nimbus Retail Group requires a storage approach that supports data durability, access control, encryption, and suitable backup and recovery arrangements.

### 2.5 Security and Access Management

Cloud infrastructure must be protected against unauthorised access, insecure configurations, and misuse of privileged accounts.

The proposed environment must incorporate controlled access, least-privilege permissions, secure administrative connectivity, and appropriate monitoring and auditing capabilities.

### 2.6 Cost Management

Infrastructure expenditure must remain predictable and aligned with business requirements. Over-provisioning, underutilised resources, and unnecessary data storage can increase operational expenditure.

The organisation therefore requires a cost-conscious infrastructure model supported by resource monitoring, capacity optimisation, and regular cost reviews.

## 3. Functional Requirements

Functional requirements describe the capabilities the proposed cloud environment should provide.

| ID | Requirement | Proposed AWS capability |
|---|---|---|
| FR01 | Provide an isolated cloud networking environment. | Amazon VPC |
| FR02 | Support internet connectivity for authorised public-facing services. | Internet Gateway and public subnet routing |
| FR03 | Host the organisation's web application. | Amazon EC2 and Nginx |
| FR04 | Distribute incoming application traffic across multiple application instances. | Application Load Balancer |
| FR05 | Support automatic adjustment of computing capacity. | EC2 Auto Scaling |
| FR06 | Provide managed relational database capabilities. | Amazon RDS for MySQL |
| FR07 | Support scalable object storage. | Amazon S3 |
| FR08 | Control user and service access to AWS resources. | AWS IAM |
| FR09 | Provide infrastructure monitoring and operational visibility. | Amazon CloudWatch |
| FR10 | Maintain an auditable record of AWS account activity. | AWS CloudTrail |
| FR11 | Support data protection and recovery requirements. | Encryption, backups, and recovery controls |

## 4. Non-Functional Requirements

Non-functional requirements define the quality attributes and operational expectations of the proposed solution.

| ID | Requirement | Design consideration |
|---|---|---|
| NFR01 | Scalability | Use elastic compute capacity and services that can accommodate workload growth. |
| NFR02 | Availability | Reduce single points of failure through appropriate redundancy and load distribution. |
| NFR03 | Security | Apply least privilege, secure network configurations, and encryption. |
| NFR04 | Performance | Select appropriately sized computing and database resources based on workload requirements. |
| NFR05 | Reliability | Establish backup, monitoring, and recovery procedures. |
| NFR06 | Maintainability | Use managed AWS services and consistent infrastructure administration practices. |
| NFR07 | Cost efficiency | Monitor resource utilisation and minimise unnecessary infrastructure expenditure. |
| NFR08 | Auditability | Maintain visibility into account activity and relevant infrastructure events. |
| NFR09 | Data protection | Protect stored and transmitted information through appropriate security controls. |
| NFR10 | Extensibility | Allow the architecture to accommodate additional applications and services as business needs evolve. |

## 5. Requirements-to-Solution Alignment

The proposed AWS architecture addresses the identified business challenges through a combination of infrastructure services and operational controls.

| Business challenge | Proposed solution | Expected benefit |
|---|---|---|
| Limited scalability | EC2 Auto Scaling and load balancing | Better alignment between computing capacity and application demand. |
| Availability concerns | Multi-AZ architecture and redundant application components | Improved resilience and reduced dependence on individual resources. |
| Infrastructure maintenance | Managed AWS services | Reduced responsibility for underlying hardware management. |
| Data storage requirements | Amazon S3 and Amazon RDS | Appropriate object storage and managed relational database capabilities. |
| Security concerns | IAM, network segmentation, encryption, and CloudTrail | Improved access governance and infrastructure visibility. |
| Cost management | CloudWatch monitoring, resource sizing, and pricing optimisation | Greater cost visibility and more efficient resource utilisation. |

## 6. Requirements Prioritisation

The requirements can be prioritised according to their importance to the initial cloud foundation and the proposed future production environment.

**Priority 1 — Foundational requirements**

- Establish secure cloud networking.
- Provision computing resources.
- Deploy and validate the web application.
- Implement appropriate administrative access controls.

**Priority 2 — Production readiness**

- Introduce load balancing and automatic scaling.
- Implement managed database services.
- Establish data protection and backup arrangements.
- Strengthen monitoring and auditing.

**Priority 3 — Operational optimisation**

- Review infrastructure utilisation.
- Implement storage lifecycle policies.
- Optimise recurring infrastructure expenditure.
- Conduct periodic security and resilience reviews.

## 7. Assessment Conclusion

The requirements assessment establishes the technical foundation for the proposed AWS solution. The primary design considerations are scalability, service availability, security, data protection, maintainability, and cost efficiency.

The practical prototype addresses selected foundational requirements through AWS networking, EC2 deployment, and Nginx web hosting. The proposed production architecture extends this foundation with additional services and controls intended to satisfy the broader operational requirements of Nimbus Retail Group.

The distinction between demonstrated prototype capabilities and proposed production capabilities will be maintained throughout the architecture and implementation documentation.
