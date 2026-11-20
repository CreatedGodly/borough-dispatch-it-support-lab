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

| Part | Focus | Verified outcome |
| --- | --- | --- |
| [01 · Domain and identity](docs/01-domain.md) | AD DS, DNS, Windows 11 | Maya signed in on the domain workstation |
| [02 · Department access](docs/02-access.md) | Security groups, shares, Group Policy | Allowed and denied operations tested |
| [03 · Help desk operations](docs/03-support.md) | Jira, PowerShell, file recovery | IT-1 through IT-7 resolved |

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

- **[Virtualization & Networking](https://www.virtualbox.org/)** — Built two Windows VMs in VirtualBox and configured NAT, static IPs, and DNS.
- **[Identity Administration](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/)** — Deployed an Active Directory domain and organized 20 employee accounts across five departments.
- **[Access Control](https://learn.microsoft.com/en-us/windows/security/identity-protection/access-control/access-control)** — Secured five departmental shares with nested groups and NTFS permissions; tested allowed and denied access.
- **[Workstation Management](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)** — Joined Windows 11 to the domain and applied Group Policy for drive mappings and a 10-minute idle lock.
- **[Troubleshooting & Recovery](https://learn.microsoft.com/en-us/powershell/)** — Used PowerShell to diagnose DNS failures, unlock an account, and restore a deleted file.
- **[Service Desk Operations](https://www.atlassian.com/software/jira/service-management)** — Documented and closed seven Jira lab tickets and wrote a guide for troubleshooting a missing drive.

---

## Tech stack

Windows Server 2025 · Windows 11 · Oracle VirtualBox · Active Directory Domain Services · DNS · Group Policy · Windows PowerShell 5.1 · Jira Service Management

---

## About

A hands-on portfolio project for Level 1 IT support, with a focus on Windows identity and departmental access. Layout reference: [Alvin Alves’s Enterprise Identity Lab](https://github.com/AlvinAlves27/enterprise-identity-lab).
