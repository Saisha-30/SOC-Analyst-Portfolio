# Network Traffic Analysis — Investigation Report

## 1. Case information
- Analyst:
- Date:
- Capture filename:
- Capture source:
- Capture duration:
- Number of packets:

## 2. Objective
Review the selected packet capture to understand network communications and identify indicators that may require further investigation.

## 3. Scope and methodology
Document the PCAP source, Wireshark version, filters used, and analysis steps. State whether the capture is public sample data or an authorized lab capture.

## 4. Findings

### 4.1 Protocol overview
- Most common protocols:
- Notable protocol distribution:
- Observations:

### 4.2 Endpoint and conversation review
- Source address:
- Destination address:
- Ports:
- Packet/byte counts:
- Why this conversation was reviewed:

### 4.3 DNS review
- Queried domain:
- Query type:
- DNS response:
- Any unusual pattern:
- Evidence packet numbers:

### 4.4 TCP review
- Connection behavior:
- SYN/RST/retransmission observations:
- Relevant packet numbers:
- Interpretation and limitations:

### 4.5 HTTP/TLS review
- Protocol observed:
- Visible host/domain or metadata:
- What could and could not be inspected:
- Evidence packet numbers:

## 5. Indicators requiring follow-up
| Indicator | Evidence | Why it matters | Confidence |
|---|---|---|---|
| To be completed | Packet number / field | Explain context | Low / Medium / High |

Do not label an IP address or domain malicious based only on unfamiliarity.

## 6. Conclusion
Summarize what the capture shows. Clearly distinguish confirmed observations from hypotheses. If no suspicious behavior is identified, say so.

## 7. Recommended SOC actions
List proportionate next steps, such as checking asset ownership, validating domain reputation using approved sources, correlating with endpoint or DNS logs, and escalating only when supported by evidence.

## 8. Limitations
Note that packet captures show only the traffic visible at the capture point and time. Encryption, missing packets, capture filters, and incomplete context may limit conclusions.

## 9. Evidence
List sanitized screenshots and packet numbers. Do not publish credentials, tokens, personal information, or sensitive internal network details.
