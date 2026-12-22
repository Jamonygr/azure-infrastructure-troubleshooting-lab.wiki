# Azure Infrastructure Troubleshooting Lab wiki

![Azure Infrastructure Troubleshooting Lab documentation](https://raw.githubusercontent.com/Jamonygr/azure-infrastructure-troubleshooting-lab/main/wiki/images/readme.svg)

Investigate 30 simulated Azure production incidents. Inspect the evidence, adjust local settings and run three recovery checks. Download the [lab repository](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab) to practice offline. The five domains share a fictional landing zone and a single set of progress files.

## Start here

- [Quick start](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Quick-Start) covers the launcher, browser controls and a first investigation.
- [Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) lists all 30 tickets by ID, domain, severity and difficulty.
- [Practice workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook) gives you an investigation template and a route through the lab.

## Learn by domain

| Area | Investigative question |
| --- | --- |
| [Networking](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Networking) | Where does the request first stop following the expected path? |
| [Identity](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Identity) | Who made the request, against what resource and with what permission? |
| [Governance](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Governance) | Which rule was in scope when the operation happened? |
| [Security](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Security) | Can the approved client connect while the other paths stay closed? |
| [Management](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Management) | Where does the signal disappear between the service and the operator? |

## Operate the simulator

- [Runtime and network architecture](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Architecture) separates simulated infrastructure from local components.
- [PowerShell command reference](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/PowerShell-CLI) covers CLI edits, JSON and exit codes.
- [Validation and progress](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Validation-and-Progress) explains hints, locked reviews and stale drafts.
- [Troubleshooting the lab](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Troubleshooting) covers setup and recovery.
- [Contributing](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/blob/main/CONTRIBUTING.md) describes how maintainers can change scenarios.

[Return to the repository overview](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/blob/main/README.md)

![Sample dashboard showing incident status and severity](https://raw.githubusercontent.com/Jamonygr/azure-infrastructure-troubleshooting-lab/main/wiki/images/queue.png)
