# Borough Dispatch IT Support Lab

> **Windows domain administration & service desk operations** — I built a Windows environment for a fictional dispatch company, then used it to investigate the kinds of problems an employee might report on a Monday morning.

![Active Directory](badges/ad.svg) ![Group Policy](badges/gpo.svg) ![PowerShell](badges/ps.svg) ![Jira Service Management](badges/jira.svg) ![Oracle VirtualBox](badges/vb.svg)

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

- **Identity verification:** checked an employee’s account and group membership on the controller, then verified sign-in on the workstation.
- **Access control:** traced department membership to folder permissions and tested an unauthorized department separately.
- **Troubleshooting:** compared DNS resolution with direct-IP connectivity before changing the client configuration.
- **Recovery:** restored one deleted file and verified its contents and the employee’s ability to read it.

## Tech stack

Windows Server 2025 · Windows 11 · Oracle VirtualBox · Active Directory Domain Services · DNS · Group Policy · Windows PowerShell 5.1 · Jira Service Management

## About

A hands-on portfolio project for Level 1 IT support, with a focus on Windows identity and departmental access. Layout reference: [Alvin Alves’s Enterprise Identity Lab](https://github.com/AlvinAlves27/enterprise-identity-lab).
