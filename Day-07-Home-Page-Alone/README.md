# Day 07 — Home (Page) Alone

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

Home alone in an empty Wareville, McSkidy is not ready to panic.

On Day 6, she used an LLM to investigate the email that convinced the town to leave on holiday. Now she turns her attention to the suspicious web address hidden inside that email.

By taking apart a URL and learning how a website works behind the scenes, McSkidy gets closer to understanding who created the phishing campaign. Along the way, this room introduces the building blocks of the web.

## Learning objectives

- Learn the building blocks of a web page: HTML, CSS, and JavaScript.
- Understand how browsers and web servers communicate.
- Learn the basics of URLs, DNS, HTTP, and HTTPS.
- Understand common HTTP request methods.

## The building blocks of a web page

Most websites use three main technologies.

| Technology | Role | Simple comparison |
| --- | --- | --- |
| HTML | Defines the content and structure of a page. | The frame of a house. |
| CSS | Controls the appearance and layout. | The paint, colours, and decoration. |
| JavaScript | Adds behaviour and interactivity. | The switches and moving parts. |

### HTML

HTML stands for **HyperText Markup Language**. It tells a browser what content belongs on a page, such as headings, paragraphs, images, links, and forms.

For example:

```html
<h1>Welcome to Wareville</h1>
<p>This is a paragraph of text.</p>
```

### CSS

CSS stands for **Cascading Style Sheets**. It controls how HTML content looks.

For example:

```css
h1 {
  color: red;
}
```

This rule makes all `<h1>` headings red.

### JavaScript

JavaScript adds interactivity to a page. It can respond to a button click, validate a form, update content, or request more information from a server.

JavaScript can improve a website, but it should not be trusted as the only security control. Important checks, such as permission checks, must also happen on the server.

## Understanding a URL

A **URL** (Uniform Resource Locator) is the web address used to reach a page or resource.

For example:

```text
https://example.com/account
```

This URL has three main parts:

| Part | Example | Meaning |
| --- | --- | --- |
| Scheme | `https` | The protocol used to communicate. |
| Hostname | `example.com` | The website's domain name. |
| Path | `/account` | The specific resource or page requested. |

## From URL to web page

When you open a URL, several steps happen behind the scenes:

1. Your browser reads the URL and identifies the hostname.
2. DNS translates the hostname into an IP address.
3. Your browser connects to the server at that address.
4. For HTTPS, the browser and server establish an encrypted connection.
5. The browser sends an HTTP request for a resource, such as a web page.
6. The server sends an HTTP response containing a status code, headers, and usually page content.
7. The browser renders the HTML and may request related CSS, JavaScript, images, and fonts.

## HTTP and HTTPS

**HTTP** stands for **HyperText Transfer Protocol**. It defines how browsers request web resources and how servers respond.

**HTTPS** is HTTP protected by encryption using TLS. It helps protect data while it travels between your browser and the website.

HTTPS is important, but it does not guarantee that a website is trustworthy. A phishing website can also use HTTPS. Always check the domain and verify unexpected requests independently.

## Requests and responses

An HTTP conversation starts with a request from the browser and a response from the server.

For example, a browser might request a page, and the server could respond with:

- `200 OK` — the request succeeded.
- `404 Not Found` — the requested resource was not found.
- `403 Forbidden` — the server understood the request but will not allow access.
- `500 Internal Server Error` — the server encountered an unexpected problem.

## Common HTTP methods

HTTP methods describe the type of action a client is asking the server to perform.

| Method | Typical purpose | Example |
| --- | --- | --- |
| `GET` | Retrieve a resource. | View a profile page. |
| `POST` | Send data for the server to process. | Submit a login form. |
| `PUT` | Replace or update a resource. | Update account details through an API. |
| `DELETE` | Ask the server to remove a resource. | Delete a file or account through an API. |

The server must still authenticate and authorize every sensitive action. Using a particular HTTP method does not give someone permission to perform it.

## Try it yourself: Web Request Journey

Use a website you own, a local practice page, or an authorised training environment.

1. Open the page in a browser.
2. Press `F12` to open browser developer tools.
3. Select the **Network** tab.
4. Refresh the page.
5. Choose the first document request and identify:
   - The request method
   - The response status code
   - The requested URL
   - The response content type
6. Look for the additional CSS, JavaScript, and image requests loaded by the page.

> Only inspect websites and systems that you own or are authorised to test. Do not attempt to bypass access controls or modify requests on systems without permission.

<details>
<summary>What this activity teaches</summary>

This activity shows that one visible web page is often made from many separate requests. It connects the ideas of URL, HTTP request, HTTP response, HTML, CSS, and JavaScript.

</details>

## Key takeaways

- HTML provides structure, CSS controls presentation, and JavaScript adds interactivity.
- A URL identifies the protocol, hostname, and resource being requested.
- DNS helps browsers find the server associated with a domain name.
- HTTP uses requests and responses; HTTPS encrypts that communication.
- HTTP methods describe actions, but servers must enforce authorization.
- HTTPS alone does not prove that a website is legitimate.

## References

- [TryHackMe — Home (Page) Alone](https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an)
- [MDN Web Docs — How the web works](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Web_standards/How_the_web_works)
- [MDN Web Docs — HTTP overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
