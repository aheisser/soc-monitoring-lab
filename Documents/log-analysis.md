# Log Analysis Workflow

The SOC-style process used in this lab to investigate alerts and suspicious activity in Wazuh.

## Purpose

- Practice real SOC analyst investigation
- Correlate Windows and network logs
- Build timelines of activity
- Interpret alert details, reach a conclusion and recommend actions

## Step 1: Review the alert

For each alert, note:

| Field | Example question |
|---|---|
| Rule ID and description | Which rule fired, and why? |
| Severity (level) | How urgent is it? |
| Timestamp | When did it happen? |
| Source user and IP | Who or what caused it? |
| Affected host | Where did it happen? |

This is the starting point for the investigation.

![Wazuh MITRE ATT&CK dashboard](../screenshots/wazuh-mitre-dashboard.png)
![Wazuh MITRE ATT&CK dashboard, second view](../screenshots/wazuh-mitre-dashboard-2.png)

## Step 2: Pivot to the raw logs

Open the events behind the alert in the Wazuh dashboard.

**Windows event IDs used most:**

| Event ID | Meaning |
|---|---|
| 4624 / 4625 | Successful / failed logon |
| 4688 | Process created |
| 4104 | PowerShell script block |
| 7045 | Service installed |

**Other sources:** DNS, HTTP, FTP, SMTP, DHCP and tunnel/VPN logs.

**Pivot questions:**
- What happened before the alert?
- What happened after?
- Is this normal for this host or user?

## Step 3: Protocol-specific checks

| Protocol | Look for |
|---|---|
| DNS | Suspicious domains, high-frequency queries, possible beaconing |
| HTTP | Unknown or malicious endpoints, unusual user agents |
| FTP | Login failures, unusual file transfers |
| SMTP | Unexpected outbound mail, suspicious sender accounts |
| DHCP | IP address changes, new devices |
| Tunnel/VPN | Unexpected tunnels, unknown endpoints |

## Step 4: Build a timeline

Put the events in order to decide whether the activity is malicious or benign:

| Time | Event |
|---|---|
| T0 | User logs in (4624) |
| T1 | PowerShell runs a suspicious command (4104) |
| T2 | DNS query to a suspicious domain |
| T3 | Outbound connection attempt |
| T4 | Wazuh alert fires |

## Step 5: Write the investigation summary

Template used in this lab:

```text
Alert:
Initial finding:
Related logs:
Analysis:
Conclusion: Benign / Suspicious / Needs review
Recommended action:
```

## Skills this builds

- SOC Tier 1 analysis
- Threat detection and log correlation
- Incident response
- MITRE ATT&CK technique identification
