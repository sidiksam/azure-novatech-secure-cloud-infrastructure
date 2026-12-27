# Azure Linux Virtual Machine and Nginx Deployment

## Project Overview

This project demonstrates the deployment and configuration of an Ubuntu Linux virtual machine in Microsoft Azure. The VM hosts an Nginx web server, which is accessible through its public IP address.

The deployment forms part of the NovaTech Secure Cloud Infrastructure project.

## Azure Infrastructure

| Component | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Resource Group | rg-novatech-cloud-lab |
| Virtual Machine | vm-novatech-web-001 |
| Operating System | Ubuntu Server 24.04 LTS |
| VM Size | Standard_B2ats_v2 |
| Region | Spain Central |
| Virtual Network | vnet-novatech-spain-001 |
| Subnet | subnet-web |
| Network Security Group | nsg-novatech-spain-web-001 |
| Web Server | Nginx |
| OS Disk | Standard SSD |

## Deployment and Configuration

### 1. Virtual Machine Deployment

Created an Ubuntu Server 24.04 LTS virtual machine in Azure Spain Central.

Configured the VM with an SSH public key for secure remote administration.

### 2. Network Configuration

Connected the VM to a dedicated virtual network and web subnet.

Configured the Network Security Group with the following inbound rules:

- HTTP (TCP 80): Allows web traffic.
- SSH (TCP 22): Restricts remote administration to an authorised source IP address.

### 3. Nginx Installation

Connected to the Linux VM through SSH and updated the Ubuntu package repository.

Installed Nginx using:

```bash
sudo apt update
sudo apt install nginx -y
```

### 4. Service Verification

Verified that the Nginx service was running:

```bash
systemctl status nginx
```

The service reported an active running status.

### 5. Web Server Testing

Accessed the VM's public IP address through a web browser using HTTP.

The default Nginx welcome page loaded successfully, confirming external HTTP connectivity.

## Screenshots and Evidence

### VM Deployment

![VM Deployment Success](screenshots/vm-deployment-success.png)

### VM Overview

![VM Overview](screenshots/vm-overview.png)

### Network Configuration

![VM Network Configuration](screenshots/vm-network-configuration.png)

### VM Configuration

![VM Configuration](screenshots/vm-configuration.png)

### Nginx Installation

![Nginx Installation](screenshots/nginx-installation.png)

### Nginx Service Status

![Nginx Service Status](screenshots/nginx-service-status.png)

### Nginx Welcome Page

![Nginx Welcome Page](screenshots/nginx-webpage.png)

## Security Considerations

- SSH access is restricted to an authorised source IP address.
- SSH key authentication is used for remote administration.
- HTTP access is permitted through the web subnet's Network Security Group.
- Azure Policy enforces the CostCentre tag on resources.

## Cost Management

The virtual machine and associated resources may incur charges while deployed.

The VM should be stopped and deallocated when it is not being used for practical exercises. Disk and public IP charges may still apply.

## Skills Demonstrated

- Azure Virtual Machine deployment
- Ubuntu Linux administration
- SSH key-based authentication
- Azure Virtual Networks and subnets
- Network Security Groups
- Inbound traffic configuration
- Nginx installation and service management
- Web server connectivity testing
- Cloud infrastructure documentation
