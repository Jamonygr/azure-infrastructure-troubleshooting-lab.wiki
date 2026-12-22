# Management investigations

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / [Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) / Management

Trace a signal from the workload through collection, storage and evaluation to delivery. For a recovery case, separate historical evidence from scheduled future work.

## Before changing a setting

Choose a known event or sample and follow it through each stage. Record the table, destination, time window or recipient expected to hold the next piece of evidence. For alerts, include one sample that must stay quiet.

## Six investigations

Open a ticket from the **Management** filter or enter its ID in `./Lab.ps1 Show`. The third column is optional Microsoft Learn background reading. The lab itself works offline.

| Incident | Question to investigate | Microsoft Learn |
| --- | --- | --- |
| INC-005 · The on-call phone stays silent | Was the condition detected even though the phone was silent? | [Action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups) |
| INC-010 · New payment host is missing from search | What does the heartbeat establish about the specific event stream? | [Collection rule associations](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-overview) |
| INC-015 · Audit workbook goes blank | What does a working metric tell you about the audit export? | [Key Vault log categories](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/supported-logs/microsoft-keyvault-vaults-logs) |
| INC-020 · Trend report loses its second month | Is the missing interval absent or merely outside the query window? | [Table retention](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure) |
| INC-025 · Checkout saturation went unnoticed | How should the same rule treat the two sample windows? | [Metric alert rules](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-metric-alert-rule) |
| INC-030 · Recovery drill cannot find yesterday’s copy | Which point can be recovered now, and what will protect the next day? | [VM backup and recovery](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-first-look-arm) |

## Compare two incidents

Compare INC-005 and INC-025. Show how the evidence separates an alert that never fired from one that failed to reach an operator.

Record your evidence and one preventive change in the [workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook). Review the [simulation boundaries](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Architecture) before drawing conclusions about a real environment.
