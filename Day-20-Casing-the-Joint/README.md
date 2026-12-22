# Day 20 — Casing the Joint

> **Note:** Room-specific clues, answers, flags, scan results, and walkthrough commands are intentionally not published in this repository in accordance with TryHackMe policy.

> **Authorisation required:** Network scanning may affect systems and create alerts. Scan only systems you own or are explicitly authorised to assess.

## Overview

This room introduces network reconnaissance with Nmap. Defenders and authorised testers use reconnaissance to understand which systems and services are exposed, then use that evidence to prioritise security work.

## What is network reconnaissance?

Network reconnaissance is the process of gathering information about reachable systems and services. In an authorised assessment, this may identify:

- Which hosts are reachable.
- Which ports accept connections.
- Which services appear to be running.
- Which service versions need review or patching.

An open port is not automatically a vulnerability. It is evidence that a service is listening and should be understood in context.

## Ports and services

A port is like a numbered door used by a network service. A server can use different ports for different services, such as web applications, remote administration, or databases.

The goal is not to scan everything without purpose. The goal is to identify authorised assets, validate the expected services, and investigate unexpected exposure.

## Nmap commands for an authorised training target

Replace `TARGET` only with a TryHackMe lab machine, your own host, or a target named in written permission.

```bash
nmap TARGET
nmap -sV TARGET
nmap -p 80,443 TARGET
nmap -oN scan-results.txt TARGET
```

| Command | Purpose |
| --- | --- |
| `nmap TARGET` | Performs Nmap's default scan against an authorised target. |
| `nmap -sV TARGET` | Attempts to identify the services and versions listening on discovered ports. |
| `nmap -p 80,443 TARGET` | Limits the scan to the specified ports. |
| `nmap -oN scan-results.txt TARGET` | Saves normal-format results for authorised documentation and review. |

Nmap commonly reports ports as **open**, **closed**, or **filtered**. Open means a service accepted the probe; closed means the host responded but no service is listening there; filtered means a firewall or another control prevented Nmap from determining the state. Results should be validated against asset records and change history.

## A practical reconnaissance workflow

1. Confirm the written scope, testing window, and safe rate.
2. Start with the smallest scan that answers the question.
3. Compare discovered hosts, ports, and services with what the owner expects.
4. Record the target, time, command, and output securely.
5. Investigate unexpected exposure through the agreed process; do not log in to or alter a service unless allowed.
6. Report what was observed and any limitations of the scan.

## Safe scanning principles

- Obtain written permission and a clear scope first.
- Use the least intrusive approach that meets the objective.
- Respect rate limits and stop conditions.
- Record time, source, target, and results.
- Do not access or alter discovered services unless explicitly permitted.
- Report unexpected exposure responsibly.

## Defensive value

Asset owners can use authorised scanning to discover forgotten services, verify firewall rules, identify outdated software, and reduce their attack surface.

## Try it yourself: Exposure review

For a fictional server, compare the expected and observed services:

| Service | Expected? | Action |
| --- | --- | --- |
| Public web service | Yes | Confirm updates and secure configuration. |
| Remote administration service | No | Investigate ownership and restrict exposure. |
| Unknown service | No | Escalate for validation and review logs. |

## Key takeaways

- Reconnaissance helps defenders understand their own exposed services.
- Open ports are evidence, not proof of a vulnerability.
- Scope, rate control, and documentation are essential to safe scanning.
- Unnecessary exposed services increase attack surface.

## References

- [TryHackMe — Casing the Joint](https://tryhackme.com/room/nmap-aoc2026-qd4d569xun)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [CISA — Secure by Design](https://www.cisa.gov/securebydesign)
