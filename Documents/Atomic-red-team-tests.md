# Atomic Red Team Tests (Attacker Simulation)

This document tracks the attacker techniques simulated in the lab. Each test was run to check that Wazuh captures, logs and alerts on the behavior.

> All tests ran only inside a contained lab environment, never on production systems. IP addresses are replaced with placeholders.

## Purpose

- Validate detection coverage for Windows and Linux endpoints
- Produce realistic attacker-like behavior and logs for SIEM analysis
- Map observed events to MITRE ATT&CK techniques
- Practice SOC-style alert investigation

## Test environment

| | |
|---|---|
| Windows target | Windows 10 VM, local administrator |
| Linux target | Ubuntu Server with the Wazuh agent |
| Tools | PowerShell, Atomic Red Team (test commands run manually), SSH |
| Log sources | Windows Security and PowerShell logs, Linux auth/syslog, Wazuh agent forwarding |

## Summary

| ATT&CK ID | Technique | Host | Detected by |
|---|---|---|---|
| [T1110](#t1110-brute-force) | Brute Force | Linux | Rule 5716, custom rule 100001 |
| [T1078](#t1078-valid-accounts) | Valid Accounts | Linux | Rule 5501 |
| [T1059](#t1059-command-and-scripting-interpreter) | Command and Scripting Interpreter | Linux | Command monitoring, FIM |
| [T1543.003](#t1543003-windows-service) | Create or Modify System Process: Windows Service | Windows | Event ID 7045 |
| [T1082](#t1082-system-information-discovery) | System Information Discovery | Windows | Inventory module, screenshot |
| [T1033](#t1033-system-owneruser-discovery) | System Owner/User Discovery | Windows | Screenshot |
| [T1069.001](#t1069001-permission-groups-discovery-local-groups) | Permission Groups Discovery: Local Groups | Windows | Screenshot |
| [T1057](#t1057-process-discovery) | Process Discovery | Windows | Screenshot |
| [T1518](#t1518-software-discovery) | Software Discovery | Windows | Screenshot |
| [T1016](#t1016-system-network-configuration-discovery) | System Network Configuration Discovery | Windows | Screenshot |

---

## Linux

### T1110 Brute Force

**What:** password guessing against SSH to generate authentication failures.

**How:** repeated `ssh root@<MANAGER_IP>` with wrong passwords.

**Detection:**
- Wazuh rule 5716, `sshd: authentication failed`
- Custom local rule 100001 (`<if_sid>5716</if_sid>` plus a source-IP match), grouped under `authentication_failed` and `pci_dss`

**Evidence:**
- `/var/log/auth.log`: `Failed password for root from <SOURCE_IP>`
- Level 5 alert from the local rule, visible on the dashboard under authentication failures

### T1078 Valid Accounts

**What:** a legitimate SSH login, to confirm baseline account monitoring.

**How:** SSH login from a Mac terminal with valid credentials.

**Detection:** Wazuh rule 5501 (successful SSH login), correlated by source IP and user.

**Evidence:**
- `/var/log/auth.log`: `Accepted password for ubuntu from <SOURCE_IP>`
- Wazuh alert: user logged in

### T1059 Command and Scripting Interpreter

**What:** administrative shell activity to generate command logs.

**How:**
```bash
sudo apt update
sudo systemctl restart wazuh-agent
sudo nano /var/ossec/etc/rules/local_rules.xml
```

**Detection:** Wazuh command monitoring, Linux audit subsystem, file integrity monitoring (FIM).

**Evidence:**
- Command execution in `/var/log/syslog`
- FIM alert when the Wazuh rules file was edited

### Agent enrollment (supporting test)

Installing and enrolling the Linux and Windows agents was also used to check manager-side logging. It is benign setup activity, so it is not mapped to an ATT&CK technique.

**Evidence:**
- `/var/ossec/logs/authd.log`: agent key requests
- `/var/ossec/logs/ossec.log`: `agentd: INFO: Using authentication key`, `Agent started and connected`
- Dashboard: agent status changed to **Active**

---

## Windows

### T1543.003 Windows Service

**What:** installing the Wazuh agent creates a persistent Windows service, the same mechanism attackers use to keep access.

**How:** installed the Wazuh agent MSI package.

**Detection:** Windows Event ID 7045 (a new service was installed) and Wazuh rules for new services and registry changes.

**Evidence:**
- `A service was installed: Wazuh Agent`
- Registry key created: `HKLM\SYSTEM\CurrentControlSet\Services\Wazuh`

### T1082 System Information Discovery

**How:** `systeminfo` in PowerShell. Wazuh's inventory module also collected OS, hostname and architecture.

![System information](../screenshots/Powershell-systeminfo.png)

### T1033 System Owner/User Discovery

**How:** `whoami /priv` to list the current user's privileges.

![whoami /priv](../screenshots/Powershell-whoami-privledges.png)

### T1069.001 Permission Groups Discovery: Local Groups

**How:** listed local groups.

![Local groups](../screenshots/powershell-local-groups.png)

### T1057 Process Discovery

**How:** listed running processes.

![Processes](../screenshots/Powershell-process-list.png)

### T1518 Software Discovery

**How:** listed installed software.

![Installed software](../screenshots/powershell-installed-software.png)

### T1016 System Network Configuration Discovery

**How:** listed Windows Firewall rules.

![Firewall rules](../screenshots/powershell-firewall-rules.png)

---

## Not yet tested

- **T1566 Phishing:** no phishing payload was run. Authentication, command and service logging is in place as a baseline for a future phishing simulation.

## Result

The lab detected authentication failures, valid logins, Linux command execution, configuration file changes and Windows service installation, with logs collected, parsed and alerted on through Wazuh. The Windows discovery commands generated telemetry for ATT&CK mapping. Next steps are in the [README](../README.md#next-steps).
