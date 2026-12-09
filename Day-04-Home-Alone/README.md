# Day 04 — Home Alone

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

With Wareville deserted, McSkidy has spent the last few hours doing one of the less glamorous but important jobs in cybersecurity: creating an inventory.

If she is going to defend the town alone, she needs to know exactly which machines exist, what is running on them, and what could become a security risk. She begins walking through the Wareville Data Centre, documenting one machine at a time for the SOC inventory.

Most systems are as expected. Then she notices an old test machine tucked away in a corner: dusty, quiet, and clearly untouched for a long time. Fortunately, she still has the login details—although she cannot remember when she last used it.

This room introduces practical Linux commands for exploring a system safely from the terminal.

## Learning objectives

- Move around a Linux file system.
- Read file contents from the terminal.
- Check basic system information.
- Investigate a running service.

## What is the Linux terminal?

The Linux terminal is a text-based interface for communicating with an operating system. Instead of opening folders and clicking buttons, you type commands to inspect files, move between directories, and view system details.

A terminal prompt may look similar to this:

```text
username@hostname:~$
```

The format can vary, but it commonly shows:

- **Username** — the account currently in use.
- **Hostname** — the device name on the network.
- **Current directory** — where you are in the file system.
- **Prompt symbol** — usually `$` for a standard user.

## Commands learned in the room

| Command | Purpose |
| --- | --- |
| `whoami` | Shows the currently logged-in user. |
| `pwd` | Prints the current working directory. |
| `ls` | Lists files and directories. |
| `ls -la` | Shows a detailed list, including hidden files. |
| `cd` | Changes the current directory. |
| `cat filename` | Prints the contents of a file. |
| `less filename` | Opens a file one page at a time for easier reading. |
| `uptime -p` | Shows how long the system has been running in a readable format. |
| `lsb_release -a` | Displays Linux distribution information on systems where the command is available. |
| `free -h` | Displays memory usage in a human-readable format. |
| `df -h` | Displays disk-space usage in a human-readable format. |
| `systemctl status service-name` | Shows the status and recent information for a system service. |
| `\|` | Sends the output of one command into another command. This is called a pipe. |

## Other essential commands

These commands were included in my earlier learning notes and are useful foundations for working with Linux.

| Command | Purpose | Example |
| --- | --- | --- |
| `mkdir` | Creates a directory. | `mkdir practice` |
| `touch` | Creates an empty file. | `touch notes.txt` |
| `cp` | Copies a file or directory. | `cp notes.txt backup.txt` |
| `mv` | Moves or renames a file. | `mv notes.txt learning-notes.txt` |
| `grep` | Searches text for a word or pattern. | `grep "error" system-log.txt` |
| `history` | Shows recently used commands. | `history` |
| `man` | Opens a command's manual page. | `man ls` |

## Exploring the file system

Before making changes on a Linux system, it is useful to know two things:

1. Who am I logged in as?
2. Where am I currently located?

```bash
whoami
pwd
```

To see the contents of the current directory, use:

```bash
ls
```

For more details, including hidden files, use:

```bash
ls -la
```

In Linux, hidden files and directories usually begin with a dot. For example, `.config` is a hidden directory.

To move into another directory:

```bash
cd directory-name
```

To move up one level:

```bash
cd ..
```

## Reading files safely

The `cat` command is useful for quickly displaying a small text file:

```bash
cat notes.txt
```

For longer files, `less` is easier to read because it opens the content one page at a time:

```bash
less notes.txt
```

Inside `less`, use the arrow keys or Spacebar to move through the file. Press `q` to quit.

## Understanding pipes

A pipe, written as `|`, connects commands together. It sends the output from the command on the left into the command on the right.

For example:

```bash
cat notes.txt | less
```

This displays the contents of `notes.txt` using `less`, making a long file easier to read.

## Checking system information

Linux commands can quickly provide useful system details.

### System uptime

```bash
uptime -p
```

This shows how long the system has been running since its last restart.

### Linux distribution

```bash
lsb_release -a
```

This can show the Linux distribution and version. Some minimal Linux systems may not include this command.

### Memory usage

```bash
free -h
```

The `-h` option means “human-readable,” so memory values are easier to understand.

### Disk usage

```bash
df -h
```

This shows how much storage space is available on mounted file systems.

## Checking services

A service is a program that runs in the background and performs a task for the system. Examples include web servers, databases, and remote-access services.

On many Linux systems, `systemctl` can be used to inspect services:

```bash
systemctl status service-name
```

Replace `service-name` with the name of the service you want to check.

This command can show whether a service is running, inactive, or failed, along with recent log information. Checking services is useful during system administration and security investigations.

## Try it yourself: System Inventory Challenge

Use a practice environment or virtual machine. Do not run commands on systems you do not own or have permission to use.

1. Run `whoami` and identify the current user.
2. Run `pwd` to find your current location.
3. Use `ls -la` to look for hidden files or directories.
4. Create a safe practice directory with `mkdir cli-practice`, then move into it with `cd cli-practice`.
5. Create a practice file with `touch welcome.txt`, then confirm it exists with `ls`.
6. Run `uptime -p`, `free -h`, and `df -h` to build a small system inventory.
7. Find one text file you are allowed to read and open it with `less`.
8. Use `man ls` to discover one `ls` option you did not know before.
9. Use `systemctl status` on a service in your practice environment and identify whether it is active, inactive, or failed.

<details>
<summary>What this activity teaches</summary>

This activity practises the core habit of system enumeration: learning who you are, where you are, what files are present, and what services are running before making changes.

</details>

## Key takeaways

- The terminal is a powerful way to inspect and manage Linux systems.
- `whoami`, `pwd`, `ls`, and `cd` are essential navigation commands.
- `cat` and `less` help read text files from the terminal.
- `uptime -p`, `free -h`, and `df -h` reveal useful system information.
- `systemctl status` helps investigate the state of background services.
- Always confirm the system, user, and target before running a command.

## References

- [TryHackMe — Day 04 room](https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg)
- [Linux manual pages](https://man7.org/linux/man-pages/)
