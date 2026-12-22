# VictoriaMetrics evaluation

VMAgent scrapes the converted monitors and probes into VMSingle. Prometheus
continues scraping and evaluating rules for comparison. Grafana, Kromgo,
Rook and Prometheus Adapter query VMSingle. Grafana keeps the original
Prometheus store available as `prometheus-history` until retirement.
Both collectors contact the targets, including the SNMP devices. VMAgent
writes scraped samples and VMAlert writes rule results to VMSingle.
The Enterprise evaluation retains one year of data with five-minute resolution after 30 days and hourly
resolution after 180 days.

## Verify native scraping

1. Confirm both monitoring HelmReleases are Ready and the Prometheus
   resource no longer has a remote write destination. Check VMAgent targets
   via `kubectl -n observability port-forward service/vmagent-victoria-metrics 8429:8429`
   at <http://localhost:8429/targets>. Investigate scrape errors and missing
   converted monitors, probes or scrape configs.
2. Allow the old remote write series to age out of instant queries. In
   Grafana Explore compare `sum by (job) (up)` and `up == 0` in both `prometheus` and `prometheus-history`.
   Expect extra VictoriaMetrics jobs. Check SNMP targets retain their 60s
   interval and the five nodes, etcd and kubelet are covered.
3. Check `max_over_time(probe_success{job="nfs_probe"}[1m])` returns exactly
   one healthy series in each source.

## Check the consumer switch

- Check both internal DNS and HTTPS for `prometheus.rodent.cc`. The route
  now serves VMSingle. The original Prometheus remains reachable in-cluster.
- Check `kubectl get hpa -A` for all eight NFS-dependent workloads. During
  normal NAS operation each should report `1/1` for the external metric.
  Check Grafana panels, Kromgo badges and Ceph dashboard metrics.
- Silence Operator now targets VMAlertmanager. Compare the active matchers
  in both instances at `/api/v2/silences` with the five Silence resources.
  Account for any additional manual silences before enabling delivery.

## Verify notification delivery

VMAlert evaluates converted PrometheusRules every 30 seconds unless a group
overrides the interval. VMAlertmanager receives alerts from VMAlert and Flux.
The original Alertmanager routes everything to an empty receiver.

1. Verify `alertmanager.rodent.cc` and Grafana show the same silences as
   `vmalertmanager-victoria-metrics`. Confirm the five declarative silences
   and any manual silences are active.
2. Check VMAlert's `/api/v1/rules` on port 8080 for evaluation errors.
   Compare firing alerts with `prometheus-history`. Check Watchdog reaches
   the heartbeat receiver and InfoInhibitor stays suppressed.
3. Verify webhook deliveries increase only on the new instance. Check
   `alertmanager_notifications_failed_total` and the external heartbeat.
   Flux applies the two configurations independently, so check for a gap or
   overlap while they reload.

The original stack still provides rule definitions and `alertmanager-secret`.
Transfer them before retiring that stack.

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

## Rollback

Revert the notification handover first. Confirm the original Alertmanager
has the expected silences and resumes heartbeats, and verify the VM instance
is muted. Revert the consumer switch to return the adapter, Grafana, Rook, Kromgo,
Silence Operator and the metrics route to the original stack. Keep VMSingle
and its claim. Do not restore Prometheus remote write while VMAgent is active.

## Kopiur backups

VMSingle and VLSingle own their claims. The backup Kustomizations use
the claim names `vmsingle-victoria-metrics` and `vlsingle-victoria-metrics`
for each policy, hourly schedule and restore. The operator leaves bound
claims in place. On a new claim, Kopiur populates it from the latest
snapshot or starts empty if none exists.

Before retiring Prometheus, confirm a successful snapshot for each policy
in `kubectl -n observability get snapshots.kopiur.home-operations.com`.
These are volume snapshots of running stores. Validate recovery on isolated
claims before relying on them. They only cover history already in those stores.
