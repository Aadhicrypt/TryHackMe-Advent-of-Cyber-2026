# Day 03 — Gone Phishing

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Overview

In this room, a convincing email persuades Wareville residents to act without checking whether it is real. McSkidy is the one person who stops, looks closely, and asks questions.

This article records the general phishing awareness lessons I learned. It does not reproduce the room's investigation or solutions.

## What is phishing?

Phishing is a **social engineering attack**. Instead of breaking a piece of software, an attacker tries to persuade a person to take an unsafe action.

They may try to get someone to:

- Reveal a password or other sensitive information
- Click a malicious link
- Open an unexpected attachment
- Send money or change payment details
- Install harmful software

Phishing can arrive through email, text messages, social media, phone calls, or fake websites.

## Why phishing works

Phishing messages often use emotions to make people react before they think. Three common persuasion tactics are:

| Tactic | How it works |
| --- | --- |
| Authority | The message pretends to come from a manager, bank, school, or other trusted organization. |
| Reward | It promises something attractive, such as a prize, refund, or special offer. |
| Urgency | It creates time pressure: “Act now” or “Your account will be closed.” |

These tactics do not automatically prove a message is a scam, but they are good reasons to pause and verify before acting.

## Red flags to check

### 1. Sender address and display name

The sender's display name is only a label. Click or tap it to check the full email address. A message that claims to be from an organization but comes from an unrelated address is suspicious.

Even a familiar looking address is not final proof that a message is safe. Treat it as one clue, not the whole answer.

### 2. Lookalike domains

Attackers may register a domain that looks similar to a real one. They can replace a letter with a similar-looking character, remove a letter, or add extra words.

For example, a careful reader should compare every character in a web address rather than trusting a quick glance.

### 3. Hidden links

The text shown in an email link is not always the destination it opens. On a computer, hover over a link to preview the address. On a phone, press and hold the link to inspect it.

If a request is unexpected, do not use the link in the message. Open the organization's official website yourself or use a saved bookmark instead.

### 4. Urgent or emotional language

Messages that demand immediate action are designed to make people skip their usual checks. Pause when you see threats, deadlines, unexpected rewards, or requests for secrecy.

### 5. Unexpected attachments and requests

Be cautious with unexpected attachments, especially when the message asks you to enable something, sign in, or share personal information.

### 6. Generic or overly personal greetings

“Dear Customer” can be a warning sign, but a message that uses your real name can still be phishing. Attackers can use public information to make messages look more convincing.

## What about AI-written phishing?

Good grammar and professional writing do not prove that an email is legitimate. AI can help attackers create polished and personalized messages.

The important habit is still the same: inspect the request and verify it through a trusted, independent route.

## What to do with a suspicious message

Use this simple process:

1. **Pause** - Do not react to pressure or urgency.
2. **Inspect** - Check the sender, web address, links, attachments, and request.
3. **Verify independently** - Contact the person or organization using a phone number, website, or contact method you already trust, not the information in the message.
4. **Report** - Use your organization's reporting process or your email provider's spam/phishing option.
5. **Delete** - After reporting, remove the message without replying, clicking, or opening attachments.

If you entered a password or other information, change the affected password through the official website, enable MFA where possible, and contact the relevant IT or security team promptly.

## Try it yourself: Can You Spot the Phish?

Put your phishing awareness skills into practice with six fictional email scenarios. Each one includes learner questions and a separate answer key.

[Can You Spot the Phish? – Test Your Email Security Awareness](../phishing-awareness-exercise.md)

## Key takeaways

- Phishing targets people by using trust, urgency, fear, or reward.
- A polished message, correct grammar, or familiar name does not guarantee legitimacy.
- Check the sender, domain, links, attachments, and unexpected requests.
- Verify through a separate, trusted channel before acting.
- Report and delete suspicious messages instead of interacting with them.

## Optional tool: VirusTotal

[VirusTotal](https://www.virustotal.com/gui/home/url) can scan a URL or file with multiple security engines. It can be useful when investigating a **non-sensitive** suspicious link or file.

> **Warning:** Do not upload real passwords, confidential documents, private files, or sensitive URLs to public analysis services. Submitted items may be shared with security partners. When in doubt, report the message to your organization or email provider instead.

## References

- [TryHackMe - Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet)
- [VirusTotal](https://www.virustotal.com/gui/home/url)
- [FTC - How to Recognize and Avoid Phishing Scams](https://consumer.ftc.gov/articles/how-recognize-avoid-phishing-scams)

