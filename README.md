# Active Directory and DNS Home Lab

A hands-on Windows Server lab, built from an empty server. It covers Active Directory, folder permissions, DNS, IIS, Group Policy, domain controller replication, file syncing with DFS and a failover cluster. It includes the faults I hit along the way and how I fixed them.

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
- [9. More websites with their own A records](#9-more-websites-with-their-own-a-records)
- [10. Syncing website files with DFS Replication](#10-syncing-website-files-with-dfs-replication)
- [11. Two A records for one website](#11-two-a-records-for-one-website)
- [12. Failover cluster for a file server](#12-failover-cluster-for-a-file-server)
- [Troubleshooting summary](#troubleshooting-summary)
- [What I learned](#what-i-learned)
- [Next steps](#next-steps)

## Lab setup

The lab runs in VMware, and all machines share one virtual network (`192.168.235.0/24`). The cluster nodes also have a private network of their own (`10.10.10.0/24`).

| Machine | Role | IP address |
|---|---|---|
| `WIN-1Q1GJN53IL8` (DC1) | Domain controller, DNS, IIS | `192.168.235.131` |
| `DC2` | Second domain controller, DNS, IIS | `192.168.235.132` |
| `DESKTOP-CLHJ1HA` | Domain-joined Windows 10 PC | `192.168.235.111` |
| `NODE1` | Failover cluster node | `192.168.235.21`, `10.10.10.1` |
| `NODE2` | Failover cluster node | `192.168.235.22`, `10.10.10.2` |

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

## 9. More websites with their own A records

I added HR and Finance websites to IIS on DC1. Each one has its own folder in `C:\inetpub`, its own host name and its own **A record** in DNS.

An A record points a name to an IP address. A CNAME, like the one I used for `intranet`, points a name to another name.

### Problem: 403 Forbidden on both sites

![403 error on hr.cyberlab.test](images/13-iis-403.png)

The message says "Access is denied", but a 403 from IIS can also mean that it found the site's folder and no page it could show. The error did prove that DNS and IIS were both working, because the server answered.

**Fix:** I checked the page file names and the site paths in IIS, and both sites then opened.

### Problem: DC2 didn't know the new name

With DC1 turned off, I asked DC2 for the `hr` record:

![DC2 reports a non-existent domain](images/14-record-missing-on-dc2.png)

**Likely cause:** the new record hadn't replicated to DC2 before DC1 went off.

Once it had replicated, DC2 returned the right address:

![DC2 returns the hr record](images/15-record-synced-to-dc2.png)

**Lesson:** before shutting down a domain controller, check that its latest changes have replicated.

I tested this again with a record called `synctest`, which I created on DC1. With DC1 off, DC2 could still answer for it:

```text
nslookup synctest.cyberlab.test 192.168.235.132
Server:  dc2.cyberlab.test
Name:    synctest.cyberlab.test
Address:  192.168.235.131
```

## 10. Syncing website files with DFS Replication

I installed IIS on DC2 so that it could host the same websites, but the sites from DC1 weren't there:

![IIS on DC2 with only the default site](images/16-dc2-iis-without-sites.png)

Active Directory replication doesn't copy websites or ordinary folders. Each part needs its own method:

| What | How it's kept in sync |
|---|---|
| Users, groups and DNS zones stored in AD | AD replication |
| Group Policy | AD and SYSVOL replication |
| Website files | DFS Replication |
| IIS sites and settings | Added on each server |

I used **DFS Replication** for the website folders:

1. Installed the DFS Replication role.
2. Created one replication group containing both servers. The settings are shared through Active Directory, so it only has to be created once.
3. Chose **DC1 as the primary member**, because it already had the files. The primary member's files win during the first sync.
4. Added the website folders.

The folders then appeared on DC2, and I added the matching sites in IIS there.

DFS Replication isn't a backup, because deletions are copied too.

## 11. Two A records for one website

The files and DNS records were now on DC2, but the websites still didn't open with DC1 off.

**Cause:** the A records pointed only to DC1. Replication copies a record exactly as it is, so DC2 was giving out the address of a server that was off.

**Fix:** I added a second A record for each site, pointing to DC2.

![Two A records each for fin and hr](images/17-two-a-records.png)

This is called **DNS round robin**. DNS gives the PC both addresses, and the browser can usually try the second one if the first doesn't answer.

Its weakness is that DNS doesn't check whether a server is running, so it keeps giving out the address of a dead one. A load balancer or a cluster with a shared IP address solves that.

For a website to stay available when one server fails, it needs:

1. the site and its files on **both servers**
2. an **A record for each server**, or one shared IP address
3. **both DNS servers** in the PC's network settings

## 12. Failover cluster for a file server

Round robin keeps giving out the address of a dead server. A **failover cluster** solves that with one name and one IP address that move to a working server.

| Machine or name | Role | IP address |
|---|---|---|
| `NODE1` | Cluster node | `192.168.235.21` |
| `NODE2` | Cluster node | `192.168.235.22` |
| `CLUSTER1` | The cluster itself | `192.168.235.23` |
| `CLUSTERFS` | Clustered file server | `192.168.235.24` |
| DC1 | Provides the shared disks over iSCSI | `192.168.235.131` |

### Building the nodes

To save disk space, I installed Windows once on a base VM and made both nodes from it as **linked clones**. A linked clone stores only its own changes.

Before cloning, I ran **Sysprep** with **Generalize** on the base. It removes the machine's unique identity, so each clone creates its own. Without it, both nodes would start with the same one.

I then gave each node a name and a static IP address, with DC1 for DNS, and joined both to the domain as member servers.

### Shared disks

Both nodes need to reach the same storage, so I installed **iSCSI Target Server** on DC1 and created two disks:

| Disk | Size | Purpose |
|---|---|---|
| `Witness` | 1 GB | Adds a third vote, so that one surviving node still has a majority |
| `Data` | 10 GB | Holds the shared files |

Both nodes connected with the built-in **iSCSI Initiator**. I formatted the disks on NODE1 only and left them offline on NODE2, because two servers writing to the same NTFS disk without a cluster can corrupt it.

![Witness and Data disks online on NODE1](images/18-shared-disks-node1.png)

The same disks had different numbers on each node. That's normal, because each server numbers its own disks.

### Problem: cluster validation failed

I installed **Failover Clustering** on both nodes and ran the validation wizard before creating anything. **Validate Network Communication** failed:

![Validation report showing UDP 3343 failing from NODE1 to NODE2](images/19-validation-udp-failed.png)

UDP port 3343 carries the cluster's heartbeat. It worked from NODE2 to NODE1, but not from NODE1 to NODE2. I checked one thing at a time:

| Check | Result |
|---|---|
| Ping in both directions | Worked, so the network path was fine |
| Network profile | `DomainAuthenticated` on both nodes |
| Failover Clusters firewall rules | Enabled, and the same on both nodes |
| Inbound block rules | None found |

**Fix:** I restarted NODE2 without changing any settings, and the test then passed in both directions.

![Validation report showing success in both directions](images/20-validation-udp-passed.png)

**Likely cause:** something on NODE2 hadn't fully loaded after the feature was installed. I didn't prove this. The remaining warning was about each node having only one network connection, so I [added a second one](#adding-a-second-network-for-the-cluster) later.

### Creating the cluster

I created `CLUSTER1` with both nodes and both disks. Each node has one vote, and the 1 GB disk was set as the witness.

![Both nodes up with one vote each](images/21-cluster-nodes-up.png)

![Both cluster disks online, with the witness in quorum](images/22-cluster-disks.png)

### Adding the file server

I added the **File Server** role to the cluster as `CLUSTERFS`, using the 10 GB disk, and created a share called `Shared`. Users open `\\CLUSTERFS\Shared` and don't need to know which node is running it.

At first, the share wizard closed by itself, and Server Manager warned about incomplete communication with the cluster. The wizard opened normally when I tried again later. I didn't confirm the cause.

### Testing failover

I ran this on DC1 to check a file on the share every second:

```powershell
while ($true) { "$(Get-Date -Format T)  $(Test-Path \\CLUSTERFS\Shared\test.txt)"; Start-Sleep 1 }
```

It returned `False` before I had moved anything. Listing the folder showed why:

![The file is really named test.txt.txt](images/23-hidden-file-extension.png)

**Cause:** Windows hides file extensions by default, so the file I had named `test.txt` was really `test.txt.txt`. The share was working all along.

**Fix:** I renamed the file. I then ran two tests:

1. **Planned move:** I moved `CLUSTERFS` to the other node in Failover Cluster Manager.
2. **Sudden failure:** I powered off the node that owned `CLUSTERFS`, without shutting Windows down. The other node took over.

### Adding a second network for the cluster

Each node had only one network connection, so the heartbeat shared it with users and the iSCSI disks. I added a second network adapter to both nodes, on a separate IP range:

| Network | NODE1 | NODE2 | Used for |
|---|---|---|---|
| `Client` | `192.168.235.21` | `192.168.235.22` | Users, domain, iSCSI and cluster traffic |
| `Heartbeat` | `10.10.10.1` | `10.10.10.2` | Cluster traffic only |

1. I worked on one node at a time. I paused it and drained its roles, so the other node could run the file server.
2. In VMware, I connected the new adapters to the same **LAN segment**, which works like a private switch for these two VMs.
3. I left the gateway and DNS empty, because this network only connects the two nodes. I also turned off DNS registration for it.
4. In Failover Cluster Manager, I allowed cluster traffic on both networks, but client connections only on `Client`.

The nodes could ping each other over the new network in both directions. Cluster traffic is allowed on both networks, so the heartbeat should have another path if one fails. I haven't tested that by disconnecting one yet.

### Limits of this setup

DC1 holds both shared disks, so the cluster stops if DC1 fails. A cluster also isn't a backup, because a deleted file is gone on both nodes.

## Troubleshooting summary

| Symptom | Cause | Fix |
|---|---|---|
| PC can't join the domain | The account had to change its password first | Use an account without that restriction |
| Browser times out, but DNS resolves | No web server at that address | Install IIS |
| `nslookup` says "Non-existent domain" | `http://` was included in the name | Look up the name only |
| `nslookup` shows a name but no address | The CNAME had no target | Set the target to `files.cyberlab.test` |
| New group rights don't work | The user was already signed in | Refresh policy, restart and sign in again |
| "Your domain isn't available" with DC1 off | The PC was using DC1 for DNS | Give the PC DC2's DNS address (to be tested) |
| 403 Forbidden on a new site | IIS answered, but had no page it could show | Check the page file name and the site's path |
| A new record is missing on the other DC | It probably hadn't replicated yet | Keep both servers on and check replication |
| Name resolves, but the site is down with DC1 off | The A record pointed only to DC1 | Add an A record for DC2 |
| Cluster validation fails on UDP 3343 in one direction | Not proven, probably NODE2 not fully loaded after the feature install | Restart NODE2 and test again |
| `Test-Path` says `False`, but the share opens | The file was really `test.txt.txt` | Rename it and show file extensions |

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
- A second domain controller protects sign-ins and DNS, not websites or shared folders.
- DNS doesn't know whether a server is running. It only gives out the address in the record.
- A failover cluster moves the name, IP address and disk together to a working server.
- A witness gives a two-node cluster a third vote, so one node can fail without stopping it.
- Ping working doesn't prove that a particular port works.

## Next steps

- [ ] Point the PC at DC2 for DNS and repeat the sign-in test with DC1 off
- [ ] Turn off each server in turn and confirm that both websites stay available
- [ ] Confirm that changes replicate in both directions
- [ ] Use DHCP to give PCs both DNS servers
- [ ] Remove the delegated Group Policy link right
- [ ] Test the department folders over the network as staff and as a manager
- [ ] Configure DNS scavenging and restrict zone transfers
- [ ] Measure how long the share is unavailable in a planned move and in a crash
- [ ] Disconnect each cluster network in turn and check what moves
- [ ] Set up backup and test a restore
- [ ] Migrate the domain to Windows Server 2022
