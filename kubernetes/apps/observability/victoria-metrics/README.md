# VictoriaMetrics operations

The [stack](app/helmrelease.yaml) runs in `observability`. VMAgent sends
scraped samples and VMAlert sends recording rule results to VMSingle.
Grafana, Kromgo, Rook and Prometheus Adapter query its Prometheus API.
VMAlertmanager receives alerts from VMAlert and Flux.

| Store    | Ceph claim                            | Retention                                                                |
| -------- | ------------------------------------- | ------------------------------------------------------------------------ |
| VMSingle | `vmsingle-victoria-metrics` (100 GiB) | One year, five-minute resolution after 30 days and hourly after 180 days |
| VLSingle | `vlsingle-victoria-metrics` (50 GiB)  | One year or 45 GiB, whichever comes first                                |

The stack uses Enterprise features for home-lab evaluation. Keep the
Prometheus Operator CRDs installed. The VictoriaMetrics operator converts
monitors, probes, scrape configs and rules from other charts.

## After an upgrade

Check the HelmRelease and both backup Kustomizations. The Helm sync job
fetches rules and dashboards on installation and upgrade. If a dashboard
has empty panels, compare the datasource UID in the chart with the
[Grafana datasource](../grafana/instance/grafanadatasource.yaml).

```sh
kubectl -n observability get helmrelease victoria-metrics
kubectl -n observability get kustomization victoria-metrics vmsingle-victoria-metrics-backup vlsingle-victoria-metrics-backup
kubectl -n observability get daemonset
kubectl -n observability port-forward service/vmagent-victoria-metrics 8429:8429
```

- Inspect [VMAgent targets](http://localhost:8429/targets). Check node-exporter
  and kubelet on all five nodes, etcd on 2381, API server, controller manager,
  scheduler, CoreDNS, kube-state-metrics, SMART and SNMP.
- In Grafana Explore, select `prometheus`. Check `gotk_resource_info` for Flux
  resources and `max_over_time(probe_success{job="nfs_probe"}[1m])` for a
  single healthy series. While the NAS is available, `kubectl get hpa -A`
  should show `1/1` for all eight NFS-dependent workloads.
- Check VMAlert's `/api/v1/rules` on port 8080 for evaluation errors. Check
  the [declarative silences](../silence-operator/silences/silences.yaml)
  in [Alertmanager](https://alertmanager.rodent.cc), Watchdog delivery,
  InfoInhibitor suppression and `alertmanager_notifications_failed_total`.
- Verify [Kubernetes, Talos and TrueNAS log ingestion](../README.md#verification).

## Kopiur backups

The [backup Kustomizations](ks.yaml) apply the [shared policy](../../../components/kopiur/backup/snapshotpolicy.yaml)
to the operator-managed claims. Each claim, policy, hourly schedule and
restore share a name. The repository is `tank`. Check both the most recent
run and the last successful verification.

```sh
kubectl -n observability get snapshotpolicies,snapshotschedules,snapshots.kopiur.home-operations.com
kubectl -n observability describe snapshotpolicy vmsingle-victoria-metrics
kubectl -n observability describe snapshotpolicy vlsingle-victoria-metrics
```

VMSingle creates private files. Its [mover settings](backup/kustomization.yaml)
inherit the container identity for backups and the recorded identity for
restores. For permission errors, compare the snapshot's `status.recorded`
with the workload's UID and GID.

## Test recovery

The normal populator runs when a claim is created. It can start empty if
no snapshot exists. A bound claim stays in place. For a recovery drill,
require a specific successful backup and use fresh names throughout.

1. Select a successful scheduled Snapshot for each store. Record its name
   and a fixed UTC interval before the snapshot. Query that interval on the
   live store for a baseline. Include an older date for metrics.
2. Create a separate Kopiur Restore in `observability` with
   `spec.source.snapshotRef.name` set to the Snapshot resource name,
   `spec.policy.onMissingSnapshot: Fail`, `spec.credentialProjection.enabled: true`
   and `spec.target.populator: {}`. Include the VMSingle restore mover settings.
3. Create a new ReadWriteOnce `ceph-block` claim of the size above. Set its
   `dataSourceRef` to the test Restore in API group `kopiur.home-operations.com`.
   Confirm the restore succeeds and the test claim binds.
4. Start the matching store image on the test claim with the same retention
   settings and `-storageDataPath` pointing at the mount. Bind HTTP to loopback,
   omit syslog and service labels, and use pod port-forwarding. A successful
   restore returns the expected historical data.
5. Compare `count by (job) (up)` at the recorded timestamps through
   `/api/v1/query` on port 8428. On port 9428, use `/select/logsql/query`
   to compare log counts by node for the same fixed interval. Investigate
   mismatches before using the backup for recovery.
6. Remove only the test pods, then the test claims and Restore objects.
   Confirm the original claim UIDs are unchanged and scheduled backups remain healthy.

For example, forward the test pods to local ports 18428 and 19428. Use
RFC3339 UTC timestamps for `START` and `END`. Run the same queries against
the live stores via separate port-forwards and compare the sorted output.

```sh
curl -fsSG http://127.0.0.1:18428/api/v1/query \
  --data-urlencode 'query=count by (job) (up)' \
  --data-urlencode "time=${START:?}" |
  jq -e '.data.result | select(length > 0) | map([.metric.job, .value[1]]) | sort'

curl -fsSG http://127.0.0.1:19428/select/logsql/query \
  --data-urlencode "query=_time:[${START:?},${END:?}) kubernetes.pod_name:* | stats by (kubernetes.pod_node_name) count() as rows" |
  jq -se 'select(length > 0) | sort_by(."kubernetes.pod_node_name")'
```
