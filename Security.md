# Security investigations

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / [Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) / Security

Restore the approved path while checking what must remain inaccessible. Consider transport, endpoint approval, network rules and application identity separately.

## Before changing a setting

Find the last successful stage. A DNS answer, TCP handshake, server identity check and authorized operation each establish a different fact. State which control must remain effective when the service recovers.

## Six investigations

Open a ticket from the **Security** filter or enter its ID in `./Lab.ps1 Show`. The third column is optional Microsoft Learn background reading. The lab itself works offline.

| Incident | Question to investigate | Microsoft Learn |
| --- | --- | --- |
| INC-004 · Claims uploads fail before authentication | How far into the connection does the legacy client get? | [Storage TLS requirements](https://learn.microsoft.com/en-us/azure/storage/common/transport-layer-security-configure-minimum-version) |
| INC-009 · Warehouse uploads return 403 | Which parts of the network configuration changed during the subnet move? | [Storage network rules](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security) |
| INC-014 · Payments cannot retrieve startup keys | Does the destination seen by the client match an approved request? | [Private endpoint management](https://learn.microsoft.com/en-us/azure/private-link/manage-private-endpoint) |
| INC-019 · Finance reports fail certificate checks | What identity is the client expecting the server to prove? | [Azure SQL private connections](https://learn.microsoft.com/en-us/azure/azure-sql/database/private-endpoint-overview?view=azuresql) |
| INC-024 · Signing queue stops draining | Which other service still depends on the same build subnet? | [Key Vault network settings](https://learn.microsoft.com/en-us/azure/key-vault/general/network-security) |
| INC-029 · Renewed certificate never appears | Will the chosen approach continue working through the next rotation? | [Gateway certificate rotation](https://learn.microsoft.com/en-us/azure/application-gateway/key-vault-certs) |

## Compare two incidents

Compare INC-009 with INC-014. What does each network design require on the client side and on the resource side? Use only the topology supplied in that ticket.

Record your evidence and one preventive change in the [workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook). Review the [simulation boundaries](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Architecture) before drawing conclusions about a real environment.
