# Phishing Email Investigation

**Status:** Guided simulation documented  
**Level:** Beginner  
**Environment:** Fictional training scenario; no live phishing email was handled.

## Objective
Practice a basic SOC workflow for triaging a suspected phishing email, reviewing sender and header indicators, assessing a URL without visiting it, mapping observed behavior to MITRE ATT&CK, and recommending containment actions.

## Scenario
A fictional message impersonates Microsoft and pressures a recipient to verify an account. All addresses and domains in the public sample are placeholders using the reserved `.invalid` namespace. The scenario and header results are simulated; they are not observations from a real mail system.

## Tools and references
- Text editor for reviewing the sample and documenting findings
- [MITRE ATT&CK](https://attack.mitre.org/)
- [VirusTotal](https://www.virustotal.com/) — reference only; no live URL was submitted in this exercise

## Investigation workflow
1. Review the sender, subject, message wording, and displayed URL.
2. Review the simulated From, Reply-To, Return-Path, Received, and authentication fields.
3. Interpret SPF, DKIM, and DMARC results in context.
4. Assess the URL's visible characteristics without opening it.
5. Record evidence, limitations, and confidence.
6. Recommend proportionate containment and follow-up actions.

## Findings
The training scenario contains indicators consistent with credential phishing and brand impersonation:
- Lookalike sender domain and a mismatched Reply-To / Return-Path
- Urgent account-suspension language
- A verification-themed URL using HTTP
- Simulated SPF, DKIM, and DMARC failures

These indicators support treating the message as suspicious and escalating it for validation. They do **not**, by themselves, prove that a real message was sent, that the URL is malicious, or that an account was compromised.

## MITRE ATT&CK mapping
- [T1566 — Phishing](https://attack.mitre.org/techniques/T1566/)
- [T1566.002 — Spearphishing Link](https://attack.mitre.org/techniques/T1566/002/)

The mapping describes the scenario's suspected delivery method; it is not proof of an actual adversary or incident.

## Recommended response
- Preserve the original message and headers through approved security procedures.
- Quarantine the message and search for similar messages in the environment.
- Validate domains and URLs using approved, safe threat-intelligence processes.
- Block indicators only after verification and according to organizational policy.
- Notify the security team and document scope and actions.
- If a user clicked the link or entered credentials, investigate sign-in activity and consider password reset and session revocation.

## Project files
- `sample-email.txt` — sanitized fictional email and simulated headers
- `evidence-log.md` — indicator-by-indicator observations and limitations
- `incident-report.md` — analyst-style summary and recommendations

## Safety and accuracy
Do not click suspicious links or open unexpected attachments. Do not upload private emails, real employee data, or confidential headers to public services. This repository contains a simulated exercise, not real-world threat intelligence or verified forensic evidence.

## Learning outcome
Practiced phishing triage, email-header concepts, URL assessment, evidence documentation, basic MITRE ATT&CK mapping, and incident-response recommendations.
