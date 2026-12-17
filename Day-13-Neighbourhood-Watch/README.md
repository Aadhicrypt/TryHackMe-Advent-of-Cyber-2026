# Day 13 — Neighbourhood Watch

> **Note:** Room-specific clues, questions, answers, flags, and investigation results are intentionally not published in this repository in accordance with TryHackMe policy. A complete walkthrough will be added only when TryHackMe's rules permit it.

## Story

The lights flicker, then Wareville goes dark.

McSkidy's Security Operations Centre (SOC) remains online using backup power. The bank, hospital, and school have stopped reporting, while one alert remains visible from the Grid Training Centre.

She cannot visit every device in town, but she does not need to. Devices, applications, and security tools create records of their activity. A SOC brings these records together so an analyst can monitor a whole environment from one place.

This room introduces the core work of a SOC analyst: understanding logs, evaluating alerts with context, and writing an evidence-based hand-off.

## Learning objectives

- Explain what a Security Operations Centre (SOC) does.
- Understand how a SIEM collects and analyses logs.
- Recognise host and network log sources.
- Distinguish between an event, a log, an alert, and an incident.
- Identify source and destination in a network record.
- Use context to decide whether to close or escalate an alert.
- Write a clear hand-off for the next analyst.

## What is a SOC?

A **Security Operations Centre (SOC)** is a team, process, and set of tools used to monitor an organisation's systems for security issues.

SOC analysts typically:

- Collect and review security data.
- Investigate suspicious activity.
- Triage and prioritise alerts.
- Escalate confirmed or high-risk issues.
- Document findings for other analysts and incident responders.

The goal is not to treat every alert as an attack. The goal is to make careful decisions using available evidence.

## Events, logs, alerts, and incidents

These terms are related but mean different things.

| Term | Meaning |
| --- | --- |
| Event | A single action that happened, such as a login, file access, or network connection. |
| Log | A stored record of one or more events. |
| Alert | A signal created when a detection rule identifies activity worth reviewing. |
| Incident | A confirmed security issue that needs response or handling. |

An alert is a question for an analyst to investigate. It is not proof that an incident has occurred.

## What is a SIEM?

A **Security Information and Event Management (SIEM)** system collects logs from many sources, stores them in a central place, and applies detection rules to identify suspicious patterns.

A simplified SIEM workflow looks like this:

```text
Devices and security tools → Log collection → SIEM → Detection rules → Alerts → Analyst review
```

Centralised logging helps analysts compare activity across many systems without manually checking every device.

## Host and network log sources

Good investigations use information from more than one source.

| Log source | What it records | Examples |
| --- | --- | --- |
| Host logs | Activity on a device itself. | Sign-ins, processes, file access, system events. |
| Network logs | Activity travelling between devices or services. | Firewall decisions, DNS lookups, proxy requests, network connections. |

Host logs help answer “what happened on this machine?” Network logs help answer “where did this device communicate?” Together, they give a more complete picture.

## Reading a network record

A simple network record might contain:

```text
Time:         09:15
Source:       WORKSTATION-07
Destination:  updates.example.local
Action:       Allowed
```

This means that, at 09:15, `WORKSTATION-07` initiated a connection to `updates.example.local`, and the device enforcing the rule allowed it.

| Field | Question it helps answer |
| --- | --- |
| Time | When did the activity happen? |
| Source | Which device or account started the activity? |
| Destination | Where was the activity going? |
| Action | Was the activity allowed, blocked, or otherwise handled? |

## Alert triage: context matters

An alarming alert title does not always mean an attack is happening.

For example, an alert about a generator controller being accessed may be expected if a scheduled maintenance check occurs at the same time from the expected system.

Before deciding what to do, an analyst should consider:

- Is the activity expected for this device or account?
- Does the time match a maintenance window or known business process?
- Is the destination approved for the source system?
- Is there related activity before or after the alert?
- Does the activity differ from the system's usual behaviour?

Context can support closing an alert as expected activity or escalating it as a lead that needs deeper investigation.

## Closing vs. escalating an alert

| Decision | When it is appropriate | Documentation needed |
| --- | --- | --- |
| Close as expected activity | Evidence matches a known, authorised action. | Record the alert, relevant context, and reason for closure. |
| Escalate for investigation | Evidence is unusual, unapproved, or cannot yet be explained. | Record the evidence, affected asset, timeline, and next action. |
| Confirm an incident | Evidence establishes a security problem requiring response. | Follow the organisation's incident-response process. |

Escalation does not mean guessing who caused the activity or claiming an attack is proven. It means the available evidence is strong enough to warrant further investigation.

## Writing a useful hand-off

SOC work is collaborative. Analysts change shifts, and cases may move to another team.

A good hand-off separates observations from conclusions:

```text
Affected asset: [system name]
Observed activity: [facts from logs]
Relevant context: [approved destinations, maintenance schedule, or timeline]
Assessment: [expected activity / suspicious lead / confirmed incident]
Next action: [what the next analyst should investigate]
```

Avoid naming an attacker or claiming a cause that the evidence does not support. Accurate uncertainty is more useful than an unsupported conclusion.

## Try it yourself: Alert Triage Practice

Read the two fictional alerts and decide whether to close or escalate them.

| Alert | Supporting context | Decision |
| --- | --- | --- |
| A backup server accesses the approved backup service during its scheduled nightly job. | The time, source, and destination match the change schedule. | ? |
| A server makes repeated connections to an unapproved destination, then stops sending its regular health check. | No maintenance window or approved rule explains the activity. | ? |

<details>
<summary>Show the analysis</summary>

- **Alert A:** Close as expected activity. Document the matching schedule and approved destination.
- **Alert B:** Escalate for investigation. The repeated unapproved connection and missing health check form a timeline that needs further analysis.

</details>

## Key takeaways

- A SOC monitors and investigates security activity across an environment.
- A SIEM centralises logs and uses detection rules to create alerts.
- Events, logs, alerts, and incidents are different stages of investigation.
- Host and network logs provide complementary evidence.
- An alert alone is not proof of an incident; context is essential.
- A strong hand-off records facts, uncertainty, and the next action.

## References

- [TryHackMe — Neighbourhood Watch](https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1)
- [NIST Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [MITRE ATT&CK — Detection Strategy](https://attack.mitre.org/resources/)
