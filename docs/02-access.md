# Part 2: Department access and policy

> **One drive letter, different destinations** — Dispatch and Finance both use S:, but each employee should reach only their own department’s files.

## Objective

Grant access by department and verify that the workstation presents the correct share at sign-in.

## Technologies

AD security groups · Windows file shares · Group Policy drive maps · Windows 11

## Architecture

![Permission chain and drive mapping](../architecture/access.svg)

---

## Phase 1: Assign access through groups

Maya belongs to GG_Dispatch. That group is a member of DL_Dispatch_Modify, which carries the permission to modify the Dispatch folder. Checking the nested membership made it possible to trace access without editing permissions on individual files.

## Phase 2: Test from employee accounts

| Test | Observed outcome |
| --- | --- |
| Maya opens S: | Dispatch opens; file operations succeed |
| Hannah opens S: | Finance opens; file operations succeed |
| Cross-department access | Dispatch and Finance tests deny access to the other department |
| Remaining department mappings | All three tests pass |

**Why test a denial?** Successfully opening Dispatch proves Maya can work. Being denied Finance demonstrates the department boundary.

## Phase 3: Apply workstation security

I set the workstation inactivity limit to 600 seconds, confirmed the applied value and observed the automatic lock. This tests a computer policy; the department drive mappings follow the signed-in user.

---

[← Domain and identity](01-domain.md) · [Next: Help desk operations →](03-support.md)
