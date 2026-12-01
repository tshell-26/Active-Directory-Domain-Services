# Active Directory Lab — Windows Server 2022 · AD DS

A Windows Server 2022 domain controller in a VM, used to refresh and deepen Active Directory Domain Services skills — creating a domain, managing users and groups, and assigning role-based access the way an organization would.

> **Status:** In progress
> **Tools:** VirtualBox (host hypervisor), Windows Server 2022, Active Directory Domain Services (AD DS)

> **Opsec note:** All configs here are sanitized. Real domain names, IPs, hostnames, and credentials are redacted or replaced with placeholders. Values in `<angle brackets>` are examples to replace locally. Use lab-only passwords; never commit real ones.

---

## Contents

1. [Summary](#1-summary)
2. [Architecture](#2-architecture)
3. [Build the domain controller](#3-build-the-domain-controller)
4. [Organizational units, users & groups](#4-organizational-units-users--groups)
5. [Role-based access](#5-role-based-access)
6. [Join a client & verify](#6-join-a-client--verify)
7. [Key decisions](#7-key-decisions)
8. [Outcome & next steps](#8-outcome--next-steps)

---

## 1. Summary

**Objective:** Install Active Directory via a Windows Server VM to refresh (from the IBM and Google certifications) the uses and tools within AD DS.

**What it does now:** Manages user accounts and endpoints within a network and controls the rights/permissions each user needs to do their job.

**Security relevance:** AD DS is the backbone of identity and access in most enterprises. This lab is hands-on practice with user lifecycle management, group-based permissions, and least-privilege role assignment — core to both administration and defensive security (AD is the #1 target in most intrusions).

---

## 2. Architecture

```text
 Windows 11 endpoint
   └─ VirtualBox (Type-2 hypervisor)
        └─ Windows Server 2022 VM
             └─ AD DS  → domain:  <LAB.DOMAIN>
                         DC:      DC01 @ <DC_IP>
                         DNS:     hosted on the DC
```

```mermaid
flowchart TD
    E[Windows 11 Endpoint] --> VB[VirtualBox]
    VB --> WS[Windows Server 2022 VM]
    WS --> AD[AD DS - Domain Controller]
    AD --> D[(Domain: LAB.DOMAIN)]
    CL[Domain-joined client] -->|authenticates| AD
```

| Item | Lab value |
|---|---|
| Hypervisor | VirtualBox on Windows 11 |
| DC OS | Windows Server 2022 |
| Domain | `<LAB.DOMAIN>` (e.g. `lab.local`) |
| DC hostname / IP | `DC01` / `<DC_IP>` (static) |

---

## 3. Build the domain controller

**VM prep (VirtualBox):** create a VM (4 GB RAM, 2 vCPU, 60 GB disk), attach the Windows Server 2022 ISO, install, then set a **static IP** and point the server's DNS at itself (`<DC_IP>`).

**Promote to a domain controller** — PowerShell (the "why," with the exact steps):

```powershell
# Rename and set static networking first
Rename-Computer -NewName "DC01" -Restart

# Install the AD DS role
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

# Promote this server to a new forest/domain
Install-ADDSForest `
  -DomainName "<LAB.DOMAIN>" `
  -DomainNetbiosName "<LAB>" `
  -InstallDns `
  -Force
# Prompts for the Directory Services Restore Mode (DSRM) password — use a lab-only password.
# The server reboots as a domain controller.
```

Verify after reboot:

```powershell
Get-ADDomain | Select-Object Name, DNSRoot, DomainMode
Get-Service ADWS, KDC, Netlogon, DNS | Format-Table -AutoSize
```

---

## 4. Organizational units, users & groups

Structure the directory by function, then create users and groups as code:

```powershell
# Organizational Units
New-ADOrganizationalUnit -Name "LabUsers"  -Path "DC=<LAB>,DC=<TLD>"
New-ADOrganizationalUnit -Name "LabGroups" -Path "DC=<LAB>,DC=<TLD>"

# A user (lab-only password; never commit real ones)
New-ADUser -Name "Jane Doe" -SamAccountName "jdoe" `
  -UserPrincipalName "jdoe@<LAB.DOMAIN>" `
  -Path "OU=LabUsers,DC=<LAB>,DC=<TLD>" `
  -AccountPassword (Read-Host -AsSecureString "Password") `
  -Enabled $true -ChangePasswordAtLogon $true

# A role group, then add the user to it
New-ADGroup -Name "Helpdesk" -GroupScope Global -Path "OU=LabGroups,DC=<LAB>,DC=<TLD>"
Add-ADGroupMember -Identity "Helpdesk" -Members "jdoe"
```

The same is doable in the GUI via **Active Directory Users and Computers (ADUC)** — I practiced both.

---

## 5. Role-based access

Assign permissions to **groups**, put users in groups — never permissions directly on users. This keeps access auditable and makes onboarding/offboarding a group-membership change. Example: delegate password-reset rights on the `LabUsers` OU to the `Helpdesk` group via **Delegate Control** in ADUC, rather than making helpdesk staff admins. This is the least-privilege principle applied to identity.

---

## 6. Join a client & verify

```powershell
# On a Windows client: point DNS at the DC, then join the domain
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "<DC_IP>"
Add-Computer -DomainName "<LAB.DOMAIN>" -Credential "<LAB>\Administrator" -Restart
```

After reboot, log in as a domain user and confirm with `whoami /fqdn` and `gpresult /r`.

---

## 7. Key decisions

- **VirtualBox (Type-2)** for this lab so the DC is quick to snapshot and reset while learning; can be migrated to Proxmox later.
- **Group-based permissions / least privilege** over per-user rights — the practice that actually matters in an org and in interviews.
- **DNS on the DC** — AD DS depends on DNS; running it on the DC keeps SRV records authoritative.

---

## 8. Outcome & next steps

A working Windows Server 2022 domain controller where I can create/manage users and endpoints and assign role-based access the way an organization would.

**Next:** add Group Policy Objects (password policy, logon banners, drive maps), create tiered admin accounts, and forward Windows Security logs from the DC into the SIEM for AD attack detection (e.g. Kerberoasting, suspicious logons).
