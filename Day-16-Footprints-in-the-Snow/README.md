# Day 16 — Footprints in the Snow

> **Note:** Room-specific clues, answers, flags, and account details are intentionally not published in this repository in accordance with TryHackMe policy.

## Overview

Logs are the footprints left behind by a system. This room introduces log analysis: using timestamps, event types, and context to investigate suspicious authentication activity.

## What logs tell us

Logs can record sign-ins, failed access attempts, process activity, file access, and network connections. A single entry rarely proves an attack. Analysts build a timeline and look for unusual patterns.

For example, repeated failed sign-ins followed by a successful sign-in may need investigation—especially when the activity comes from an unfamiliar location, device, or account.

## Authentication-log essentials

On Linux, authentication events are commonly stored in a log file or in the system journal. The exact location depends on the distribution:

| Environment | Common source |
| --- | --- |
| Debian and Ubuntu | `/var/log/auth.log` |
| Red Hat–family systems | `/var/log/secure` |
| systemd-based systems | `journalctl` output |

An authentication record often includes a timestamp, service or process, event type, account name, and source address. Read those fields together; one field alone rarely tells the whole story.

## Safe commands for an authorised lab

These read-only examples help you review authentication events on a system you own or are authorised to investigate:

```bash
less /var/log/auth.log
grep "Failed password" /var/log/auth.log
grep "Accepted" /var/log/auth.log
journalctl -u ssh
journalctl -u sshd
```

`less` lets you browse a file without editing it. `grep` narrows the view to matching events. `journalctl` reads the system journal; use `ssh` or `sshd` according to the service name used by the host. On many systems, these commands require suitable log-reading permissions.

## Recognising a possible password-spraying or brute-force pattern

A useful starting pattern is:

1. Multiple failed attempts appear in a short time window.
2. The attempts target one or more accounts from the same source.
3. A success follows from that source or during the same sequence.
4. New activity occurs after the successful sign-in.

This is a lead, not a verdict. Confirm the source, account owner, approved maintenance, MFA records, and later activity before deciding what happened.

## A simple investigation process

1. **Define the question** — What alert or behaviour are you investigating?
2. **Set the time window** — Start with the period around the alert.
3. **Filter relevant records** — Focus on the affected account, host, or event type.
4. **Build a timeline** — Read events in chronological order.
5. **Add context** — Check expected maintenance, account ownership, and approved activity.
6. **Document the result** — Close, escalate, or confirm an incident based on evidence.

## Failed authentication is not always an attack

Failed logins can be caused by mistyped passwords, expired credentials, automated services, or configuration mistakes. They become more concerning when they are repeated, unusually timed, spread across many accounts, or followed by a successful login from the same unexpected source.

## Try it yourself: Timeline practice

Classify this fictional sequence:

| Time | Event |
| --- | --- |
| 09:00 | Failed login for a user account |
| 09:01 | Failed login for the same account |
| 09:02 | Successful login for the same account from an unfamiliar device |

What evidence would you collect before escalating? Consider the account owner, usual sign-in devices, source location, and activity after the login.

## Key takeaways

- Logs are evidence, not conclusions.
- Timelines help analysts understand the order and relationship of events.
- Context separates expected activity from suspicious behaviour.
- Clear documentation helps the next analyst continue the investigation.

## References

- [TryHackMe — Footprints in the Snow](https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx)
- [NIST — Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)
- [systemd journalctl manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
