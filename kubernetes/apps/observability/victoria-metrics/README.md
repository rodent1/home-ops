# VictoriaMetrics evaluation

VMAgent writes samples and VMAlert writes rule results to VMSingle.
Grafana, Kromgo, Rook and Prometheus Adapter use its Prometheus API.
The Enterprise evaluation retains one year of metrics with five-minute
resolution after 30 days and hourly resolution after 180 days. VLSingle
stores logs separately. See [log verification](../README.md#verification).

The stack supplies node-exporter, kube-state-metrics, control plane scrapes,
rules and dashboards. The Helm sync job fetches default rules and dashboards
on install and upgrade. Keep its datasource UID aligned with the
[Grafana datasource](../grafana/instance/grafanadatasource.yaml).
Keep the Prometheus Operator CRDs installed. The VictoriaMetrics operator
converts monitors, probes, scrape configs and rules from other charts.

## Before retiring kube-prometheus-stack

1. Verify both backups below. Confirm the old Flux Kustomization has applied
   the prune exclusions on ExternalSecret `alertmanager`, ConfigMap
   `flux-metrics-configmap`, PrometheusRule `node-network` and ScrapeConfig
   `smartctl-exporter`. The victoria-metrics Kustomization takes ownership.
2. Complete and verify the historical backfill below before removing
   `prometheus-history`. Compare counts by job in Grafana across the oldest
   available day, yesterday and the handover. Record both original Prometheus
   and Alertmanager PVC names and UIDs. Keep those claims for rollback.
3. Confirm the sync job can fetch its sources. Flux retires the old release
   independently of the new Helm upgrade. Allow for a scrape and alerting
   gap while the new node-exporter takes over host port 9100 and the sync
   job installs rules.

## Backfill once

Run this separately from Flux after live ingestion is healthy. Prometheus
expires its oldest blocks continuously, so backfill oldest data first.
Keep both PVCs. In separate terminals, forward the two services.

```sh
kubectl -n observability port-forward service/prometheus-operated 9090:9090
kubectl -n observability port-forward service/vmsingle-victoria-metrics 8428:8428
```

Use [vmctl remote-read](https://docs.victoriametrics.com/victoriametrics/vmctl/remoteread/).
Set `START` and `END` to UTC RFC3339 timestamps. Start at the oldest retained
Prometheus sample. The end is inclusive, so stop before the earliest sample
already in VMSingle. Check actual timestamps because remote write can replay
WAL data from before deployment. Test one short range first and compare raw
labels and timestamps before continuing with disjoint ranges.

```sh
vmctl remote-read \
    --remote-read-src-addr=http://127.0.0.1:9090 \
    --remote-read-filter-time-start="${START:?set the inclusive start}" \
    --remote-read-filter-time-end="${END:?set the inclusive end}" \
    --remote-read-step-interval=minute \
    --vm-addr=http://127.0.0.1:8428
```

Record completed ranges. Check for gaps or duplicate series around the
handover and compare historical target counts against Prometheus. Pause
the import if scrape health or remote write falls behind.

## Kopiur backups

VMSingle and VLSingle own their claims. The backup Kustomizations use
the claim names `vmsingle-victoria-metrics` and `vlsingle-victoria-metrics`
for each policy, hourly schedule and restore. VMSingle uses private files, so its backup mover inherits the container UID
and the restore mover uses the identity recorded in the snapshot.
The operator leaves bound
claims in place. On a new claim, Kopiur populates it from the latest
snapshot or starts empty if none exists.

Before retiring Prometheus, confirm a successful snapshot for each policy
in `kubectl -n observability get snapshots.kopiur.home-operations.com`.
These are volume snapshots of running stores. Validate recovery on isolated
claims before relying on them. They only cover history already in those stores.

## Verify retirement

- Check the victoria-metrics HelmRelease, both exporters and sync job.
  Inspect the VMAgent targets at <http://localhost:8429/targets> after
  `kubectl -n observability port-forward service/vmagent-victoria-metrics 8429:8429`.
  Check five node-exporter and kubelet targets, etcd on 2381, the API server,
  scheduler, controller manager, CoreDNS, Flux resource metrics, SMART and SNMP.
- Confirm `max_over_time(probe_success{job="nfs_probe"}[1m])` returns one
  healthy series. Verify all eight NFS-dependent HPAs report `1/1` while
  the NAS is available. Check Grafana, Kromgo and the Ceph dashboard.
- Check VMAlert's `/api/v1/rules` on port 8080 for evaluation errors,
  including the Docker Hub, OOM, ZFS and node network rules. Check all
  five declarative silences, Watchdog delivery, InfoInhibitor suppression
  and `alertmanager_notifications_failed_total`.
- Verify the legacy operator, Prometheus and Alertmanager are gone and their
  claims remain. Leave the standalone VictoriaLogs history store in place.

## Rollback

Revert retirement to restore the old HelmRelease and history datasource.
Check Prometheus mounts the retained claim, both exporters resume scraping,
and VMAlertmanager remains the only notification sender. Verify the four
shared resources above after Flux transfers them back. Keep the VictoriaMetrics
claims and backups intact.
