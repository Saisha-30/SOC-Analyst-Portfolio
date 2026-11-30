# Evidence Log

**Case:** Simulated phishing email  
**Evidence source:** Fictional training sample in `sample-email.txt`  
**Collection date:** Training exercise; no real mailbox collection occurred.

| Evidence ID | Artifact / field | Observation | Interpretation | Limitation |
|---|---|---|---|---|
| E001 | From | Lookalike Microsoft-themed sender domain | Possible brand impersonation | Fictional placeholder |
| E002 | Subject | Account suspension threat within 24 hours | Urgency / fear tactic | Simulated wording |
| E003 | Body | Requests account verification through a link | Possible credential-phishing lure | No interaction occurred |
| E004 | Reply-To / Return-Path | Domains differ from From domain | Mismatch warrants validation | Can occur in legitimate mail routing |
| E005 | SPF | Fail | Authentication concern | Simulated result |
| E006 | DKIM | Fail | Signature/authentication concern | Simulated result |
| E007 | DMARC | Fail | Alignment/policy concern | Simulated result |
| E008 | URL | HTTP, lookalike domain, /verify path | Suspicious URL characteristics | Not visited or reputation-checked |

## Handling notes
- No live URL was opened.
- No attachment was downloaded or executed.
- No real user, organization, mailbox, or credential data is present.
- Domains use the reserved `.invalid` namespace.
- The IP `203.0.113.25` is reserved for documentation.

## Analyst conclusion
The training sample contains multiple indicators consistent with phishing. Findings support escalation and safe validation, but do not prove malicious infrastructure, actual delivery, credential theft, or account compromise.
