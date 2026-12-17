# Project 03: Network Traffic Analysis with Wireshark

## Status
Analysis documented; validation items remain. This beginner SOC lab reviews a PCAP in Wireshark. No malicious activity is concluded.

## Objective and tools
Review protocol distribution, endpoints, DNS, TCP behavior, and TLS-related traffic using Wireshark on Windows.

## Recorded findings
- Final packet count reported in Statistics → Capture File Properties: **786**.
- Earlier preliminary count: 536. Confirm both readings came from the same PCAP before treating the discrepancy as resolved.
- Protocols observed: IPv4, IPv6, TCP, UDP, DNS, ARP, ICMP, TLS.
- Reported counts: TCP 652; DNS 8; UDP 11; ARP 4; ICMP 90; TLS 362.
- Endpoints: 26 IPv4 endpoints; highest-traffic endpoint labelled Endpoint A (address withheld).
- TCP conversations: 41.
- DNS: 8 packets; both queries and responses observed; reported name length 24 and 3 labels. Exact response code(s) need rechecking; notes conflict between NOERROR and “Other response code.”
- TCP: 2 initial SYN packets, 4 RST packets, 20 retransmissions.
- All 4 RST packets were reported in the same conversation and destination port 443.
- Retransmissions used destination port 443; whether they were concentrated in one conversation was not determined.
- The `tcp.port == 443` result showed TLS in the Protocol column. However, the separate `tls`, Client Hello, and Server Hello filters returned no results. SNI and TLS version were not identified.

## Count interpretation and validation
Protocol Hierarchy counts can overlap across encapsulated layers. TLS is carried over TCP, and DNS may be carried over UDP or TCP. Do not add all reported counts as if they were independent packet groups. TCP is now reported as 652 while TLS is reported as 362 should be checked against the exact Protocol Hierarchy rows and Packets column. The earlier 536 count also needs comparison against the same file's final 786 count.

## Workflow
1. Record capture provenance and file properties.
2. Review Statistics → Protocol Hierarchy.
3. Review Statistics → Endpoints and Conversations.
4. Inspect DNS requests and responses.
5. Review TCP SYN, RST, and retransmission indicators.
6. Inspect TCP port 443 and TLS handshake visibility.
7. Document evidence, limitations, and proportionate follow-up.

## Useful display filters
| Filter | Purpose |
|---|---|
| `dns` | DNS packets |
| `tcp` | TCP packets |
| `udp` | UDP packets |
| `icmp` | ICMP packets |
| `tcp.port == 443` | TCP traffic using port 443 |
| `tls` | Packets dissected as TLS |
| `tls.handshake.type == 1` | TLS Client Hello |
| `tls.handshake.type == 2` | TLS Server Hello |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP SYN packets |
| `tcp.flags.reset == 1` | TCP reset packets |
| `tcp.analysis.retransmission` | Wireshark-identified retransmissions |

Display filters change what is shown; they do not remove packets from the capture.

## Conclusion
The capture contains IPv4/IPv6 and several network, transport, and application protocol labels. DNS queries and responses were present. TCP analysis identified resets and retransmissions involving destination port 443. Port 443 traffic was labelled TLS in the Protocol column, but TLS handshake messages, SNI, and negotiated version were not identified. These observations do not establish compromise or malicious activity.

## Privacy and evidence
Do not commit the original PCAP unless its source, redistribution terms, and contents have been reviewed. Do not publish private IP addresses, hostnames, credentials, cookies, tokens, or personal data. Use anonymized labels and sanitized screenshots. Record the PCAP source and SHA-256 checksum if available.

## Learning resources
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html/)
- [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

## Repository contents
- `Investigation-Report.md` — detailed investigation report
- `Findings/traffic-analysis.md` — concise evidence log
- `PCAP/README.md` — safe PCAP handling guidance
