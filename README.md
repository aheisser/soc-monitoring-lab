# SOC Monitoring Lab (Wazuh SIEM)

My first security project: a home SOC lab where I deployed the Wazuh SIEM, connected Windows and Linux endpoints, simulated attacker techniques with Atomic Red Team, and investigated the resulting alerts like a SOC analyst, mapping each one to MITRE ATT&CK.

**Stack:** Wazuh (manager, indexer, dashboard) on Ubuntu Server · Windows 10 VM with the Wazuh agent · Linux agent · Atomic Red Team · PowerShell

![Wazuh MITRE ATT&CK dashboard](./screenshots/wazuh-mitre-dashboard.png)

## Architecture

```mermaid
flowchart LR
    analyst["Analyst laptop"] -- "HTTPS 443" --> dash["Wazuh dashboard"]
    analyst -- "SSH 22" --> mgr
    subgraph server["Ubuntu Server (cloud VM)"]
        mgr["Wazuh manager"] --> idx["Wazuh indexer"] --> dash
    end
    win["Windows 10 VM<br/>Wazuh agent"] -- "TCP 1514 events<br/>TCP 1515 enrollment" --> mgr
    lin["Linux endpoint<br/>Wazuh agent"] -- "TCP 1514 / 1515" --> mgr
```

Details: [Lab architecture](./Documents/Lab-architecture.md)

## What I did

| Step | Write-up |
|---|---|
| 1. Deployed the Wazuh stack on Ubuntu Server | [Wazuh manager setup](./Documents/Wazuh-Manager-Setup.md) |
| 2. Enrolled a Windows 10 endpoint | [Windows agent setup](./Documents/Windows-Agent-Setup.md) |
| 3. Ran attacker simulations | [Atomic Red Team tests](./Documents/Atomic-red-team-tests.md) |
| 4. Investigated the alerts | [Log analysis workflow](./Documents/log-analysis.md) |
| 5. Mapped detections to ATT&CK | [MITRE ATT&CK mapping](./Documents/mitre-attack-mapping.md) |

## Techniques tested

| ATT&CK ID | Technique | How it was generated | Evidence |
|---|---|---|---|
| T1110 | Brute Force | Repeated failed SSH logins | Wazuh rule 5716 + custom rule 100001 |
| T1078 | Valid Accounts | Successful SSH login | Wazuh rule 5501 |
| T1059 | Command and Scripting Interpreter | Admin commands on Linux | Command monitoring, FIM alerts |
| T1543.003 | Create or Modify System Process: Windows Service | Installing the Wazuh agent service | Windows Event ID 7045 |
| T1082 | System Information Discovery | `systeminfo` | Screenshot, Wazuh inventory |
| T1033 | System Owner/User Discovery | `whoami /priv` | Screenshot |
| T1069.001 | Permission Groups Discovery: Local Groups | Local group listing | Screenshot |
| T1057 | Process Discovery | Process listing | Screenshot |
| T1518 | Software Discovery | Installed-software listing | Screenshot |
| T1016 | System Network Configuration Discovery | Firewall rule listing | Screenshot |

Full test notes: [Atomic Red Team tests](./Documents/Atomic-red-team-tests.md)

## Repository layout

```
soc-monitoring-lab/
├── README.md
├── Documents/      setup guides, test write-ups, analysis workflow, ATT&CK mapping
└── screenshots/    PowerShell discovery output and Wazuh dashboards
```

## Screenshots

<details>
<summary>Windows discovery commands (Atomic Red Team)</summary>

| | |
|---|---|
| System information<br>![System info](./screenshots/Powershell-systeminfo.png) | Privileges<br>![whoami /priv](./screenshots/Powershell-whoami-privledges.png) |
| Local groups<br>![Local groups](./screenshots/powershell-local-groups.png) | Processes<br>![Processes](./screenshots/Powershell-process-list.png) |
| Installed software<br>![Installed software](./screenshots/powershell-installed-software.png) | Firewall rules<br>![Firewall rules](./screenshots/powershell-firewall-rules.png) |

</details>

<details>
<summary>Wazuh MITRE ATT&CK dashboards</summary>

![MITRE dashboard](./screenshots/wazuh-mitre-dashboard.png)
![MITRE dashboard 2](./screenshots/wazuh-mitre-dashboard-2.png)

</details>

## Skills demonstrated

- **SIEM deployment:** installed and configured the full Wazuh stack and verified log flow from multiple endpoints.
- **Endpoint monitoring:** enrolled Windows and Linux agents; confirmed visibility of authentication, process, service and file changes.
- **Threat simulation:** ran safe, contained Atomic Red Team and SSH-based tests to generate realistic telemetry.
- **Detection engineering basics:** worked with default Wazuh rules, alert levels and a custom local rule.
- **Alert investigation:** reviewed alerts, pivoted into raw logs, built timelines and wrote conclusions.
- **MITRE ATT&CK:** mapped each test to a technique and used the mapping to find coverage gaps.
- **Linux and Windows administration:** SSH, services, logs, PowerShell enumeration, Event Log review.

## What I learned

- **How a SIEM actually works:** how events travel from an endpoint agent to the manager, get decoded, match rules and become alerts.
- **Why endpoint visibility matters:** process creation, logon and PowerShell events carry most of the signal.
- **What attacks look like in logs:** running the discovery commands myself made ATT&CK techniques concrete.
- **How to investigate:** asking what happened before and after an event, and building a timeline before concluding.
- **How to measure coverage:** mapping to ATT&CK shows which techniques are detected and which need more logging or tuning.
- **How to document technical work** so someone else can follow and reproduce it.

## Next steps

- [ ] Add Sysmon to the Windows endpoint for richer process and network events
- [ ] Add Suricata IDS for network detections
- [ ] Write custom Wazuh rules for the discovery commands above
- [ ] Extend ATT&CK coverage to persistence, privilege escalation and lateral movement
- [ ] Publish full incident write-ups using the [investigation template](./Documents/log-analysis.md#step-5-write-the-investigation-summary)

---

All tests were run in an isolated lab environment, never on production systems.
