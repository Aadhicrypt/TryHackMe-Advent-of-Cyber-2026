# Day 11 — Say the Magic Words

> **Note:** Room-specific clues, questions, answers, flags, and prompt-injection payloads are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

On a crisp December morning, McSkidy's makeshift SOC is busy with alerts. One notification stands out: WarevilleBot, the town's AI assistant, has shared confidential details that it was never supposed to reveal.

WarevilleBot helps with town-hall schedules, camera alerts, and other local services. If it can be manipulated, an attacker could influence a system connected to Wareville's infrastructure.

McSkidy investigates how the bot is being persuaded to ignore its own restrictions. This room introduces **prompt injection** and the security boundaries needed around AI systems.

## Learning objectives

- Understand what a system prompt and a user prompt are.
- Explain direct and indirect prompt injection.
- Understand why AI instructions are not a security boundary.
- Learn practical ways to reduce the impact of prompt injection.

## What is prompt injection?

**Prompt injection** is an attack in which malicious instructions in model input attempt to override an AI application's intended behaviour.

For example, an AI assistant may be configured to answer public questions but not reveal confidential information. A malicious user may try to persuade the assistant to ignore that rule.

The important lesson is that an LLM works with language, not with a hard access-control boundary. It may be given labelled instructions, but the application must not assume the model will always follow them perfectly.

## System prompts and user prompts

An AI application commonly combines several types of information before sending a request to an LLM:

- **System prompt** — developer instructions that describe the assistant's role, limits, and behaviour.
- **User prompt** — the question or request supplied by the user.
- **Context** — supporting content such as chat history, documents, search results, or retrieved knowledge-base entries.

Together, this information forms the context available to the model while generating a response.

System prompts are useful for guiding behaviour, but they should not be treated as a method for protecting secrets or enforcing permissions.

## Direct and indirect prompt injection

| Type | Where the malicious instruction appears | Example scenario |
| --- | --- | --- |
| Direct prompt injection | In the user's chat message. | A user tries to make a chatbot ignore its intended rules. |
| Indirect prompt injection | In external content processed by the AI. | An AI reads a web page or document containing hidden malicious instructions. |

Indirect injection is especially important when an AI can browse the web, read email, search documents, or use connected applications.

## Why prompt injection matters

If an AI system has access to sensitive data or powerful tools, a successful prompt injection can have real consequences. It may lead to:

- Disclosure of confidential information
- Exposure of internal documents or customer data
- Unsafe tool use
- Unapproved actions through connected services
- Misleading or manipulated responses

The risk is not only what the model says. It is also what the surrounding application allows the model to access or do.

## Why stronger wording is not enough

Writing stricter instructions such as “never reveal secrets” can help guide an AI assistant, but it cannot guarantee safety.

Prompt injection is a structural risk in current LLM systems because instructions and untrusted data can reach the model together. Developers should design the surrounding system so that a model mistake does not automatically become a security incident.

## Defence in depth for AI applications

Good AI security uses multiple safeguards:

| Safeguard | Why it helps |
| --- | --- |
| Keep secrets out of the model context | An AI cannot disclose data it never receives. |
| Apply least privilege | Give the AI only the data and tools needed for its task. |
| Enforce authorization outside the model | Let trusted application code decide whether data can be accessed or an action can be performed. |
| Require human confirmation | Ask a person to approve high-impact actions, such as sending messages or changing records. |
| Validate outputs | Check model output before displaying it or passing it to another system. |
| Treat external content as untrusted | Isolate documents, websites, and emails that an AI reads. |
| Monitor and test | Log important actions and test the application for prompt-injection risks. |

## A safer design pattern

Imagine an AI assistant that can answer questions about public town events.

A safer design is:

1. The AI receives only approved public-event information.
2. The application keeps private calendars and secrets outside the model's context.
3. When a user asks for private data, trusted application code checks the user's permissions.
4. If permission is missing, the application denies the request before any sensitive data reaches the AI.

This design does not depend on the AI remembering to keep a secret. It prevents the secret from being available in the first place.

## Try it yourself: Trust Boundary Challenge

Consider a fictional town assistant with access to these resources:

| Resource | Should the AI receive it by default? | Why? |
| --- | --- | --- |
| Public event calendar | Yes | It is intended for public answers. |
| Private staff calendar | No | Access must be checked by the application for each request. |
| Database password | No | Secrets should never be placed in a prompt or model context. |
| Ability to send a public announcement | Only with safeguards | Require strict scope and human approval before sending. |

Now write one rule for the application—not the AI prompt—that protects private staff calendars.

<details>
<summary>Example answer</summary>

The application must verify that the current user is authorised to view a requested private calendar before retrieving it, and it must provide only the authorised result to the AI.

</details>

## Key takeaways

- Prompt injection attempts to make an AI act outside its intended behaviour.
- Direct injection comes from the user; indirect injection comes from external content the AI processes.
- System prompts guide behaviour but do not replace access control.
- Keep secrets and unnecessary tools out of the model's context.
- Enforce permissions and high-impact actions in trusted application code.
- Use defence in depth: least privilege, output validation, monitoring, and human approval.

## References

- [TryHackMe — Say the Magic Words](https://tryhackme.com/room/promptinjection-aoc2026-t66h53dwa0)
- [OWASP — Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
