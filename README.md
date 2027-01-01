# Active Directory and DNS Home Lab

A hands-on Windows Server lab, built from an empty server. It covers Active Directory, folder permissions, DNS, IIS, Group Policy, domain controller replication, file syncing with DFS and a failover cluster. It includes the faults I hit along the way and how I fixed them.

> This is an isolated practice lab on private IP addresses. Windows Server 2012 is out of support and shouldn't be used in production.

## Parts

Each part has its own page, in the order I built the lab.

| Part | What it covers |
|---|---|
| [1. Active Directory and joining a PC](docs/01-active-directory.md) | First domain controller, users, OUs and groups, and a domain-joined PC |
| [2. Department folders and NTFS permissions](docs/02-folder-permissions.md) | Giving each department access to its own folder |
| [3. DNS and the first websites](docs/03-dns-and-web-server.md) | DNS zones, A and CNAME records, and IIS |
| [4. Role-based permissions](docs/04-role-based-permissions.md) | Group Policy and delegated user management |
| [5. A second domain controller](docs/05-second-domain-controller.md) | Replication, and a sign-in test with DC1 off |
| [6. More websites and DFS Replication](docs/06-websites-and-dfs.md) | Syncing website files, and DNS round robin |
| [7. Failover cluster for a file server](docs/07-failover-cluster.md) | Shared iSCSI disks, a two-node cluster and failover tests |
| [Troubleshooting summary](docs/troubleshooting.md) | The faults I hit, with causes and fixes |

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
