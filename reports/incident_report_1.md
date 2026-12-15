# Incident Report #1 — Failed Windows Logon Attempt (Event ID 4625)

| Triage Field | Observed Telemetry & Analysis |
| :--- | :--- |
| **WHO** | Target Username: `DHRUV` |
| **WHAT** | Failed Windows Logon Attempt (`Event ID 4625`) |
| **WHEN** | Dec 12, 2026 @ ~09:50 AM |
| **WHERE** | Endpoint `DHRUV` (`192.168.31.168`) — Local console |
| **HOW BAD** | Severity Level 5 |
| **VERDICT** | **Benign** — Closed (No containment required) |

## Investigation Summary

Two isolated failed logon events (`Event ID 4625`, Severity Level 5) occurred on endpoint `DHRUV` (`192.168.31.168`) within a 4–5 second window from the local console, followed immediately by a successful logon (`Event ID 4624`) for `DHRUV`. The activity was assessed as a mistyped password and closed as benign. Escalation would only be triggered by repeated failures (e.g., >5 attempts in 2–3 minutes) or external/unrecognized source IPs.

## Evidence

![Incident Report 1 Evidence](screenshots/Incident_Report_1_failed_login.png)
