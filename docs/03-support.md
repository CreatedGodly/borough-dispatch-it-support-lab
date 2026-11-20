# Part 3: Help desk operations

> **From symptom to verified fix** — Jira records the case; the employee workstation is where I test whether service has returned.

## Objective

Diagnose access, account and connectivity problems without changing unrelated settings.

## Technologies

Jira Service Management · Windows PowerShell · Active Directory · DNS · Windows file sharing

## Architecture

![Diagnostic decisions across three cases](../architecture/triage.svg)

---

## Section 3.1: Case register

| Ticket | Case | Outcome |
| --- | --- | --- |
| IT-1 | Sign-in failure | Maya signed in; recorded retrospectively |
| IT-2 | Host disk filled | Workstation VM moved and sign-in verified; recorded retrospectively |
| IT-3 | Missing drive mapping | Direct path opened; user policy refresh restored S: |
| IT-4 | Account lockout | Unlocked Maya; existing password and drive access worked |
| IT-5 | DNS timeout | Corrected client DNS and retested access by name |
| IT-6 | Missing department membership | Restored membership; fresh sign-in and file save/reopen passed |
| IT-7 | Deleted file | Restored one file and verified its contents and readability |

---

## Section 3.2: Diagnose a DNS fault · IT-5

### Observation

A lookup for the domain controller timed out on BD-PC01. Before treating the server as unavailable, I tested its file-sharing port directly by IP.

```powershell
Resolve-DnsName BD-DC01.boroughdispatch.test -DnsOnly
Test-NetConnection -ComputerName 10.30.10.10 -Port 445
```

| Test during the fault | Result | Interpretation |
| --- | --- | --- |
| DNS lookup | Timeout | The configured resolver did not answer the lookup |
| TCP 445 by IP | True | The workstation could still reach the server on that port |

### Resolution

I restored the workstation’s DNS setting to 10.30.10.10 and cleared its DNS cache. The name resolved again, and Maya opened the folder using the server’s full name. Folder access during the fault was not tested.

---

## Section 3.3: Distinguish a shortcut from a permission

In IT-3, Maya could open Dispatch by its direct path. Refreshing user policy on her workstation restored the drive letter. In IT-6, the direct path returned *Access denied*. Restoring Maya to GG_Dispatch and signing in again restored access without changing folder permissions.

**Support article:** [KB-001 · Missing department drive](KB-001.md)

---

[← Department access](02-access.md) · [Back to the lab overview](../README.md)
