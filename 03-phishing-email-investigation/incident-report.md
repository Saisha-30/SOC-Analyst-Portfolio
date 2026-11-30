# Phishing Email Investigation Report

## 1. Executive summary
A fictional email impersonating Microsoft was reviewed as a beginner SOC triage exercise. The message uses urgent account-suspension language and directs the recipient to a lookalike verification domain. Simulated header data also shows SPF, DKIM, and DMARC failures.

**Assessment:** Suspicious; consistent with a credential-phishing attempt.  
**Confidence:** Moderate for classifying the *training sample* as suspicious. No live email, domain reputation, or infrastructure was independently verified.  
**Impact observed:** None established. The scenario states that the employee reported the message and did not click the link.

## 2. Scope and methodology
This was a tabletop-style simulation using a fictional email and invented header values. The analyst reviewed the visible sender, subject, body, URL structure, and simulated header fields. The URL was not opened, and no attachment was downloaded or executed.

## 3. Observations and evidence

| ID | Observation | Assessment |
|---|---|---|
| E001 | Sender domain is a lookalike of the Microsoft brand | Possible brand impersonation / typosquatting |
| E002 | Subject threatens account suspension within 24 hours | Urgency and fear-based social engineering |
| E003 | Message asks recipient to verify an account through a link | Consistent with credential-phishing lures |
| E004 | Reply-To and Return-Path use a different placeholder domain | Mismatch requiring validation; not proof by itself |
| E005 | Simulated SPF result is fail | Authentication concern; may have benign causes |
| E006 | Simulated DKIM result is fail | Signature/authentication concern; may have benign causes |
| E007 | Simulated DMARC result is fail | Domain alignment/policy concern; interpret with full headers |
| E008 | URL uses HTTP and a lookalike domain | Suspicious characteristics; maliciousness not verified |

### Sanitized indicators
- Display name: Microsoft Account Security (claimed identity in the simulation)
- Sender: `security-alert@micros0ft-example.invalid`
- Reply-To: `support@unknown-example.invalid`
- Return-Path: `bounce@unknown-example.invalid`
- URL (defanged): `hxxp://micros0ft-example[.]invalid/verify`
- Simulated sending IP: `203.0.113.25` (documentation-only address)

All domains use the reserved `.invalid` namespace in this published training artifact. The IP address is from the documentation range. These are not live indicators of compromise.

## 4. Header analysis
- **From:** The visible sender claims a Microsoft-related identity, but the domain is a lookalike.
- **Reply-To:** Differs from the displayed sender domain and warrants investigation.
- **Return-Path:** Also differs; this can be legitimate in some mail-routing setups, so it is not conclusive alone.
- **Received:** A simulated Received line identifies a documentation-only IP. A real investigation would review the complete Received chain from trusted mail infrastructure.
- **SPF:** The sample says fail. SPF evaluates whether the sending host is authorized by the envelope sender domain.
- **DKIM:** The sample says fail. DKIM verifies a domain's cryptographic email signature and signed content.
- **DMARC:** The sample says fail. DMARC evaluates alignment with the visible From domain and the domain's policy.

Authentication failures increase concern but do not independently prove phishing. Forwarding, configuration errors, and message handling can affect results. A real analyst should inspect the complete raw headers and trusted mail-gateway results.

## 5. URL assessment
The displayed training URL uses HTTP and a lookalike domain. The `/verify` path is consistent with a common account-verification lure, but path wording alone is not evidence of maliciousness. The URL was not visited and was not submitted to VirusTotal. No reputation verdict is claimed.

HTTPS would not make a site trustworthy by itself; phishing sites can use HTTPS too.

## 6. MITRE ATT&CK mapping
- **T1566 — Phishing:** Broad technique category relevant to deceptive email delivery.
- **T1566.002 — Spearphishing Link:** Relevant to a scenario where a link is delivered through a phishing message.

This is a tentative mapping based on the simulated scenario, not confirmation of an actual threat actor or campaign.

## 7. Incident response recommendations
1. Preserve the original message and full headers using the organization's approved reporting process.
2. Quarantine the reported message and search mailboxes for matching messages.
3. Validate sender domains, URLs, and authentication results using trusted internal tools and approved threat-intelligence sources.
4. Block confirmed malicious indicators in accordance with change-control and response procedures.
5. Notify the security team and communicate with affected users.
6. Determine whether anyone clicked the link or submitted credentials.
7. If credentials may have been exposed, investigate identity-provider sign-in logs, reset affected credentials as appropriate, revoke active sessions, and review MFA activity.
8. Record scope, actions, timestamps, and closure rationale.

## 8. Conclusion
The fictional email contains multiple warning signs and should be handled as a suspected phishing message pending validation. The scenario does not establish that a real phishing campaign occurred, that the URL is malicious, or that any account was compromised.

## 9. Limitations
- Entire email and header are simulated.
- No live domain, URL, sender, or IP reputation checks were performed.
- No actual mailbox search or endpoint/identity investigation was performed.
- No screenshots or real-world evidence are included.

## 10. Skills practiced
Phishing triage, sender and header review, SPF/DKIM/DMARC concepts, safe URL assessment, evidence logging, MITRE ATT&CK mapping, and incident-response recommendations.
