# Windows Agent Setup

How the Windows 10 VM was enrolled with the Wazuh manager.

## 1. Download the agent

Downloaded the Windows agent matching the manager's version from the official Wazuh downloads page.

## 2. Install

Ran the installer with:

| Setting | Value |
|---|---|
| Manager IP | `<MANAGER_IP>` |
| Protocol | TCP |
| Port | 1514 |
| Agent name | `WindowsVM-Lab` |

## 3. Add the authentication key

Generated the agent's key on the manager:

```bash
sudo /var/ossec/bin/manage_agents
```

Pasted the key into the Windows agent configuration.

## 4. Start the agent

Started the Wazuh agent service on Windows.

## 5. Verify

Wazuh dashboard → Agents:
- `WindowsVM-Lab` listed
- Status **Active**
- Events started arriving

Next: [run the Atomic Red Team tests](./Atomic-red-team-tests.md).
