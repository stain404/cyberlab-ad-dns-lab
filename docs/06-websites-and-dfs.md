# More websites and DFS Replication

## More websites with their own A records

I added HR and Finance websites to IIS on DC1. Each one has its own folder in `C:\inetpub`, its own host name and its own **A record** in DNS.

An A record points a name to an IP address. A CNAME, like the one I used for `intranet`, points a name to another name.

### Problem: 403 Forbidden on both sites

![403 error on hr.cyberlab.test](../images/13-iis-403.png)

The message says "Access is denied", but a 403 from IIS can also mean that it found the site's folder and no page it could show. The error did prove that DNS and IIS were both working, because the server answered.

**Fix:** I checked the page file names and the site paths in IIS, and both sites then opened.

### Problem: DC2 didn't know the new name

With DC1 turned off, I asked DC2 for the `hr` record:

![DC2 reports a non-existent domain](../images/14-record-missing-on-dc2.png)

**Likely cause:** the new record hadn't replicated to DC2 before DC1 went off.

Once it had replicated, DC2 returned the right address:

![DC2 returns the hr record](../images/15-record-synced-to-dc2.png)

**Lesson:** before shutting down a domain controller, check that its latest changes have replicated.

I tested this again with a record called `synctest`, which I created on DC1. With DC1 off, DC2 could still answer for it:

```text
nslookup synctest.cyberlab.test 192.168.235.132
Server:  dc2.cyberlab.test
Name:    synctest.cyberlab.test
Address:  192.168.235.131
```

## Syncing website files with DFS Replication

I installed IIS on DC2 so that it could host the same websites, but the sites from DC1 weren't there:

![IIS on DC2 with only the default site](../images/16-dc2-iis-without-sites.png)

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

## Two A records for one website

The files and DNS records were now on DC2, but the websites still didn't open with DC1 off.

**Cause:** the A records pointed only to DC1. Replication copies a record exactly as it is, so DC2 was giving out the address of a server that was off.

**Fix:** I added a second A record for each site, pointing to DC2.

![Two A records each for fin and hr](../images/17-two-a-records.png)

This is called **DNS round robin**. DNS gives the PC both addresses, and the browser can usually try the second one if the first doesn't answer.

Its weakness is that DNS doesn't check whether a server is running, so it keeps giving out the address of a dead one. A load balancer or a cluster with a shared IP address solves that.

For a website to stay available when one server fails, it needs:

1. the site and its files on **both servers**
2. an **A record for each server**, or one shared IP address
3. **both DNS servers** in the PC's network settings

---

[← A second domain controller](05-second-domain-controller.md) | [All parts](../README.md#parts) | [Failover cluster for a file server →](07-failover-cluster.md)
