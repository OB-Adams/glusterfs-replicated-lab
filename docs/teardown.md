# Removing Gluster

Milestone 6. Gluster was removed from all four VMs with [../ansible/teardown.yml](../ansible/teardown.yml), and the data disks were wiped, so the same VMs and disks can be used for Ceph in [cephfs-replicated-lab](https://github.com/OB-Adams/cephfs-replicated-lab). See [milestones.md](milestones.md).

Run on 2026-11-01. The details below come from [evidence/teardown-session-mac.txt](evidence/teardown-session-mac.txt) (the Ansible runs), [evidence/teardown-session-gluster1.txt](evidence/teardown-session-gluster1.txt), [evidence/teardown-session-gluster4.txt](evidence/teardown-session-gluster4.txt) and screenshot 49.

## What was removed

`teardown.yml` calls each role's `tasks/teardown.yml`, in the reverse of the build order, so nothing is removed while something still depends on it:

| Order | Hosts | Removed |
|---|---|---|
| 1 | gluster4 | The Prometheus and Grafana containers, volumes and images; ports 9090 and 3000; `/opt/monitoring`; Podman |
| 2 | gluster4 | The `/mnt/gv0` mount and its fstab entry; `/var/lib/glusterd`; the TLS files; `glusterfs-fuse`, `fio` and the Gluster repository |
| 3 | gluster1 | The volume (stopped, then deleted), then the pool (`peer detach` of gluster2 and gluster3) |
| 4 | servers | `node_exporter`, the metrics timer and the 9100 rule; the TLS files and `secure-access`; `glusterd`; `/var/lib/glusterd` and the Gluster logs; the `glusterfs` firewall service; the brick mounts and fstab entries; both volume groups with their thin pools; the LVM labels and partition tables on `/dev/vdb` and `/dev/vdc`; `/data/glusterfs`; the SELinux rule; the Gluster packages |

The client goes first, so no mount is left pointing at a deleted volume. The volume is deleted before the pool is dissolved, because a peer that still holds bricks can't be detached. The OS, SSH, `/etc/hosts`, chrony, firewalld and everything under `/root` stay.

## The lab that was removed

Before the teardown, `gv0` was `Distributed-Replicate`, `2 x 3 = 6`, with volume ID `91f1a491-6fdf-4b32-b8c8-456973a6b649`. All six bricks and three self-heal daemons were online, with no entries pending heal or in split-brain. `client.ssl` and `server.ssl` were on, and `auth.ssl-allow` was `gluster1,gluster2,gluster3,gluster4`. The client had it mounted at 16G with 863M used. The brick order still showed the history of milestone 2: `gluster3`'s set 1 brick on `brick2` and its set 2 brick on `brick1`.

## Runs

The playbook was run five times from the Mac. The first three were check-mode runs, the last two real.

| Run | Mode | Result |
|---|---|---|
| 1 | `--check` | Failed on the three servers in `Wait for the brick processes to exit` |
| 2 | `--check` | Interrupted at the same task, before the fix |
| 3 | `--check` | `failed=0` on every host |
| 4 | real | Removed the monitoring stack from gluster4, then failed unmounting the client; the servers were not touched |
| 5 | real | `failed=0` and `unreachable=0` on every host (screenshot 49) |

## Findings

**Check mode found a bug in a wait loop.** The step that waits for the brick processes to exit runs `pgrep` until it finds none. Check mode doesn't run commands, so the task never got a result, retried 15 times and failed. It now runs only in a real run, which is also the only time anything has been signalled to stop. This is the reason to run a destructive playbook in check mode first: the dry run exercised the playbook's own logic before anything was lost.

**A file under the mount point stopped the first real run.** The client step used the mount module's `state: absent`, which unmounts, removes the fstab entry and then deletes the mount point directory. The unmount worked, but `/mnt/gv0` was not empty on gluster4's own disk. It held a `drill5-during` directory, the name the drill 5 writer used, written there at some point when the volume was not mounted. Anything written to a mount point while nothing is mounted lands on the local disk, and the mounted volume then hides it. The role now unmounts and removes only the fstab entry, and leaves the directory and its contents for the operator. The stray directory was deleted by hand.

**A teardown has to survive being run again.** The failed run had already removed Podman from gluster4, so a second run would have failed at its first Podman task. The monitoring teardown now skips its Podman tasks when Podman isn't installed. With that change, the whole teardown can be repeated after a partial run, and run 5 shows it: on gluster4 the Podman tasks were skipped and the remaining client steps completed.

**Deleting the volume stopped the brick processes.** In run 5, `pkill` found no `glusterfsd` processes, and the wait step passed on its first check. The bricks had already exited when the volume was stopped, earlier in the run. The `pkill` and the wait are there for a server whose volume could not be stopped.

## Verification

| Check | Result |
|---|---|
| Playbook | Run 5: `failed=0`, `unreachable=0` on all five hosts (screenshot 49) |
| Data disks | `lsblk -f` on gluster1: `vdb` and `vdc` with no partitions, filesystem or LVM label |
| Packages and state | `glusterfs-server`, `centos-release-gluster11` and `node_exporter` not installed; `/var/lib/glusterd` and `/data/glusterfs` gone; nothing listening on 24007 or 9100 |
| Client | `/mnt/gv0` not mounted and not in fstab; `glusterfs-fuse`, `podman` and `fio` not installed; `/opt/monitoring` gone |

After the teardown, the three servers were raised to 8 GB of memory in UTM for Ceph; `free -h` on `gluster1` reports 7.4Gi total. The client stays at its previous size.
