# Day 14 — The Pickpocket

> **Note:** Room-specific clues, questions, answers, flags, and malware demonstrations are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

It is Blackout Week in Wareville. The GET Bandits, Echo and Techo, have cut the town's power, leaving McSkidy working by the glow of a backup generator.

On a recovered machine, she finds a small program that had been quietly running in the background. It was not harmless: it had been collecting saved browser passwords across the town.

The program is malware—specifically, an **information stealer**. This room focuses on awareness: what malware is, how it commonly reaches a device, and the everyday habits that reduce its impact.

## Learning objectives

- Understand what malware is and challenge common myths about it.
- Recognise common malware categories.
- Learn what an information stealer targets.
- Understand why careful downloads, password managers, and MFA matter.
- Know what to do when malware is suspected.

## What is malware?

**Malware** is short for **malicious software**: software designed to harm a device, steal information, disrupt services, or provide unauthorised access.

Malware does not need to be loud or obvious. Successful malware is often designed to run quietly so that the user does not notice it.

## Common malware myths

| Myth | Reality |
| --- | --- |
| “I would know if my computer was infected.” | Malware can run quietly without visible symptoms. |
| “Only suspicious websites spread malware.” | Fake downloads, convincing email attachments, ads, and compromised sites can all be dangerous. |
| “Antivirus makes me completely safe.” | Security software is important, but it is one layer of protection—not a guarantee. |
| “Only large companies are targeted.” | Personal accounts, passwords, and financial information are valuable targets too. |

## Common types of malware

| Type | Plain-English explanation |
| --- | --- |
| Virus | Malicious code that attaches to a file or program and can spread when it runs. |
| Worm | Malware that can spread across networks without needing a user to open a file. |
| Trojan | Malware disguised as something legitimate or useful. |
| Ransomware | Malware that encrypts or blocks access to files and demands payment. |
| Spyware / information stealer | Malware that silently collects information such as credentials, browser data, or session information. |
| Adware | Software that displays unwanted advertising and may track user activity. |

## What is an information stealer?

An **information stealer**, sometimes called an **info stealer**, is malware designed to collect valuable information from an infected device.

Depending on the malware and the device, it may target:

- Browser-saved credentials
- Session cookies or browser data
- Saved form data
- Cryptocurrency wallet information
- Documents and files
- System and network details

An info stealer often runs under the same user account as its victim. This can allow it to access information that the operating system makes available to that signed-in user.

## How malware commonly arrives

Info stealers rely on someone running them. Common delivery methods include:

- Cracked or pirated software
- Fake installers and download pages
- Malicious ads or search results
- Unexpected email attachments or links
- Fake browser extensions or updates

The safest habit is simple: download software from the developer's official website, a trusted app store, or an approved organisational source.

If an offer seems too good to be true—especially a free copy of paid software—pause before downloading it. The real cost may be access to your accounts and data.

## Password managers and browser-saved passwords

Browsers can save passwords for convenience. They generally protect this data using operating-system security features, but malware running in the same user context may be able to access browser credential stores or steal active sessions.

A reputable password manager can improve security by:

- Generating long, unique passwords for every account
- Storing passwords in an encrypted vault
- Reducing password reuse
- Helping users identify weak or reused passwords

A password manager is not a complete defence against malware, especially malware that can capture what a user types. It is still a valuable layer because it makes broad password reuse and simple credential theft less damaging.

## Multi-factor authentication (MFA)

**Multi-factor authentication (MFA)** adds another verification step after a password. Common second factors include an authenticator-app code, a security key, or a biometric check.

MFA makes it harder for someone to access an account using only a stolen password. Prefer phishing-resistant methods, such as security keys, where available. MFA should be combined with unique passwords, careful downloads, and updated devices.

## If you suspect malware

If you think a device may be infected:

1. Disconnect it from networks if it is safe to do so and follow your organisation's procedures.
2. Report the issue to IT or a security team if the device is managed by an organisation.
3. Run an approved security scan or seek trusted technical support.
4. From a known-clean device, change passwords for important accounts and review active sessions.
5. Enable MFA where it is available.
6. Do not reuse passwords that may have been exposed.

Avoid downloading “cleaning tools” from pop-ups, ads, or unknown websites. Use trusted security software and official support channels.

## Try it yourself: Safe Download Decisions

For each fictional download, choose **Download**, **Verify first**, or **Avoid**.

| Situation | Suggested decision |
| --- | --- |
| An update is offered through the software's built-in updater. | Download, after confirming it is the expected application. |
| A search-result ad offers a “free premium” version of paid software. | Avoid. |
| A colleague sends an unexpected installer by email. | Verify first through a separate trusted channel. |
| You need a browser extension, and it is listed in the official browser extension store. | Verify the developer and reviews first. |

<details>
<summary>What this activity teaches</summary>

Malware often reaches users through ordinary-looking downloads. Taking a moment to verify the source can prevent an infection before it starts.

</details>

## Key takeaways

- Malware is malicious software and may operate without obvious signs.
- Information stealers target credentials, browser data, sessions, and other valuable information.
- Avoid cracked software and downloads from unverified sources.
- A password manager helps create unique passwords and reduce the impact of credential theft.
- MFA provides an important additional layer of account protection.
- If malware is suspected, use trusted support channels and change important credentials from a known-clean device.

## References

- [TryHackMe — The Pickpocket](https://tryhackme.com/room/malwareawareness-aoc2026-593d0b1e31)
- [CISA — Four Easy Ways to Stay Safe Online](https://www.cisa.gov/sites/default/files/2024-09/Secure-Our-World-4-Easy-Ways-Stay-Safe-Online-Tip-Sheet.pdf)
- [CISA — Personal Security Considerations](https://www.cisa.gov/sites/default/files/2024-06/personal-security-considerations-action-guide-critical-infrastructure-workers_06-07-2024_508.pdf)
