# MITRE ATT&CK Mapping

Maps the lab's simulations and Wazuh detections to MITRE ATT&CK techniques.

## Purpose

- Show detection coverage
- Align log events and alerts with the ATT&CK framework
- Find gaps to work on next

## Mapping

| Technique ID | Technique | Source | Host | Wazuh rule ID | Notes |
|---|---|---|---|---|---|
| T1082 | System Information Discovery | Atomic Red Team | Win10-lab | 500002 | System info commands executed |
| T1059 | Command and Scripting Interpreter | Atomic Red Team | Win10-lab | 510001 | Suspicious PowerShell execution |
| T1003 | OS Credential Dumping (simulated) | Atomic Red Team | Win10-lab | 580050 | Elevated access attempt |
| T1046 | Network Service Discovery | Manual (Nmap) | Ubuntu VM | 571000 | Port scanning detected |

The full list of simulated techniques, including the Linux SSH tests and the Windows discovery commands, is in [Atomic Red Team tests](./Atomic-red-team-tests.md#summary).

## What this shows

- Wazuh detected key attacker behaviors.
- Endpoint visibility on the Windows VM is strong.
- Coverage to add next: persistence, lateral movement and privilege escalation.

## Dashboard evidence

![Wazuh MITRE ATT&CK dashboard](../screenshots/wazuh-mitre-dashboard.png)
![Wazuh MITRE ATT&CK dashboard, second view](../screenshots/wazuh-mitre-dashboard-2.png)

## Keeping it current

Add a row here for each new test so the table shows how coverage grows.
