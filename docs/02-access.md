# Part 2: Configure Department Access & Group Policy

> **Objective:** Give each employee access to their own department’s files, present those files through a consistent `S:` drive, and apply an inactivity lock to the company workstation.

![Permission chain and drive mapping](../architecture/access.svg)

## Grant access through department groups

On `BD-DC01`, I created five folders under `C:\BoroughShares`, one for each department. Rather than assigning permissions to 20 individual accounts, I created a domain-local permission group for each folder and added the corresponding department group to it.

For Dispatch, the path was:

**Maya Patel → `GG_Dispatch` → `DL_Dispatch_Modify` → Dispatch folder**

That arrangement gave me one place to manage Maya’s department membership. It also gave me a specific chain to inspect later when she could sign in but received *Access denied* opening Dispatch.

## Configure and test both permission layers

I configured **share permissions** for access over the network and **NTFS permissions** on the underlying folders. On each share, I removed `Everyone` and gave the matching permission group Change and Read. On the folder itself, I disabled inherited permissions, granted that group Modify, and retained Full Control for Administrators and SYSTEM.

I tested from `BD-PC01` using an employee account from each department. Each employee could create, read, edit, rename, and delete a file in their own share. I also tested a cross-department denial for each account. Maya could work in Dispatch but could not open Finance; Hannah could work in Finance but could not open Dispatch. Testing both directions showed that ordinary file work was possible **and** the department boundary held.

## Map the right folder to `S:`

I linked the **Department Drive Maps** Group Policy Object to the Employees OU. Each drive mapping used the same letter, `S:`, with item-level targeting based on the employee’s department group. Maya’s `S:` opened Dispatch. Hannah’s `S:` opened Finance. I verified the mapping for all five departments.

The drive letter made the folder easy to find. The share and NTFS permissions controlled what the employee could do once they got there. Losing the drive letter and losing permission could therefore look similar to an employee while requiring different fixes.

## Apply and verify the workstation lock

I linked a separate **Workstation Security** GPO to the Workstations OU and set the machine inactivity limit to **600 seconds**. I checked that the policy applied, verified the configured value, and observed `BD-PC01` lock after ten minutes of inactivity.

**Result:** Department access followed the employee, while the inactivity lock applied to the workstation. I now had a tested baseline for what normal sign-in, file access, and policy behavior looked like.

---

[← Build the Windows Domain](01-domain.md) · [Next: Help desk operations →](03-support.md)
