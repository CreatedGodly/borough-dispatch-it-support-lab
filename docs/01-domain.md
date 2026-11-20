# Part 1: Domain and identity

> **Employee sign-in** — follow Maya Patel from her directory account to her Windows desktop.

## Objective

Give employees centrally managed identities and verify that a company workstation recognizes one of them.

## Technologies

Oracle VirtualBox · Windows Server 2025 · Windows 11 · AD DS · DNS · PowerShell

## Architecture

![Windows domain foundation](../architecture/foundation.svg)

---

## Phase 1: Establish the domain

| Machine | Address | Role |
| --- | --- | --- |
| BD-DC01 | 10.30.10.10 | Domain controller and DNS for boroughdispatch.test |
| BD-PC01 | 10.30.10.20 | Windows 11 workstation using BD-DC01 for DNS |

**Why DNS matters:** The workstation needs to locate domain services by name. Its own IP address identifies the workstation; its DNS setting identifies the server it asks for those names.

## Phase 2: Organize the workforce

I created 20 employee accounts across five departments. Maya’s account sits in the Dispatch OU under Employees. The OU organizes the account; her security group membership is what connects her to departmental access.

## Phase 3: Verify Maya’s identity

On the controller, I checked the account and its memberships:

```powershell
Get-ADUser -Identity maya.patel
Get-ADPrincipalGroupMembership -Identity maya.patel
```

**Outcome:** Maya was enabled and belonged to GG_Dispatch and Domain Users. I joined BD-PC01 to the domain and verified Maya’s identity after signing in there. This checked both the directory record and the employee experience.

---

[← Overview](../README.md) · [Next: Department access →](02-access.md)
