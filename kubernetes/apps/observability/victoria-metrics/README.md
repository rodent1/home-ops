# VictoriaMetrics evaluation

VMAgent scrapes the converted monitors and probes into VMSingle. Prometheus
continues scraping its own store, evaluating rules and serving the adapter.
Both collectors contact the targets, including the SNMP devices. Only
VMAgent writes new samples to VMSingle. The Enterprise evaluation retains
one year of data with five-minute resolution after 30 days and hourly
resolution after 180 days.

## Verify native scraping

1. Confirm both monitoring HelmReleases are Ready and the Prometheus
   resource no longer has a remote write destination. Check VMAgent targets
   via `kubectl -n observability port-forward service/vmagent-victoria-metrics 8429:8429`
   at <http://localhost:8429/targets>. Investigate scrape errors and missing
   converted monitors, probes or scrape configs.
2. Allow the old remote write series to age out of instant queries. In
   Grafana Explore compare `sum by (job) (up)` and `up == 0` in both sources.
   Expect extra VictoriaMetrics jobs. Check SNMP targets retain their 60s
   interval and the five nodes, etcd and kubelet are covered.
3. Check `max_over_time(probe_success{job="nfs_probe"}[1m])` returns exactly
   one healthy series in each source. Recording rules will only be fresh in
   Prometheus until VMAlert starts.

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

Disable VMAgent and wait for it to stop before restoring the Prometheus
remote write entry. Leave the adapter and default Grafana datasource on
Prometheus. Preserve VMSingle and its claim.
