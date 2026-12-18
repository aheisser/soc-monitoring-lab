# Lab Architecture

How the SOC monitoring lab is laid out.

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

## Components

### 1. Wazuh stack (Ubuntu Server)
- **Manager:** receives agent events, decodes them and runs detection rules
- **Indexer:** stores and indexes alerts and events
- **Dashboard:** web UI for alerts, agents and the MITRE ATT&CK view

### 2. Windows 10 VM
- Wazuh agent installed
- Sends Windows Security logs, process creation events and events from the Atomic Red Team tests

### 3. Linux endpoint
- Wazuh Linux agent
- Sends auth logs, syslog and file integrity events for multi-host scenarios

## Ports

| Port | Direction | Purpose |
|---|---|---|
| TCP 1514 | Agent → manager | Event forwarding |
| TCP 1515 | Agent → manager | Agent enrollment |
| TCP 22 | Analyst → server | SSH administration |
| TCP 443 | Analyst → dashboard | Dashboard access |

## Purpose

- Build hands-on SIEM experience
- Analyze endpoint and network logs
- Simulate attacker techniques
- Practice SOC-style alert triage
