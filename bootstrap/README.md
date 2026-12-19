# Restoring per-app PostgreSQL databases

The [CNPG component](../kubernetes/components/cnpg/) restores the latest base
backup and replays archived WAL from `s3://postgres/${APP}/pg${CNPG_MAJOR}/`.
Bootstrap runs only when creating a cluster. If the archive has no usable
backup, recovery fails.

## Replacing a cluster

For a planned rebuild, stop application writes, run `SELECT pg_switch_wal();`
on the primary and verify the last WAL segment reached the archive.

Fence the old cluster before starting its replacement. Recovery sets
`cnpg.io/skipEmptyWalArchiveCheck: enabled` so the replacement can keep writing
to the same archive. Two writers can corrupt it. Use a separate destination
for clones and restore drills.

## Creating an empty database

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
