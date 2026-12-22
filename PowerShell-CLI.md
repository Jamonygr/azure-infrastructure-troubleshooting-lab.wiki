# PowerShell command reference

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / Terminal

Run commands in a PowerShell 7.2+ prompt at the repository root. Use a second terminal if the dashboard is already running. CLI-only practice works without starting the local listener.

## Commands

| Command | Behavior |
| --- | --- |
| `./Lab.ps1 Help` | Print examples and status codes. |
| `./Lab.ps1 List` | Show every ticket and its saved status. |
| `./Lab.ps1 Show INC-007` | Display the brief, evidence, current values, allowed values and any unlocked hints. |
| `./Lab.ps1 Hint 7` | Unlock one more hint for INC-007. |
| `./Lab.ps1 Set 7 -Change 'key=value'` | Save one edit using a key and exact option shown by `Show`. |
| `./Lab.ps1 Validate 7` | Run three checks on the saved settings. |
| `./Lab.ps1 Progress` | Show totals, resolutions, active cases and hints per domain. |
| `./Lab.ps1 Reset 7 -Force` | Discard one case’s saved work and lock its review again. |

Use the full incident ID or its numeric part. The `key=value` strings above illustrate the format. Copy the real values from the options in your ticket. Values with spaces belong inside the same quotes.

## Test a hypothesis

The example below inspects the storefront outage without revealing the correct repair. It asks you for the setting and value to test.

```powershell
./Lab.ps1 Show INC-007
$edit = Read-Host 'Enter one key=value pair from the available options'
./Lab.ps1 Set INC-007 -Change $edit
./Lab.ps1 Validate INC-007
$LASTEXITCODE
```

For a combined change, use a PowerShell string array. All changes are checked before the new state is written.

```powershell
$edits = @(
    (Read-Host 'First key=value')
    (Read-Host 'Second key=value')
)
./Lab.ps1 Validate INC-007 -Change $edits
```

From outside PowerShell, use `pwsh -NoProfile -File ./Lab.ps1 Show 7`. Start a PowerShell prompt for examples that use arrays.

## Structured output and revisions

```powershell
$ticket = ./Lab.ps1 Show 7 -Json | ConvertFrom-Json
$ticket.fields | Format-Table key, value, options
$ticket.checks | Format-Table label, passed
$ticket.revision
```

For a draft that depends on the current version, provide the revision you read. If a browser session saved new work first, the command rejects the old revision. Read the case again and reapply only the edits you still want.

```powershell
$edit = Read-Host 'One key=value pair'
./Lab.ps1 Set 7 -Change $edit -Revision $ticket.revision
```

| Exit code | Meaning |
| --- | --- |
| 0 | Successful command. For `Validate`, all checks passed. |
| 1 | Invalid input, a closed case, a rejected save or another command error. |
| 2 | The validation ran and at least one check failed. |

An unresolved check is an expected part of practice. `Show` reads the last saved results without using another attempt. A solved incident remains read-only until reset.

[Validation and progress](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Validation-and-Progress) · [Troubleshooting](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Troubleshooting)
