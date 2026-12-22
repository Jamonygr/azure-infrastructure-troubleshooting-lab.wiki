# Networking investigations

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / [Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) / Networking

Trace one request from the source to its intended destination. Start with a successful comparison, then locate the first point where the failing request differs.

## Before changing a setting

Draw the request path with source, destination, port and expected return path. For a probe, include the identity of the component making the request. A successful direct check does not prove that another client is taking the same route.

## Six investigations

Open a ticket from the **Networking** filter or enter its ID in `./Lab.ps1 Show`. The third column is optional Microsoft Learn background reading. The lab itself works offline.

| Incident | Question to investigate | Microsoft Learn |
| --- | --- | --- |
| INC-001 · Overnight exports time out | Which two clients disagree, and what resource do they have in common? | [Private endpoint DNS](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration) |
| INC-007 · Storefront returns 502 after release | Where does the gateway decide whether a backend is available? | [Application Gateway probes](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-probe-overview) |
| INC-011 · Checkout calls stall after a rollout | What is the first decision for a request from the replacement subnet? | [Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) |
| INC-016 · Orders pool drops to zero healthy nodes | Which observation confirms that an instance can serve a real order? | [Load Balancer probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview) |
| INC-021 · Branch users lose the inventory service | How does a request from a branch differ from one initiated in the hub? | [Peering behavior](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview) |
| INC-026 · Settlement traffic misses the firewall | Would a second destination in the same subnet follow the same effective route? | [Route selection](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview) |

## Compare two incidents

For INC-007 and INC-016, compare the request a user makes with the request that the platform uses to decide health. What can a direct test prove in each case?

Record your evidence and one preventive change in the [workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook). Review the [simulation boundaries](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Architecture) before drawing conclusions about a real environment.
