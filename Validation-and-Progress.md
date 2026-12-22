# Validation, hints and progress

[Lab wiki](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Home) / Learner state

## What changes the score?

Each case counts once. Six resolved cases complete a domain, and 30 complete the lab. The progress display rounds the overall percentage. Hints and attempts are tracked separately and never reduce your score.

| Action | State after the action |
| --- | --- |
| Read a new ticket | Open, with no attempts. |
| Reveal one hint | In progress. Only the requested hints are visible. |
| Save a draft | In progress. A changed setting clears obsolete check results. |
| Validate with a failure | In progress. The three results and the attempt are saved. |
| Pass all three checks | Resolved. The cause, repair and verification notes unlock. |
| Reset | Open. Initial settings return, and hints, attempts and the review clear for this case only. |

![Example progress after twelve successful investigations](https://raw.githubusercontent.com/Jamonygr/azure-infrastructure-troubleshooting-lab/main/wiki/images/progress.png)

## What the checks measure

A service can be reachable for the wrong reason. A diagnostic rule can catch an outage and still page the team on a normal sample. A role can allow a worker to read an object while giving it unapproved write access.

The checks test the intended outcome and the limits in the recovery goal. Some allow more than one configuration. Each check reports the behavior being assessed. The original evidence does not update when you edit a field. Use the saved check results to evaluate your new settings.

## Hint and solution boundaries

Hints appear one at a time. A hint request before saving browser changes keeps those edits in the browser. Select **Save draft** before leaving. The third hint still keeps the review locked. Only a successful validation returns the debrief.

The source is public. Anyone who reads the engine, guidance or test fixtures can discover the answers. For an unspoiled session, use the browser and CLI. These locks support self-study and are unsuitable for proctored testing.

## Progress across interfaces

Use one checkout per learner. The browser and CLI share the same local files. Reload the ticket after saving from another window. The dashboard refuses to replace a newer save from an outdated tab. The CLI supports an optional `-Revision` guard for scripted edits.

Keep personal notes outside tracked folders. To back up progress, stop the launcher, close active CLI sessions and copy only the JSON saves in `.lab/` to a separate folder. A fresh checkout begins empty.

[CLI reference](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/PowerShell-CLI) · [Recovery instructions](https://github.com/Jamonygr/azure-infrastructure-troubleshooting-lab/wiki/Troubleshooting)
