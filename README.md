# NovaTech Secure Cloud Infrastructure

## Project Overview

NovaTech Secure Cloud Infrastructure is a hands-on Microsoft Azure project focused on building, configuring, monitoring, and documenting a secure cloud environment.

The project was developed through practical exercises using the Azure Portal. It demonstrates my understanding of core cloud infrastructure concepts, resource management, networking, access control, storage, monitoring and cost optimisation.

This project is part of my ongoing journey towards becoming a Cloud Engineer and DevOps professional.

## Project Objectives

- Build and manage cloud infrastructure using Microsoft Azure.
- Apply security principles through Azure Policy and Role-Based Access Control (RBAC).
- Configure virtual networks, subnets and Network Security Groups.
- Deploy and manage a Linux virtual machine.
- Host a web server using Nginx.
- Configure Azure Blob Storage and lifecycle management.
- Monitor cloud resources using Azure Monitor.
- Track expenditure and configure budget alerts using Cost Management.

## Technologies and Services

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure platform |
| Azure Policy | Resource governance and tag enforcement |
| Azure RBAC | Identity and access management |
| Azure Virtual Network | Network infrastructure |
| Network Security Groups | Network traffic control |
| Ubuntu Linux | Virtual machine operating system |
| Nginx | Web server |
| Azure Blob Storage | Cloud object storage |
| Azure Monitor | Metrics, alerts and activity monitoring |
| Azure Cost Management | Cost analysis and budget monitoring |
| GitHub | Project documentation and version control |

## Project Structure


## Cloud Architecture

The following diagram provides a logical overview of the Azure infrastructure deployed during this project.

```mermaid
flowchart TD
    A["Microsoft Azure Subscription"]
    B["Resource Group: rg-novatech-cloud-lab"]

    A --> B

    B --> C["Azure Policy"]
    B --> D["Azure RBAC"]
    B --> E["Virtual Network: Spain Central"]
    B --> F["Azure Blob Storage"]
    
    E --> G["Subnet: subnet-web"]
    G --> H["Network Security Group"]
    G --> I["Ubuntu VM: vm-novatech-web-001"]
    I --> J["Nginx Web Server"]

    K["Azure Monitor"] --> I
    L["Cost Management and Budget"] --> A

    C -. "Governance" .-> B
    D -. "Access Control" .-> B
```

| Directory | Description |
|---|---|
| `azure-policy/` | Azure Policy definitions and compliance |
| `azure-rbac/` | Role-Based Access Control exploration |
| `azure-networking/` | Virtual networks, subnets and NSGs |
| `azure-virtual-machine/` | Ubuntu VM deployment and Nginx |
| `azure-blob-storage/` | Storage configuration and lifecycle management |
| `azure-monitoring/` | Metrics, alerts, Activity Log and Service Health |
| `azure-cost-management/` | Cost analysis, budgets and recommendations |

## Security and Governance

Security and governance were considered throughout the project.

Key implementations include:

- Enforcing the `CostCentre` tag through Azure Policy.
- Exploring Azure RBAC roles and permission scopes.
- Using private access for the Blob Storage container.
- Requiring secure transfer and a minimum TLS version of 1.2 for storage.
- Configuring network security rules for HTTP and restricted SSH access.
- Monitoring virtual machine performance and activity.

## Monitoring and Cost Management

Azure Monitor was used to explore resource metrics, configure a high CPU usage alert and review Activity Log and Service Health information.

Azure Cost Management was used to examine resource expenditure, create a $70 monthly subscription budget and configure spending notifications at 50%, 80% and 100%.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Managing Azure resources and resource groups.
- Applying governance and access-control principles.
- Designing basic cloud network infrastructure.
- Deploying and managing Linux-based cloud workloads.
- Configuring object storage and lifecycle policies.
- Monitoring infrastructure performance and service health.
- Understanding cloud expenditure and budget controls.
- Documenting technical work using GitHub.

## Project Status

**Completed:** Seven major implementation and learning sections.

**Final stage:** Repository review and portfolio presentation.

## Author
Abu Bakarr Samura

Cloud Engineering Learner | Azure | Linux | Networking | DevOps

## Lessons Learned and Future Improvements

### Lessons Learned

Building this project strengthened my practical understanding of Microsoft Azure and cloud infrastructure management.

Some of my key lessons include:

- The importance of applying governance policies consistently across cloud resources.
- How network security rules control access to cloud workloads.
- The relationship between virtual machines, virtual networks and network security groups.
- How monitoring and alerts support infrastructure management.
- Why cloud costs must be monitored throughout the resource lifecycle.
- The importance of documenting technical work clearly and maintaining version control.

### Future Improvements

I plan to extend this project by exploring:

- Infrastructure automation using Terraform.
- More advanced Azure Monitor dashboards and alerting.
- Improved network security and private connectivity.
- Automated deployment and configuration management.
- Further cloud security and cost optimisation practices.

These improvements represent future learning objectives and are not presented as completed implementations.

This repository documents my practical learning journey in cloud infrastructure and my continued development towards a career in Cloud Engineering.
