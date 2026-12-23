# Ansible automation

Milestone 5. Playbooks that build the whole lab as it stands after milestone 4:
- the trusted pool
- the `2 x 3` volume `gv0` on two LVM thin bricks per server
- mutual TLS with a lab CA, and `auth.allow`
- the FUSE client
- the monitoring stack from milestone 3b

The roles are designed to converge idempotently. A complete fresh build, second run with `changed=0`, and end-to-end verification have not been documented as passing. The guarded teardown was executed successfully; see [the teardown record](../docs/teardown.md). The playbooks pass `ansible-lint` at the `production` profile and a syntax check, which CI runs on every push.

## Layout

```text
ansible/
├── ansible.cfg                 inventory, roles path, root over SSH, pipelining
├── .ansible-lint               production profile
├── requirements.yml            collections, minimum versions pinned
├── inventory/
│   ├── hosts.yml               the four VMs by name, in groups; no addresses
│   └── group_vars/all.yml      the lab described once, and the role inputs wired from it
├── site.yml                    build, or converge to the declared state
├── verify.yml                  read-only checks, from each role's tasks/verify.yml
├── teardown.yml                remove everything, from each role's tasks/teardown.yml
├── pki/                        created by the pki role; git-ignored, never committed
└── roles/<role>/
    ├── defaults/main.yml       the role's inputs and their defaults
    ├── meta/argument_specs.yml the inputs' types, checked before the role runs
    ├── tasks/main.yml          build
    ├── tasks/verify.yml        check what main.yml builds
    ├── tasks/teardown.yml      remove what main.yml builds
    └── handlers/main.yml       restarts
```

The CI workflow in [../.github/workflows/ansible-ci.yml](../.github/workflows/ansible-ci.yml) runs `ansible-lint` and a syntax check of every playbook on each push that touches `ansible/`, `monitoring/` or `scripts/`.

## Roles

| Role | Runs on | Builds | verify | teardown |
|---|---|---|---|---|
| `pki` | control node | The CA once, then a key and a CA-signed certificate per host, CN = host name | | |
| `common` | all VMs | Asserts SELinux is enforcing; `/etc/hosts` entries from facts; chrony and firewalld | yes | |
| `gluster_server` | servers | Repository, packages, the `glusterfs` firewall service, the bricks (partition, VG, thin pool, thin LV, XFS `-i size=512`, fstab mount, `vol` directory), the SELinux rule, then `gluster_tls`, then `glusterd` | yes | yes |
| `gluster_tls` | servers and client | Key, certificate and CA into `/etc/pki/tls`, and `secure-access`; restarts `glusterd` on the servers when they change | yes | yes |
| `gluster_volume` | first server | Probes the pool; creates the volume brick-major; sets TLS, `auth.ssl-allow`, `auth.allow` and any extra options; starts it | yes | yes |
| `gluster_client` | client | Repository, `glusterfs-fuse` and `fio`, `gluster_tls`, and the fstab mount with backup volfile servers | yes | yes |
| `node_exporter` | servers | `node_exporter`, the metrics script and timer from `../scripts` and `../monitoring/systemd`, and the exporter port open to the Prometheus host only | yes | yes |
| `monitoring_server` | monitoring host | Podman, Prometheus configuration checked with `promtool` before install, Grafana provisioning, both containers, the Grafana admin password, and the firewall ports | yes | yes |

## Variables

Each role's inputs are in its `defaults/main.yml`, prefixed with the role's name, with defaults that work on their own. The defaults describe a one-brick, three-server lab with `gv0` mounted at `/mnt/gv0`. `meta/argument_specs.yml` gives each input a type and says which are required. Ansible checks them before the role's first task, so a missing brick field or a string where a list belongs stops the run before anything changes.

`inventory/group_vars/all.yml` describes this lab once (`lab_volume`, `lab_bricks`, `lab_brick_root`, `lab_pki_dir`), then sets the role inputs that differ from their defaults or that several roles must agree on. For example, `gluster_server_bricks` and `gluster_volume_brick_names` both come from `lab_bricks`, so the servers and the volume can't disagree about the bricks. Because the file is next to the inventory, ad hoc commands see these variables as well as playbooks.

## Running it

From this directory, on a control node that reaches the VMs by name as root over SSH keys:

```bash
ansible-galaxy collection install -r requirements.yml
ansible all -m ping

read -rsp 'Grafana admin password: ' GRAFANA_ADMIN_PASSWORD; echo; export GRAFANA_ADMIN_PASSWORD
ansible-playbook site.yml                  # build, or converge
ansible-playbook site.yml                  # again: expect changed=0
ansible-playbook verify.yml                # read-only checks
ansible-playbook site.yml --check --diff   # what a run would change, without changing it
ansible-lint                               # what CI runs
```

Tags select parts of the build: `pki`, `common`, `servers`, `volume`, `client`, `monitoring`.

## Rebuilding from scratch

Proposed acceptance procedure for disposable VMs only. The teardown destroys `gv0` and wipes the brick disks. The original VMs were handed over to CephFS; do not run these commands on that environment. Check mode is not a guarantee of safety or successful provisioning, particularly on fresh hosts.

1. Run `ansible-playbook site.yml --check --diff` against the hand-built lab. It changes nothing, and lists where the code and the lab differ.
2. Run `ansible-playbook teardown.yml -e confirm_teardown=gv0`. Then check on a server that `/dev/vdb` and `/dev/vdc` have no partitions and no Gluster package is installed.
3. Run `ansible-playbook site.yml` to build from scratch.
4. Run `ansible-playbook site.yml` again. Expect `changed=0` on every host; any `changed` is a bug in the playbooks.
5. Run `ansible-playbook verify.yml`, then the build guide's checks by hand: `scripts/check-cluster.sh`, the client mount, a replication test, and TLS on 24007 with `openssl s_client`.
6. Compare `gluster volume get gv0 all` before the teardown and after the rebuild.

## Design notes

**Idempotence with the gluster CLI.** The `gluster` command has no "ensure" mode, and the `gluster.gluster` collection was dropped from the Ansible package as unmaintained, so the pool and volume are managed with `command` tasks. Each change is guarded by a read of the current state (`pool list`, `volume info`, `volume get`). The read runs even in check mode and never reports a change. The change runs only when the state differs. That is what is designed to make the second run report `changed=0`.

**TLS before glusterd starts.** `gluster_tls` runs inside `gluster_server` before `glusterd` is first started, so the pool is formed over TLS from the start. Milestone 3a needed a coordinated restart of every server because TLS was added to a running pool; this build doesn't need one. If the certificates change later, the handler restarts `glusterd` on all servers in the same pass, because a server with TLS cannot talk to one without.

**Each role owns its whole lifecycle.** A role's `main.yml` builds, its `verify.yml` checks what was built, and its `teardown.yml` removes it. `verify.yml` and `teardown.yml` at the top level only call those entry points in the right order. The knowledge of what a role creates stays in one place, and its defaults apply to all three.

**Configuration is checked before it replaces the live file.** The alert rules and `prometheus.yml` are installed with `copy`'s `validate`. The new content is written to a temporary file, `promtool` checks it in a one-off container, and only a passing file replaces the live one. A broken change stops the run with the running Prometheus untouched. The check container runs with SELinux labelling disabled, so it does not relabel files the running Prometheus container depends on.

**The Grafana password is checked, not assumed.** Grafana reads `GF_SECURITY_ADMIN_PASSWORD` only when its database is first created, so a changed value would be silently ignored. The role therefore keeps the password out of the container's configuration and checks it directly:
1. Log in with the intended password.
2. Only if that fails, set it with `grafana cli admin reset-admin-password --password-from-stdin` inside the container.
3. Log in again to confirm.

The password is read from the control node's environment at run time, never written to a file, and every task that handles it has `no_log`.

**The volume is built brick-major.** `brick1` on every server forms replica set 1 and `brick2` set 2. The hand-built lab has `gluster3`'s two bricks the other way round, a result of the brick move in 2b. The playbook does not reorder an existing volume.

**Existing disks are not relabelled.** The partition step only runs on a disk with no partition 1, the filesystem step never reformats, and the volume group and thin volume steps never shrink. These safeguards reduce risk but do not guarantee safety on arbitrary existing disks. Confirm disk identities, partition layout and ownership before running provisioning.

**Teardown is guarded.** `teardown.yml` refuses to run without `-e confirm_teardown=gv0`, and refuses to wipe a disk that holds the root filesystem.

**Not managed.** The OS install, SSH access, static addresses, and the UTM disks themselves. Ansible connects as `root`, as the lab always has. A dedicated user with `become` is the better practice and is listed as a limitation. The client's mount keeps its old TLS session if certificates change; remount it.
