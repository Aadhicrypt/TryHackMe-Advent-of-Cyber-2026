# Day 09 — Next Door Neighbour

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

> **Authorisation required:** Test for IDOR vulnerabilities only in a lab, on your own application, or where you have explicit written permission. Accessing another person's data without permission is harmful and may be illegal.

## Story

McSkidy now knows who she is dealing with: the GET Bandits. Their web-focused attacks raise an urgent question—how much damage have they already caused?

The Wareville Gazette's subscriber portal is especially worrying. It holds personal subscriber information, so McSkidy logs in to her own account and checks whether the application correctly protects each user's data.

This room introduces **Insecure Direct Object References (IDOR)**: a vulnerability that happens when an application trusts a user-controlled reference without checking whether the user is allowed to access the requested object.

## Learning objectives

- Understand what an IDOR vulnerability is and why it happens.
- Learn the difference between authentication and authorization.
- Recognise object identifiers in URLs and application requests.
- Understand why hiding or encoding an identifier does not fix missing access control.
- Learn the server-side controls that prevent IDOR vulnerabilities.

## What is an IDOR?

**IDOR** stands for **Insecure Direct Object Reference**.

An application uses an object reference to identify something it stores, such as an account, order, file, invoice, or support ticket. The reference might appear in a URL, a form field, a request body, or an API request.

For example:

```text
https://example.com/account?user_id=54
```

In this example:

| Part | Meaning |
| --- | --- |
| `account` | The page or endpoint being requested. |
| `user_id` | The parameter name. |
| `54` | The identifier the application uses to select an account. |

An IDOR exists when the server returns the object named by the reference without checking that the signed-in user is permitted to access it.

## The coat-check analogy

Imagine a hotel coat check. You receive ticket number 42 for your coat.

A secure attendant checks both the ticket and that the coat belongs to you. An insecure attendant only reads the ticket number. If someone asks for ticket 43, the attendant hands over another person's coat without asking any questions.

An IDOR works in a similar way. The application may recognise that a user is logged in, but it fails to check whether that user is allowed to access the specific account, file, or record they requested.

## Authentication vs. authorization

These concepts are related, but they answer different questions.

| Check | Question it answers | Example |
| --- | --- | --- |
| Authentication | “Who are you?” | Logging in with an account. |
| Authorization | “Are you allowed to access this specific resource?” | Checking that a customer can view only their own invoice. |

An application can authenticate someone correctly and still have an IDOR vulnerability if it skips authorization checks for each requested object.

> Being logged in does not mean a user is allowed to access every record in the system.

## Why predictable IDs can be risky

Applications commonly use numbers as IDs because they are simple and efficient. A sequential ID is not automatically a vulnerability.

The problem begins when the server assumes that knowing an ID is proof of permission.

For example, an account page should not return a customer's data merely because a request contains an account ID. The server must confirm that the requested account belongs to the current user, or that the current user has an appropriate role.

## Why hiding the ID is not enough

Developers sometimes try to hide a numeric identifier by changing its format. For example, they might encode it with Base64 or replace it with a longer-looking value.

This can make guessing harder, but it does not fix an IDOR by itself.

- **Base64 is encoding, not encryption.** It changes how data looks but does not protect it with a secret key.
- **Random identifiers help reduce guessing.** They are useful as an additional layer of defence.
- **Server-side authorization is the real fix.** The application must check permission every time it retrieves, changes, or deletes an object.

If a valid identifier is exposed through a shared link, forwarded message, browser history, or another mistake, a random ID alone cannot prevent unauthorized access.

## How developers prevent IDOR

The main defence is **object-level authorization** on the server.

Before returning or changing an object, the application should:

1. Identify the current user from a trusted session or access token.
2. Retrieve the requested object.
3. Check that the user owns the object or has the required role and permission.
4. Deny access when the check fails.
5. Log relevant access events and review unusual patterns.

Developers should apply these checks to every endpoint that reads, updates, or deletes user-controlled objects.

## Try it yourself: Authorization Check Challenge

Use only a training lab, your own test application, or an environment where you have permission.

Imagine a web application with two users: **Alex** and **Sam**. Each has an invoice.

| Request | Expected result |
| --- | --- |
| Alex requests Alex's invoice | Allowed, if Alex is authenticated. |
| Sam requests Sam's invoice | Allowed, if Sam is authenticated. |
| Alex requests Sam's invoice | Denied, unless Alex has an authorised administrative role. |
| An unauthenticated visitor requests any invoice | Denied. |

Write down the authorization rule in one sentence:

> “A user may access an invoice only when ...”

<details>
<summary>Example answer</summary>

A user may access an invoice only when the server confirms that the invoice belongs to that user or the user has an authorised role that permits access.

</details>

## Key takeaways

- IDOR is an access-control vulnerability, not simply a problem with numbers in a URL.
- Authentication proves identity; authorization checks permission for a specific action or object.
- A predictable ID can make an access-control flaw easier to discover, but the missing authorization check is the real vulnerability.
- Base64 and other forms of obscurity are not access control.
- Server-side object-level authorization must be enforced on every sensitive request.
- Test only in environments where you are explicitly authorised.

## References

- [TryHackMe — Next Door Neighbour](https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v)
- [Day 9 walkthrough video](https://www.youtube.com/watch?v=XHtR67Cywmg)
- [OWASP — Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP API Security Top 10 — Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
