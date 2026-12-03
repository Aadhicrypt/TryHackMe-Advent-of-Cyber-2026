# Day 02 — Key Under the Mat

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Overview

In this room, McSkidy investigates suspicious access to Wareville's gift-tracking system. The affected accounts have something important in common: weak passwords.

This article records the general password-security lessons I learned. It does not reproduce the room's investigation or solutions.

## What is a weak password?

A weak password is one that an attacker can guess, find or crack with little effort. It is like locking your front door but leaving the key under the welcome mat.

Weak passwords often use information or patterns that are easy to predict, such as:

- Common words, phrases, or number sequences such as `12345678`, `password`, `admin`, `ilovecat`
- Names, birthdays, or other personal information
- Keyboard patterns such as `qwerty`
- A word followed by a year or number such as `tom2011`
- The same password on more than one website

## How passwords are attacked

Attackers use several methods to try to gain access to accounts.

| Attack              | Simple explanation                                                           | What it targets                                |
| ------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------- |
| Brute-force attack  | The attacker systematically tries many possible combinations.                | Short passwords and limited character choices. |
| Dictionary attack   | The attacker tries lists of common words, phrases, and known weak passwords. | Dictionary words and predictable patterns.     |
| Credential stuffing | The attacker tries a password leaked from one service on other services.     | Reused passwords.                              |

The time needed to guess a password can vary greatly. Length, unpredictability, how a service stores passwords, and the attacker's resources all matter.

## Building safer passwords

Good password habits do not need to be difficult. Focus on these three ideas:

1. **Make it long.** Longer passwords are generally harder to guess. A memorable passphrase made from several unrelated words can help. `CactusWindowMapleRiver`
2. **Make it unique.** Use a different password for every account. One leaked password should not unlock other accounts. `C@ctu5-W!nd0w-M@pl3-R!ve6#!` (fictional example, not a password to reuse.)
3. **Avoid predictable choices.** Do not rely on names, dates, common phrases, or easy substitutions such as replacing `a` with `@`. `(Password --> P@ssword)`

### Password managers

A password manager is an encrypted vault that can generate and store a different strong password for every account. Instead of remembering many passwords, you protect the vault with one strong **master password.**

Many password managers can also offer useful features such as autofill and breach monitoring. Features differ by product, so review a manager's security and privacy information before choosing one.

## Multi-factor authentication (MFA)

Even a strong password can be stolen through phishing, malware, or a data breach. MFA adds another check before access is granted.

MFA combines two or more different types of proof:

- **Something you know** — a password or PIN.
- **Something you have** — a phone, authenticator app, or security key.
- **Something you are** — a fingerprint or face scan.

For example, a password plus a code from an authenticator app is MFA. It makes account takeover harder because a stolen password alone is not enough. MFA is an important extra layer, but users should still watch for phishing attempts. Security keys and other phishing-resistant methods provide stronger protection against fake login pages.

## Try it yourself: Password Hygiene Mini Challenge

Do not use or share a real password for this activity.

Read these fictional account setups and rank them from **highest** to **lowest** risk before reading the answers.

| Account | Setup |
| --- | --- |
| A | A short password based on a person's name and birth year. |
| B | One long password used for an email account, a shopping account, and a forum. |
| C | A unique, randomly generated password stored in a password manager, with MFA enabled. |

<details>
<summary>Show the answer</summary>

1. **Account A** is highest risk because it is short and predictable.
2. **Account B** is risky because password reuse can turn one breach into several compromised accounts.
3. **Account C** is lowest risk of the three because it uses a unique password and MFA.

</details>

### Optional practice

For a fictional account, write down four unrelated words and turn them into a long passphrase. Do not reuse a real password and do not post the passphrase online. The aim is to practise making a long, memorable secret -- not to share one.

## Key takeaways

- Long, unique passwords protect accounts better than short or predictable ones.
- Password reuse enables credential-stuffing attacks.
- A password manager makes unique passwords easier to use.
- MFA provides an important second layer of protection.
- **Never test your real, active passwords** on random websites. Even on trusted tools like Bitwarden or Have I Been Pwned, a good security habit is to test a _similar variation_ (for example, changing a couple of letters or numbers) rather than typing your exact live banking or email password.

## References

- [TryHackMe — Key Under the Mat](https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12)
- [Have I Been Pwned?](https://haveibeenpwned.com/)

