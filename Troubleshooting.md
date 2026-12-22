# Troubleshooting the simulator

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / Local support

These steps address the lab software and keep incident solutions out of the guide.

## The terminal cannot find pwsh

Install [PowerShell 7](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell), reopen the terminal and run `pwsh -NoProfile -Command '$PSVersionTable.PSVersion'` from a PowerShell prompt. The minimum is 7.2. Windows PowerShell 5.1 cannot run this lab.

## The script cannot be found or cannot run

Extract the entire ZIP before launching. Run `Get-ChildItem` and confirm that `Lab.ps1`, `Start-Lab.ps1`, `cases`, `dashboard` and `engine` appear together. On a managed system, follow the local script execution policy. Use a writable folder for saved progress.

## The dashboard does not load

Keep the launcher terminal open. Check the exact URL it prints and open it on the same machine. If the port is occupied, choose another one.

```powershell
pwsh -NoProfile -File ./Start-Lab.ps1 -Port 8790 -NoBrowser
```

Then open [the local listener](http://127.0.0.1:8790/). If the network policy prevents a loopback listener, the [CLI](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/PowerShell-CLI) still works directly.

## My browser shows an older configuration

Select **Reload** on the ticket after editing from the terminal. If the browser warns about newer changes, record any unsaved edits you still need before reloading. After a server restart refresh the browser page to get a new session. Make sure both interfaces use the same repository folder.

## Validation exits with code 2

A check is still failing. Read the results and recovery goal together. An unchanged case should initially fail. Code 1 indicates an input or runtime problem. Use `./Lab.ps1 Show 7` to see the exact field names and allowed values for INC-007.

## I need to start a case again

Reset removes one saved configuration, its hints, validation history and review. It leaves all other cases intact.

```powershell
./Lab.ps1 Reset INC-007 -Force
```

For an unreadable save, stop the launcher and back up the affected JSON file from `.lab/` before moving that one file outside the checkout. The next session uses the initial state for that case. Keep an untouched copy of the original if you need to recover your notes.

## Report a problem

Include the lab revision, platform, PowerShell version, incident ID, command and a minimal description. Remove personal paths and any sensitive data. Keep full repairs out of issue titles and screenshots.

[Quick start](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Quick-Start) · [Validation and progress](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Validation-and-Progress)
