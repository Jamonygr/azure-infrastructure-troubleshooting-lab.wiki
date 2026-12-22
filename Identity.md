# Identity investigations

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / [Incident catalog](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) / Identity

Name the caller, intended operation and precise target. Then compare the authentication step with the authorization decision.

## Before changing a setting

Write down who issued the credential, which identity is represented and the resource it names. If issuance succeeds, inspect the effective permissions at the destination. Keep the rights of adjacent resources out of your repair.

## Six investigations

Open a ticket from the **Identity** filter or enter its ID in `./Lab.ps1 Show`. The third column is optional Microsoft Learn background reading. The lab itself works offline.

| Incident | Question to investigate | Microsoft Learn |
| --- | --- | --- |
| INC-002 · Image previews disappear | Does success in the inventory view demonstrate the requested data operation? | [Azure roles for Blob access](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access) |
| INC-006 · API restart fails during initialization | Which permission system is evaluating the application today? | [Key Vault data roles](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide) |
| INC-012 · Night shift cannot restart a worker | Did the affected resource keep the same parent after the change? | [Role assignment scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview) |
| INC-017 · Invoice worker cannot get a usable token | What does the worker need to identify before it can request a usable token? | [Managed identity token requests](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token) |
| INC-022 · Report links stop working | How is a link signed, and what access window did the business approve? | [Shared Key restrictions](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent) |
| INC-027 · Release job fails before deployment | Which job context produced the claims in the failed exchange? | [Federated identity trust](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust-user-assigned-managed-identity) |

## Compare two incidents

Compare INC-002 with INC-006. Which evidence establishes that the application has reached its target, and which evidence explains what it is allowed to do?

Record your evidence and one preventive change in the [workbook](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Practice-Workbook). Review the [simulation boundaries](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Architecture) before drawing conclusions about a real environment.
