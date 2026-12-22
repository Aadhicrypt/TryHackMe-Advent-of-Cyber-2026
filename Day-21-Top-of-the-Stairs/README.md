# Day 21 — Top of the Stairs

> **Note:** Room-specific clues, answers, flags, vulnerable versions, and privilege-escalation steps are intentionally not published in this repository in accordance with TryHackMe policy.

> **Authorisation required:** Privilege-escalation testing must only be performed in a lab, on your own system, or with explicit written permission.

## Overview

This room introduces **privilege escalation**: when a user or process gains permissions beyond those it should have.

Privilege escalation is serious because a small initial compromise can become a complete system compromise if access controls, configurations, or software are weak.

## Horizontal and vertical escalation

| Type | Meaning |
| --- | --- |
| Horizontal privilege escalation | Moving from one user's account to another account with a similar privilege level. |
| Vertical privilege escalation | Gaining a higher level of privilege, such as moving from a standard user to an administrator or root account. |

## Why least privilege matters

The principle of least privilege means giving users, processes, and services only the permissions needed for their work.

If a standard account is compromised, least privilege limits what an attacker can do. Overly broad permissions, unpatched software, unsafe configurations, and exposed credentials can all create a path to higher privileges.

## Defensive practices

- Apply security updates promptly, especially for privileged components.
- Review administrator and sudo-like permissions regularly.
- Remove unused accounts and unnecessary privileged access.
- Use strong authentication and MFA for administrative accounts.
- Monitor changes to privileged groups, services, and scheduled tasks.
- Centralise logs and investigate unusual privilege changes.

## Try it yourself: Permission review

Consider a fictional employee account that only needs to read reports and submit support requests.

Which permissions should it *not* receive by default?

- Ability to install system-wide software
- Ability to create administrator accounts
- Ability to change security settings
- Ability to access every other employee's files

The answer is all of them. Grant additional access only when there is a clear business need, an approval process, and regular review.

## Key takeaways

- Privilege escalation turns limited access into broader access.
- Horizontal and vertical escalation affect different kinds of permissions.
- Least privilege reduces the impact of a compromised account.
- Patching, permission reviews, MFA, and monitoring are key defences.

## References

- [TryHackMe — Top of the Stairs](https://tryhackme.com/room/privilegeescalation-aoc2026-2owxuuuvpt)
- [CISA — Principles of Least Privilege](https://www.cisa.gov/resources-tools/resources/least-privilege)
- [MITRE ATT&CK — Privilege Escalation](https://attack.mitre.org/tactics/TA0004/)
