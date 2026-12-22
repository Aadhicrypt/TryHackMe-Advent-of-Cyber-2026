# Day 18 — Homemade

> **Note:** Room-specific clues, answers, flags, commands, and attack-chain details are intentionally not published in this repository in accordance with TryHackMe policy.

## Overview

This room examines **Living Off the Land (LOTL)**: the misuse of legitimate tools already present on a device. Instead of introducing obvious custom malware, an attacker may abuse trusted system utilities to blend into normal activity.

## Why LOTL is challenging

Legitimate tools are used every day by administrators and support teams. A security product cannot simply block every trusted utility without disrupting real work.

Defenders therefore ask a more useful question:

> Is this normally trusted tool being used in a normal way, by the expected user, on the expected device, at the expected time?

## What analysts look for

- An unusual parent-child process relationship.
- Unexpected command-line arguments.
- A trusted utility launching from an unusual location.
- Downloads or network connections that do not fit the device's role.
- New persistence mechanisms, such as unexpected scheduled tasks.
- Activity outside normal administrative hours or accounts.

## Detection in context

No single event is automatically malicious. Analysts correlate process, network, file, and account events into a timeline. Tools such as Sysmon can provide useful telemetry about process creation, network connections, and file creation.

## Turning events into an investigation timeline

For Windows endpoints with Sysmon configured, these event types are often useful:

| Sysmon event | Why it matters |
| --- | --- |
| Event ID 1 — Process Create | Shows a process, its parent, command line, and user context. |
| Event ID 3 — Network Connection | Connects a process to a destination and port. |
| Event ID 11 — File Create | Can show a file written by a process. |
| Event ID 13 — Registry Value Set | May reveal configuration or persistence changes. |

Availability depends on the organisation's Sysmon configuration. The events are starting points for investigation, not proof of malicious activity.

## Read-only log review in an authorised lab

The following PowerShell commands read recent Sysmon events. They do not launch tools, change settings, or run a payload.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=3} -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=11} -MaxEvents 20
```

When reviewing an event, compare the parent process, account, command line, destination, and time with what is normal for that device. A browser connecting to the internet may be expected; a management utility making an unusual external connection under a standard user account may deserve attention.

## Defensive investigation questions

1. Which process started the activity, and what launched it?
2. Which account and device were involved?
3. Did the process create a file, make a connection, or change a configuration?
4. Is the behaviour expected for that user's job and the device's role?
5. What other events happened immediately before and after it?

## Reducing risk

- Apply least privilege to users and service accounts.
- Restrict unnecessary scripting and administrative tools where practical.
- Maintain application control and endpoint detection.
- Centralise logs and alert on unusual tool behaviour.
- Train users to recognise phishing and fake download prompts.

## Try it yourself: Normal or unusual?

Consider two fictional events:

| Event | Initial assessment |
| --- | --- |
| An IT automation account runs an approved management tool during a scheduled patch window. | Likely expected; verify against the change record. |
| A standard user account launches an administrative utility that immediately contacts an unknown external destination. | Suspicious; investigate the user, device, command line, and destination. |

## Key takeaways

- LOTL abuses trusted tools rather than relying only on custom malware.
- Trust in a tool's publisher does not prove that its current use is safe.
- Detection depends on behaviour, context, and event correlation.

## References

- [TryHackMe — Homemade](https://tryhackme.com/room/livingofftheland-aoc2026-c6bd7rx4o6)
- [LOLBAS Project](https://lolbas-project.github.io/)
- [Microsoft Sysmon](https://learn.microsoft.com/sysinternals/downloads/sysmon)
- [MITRE ATT&CK — System Binary Proxy Execution](https://attack.mitre.org/techniques/T1218/)
