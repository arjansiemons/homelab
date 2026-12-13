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
5. **Optional, to keep it trimmed.** Add a Longhorn `RecurringJob` of task `filesystem-trim` once a week, plus a weekly fstrim CronJob per node. This goes in a follow-up PR.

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

## Node maintenance afterwards (Talos upgrades, reboots)

- Before draining a node, switch the primary of every cluster away from it with `kubectl cnpg promote`. The PDB on the primary blocks eviction otherwise.
- The replica on the drained node goes Pending, which is expected: its volume is local, and the anti-affinity is required. It comes back when the node returns. The other two instances keep serving.
- No Longhorn rebuild happens for CNPG volumes. Only the remaining 2-replica volumes (8 app volumes) resync.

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
