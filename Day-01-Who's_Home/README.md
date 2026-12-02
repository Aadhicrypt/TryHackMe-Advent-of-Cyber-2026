# Day 01 — Who's Home?

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Overview

This Day 1 room introduced the basics of operating systems, user accounts, groups, and event logging. My focus here is on the general cybersecurity concepts I learned, rather than the room-specific investigation.

## Concepts learned

### Operating systems

An operating system (OS) is system software that sits between users, applications, and computer hardware. When we open a program, save a file, or connect a device, the OS coordinates the request and communicates with the appropriate hardware through device drivers.

An OS is responsible for areas such as:

- Process management
- Memory management
- File and storage management
- Device management
- User and access management
- Security controls

Common operating systems include Windows and macOS. Linux is technically a kernel; distributions such as Ubuntu, Kali Linux, and Parrot OS combine the Linux kernel with additional software to provide a complete operating system.

### User accounts

A user account is an identity that an operating system uses to recognize an individual user. It is similar to an employee ID badge in an organization: it identifies a person and helps determine which resources they can access.

User accounts commonly include:

- A username
- Authentication credentials
- Group memberships
- Permissions and assigned privileges
- Personal files and settings

Separate accounts help protect users' files and make it possible to associate activities with particular identities.

### Account types and privileges

Different accounts have different levels of access:

| Account type | Typical capabilities |
| --- | --- |
| Standard user | Use applications and manage permitted personal files and settings. |
| Administrator | Perform administrative actions, such as installing software, changing system settings, and managing accounts. |
| Guest | Receive limited access according to the system or organization policy. |

Administrative access should be granted carefully. The principle of least privilege means giving an account only the permissions needed for its intended work.

### Groups

Groups make access management easier. Instead of configuring permissions separately for every person, an administrator can assign permissions to a group and add the relevant accounts to it.

Examples of groups include:

- Users
- Administrators
- Guests
- Backup Operators

### Managing local accounts

On Windows, **Local Users and Groups** can be opened with:

```text
lusrmgr.msc
```

This tool can be used to manage local accounts, groups, and group membership. Its availability depends on the Windows edition.

On Linux, account and group information is commonly stored in files under `/etc/`:

| File | Purpose |
| --- | --- |
| `/etc/passwd` | Stores account information. |
| `/etc/group` | Stores group information. |
| `/etc/shadow` | Stores password hashes and password-aging information. |

Some useful Linux commands are:

| Command | Purpose |
| --- | --- |
| `sudo adduser username` | Create a user on supported distributions. |
| `sudo passwd username` | Set or change a password. |
| `sudo deluser username` | Delete a user on supported distributions. |
| `sudo addgroup groupname` | Create a group on supported distributions. |
| `sudo usermod -aG groupname username` | Add a user to a supplementary group. |
| `id username` | Display user ID and group information. |
| `groups username` | Display a user's group memberships. |

> Command availability and syntax can vary by Linux distribution. Check the relevant manual page before using administrative commands.

### Event logging

Event Viewer is a useful Windows administration and investigation tool. It records important system activity, much like a machine diary. Security events can include successful or failed logons, account creation, and account changes.

Two event IDs introduced in this room were:

| Event ID | Meaning |
| --- | --- |
| `4624` | Successful logon |
| `4720` | User account created |

On Linux, logs are commonly found under `/var/log`. Exact log locations depend on the distribution and logging service.

## Key takeaways

- User accounts establish identities on a system.
- Groups simplify the assignment of permissions to multiple users.
- Administrative privileges should be restricted using least privilege.
- Windows Event Viewer and Linux logs provide useful evidence when investigating account activity.

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26?ref=blog.tryhackme.com)
