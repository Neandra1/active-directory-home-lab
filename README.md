
# Active Directory Home Lab

## Overview

This project demonstrates the deployment and configuration of a Windows Active Directory environment using Oracle VirtualBox.

The lab simulates a small enterprise network with a Windows Server 2022 Domain Controller and a Windows 11 Enterprise workstation joined to the domain.

---

## Lab Environment

| Component | Technology |
|-----------|------------|
| Hypervisor | Oracle VirtualBox |
| Server | Windows Server 2022 |
| Client | Windows 11 Enterprise |
| Directory Service | Active Directory Domain Services |
| DNS | Windows DNS |
| Domain | homelab.local |

---

## Skills Demonstrated

- Windows Server Installation
- Active Directory Domain Services
- DNS Configuration
- Organizational Units
- User Administration
- Security Groups
- Domain Join
- Windows Administration
- Troubleshooting
- Virtualization

---

## Active Directory Structure

```text
homelab.local
│
└── Company
    ├── IT
    ├── HR
    ├── Finance
    ├── Sales
    ├── Marketing
    ├── Servers
    ├── Workstations
    └── Service Accounts
```

---

## Project Highlights

- Installed Windows Server 2022
- Promoted the server to a Domain Controller
- Configured DNS
- Created Organizational Units
- Created domain users
- Created security groups
- Joined Windows 11 Enterprise to the domain
- Successfully authenticated using a domain account

---

## Challenges Encountered

- Windows 11 Home could not join an Active Directory domain
- VirtualBox unattended installation created permission issues
- Static IP configuration before DHCP deployment
- Virtual machine boot troubleshooting
- Storage management while building the lab

---

## Next Steps

- Install DHCP
- Configure Group Policy
- Create File Shares
- Install Splunk
- Deploy Sysmon
- Add Ubuntu Server
- Add Kali Linux
