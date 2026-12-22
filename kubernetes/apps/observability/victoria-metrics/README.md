# VictoriaMetrics evaluation

Prometheus continues to scrape, evaluate rules and serve the adapter. Remote
write copies samples to VMSingle. The evaluation uses the Enterprise image
for one year of retention with five-minute resolution after 30 days and
hourly resolution after 180 days.

## Verify live ingestion

1. Confirm the `prometheus-operator-crds`, `kube-prometheus-stack` and
   `victoria-metrics` Flux Kustomizations are Ready. Check that the VMSingle
   pod is Ready and its 100 GiB Ceph claim is Bound.
2. In Grafana Explore, compare `prometheus` and `victoria-metrics` at the same
   timestamp. Check `count by (job) (up)`, `probe_success{job="nfs_probe"}`
   and a recording rule. Account for Prometheus external labels on remote write.
3. In Prometheus, check that `prometheus_remote_storage_samples_pending`
   drains and `increase(prometheus_remote_storage_samples_failed_total[15m])`
   stays zero. Watch memory and WAL growth while the receiver starts.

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

Remove the Prometheus remote write entry and secondary Grafana datasource
first. Verify the original datasource, alerts and external metrics. Preserve
VMSingle and its claim until deciding whether to discard evaluation data.
