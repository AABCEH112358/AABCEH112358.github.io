---
title: 'DFIR Investigator — multi-agent digital forensics'
summary: 'A team of specialist AI agents that investigates security incidents together, citing MITRE ATT&CK techniques with every finding and sealing every action into a tamper-evident audit chain.'
tags: ['Python', 'AI Agents', 'LLM', 'Security', 'DFIR']
year: 2026
featured: true
order: 2
repo: 'https://github.com/AABCEH112358/dfir-copilot'
status: 'Hackathon project'
---

DFIR Investigator is a multi-agent digital forensics and incident response system built on the Band platform for the Band of Agents Hackathon 2026 (Track 3 — Regulated & High-Stakes Workflows). Five specialist agents collaborate in a shared room to investigate a real incident, with a human investigator kept in the loop in plain language.

## How the agents work together

A human reports an incident to the **Liaison**, which conducts structured intake, issues a collection plan, and acknowledges what arrives. The **Classifier** then routes each evidence category to the right specialist. **HostForensics** examines endpoint artifacts while **NetworkForensics** examines traffic, DNS, and exfiltration patterns. A **Captain**, running on Gemini Pro for stronger synthesis, challenges any technique claimed without supporting evidence before issuing a final verdict, which the Liaison translates back into a plain-language report.

## The differentiator: chain of custody on every action

Every action — case opened, evidence received, finding posted, technique challenged, finding retracted, verdict issued — is written to a per-case JSONL hash chain where each entry's hash includes the previous entry's hash. Editing, inserting, or removing any earlier event breaks the chain at that point, and the verdict carries an `audit_chain_head` that cryptographically ties it to the exact set of events the Captain reasoned over.

In the demo case, the Captain challenged a registry-persistence claim (MITRE T1547.001) because it was inferred from a ransom note rather than direct execution evidence. The specialist agreed and retracted, and both the challenge and the retraction remain sealed in the chain alongside the five evidence-backed techniques in the final verdict.
