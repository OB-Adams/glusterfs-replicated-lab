# Screenshots and evidence

Raw command output and log excerpts from the drills are in [docs/evidence](evidence). The screenshots below are from the running lab. The commands used to produce each one are listed in [screenshots/README.md](../screenshots/README.md).

### Build and verification

![Brick layout on a storage server](../screenshots/01-brick-layout-lvm-xfs-selinux.png)

*Brick layout on a storage server: LVM thin pool and thin volume, XFS mounted at the brick path, and the SELinux label on the brick directory.*

![Trusted pool and replica 3 volume status](../screenshots/02-pool-and-volume-status.png)

*Trusted pool and volume `gv0`: three peers connected, replica 3, three bricks online.*

![Client mount and replicas](../screenshots/03-client-mount-and-replicas.png)

*Client mount of `gv0` and the same files present on every brick.*

### Drill 1: graceful node loss ([details](failure-drills.md#drill-1-graceful-node-loss-and-self-heal))

![Heal backlog during the outage](../screenshots/04-drill1-heal-pending.png)

*`gluster volume heal gv0 info summary` while one node is down: the surviving bricks list entries pending heal and the stopped node is unreachable.*

![Heal backlog after recovery](../screenshots/04-drill1-heal-recovered.png)

*The same command after the node returned: the backlog is repaired by the self-heal daemon without manual commands.*

### Drill 2: hard failure ([details](failure-drills.md#drill-2-hard-failure-and-networkping-timeout))

![Write stall at two ping-timeout settings](../screenshots/05-drill2-write-stall-latency.png)

*Longest write in each run against normal write times, at the default `network.ping-timeout` and at a shorter value. Exact figures from the original runs are in [drill2-write-latency.txt](evidence/drill2-write-latency.txt).*

### Drill 3: quorum loss ([details](failure-drills.md#drill-3-quorum-loss))

![Client log when quorum is lost](../screenshots/06-drill3-client-quorum-lost-log.png)

*Client mount log: the quorum-not-met message, then lookups failing with `Transport endpoint is not connected`.*

### Drill 4: split-brain ([details](failure-drills.md#drill-4-split-brain-creation-and-resolution))

![Input/output error on a split-brain file](../screenshots/07-drill4-split-brain-eio.png)

*Reading the split-brain file from a fresh mount returns `Input/output error`.*

![Conflicting replication attributes](../screenshots/07-drill4-split-brain-xattrs.png)

*`getfattr` output from the bricks showing the conflicting `trusted.afr.gv0-client-N` blame attributes.*

![Split-brain resolution with CLI policies](../screenshots/08-drill4-source-brick-resolution.png)

*The `bigger-file` and `latest-mtime` policies refusing, then `source-brick` healing the file.*

### Drill 5: brick rebuild ([details](brick-replacement.md))

![The rebuilt brick before it is re-admitted](../screenshots/09-drill5-brick-rebuilt-empty.png)

*Rebuilding the brick on `gluster3`: a new thin volume, XFS, the mount, the SELinux relabel, and an empty `vol` directory holding nothing but `.` and `..`.*

![Heal progress after heal full](../screenshots/10-drill5-heal-progress.png)

*`heal full`, then `heal info summary` with entries pending on the two source bricks and none on the rebuilt one, then the same command reporting zero everywhere.*

![Digests compared across the three servers](../screenshots/11-drill5-digests-match.png)

*Both directories compared on `gluster1`, `gluster2` and `gluster3` after the rebuild: 151 files and 100 files, each with the same digest on every server.*

![Gluster command log and self-heal daemon log](../screenshots/12-drill5-reset-brick-logs.png)

*Gluster's own logs on `gluster3`: the `reset-brick` start and commit and the `heal full` command, and the full sweep on the rebuilt brick.*

### Drill 6: brick moved to a new disk ([details](brick-replacement.md#2b-move-to-a-new-disk-with-replace-brick))

![The new brick before replace-brick](../screenshots/13-drill6-new-brick-ready.png)

*The new brick on `gluster3`'s second disk: XFS on `vg_gluster2/brick2` mounted at `/data/glusterfs/brick2`, and an empty `vol` directory with the `glusterd_brick_t` label and no Gluster attributes.*

![replace-brick commit and the new brick path](../screenshots/14-drill6-replace-brick-commit.png)

*`replace-brick ... commit force` succeeding, `Brick3` now on `/data/glusterfs/brick2/vol` and already online, and the commit recorded in Gluster's command history.*

![Self-heal daemon log after replace-brick](../screenshots/15-drill6-heal-from-shd-log.png)

*The self-heal daemon log on `gluster1`: the new brick attaching 20 ms after the commit shown above, and the heal of the root directory starting by itself a tenth of a second later.*

![Digests compared across the three servers](../screenshots/16-drill6-digests-match.png)

*All four test directories compared on `gluster1`, `gluster2` and `gluster3` after the move, with the same counts and digests on every server.*

### Drill 7: expansion to 2 x 3 and rebalance ([details](expansion.md))

![add-brick refusing the old brick](../screenshots/17-drill7-old-brick-refused.png)

*`gluster3`'s old brick still carries `gv0`'s volume ID, so `add-brick` refuses it: `already part of a volume`.*

![The volume expanded to 2 x 3](../screenshots/18-drill7-volume-expanded.png)

*After the old brick is wiped, `add-brick` succeeds and `gv0` becomes `Distributed-Replicate`, `2 x 3 = 6`, with Brick4 to Brick6 forming the second set.*

![Layouts and file counts before the rebalance](../screenshots/19-drill7-layout-before-rebalance.png)

*Before any rebalance: the existing `drill7` gives set 2 an all-zero range and all 350 files are on set 1, while `drill7-newdir`, created after the expansion, is split in half with 45 and 55 files.*

![First rebalance with skipped files](../screenshots/20-drill7-rebalance-skipped.png)

*The first rebalance reports `completed` with 0 failures, but 105, 108 and 107 files skipped.*

![Layouts after the first rebalance](../screenshots/21-drill7-layout-after-rebalance.png)

*After the first rebalance, `drill7`'s layout is split and carries commit hash `570942e4`, yet all 350 files are still on set 1.*

![The skip reason and a link file](../screenshots/22-drill7-skip-and-link-file.png)

*The rebalance log's free-space skip for `drill7/f3.bin`, and the zero-byte `---------T` link file left on set 2, pointing to `gv0-replicate-0`.*

![Forced rebalance completed](../screenshots/23-drill7-rebalance-force-completed.png)

*`rebalance start force`: 105, 127 and 107 files moved, 0 skipped, 0 failures.*

![Layouts and file counts after the forced rebalance](../screenshots/24-drill7-layout-after-force.png)

*After the forced rebalance: commit hash `57096e02`, `drill7` at 177 and 173 files per set, and no link files left.*

![File placement seen from the client](../screenshots/25-drill7-client-placement.png)

*From the client, `pathinfo` places `f3.bin` on set 2 and `f1.bin` on set 1, each with its three bricks, and `df` reports 16G.*

![Per-set digests on the three servers](../screenshots/26-drill7-set-digests.png)

*`drill7` per set on all three servers: set 1 holds 177 files and set 2 holds 173, and each set's digest is identical on every server.*

### Drill 8: access control and TLS ([details](security.md))

![Mount refused by auth.allow](../screenshots/27-drill8-auth-allow-refused.png)

*With the client's address removed from `auth.allow`, the bricks refuse its mount: `Authentication failed`, then `AUTH_FAILED`.*

![The lab CA and certificates](../screenshots/28-drill8-certificates.png)

*Five certificates verify against the lab CA; the self-signed `rogue` certificate fails. Subjects and issuers show who signed each.*

![TLS enabled on the volume](../screenshots/29-drill8-tls-enabled.png)

*`client.ssl` and `server.ssl` on, the two allow lists (addresses redacted), the certificate files and `secure-access` in place, and six bricks and three self-heal daemons online.*

![TLS on the management and brick ports](../screenshots/30-drill8-tls-on-the-wire.png)

*`openssl s_client` from the client: `glusterd` on 24007 and a brick port both present `gluster1`'s certificate, issued by the lab CA, and it verifies.*

![Mount without a certificate](../screenshots/31-drill8-no-certificate-refused.png)

*With no certificate, the client cannot start TLS and fails to fetch the volume file.*

![Mount with a self-signed certificate](../screenshots/32-drill8-rogue-certificate-refused.png)

*A self-signed certificate claiming to be `gluster4` is rejected at the handshake: `alert unknown ca`.*

![Mount with a certificate for the wrong name](../screenshots/33-drill8-wrong-cn-refused.png)

*A lab-signed certificate for `intruder` passes TLS, then every brick refuses it: `Authentication failed`.*

![Mount with the real certificate](../screenshots/34-drill8-valid-mount.png)

*With its own certificate the client mounts over TLS, writes a file, and the `drill7` digest is unchanged.*

### Drill 9: monitoring and alerts ([details](monitoring.md))

![Gluster metrics served by an exporter](../screenshots/35-drill9-gluster-metrics.png)

*The `gluster_` metrics served by `gluster1`'s `node_exporter`: six bricks up, heal and split-brain counts at 0, peers connected.*

![Prometheus targets](../screenshots/36-drill9-prometheus-targets.png)

*Prometheus scraping the three servers, all `UP`.*

![Alert rules loaded](../screenshots/37-drill9-alert-rules.png)

*The five Gluster alert rules loaded, all inactive.*

![Dashboard before the incident](../screenshots/38-drill9-dashboard-healthy.png)

*The provisioned Grafana dashboard before the crash: 6 bricks online, nothing pending, no alerts.*

![A brick process killed](../screenshots/39-drill9-brick-killed.png)

*`gluster3`'s set 2 brick process killed with `kill -9`, and `volume status` showing it offline.*

![Both alerts firing](../screenshots/40-drill9-alerts-firing.png)

*Prometheus with `GlusterBrickDown` firing for the crashed brick and `GlusterHealBacklog` firing for the two surviving copies in its set.*

![Dashboard during an outage](../screenshots/41-drill9-dashboard-incident.png)

*The dashboard during the second crash: 5 bricks online, the brick row red, the backlog rising, three alerts firing. The first outage is visible earlier on the time axis.*

![Brick recovered](../screenshots/42-drill9-brick-recovered.png)

*After `volume start gv0 force`, the brick is online again and every heal count is 0.*

![Dashboard after recovery](../screenshots/43-drill9-dashboard-recovered.png)

*After recovery: 6 bricks online, nothing pending, no alerts, and both outages and their heal backlogs visible on the time axis.*

![Set 2 copies compared](../screenshots/44-drill9-set-digests.png)

*The set 2 copies of `drill9` on all three servers, including the brick that crashed: 149 files with the same digest.*

### Benchmark baseline ([details](benchmark.md))

![Direct I/O through the mount](../screenshots/45-bench-direct-io-check.png)

*A 64 MiB `O_DIRECT` write through the FUSE mount completing with `err= 0`, confirming the mount accepts direct I/O before the benchmark.*

![Raw filesystem run](../screenshots/46-bench-raw-run.png)

*The raw XFS baseline on `gluster1`: six profiles, three runs each. The text after `run N of 3` is the end of fio's last status line from the previous run.*

![Gluster run](../screenshots/47-bench-gluster-run.png)

*The same profiles through the Gluster client on `gluster4`.*

![Benchmark summary](../screenshots/48-bench-results.png)

*The median of each profile for both targets, and Gluster as a percentage of the raw filesystem.*

### Removing Gluster ([details](teardown.md))

![Teardown completed](../screenshots/49-teardown-run.png)

*`ansible-playbook teardown.yml` removing Gluster from all four VMs and wiping the data disks for the CephFS phase: `failed=0` and `unreachable=0` on every host.*

