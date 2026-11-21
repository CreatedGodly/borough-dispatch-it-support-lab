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

## IT-3 · Restore Maya’s missing S: drive

I removed the mapping in Maya’s session on BD-PC01. Although S: disappeared, Maya could still open `\\BD-DC01\Dispatch` directly. I ran `gpupdate /target:user /force` in her session and verified that the drive returned and opened. Her group memberships and the folder permissions stayed unchanged.

![File Explorer opens the Dispatch share directly while Maya’s drive mapping is missing.](../screenshots/support/it3-direct-path.png)

<details>
<summary>Ticket record: request and closure</summary>

![IT-3 Jira request and planned exercise](../screenshots/support/it3-request.png)

![IT-3 investigation, recovery and verification notes](../screenshots/support/it3-closure.png)

</details>

## IT-4 · Recover Maya’s locked account

For this exercise I applied a temporary five-attempt lockout policy only to Maya. After the failed sign-ins, Active Directory showed `Enabled=True` and `LockedOut=True`. I unlocked `maya.patel` and confirmed `LockedOut=False`. Maya then signed in with her existing password and opened Dispatch. I removed her temporary policy assignment and verified that no fine-grained password policy remained applied to her.

![Get-ADUser shows Maya’s account is enabled and locked out.](../screenshots/support/it4-account-state.png)

<details>
<summary>Ticket record: request and closure</summary>

![IT-4 Jira request and planned exercise](../screenshots/support/it4-request.png)

![IT-4 investigation, recovery and verification notes](../screenshots/support/it4-closure.png)

</details>

## IT-5 · Diagnose a DNS timeout on BD-PC01

After deliberately changing the workstation’s DNS setting, I ran two checks from `BD-PC01`:

```powershell
Resolve-DnsName BD-DC01.boroughdispatch.test -DnsOnly
Test-NetConnection -ComputerName 10.30.10.10 -Port 445
```

The name lookup timed out, but the TCP connection to port 445 succeeded by IP. That narrowed the investigation: the workstation could still reach the server’s file-sharing port without using DNS. I restored the client DNS setting to `10.30.10.10`, cleared the DNS cache, and repeated the lookup. The name resolved, and Maya could open the folder by its full network path. Folder access during the fault was not tested; the failed lookup and successful TCP test were the evidence used to choose the fix.

<details>
<summary>Ticket record: request and closure</summary>

![IT-5 Jira request and planned exercise](../screenshots/support/it5-request.png)

![IT-5 investigation, recovery and verification notes](../screenshots/support/it5-closure.png)

</details>

## IT-6 · Restore Maya’s Dispatch membership

Before the exercise, Maya saved `IT6-Access-Test.txt` in Dispatch. I removed her from `GG_Dispatch` and started a fresh sign-in session. This time the direct network path returned *Access denied*; in IT-3, that same test had succeeded. I restored her group membership and signed her in again. Maya reopened the original file, added “Access restored after group membership repair,” saved it, and reopened it to verify the change. Share and NTFS permissions stayed unchanged.

<details>
<summary>Ticket record: request and closure</summary>

![IT-6 Jira request and planned exercise](../screenshots/support/it6-request.png)

![IT-6 investigation, recovery and verification notes](../screenshots/support/it6-closure.png)

</details>

## IT-7 · Restore Maya’s Dispatch test file

I used the file Maya edited in IT-6 for a single-file recovery exercise. I copied it to `\\VBOXSVR\BD_Backups` on the physical host’s external drive and read the backup to confirm both lines before deleting the original.

![I read the external backup and confirmed both lines.](../screenshots/support/it7-backup.png)

I read the external backup and confirmed both lines.

![After deleting the original, Test-Path returned False.](../screenshots/support/it7-deletion.png)

After deleting the original, `Test-Path` returned `False`.

![I restored the file to its original Dispatch path and verified both lines on BD-DC01.](../screenshots/support/it7-restore.png)

I restored the file to its original Dispatch path and verified both lines on BD-DC01.

![From BD-PC01, Maya opened the restored file and confirmed that her IT-6 update was present.](../screenshots/support/it7-workstation.png)

From BD-PC01, Maya opened the restored file and confirmed that her IT-6 update was present.

<details>
<summary>Ticket record: request and closure</summary>

![IT-7 Jira request and planned exercise](../screenshots/support/it7-request.png)

![IT-7 investigation, recovery and verification notes](../screenshots/support/it7-closure.png)

</details>

## Turn a resolved case into a reusable guide

I used IT-3 (missing mapping) and IT-6 (missing group membership) to write [KB-001: Missing Department Drive](KB-001.md). Its first diagnostic step separates a missing mapping from an actual access problem. That gives the next technician a reason for choosing a fix before running a command or changing permissions.

**Result:** I documented seven lab cases and verified recovery through employee actions: signing in, opening a share, saving a file, or reading restored content. The tickets show what I did for a particular case; the knowledge article shows how another technician could approach the next one.

---

[← Department access](02-access.md) · [Back to the lab overview](../README.md)
