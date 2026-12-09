# Day 08 — Behind Every Door

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

> **Authorisation required:** Directory discovery must only be performed against systems you own or are explicitly authorised to test, such as a TryHackMe lab. Do not scan public websites or attempt to access discovered resources without permission.

## Story

McSkidy has been watching the GET Bandits' pattern for a few days. Every target so far has had one thing in common: a website.

Echo and Techo do not kick down doors. They click around websites until they find a door that someone forgot to lock. Their next target appears to be the Wareville Gazette, the town's local newspaper site.

Before the bandits get there first, McSkidy wants to inspect the Gazette's web presence and see what may be hiding behind the homepage. This room introduces the technique used to find pages and folders that are not linked from a website's visible navigation.

## Learning objectives

- Explain what an unlinked web page or directory is.
- Understand directory brute-forcing and wordlists.
- Use Gobuster for directory discovery in an authorised environment.
- Interpret common HTTP response status codes.
- Recognise why exposed configuration files are a security risk.

## Hidden does not mean protected

Imagine a school with hundreds of rooms. Most doors have signs such as “Library,” “Cafeteria,” or “Gym.” Somewhere in the building, there may be a staff supply closet with no sign at all.

The closet still exists. It is simply not advertised to visitors.

Websites can have similar unlinked resources, such as:

- Administration pages
- Backup directories
- Old development files
- Test pages
- Configuration files

If a resource has no link on the homepage, that does not automatically make it private. Proper protection requires authentication and authorisation—not just hiding a URL from the navigation menu.

## What is directory brute-forcing?

**Directory brute-forcing**, also called directory discovery, is a technique for checking whether common file and directory names exist on a web server.

Instead of guessing random characters, a tool uses a **wordlist**: a list of realistic names such as `admin`, `backup`, `login`, or `test`.

This approach is similar to trying likely room names in a large building instead of trying every possible combination of letters.

### Dictionary attack vs. pure brute force

| Method | How it works | Efficiency |
| --- | --- | --- |
| Dictionary-based discovery | Tries likely names from a wordlist. | Faster and more practical. |
| Pure brute force | Tries every possible character combination. | Extremely slow and usually impractical. |

Gobuster is a common tool for dictionary-based directory discovery.

## Using Gobuster safely

Gobuster can identify paths on a web server. Use it only in an authorised lab or assessment.

```bash
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt
```

In this command:

| Option | Meaning |
| --- | --- |
| `dir` | Uses directory-discovery mode. |
| `-u` | Specifies the authorised target URL. |
| `-w` | Specifies the wordlist to try. |

Sometimes a file extension is relevant. In an authorised lab, you can ask Gobuster to check names with a specific extension:

```bash
gobuster dir -u http://TARGET -w /usr/share/wordlists/dirb/common.txt -x env
```

The `-x env` option tells Gobuster to try the wordlist entries with an `.env` extension as well.

> Finding a configuration file can indicate a serious exposure. Do not use discovered credentials or secrets. In a real authorised assessment, document the finding and report it through the agreed process.

## Understanding HTTP status codes

When a web server receives a request, it responds with a status code. These codes help explain what happened.

| Status code | Meaning | What it can indicate during authorised testing |
| --- | --- | --- |
| `200 OK` | The server successfully returned content. | A page or resource exists and was returned. |
| `301 Moved Permanently` | The resource has a permanent redirect. | A directory may redirect to a version with a trailing slash. |
| `302 Found` | The resource has a temporary redirect. | The server may be redirecting to another location, such as a login page. |
| `403 Forbidden` | The server understood the request but refuses access. | A resource may exist, but you are not authorised to view it. |
| `404 Not Found` | The server could not find the requested resource. | The guessed path likely does not exist. |

A `403 Forbidden` response is not permission to try to bypass access controls. It is a sign to stop and follow the scope and rules of the authorised assessment.

## Why exposed configuration files matter

Configuration files may contain settings that help an application run. If they are accidentally published, they can expose sensitive information such as:

- Database connection details
- API keys
- Service names
- Environment settings
- Internal hostnames

Developers should keep secrets outside public web directories, use environment-specific secret management, and ensure sensitive files are never deployed to a public server.

## Try it yourself: Authorised Directory Discovery

Use a TryHackMe lab, your own local test site, or another environment where you have explicit permission.

1. Identify the authorised target URL.
2. Run Gobuster with a small approved wordlist.
3. Record only the status codes and paths returned by the lab.
4. Compare a `200`, `301`, and `403` response if the lab provides them.
5. Explain what each response tells you without attempting to access anything outside the exercise scope.

<details>
<summary>What this activity teaches</summary>

This activity demonstrates how wordlists identify unlinked resources and why status codes matter. It also reinforces that directory discovery is for authorised security testing, not for exploring systems without permission.

</details>

## Key takeaways

- An unlinked web page is not necessarily protected.
- Directory discovery uses wordlists to look for common paths.
- Gobuster is useful in authorised labs and assessments.
- HTTP status codes help explain how a server handled a request.
- Exposed configuration files should be treated as security findings and reported responsibly.
- Never bypass access controls or use discovered secrets without explicit authorisation.

## References

- [TryHackMe — Behind Every Door](https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp)
- [Gobuster](https://github.com/OJ/gobuster)
- [OWASP — Testing for File and Content Discovery](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/04-Testing_for_File_and_Content_Discovery)
