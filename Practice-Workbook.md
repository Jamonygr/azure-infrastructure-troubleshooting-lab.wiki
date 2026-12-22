# Incident response workbook

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / Practice

## First shift

Start with the five foundation tickets. Give yourself one attempt without hints. Record a piece of evidence that ruled out your first alternative explanation.

- [ ] INC-001 · Compare two clients making the same request.
- [ ] INC-002 · Identify the exact operation a worker needs to perform.
- [ ] INC-003 · Match the resource request against the policy contract.
- [ ] INC-004 · Find the stage at which the client stops.
- [ ] INC-005 · Trace a page from detection to delivery.

## Second shift

Choose a symptom that can arise at multiple layers. For example, work INC-002 and INC-009 together. Both involve storage access. Write down why the evidence calls for different changes. For an application outage, compare INC-007 and INC-016. Explain how you distinguish a service failure from an unreliable health report.

## Advanced shift

Pick a high-impact case from the [catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog). Before validating, predict what a healthy client and an unauthorized client would experience. After the review unlocks, turn one observation into a preventive check.

## Handoff template

Copy this block into your own notes. Use only simulated details.

```text
Ticket and severity
Affected users and business impact
First observed symptom and time
Evidence that narrows the fault
Competing explanation and why it is less likely
Smallest proposed change
Risk and rollback
Three validation results
Root cause in my own words
One preventive action
```

A strong handoff lets the next engineer reproduce your reasoning, verify that service recovered and identify what still needs attention. If one check is failing, keep the incident open and describe the remaining risk.

[Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) · [CLI reference](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/PowerShell-CLI)
