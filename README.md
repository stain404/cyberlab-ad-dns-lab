# Active Directory and DNS Home Lab

A hands-on Windows Server lab, built from an empty server. It covers Active Directory, folder permissions, DNS, IIS, Group Policy and domain controller replication. It includes the faults I hit along the way and how I fixed them.

> This is an isolated practice lab on private IP addresses. Windows Server 2012 is out of support and shouldn't be used in production.

## Contents

- [Lab setup](#lab-setup)
- [1. Building the first domain controller](#1-building-the-first-domain-controller)
- [2. Creating the company and joining a PC](#2-creating-the-company-and-joining-a-pc)
- [3. Department folders and NTFS permissions](#3-department-folders-and-ntfs-permissions)
- [4. DNS zones](#4-dns-zones)
- [5. DNS records and a web server](#5-dns-records-and-a-web-server)
- [6. A second website using a CNAME](#6-a-second-website-using-a-cname)
- [7. Role-based permissions](#7-role-based-permissions)
- [8. A second domain controller](#8-a-second-domain-controller)
- [Troubleshooting summary](#troubleshooting-summary)
- [What I learned](#what-i-learned)
- [Next steps](#next-steps)

## Lab setup

The lab runs in VMware, and all machines share one virtual network (`192.168.235.0/24`).

| Machine | Role | IP address |
|---|---|---|
| `WIN-1Q1GJN53IL8` (DC1) | Domain controller, DNS, IIS | `192.168.235.131` |
| `DC2` | Second domain controller | `192.168.235.132` |
| `DESKTOP-CLHJ1HA` | Domain-joined Windows 10 PC | `192.168.235.111` |

- **Domain:** `cyberlab.test`. The `.test` ending is reserved for testing, so it can't clash with a real internet domain.
- **Test user:** `ak`, the IT Manager account.

![IP configuration and signed-in user on the client PC](images/03-client-ipconfig.png)

## 1. Building the first domain controller

I used VMware Workstation because my laptop runs Windows 11 Home, which doesn't include Hyper-V.

1. Installed Windows Server 2012 on a new VM.
2. Added the **Active Directory Domain Services** role.
3. Promoted the server to a domain controller for a new domain, `cyberlab.test`.

Installing the role and promoting the server are separate steps. The role only adds the software. **Promotion** creates the Active Directory database and the SYSVOL share, and makes the server a domain controller.

> I call this server DC1, but its Windows name is still the default, `WIN-1Q1GJN53IL8`. Next time I'd rename it **before** promotion, because renaming a domain controller afterwards takes more care.

## 2. Creating the company and joining a PC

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

## 3. Department folders and NTFS permissions

I created a `C:\Company Shares` folder on DC1 with a folder for each department and one for managers.

| Folder | Who has access |
|---|---|
| Each department's folder | That department's staff and manager (Modify) |
| `Managers` | Managers from every department (Modify) |

To set up each restricted folder, I:

1. **Disabled inheritance**, so that it stopped copying permissions from the parent folder.
2. **Removed broad access** such as `Everyone`, and kept `SYSTEM` and the administrators.
3. **Gave Modify to a security group**, not to individual users. Modify lets people work with files, but not change the permissions.
4. **Checked the result** in the **Effective Access** tab.

Permissions can't be given to an OU. Windows only accepts users, computers and groups, which is why each department needs a security group as well as an OU.

## 4. DNS zones

A **forward lookup zone** turns names into IP addresses. A **reverse lookup zone** turns IP addresses into names.

I listed the zones on DC1:

```powershell
Get-DnsServerZone
```

![DNS zones on DC1](images/01-dns-zones.png)

| Zone | Purpose |
|---|---|
| `cyberlab.test` | Main forward lookup zone for the domain |
| `_msdcs.cyberlab.test` | Records that help computers find domain controllers |
| `0`, `127`, `255.in-addr.arpa` | Built-in reverse zones |

The forward zone already existed and was stored in Active Directory (`IsDsIntegrated: True`), so I didn't need to create it. There was no reverse zone for the lab network, so I added one.

## 5. DNS records and a web server

I created an **A record** that points `files.cyberlab.test` to DC1.

![Records in the cyberlab.test zone](images/04-dns-records.png)

The name resolved correctly on the server:

```powershell
nslookup files.cyberlab.test 127.0.0.1
```

![nslookup returning 192.168.235.131](images/05-nslookup-files.png)

### Problem: the page wouldn't open

The browser on the PC timed out, even though the DNS record was correct.

![Browser showing ERR_CONNECTION_TIMED_OUT](images/02-browser-timeout.png)

**Cause:** DNS only provides the address. No web server was answering at that address.

**Fix:** I installed the **Web Server (IIS)** role on DC1, and the page then opened from the PC.

## 6. A second website using a CNAME

I added a second site, `intranet.cyberlab.test`, on the same server and IP address:

- a **CNAME record** (alias) pointing `intranet` to `files.cyberlab.test`
- an IIS site with the **host name** `intranet.cyberlab.test`, so that IIS can tell the two sites apart

### Problem 1: "Non-existent domain"

```text
C:\Users\ak>nslookup http://intranet.cyberlab.test
*** win-1q1gjn53il8.cyberlab.test can't find http://intranet.cyberlab.test: Non-existent domain
```

**Cause:** `nslookup` takes only a name. `http://` belongs in a browser and isn't part of a DNS name.

### Problem 2: a name with no address

```text
C:\Users\ak>nslookup intranet.cyberlab.test
Server:  win-1q1gjn53il8.cyberlab.test
Address:  192.168.235.131

Name:    intranet.cyberlab.test
```

The name existed, but no IP address came back. DNS Manager showed why: the alias had an empty **Data** column, so it pointed to nothing.

![The intranet CNAME with no target](images/06-cname-empty-target.png)

**Fix:** I set the alias target to `files.cyberlab.test`. The page opened after I restarted the PC, most likely because that cleared the old cached answer. `ipconfig /flushdns` is the quicker way to clear it.

## 7. Role-based permissions

**Goal:** give the IT Manager the rights the job needs without making the account a Domain Admin.

### Structure

I started from the existing directory and added separate OUs for groups and workstations.

![Active Directory before the new OUs were added](images/07-aduc-tree.png)

| Object | Purpose |
|---|---|
| `Departments` OU | Staff accounts and department groups |
| `Groups` OU | Admin groups, kept outside the area IT can manage |
| `Workstation` OU | Domain PCs, so that policy can target them |
| `IT Admins` group | Holds the IT Manager's admin rights |

Rights are given to the **group**, not directly to the user.

![IT Manager is a member of IT Admins](images/08-it-admins-membership.png)

### Local admin rights through Group Policy

The `IT Admin (local)` GPO adds `IT Admins` to the PC's local **Administrators** group. It's linked only to the `Workstation` OU. Linking it to the whole domain would also apply it to the domain controllers.

![The GPO linked only to the Workstation OU](images/09-gpo-linked-to-workstation.png)

### Delegated user management

I used **Delegate Control** on the `Departments` OU to let `IT Admins`:

- create, delete and manage user accounts
- reset passwords
- create, delete and manage groups, and change their members
- manage Group Policy links

The last right is more than the role needs, so removing it is a good least-privilege improvement.

### Problem: PowerShell wouldn't run as administrator

`whoami /groups` didn't list `IT Admins` or `BUILTIN\Administrators`, even though the group membership was correct in Active Directory.

**Cause:** Windows builds a user's group list at sign-in, so a new membership doesn't apply to a session that's already open.

**Fix:** I refreshed the policy with `gpupdate /force`, restarted the PC and signed in again.

## 8. A second domain controller

A second domain controller keeps a live copy of Active Directory, so the domain can survive the loss of one server.

1. Installed Windows Server on a new VM. I didn't clone DC1, because copying a domain controller can cause identity problems.
2. Gave it its own static IP address, with **DC1 as its DNS server** so it could find the domain.
3. Installed the **Active Directory Domain Services** role.
4. Promoted it using **Add a domain controller to an existing domain**.

The wizard showed a DNS delegation warning. This is expected, because `.test` has no parent DNS zone to update.

![DNS delegation warning during promotion](images/10-dns-delegation-warning.png)

I then checked replication:

```powershell
repadmin /replsummary
```

![Replication summary with 0 failures](images/11-replication-summary.png)

DC2 was receiving data from DC1 with **0 failures out of 5**. This was taken soon after promotion and shows only the DC1 to DC2 direction.

### Failover test: turning off DC1

I shut down DC1 and left DC2 running. On DC2, I could still open the directory and see the `Departments` OU. But a different user couldn't sign in to the PC:

![Sign-in error saying the domain isn't available](images/12-domain-not-available.png)

I ran two checks from the PC. First, a normal lookup (shortened):

```text
nslookup cyberlab.test
Server:  UnKnown
Address:  192.168.235.131
*** Request to UnKnown timed-out
```

Then I asked DC2 directly for the domain controllers (shortened):

```text
nslookup -type=SRV _ldap._tcp.dc._msdcs.cyberlab.test 192.168.235.132
Server:  dc2.cyberlab.test
svr hostname   = dc2.cyberlab.test
svr hostname   = win-1q1gjn53il8.cyberlab.test
```

**Cause:** the PC was using DC1 for DNS, and DC1 was off. DC2 was answering DNS and listed both domain controllers, but the PC wasn't asking it.

**Fix to test next:** point the PC's DNS at DC2 and sign in again. In a company, DHCP would give every PC at least two internal DNS servers.

**Lesson:** a second domain controller only helps if the PCs know how to find it.

## Troubleshooting summary

| Symptom | Cause | Fix |
|---|---|---|
| PC can't join the domain | The account had to change its password first | Use an account without that restriction |
| Browser times out, but DNS resolves | No web server at that address | Install IIS |
| `nslookup` says "Non-existent domain" | `http://` was included in the name | Look up the name only |
| `nslookup` shows a name but no address | The CNAME had no target | Set the target to `files.cyberlab.test` |
| New group rights don't work | The user was already signed in | Refresh policy, restart and sign in again |
| "Your domain isn't available" with DC1 off | The PC was using DC1 for DNS | Give the PC DC2's DNS address (to be tested) |

When a site or service won't open, I now check in this order:

1. **DNS:** does the name return the right IP address?
2. **Network:** can the PC reach that address?
3. **Service:** is anything answering there?
4. **Permissions:** is this user allowed in?

## What I learned

- DNS gives you an address, but it doesn't put a service there.
- Active Directory depends on DNS, because PCs use it to find a domain controller.
- One server can host several websites on one IP address by using host names.
- OUs organise accounts and policy. Security groups give access.
- Giving rights to groups makes access easier to manage and audit.
- Where a GPO is linked matters as much as what it does.
- Replication is continuous. It isn't a one-time copy.

## Next steps

- [ ] Point the PC at DC2 for DNS and repeat the sign-in test with DC1 off
- [ ] Confirm that changes replicate in both directions
- [ ] Use DHCP to give PCs both DNS servers
- [ ] Remove the delegated Group Policy link right
- [ ] Test the department folders over the network as staff and as a manager
- [ ] Configure DNS scavenging and restrict zone transfers
- [ ] Migrate the domain to Windows Server 2022
