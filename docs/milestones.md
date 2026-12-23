# Milestones

Status values: Planned, In progress, Blocked, Implemented (runtime acceptance outstanding), Complete. A milestone is marked Complete only when its acceptance criteria were actually met in the lab.

| # | Milestone | Status |
|---|---|---|
| 1 | Replicated cluster and failure drills | Complete |
| 2 | Brick replacement, expansion and rebalance | Complete |
| 3 | Security and monitoring | Complete |
| 4 | Benchmark baseline | Complete |
| 5 | Ansible automation | Implemented; runtime acceptance outstanding |
| 6 | Handover to the CephFS lab | Complete |

## Milestone 1: replicated cluster and failure drills

**Goal.** A working replica 3 GlusterFS volume built by hand, with its failure behaviour observed and documented.

**Changes.** Four VMs, LVM thin and XFS bricks, trusted pool, volume `gv0`, FUSE client, four failure drills, helper scripts, documentation.

**Concepts covered.** Bricks and volumes, glusterd versus brick processes, client-side replication (AFR), client and server quorum, self-heal and the index of pending entries, `network.ping-timeout`, split-brain and its resolution policies.

**Acceptance criteria and result.**

| Criterion | Result |
|---|---|
| Three peers connected, `gv0` started with three bricks online | Met, reported by the author |
| Client mounts the volume and files appear identically on all bricks | Met, reported by the author |
| Node loss during writes is survived and healed automatically | Met, output in `docs/evidence/drill1-heal-summary.txt` |
| Hard-failure client stall measured with two timeout values | Met, single run each, output archived |
| Quorum loss behaviour recorded from the client log | Met, log excerpt archived |
| Split-brain created and resolved with CLI policies | Met, output archived |
| Documentation matches what was done | Reviewed against the pasted outputs |

**Completion criteria.** Documentation committed, evidence archived, screenshots captured and embedded in the README.

## Milestone 2: brick replacement, expansion and rebalance

**Goal.** Replace a failed brick and heal it fully, then add a second brick per server to make the volume distributed-replicated and rebalance it.

| Step | Description | Status |
|---|---|---|
| 2a | Rebuild a destroyed brick at the same path with `reset-brick` | Complete |
| 2b | Replace a brick at a different path or host with `replace-brick` | Complete |
| 2c | Add a second brick per server (2 x 3) and rebalance | Complete |

**Acceptance criteria.**

- 2a: a destroyed brick is re-admitted and heals to a checksum-identical state.
- 2b: a brick is replaced at a different path or host and heals to a checksum-identical state.
- 2c: the volume shows `2 x 3` after expansion, a rebalance completes, and file placement is explained using the hash layout attributes on the bricks.

**2a result (2026-10-27).** Met. Both `reset-brick` steps and `heal full` returned `SUCCESS`. The heal did not start in the two minutes between the commit and the command; once issued, the full sweep took about 26 seconds. Both directories came back with matching file counts and digests on all three servers, including the rebuilt one. Full write-up in [brick-replacement.md](brick-replacement.md).

**2b result (2026-10-27).** Met. `gluster3`'s brick was moved from `/data/glusterfs/brick1/vol` to `/data/glusterfs/brick2/vol` on a new 10 GB disk with `replace-brick ... commit force`, while a client wrote 400 files. The heal started by itself 20 ms after the new brick connected, with no heal command, and the self-heal daemon finished about 36 seconds later. All four test directories came back with matching file counts and digests on all three servers. The client had no failed writes and no stall: the slowest of the 400 writes took 0.028 s. The old brick was left with its data and volume ID intact. Full write-up in [brick-replacement.md](brick-replacement.md#2b-move-to-a-new-disk-with-replace-brick).

**2c result (2026-10-27).** Met. `add-brick` first refused `gluster3`'s old brick because it still carried `gv0`'s volume ID; after the brick was wiped, the volume became `Distributed-Replicate`, `2 x 3 = 6`. Before any rebalance, the existing `drill7` directory gave the new set no range and new files in it stayed on set 1, while a directory created after the expansion was split 45/55. The first rebalance completed but skipped 320 files on the free-space rule (`__dht_check_free_space`), leaving 173 of `drill7`'s files behind link files. `rebalance start force` then moved every file to its hashed set, giving `drill7` 177 and 173 files per set with no link files, and also moved 13 files from earlier drills back to set 1. The original files' digest from the client was unchanged, and each set's three copies matched on all three servers. Full write-up in [expansion.md](expansion.md).

## Milestone 3: security and monitoring

**Goal.** TLS for management and I/O traffic, access restriction with `auth.allow`, and metrics with alerts on heal backlog and brick state.

| Step | Description | Status |
|---|---|---|
| 3a | Access restriction with `auth.allow`, and mutual TLS for management and I/O traffic | Complete |
| 3b | Metrics, a dashboard, and alerts on heal backlog and brick state | Complete |

**Acceptance criteria.**

- 3a: a client without a valid certificate cannot mount.
- 3b: a dashboard and at least two alert rules are exercised by a drill.

**3a result (2026-10-28).** Met. `auth.allow` refused the client once its address was removed, and also dropped its existing mount at once. With a lab CA, a certificate per machine, `secure-access`, `client.ssl`, `server.ssl` and `auth.ssl-allow`, both 24007 and the brick ports speak TLS. A client with no certificate could not fetch the volfile, a self-signed certificate was refused at the TLS handshake (`certificate verify failed`), and a lab-signed certificate for a name not on `auth.ssl-allow` was refused by every brick. The real client mounted over TLS with the `drill7` digest unchanged. On this build the certificates must be in `/etc/pki/tls`; with them in `/etc/ssl`, `glusterd` could not load them and `volume start` failed until they were moved. Full write-up in [security.md](security.md).

**3b result (2026-10-28).** Met. `node_exporter` with a textfile script exports brick, heal and peer state from each server; Prometheus and Grafana run on `gluster4` from files in [../monitoring](../monitoring), with five alert rules and a provisioned dashboard. Crashing `gluster3`'s set 2 brick with `kill -9` while a client wrote made `GlusterBrickDown` and `GlusterHealBacklog` go pending at the same evaluation, about 30 seconds after the crash, and then fire. After `volume start gv0 force` the self-heal daemon healed the backlog within seconds without a heal command, and both alerts resolved. The brick was crashed a second time with the same result. The crashed brick's copies matched the other two in its set afterwards. Full write-up in [monitoring.md](monitoring.md).

## Milestone 4: benchmark baseline

**Goal.** `fio` profiles for sequential, random 4k, mixed and small-file workloads, with the exact profiles stored in the repository so phase 2 can reuse them.

**Acceptance criteria.** Results recorded with the caveat that absolute numbers on shared virtual storage are not meaningful.

**Result (2026-10-30).** Met. Six `fio` profiles in [../benchmarks](../benchmarks) ran three times each against the raw XFS filesystem under a brick on `gluster1` and against `gv0` through the FUSE client on `gluster4`, with `O_DIRECT`, `performance.strict-o-direct on` and the page cache dropped before every run. All 36 runs completed without errors and kept 64 requests in flight. Through Gluster, random 4 KiB reads reached 12,260 IOPS and writes 3,278, sequential reads 847 MiB/s and writes 199 MiB/s, and small-file creation 322 files a second; writes cost about four times as much as reads because each goes to three copies, and creating files cost the most. The raw baseline ran largely at the speed of the Mac's memory (18.8 GiB/s sequential writes), so Gluster's figures as a percentage of it (1% to 8%) overstate the cost; the results are recorded as comparisons, with that caveat. The summary script's small-file figure was found to be four times too low and fixed before the write-up. Full write-up in [benchmark.md](benchmark.md).

## Milestone 5: Ansible automation

**Goal.** An idempotent role that rebuilds the lab from fresh VMs.

**Acceptance criteria.** Second run reports no changes. The result passes the same verification commands as the manual build.

**Status (2026-11-01).** The playbooks in [../ansible](../ansible) describe the lab as it stands after milestone 4: the pool, the `2 x 3` volume on two LVM thin bricks per server, mutual TLS with a CA created on the control node, `auth.allow`, the client mount, the exporters, and Prometheus and Grafana. There are eight roles with defaults and argument specifications; verification and teardown entry points are provided where applicable. They pass `ansible-lint` at the `production` profile and a syntax check, which CI runs on every push. Every role's argument spec accepts the inventory's values, and the certificate role changes nothing on a second run. The rebuild procedure (check mode against the hand-built lab, teardown, build, second run, `verify.yml`) is in [../ansible/README.md](../ansible/README.md).

**Final disposition.** The manual lab was decommissioned successfully in milestone 6. A full fresh build, second-run `changed=0` and end-to-end verification are not evidenced in this repository. These remain outstanding acceptance tests for a future disposable environment; the successful teardown does not establish provisioning idempotence.

## Milestone 6: handover to the CephFS lab

**Goal.** Remove Gluster from the VMs and leave the servers' data disks empty, so phase 2 can build Ceph on the same machines and disks. Phase 2, CephFS with the same drills, the same `fio` profiles and a written comparison with this lab, continues in its own repository, [cephfs-replicated-lab](https://github.com/OB-Adams/cephfs-replicated-lab).

**Acceptance criteria.** Gluster is removed from all four VMs, and the data disks on the three servers have no partitions, filesystem or LVM label.

| Step | Description | Status |
|---|---|---|
| 6a | Remove Gluster from all four VMs with [../ansible/teardown.yml](../ansible/teardown.yml) and wipe the data disks; raise the servers' memory to 8 GB for Ceph | Complete |

**Result (2026-11-01).** Met. Gluster removed. `teardown.yml` ran from the Mac and removed the monitoring stack and the client, deleted `gv0` and dissolved the pool, then removed the exporters, TLS files, Gluster state, brick mounts, volume groups and packages from the servers and wiped the partition tables on `/dev/vdb` and `/dev/vdc`. The final run reported `failed=0` and `unreachable=0` on every host, and the servers' data disks were left with no partitions, filesystem or LVM label. The check-mode runs found a wait loop that could not work in check mode, and the first real run stopped on a stray directory under the client's mount point; both were fixed in the playbook, which can now be re-run after a partial run. The three servers were then raised to 8 GB of memory for Ceph; `gluster1` reports 7.4Gi total. Full write-up in [teardown.md](teardown.md).
