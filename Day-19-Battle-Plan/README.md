# Day 19 — Battle Plan

> **Note:** Room-specific clues, answers, flags, targets, and assessment details are intentionally not published in this repository in accordance with TryHackMe policy.

## Story

McSkidy believes the GET Bandits attacked Wareville, but Echo presents a signed assessment brief. The difference between an authorised security test and a crime is not technical skill—it is written permission and a clearly defined scope.

This room teaches the professional method behind safe security testing.

## The assessment brief

Every authorised assessment needs clear rules.

| Brief element | Purpose |
| --- | --- |
| Goal | States what the owner wants tested. |
| Scope | Lists systems, accounts, actions, and data that are allowed or forbidden. |
| Stop condition | Defines when testing must stop. |
| Rules of engagement | Explains communication, safety, and escalation expectations. |

If permission or scope is missing or unclear, testing must not begin.

## What good rules of engagement include

Rules of engagement turn permission into a safe working agreement. A clear brief should state:

- the business goal and approved targets;
- systems, accounts, data, and techniques that are out of scope;
- the permitted testing window and any rate or safety limits;
- how to contact the owner and escalate unexpected impact;
- stop conditions, such as service instability or accidental access to sensitive data;
- how evidence will be handled, retained, and removed after the assessment.

The key “tool” for this room is not a command. It is a signed, specific scope. No command-line activity is appropriate until that scope expressly permits it.

## From observation to a useful finding

Professional testing aims to produce a practical decision for the owner, not to cause the largest possible impact. Use a proportionate proof that demonstrates the issue, then stop.

```text
Finding:     What was observed?
Evidence:    What directly supports it?
Impact:      What could realistically happen?
Recommendation: What reduces the risk?
Limitation:  What was not tested or proven?
```

This structure makes it clear which statements are facts, which are assessed risks, and where more testing would be needed.

## A safe testing method

1. Confirm permission and scope.
2. Define one precise assessment question.
3. Gather authorised information.
4. Build a path from evidence, not guesses.
5. Prove impact using the smallest reversible action allowed.
6. Restore the environment, stop, and report.

The smallest safe proof is better than unnecessary disruption. A good tester avoids damage, protects data, and stops when the agreed evidence has been obtained.

## Reporting a finding

A useful finding includes:

- **Finding** — what weakness or behaviour was demonstrated.
- **Evidence** — what was directly observed.
- **Impact** — what could happen if the issue were misused.
- **Recommendation** — an action that reduces the risk.
- **Limitation** — what the assessment did not test or prove.

## Try it yourself: Scope review

Before a fictional assessment begins, write down:

1. The systems that are in scope.
2. The actions that are forbidden.
3. A safe stop condition.
4. The person to contact if an unexpected impact occurs.

## Key takeaways

- Written permission is required for security testing.
- Scope and stop conditions protect both the owner and the tester.
- Evidence should determine the next step.
- A professional report states facts and limitations honestly.

## References

- [TryHackMe — Battle Plan](https://tryhackme.com/room/offensivefundamentals-aoc2026-b9j7b9y7dh)
- [NIST SP 800-115 — Security Testing](https://csrc.nist.gov/pubs/sp/800/115/final)
- [MITRE ATT&CK](https://attack.mitre.org/)
