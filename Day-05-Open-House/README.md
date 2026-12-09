# Day 05 — Open House

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

Something about the phishing email has been bothering McSkidy all morning.

It was not a generic scam. Every person in Wareville received one, and every message was different. The baker's email mentioned her bakery. The harbourmaster's email mentioned his boat. Each message felt personal, as if the sender already knew the recipient.

McSkidy realizes that the attackers may not have needed to break into anything. The town may have shared the information itself—one public page, post, and document at a time.

To understand how the phishing campaign was made so convincing, McSkidy begins looking at Wareville the way an attacker would: by examining information already available online.

## Learning objectives

- Understand what OSINT is and why attackers use it.
- Learn why unlinked web pages are not necessarily private.
- Understand file metadata and the information it can reveal.
- Learn why reused usernames can expose more information than expected.

## What is OSINT?

**OSINT** means **Open Source Intelligence**.

In cybersecurity, OSINT is the collection and analysis of information that is publicly available. This can include:

- Public social-media profiles
- Company websites and staff pages
- News articles and public documents
- Domain and website information
- Images and their metadata
- Usernames used on public platforms

OSINT is not automatically malicious. Security teams, journalists, researchers, and investigators use it too. The key difference is permission, purpose, and how the information is used.

Attackers can use publicly available details to make phishing emails more believable. For example, knowing a person's role, workplace, interests, or email format can help an attacker create a message that feels trustworthy.

## Public information can build a bigger picture

One public detail may not seem dangerous by itself.

A staff page may list names and job titles. A social-media post may mention an upcoming trip. A public document may contain an author name. A reused username may connect several accounts.

Individually, these details can be harmless. Combined, they can create a detailed picture of a person or organization.

This is why cybersecurity is not only about software updates and passwords. It is also about understanding what information is available in public.

## `robots.txt` is not a security control

Many websites have a file named `robots.txt`.

It gives instructions to search engines about pages that the website owner does not want included in search results. For example, it may contain paths marked with `Disallow`.

However, `robots.txt` does **not** protect a page from being accessed. It is a request to search engines, not an access-control mechanism.

A useful rule to remember is:

> **Unlinked does not mean private.**

Sensitive pages and files should be protected with proper authentication and authorization, not simply hidden from navigation menus or search engines.

## What is metadata?

**Metadata** is information stored inside a file that describes the file itself.

For example, metadata may contain:

- File name and type
- Creation and modification dates
- Camera model used for a photo
- Software used to create a document
- Document title or author
- GPS location data in some images

Metadata is often created automatically. It may not be visible when you open a file normally, but it can still be present in the file.

This matters because a document or image can unintentionally reveal information about the person, device, or software used to create it.

## Reading metadata with ExifTool

[ExifTool](https://exiftool.org/) is a command-line tool that can display metadata from many file formats.

A basic command looks like this:

```bash
exiftool document.pdf
```

This reads metadata from `document.pdf`.

Only inspect files you own or have permission to analyze. Before publishing a file, consider whether it contains metadata that should be removed.

## Username reuse

Many people reuse the same username across different websites. This is convenient, but it can make it easier to connect accounts that were meant to remain separate.

For example, one username might appear on:

- A forum profile
- A social-media account
- A gaming platform
- A public comment section
- A work-related document

An attacker may use these connections to learn about a person's interests, workplace, relationships, or habits. That information can make phishing messages more convincing.

Using different usernames for unrelated parts of your online life can reduce how easily your accounts are connected.

## Using OSINT responsibly

OSINT should always be used ethically and legally.

- Only investigate systems, accounts, and files that you own or are authorized to assess.
- Do not attempt to bypass access controls.
- Do not collect, publish, or misuse other people's personal information.
- Treat public information with care; public does not mean harmless.
- Use OSINT knowledge to improve privacy and security, not to target people.

## Try it yourself: Your Digital Footprint Check

This activity focuses only on your own public information.

1. Search for your own name or an online username you use publicly.
2. Make a short list of the information you can find, such as an old profile, public photo, or hobby.
3. Ask yourself: could these details help someone write a more convincing message to me?
4. Review your public profile privacy settings.
5. If you have a file you created yourself, inspect its metadata locally with ExifTool:

   ```bash
   exiftool your-file-name.pdf
   ```

6. Decide whether the file contains information you would prefer not to publish.

> Never upload confidential documents, private photos, or sensitive files to public analysis websites.

<details>
<summary>What this activity teaches</summary>

This activity demonstrates that OSINT often begins with ordinary information shared online. It also helps build the habit of reviewing your own public footprint before someone else does.

</details>

## Key takeaways

- OSINT is information collected from public sources.
- Attackers can combine small public details to make phishing messages more believable.
- `robots.txt` is not a method for protecting sensitive pages.
- Metadata can reveal details that are not visible in a file's normal view.
- Reusing usernames can connect separate online identities.
- OSINT should be used ethically, legally, and only with authorization.

## References

- [TryHackMe — Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
- [ExifTool](https://exiftool.org/)
- [OWASP — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/)
