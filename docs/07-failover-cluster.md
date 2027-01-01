# Failover cluster for a file server

Round robin keeps giving out the address of a dead server. A **failover cluster** solves that with one name and one IP address that move to a working server.

| Machine or name | Role | IP address |
|---|---|---|
| `NODE1` | Cluster node | `192.168.235.21` |
| `NODE2` | Cluster node | `192.168.235.22` |
| `CLUSTER1` | The cluster itself | `192.168.235.23` |
| `CLUSTERFS` | Clustered file server | `192.168.235.24` |
| DC1 | Provides the shared disks over iSCSI | `192.168.235.131` |

## Building the nodes

To save disk space, I installed Windows once on a base VM and made both nodes from it as **linked clones**. A linked clone stores only its own changes.

Before cloning, I ran **Sysprep** with **Generalize** on the base. It removes the machine's unique identity, so each clone creates its own. Without it, both nodes would start with the same one.

I then gave each node a name and a static IP address, with DC1 for DNS, and joined both to the domain as member servers.

## Shared disks

Both nodes need to reach the same storage, so I installed **iSCSI Target Server** on DC1 and created two disks:

| Disk | Size | Purpose |
|---|---|---|
| `Witness` | 1 GB | Adds a third vote, so that one surviving node still has a majority |
| `Data` | 10 GB | Holds the shared files |

Both nodes connected with the built-in **iSCSI Initiator**. I formatted the disks on NODE1 only and left them offline on NODE2, because two servers writing to the same NTFS disk without a cluster can corrupt it.

![Witness and Data disks online on NODE1](../images/18-shared-disks-node1.png)

The same disks had different numbers on each node. That's normal, because each server numbers its own disks.

## Problem: cluster validation failed

I installed **Failover Clustering** on both nodes and ran the validation wizard before creating anything. **Validate Network Communication** failed:

![Validation report showing UDP 3343 failing from NODE1 to NODE2](../images/19-validation-udp-failed.png)

UDP port 3343 carries the cluster's heartbeat. It worked from NODE2 to NODE1, but not from NODE1 to NODE2. I checked one thing at a time:

| Check | Result |
|---|---|
| Ping in both directions | Worked, so the network path was fine |
| Network profile | `DomainAuthenticated` on both nodes |
| Failover Clusters firewall rules | Enabled, and the same on both nodes |
| Inbound block rules | None found |

**Fix:** I restarted NODE2 without changing any settings, and the test then passed in both directions.

![Validation report showing success in both directions](../images/20-validation-udp-passed.png)

**Likely cause:** something on NODE2 hadn't fully loaded after the feature was installed. I didn't prove this. The remaining warning was about each node having only one network connection, so I [added a second one](#adding-a-second-network-for-the-cluster) later.

## Creating the cluster

I created `CLUSTER1` with both nodes and both disks. Each node has one vote, and the 1 GB disk was set as the witness.

![Both nodes up with one vote each](../images/21-cluster-nodes-up.png)

![Both cluster disks online, with the witness in quorum](../images/22-cluster-disks.png)

## Adding the file server

I added the **File Server** role to the cluster as `CLUSTERFS`, using the 10 GB disk, and created a share called `Shared`. Users open `\\CLUSTERFS\Shared` and don't need to know which node is running it.

At first, the share wizard closed by itself, and Server Manager warned about incomplete communication with the cluster. The wizard opened normally when I tried again later. I didn't confirm the cause.

## Testing failover

I ran this on DC1 to check a file on the share every second:

```powershell
while ($true) { "$(Get-Date -Format T)  $(Test-Path \\CLUSTERFS\Shared\test.txt)"; Start-Sleep 1 }
```

It returned `False` before I had moved anything. Listing the folder showed why:

![The file is really named test.txt.txt](../images/23-hidden-file-extension.png)

**Cause:** Windows hides file extensions by default, so the file I had named `test.txt` was really `test.txt.txt`. The share was working all along.

**Fix:** I renamed the file. I then ran two tests:

1. **Planned move:** I moved `CLUSTERFS` to the other node in Failover Cluster Manager.
2. **Sudden failure:** I powered off the node that owned `CLUSTERFS`, without shutting Windows down. The other node took over.

## Adding a second network for the cluster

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

## Limits of this setup

DC1 holds both shared disks, so the cluster stops if DC1 fails. A cluster also isn't a backup, because a deleted file is gone on both nodes.

---

[← More websites and DFS Replication](06-websites-and-dfs.md) | [All parts](../README.md#parts) | [Troubleshooting summary →](troubleshooting.md)
