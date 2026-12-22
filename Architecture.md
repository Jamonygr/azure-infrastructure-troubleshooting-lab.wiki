# Runtime and network architecture

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / Architecture

## What runs on your computer

![One PowerShell module serves the browser dashboard and CLI](https://raw.githubusercontent.com/Jamonygr/azure-infrastructure-troubleshooting-lab/main/wiki/images/diagrams/architecture-overview.svg)

The simulator models a constrained set of outcomes. A ticket contains an initial configuration and a snapshot of evidence. A change replaces one or more allowed values. Three case-specific checks evaluate the resulting configuration. Each case is independent.

| Component | Responsibility |
| --- | --- |
| `cases/INC-*.json` | Ticket, recovery goal, evidence, field choices and starting values. |
| `engine/Lab.psm1` | Shared case state, input validation, revision checks and release of hints and reviews. |
| `engine/Probes.ps1` | Simulated service and policy outcomes for each incident. |
| `Lab.ps1` | CLI formatting, JSON and exit status. |
| `Start-Lab.ps1` | Local HTTP listener and learner-facing API. |
| `dashboard/` | Bundled interface, graphics and styles. |
| `.lab/` | Saved progress in this checkout. Git ignores this directory. |

The dashboard calls `127.0.0.1` on the selected port. The launcher serves three static assets and a small API. It rejects unexpected hosts, cross-origin requests and API calls missing the current session token. It does not expose arbitrary repository files. The CLI calls the module directly. Keep the listener local.

## A change from start to finish

A learner opens INC-007 and sees the original gateway events. The browser receives the current settings and a revision. The CLI can change those settings while the ticket is open.

When an interface saves, the engine takes a per-incident file lock and reads the latest state. The browser supplies its revision automatically. If it is stale, it receives a conflict and the newer save stays intact. A successful save writes a temporary file before replacing the incident JSON. The original evidence remains available for comparison.

## The fictional Azure environment

![Branch and storefront paths into a hub and four spokes](https://raw.githubusercontent.com/Jamonygr/azure-infrastructure-troubleshooting-lab/main/wiki/images/diagrams/network-topology.svg)

The address plan follows the [landing zone topology](https://github.com/Jamonygr/azure-landing-zone-lab#topology-at-a-glance). Each ticket includes the resources and constraints that matter for its investigation. For example, a policy exception or a host replacement in one case never changes another.

| Location | Examples in the evidence |
| --- | --- |
| Hub | Inspection appliance, Application Gateway and forwarding paths |
| Management | Control host, monitoring workspace and alert routing |
| Shared services | Private endpoints for storage, SQL and Key Vault |
| Production | Web instances, API subnets, workers and managed identities |
| Branch | Traffic forwarded through the hub to production |

**Simulation limits.** The simulator uses saved examples and deterministic checks. It does not contact service endpoints, replay actual packets, issue credentials or model Azure propagation delays. A pass only establishes the stated conditions for this exercise. Some cases intentionally enforce a narrower operating policy than the platform supports.

[Validation model](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Validation-and-Progress) · [Practice workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook)
