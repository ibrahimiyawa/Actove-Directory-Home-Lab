# Active Directory Home Lab — Windows Server 2022

# Overview

# This project demonstrates the deployment and administration of a Windows Server 2022 Active Directory environment in a virtualized lab using VirtualBox.

# The lab simulates a small corporate network consisting of a Domain Controller and a Windows client machine joined to the domain.

---

# Lab Environment

Machine| Hostname| IP Address| Role
Server| DC01| 10.0.0.10| Domain Controller (AD DS, DNS)
Client| CLIENT01| 10.0.0.20| Domain Workstation

Network: Host-Only (10.0.0.0/24)

---

# Installed Roles

- Active Directory Domain Services
- DNS Server

---

# Active Directory Configuration

# Created Organizational Units:

- _USERS
- _GROUPS
- _COMPUTERS
- _SERVERS

# Departments:

- IT Department
- HR Department
- Finance Department

---

# User Accounts

Created domain users and an administrative account.
Administrative account added to Domain Admins group.

Security groups created:

- IT-Staff
- HR-Staff
- Finance-Staff
- All-Employees

# Users assigned to department groups.

---

# Client Domain Join

CLIENT01 joined to the domain successfully and moved into the Workstations OU.

---

# Group Policy Objects Configured

1. Corporate Desktop Wallpaper
2. Password Policy (8-character complexity)
3. Disabled Control Panel access
4. Network Drive Mapping (P:\ → \DC01\Public)

Policies verified using:

gpupdate /force
gpresult /r

---

Skills Demonstrated

- Windows Server installation and configuration
- Active Directory deployment
- DNS configuration
- Domain join and workstation management
- Organizational Unit design
- User and Group administration
- Group Policy Management
- Network share configuration
- Troubleshooting domain connectivity