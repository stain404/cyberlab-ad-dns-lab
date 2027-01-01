# A second domain controller

A second domain controller keeps a live copy of Active Directory, so the domain can survive the loss of one server.

1. Installed Windows Server on a new VM. I didn't clone DC1, because copying a domain controller can cause identity problems.
2. Gave it its own static IP address, with **DC1 as its DNS server** so it could find the domain.
3. Installed the **Active Directory Domain Services** role.
4. Promoted it using **Add a domain controller to an existing domain**.

The wizard showed a DNS delegation warning. This is expected, because `.test` has no parent DNS zone to update.

![DNS delegation warning during promotion](../images/10-dns-delegation-warning.png)

I then checked replication:

```powershell
repadmin /replsummary
```

![Replication summary with 0 failures](../images/11-replication-summary.png)

DC2 was receiving data from DC1 with **0 failures out of 5**. This was taken soon after promotion and shows only the DC1 to DC2 direction.

## Failover test: turning off DC1

I shut down DC1 and left DC2 running. On DC2, I could still open the directory and see the `Departments` OU. But a different user couldn't sign in to the PC:

![Sign-in error saying the domain isn't available](../images/12-domain-not-available.png)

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

---

[← Role-based permissions](04-role-based-permissions.md) | [All parts](../README.md#parts) | [More websites and DFS Replication →](06-websites-and-dfs.md)
