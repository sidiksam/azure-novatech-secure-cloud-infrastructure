# Azure Networking and Network Security

## Project Overview

This section documents the virtual network and network security configuration implemented as part of the NovaTech Secure Cloud Infrastructure project using Microsoft Azure.

The objective was to establish a virtual network with separate web and application subnets and apply Network Security Groups (NSGs) to control inbound network traffic.

## 1. Virtual Network Configuration

| Setting | Configuration |
|---|---|
| Virtual Network | `vnet-novatech-prod-001` |
| Resource Group | `rg-novatech-cloud-lab` |
| Address Space | `10.0.0.0/16` |

## 2. Subnet Configuration

Two subnets were created to separate web and application workloads.

| Subnet | Address Range |
|---|---|
| `subnet-web` | `10.0.1.0/24` |
| `subnet-app` | `10.0.2.0/24` |

## 3. Network Security Groups

Two Network Security Groups were created and associated with their respective subnets.

| Network Security Group | Associated Subnet |
|---|---|
| `nsg-novatech-web-001` | `subnet-web` |
| `nsg-novatech-app-001` | `subnet-app` |

### Web Subnet Security Rules

A custom inbound rule was added to allow HTTP traffic.

| Setting | Value |
|---|---|
| Rule Name | `Allow-HTTP` |
| Source | Any |
| Destination | Any |
| Protocol | TCP |
| Destination Port | 80 |
| Action | Allow |
| Priority | 100 |

This rule allows inbound HTTP traffic to the web subnet.

### Application Subnet Security

The application subnet has a separate NSG with no custom inbound rules configured. Azure's default NSG rules remain in effect.

## 4. Network Segmentation

The virtual network uses separate subnets for web and application workloads. Each subnet has its own Network Security Group, allowing different security rules to be applied according to workload requirements.

This provides a foundation for controlling traffic between network segments and limiting unnecessary access.

## 5. Azure Policy Integration

The project uses the `Enforce-CostCentre-Tag` Azure Policy assignment to require a `CostCentre` tag on resource creation.

The following tags were applied to both NSGs:

- `Environment = Development`
- `CostCentre = IT`

An initial NSG deployment without the required tags was denied by Azure Policy. Recreating it with the required tags allowed deployment to succeed.

## 6. Key Learning Outcomes

- Created and configured an Azure Virtual Network.
- Defined separate address

## Evidence: Virtual Network

The following screenshots provide visual evidence of the Azure networking configuration implemented in this project.

![Virtual Network](screenshots/virtual-network-overview.png)
