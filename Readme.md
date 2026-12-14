# Wazuh SIEM & Sysmon Windows Telemetry Lab

Hands-on Security Operations Center (SOC) lab monitoring a **Windows 11** endpoint (`DHRUV`, Agent ID `003`, `192.168.31.168`) from a **Wazuh** manager (`wazuh-server`, `192.168.31.132`).

## Lab Setup & Ports
- **Wazuh Manager & Dashboard:** `wazuh-server` (`192.168.31.132`)
- **Monitored Endpoint:** Windows 11 (`DHRUV`, IP `192.168.31.168`, Agent ID `003`) running `WazuhSvc` and `Sysmon64`
- **Port `1515`:** One-time agent registration/authentication (`wazuh-authd`)
- **Port `1514`:** Continuous encrypted log, alert, and heartbeat streaming (`wazuh-remoted`)

## What Was Configured & Verified
- **Agent & Connectivity:** Deployed Wazuh agent (`v4.12.0`) on `DHRUV`, verified `Active` status in the dashboard and `agent_control -l`, and confirmed TCP reachability on ports `1514` and `1515`.
- **Windows Log Auditing (`4624`, `4625`, `4688`, `4104`):** Verified successful/failed logon alerts (`60118`, `60122`), process creation auditing (`4688` -> rule `67027`), and PowerShell script-block logging (`4104`).
- **Sysmon Telemetry & SIEM Ingestion:** Verified `Sysmon64` logging to `Microsoft-Windows-Sysmon/Operational`, added the Sysmon `eventchannel` `<localfile>` entry in `ossec.conf`, restarted `WazuhSvc`, and confirmed **Event ID 1 (Process Create)** details (`image`, `commandLine`, `parentImage`, `parentCommandLine`, `integrityLevel`, and `MD5`/`SHA256`/`IMPHASH` hashes) in Wazuh.

## Event Viewer vs. Sysmon
- **Windows Event Viewer** displays/browses local event logs on a machine.
- **Sysmon** monitors configured system activity and generates detailed, structured logs into `Microsoft-Windows-Sysmon/Operational`, which Wazuh collects and indexes centrally.

## Screenshots
Add your captured evidence images inside `screenshots/` (for example, `screenshots/day05-sysmon-event1-details.png`) and reference them here as needed.