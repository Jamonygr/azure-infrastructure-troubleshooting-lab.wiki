# Governance investigations

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / [Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) / Governance

Identify the policy, lock or reporting rule in force at the time of the event. Keep the requested boundary explicit.

## Before changing a setting

Compare the intended target with the actual assignment scope. Separate request-time decisions, inventory scans and work performed against existing resources. Include an unaffected resource in your verification plan.

## Six investigations

Open a ticket from the **Governance** filter or enter its ID in `./Lab.ps1 Show`. The third column is optional Microsoft Learn background reading. The lab itself works offline.

| Incident | Question to investigate | Microsoft Learn |
| --- | --- | --- |
| INC-003 · Deployment blocked at admission | Where did the policy inspect the labels in the rejected request? | [Azure resource tags](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) |
| INC-008 · Ledger configuration is frozen | What happens to a sibling if an edit changes the parent restriction? | [Management locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources) |
| INC-013 · Finance misses the monthly warning | Which sample should generate an alert and which should stay quiet? | [Budget alerts](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets) |
| INC-018 · An unapproved region passes review | Can a policy report noncompliance after a successful request? | [Policy effects](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics) |
| INC-023 · Cost allocation splits one product | How does the update handle a value that already exists? | [Resource tagging behavior](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) |
| INC-028 · Existing vaults remain noncompliant | What performs the change after the compliance scan? | [Remediation tasks](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/remediate-resources) |

## Compare two incidents

Compare INC-003 and INC-023. Explain why preventing an invalid create and bringing an existing inventory into compliance are different tasks.

Record your evidence and one preventive change in the [workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook). Review the [simulation boundaries](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Architecture) before drawing conclusions about a real environment.
