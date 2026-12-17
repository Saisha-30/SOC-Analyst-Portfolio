# Network Traffic Analysis — Investigation Report

## 1. Case information
- Project: Project 03 — Network Traffic Analysis with Wireshark
- Analyst: Portfolio learner
- Environment: Windows; Wireshark
- Capture filename, source URL, duration, and Wireshark version: Not recorded
- Final packet count reported from Capture File Properties: **786**
- Privacy: Addresses and hostnames are omitted from this public report.

## 2. Objective
Review a packet capture to understand network communications, identify connection patterns, and determine whether observations require further investigation. This exercise does not determine that a host was compromised.

## 3. Scope and methodology
The learner reviewed Capture File Properties, Protocol Hierarchy, Endpoints, Conversations, DNS packet details, TCP SYN/RST/retransmission filters, TCP port 443 traffic, and TLS-related filters.

## 4. Findings

### 4.1 Protocol overview
Observed protocols: IPv4, IPv6, TCP, UDP, DNS, ARP, ICMP, TLS.

| Protocol | Reported packets |
|---|---:|
| TCP | 652 |
| DNS | 8 |
| UDP | 11 |
| ARP | 4 |
| ICMP | 90 |
| TLS | 362 |

The final total reported was 786. An earlier preliminary count was 536; this report uses the later Capture File Properties result, pending confirmation that both readings came from the same file.

**Important:** Protocol counts can overlap across encapsulated layers. TLS is carried over TCP, and DNS may be carried over UDP or TCP. Do not sum these values as independent packet groups. The corrected TCP count is 652 and the TLS count is 362. TLS is carried over TCP, so these are not independent packet groups. Confirm the hierarchy rows and Packets column before calculating percentages.

### 4.2 Endpoint and conversation review
- IPv4 endpoints: 26
- Highest-traffic endpoint: Endpoint A (anonymized)
- TCP conversations: 41

Endpoint A was reported as the highest-traffic endpoint. Exact packet/byte totals and addresses were not retained. High traffic volume alone is not evidence of malicious activity; asset role and expected usage are needed for context.

### 4.3 DNS review
- DNS packets: 8
- Both queries and responses observed
- Reported domain-name length: 24
- Reported label count: 3
- Exact response code(s): unresolved. Later notes reported “Other response code”; an earlier note recorded NOERROR.
- Domain names and packet numbers: not retained.

A three-label name and a length of 24 are descriptive metadata, not indicators of maliciousness by themselves. Recheck each DNS response and record its exact reply code before drawing conclusions.

### 4.4 TCP review
- Initial SYN packets: 2 (`tcp.flags.syn == 1 && tcp.flags.ack == 0`)
- TCP RST packets: 4 (`tcp.flags.reset == 1`)
- TCP retransmissions: 20 (`tcp.analysis.retransmission`)
- RST destination port: 443
- The four RST packets were reported as belonging to the same conversation.
- Retransmission destination port: 443
- Whether retransmissions were concentrated in one conversation: not determined.

TCP resets can occur for legitimate reasons, including rejected or abruptly closed connections. Retransmissions can result from packet loss, congestion, delayed acknowledgments, or other network conditions. These counts alone do not demonstrate scanning, denial of service, or compromise.

### 4.5 HTTP/TLS review
- The `tcp.port == 443` filter displayed packets whose Protocol column showed TLS.
- The separate `tls` filter returned no packets in the recorded test.
- Client Hello (`tls.handshake.type == 1`) and Server Hello (`tls.handshake.type == 2`) filters returned no packets.
- SNI hostname and TLS version were not identified.
- The `http` filter returned no packets.

This is an unresolved dissection/visibility discrepancy. The available notes do not establish why port 443 packets were labelled TLS while the TLS and handshake filters returned no results. Possible explanations include incomplete capture context or a packet dissection/filter issue. Do not claim a successful TLS handshake or a known hostname.

## 5. Indicators requiring follow-up

| Observation | Evidence | Why it matters | Confidence |
|---|---|---|---|
| TCP resets involving port 443 | 4 RST packets; same conversation reported | Understand why the connection reset | Medium for observation; low for cause |
| Retransmissions involving port 443 | 20 retransmissions | May reflect packet loss or connectivity issues | Medium for observation; low for cause |
| DNS response-code inconsistency | Both query/response traffic; NOERROR and “Other” notes | Exact outcomes need packet-level verification | Low |
| TLS filter discrepancy | Port 443 Protocol column showed TLS; TLS/handshake filters empty | Confirm dissection and handshake visibility | Medium for discrepancy |
| Highest-traffic endpoint | Endpoint A among 26 IPv4 endpoints | Compare with expected asset behavior | Medium for ranking; low for risk |

No observation here independently establishes malicious activity.

## 6. Conclusion
The capture contained IPv4 and IPv6 traffic and protocol labels for DNS, TCP, UDP, ARP, ICMP, and TLS. The endpoint review identified 26 IPv4 endpoints and 41 TCP conversations, with Endpoint A reported as the highest-traffic endpoint. DNS queries and responses were present. TCP analysis identified 2 initial SYN packets, 4 resets, and 20 retransmissions; the resets and retransmissions involved destination port 443.

The evidence does not prove malicious activity or compromise. DNS response codes and TLS handshake visibility remain unresolved. The final packet count is recorded as 786, replacing the earlier preliminary 536 count, subject to confirming both readings came from the same file.

## 7. Recommended SOC actions
1. Reopen the same PCAP and verify the packet total and Protocol Hierarchy Packets column. Record the exact filename to avoid comparing different captures.
2. Inspect all eight DNS packets and record each query/response pair, query type, and exact response code.
3. Use Statistics → Conversations → TCP to identify the conversation associated with the four RST packets and determine whether retransmissions occur in that same conversation.
4. Reinspect port 443 packet details and TLS dissection. Do not infer a hostname or TLS version when the handshake is absent.
5. In an operational environment, correlate the endpoint and time window with approved DNS, firewall, proxy, and endpoint telemetry. Validate whether the destination and service are expected.
6. Escalate only if corroborating evidence supports suspicious behavior.

## 8. Limitations
- PCAP source, filename, duration, Wireshark version, and exact packet numbers were not retained.
- The earlier 536 count conflicts with the later 786 count; 786 is used as the later Capture File Properties result, pending same-file confirmation.
- Protocol hierarchy counts may overlap across encapsulated layers.
- Exact DNS response codes were not consistently recorded.
- TLS handshake, SNI, and version details were not identified.
- Retransmission distribution across conversations was not established.
- A PCAP shows only traffic visible at the capture point and time. Encryption, missing packets, capture configuration, and incomplete context limit conclusions.

## 9. Evidence
No screenshots or packet-number references were retained. Add only sanitized screenshots after reviewing them for private addresses, hostnames, usernames, credentials, tokens, and other sensitive details. Do not upload the original PCAP unless its provenance, redistribution terms, and contents have been reviewed.
