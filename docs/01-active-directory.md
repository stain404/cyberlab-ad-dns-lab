# Active Directory and joining a PC

## Building the first domain controller

I used VMware Workstation because my laptop runs Windows 11 Home, which doesn't include Hyper-V.

1. Installed Windows Server 2012 on a new VM.
2. Added the **Active Directory Domain Services** role.
3. Promoted the server to a domain controller for a new domain, `cyberlab.test`.

Installing the role and promoting the server are separate steps. The role only adds the software. **Promotion** creates the Active Directory database and the SYSVOL share, and makes the server a domain controller.

> I call this server DC1, but its Windows name is still the default, `WIN-1Q1GJN53IL8`. Next time I'd rename it **before** promotion, because renaming a domain controller afterwards takes more care.

## Creating the company and joining a PC

I modelled a small company in Active Directory:

- a `Departments` OU with a separate OU for each department
- staff and manager accounts in each department
- security groups for the departments, plus a `Managers` group shared by all department managers

| Object | What it's for |
|---|---|
| **User** | The account a person signs in with |
| **OU** | Organising accounts, applying Group Policy and delegating control |
| **Security group** | Giving access to resources such as folders |

I then joined a Windows 10 VM to `cyberlab.test`, so that domain users could sign in to it.

### Problem: the PC couldn't join the domain

Windows showed only a general "can't join this domain" message in Settings. The older **System Properties** window (`sysdm.cpl`) gave the real reason.

**Cause:** the account I used to authorise the join was set to **User must change password at next logon**. The join prompt has no way to change a password.

**Fix:** I used an account without that restriction, and the PC joined.

---

[All parts](../README.md#parts) | [Department folders and NTFS permissions →](02-folder-permissions.md)
