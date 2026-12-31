# Azure Monitor and Cloud Monitoring

## Project Overview

This section documents the monitoring and alerting exercises completed as part of the **NovaTech Secure Cloud Infrastructure** project.

The objective was to understand how Azure administrators monitor virtual machine performance, configure alerts, review resource activities, and check the health of Azure services.

## 1. Azure Monitor Metrics

Used Azure Monitor Metrics to examine the performance of the Linux virtual machine:

`vm-novatech-web-001`

Explored the following metrics:

| Metric | Description |
|---|---|
| Percentage CPU | Measures virtual machine processor utilisation. |
| Network In Total | Measures the total network data received. |
| Network Out Total | Measures the total network data sent. |

These metrics help identify resource utilisation patterns and potential performance issues.

## 2. Azure Alerts

Created and deployed a CPU monitoring alert for:

`vm-novatech-web-001`

Alert configuration:

| Setting | Configuration |
|---|---|
| Alert name | `NovaTech-High-CPU-Alert` |
| Signal | Percentage CPU |
| Operator | Greater than |
| Aggregation | Average |
| Threshold | 80% |
| Evaluation frequency | 5 minutes |
| Lookback period | 5 minutes |
| Severity | 3 - Informational |
| Status | Enabled |

The alert is designed to notify the administrator when average CPU utilisation exceeds 80%.

## 3. Azure Action Groups

Created an action group named:

`NovaTech-Email-Notifications`

Configured an email notification using an accessible email address and attached the action group to the CPU alert.

Action groups define the notification methods Azure uses when alert conditions are met.

## 4. Azure Activity Log

Explored Azure Activity Log to review management activities performed on resources in the project.

Reviewed activities associated with:

- `vm-novatech-web-001`
- `stnovatechlab001`

Observed recorded VM and storage account activities.

Activity Log is useful for tracking resource operations, deployment history, configuration changes, and identifying which account performed an operation.

## 5. Azure Service Health

Explored Azure Service Health to understand how administrators monitor Azure service availability and planned changes.

The following sections were reviewed:

| Section | Observation |
|---|---|
| Service issues | No active service issues reported |
| Planned maintenance | No planned maintenance events found |
| Health advisories | No health advisories found |

Service Health helps administrators stay informed about service disruptions, maintenance activities, and advisories that could affect their Azure resources.

## 6. Screenshots and Evidence

The following screenshots document the practical exercises:

### VM Performance Metrics

![Azure VM CPU Metrics](screenshots/vm-cpu-metrics.png)

### High CPU Alert

![Azure High CPU Alert](screenshots/vm-high-cpu-alert.png)

### Azure Activity Log

![Azure Activity Log](screenshots/azure-activity-log.png)

### Azure Service Health

![Azure Service Health](screenshots/azure-service-health.png)

## 7. Learning Outcomes

Through this exercise, I gained practical experience in:

- Monitoring virtual machine CPU utilisation.
- Analysing inbound and outbound network traffic.
- Creating and deploying Azure metric alerts.
- Configuring email notifications using Action Groups.
- Reviewing Azure resource activities through Activity Log.
- Checking Azure service issues and planned maintenance through Service Health.

## Conclusion

This exercise strengthened my understanding of Azure monitoring and alerting. It demonstrated how cloud administrators can observe resource performance, receive notifications about potential problems, investigate management activities, and monitor the health of Azure services.

These skills form an important part of managing and maintaining reliable cloud infrastructure.
