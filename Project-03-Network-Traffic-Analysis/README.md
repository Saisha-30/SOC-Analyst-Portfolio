# Project 03: Network Traffic Analysis with Wireshark

## Objective
Practice a beginner-level SOC investigation by examining an authorized or public packet capture (PCAP) with Wireshark. Identify communicating hosts, protocols, DNS lookups, TCP behavior, and traffic that may deserve further review.

> **Project status:** In progress. Findings will be added only after the packet capture has been examined. No malicious activity is assumed.

## Tools
- Wireshark
- A public sample PCAP or a capture generated in an authorized lab
- GitHub for documentation

## Investigation workflow
1. Record the PCAP source and basic capture details.
2. Review **Statistics → Capture File Properties** and **Statistics → Protocol Hierarchy**.
3. Identify the most active conversations and endpoints.
4. Review DNS requests and responses.
5. Review TCP connections and relevant retransmission/reset indicators.
6. Inspect HTTP traffic only if the capture contains readable HTTP.
7. Document observations, limitations, and recommended follow-up.

## Starter display filters
| Filter | Purpose |
|---|---|
| `dns` | Show DNS packets |
| `tcp` | Show TCP packets |
| `udp` | Show UDP packets |
| `icmp` | Show ICMP packets |
| `tls` | Show TLS packets |
| `http.request` | Show decoded HTTP requests, if present |
| `tcp.analysis.retransmission` | Show packets Wireshark flags as retransmissions |
| `ip.addr == 192.0.2.10` | Example: show traffic to or from a documentation-only IP |

Display filters change what is shown; they do not remove packets from the capture.

## Repository contents
- `Investigation-Report.md` — report template and final findings
- `Findings/traffic-analysis.md` — packet-level notes
- `Evidence/screenshots/` — sanitized screenshots
- `PCAP/README.md` — capture provenance and handling notes

## Evidence and privacy
- Use public sample data or traffic you are authorized to capture.
- Do not upload captures containing passwords, session tokens, personal data, private IP details, or confidential traffic.
- Sanitize screenshots before publishing.
- Record the source and checksum of any sample capture used.
- A suspicious indicator is a lead for investigation, not proof of compromise.

## Learning resources
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
- [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

## Current outcome
Not yet assessed. Complete the investigation report after analyzing a selected PCAP.
