# Borough Dispatch IT Support Lab

> **Windows domain administration & service desk operations** — I built a Windows environment for a fictional dispatch company, then used it to investigate the kinds of problems an employee might report on a Monday morning.

[![Active Directory](badges/ad.svg)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/) [![Group Policy](badges/gpo.svg)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview) [![PowerShell](badges/ps.svg)](https://learn.microsoft.com/en-us/powershell/) [![Jira Service Management](badges/jira.svg)](https://www.atlassian.com/software/jira/service-management) [![Oracle VirtualBox](badges/vb.svg)](https://www.virtualbox.org/)

---

## Overview · Tools and skills

I used **Oracle VirtualBox** to run Windows Server 2025 and a Windows 11 workstation, then built a domain for 20 fictional employees. With **Active Directory** I created accounts and nested department groups; with **Group Policy** I mapped five department drives and enforced a 10-minute workstation lock.

For support cases I used **PowerShell** to check account state, trace group membership and compare DNS results with TCP connectivity. In **Jira Service Management**, I documented the symptom, the action taken and what I verified from the employee’s workstation.

![Tools and skills: Active Directory, Group Policy, PowerShell and Jira, with verified lab results](architecture/overview.svg)

---

## Lab parts

| Lab Part | Skills Covered |
| --- | --- |
| [Part 1: Build the Windows Domain](docs/01-domain.md) | VM creation, network and DNS configuration, Active Directory deployment, user provisioning, workstation domain join |
| [Part 2: Configure Department Access & Group Policy](docs/02-access.md) | Security group nesting, share and NTFS permissions, drive mapping, workstation lock policy |
| [Part 3: Troubleshoot & Resolve Support Tickets](docs/03-support.md) | Jira ticket management, PowerShell diagnostics, account unlocks, access troubleshooting, file recovery |

---

## Architecture at a glance

**01 · Domain foundation**

![Windows host boundary, two virtual machines and external Jira workspace](architecture/foundation.svg)

**02 · Department access**

![Group permissions and drive mapping for Maya](architecture/access.svg)

**03 · Support triage**

![Three ticket outcomes for mapping, membership and DNS faults](architecture/triage.svg)

---

## Skills demonstrated

- **Virtualization & Networking** — Built two Windows VMs in VirtualBox and configured NAT, static IPs, and DNS.
- **Identity Administration** — Deployed an Active Directory domain and organized 20 employee accounts across five departments.
- **Access Control** — Secured five departmental shares with nested groups and NTFS permissions; tested allowed and denied access.
- **Workstation Management** — Joined Windows 11 to the domain and applied Group Policy for drive mappings and a 10-minute idle lock.
- **Troubleshooting & Recovery** — Used PowerShell to diagnose DNS failures, unlock an account, and restore a deleted file.
- **Service Desk Operations** — Documented and closed seven Jira lab tickets and wrote a guide for troubleshooting a missing drive.

---

## Tech Stack

[![Windows Server 2025](https://img.shields.io/badge/Windows_Server_2025-0078D4?style=flat-square)](https://learn.microsoft.com/en-us/windows-server/)
[![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=flat-square)](https://www.microsoft.com/windows/windows-11)
[![Oracle VirtualBox](https://img.shields.io/badge/Oracle_VirtualBox-46576D?style=flat-square)](https://www.virtualbox.org/)
[![Active Directory Domain Services](https://img.shields.io/badge/Active_Directory_Domain_Services-087C69?style=flat-square)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)
[![DNS](https://img.shields.io/badge/DNS-11669A?style=flat-square)](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-top)
[![Group Policy](https://img.shields.io/badge/Group_Policy-11669A?style=flat-square)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
[![Windows PowerShell 5.1](https://img.shields.io/badge/Windows_PowerShell_5.1-385A9D?style=flat-square)](https://learn.microsoft.com/en-us/powershell/scripting/what-is-windows-powershell?view=powershell-5.1)
[![Jira Service Management](https://img.shields.io/badge/Jira_Service_Management-6048A0?style=flat-square)](https://www.atlassian.com/software/jira/service-management)

---

## About

A hands-on portfolio project for Level 1 IT support, with a focus on Windows identity and departmental access. Layout reference: [Alvin Alves’s Enterprise Identity Lab](https://github.com/AlvinAlves27/enterprise-identity-lab).
