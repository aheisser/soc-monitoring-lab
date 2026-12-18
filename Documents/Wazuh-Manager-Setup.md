# Wazuh Manager Setup (Ubuntu Server)

How the Wazuh manager, indexer and dashboard were installed and verified on Ubuntu Server.

## 1. Update the server

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Install the Wazuh stack

The manager, indexer and dashboard were installed together on the one server. Wazuh's all-in-one installation assistant does this in one step:

```bash
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

The installer prints the dashboard admin password at the end. Store it somewhere safe.

## 3. Verify the services

```bash
sudo systemctl status wazuh-manager
sudo systemctl status wazuh-indexer
sudo systemctl status wazuh-dashboard
```

All three showed `active (running)`.

## 4. Open the dashboard

Browsed to `https://<MANAGER_IP>` and logged in with the admin account created during installation. The dashboard showed:
- the Agents page
- Security events
- the welcome panel

Next: [enroll the Windows agent](./Windows-Agent-Setup.md).
