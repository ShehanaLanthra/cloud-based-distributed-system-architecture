
# Global Sports Gear – Cloud-Based Distributed System Architecture

## Project Overview

This project focuses on designing a scalable, secure, and efficient cloud-based distributed system architecture for Global Sports Gear Ltd., a multinational sportswear company operating in the UK, Australia, and Sri Lanka.

The proposed solution addresses challenges associated with independent regional databases, data duplication, synchronization delays, scalability, and international data privacy compliance.

This project was completed as part of the Data & Distribution Systems academic module.

## Problem Statement

The company currently operates independent database systems across its regional branches, resulting in several challenges:

- Data duplication and inconsistencies.
- Lack of real-time data synchronization between regions.
- International data privacy and compliance risks.
- Limited scalability during periods of high demand.
- Insufficient backup and disaster recovery mechanisms.
- Inconsistent pricing and promotional information.

## Proposed System Architecture

A cloud-based, multi-region distributed system architecture was proposed to improve global data management and system reliability.


### System Architecture Diagram

The following diagram illustrates the proposed cloud-based distributed system architecture, including user access, API management, service-oriented architecture, data storage, performance enhancements, and security components.

![Proposed Cloud-Based Distributed System Architecture](diagrams/proposed-system-architecture.png)

### Key Architectural Components

**1. Service-Oriented Architecture (SOA)**
- Organized core business functionalities into independent services.
- Proposed Customer, Orders, Inventory, and Promotions services.
- Used standardized service interfaces to support interoperability.

**2. Enterprise Service Bus (ESB)**
- Proposed centralized service communication and message routing.
- Supported service orchestration and data transformation.
- Enabled event-driven synchronization between regions.

**3. API Gateway**
- Managed external API requests.
- Supported authentication, security, and access control.

**4. Caching and Content Delivery**
- Proposed Redis caching to improve response times.
- Used Content Delivery Networks (CDNs) for efficient global content delivery.

**5. Fault Tolerance and Disaster Recovery**
- Proposed multi-region failover mechanisms.
- Included automated backups and disaster recovery strategies.

## Cloud Database Technologies

The project evaluated two cloud database solutions:

| AWS DynamoDB | Azure Cosmos DB |
|---|---|
| NoSQL database service | Globally distributed database service |
| High-throughput data access | Multi-region data replication |
| Pay-per-request pricing option | Multiple consistency models |
| AWS ecosystem integration | Azure ecosystem integration |

### Proposed Hybrid Storage Approach

The proposed architecture combines:

- **AWS RDS:** For transactional data, including orders and payments, where consistency is critical.
- **Azure Cosmos DB:** For product catalogues and inventory management, supporting global availability and scalability.

The services communicate with these databases through the proposed Enterprise Service Bus architecture.

## Security and Privacy

The proposed system considers international data protection requirements and security measures.

### Data Protection Regulations
- General Data Protection Regulation (GDPR) – UK.
- Australian Privacy Principles (APP).
- Sri Lanka Personal Data Protection Act (PDPA).

### Security Measures
- Data encryption at rest and in transit.
- Role-Based Access Control (RBAC).
- Multi-Factor Authentication (MFA).
- Single Sign-On (SSO).
- Regional Key Management Services (KMS).
- Audit logging and activity monitoring.
- Automated backups and disaster recovery planning.

## CAP Theorem Analysis

The project considered different consistency and availability requirements:

- **CP (Consistency + Partition Tolerance):** Critical transactions such as orders and payments.
- **AP (Availability + Partition Tolerance):** Product catalogue browsing and promotions.

## Risk Analysis

The project identified several potential security and operational risks:

- Unauthorized access to sensitive information.
- Distributed Denial-of-Service (DDoS) attacks.
- Data breaches during cross-border transfers.
- System downtime caused by regional outages.

Mitigation strategies included authentication controls, encryption, access management, automated backups, monitoring, and disaster recovery planning.

## Technologies and Concepts

**Cloud Platforms:**
- Amazon Web Services (AWS)
- Microsoft Azure

**Database Technologies:**
- AWS DynamoDB
- AWS RDS
- Azure Cosmos DB

**Other Technologies and Concepts:**
- Redis
- Service-Oriented Architecture (SOA)
- Enterprise Service Bus (ESB)
- API Gateway
- Distributed Systems
- Cloud Computing
- Database Management
- Data Security
- Disaster Recovery

## Key Learning Outcomes

Through this project, I explored:

- Designing cloud-based distributed system architectures.
- Comparing cloud database technologies and storage solutions.
- Understanding data synchronization across multiple regions.
- Analysing scalability, availability, and fault tolerance.
- Understanding cloud security and data privacy requirements.
- Evaluating risks and proposing disaster recovery strategies.

## Project Documentation

The complete academic report is available in this repository.

**Report:** `Global_Sports_Gear_Architecture_Report.pdf`

## Project Information

- **Project:** Global Sports Gear – Cloud-Based Distributed System Architecture
- **Module:** Data & Distribution Systems
- **Project Type:** Academic Assignment
- **Author:** Shehana Rizmi Lanthra

---

**Note:** This project involved research, technical analysis, and proposed system architecture design. It was completed as a written academic report and does not represent a fully implemented or deployed cloud system.
