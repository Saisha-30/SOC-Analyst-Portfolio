# Project 03 — Traffic Analysis Evidence Log

This file summarizes the observations recorded during the Wireshark exercise. It intentionally omits IP addresses, hostnames, and packet numbers that were not retained.

## Capture and protocol observations
- Final packet count from Capture File Properties: 786.
- Earlier preliminary count: 536; confirm both counts came from the same PCAP.
- Protocols observed: IPv4, IPv6, TCP, UDP, DNS, ARP, ICMP, TLS.
- Reported counts: TCP 652; DNS 8; UDP 11; ARP 4; ICMP 90; TLS 362.
- Protocol counts overlap across protocol layers; do not sum them as independent packet groups. TLS is carried over TCP.

## Endpoints and conversations
- IPv4 endpoints: 26.
- Highest-traffic endpoint: Endpoint A (anonymized).
- TCP conversations: 41.

## DNS
- DNS packets: 8.
- Both queries and responses observed.
- Reported name length: 24.
- Reported label count: 3.
- Exact response code(s) need rechecking: later notes said “Other response code,” while an earlier note recorded NOERROR.

## TCP
- Initial SYN packets: 2.
- TCP RST packets: 4.
- TCP retransmissions: 20.
- RST destination port: 443; all four reported as belonging to the same conversation.
- Retransmission destination port: 443.
- Whether retransmissions are concentrated in one conversation: not determined.

## TLS / HTTP
- Packets shown by `tcp.port == 443` had TLS in the Protocol column.
- The separate `tls`, Client Hello, and Server Hello filters returned no results.
- SNI and TLS version were not identified.
- The `http` filter returned no results.

## Interpretation
The observations do not prove malicious activity. Resets and retransmissions can have benign network causes. The DNS response codes, packet-count discrepancy, and TLS dissection discrepancy should be validated before stronger conclusions are made.

## Follow-up checklist
- [ ] Confirm the PCAP filename and that the 786 count belongs to the same file initially recorded as 536.
- [ ] Recheck the Protocol Hierarchy Packets column and the TCP/TLS rows.
- [ ] Record the exact DNS response code for each response.
- [ ] Check whether retransmissions belong to the same TCP conversation as the resets.
- [ ] Reinspect port 443 packet details and TLS dissection.
- [ ] Add sanitized screenshots only after reviewing for sensitive information.
