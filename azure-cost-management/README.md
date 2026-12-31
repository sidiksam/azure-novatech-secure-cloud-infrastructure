# Azure Cost Management

## Overview

This section explores Azure Cost Management tools for monitoring cloud expenditure, setting spending limits, and identifying opportunities to reduce costs.

The exercise was completed using the Azure Portal as part of the NovaTech Secure Cloud Infrastructure project.

## 1. Cost Analysis

Used Azure Cost Analysis to review spending for the selected billing period.

- **Total cost observed:** $62.03
- **Resource identified:** `vm-novatech-web-001`
- **Tool:** Azure Cost Analysis
- **Analysis:** Grouped costs by resource to identify which resource contributed to the expenditure.

The observed cost included resources from another resource group that I had created separately.

![Azure Cost Analysis](screenshots/cost-analysis-overview.png)

## 2. Azure Budget Configuration

Created a monthly budget at the subscription scope to monitor expenditure across the subscription.

| Configuration | Value |
|---|---|
| Budget name | `NovaTech-Monthly-Budget` |
| Reset period | Monthly |
| Budget amount | $70 |
| Expiration date | 1 January 2027 |

### Budget alert thresholds

| Threshold | Amount |
|---|---:|
| 50% | $35 |
| 80% | $56 |
| 100% | $70 |

Configured email notifications for the budget thresholds.

![Azure Budget Configuration](screenshots/azure-budget-configuration.png)

## 3. Cost Recommendations

Explored Azure Cost Recommendations and received a recommendation to consider a Virtual Machine Reserved Instance.

Reserved Instances can reduce eligible virtual machine compute costs in exchange for a longer-term commitment.

I did not purchase a reservation because this project is primarily for learning and practical experimentation, where flexibility is important.

![VM Reserved Instance Recommendation](screenshots/vm-reserved-instance-recommendation.png)

## 4. Key Learnings

Through this exercise, I learned how to:

- Use Azure Cost Analysis to monitor expenditure.
- Group costs by individual resources.
- Create a subscription-level monthly budget.
- Configure spending alerts at different thresholds.
- Understand Azure Virtual Machine Reserved Instance recommendations.
- Recognise the importance of monitoring cloud spending and managing resource costs.

**Important:** Azure budgets provide spending notifications. They do not automatically stop resources or prevent additional charges.
