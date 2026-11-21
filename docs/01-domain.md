# Part 1: Build the Windows Domain

> **Objective:** Build a Windows domain for Borough Dispatch, a fictional company with 20 employees across five departments. Manage employee accounts centrally and verify that an employee can use one of those accounts to sign in to a company workstation.

![Windows domain foundation](../architecture/foundation.svg)

## Create the first virtual machine

I started on a Windows 10 Pro host with Oracle VirtualBox. The first machine I created was `BD-DC01`: two virtual CPUs, 4 GB of memory, and an 80 GB virtual disk running Windows Server 2025. At this stage it was a standalone Windows server. Its eventual job was to hold the company directory, answer DNS requests for the domain, and host the department shares.

## Configure the lab network

I created a VirtualBox NAT network named `BoroughDispatch-NAT` on `10.30.10.0/24`, with `10.30.10.1` as the gateway. I disabled VirtualBox DHCP and assigned the server a static address. Later, when I built the workstation, I placed it on the same network.

| Machine | Operating system | IP address | DNS setting |
|---|---|---|---|
| `BD-DC01` | Windows Server 2025 | `10.30.10.10` | `127.0.0.1` — its own DNS service |
| `BD-PC01` | Windows 11 Enterprise | `10.30.10.20` | `10.30.10.10` — the domain controller |

The workstation’s IP address and DNS setting served different purposes. `10.30.10.20` identified the workstation itself. `10.30.10.10` told it where to ask for names inside the company domain. That distinction became the key to diagnosing a support ticket in Part 3.

## Create the domain and company directory

On `BD-DC01`, I installed Active Directory Domain Services and promoted the server to a domain controller for a new forest, `boroughdispatch.test`. I verified domain DNS resolution before moving on to employee accounts.

In Active Directory, I created organizational units for **Employees**, **Groups**, and **Workstations**. Under Employees, I created a separate OU for each department and provisioned 20 standard user accounts:

| Dispatch | Drivers | Finance | HR | IT |
|---:|---:|---:|---:|---:|
| 6 | 8 | 2 | 2 | 2 |

I also created five departmental security groups and verified their membership. Maya Patel, for example, had an account in the Dispatch OU and belonged to `GG_Dispatch`. Those were separate decisions: the OU determined where her account was managed; the security group would determine which department resources she could use.

## Join the workstation and verify employee sign-in

I created `BD-PC01`, installed Windows 11, configured its static IP and DNS settings, and joined it to `boroughdispatch.test`. After restarting, I signed in as Maya and verified her domain identity and group membership. I moved the computer account into the Workstations OU so workstation policies could be applied there. `BD-DC01` remained in the Domain Controllers OU.

**Result:** An account created on the server could sign in on a separate Windows workstation. That met the original objective and gave me a working employee session for testing access in Part 2.

---

[← Overview](../README.md) · [Next: Department access →](02-access.md)
