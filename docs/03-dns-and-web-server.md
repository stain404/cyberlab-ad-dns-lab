# DNS and the first websites

## DNS zones

A **forward lookup zone** turns names into IP addresses. A **reverse lookup zone** turns IP addresses into names.

I listed the zones on DC1:

```powershell
Get-DnsServerZone
```

![DNS zones on DC1](../images/01-dns-zones.png)

| Zone | Purpose |
|---|---|
| `cyberlab.test` | Main forward lookup zone for the domain |
| `_msdcs.cyberlab.test` | Records that help computers find domain controllers |
| `0`, `127`, `255.in-addr.arpa` | Built-in reverse zones |

The forward zone already existed and was stored in Active Directory (`IsDsIntegrated: True`), so I didn't need to create it. There was no reverse zone for the lab network, so I added one.

## DNS records and a web server

I created an **A record** that points `files.cyberlab.test` to DC1.

![Records in the cyberlab.test zone](../images/04-dns-records.png)

The name resolved correctly on the server:

```powershell
nslookup files.cyberlab.test 127.0.0.1
```

![nslookup returning 192.168.235.131](../images/05-nslookup-files.png)

### Problem: the page wouldn't open

The browser on the PC timed out, even though the DNS record was correct.

![Browser showing ERR_CONNECTION_TIMED_OUT](../images/02-browser-timeout.png)

**Cause:** DNS only provides the address. No web server was answering at that address.

**Fix:** I installed the **Web Server (IIS)** role on DC1, and the page then opened from the PC.

## A second website using a CNAME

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

![The intranet CNAME with no target](../images/06-cname-empty-target.png)

**Fix:** I set the alias target to `files.cyberlab.test`. The page opened after I restarted the PC, most likely because that cleared the old cached answer. `ipconfig /flushdns` is the quicker way to clear it.

---

[← Department folders and NTFS permissions](02-folder-permissions.md) | [All parts](../README.md#parts) | [Role-based permissions →](04-role-based-permissions.md)
