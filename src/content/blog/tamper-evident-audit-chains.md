---
title: 'Tamper-evident audit chains for AI agents'
description: 'Why multi-agent systems in high-stakes workflows need chain of custody on every action — and how a simple hash-chained JSONL log delivers it.'
pubDate: 2026-12-10
tags: ['AI Agents', 'Security', 'DFIR', 'Architecture']
---

When a team of AI agents investigates a security incident, the hard question is not "did the model produce an answer?" It is "can you prove what the system saw, what each agent claimed, and why the final verdict followed?" For our submission to the Band of Agents Hackathon 2026, we built **DFIR Investigator** around that question.

## Five agents in a shared room

The system models a real digital-forensics-and-incident-response workflow. A human investigator reports an incident in plain language to a **Liaison**, which conducts structured intake, issues a collection plan, and acknowledges arriving evidence — pushing back gracefully on what cannot be collected. A **Classifier** routes each evidence category to a specialist: **HostForensics** for endpoint artifacts, **NetworkForensics** for traffic, DNS, and exfiltration patterns.

A **Captain** agent watches the room. It challenges any technique a specialist claims without evidence, and only then issues a verdict. The Liaison translates that verdict back into a plain-language report for the investigator.

## The problem with trust in agent pipelines

Multi-agent demos usually log to a debug console, which is fine for a prototype and useless for a regulated workflow. If an auditor asks what happened, a mutable log proves nothing: entries can be edited, inserted, or deleted between the time of the action and the review.

Track 3 of the hackathon was specifically about regulated and high-stakes workflows, so we made auditability the headline feature rather than an afterthought.

## A hash chain per case

Every case gets a single JSONL audit file. Each event stores a sequence number, a timestamp, the event type, its payload, and the hash of the previous entry. Its own hash is computed over the whole record. That gives three useful properties, verifiable with a short Python script:

- **No event has been edited** since it was written, because its hash would no longer match.
- **No event has been inserted or removed** between two entries, because the chain links would break.
- **The verdict is tied to the exact evidence set** the Captain reasoned over: the verdict's `audit_chain_head` field must match the hash of the `CAPTAIN_VERDICT` event at verdict time.

The audit covers the whole lifecycle: case opened, evidence received, evidence classified, finding posted, technique challenged, finding retracted, verdict issued, case sealed. Even a refusal to accept a claim becomes a permanent, verifiable part of the record.

## The demo's hero moment

In the demo case, the Captain challenged a HostForensics claim of registry-based persistence (MITRE T1547.001). The specialist had inferred persistence from a ransom note rather than direct execution evidence. HostForensics agreed and retracted the claim. The final verdict contained five MITRE techniques, every one backed by cited evidence — and the audit chain preserved both the challenge and the retraction immediately before the verdict.

Three audit events tell the whole story of why the system is trustworthy:

1. The Captain challenges an unsupported technique.
2. The specialist retracts it.
3. The Captain issues a verdict bound to a specific chain head.

## Lessons

- **Audit trails are a feature, not a log file.** Designing events first clarified what the agents were allowed to do.
- **Agents need permission to be wrong out loud.** The retraction is as important as the verdict, and sealing it proves the system does not rubber-stamp.
- **A simple primitive beats a complex one.** SHA-256 chained JSONL is easy to explain to an auditor, a regulator, or opposing counsel — and trivial to verify independently.

The code is on [GitHub](https://github.com/AABCEH112358/dfir-copilot).
