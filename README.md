# GlusterFS Replicated Lab

[![Ansible CI](https://github.com/OB-Adams/glusterfs-replicated-lab/actions/workflows/ansible-ci.yml/badge.svg)](https://github.com/OB-Adams/glusterfs-replicated-lab/actions/workflows/ansible-ci.yml)

A hands-on distributed storage engineering lab on CentOS Stream 9 (ARM64). Built a three-server replica-3 GlusterFS volume, exercised nine operational drills, expanded it to six bricks, secured and monitored it, benchmarked it against local XFS, and dismantled it for a subsequent CephFS study.

**Lifecycle status:** Manual implementation, drills, benchmarks and handover completed. The cluster was decommissioned on 2026-11-01. Ansible provisioning and verification are implemented and statically checked; full fresh-build and second-run idempotence validation remain outstanding. The Ansible teardown was successfully executed.

## Architecture

```mermaid
flowchart TB
    C["gluster4: FUSE client /mnt/gv0"]
    M["Prometheus + Grafana on gluster4"]
    C --> A["Replica set 1"]
    C --> B["Replica set 2"]
    A --> A1["gluster1: brick1"]
    A --> A2["gluster2: brick1"]
    A --> A3["gluster3: brick2"]
    B --> B1["gluster1: brick2"]
    B --> B2["gluster2: brick2"]
    B --> B3["gluster3: brick1"]
    M -. "node_exporter metrics" .-> A1
    M -.-> A2
    M -.-> A3
```

Final observed topology: `gv0`, Distributed-Replicate, 2 × 3 = 6 bricks, 16 GiB reported client capacity. Each file is placed in one replica set and replicated across its three servers. The clean Ansible declaration instead groups matching brick names across servers; the historical swap on gluster3 resulted from the replacement drill.

## Technology stack and design decisions

| Choice | Reason |
|---|---|
| Replica 3 | A majority always exists with one failure, so quorum can prevent split-brain. Two-way replicas without an arbiter cannot do this safely. |
| XFS with `-i size=512` | Gluster stores much of its state in extended attributes, and the larger inode keeps them inline. XFS is the filesystem Gluster is tested and documented against. |
| LVM thin pool under each brick | Gluster volume snapshots rely on LVM thin provisioning. Also lets the brick grow later. |
| Brick in a subdirectory (`.../brick1/vol`) | If the LV fails to mount, the subdirectory is missing and Gluster refuses to start the brick, instead of silently writing to the root disk. |
| SELinux enforcing, firewalld enabled | Lab shortcuts such as disabling them hide the configuration needed in a real system. |
| Native FUSE client | Connects to all bricks directly and handles failover, unlike a single-server NFS export. |


## Key results

| Drill | What happened |
|---|---|
| 1. Graceful node loss | Writes continued with 2 of 3 bricks; the 273-entry heal backlog cleared on return with no commands |
| 2. Hard failure | The worst client write stall was 70.3 s at the default `network.ping-timeout` of 42 s, and 13.2 s at 10 s; normal writes took about 28 ms |
| 3. Quorum loss | With 2 of 3 nodes down the mount became unusable for reads too, not read-only as the documentation describes |
| 4. Split-brain | `bigger-file` and `latest-mtime` both refused; resolved by choosing a source brick |
| 5. Brick rebuild | A destroyed brick re-admitted with `reset-brick` healed in about 26 s, with matching digests on all three servers |
| 6. Brick move | `replace-brick` to a new disk healed the whole volume in about 36 s, with no stall for a writing client |
| 7. Expansion | After `add-brick` to 2 x 3, the first rebalance skipped 320 files on its free-space check; a forced rebalance moved them |
| 8. Mutual TLS | Clients with no certificate, a self-signed one, or a valid certificate for an unlisted name were refused at three different layers |
| 9. Monitoring | A crashed brick raised a brick-down alert in about 1 minute and a heal-backlog alert in about 2.5 minutes; both resolved on recovery |

| Benchmark | Through Gluster | Raw XFS under a brick |
|---|---|---|
| Random 4 KiB read / write | 12,260 / 3,278 IOPS | 154,184 / 133,920 IOPS |
| Sequential 1 MiB read / write | 847 / 199 MiB/s | 21,703 / 18,804 MiB/s |
| Small files created | 322 per second | 31,128 per second |

Medians of three runs with 64 requests in flight. The raw figures run largely at the speed of the host's memory, so only the comparisons mean anything; see [docs/benchmark.md](docs/benchmark.md).


## Selected evidence

![Expanded six-brick volume](screenshots/18-drill7-volume-expanded.png)

![Monitoring during an incident](screenshots/41-drill9-dashboard-incident.png)

![Completed teardown](screenshots/49-teardown-run.png)

See the [full screenshot gallery](docs/evidence-gallery.md), [capture index](screenshots/README.md), and [raw evidence](docs/evidence).

## Automation and validation

| Component | Status |
|---|---|
| Manual build and nine drills | Completed |
| Benchmark baseline (36 runs) | Completed |
| Ansible provisioning and read-only verification | Implemented; full runtime acceptance outstanding |
| Ansible lint and syntax checks | Passing at audited revision dc8da05 |
| Guarded Ansible teardown | Executed successfully |

Eight roles cover PKI, common configuration, storage servers, TLS, volume, client, exporters and monitoring. See [Ansible instructions](ansible/README.md) and [milestone acceptance criteria](docs/milestones.md). CI does not deploy VMs or establish idempotence.

## Reproduction and verification

The [manual build guide](docs/build-guide.md) describes the initial three-brick configuration. Follow the [expansion guide](docs/expansion.md) for the final six-brick state. For a new isolated lab, review the Ansible inventory and disk assignments before provisioning. Do not run provisioning or teardown against the subsequent CephFS environment.

On a running final-state lab, check:

```bash
sudo gluster pool list
sudo gluster volume info gv0
sudo gluster volume status gv0
sudo gluster volume heal gv0 info summary
sudo gluster volume get gv0 cluster.quorum-type
```

Expect three connected pool members, six online bricks, no pending heals and client quorum set to auto. Verify a test file using its client-side pathinfo and compare its data across the three bricks of its actual replica set, not all six bricks. The historical initial build instead had three bricks.

## Security and operational decisions

SELinux enforcing, firewalld enabled, mutual TLS for management and data traffic, address and certificate-name authorization, and exporter access restricted to the monitoring host. The manual CA key was kept off Git; the Ansible CA is generated on the control node. Prometheus and Grafana used HTTP on the lab network; Prometheus had no authentication. Ansible uses root SSH, a documented lab limitation.

## Documentation

| Area | Reference |
|---|---|
| Architecture | [Architecture](docs/architecture.md) |
| Initial deployment | [Build guide](docs/build-guide.md) |
| Failure and recovery | [Failure drills](docs/failure-drills.md), [brick replacement](docs/brick-replacement.md) |
| Scaling | [Expansion and rebalance](docs/expansion.md) |
| Security | [TLS and access control](docs/security.md) |
| Observability | [Monitoring](docs/monitoring.md), [configuration](monitoring/) |
| Performance | [Benchmark methodology](docs/benchmark.md), [results](docs/evidence/benchmark/results.md), [workloads](benchmarks/) |
| Automation | [Ansible](ansible/), [helper scripts](scripts/) |
| Operations | [Troubleshooting](docs/troubleshooting.md), [teardown](docs/teardown.md) |
| Progress | [Milestones](docs/milestones.md) |

## Known limitations

- Everything runs on one physical machine with shared storage and virtual networking. Latency and throughput numbers are only meaningful relative to each other, not as absolute figures. The raw-disk benchmark ran largely from the host's memory, so it is a loose upper bound rather than the SSD's speed.
- Each timing measurement in the drills is a single run. They show the effect, not a statistical result.
- In drill 2, the observed stalls were longer than the configured `network.ping-timeout`. The cause is not established.
- In drill 3, the documentation describes loss of client quorum as making the replica set read-only. On the tested version the mount became unusable for reads as well. The exact log lines are recorded and the version-specific behaviour has not been investigated further.
- Ansible connects as `root`, as the lab always has. A dedicated user with `become` is the better practice.
- Alerts are visible in Prometheus and Grafana but are not delivered anywhere: there is no Alertmanager.
- Only one OS and one Gluster version were tested.

## Future improvements

1. Ansible: validate a fresh build, second-run idempotence and verification on disposable VMs; use a dedicated non-root user with `become` and add role tests.
2. Phase 2, in [cephfs-replicated-lab](https://github.com/OB-Adams/cephfs-replicated-lab): CephFS on the same VMs, the same failure drills, the same `fio` profiles, and a written comparison.
3. The Gluster benchmark repeated with TLS off, to measure what encryption costs.

## References

- [Gluster documentation home](https://docs.gluster.org/)
- [Resolving split-brain (Gluster docs)](https://docs.gluster.org/en/latest/Troubleshooting/resolving-splitbrain/)
- [Arbiter volumes and quorum options (Gluster docs)](https://glusterdocs.readthedocs.io/en/latest/Administrator%20Guide/arbiter-volumes-and-quorum/)
- [Managing split-brain (Red Hat Gluster Storage administration guide)](https://docs.redhat.com/en/documentation/red_hat_gluster_storage/3/html/administration_guide/sect-Managing_Split-brain)
- [Gluster project roadmap](https://www.gluster.org/roadmap/)
- [CentOS Storage SIG Gluster 11 packages, aarch64](https://mirror.stream.centos.org/SIGs/9-stream/storage/aarch64/gluster-11/Packages/g)
- [cephadm installation (phase 2)](https://docs.ceph.com/en/latest/cephadm/install/)


## Project handover

The final teardown removed Gluster and wiped the designated data disks. The final Ansible recap reported zero failed and unreachable hosts. The [teardown record](docs/teardown.md) documents dry-run and partial-run fixes as well as the final verification. Teardown is destructive and must not be run on disks containing data to retain.

This project is an educational storage study, not a recommendation for new production GlusterFS deployments. Phase 2 continues in [cephfs-replicated-lab](https://github.com/OB-Adams/cephfs-replicated-lab).
