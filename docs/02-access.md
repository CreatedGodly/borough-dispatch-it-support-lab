# Part 2: Configure Department Access & Group Policy

> **Objective:** Give each employee access to their own department’s files, present those files through a consistent `S:` drive, and apply an inactivity lock to the company workstation.

## Architecture: Department access and Group Policy

![Permission chain and drive mapping](../architecture/access.svg)

I configured file access for 20 employees across Dispatch, Drivers, Finance, HR, and IT. Each department had its own shared folder. Active Directory groups controlled membership, share and NTFS permissions controlled file access, and Group Policy mapped each employee’s department folder to `S:`. I tested from `BD-PC01` with an account from each department, checking that employees could work in their own share and were denied access to another department’s share.

## Create the department folders

I created a separate folder under `C:\BoroughShares` for Dispatch, Drivers, Finance, HR, and IT. Each department needed to work with its own files without gaining access to another team’s share.

![Five department folders on BD-DC01](../part-2/department-folders.png)

## Connect department membership to folder access

I used two kinds of security groups: one for the people in each department and one for the permission on its folder. For example, I added `GG_Dispatch` to `DL_Dispatch_Modify`. That let me manage access by changing department membership instead of editing folder permissions for each employee.

![The five department security groups in Active Directory](../part-2/department-groups.png)

![Selecting GG_Dispatch for membership in DL_Dispatch_Modify](../part-2/group-nesting.png)

## Set share and NTFS permissions

On the network share, I granted the Dispatch permission group **Change** and **Read**.

![Share permissions for DL_Dispatch_Modify](../part-2/dispatch-share.png)

On the underlying folder, I granted it **Modify** for the folder, subfolders, and files. Administrators and SYSTEM retained **Full Control** on the folder.

![Explicit NTFS permissions on the Dispatch folder](../part-2/dispatch-ntfs.png)

## Test from the employee workstation

I tested creating, reading, editing, renaming, and deleting a file in each employee’s own share. The Dispatch and Finance tests show how the same workstation handled two different accounts.

### Dispatch: open Dispatch, deny Finance

From `BD-PC01`, I opened the Dispatch test file and verified its contents. In the same test session, Windows refused access to `\\BD-DC01\Finance`.

![Dispatch access test file open on BD-PC01](../part-2/dispatch-test.png)

![Windows refuses access to the Finance share](../part-2/finance-denied.png)

### Finance: open Finance, deny Dispatch

I repeated the test from the Finance side. Hannah could open Finance and see her test file, but Windows refused access to `\\BD-DC01\Dispatch`.

![Hannah’s test file in the Finance share](../part-2/finance-test.png)

![Finance is open while Windows refuses access to Dispatch](../part-2/dispatch-denied.png)

## Map each department’s folder to `S:`

I linked the **BD - Department Drive Maps** policy to the Employees OU and configured five mappings with the same drive letter. Each mapping targeted its department’s security group, so employees could open `S:` without needing to remember a different network path for each team.

![Drive Maps GPO linked to Employees](../part-2/employee-policy.png)

![Five S: mappings, one network path for each department](../part-2/five-mappings.png)

### Verify the mapping from the workstation

In the Dispatch session, File Explorer displayed **Dispatch Shared (S:)**.

![Dispatch Shared (S:) in File Explorer](../part-2/dispatch-drive.png)

In the HR test, I ran `net use S:` and confirmed that the same letter pointed to `\\BD-DC01\HR` with status `OK`. The mapping gave employees a consistent place to find their files; the share and NTFS permissions determined what they could do there.

![net use shows S: connected to the HR share](../part-2/hr-drive.png)

## Apply and verify the workstation lock

I linked **BD - Workstation Security** to the Workstations OU and configured it to lock an idle workstation after 10 minutes.

![Machine inactivity limit set to 600 seconds](../part-2/lock-policy.png)

On `BD-PC01`, I refreshed computer policy and checked the resulting registry value: `600` seconds. I then left the workstation idle and observed it lock.

![PowerShell reads InactivityTimeoutSecs on the workstation and returns 600](../part-2/lock-verified.png)

**Result:** Department access followed the employee, while the inactivity lock applied to the workstation. This gave me a tested baseline for troubleshooting missing drives and access denials in Part 3.

---

[← Build the Windows Domain](01-domain.md) · [Next: Help desk operations →](03-support.md)
