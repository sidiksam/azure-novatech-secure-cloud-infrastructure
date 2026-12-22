# Azure Role-Based Access Control (RBAC)

## Project Overview

As part of the NovaTech Secure Cloud Infrastructure project, I explored Azure Role-Based Access Control (RBAC) to understand how access permissions are managed across Azure resources.

RBAC helps organisations control who can access cloud resources and what actions they can perform.

## Built-in Azure Roles Explored

### 1. Reader
Provides read-only access to Azure resources. Users can view resources and configurations but cannot create, modify, or delete resources.

### 2. Contributor
Allows users to create, manage, and delete Azure resources but does not grant permission to assign Azure RBAC roles.

### 3. Owner
Provides full management access, including the ability to assign access permissions to other users.

## Understanding RBAC Scope

I explored the four main levels of Azure RBAC scope:

- Management Group
- Subscription
- Resource Group
- Individual Resource

## Practical Exploration

I used the `rg-novatech-cloud-lab` resource group to explore Azure Access Control (IAM).

During the exercise, I:

1. Inspected existing role assignments.
2. Identified my Owner role as inherited from the subscription.
3. Explored the Reader, Contributor, and Owner built-in roles.
4. Opened the role assignment workflow.
5. Selected Reader and examined the Members configuration.
6. Identified my Microsoft account as an available member.

I did not submit a new role assignment because my existing subscription-level Owner permissions already provide broader access than Reader.

## Key Lessons Learned

- RBAC controls access to Azure resources.
- Different roles provide different levels of permissions.
- Permissions can be inherited from higher scopes.
- Assigning roles at the appropriate scope helps enforce least privilege.
- The principle of least privilege means giving users only the access they need.

## Outcome

Successfully explored Azure RBAC, its built-in roles, scope hierarchy, inherited permissions, and the role assignment workflow through the Azure Portal.

## Evidence: Azure Role-Based Access Control (RBAC)

The screenshot below shows the Storage Account successfully evaluated as compliant with the CostCentre tagging policy.

![Azure Role-Based Access Control (RBAC)](screenshots/role-assignment.png)

