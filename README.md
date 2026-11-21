# Borough Dispatch IT Support Lab

I built a Windows domain for Borough Dispatch, a fictional company with 20 employees across five departments. I followed Maya Patel from her first sign-in as a Dispatch hire through everyday support issues. When her department drive disappeared, I tested the share directly to distinguish a missing drive mapping from lost access. I recorded two build retrospectives and five controlled support exercises in Jira.

## Lab parts

| Lab Part | Skills Covered |
| --- | --- |
| [Part 1: Build the Windows Domain](docs/01-domain.md) | VM creation, network and DNS configuration, Active Directory deployment, user provisioning, workstation domain join |
| [Part 2: Configure Department Access & Group Policy](docs/02-access.md) | Security group nesting, share and NTFS permissions, drive mapping, workstation lock policy |
| [Part 3: Troubleshoot & Resolve Support Tickets](docs/03-support.md) | Jira ticket management, PowerShell diagnostics, account unlocks, access troubleshooting, file recovery |

**Featured work:** [Diagnosing a DNS timeout on BD-PC01](docs/03-support.md#it-5--diagnose-a-dns-timeout-on-bd-pc01) · [KB-001: Troubleshoot a missing department drive](docs/KB-001.md)

## Windows VM architecture

![Windows 10 Pro host running two VirtualBox VMs: Maya signs in on BD-PC01, the Windows 11 workstation, and BD-DC01 provides Active Directory, DNS, and department shares.](architecture/foundation.svg)

## Lab accomplishments

![Lab tools and verified outcomes](architecture/overview.svg)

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

**Daniel Singh**  
IT Support Technician based in Queens, NY.

[LinkedIn](https://www.linkedin.com/in/daniel-singh-07566538b/)

Layout reference: [Alvin Alves’s Enterprise Identity Lab](https://github.com/AlvinAlves27/enterprise-identity-lab).
