# Restoring backups

Databases and app volumes restore from S3 on the NAS when their cluster or claim
is created. If the NAS is lost, [recover the S3 buckets](#recovering-the-buckets-from-r2)
before bootstrapping, or apps can start with empty volumes.

| Data                 | NAS bucket | To the NAS                 | To R2       |
| -------------------- | ---------- | -------------------------- | ----------- |
| PostgreSQL databases | `postgres` | Daily, with continuous WAL | Daily 03:15 |
| App volumes          | `kopiur`   | Hourly                     | Daily 05:30 |

VictoriaMetrics and VictoriaLogs volumes are backed up
[daily](../kubernetes/apps/observability/victoria-metrics/README.md#kopiur-backups)
instead. TrueNAS copies both buckets to R2 with Restic, encrypted, and keeps 14
daily versions. Times are Europe/Oslo. Just before the 05:30 copy, the latest
VictoriaMetrics and VictoriaLogs snapshots in R2 can be over 27 hours old.

On a fresh checkout, sign in to the 1Password CLI and run
`mise run //talos:gen-talosconfig`. After checking the buckets and reviewing the
[Ceph disk wipe](#ceph-disks), run `mise run //bootstrap:cluster`. Flux creates
the databases and claims.

## Ceph disks

A rebuild creates a new, empty Ceph cluster. Rook then **wipes any OSD disk that
belongs to another Ceph cluster**, without asking, because
[`wipeDevicesFromOtherClusters`](../kubernetes/apps/rook-ceph/rook-ceph/cluster/helmrelease.yaml)
is enabled. `mise run //talos:reset-node` leaves the Ceph disks alone, but the next
bootstrap wipes them.

The old volumes can't be recovered after that, so check that the buckets have recent
backups first. These volumes have no backup and start empty:

- Grafana. Its dashboards and data sources come from Git.
- Gatus history.
- Alertmanager silences and notification state. Silences in Git are recreated.
- The Home Assistant and Immich machine learning caches.

To keep the old disks, set `wipeDevicesFromOtherClusters: false` on `main` before
bootstrapping. Rook won't use them for the new cluster. To bring the old cluster back
instead, follow Rook's
[disaster recovery guide](https://rook.io/docs/rook/latest-release/Troubleshooting/disaster-recovery/).

## App volumes

The [Kopiur component](../kubernetes/components/kopiur/) fills a new claim from its
latest snapshot in the `tank` repository. It never changes a claim that already
exists.

Without a snapshot, most apps start with an empty volume.
[Immich](../kubernetes/apps/selfhosted/immich/ks.yaml) sets
`KOPIUR_ON_MISSING_SNAPSHOT: Fail`. Keep it enabled. `Continue` would allow an
empty library alongside a restored database.

For a planned rebuild, stop Immich writes before taking a final library snapshot
and [archiving the last WAL segment](#replacing-a-cluster). After a failure,
check that the restored library contains the originals referenced by the
database before allowing writes.

To test a restore without touching the live claim, follow the
[recovery drill](../kubernetes/apps/observability/victoria-metrics/README.md#test-recovery).

## PostgreSQL databases

The [CNPG component](../kubernetes/components/cnpg/) restores the latest base
backup and replays archived WAL from `s3://postgres/${APP}/pg${CNPG_MAJOR}/`.
Bootstrap runs only when creating a cluster. If the archive has no usable
backup, recovery fails.

### Replacing a cluster

For a planned rebuild, stop application writes, run `SELECT pg_switch_wal();`
on the primary and verify the last WAL segment reached the archive.

Fence the old cluster before starting its replacement. Recovery sets
`cnpg.io/skipEmptyWalArchiveCheck: enabled` so the replacement can keep writing
to the same archive. Two writers can corrupt it. Use a separate destination
for clones and restore drills.

### Creating an empty database

1. Confirm the archive path is unused. In the app's database Flux Kustomization,
   add the temporary component after the base component.

    ```yaml
    spec:
        components:
            - ../../../../components/cnpg
            - ../../../../components/cnpg/initdb
    ```

2. Wait for the first successful base backup and verify continuous WAL
   archiving and the recovery window on the app's Barman `ObjectStore`.
3. Remove `cnpg/initdb` so future rebuilds recover the data. The
   `PostgresInitdbBootstrap` alert fires if the component remains enabled for
   an hour after a backup becomes available.

Leaving `cnpg/initdb` enabled on a rebuild creates an empty database. Its
empty-archive check protects existing backups from being overwritten.

## Recovering the buckets from R2

Recovery needs only R2 and 1Password. The `restic-r2` item holds the Restic
passwords and recovery notes. Use `KOPIA_PASSWORD` from the `kopiur` item to
open the recovered Kopia repository.

1. Keep the cluster from writing to the buckets until recovery is finished.
2. Restore the latest snapshot of each Restic repository to a temporary directory.
   TrueNAS backs up from a ZFS snapshot, so the files are under
   `/mnt/cauldron/<bucket>/.zfs/snapshot/<name>/s3data`.
3. Create empty `postgres` and `kopiur` buckets on the new S3 server and upload the
   contents of each `s3data` directory through the S3 API. Don't copy the files into
   the TrueNAS dataset, because its S3 service keeps its own metadata.
4. Point `tank.internal` at the server and update the `truenas-s3` 1Password item with
   its access key. If the endpoint changes, also update the
   [ObjectStore](../kubernetes/components/cnpg/objectstore.yaml) and
   [ClusterRepository](../kubernetes/apps/kopiur-system/kopiur/repository/clusterrepository.yaml).
5. Check that the `kopiur` repository lists snapshots, then bootstrap the cluster.

Kopia can't open the restored `kopiur` files as a filesystem repository, because it
names files differently there than in S3.

On 25 December 2026, both Restic repositories passed an integrity check and sample
files matched the originals. The recovered Kopia catalog opened and listed its
snapshots. A full rebuild from R2 hasn't been tested.
