# Part 1: Build the Windows Domain

> **Objective:** I built a Windows domain for Borough Dispatch, a fictional company with 20 employees across five departments. To test the setup from a new hire’s perspective, I followed Maya Patel through onboarding: I created her account, added her to the Dispatch group, and verified that she could sign in to a company workstation.

## Architecture: The Borough Dispatch Windows domain

![Windows domain foundation](../architecture/foundation.svg)

I built Borough Dispatch’s Windows environment on a single Windows 10 Pro host using Oracle VirtualBox. On the server, `BD-DC01`, I managed accounts for all 20 employees. On the Windows 11 workstation, `BD-PC01`, I could test what a new hire actually experienced. For Maya’s onboarding, that meant creating her Dispatch account on the server, then switching to the workstation to verify her sign-in.

- **Virtualization and networking — Oracle VirtualBox:** I built both machines on a Windows 10 Pro host, connected them to `BoroughDispatch-NAT`, and assigned static IP addresses so the workstation could consistently reach the server.
- **Identity management — Windows Server 2025, Active Directory, and DNS:** `BD-DC01` hosts the `boroughdispatch.test` domain. I organized employee accounts by department, assigned security group memberships, and configured DNS so Windows clients could locate the domain controller.
- **Workstation support and verification — Windows 11 and PowerShell:** I joined `BD-PC01` to the domain, tested DNS discovery and connectivity, then signed in as Maya Patel and verified that Windows recognized her Dispatch group membership.

## Create the first virtual machine

I started on a Windows 10 Pro host with Oracle VirtualBox. I configured `BD-DC01` with the Windows Server 2025 installation image, two virtual CPUs, 4 GB of RAM, and an 80 GB virtual disk.

![VirtualBox creation summary for BD-DC01](../part-1/server-vm.png)

## Configure the lab network

I created `BoroughDispatch-NAT` on `10.30.10.0/24`, with gateway `10.30.10.1` and VirtualBox DHCP disabled.

![VBoxManage confirms the lab subnet, gateway and DHCP setting](../part-1/nat-network.png)

I assigned `BD-DC01` the static address `10.30.10.10` so the workstation would have a consistent address for DNS. Before setting up the domain, I verified that the server could reach `www.microsoft.com` on TCP port 443.

![Initial server IP settings and successful outbound TCP test](../part-1/server-address.png)

## Promote the server and verify DNS

Installing Active Directory Domain Services added the role to Windows Server. I then used the promotion wizard to create a new forest named `boroughdispatch.test`. That made `BD-DC01` the first domain controller for the company. Before promotion, `BD-DC01` reported `WORKGROUP`. After promotion and restart, the same check returned `boroughdispatch.test` and domain role `5`, confirming that the server was now a domain controller.

**Before promotion**

![BD-DC01 in WORKGROUP with domain role 2](../part-1/before-promotion.png)

**After promotion**

![BD-DC01 in boroughdispatch.test with domain role 5](../part-1/after-promotion.png)

After promotion, I verified that `BD-DC01` used its own DNS service (`127.0.0.1`) and had `1.1.1.1` configured as its forwarder for external lookups.

![PowerShell shows the DNS client setting and external forwarder](../part-1/domain-dns.png)

## Organize employee identities

I provisioned 20 standard accounts in departmental organizational units (OUs):

| Dispatch | Drivers | Finance | HR | IT |
|---:|---:|---:|---:|---:|
| 6 | 8 | 2 | 2 | 2 |

I organized employee accounts by department and used security groups to represent department membership. Here, Maya Patel appears among the six members of `GG_Dispatch`.

![Five department OUs and the six members of GG_Dispatch](../part-1/dispatch-members.png)

## Configure the workstation

I built a separate Windows 11 workstation so I could test sign-in from the employee’s side. This is `BD-PC01` before I switched its adapter from ordinary NAT to the shared `BoroughDispatch-NAT` network.

![BD-PC01 hardware and initial NAT adapter in VirtualBox](../part-1/workstation-vm.png)

I assigned `BD-PC01` the address `10.30.10.20` and pointed its DNS settings to `BD-DC01` at `10.30.10.10`. This gave the workstation a way to find the Borough Dispatch domain by name.

![Workstation IPv4 settings with BD-DC01 as preferred DNS server](../part-1/workstation-ip.png)

### Check that Windows can find and reach the domain controller

Before joining the domain, I checked two things separately. The DNS service record identified `bd-dc01.boroughdispatch.test` as a domain controller. From the workstation, a second test confirmed that I could reach its LDAP port, TCP 389.

![DNS service record points to BD-DC01](../part-1/domain-discovery.png)

![Successful TCP 389 test from the workstation to the domain controller](../part-1/ldap-connectivity.png)

### Place the workstation in Active Directory

Once the DNS and connectivity checks passed, I joined `BD-PC01` to `boroughdispatch.test` and restarted it.

I moved its computer account into the Workstations OU. That gave me a place to apply computer policies, including the automatic screen lock I tested later. `BD-DC01` remained in the Domain Controllers OU.

![BD-PC01 computer account in the Workstations OU](../part-1/workstations-ou.png)

## Verify an employee sign-in

At the Windows sign-in screen, I chose **Other user** and entered `maya.patel@boroughdispatch.test`. This tested whether an account created on the server could sign in on the workstation.

![BD-PC01 sign-in screen with Maya Patel’s domain account entered under Other user](../part-1/maya-sign-in.png)

On `BD-PC01`, `whoami` confirmed I was signed in as Maya Patel, and `whoami /groups` showed `GG_Dispatch` in her session. Maya could now sign in. To finish setting her up for work, I needed to give her access to Dispatch files while keeping Finance files out of reach.

![Maya’s Windows session on BD-PC01 shows her domain identity and enabled GG_Dispatch membership](../part-1/maya-session.png)

---

[← Overview](../README.md) · [Next: Department access →](02-access.md)
