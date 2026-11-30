# Windows Failed Login Investigation

**Status:** In progress — initial log review documented; sanitized screenshots and final validation still pending  
**Level:** Beginner  
**Platform:** Windows  
**Primary tool:** Event Viewer

## 1. Objective

Review Windows Security events related to authentication, identify failed and successful logon activity, build a short timeline, and distinguish observed facts from assumptions.

This project documents a review of existing Security log entries on the author's Windows computer. It does not claim that a brute-force attack or compromise occurred.

## 2. Tools and data source

- Windows Event Viewer
- Windows Logs → Security
- Event ID **4625** — An account failed to log on
- Event ID **4624** — An account was successfully logged on

## 3. Investigation steps performed

1. Opened Event Viewer.
2. Navigated to **Windows Logs → Security**.
3. Used **Filter Current Log** with Event ID `4625`.
4. Opened an Event ID 4625 entry and reviewed its General and XML details.
5. Counted the filtered entries and reviewed the available result for repetition.
6. Filtered for Event ID `4624` and reviewed a successful logon entry near the failed event's timestamp.
7. Compared the logon types and recorded a cautious initial assessment.

## 4. Sanitized observations

The following values are included because they do not identify the account or device. Account names, domain names, source address, and logon identifiers have intentionally been omitted.

| Item | Observation |
|---|---|
| Failed event | Event ID 4625 |
| Failed event time | 2026-11-25 8:57:25 PM (local time as displayed in Event Viewer) |
| Failed event logon type | 2 — Interactive |
| Status | `0xC000006D` |
| SubStatus | `0xC0000380` |
| Failure reason shown | “An error occurred during Logon.” |
| Logon process | `User32` |
| Process name | `C:\Windows\System32\svchost.exe` |
| Authentication package | `Negotiate` |
| Number of Event ID 4625 entries found in the filtered view | 1 |
| Repeated failures observed in that filtered view | None |
| Nearby successful event | Event ID 4624 at 2026-11-25 8:57:20 PM |
| Successful event logon type | 5 — Service |

**Privacy note:** Account names, domain names, source IP address, computer/workstation identifiers, and Logon IDs are not reproduced in this repository.

## 5. Timeline

| Local time | Event ID | Logon type | Observation |
|---|---:|---:|---|
| 8:57:20 PM | 4624 | 5 — Service | A successful service logon was recorded |
| 8:57:25 PM | 4625 | 2 — Interactive | A failed interactive logon was recorded |

The events are five seconds apart, but their different logon types do **not** establish that they belong to the same user, session, or activity. The available information is insufficient to correlate them.

## 6. Initial analysis

- One Event ID 4625 entry was present in the filtered Security log view reviewed during this exercise.
- No additional Event ID 4625 entries or repeated failures were observed in that view.
- The failed event was an interactive logon (type 2).
- A nearby Event ID 4624 was a service logon (type 5).
- The five-second time proximity is a lead for further review, not proof of a relationship.
- The process and authentication-package fields are recorded as observed; they do not by themselves prove malicious activity.

**Assessment: Inconclusive.** The evidence reviewed does not support labeling this activity as brute force, account compromise, or a confirmed security incident. The cause of the failed logon has not been established.

## 7. Further investigation

If continuing this lab, an analyst should:

1. Review a wider time window around the events for relevant authentication and service activity.
2. Compare only appropriately sanitized correlation fields when assessing whether events are related.
3. Verify the status and substatus codes against authoritative Windows documentation before assigning a specific failure cause.
4. Check whether the activity was expected for the device and its services.
5. Continue monitoring for repeated failures or other corroborating indicators.

## 8. Evidence and privacy

See [evidence/README.md](./evidence/README.md) for screenshot guidance. No raw Windows event logs or unredacted screenshots are included.

Before publishing screenshots, hide account names, domain names, device names, IP addresses, Logon IDs, and any other identifying details. Do not upload EVTX files or raw logs from a personal computer.

## 9. Lessons learned

- Event ID 4625 records a failed logon; Event ID 4624 records a successful logon.
- Logon Type provides important context about how a logon occurred.
- Nearby timestamps alone do not prove that two events are related.
- A single failed logon is not enough to conclude that a brute-force attack occurred.
- Good SOC documentation separates observed facts, interpretation, and unknowns.

## Disclaimer

This is a beginner learning exercise using the author's own Windows Event Viewer. It is not a forensic conclusion or a claim of professional incident-response experience. Findings are limited to the events visible in the filtered log view during the exercise.
