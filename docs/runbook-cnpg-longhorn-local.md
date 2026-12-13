# Runbook: move CloudNativePG to `longhorn-local` and clean up Longhorn/ZFS

## Why

- **Where the data sits.** pve2 holds work-01, work-03 and the Home Assistant VM. All three sit on one Samsung PM883 256 GB SATA SSD in the ZFS pool `rpool`, which is 73% full and 72% fragmented. The VM disks use `cache=writethrough`, so every write is a sync write.
- **Six copies of every write.** Every CNPG cluster runs 3 Postgres instances. Each instance sits on a Longhorn volume with 2 replicas, so every database write lands 6 times. 28 of the 43 CNPG replicas live on that one SSD.
- **What a reboot does today.** After a worker reboot, Longhorn rebuilds 50–100 GB over that SSD. Writes stall, the liveness probes fail, and CNPG fails over immediately because `failoverDelay` is 0. The old primary then cannot rejoin, because pg_rewind reports "no common ancestor".
- **The target.** Postgres replicates itself, so each instance gets **one strict-local Longhorn replica** on its own node. A node reboot then only takes one instance offline. Nothing is rebuilt over the network, and CNPG keeps serving from the other two instances. Barman backups to B2 stay as they are.

Other apps keep the `longhorn` StorageClass with 2 replicas.

## Prerequisites (merged PRs)

1. `homelab`, the StorageClass PR:
   - adds the `longhorn-local` StorageClass;
   - sets the Longhorn setting `nodeDrainPolicy: allow-if-replica-is-stopped`. Without it, a single-replica volume blocks every node drain.
2. `homelab` and `homelab-private`, the CNPG PRs:
   - `failoverDelay: 45`;
   - a liveness probe that tolerates about 60 s of stall;
   - required pod anti-affinity per hostname;
   - `storage.storageClass: longhorn-local`. This only affects PVCs created from now on; existing PVCs keep `longhorn` until the instance is rebuilt below.
   - Merging this PR makes CNPG roll every instance once, because the probes and affinity are part of the pod spec. Do the merge at a quiet moment, and check that all clusters are 3/3 again before starting below.

## Go/no-go checks (before each step)

```bash
kubectl get clusters.postgresql.cnpg.io -A                    # every cluster "Cluster in healthy state", 3/3
kubectl -n longhorn-system get volumes.longhorn.io \
  -o custom-columns=R:.status.robustness --no-headers | sort | uniq -c   # all healthy
# pve2 IO wait (Proxmox): below ~15%; stop if above 40% for more than 10 min
ssh root@pve 'pvesh get /nodes/pve2/rrddata --timeframe hour --output-format json' | tail
```

Stop and investigate on any of these: a failover you did not start, an instance that keeps restarting, or a pg_rewind error.

## Part 1: Longhorn and ZFS cleanup (about 30–45 min)

Goal: get `rpool` on pve2 under about 65% full.

1. **Measure.** The Longhorn disk on work-03 uses about 47 GB inside the guest (xfs), but its zvol holds 72 GB. On work-01 it is 23 GB inside versus 50 GB. That is about 50 GB of blocks the guest freed but never trimmed: `/var/mnt/longhorn` is mounted without `discard`, and nothing runs fstrim.
2. **Trim inside the Longhorn volumes.** Run Longhorn's *Trim Filesystem* on every attached volume, through the UI or `kubectl -n longhorn-system` (the volume action `trimFilesystem`). This punches holes in the replica files for blocks that ext4 freed.
3. **Trim the Longhorn disk and `/var` on each worker.** Use a one-off privileged pod per node that mounts `/var/mnt/longhorn` (and `/var`) from the host and runs `fstrim -v` on them, one node at a time. The VM disks have `discard=on`, so ZFS frees the blocks.
4. **Check again.** Run `zpool list rpool` on pve2. Expect about 120 GB allocated, which is about 50%.
5. **Keeping it trimmed.** This is automated now, see *Recurring trim* below.

## Part 2: migrate one cluster at a time (about 25–40 min per cluster)

The order runs from smallest risk to most important: `cert-practice` → `apple-health-lake` → `ghostfolio` → `n8n` → `authentik`.

For cluster `C`:

1. Run the go/no-go checks.
2. List the instances and the primary:

   ```bash
   kubectl -n postgresql-system get pods -l cnpg.io/cluster=C \
     -o custom-columns=N:.metadata.name,NODE:.spec.nodeName,ROLE:.metadata.labels.cnpg\.io/instanceRole
   kubectl -n postgresql-system get pvc -l cnpg.io/cluster=C \
     -o custom-columns=N:.metadata.name,SC:.spec.storageClassName
   ```

3. For each **replica** (not the primary), one at a time:

   ```bash
   kubectl cnpg destroy C <n> -n postgresql-system   # deletes pod + PVC; CNPG creates a new instance
   ```

   CNPG creates instance `C-<next>` with a `longhorn-local` PVC. The volume is created on the node the pod is scheduled to (`WaitForFirstConsumer`), and it is cloned from the primary with pg_basebackup.

   Wait until the cluster is back to 3/3 and healthy. Check that the new PVC shows `longhorn-local` and its Longhorn volume has exactly one replica, on the pod's node.
4. **Primary last:** switch over to one of the new instances, wait for healthy, then destroy the old primary:

   ```bash
   kubectl cnpg promote C <new-instance-number> -n postgresql-system
   kubectl get clusters.postgresql.cnpg.io -n postgresql-system C -w   # until "Cluster in healthy state"
   kubectl cnpg destroy C <old-primary-number> -n postgresql-system
   ```

5. Wait for 3/3. Check the app that uses the database. Wait about 10 min with low pve2 IO before starting the next cluster.

Instances that are already stuck (an old primary looping on pg_rewind) are simply the first ones to destroy in their cluster.

## Part 3: finish

1. Set `concurrent-replica-rebuild-per-node-limit` back to 5. It was set to 1 live on 2026-12-12 and is not in git.
2. Check:
   - all 5 clusters 3/3;
   - every CNPG PVC on `longhorn-local`;
   - Longhorn healthy;
   - `rpool` under about 65%;
   - no firing alerts except Watchdog.

## Status

Done on 2026-12-13, in about 45 min:
- all 5 clusters run on `longhorn-local`;
- `rpool` on pve2 went from 74% to 26%.

## Recurring trim

The worker disks are mounted without `discard`, so freed blocks only go back to ZFS when something trims them. Two weekly jobs handle that:

| What | Where | When |
| --- | --- | --- |
| Longhorn `filesystem-trim` inside every volume (group `default`, concurrency 1) | `infrastructure/longhorn/recurringjob-trim.yaml` | Sat 03:30 UTC |
| `fstrim` of `/var/mnt/longhorn` and `/var` per worker, one node every 20 min | `infrastructure/node-trim/` | Sat 06:00 / 06:20 / 06:40 Europe/Amsterdam |

- `NodeFstrimJobFailed` and `NodeFstrimNotRun` alert through the normal Telegram route.
- A failing fstrim pod is harmless; check its logs in namespace `node-trim`.
- **The pods are untested as written.** They run with only `CAP_SYS_ADMIN` and read-only mounts. If SELinux or the runtime refuses that, set `privileged: true` in `infrastructure/node-trim/cronjobs.yaml`.
- To trim by hand: `kubectl -n node-trim create job --from=cronjob/fstrim-work-01 fstrim-manual`.
- Check the result on the Proxmox host with `zpool list rpool`, and per disk with `zfs list -t volume`.
- **Adding or renaming a worker:** add a CronJob for it, because they are pinned by `nodeName`.

## Node maintenance (Talos upgrades, reboots, drains)

1. **Check health first:**
   - all CNPG clusters are 3/3;
   - Longhorn is healthy;
   - pve2 IO wait is low.
2. **Move every primary off the node:**

   ```bash
   kubectl get clusters.postgresql.cnpg.io -n postgresql-system \
     -o custom-columns=N:.metadata.name,P:.status.currentPrimary
   kubectl -n postgresql-system get pods -l cnpg.io/instanceRole=primary -o wide
   kubectl cnpg promote <cluster> <instance-on-another-node> -n postgresql-system
   ```

   Wait for "Cluster in healthy state" after each promote. Otherwise the primary's PDB blocks the drain.
3. **Drain or upgrade the node** (`talosctl upgrade` drains it itself).
   - The CNPG replica on that node goes Pending until the node is back. Expected: its volume is strict-local, and the anti-affinity is required.
   - The other two instances keep serving.
   - With `nodeDrainPolicy: allow-if-replica-is-stopped` the drain is not blocked by the single-replica volumes.
4. **After the node is back:**
   - the replica restarts on its own local volume and catches up from WAL;
   - no Longhorn rebuild happens for CNPG volumes;
   - only the remaining 2-replica app volumes resync.
5. **Do workers one at a time.** Wait for all clusters to be 3/3 before the next one.

## Proxmox host reboots (pve or pve2)

A host reboot takes several nodes down at once:
- pve2 takes work-01, work-03 and haos;
- pve takes ctrl-00 (the only control plane) and work-00.

On 2026-12-13 the pve2 reboot pushed everything onto work-00, which has only 2 vCPU and 5 GB. work-00 overloaded:
- probes and leases timed out;
- all 5 CNPG clusters failed over;
- two diverged replicas had to be re-cloned with `kubectl cnpg destroy`;
- the Longhorn CSI sidecars crashlooped, because all 12 sidecars and the 3 global-managers had landed on work-00.

The pve reboot after it went without a failover, because these steps were followed:

1. **Install packages while the VMs keep running.** Run `apt-get dist-upgrade` first; it does not affect running guests. Reboot only afterwards, so the downtime is the reboot alone.
2. **Before the reboot:**
   - Move every CNPG primary to a worker on the *other* host (see Node maintenance).
   - Check that the Longhorn CSI controllers and global-manager also run on the other host:

     ```bash
     kubectl -n longhorn-system get pods -o custom-columns=APP:.metadata.labels.app,NODE:.spec.nodeName --no-headers \
       | grep -E '^(csi-|longhorn-global-manager)' | sort | uniq -c
     ```

     If they are not, `kubectl cordon` the nodes that will go down and `kubectl -n longhorn-system rollout restart deploy/csi-attacher deploy/csi-provisioner deploy/csi-resizer deploy/csi-snapshotter deploy/longhorn-global-manager`.
   - Take an etcd snapshot (`talosctl -n 192.168.2.80 etcd snapshot ...`) if pve is the host going down.
3. **Shut the workers down.**
   - Run `kubectl drain` with a timeout. The CNPG replica PDBs block the drain, which is expected.
   - Then run `talosctl shutdown --force`; kubelet stops the remaining pods gracefully.
   - For pve, also shut down ctrl-00. The Kubernetes API is then gone for about 4 minutes.
4. **Reboot the host and start the VMs.** VM 811/813 on pve2 need `onboot: 1`, otherwise they stay off.
5. **After the host is back:**
   - uncordon the nodes;
   - wait for CNPG 3/3, Longhorn healthy, Flux and Argo green.
   - Afterwards the pods that moved during the outage stay on the surviving host. The descheduler (every 15 min, see `infrastructure/descheduler`) spreads them back. To speed that up, cordon the busy node and run `rollout restart` on its stateless deployments.

## Rollback

- Change `storage.storageClass` back to `longhorn` in the Cluster, then destroy the instances one by one; they are rebuilt on 2-replica volumes.
- If several instances are lost at once, restore from the Barman backups in B2 (`bootstrap.recovery`), or from the Velero backup.

## Estimated duration

| Part | Time |
| --- | --- |
| Part 1 | 30–45 min |
| Part 2 | 5 clusters × 25–40 min ≈ 2–3.5 h |
| Part 3 | 15 min |
| **Total** | **about 3–4.5 h**, spread over a day is fine |

Each instance clone moves about 1–1.5 GB, and nothing is replicated over the network any more.
