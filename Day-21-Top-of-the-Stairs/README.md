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

## Where excessive privilege can come from

Privilege escalation is not one single issue. During an authorised review, defenders look for conditions such as:

| Area | What to review |
| --- | --- |
| Account permissions | Unnecessary administrator, root, or group membership. |
| Sudo rules | Commands a user may run with elevated rights. |
| File permissions | Files or directories writable by the wrong users or groups. |
| Scheduled tasks and services | Processes that run with high privilege but use unsafe paths or files. |
| Installed software | Missing security updates and components with known security fixes. |
| Secrets | Passwords, keys, or tokens stored where ordinary users can read them. |

The presence of one of these conditions is a reason to investigate. It does not automatically prove that escalation is possible.

## Safe enumeration in an authorised Linux lab

These commands help establish the current user's identity and visible permissions. They do not attempt to gain additional access.

```bash
whoami
id
groups
pwd
ls -la
sudo -l
```

| Command | Purpose |
| --- | --- |
| `whoami` | Shows the current username. |
| `id` | Shows the user ID, group ID, and group memberships. |
| `groups` | Lists the groups assigned to the current user. |
| `pwd` | Confirms the current working directory. |
| `ls -la` | Lists files, including hidden files, with permissions and ownership. |
| `sudo -l` | Lists the commands the current user is allowed to run with `sudo`, when permitted. |

Run these only against your own system or an authorised training target. Record observations and report unsafe permissions; do not use them to move beyond the agreed scope.

## Reading Linux permission strings

`ls -la` displays a permission string such as `-rwxr-x---`. The first character identifies the type (`-` for a file and `d` for a directory). The remaining characters are three groups of permissions:

| Group | Meaning |
| --- | --- |
| First three | Owner permissions. |
| Middle three | Group permissions. |
| Last three | Everyone else. |

Within each group, `r` means read, `w` means write, and `x` means execute. A file that can be modified by an untrusted user but is later run by a privileged service needs urgent review.

## A responsible review workflow

1. Confirm the target and scope before collecting information.
2. Identify the current account, groups, and expected role.
3. Compare visible permissions with the account's business need.
4. Check configuration and file ownership for excessive access.
5. Validate a suspected issue with the smallest safe observation allowed.
6. Document the evidence, risk, affected asset, and recommended fix.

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
