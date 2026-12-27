# Active Directory and DNS Home Lab

A hands-on Windows Server lab covering DNS, IIS, role-based permissions, Group Policy and domain controller replication. It includes the faults I hit along the way and how I fixed them.

> This is an isolated practice lab on private IP addresses. Windows Server 2012 is out of support and shouldn't be used in production.

## Contents

1. [Lab setup](#lab-setup)
2. [DNS zones](#1-dns-zones)
3. [DNS records and a web server](#2-dns-records-and-a-web-server)
4. [A second website using a CNAME](#3-a-second-website-using-a-cname)
5. [Role-based permissions](#4-role-based-permissions)
6. [A second domain controller](#5-a-second-domain-controller)
7. [Troubleshooting summary](#troubleshooting-summary)
8. [What I learned](#what-i-learned)
9. [Next steps](#next-steps)

## Lab setup

The lab runs in VMware, and all machines share one virtual network (`192.168.235.0/24`).

| Machine | Role | IP address |
|---|---|---|
| `WIN-1Q1GJN53IL8` (DC1) | Domain controller, DNS, IIS | `192.168.235.131` |
| `DC2` | Second domain controller | Static, same subnet |
| `DESKTOP-CLHJ1HA` | Domain-joined Windows PC | `192.168.235.111` |

- **Domain:** `cyberlab.test`. The `.test` ending is reserved for testing, so it can't clash with a real internet domain.
- **Test user:** `ak`, the IT Manager account.

![IP configuration and signed-in user on the client PC](images/03-client-ipconfig.png)

## 1. DNS zones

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

## 2. DNS records and a web server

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

## 3. A second website using a CNAME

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

## 4. Role-based permissions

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

## 5. A second domain controller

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

## Troubleshooting summary

| Symptom | Cause | Fix |
|---|---|---|
| Browser times out, but DNS resolves | No web server at that address | Install IIS |
| `nslookup` says "Non-existent domain" | `http://` was included in the name | Look up the name only |
| `nslookup` shows a name but no address | The CNAME had no target | Set the target to `files.cyberlab.test` |
| New group rights don't work | The user was already signed in | Refresh policy, restart and sign in again |

When a site or service won't open, I now check in this order:

1. **DNS:** does the name return the right IP address?
2. **Network:** can the PC reach that address?
3. **Service:** is anything answering there?
4. **Permissions:** is this user allowed in?

## What I learned

- DNS gives you an address, but it doesn't put a service there.
- Active Directory depends on DNS, because PCs use it to find a domain controller.
- One server can host several websites on one IP address by using host names.
- Giving rights to groups makes access easier to manage and audit.
- Where a GPO is linked matters as much as what it does.
- Replication is continuous. It isn't a one-time copy.

## Next steps

- [ ] Confirm that users appear on DC2, and that changes replicate in both directions
- [ ] Shut down DC1 and test whether DC2 can handle DNS and sign-ins
- [ ] Remove the delegated Group Policy link right
- [ ] Build an SMB file share with share and NTFS permissions
- [ ] Configure DNS scavenging and restrict zone transfers
- [ ] Migrate the domain to Windows Server 2022
