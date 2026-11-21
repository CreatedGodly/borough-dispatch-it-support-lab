# Part 3: Troubleshoot & Resolve Support Tickets

> **Objective:** Use Jira Service Management to document employee problems, investigate them on the appropriate machine, and verify recovery before closing each ticket.

![Diagnostic decisions across three cases](../architecture/triage.svg)

## Establish the support workflow

I set up **Borough Dispatch IT Support** in Jira Service Management. Jira held the symptom, investigation notes, and resolution. The technical work happened on the VirtualBox host, domain controller, or employee workstation, depending on the issue.

The first two tickets were **retrospectives** of problems encountered during the build. The remaining five were **controlled exercises** in the working lab.

| Ticket | Problem | How I verified the outcome |
|---|---|---|
| **IT-1** | Maya could not sign in to `BD-PC01` | Confirmed successful domain sign-in. The original cause was not established. |
| **IT-2** | The host’s `C:` drive filled and the workstation VM paused | Moved the workstation VM to `Z:` and verified that Maya could sign in again. |
| **IT-3** | The department `S:` drive was missing | Opened Dispatch by its direct network path, refreshed user policy on `BD-PC01`, and verified that `S:` returned and opened. |
| **IT-4** | Maya’s account was locked | Confirmed the lockout in AD, unlocked the account with PowerShell, and tested Maya’s existing password and drive access. |
| **IT-5** | The workstation could not resolve the domain controller’s name | Restored the client DNS setting, repeated the lookup, and opened Dispatch using the server’s full name. |
| **IT-6** | Maya could sign in but received *Access denied* opening Dispatch | Restored her department group membership, started a fresh session, and verified that she could save and reopen a file. |
| **IT-7** | A departmental file was deleted | Restored the file from an external copy, checked both lines of its contents, and verified Maya could read it from `BD-PC01`. |

## Use a diagnostic test to choose the fix

**IT-5: Is the server unreachable, or is the name lookup failing?** After deliberately changing the workstation’s DNS setting, I ran two checks from `BD-PC01`:

```powershell
Resolve-DnsName BD-DC01.boroughdispatch.test -DnsOnly
Test-NetConnection -ComputerName 10.30.10.10 -Port 445
```

The name lookup timed out, but the TCP connection to port 445 succeeded by IP. That narrowed the investigation: the workstation could still reach the server’s file-sharing port without using DNS. I restored the client DNS setting to `10.30.10.10`, cleared the DNS cache, and repeated the lookup. The name resolved, and Maya could open the folder by its full network path. Folder access during the fault was not tested; the failed lookup and successful TCP test were the evidence used to choose the fix.

**IT-3 and IT-6: Is the shortcut missing, or has the employee lost access?** In both cases, the useful first test was to open the Dispatch folder directly. In IT-3, the folder opened, so I refreshed user policy on the affected workstation to restore the mapping. In IT-6, the direct path returned *Access denied*. I checked Maya’s group membership and restored the missing `GG_Dispatch` membership. No folder permissions needed to change.

## Turn a resolved case into a reusable guide

I used those two drive cases to write [KB-001: Missing Department Drive](KB-001.md). Its first diagnostic step separates a missing mapping from an actual access problem. That gives the next technician a reason for choosing a fix before running a command or changing permissions.

**Result:** I documented seven lab cases and verified recovery through employee actions: signing in, opening a share, saving a file, or reading restored content. The tickets show what I did for a particular case; the knowledge article shows how another technician could approach the next one.

---

[← Department access](02-access.md) · [Back to the lab overview](../README.md)
