# Azure Policy: Enforce Cost Centre Tagging

## Project Overview

As part of the NovaTech Secure Cloud Infrastructure project, I implemented a custom Azure Policy to enforce mandatory CostCentre tagging on resources deployed within the `rg-novatech-cloud-lab` resource group.

## Policy Configuration

- **Policy name:** Require-CostCentre-Tag
- **Assignment name:** Enforce-CostCentre-Tag
- **Scope:** rg-novatech-cloud-lab
- **Effect:** Deny
- **Enforcement mode:** Enabled
- **Required tag:** CostCentre

## Policy Definition

The policy checks whether a resource has the required CostCentre tag. If the tag is missing, Azure denies the deployment.

## Testing and Validation

I performed three validation checks:

1. Attempted to create a Storage Account without the CostCentre tag. Azure blocked the deployment.
2. Created a Storage Account with `CostCentre=IT` and `Environment=Development`. The deployment succeeded.
3. Checked Azure Policy Compliance and confirmed that the Storage Account was listed as compliant.

## Key Lessons Learned

- Azure Policy helps enforce organisational governance standards.
- The Deny effect prevents non-compliant resource deployments.
- Resource Group tags do not automatically inherit to individual resources.
- Compliance reporting helps identify whether deployed resources meet assigned policy requirements.

## Outcome

Successfully implemented and tested a custom Azure Policy that enforces CostCentre tagging within the NovaTech project.


## Evidence: Azure Policy Compliance

The screenshot below shows the Storage Account successfully evaluated as compliant with the CostCentre tagging policy.

![Storage Account Compliance](screenshots/storage-account-compliance.png)
