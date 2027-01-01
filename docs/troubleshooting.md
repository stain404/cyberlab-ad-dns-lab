# Troubleshooting summary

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

---

[← Failover cluster for a file server](07-failover-cluster.md) | [All parts](../README.md#parts)
