# Wazuh Setup

## Objective
Install Wazuh and connect endpoints so I can monitor and detect events.

## Lab Environment
| Machine | OS | Role |
|---------|----|------|
| VM 1 | Ubuntu [version] | [Wazuh server / agent] |
| VM 2 | Windows [version] | [Wazuh agent] |

Hypervisor: [VirtualBox/VMware]
Network: [NAT / host-only / bridged]

## Installation: Ubuntu
1. Updated the system
2. Ran the Wazuh install command: `[paste command you used]`
3. Saved the dashboard credentials
4. Logged into the dashboard at `https://[ip]`

## Installation: Windows
1. Downloaded the Wazuh agent installer
2. Installed it and set the manager IP to `[server-ip]`
3. Started the Wazuh service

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
