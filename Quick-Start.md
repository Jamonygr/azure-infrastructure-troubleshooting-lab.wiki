# Quick start

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / Getting started

## What you need

- A writable copy of this repository and [PowerShell 7.2+](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell) (the `pwsh` command).
- A current browser for the dashboard. For a terminal-only session, use [the CLI](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/PowerShell-CLI).
- No module downloads or Azure credentials. The optional Microsoft Learn reading links require internet access.

## Start the dashboard

If you already cloned the project, open its root folder in a terminal. Otherwise download the [repository ZIP](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/archive/refs/heads/main.zip) or run these two commands.

```powershell
git clone https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab.git
Set-Location azure-infrastructure-troubleshooting-lab
```

Start the local server from the folder containing `Start-Lab.ps1`.

```powershell
pwsh -NoProfile -File ./Start-Lab.ps1
```

Keep the terminal open. Visit [the dashboard](http://127.0.0.1:8787/) on the same computer. The launcher binds to the loopback address only. Closing the browser leaves the server running. Press Ctrl+C in the terminal to stop it.

## Work your first incident

1. Search for **INC-001** or select **Networking** in the sidebar. The screenshot shows a practice session with some cases already completed. Your first queue should show 30 open.
2. Read the goal and compare the export worker with the management host. Write down one fact that differs and one that both share.
3. Select **Validate fix** before making an edit. The failed check gives you a baseline. No cloud requests are sent.
4. Inspect the allowed settings and change the smallest set that explains the evidence. Use **Save draft** to pause or **Validate fix** to save and evaluate.
5. If you are stuck, select **Reveal hint 1**. Each request reveals one more clue. You can use all three without losing credit.
6. When all checks pass, compare your reasoning with the unlocked review. Continue with the next case or use **Reset** to repeat this one.

![Sample incident queue showing filters and progress](https://raw.githubusercontent.com/Jamonygr/azure-infrastructure-troubleshooting-lab/main/wiki/images/queue.png)

## Switch to another port

```powershell
pwsh -NoProfile -File ./Start-Lab.ps1 -Port 8790 -NoBrowser
```

Open [port 8790](http://127.0.0.1:8790/) manually. Use any available port from 1024 through 65535. A lab session shares progress with the CLI running in the same checkout.

[PowerShell commands](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/PowerShell-CLI) · [All incidents](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Incident-Catalog) · [Troubleshooting](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Troubleshooting)
