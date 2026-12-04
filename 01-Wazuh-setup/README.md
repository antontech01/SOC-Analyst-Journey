# Wazuh Setup

## Objective
Install Wazuh and connect endpoints so I can monitor and detect events.

## Lab Environment
| Machine | OS | Role |
|---------|----|------|
| VM 1 | Wazuh OVA v4.14.4 | Wazuh server + dashboard |
| VM 2 | Windows 10 | Monitored endpoint (Wazuh agent) |
| VM 3 | Ubuntu 25.04.1 | Monitored endpoint (Wazuh agent) |
| VM 4 | Kali Linux 6.19.14+kali-amd64 | Attacker machine |

Hypervisor: VirtualBox
Network: bridged

## Installation: Ubuntu
1. Updated the system
2. Ran the Wazuh install command: curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
3. Saved the dashboard credentials
4. Logged into the dashboard at `https://10.0.2.15`

## Installation: Windows
1. Downloaded the Wazuh server Wazuh OVA, setup the credentials and save the ip address.
2. On the windows VM, i ran this command: curl.exe -so wazuh-agent-4.14.11-1.msi https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi
 msiexec.exe /i wazuh-agent-4.14.11-1.msi /q WAZUH_MANAGER="10.100.100.101"
3. Started the Wazuh service using command: NET START WazuhSvc

## Verification
- Both agents show as **Active** in the dashboard
- Screenshot: ![agents](../screenshots/agents-active.png)
- First events seen: [e.g. logins, service starts]
- Screenshot: ![events](../screenshots/first-events.png)

## Problems I Hit
- [Issue] → [How I fixed it]

## What I Learned
- [e.g. how agents talk to the manager, what ports are used]

## Next Step
Simulate an SSH brute-force attack and detect it.
