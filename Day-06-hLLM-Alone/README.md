# Day 06 — hLLM Alone

> **Note:** Room-specific clues, questions, answers, and flags are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

McSkidy is convinced that a human did not write the phishing campaign that emptied Wareville. The personalisation was too precise and the volume too high for one person to produce so quickly.

She wants to understand the machine behind the messages. This leads to an introduction to **large language models**, or LLMs: the technology that can generate natural-sounding text at scale.

## Learning objectives

- Explain, at a high level, how a large language model generates text.
- Define next-token prediction.
- Understand how LLMs can support security research and email analysis.
- Recognise the limits and risks of AI-generated output.

## What is a large language model?

A **large language model (LLM)** is an AI system that generates and works with text. It is trained on very large collections of text so that it can recognise patterns in language.

You can think of it as an advanced version of predictive text on a phone. If you type:

```text
I hope you have a...
```

your phone may suggest words such as `great` or `wonderful`.

An LLM works with the same broad idea, but on a much larger scale. It can use the surrounding context to continue a sentence, answer a question, summarise a document, or draft an email.

## Next-token prediction

LLMs generate text one small piece at a time. That small piece is called a **token**.

A token is often a word or part of a word. For example, a short word may be one token, while a longer word may be split into several tokens.

When generating a response, an LLM:

1. Reads the prompt and the text generated so far.
2. Predicts which token is a suitable next continuation.
3. Adds that token to the response.
4. Repeats the process until the response is complete.

The result can sound natural because the model has learned many language patterns. However, predicting likely text is not the same as checking whether a statement is true.

## Transformers, simply explained

Most modern LLMs use a type of neural-network architecture called a **transformer**.

For a beginner, the important idea is that transformers can consider how words relate to other words in the input. This helps an LLM keep track of context, such as the topic being discussed or details mentioned earlier in a prompt.

That ability is one reason LLMs can produce coherent paragraphs, summaries, and structured answers.

## Hallucinations: fluent does not always mean correct

An LLM can produce an answer that sounds confident and believable but is inaccurate, incomplete, or entirely invented. This is often called a **hallucination**.

For example, an AI tool might generate:

- A policy that does not exist
- An incorrect command or technical explanation
- A made-up source, statistic, or link
- An inaccurate summary of a security incident

This is why AI output should be treated as a helpful starting point—not final proof. Important claims, security advice, and technical instructions should be checked against reliable sources or tested safely.

## LLMs in cybersecurity

LLMs can support security teams with repetitive or research-heavy tasks, including:

- Summarising long security reports
- Explaining logs or alerts in simpler language
- Drafting incident-response notes
- Identifying possible phishing indicators in a message
- Organising research questions
- Suggesting areas for further investigation

They can help analysts work faster, but they should not replace human judgement. A security decision should be verified with trusted evidence, established processes, and, where appropriate, an experienced analyst.

## Using an LLM for email analysis

An LLM can help review an email for common phishing indicators, such as:

- A sender address that does not match the claimed organisation
- A suspicious or unexpected link
- Urgent language or pressure to act quickly
- Requests for passwords, payment, or sensitive information
- Unexpected attachments

However, an LLM's conclusion is not proof that a message is safe or malicious. Always verify unexpected requests through an independent, trusted channel.

> **Privacy reminder:** Do not paste real passwords, confidential emails, personal data, internal security logs, or private documents into an AI tool unless your organisation has explicitly approved it.

## Using an LLM for security research

LLMs are useful when used as a research assistant. A good approach is to ask focused questions in stages:

1. Start with the topic: “What is this system or service?”
2. Identify what matters: “Which assets or services are most important to protect?”
3. Explore risks safely: “What common security risks should defenders consider?”
4. Verify the answer using official documentation and trusted sources.

Breaking research into smaller questions makes it easier to understand the subject and spot weak or unsupported answers.

## Try it yourself: Next-Token Prediction Challenge

This activity demonstrates prediction without using sensitive information.

Complete each sentence with the word you think is most likely to appear next:

1. “A strong password should be unique and...”
2. “Before clicking an unexpected link, pause and...”
3. “When investigating a security alert, first gather...”

There can be more than one sensible answer. That is the point: an LLM chooses from possible continuations based on patterns and context, rather than knowing one guaranteed correct answer.

<details>
<summary>Example answers</summary>

- “A strong password should be unique and **long**.”
- “Before clicking an unexpected link, pause and **verify**.”
- “When investigating a security alert, first gather **evidence**.”

</details>

## Key takeaways

- LLMs generate text by predicting one token at a time.
- Transformers help LLMs use relationships between words in the surrounding context.
- Natural-sounding output can still be incorrect, so important information must be verified.
- LLMs can support cybersecurity work, but they do not replace human judgement.
- Never share confidential or sensitive information with an unapproved AI tool.

## References

- [TryHackMe — hLLM Alone](https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
