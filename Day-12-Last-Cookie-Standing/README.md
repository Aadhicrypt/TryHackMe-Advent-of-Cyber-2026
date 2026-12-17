# Day 12 — Last Cookie Standing

> **Note:** Room-specific clues, questions, answers, flags, and exploitation steps are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

> **Authorisation required:** Test for race conditions only in a training lab, on an application you own, or where you have explicit written permission.

## Story

McSkidy's investigation leads to the Wareville Incident Review Portal. The portal uses an AI-assisted reviewer to classify suspicious reports and recommend whether an investigation token should be issued.

The business rule seems simple: **one report should produce one investigation token**.

However, the portal has issued multiple tokens for the same report. The AI's classification is not the problem; the backend has failed to enforce the rule when several operations happen at nearly the same time.

This room introduces **race conditions**, a class of bugs where the result of an operation depends on timing and uncontrolled access to shared state.

## Learning objectives

- Understand what a race condition is.
- Learn the difference between sequential and concurrent operations.
- Understand the Time-of-Check to Time-of-Use (TOCTOU) problem.
- Learn why business rules must remain correct under concurrency.
- Explore defensive controls such as transactions, locks, constraints, and idempotency.

## What is a race condition?

A **race condition** occurs when two or more operations interact with the same shared data at overlapping times, and the final result depends on which operation finishes first.

Concurrency is normal in modern applications. A web server may process many requests at once. The problem arises when those requests read and change shared state without enough coordination.

## The last-cookie analogy

Imagine a bakery with one cookie left.

Two customers ask for it almost at the same moment:

1. The cashier checks whether a cookie is available.
2. Both customers are told that one is available.
3. Both customers are given the last cookie.
4. The bakery has now promised one item twice.

Each availability check looked correct by itself. Together, the result breaks the business rule: one cookie should be sold only once.

The same kind of mistake can happen in software when several requests act on the same record before the application updates its state.

## Sequential vs. concurrent requests

| Processing style | What happens |
| --- | --- |
| Sequential | One operation finishes before the next begins. Later operations see the updated state. |
| Concurrent | Operations overlap. More than one operation may see the same old state before it changes. |

An application can appear correct during normal, one-at-a-time testing and still fail when requests overlap.

## The TOCTOU problem

**TOCTOU** stands for **Time-of-Check to Time-of-Use**.

It describes a gap between:

1. **Time of check** — the application checks whether an action is allowed.
2. **Time of use** — the application performs the action based on that check.

If another operation changes the shared state between those two moments, the original decision may no longer be valid.

For example, an application might check that no investigation token exists, then create one. If multiple requests perform the same check before any of them records the new token, the one-token rule can be broken.

## The AI is not the access-control decision maker

In the room's scenario, the AI reviewer can analyse a report and recommend an action. That can be useful, but it must not be the component that enforces a security or business rule.

The backend is responsible for ensuring that rules such as “one report, one token” remain true—even when requests arrive at the same time.

> An AI recommendation can support a decision. Trusted backend controls must enforce it.

## Defending against race conditions

The best defence depends on the application and database, but common approaches include:

| Control | How it helps |
| --- | --- |
| Atomic operation | Treats a state change as one indivisible action. Other operations cannot observe a partially completed change. |
| Database transaction | Groups related database work so it succeeds or fails together. |
| Uniqueness constraint | Lets the database reject duplicate records that violate a rule. |
| Locking | Coordinates access to a shared resource while it is being changed. |
| Idempotency key | Ensures that repeating the same logical request does not create an additional side effect. |
| Server-side validation | Checks business rules where the protected state is actually stored. |

For a one-token-per-report rule, a database uniqueness constraint on the report identifier can provide a strong final safeguard. The application should handle a duplicate attempt safely rather than issuing another token.

## Idempotency: safe repetition

An **idempotent** operation produces the same intended result even if it is repeated.

For example, if a client repeats a request because of a network timeout, the server should recognise that it is the same logical action and return the original result instead of creating a duplicate payment, order, or token.

Idempotency is especially valuable for APIs, payment systems, account changes, and other actions with important side effects.

## Try it yourself: Business Rule Review

Consider this rule for a fictional ticketing system:

> “Each event ticket can be sold only once.”

Answer these questions:

1. What shared state must the application protect?
2. What could go wrong if two purchase requests overlap?
3. Which controls could help enforce the rule?

<details>
<summary>Example answers</summary>

1. The ticket's availability and purchase record are shared state.
2. Both requests could see the ticket as available and create two sales for one ticket.
3. A database transaction, a lock, an atomic update, and a uniqueness constraint can help enforce one sale per ticket.

</details>

## Key takeaways

- Race conditions happen when concurrent operations use shared state without enough coordination.
- A check can become outdated before an action is completed; this is the TOCTOU problem.
- Correct sequential behaviour does not prove an application is safe under concurrency.
- Security and business rules must hold regardless of request timing.
- AI can support analysis, but trusted backend code must enforce protected actions.
- Atomic operations, transactions, constraints, locks, and idempotency help prevent duplicate side effects.

## References

- [TryHackMe — Day 12 room](https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p)
- [Day 12 video walkthrough](https://youtu.be/eZ0w-KBNv8E?si=UEX-82UWll4ZAKGh)
- [MITRE CWE-362 — Race Condition](https://cwe.mitre.org/data/definitions/362.html)
- [MITRE CWE-367 — TOCTOU Race Condition](https://cwe.mitre.org/data/definitions/367.html)
- [OWASP — Business Logic Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html)
