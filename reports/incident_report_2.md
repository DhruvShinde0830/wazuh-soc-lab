# Incident Report #2 — Process Creation Telemetry (`whoami`)

| Triage Field | Observed Telemetry & Analysis |
| :--- | :--- |
| **WHO** | Target Username: `DHRUV` |
| **WHAT** | Process Creation: `whoami` (`Event ID 4688` / Wazuh Rule `67027`) |
| **WHEN** | Dec 15, 2026 @ 08:31:11.604 |
| **WHERE** | Endpoint `DHRUV` (`192.168.31.168`) — Local execution |
| **HOW BAD** | Severity Level 3 |
| **VERDICT** | **Benign** — Closed (No containment required) |

## Investigation Summary

A single `whoami` process creation event (`Event ID 4688` / Wazuh Rule `67027`, Severity Level 3) was recorded on `DHRUV` (`192.168.31.168`) under user `DHRUV` during a benign lab test. Discovery commands require contextual interpretation rather than serving as proof of compromise on their own, so no containment was required. Escalation would apply if similar discovery or scripting commands ran under an unknown user, came from a suspicious parent process, or preceded unusual network or privilege escalation activity.

## Evidence

![Incident Report 2 Evidence](screenshots/Incident_Report_2_whoami_image.png)
