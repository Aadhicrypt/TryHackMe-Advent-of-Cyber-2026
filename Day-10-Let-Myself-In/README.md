# Day 10 — Let Myself In

> **Note:** Room-specific clues, questions, answers, flags, and exploitation payloads are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

> **Authorisation required:** Test for SQL injection only in a training lab, on an application you own, or where you have explicit written permission.

## Story

It began with a too-good-to-be-true holiday giveaway that emptied Wareville. McSkidy remained at the SOC hall, following the trail left by the GET Bandits.

An alert now points to the Bank of Wareville Admin Portal. The Bandits appear to have bypassed its login without a valid password and left files behind in the dashboard.

This room introduces the weakness behind that kind of bypass: **SQL injection**. It also shows the secure coding practice that prevents it.

## Learning objectives

- Understand what an authentication bypass is.
- Learn what SQL injection is and why it is dangerous.
- Recognise unsafe SQL query construction.
- Understand how parameterised queries prevent SQL injection.
- Learn safe testing and reporting principles.

## What is an authentication bypass?

An **authentication bypass** happens when an application lets someone access protected functionality without successfully proving who they are.

Login pages are common targets because they protect valuable resources, such as administration panels, customer data, and payment systems.

An application should only grant access after correctly validating a user's identity. A flaw in that process can expose every resource behind the login page.

## What is SQL injection?

Many applications store data in a database. They use **SQL** (Structured Query Language) to retrieve and manage that data.

**SQL injection** happens when an application incorrectly combines untrusted input with a SQL command. The database may then interpret part of the input as SQL syntax instead of treating it as ordinary data.

Depending on the application and database permissions, SQL injection can lead to:

- Unauthorised access to accounts
- Exposure of private data
- Modification or deletion of records
- Authentication bypasses
- Wider compromise when database permissions are excessive

## The root cause: building queries with string concatenation

The risk appears when an application builds a SQL command by joining user input directly into the query text.

For example, this pattern is unsafe:

```python
query = "SELECT * FROM users WHERE username = '" + username + "'"
cursor.execute(query)
```

The application cannot reliably distinguish between intended SQL code and data supplied by the user.

Input validation is useful for improving data quality, but it is not the main defence against SQL injection. The primary defence is to keep query structure separate from user-provided values.

## The secure solution: parameterised queries

**Parameterised queries**, also called **prepared statements**, send the SQL command and user-provided values separately. The database treats the values as data, not executable SQL.

For example:

```python
query = "SELECT * FROM users WHERE username = %s"
cursor.execute(query, (username,))
```

The exact placeholder syntax varies by language and database library, but the principle is the same: never construct SQL commands by concatenating untrusted input.

For a login system, applications should also store passwords using a strong password-hashing function and verify the supplied password with the library's safe password-verification function. Do not store passwords as readable text or use them to assemble SQL queries.

## Secure coding checklist

- Use parameterised queries or prepared statements for every database query.
- Avoid dynamic query construction with string concatenation.
- Validate input for expected format and length as an additional safeguard.
- Use database accounts with the minimum permissions needed by the application.
- Store passwords with modern password hashing, not plain text.
- Handle database errors safely; do not reveal query details to end users.
- Keep database libraries and application dependencies updated.
- Log security-relevant events and investigate unusual failures or access patterns.

## Try it yourself: Safe Query Review

This activity does not require a target system or an injection payload.

Review the two examples below and decide which one is safe.

```python
# Example A
query = "SELECT * FROM products WHERE name = '" + search_term + "'"
cursor.execute(query)
```

```python
# Example B
query = "SELECT * FROM products WHERE name = %s"
cursor.execute(query, (search_term,))
```

<details>
<summary>Show the answer</summary>

**Example B** is the safer pattern because it uses a parameterised query. The database receives the SQL structure separately from `search_term`, so the input is handled as data.

**Example A** is unsafe because it constructs SQL by joining untrusted input directly into the query string.

</details>

## Key takeaways

- SQL injection occurs when untrusted input changes the meaning of a SQL query.
- It can lead to serious data exposure and authentication bypasses.
- String concatenation is unsafe for building database queries.
- Parameterised queries are the primary defence because they separate code from data.
- Passwords must be hashed and verified securely.
- Only test applications where you have explicit authorisation.

## References

- [TryHackMe — Let Myself In](https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp)
- [Day 10 walkthrough video](https://www.youtube.com/watch?v=3MGOYwiQnTs)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Top 10 — Injection](https://owasp.org/Top10/A05_2025-Injection/)
