# Monitoring

Argo CD deploys the `victoria-metrics-k8s-stack` chart through
`argocd/apps/platform/monitoring.yaml` into the `monitoring` namespace.
[values.yaml](values.yaml) holds overrides only; the chart's own `values.yaml`
is the reference.

| Component | What it does | Reachable at |
| --- | --- | --- |
| VMSingle | Stores metrics, 30 days | in-cluster only |
| VMAgent | Scrapes every target, writes to VMSingle | in-cluster only |
| VMAlert | Evaluates the alerting rules | `kubectl port-forward` |
| Alertmanager | Groups alerts, posts to Discord | `alertmanager.k8s.internal.smigorx.eu`, Authentik |
| Grafana | Dashboards | `grafana.k8s.internal.smigorx.eu`, Authentik |
| kube-state-metrics, node-exporter | Kubernetes object and host metrics | — |
| smartctl-exporter | Every disk's SMART data, for the disk alerts | — |
| VLSingle | Stores logs, 30 days | Grafana, *Explore → VictoriaLogs* |
| VLAgent | Ships pod logs and the host's syslog to VLSingle | — |
| VMAuth (`vmks-internal`) | Routes VMAlert's queries to VMSingle or VLSingle | in-cluster only |

The VictoriaMetrics operator turns the VM* custom resources into those
Deployments. It could also convert Prometheus-operator `ServiceMonitor`s, but
their CRDs are not installed, so a chart's own `ServiceMonitor` switch does not
work here: scrape it with a `VMServiceScrape` in
[manifests/scrapes.yaml](manifests/scrapes.yaml) instead.

## Why VictoriaMetrics, not kube-prometheus-stack

Memory. On a single node short of requestable memory, VMSingle does the job of Prometheus in a fraction of the RAM, and the chart
brings the same default rules and dashboards kube-prometheus-stack does.
Grafana, Alertmanager, kube-state-metrics and node-exporter are the same
components either way.

## The resource budget

Scheduling is by requests, not usage. This node's memory requests were at 98%
of allocatable while it used about half, so making room for this stack meant
trimming the requests (never the limits) of workloads idling far below them.

That exposed a second constraint: a Deployment with the default RollingUpdate
strategy starts its new pod *before* stopping the old one, so for a moment it
needs its request twice. With too little free, the first Authentik change after
this stack landed left the new `authentik-server` Pending, Unschedulable,
indefinitely. Hence the rule:

**On each node, free requestable memory and CPU must stay above the largest
request of any RollingUpdate Deployment that can land there** — today
`authentik-server`'s 768Mi and 200m, on *both* nodes: it is unpinned, so it can
surge onto either. A pinned Deployment's surge pod can only go to its own node.
Recreate Deployments and StatefulSets replace in place and do not count.

Paperless was named here as `fedora-server`'s constraint until it moved to NFS
and `Recreate` ([paperless/README.md](../paperless/README.md#runs-on-either-node)).
That was imprecise even then: `authentik-server` is unpinned, so its 768Mi
already exceeded Paperless's 640Mi on this node. What the move actually bought
is 640Mi of *free* requests on `fedora-server`, not a lower bar.

The *Resources* dashboard computes this as *Memory rolling-update headroom* and
*CPU rolling-update headroom*. When one goes red, its *by namespace* charts and
container table show where requests are far above use. Both count init
containers the way the scheduler does.

No container here has a CPU limit, so a lower CPU request never caps a burst.
What it changes is the share a container gets while the CPU is contended, which
on this node means during a Jellyfin transcode.

The requests trimmed so far, in case room appears to give any of them back:

| Workload | Before | After | Use when trimmed |
| --- | --- | --- | --- |
| qBittorrent | 100m / 512Mi | 50m / 256Mi | ~30m / ~60Mi |
| Forgejo | 100m / 512Mi | 50m / 256Mi | ~3m / ~100Mi |
| Nextcloud | 100m / 512Mi | 50m / 256Mi | ~7m / ~70Mi |
| immich-server | 150m / 768Mi | 50m / 768Mi | ~4m, bursts past 150m on uploads |
| immich-machine-learning | 100m / 1Gi | 50m / 512Mi | ~3m / ~230Mi |
| FlareSolverr | 100m / 512Mi | 100m / 256Mi | ~0m / ~145Mi |
| Jellyfin | 200m / 1Gi | 200m / 512Mi | ~0m / ~400Mi idle; limit stays 4Gi for transcodes |
| OnlyOffice | 150m | 50m | ~1m |
| Radarr, Sonarr | 100m each | 50m each | ~2–4m |
| Home Assistant | 100m | 50m | ~1m |

### November 2026: requests set to what is used

With a second node there was room to stop under-requesting. Requests below
use let the scheduler believe a node had space it did not, and put those pods
first in line for eviction. The rule this pass followed: the memory request
covers the 14-day p99 of the working set, the limit covers the peak with
margin, and the CPU request covers the steady rate. Spiky workloads keep a
modest request and a generous limit, so their peaks borrow free memory instead
of reserving it around the clock.

| Workload | Before | After | 14-day use (p50 / p99 / peak) |
| --- | --- | --- | --- |
| qBittorrent | 50m / 256Mi | 150m / 1Gi, limit 2Gi | ~160m; 830Mi / 1.6Gi / 1.7Gi, mostly disk cache |
| VMSingle | 50m / 192Mi, limit 1Gi | 100m / 768Mi, limit 1.5Gi | ~77m; 625Mi / 720Mi / 780Mi |
| Grafana | 160Mi, limit 512Mi | 384Mi, limit 1Gi | 355Mi / 475Mi / 505Mi — it was OOM-killed |
| Grafana sidecars (each) | 48Mi, limit 128Mi | 96Mi, limit 192Mi | 75Mi / 80Mi / 90Mi |
| VLSingle | 128Mi, limit 1Gi | 192Mi, limit 1.5Gi | 160Mi / 260Mi / 900Mi on a wide query |
| vmagent | 25m / 96Mi | 40m / 160Mi | ~32m; 130Mi / 160Mi / 180Mi |
| vlagent, vmalert, VM operator | 48 / 48 / 64Mi | 64 / 64 / 96Mi | each just above its old request |
| Argo CD application-controller | 100m / 384Mi | 150m / 512Mi | ~40m, p95 230m; 420Mi / 520Mi / 760Mi |
| authentik-worker | 150m | 200m | ~185m around the clock |
| FlareSolverr | limit 2Gi | limit 3Gi | 145Mi / 840Mi / 2041Mi — at the old limit |
| Paperless | 768Mi, limit 1Gi | 640Mi, limit 2Gi | 540Mi / 560Mi / 605Mi; the limit is for OCR |
| Yamtrack | 512Mi | 448Mi | 380Mi / 390Mi / 450Mi |
| Samba | 50m / 128Mi | 25m / 64Mi | ~0m; 10Mi / 11Mi / 32Mi |

Left as they were on purpose: Jellyfin (512Mi request, 4Gi limit: ~380Mi idle,
but 3.4Gi and three cores during a software transcode), immich-server and
immich-machine-learning (4Gi and 6Gi limits for thumbnailing and model loads),
and OnlyOffice (bursts to ~1 core). Their requests cover idle and their limits
cover the spike, which is the shape this pass aimed for everywhere else.

Traefik's come from its HelmChartConfig in
`traefik/manifests/traefik-config.yaml`: 25m / 96Mi, limit 512Mi, against ~5m
and ~50Mi (peak 115Mi). Not in Git, so not changed: k3s's own CoreDNS,
metrics-server (no memory limit), and the
VictoriaMetrics operator's `config-reloader` sidecars, which have no limit.

The CloudNativePG databases were looked at and left alone: they idle at ~10m
and ~80Mi against 100m and 256Mi, but a restart per change and a database's
sensitivity to CPU contention made the ~250m and ~450Mi not worth it until an
app needs the room.

## k3s specifics

k3s runs every control-plane component, the kubelet and kine (its SQLite
stand-in for etcd) as one process with one metrics registry, so every endpoint
serves the metrics of all of them. Two consequences:

- **The scheduler, controller manager, kube-proxy and kine are not missing.**
  Their metrics (`scheduler_*`, `workqueue_*`, `kubeproxy_*`, `kine_*`) arrive
  with the API server scrape, under `job="apiserver"`; query them in Explore.
  The chart's dedicated scrapes for them are disabled. They would only collect
  the same series again under another job label, and their "down" alerts mean
  nothing when one process runs all of them or none. Disabling them also drops
  their dashboards, which filter on those job labels.
- **The kubelet's `/metrics` is a copy of the API server's.** About 51k
  series, of which about 3k belong to the kubelet. values.yaml drops the other
  components' families from the kubelet scrape, so they are stored once rather
  than twice.

CoreDNS scrapes normally.

## Extra scrape targets

[manifests/scrapes.yaml](manifests/scrapes.yaml), for things the chart does not
know about:

- **Traefik**, whose k3s chart exposes metrics on container port 9100 without a
  Service, so it is a `VMPodScrape`.
- **Vault Secrets Operator**, behind kube-rbac-proxy, scraped with vmagent's
  ServiceAccount token. Its error counter feeds `VaultSecretsOperatorFailing`
  (see *Alerting*): nothing else notices a sealed Vault.
- **Argo CD's application controller**, on the `metrics` port it always opens
  (the chart's metrics Services are off). It provides `argocd_app_info`, every
  Application's sync and health status. The controller's NetworkPolicy already
  admits that port from any namespace.

Not in that file, because it is a workload of ours rather than a scrape of
someone else's: **smartctl-exporter**,
[manifests/smartctl-exporter.yaml](manifests/smartctl-exporter.yaml). A
privileged DaemonSet on every node, running `smartctl` against each disk once a
minute, with a `VMPodScrape` that labels its series with the `node`. It finds
disks on its own and rescans every 10 minutes, so a new disk needs no change.
It uses ~20Mi and 1-5m CPU against 5m / 32Mi, limit 128Mi.

The same DaemonSet runs **smartd** beside it, only to start SMART self-tests,
which nothing had ever run on these disks. For now only a short test runs, on
the 1st of every month at 02:00 UTC: a minute or two per disk, covering the
electronics, the heads and a sample of the surface. Long tests, which read the
whole surface (~8h for sdc), are not scheduled yet; the comment in the manifest
has a staggered schedule ready that keeps the two halves of md0 from testing at
once. The drives run the tests in firmware and log the results. The exporter
does not read that log (it runs smartctl with `--log=error` only), but smartd
does, and prints a line when a test fails; `DiskSelfTestFailed` is a
VictoriaLogs rule on that line. smartd's own messages are in the pod's logs:
`kubectl --context default -n monitoring logs daemonset/smartctl-exporter -c
smartd`. To see the schedule a config change would give, without running
anything, exec into the exporter pod and run `smartd --quit=showtests` against
the new config.

The `metrics` switches in `authentik/values.yaml`, `forgejo/values.yaml` and
`cert-manager/values.yaml` are off. Turning one on needs a scrape object here
to go with it.

## Secrets

| Vault path | Secret | Keys |
| --- | --- | --- |
| `secret/monitoring/grafana-admin` | `grafana-admin` | `admin-user`, `admin-password` |
| `secret/monitoring/grafana-oidc` | `grafana-oidc` | `client-secret` |
| `secret/monitoring/alertmanager-discord` | `alertmanager-discord` | `webhook-url` |
| `secret/authentik/oidc` | `authentik-oidc-secrets` | `grafana-client-secret` |

Write all of them **before** the first sync:

    vault kv patch secret/authentik/oidc grafana-client-secret=…

    vault kv put secret/monitoring/grafana-oidc client-secret=…   # same value
    vault kv put secret/monitoring/grafana-admin admin-user=… admin-password=…
    vault kv put secret/monitoring/alertmanager-discord webhook-url=https://discord.com/api/webhooks/…

The Authentik half goes first, with `patch`, not `put`: that path holds every
other application's client secret too, and `put` replaces it wholesale. Then
wait until VSO has copied it — `refreshAfter` is an hour — before letting the
Authentik change sync, because a `secretKeyRef` to a key that is not there yet
leaves both Authentik pods in `CreateContainerConfigError` and takes SSO down
for everything:

    kubectl -n authentik get secret authentik-oidc-secrets \
      -o jsonpath='{.data.grafana-client-secret}' | wc -c     # non-zero

Pick a non-obvious `admin-user` as well as a strong password: it is the one
account that bypasses SSO.

## Grafana and Authentik

The provider, application and an `authentik Admins`-only binding are in
`authentik/manifests/blueprints.yaml` under the `grafana.yaml` key. Grafana's
side is `grafana.ini` in values.yaml.

Roles come from the `groups` claim of Authentik's `profile` scope:
`role_attribute_path` maps `authentik Admins` to Grafana's Admin, and
`role_attribute_strict` refuses anyone it maps to nothing. That is the second
lock behind the binding, not the first — without the binding, a guest would
reach Grafana's login and only then be refused.

`oauth_auto_login` sends every visit straight to Authentik. When Authentik
itself is what is broken, the local admin account still works at
`https://grafana.k8s.internal.smigorx.eu/login?disableAutoLogin=true`.

The admin password is taken from Vault rather than generated by the chart: the
chart's `randAlphaNum` would produce a new one on every Argo CD render — the
same trap `forgejo/README.md` describes.

## Dashboards

The chart's ~40 stock dashboards are off (`defaultDashboards.enabled: false`).
Most covered things this cluster does not have (Windows, AIX and Darwin nodes,
multiple clusters, the components k3s does not split out), and the rest
answered general questions rather than this cluster's. Five hand-written ones
replace them, in Grafana's *Homelab* folder:

| Dashboard | Answers |
| --- | --- |
| **Health** (the home page) | What is broken: firing alerts, nodes not ready or cordoned, pods not ready and why, restarts and their exit reasons, OOM kills, Argo CD apps not Synced/Healthy, Vault errors from VSO, k3s certificate expiry |
| **Resources** | Will the next pod fit: requests against allocatable and rolling-update headroom, repeated per node because the scheduler budgets each node separately; requested-vs-used per namespace, and every container's usage as a share of its request and limit |
| **Node** | One host at a time, picked with the *Node* selector: CPU, memory, swap, PSI stalls, temperatures, RAID, filesystems, every disk's SMART health, disk and network |
| **Placement** | Which workloads run on which node: each node's state, requests and use, its workloads side by side with the other node's, one sortable table of every workload, and pods and requests per node over time |
| **Ingress** | Traefik: traffic, status codes, response times and bandwidth per service, and every TLS certificate's expiry |

They are plain JSON in [manifests/dashboards/](manifests/dashboards/), which
[manifests/kustomization.yaml](manifests/kustomization.yaml) turns into the
`homelab-dashboards` ConfigMap. The Grafana sidecar loads any ConfigMap in this
namespace labelled `grafana_dashboard: "1"`. A new dashboard is a new file plus
a line in the kustomization.

Provisioned dashboards cannot be saved from the UI. To change one, edit it in
Grafana, then *Export → Export as JSON* and overwrite its file here. Keep the
`uid`, so links and bookmarks keep working, and the tags, which the dashboards
use to link to each other. Health is the home page by its file name,
`health.json`.

All queries target the datasource UID `VictoriaMetrics` directly. That is the
UID the chart provisions, so the dashboards need no datasource variable.

node-exporter series carry only `instance` (`192.168.1.10:9100`), never the
Kubernetes node name, while kube-state-metrics and cAdvisor series carry `node`.
The two are joined through `node_uname_info`, whose `nodename` is the host name
and so the node name here: *Node* resolves a hidden `$instance` from it, and
*Resources* and *Placement* multiply by
`on (instance) group_left (nodename) node_uname_info{nodename=~"$node"}`. A
node-exporter query without one of those sums every host.

## Logs

VLSingle keeps 30 days of logs, and at most 8GiB of them, on a 10Gi
`local-path-core` claim. VLAgent runs on the node and sends it two things:

- **Every container's output**, read from `/var/log/pods`, tagged with
  `kubernetes.pod_namespace`, `kubernetes.pod_name` and
  `kubernetes.container_name`. A pod's logs outlive the pod. Apps that log
  JSON (Authentik, the operators) have their fields split out, `level` among
  them.
- **The host's syslog**: `/var/log/messages` (k3s itself, systemd, kernel,
  dnf) and `/var/log/secure` (sshd, sudo), tagged with `file`. These come from
  the systemd journal, which vlagent cannot read, through the rsyslog the
  Fedora host also runs. If rsyslog is ever removed from the host, these two
  stop and the journal is the only copy left.

  Syslog lines carry no year or timezone, so they are stored at the time
  vlagent read them, seconds after they were written. The exception is the
  backlog vlagent read on its first start: everything in those files from
  before 12 November 2026 08:46 UTC is stamped with that minute. Read
  positions are kept on the host in `/var/lib/vlagent-data`, so a restarted
  vlagent carries on rather than sending the files again.

Search them in Grafana under *Explore*, datasource *VictoriaLogs*, in
[LogsQL](https://docs.victoriametrics.com/victorialogs/logsql/). Words match
case-sensitively; `i(...)` ignores case:

    {kubernetes.pod_namespace="authentik"} i(error)
    {kubernetes.pod_namespace="authentik"} level:warning
    {file="/host/var/log/messages"} k3s

Logs compress about 30 to 1 (the first 220MB became 7.5MB), so the 30 days
run out long before the 8GiB.

The chart also routes VMAlert through a small VMAuth (`vmks-internal`), so a
VMRule can alert on log queries as well as metrics. VMAlert now depends on it:
if it is down, no rule is evaluated.

## Alerting

Alertmanager posts `warning` and `critical` alerts to Discord, resolved ones
included. Everything else — the default rules have plenty of `info`-level
alerts such as CPU throttling — goes to a `blackhole` receiver and is only
visible in Grafana and the Alertmanager UI. A `critical` alert suppresses the
`warning`s of the same name in the same namespace.

Rules of this cluster's own, beyond the chart's defaults, are in
[manifests/rules.yaml](manifests/rules.yaml):

- **VaultSecretsOperatorFailing** (critical): VSO has failed Vault calls in
  every 10-minute window for 20 minutes. In practice that means Vault is
  sealed, which nothing else reports, since the pod stays `1/1` by design (see
  `vault/README.md`). Every `vault-0` restart triggers it until Vault is
  unsealed.
- **Disks**, from smartctl-exporter:
  - critical: `DiskSmartFailing` (the drive's own SMART verdict),
    `DiskSmartAttributeFailing` (an attribute at its failure threshold),
    `DiskSelfTestFailed` (a self-test found an unreadable area; a
    `type: vlogs` rule on smartd's log, the only one in the file),
    `NvmeCriticalWarning`;
  - warning: `DiskBadSectors` (any pending sector, or reallocated or
    uncorrectable sectors growing), `DiskErrorLogGrowing`, `DiskLinkErrors`
    (SATA CRC errors growing: a cable or port), `NvmeMediaErrors`,
    `SsdWornOut` (90% of rated endurance), `DiskTooHot` (HDD over 50°C, SSD
    over 70°C), and `DiskSmartUnreadable` (smartctl cannot open a disk, so
    the rest are blind to it).

  Counters that were already non-zero when this went in alert on growth over
  a day rather than on their value; rules.yaml lists those baselines. The
  failure of a disk in md0 is also covered by the chart's `NodeRAIDDegraded`
  and `NodeRAIDDiskFailure`, which see the array rather than the disk.

Two of the chart's rules are off (`defaultRules.rules` in values.yaml):
`KubeMemoryOvercommit` and `KubeCPUOvercommit`. They ask whether the cluster's
requests would survive losing its largest node, which with two nodes and every
stateful workload pinned to fedora-server they never will, so the memory one
fired permanently. The *Resources* dashboard's per-node budget answers the
question that matters here. The chart's rules are not in the chart: the
`vmks-sync-job` Job fetches them and creates the VMRules, and it honours
`enabled: false` per rule.

The webhook URL is read from a file mounted from the `alertmanager-discord`
Secret (`webhook_url_file`), so it never appears in the Alertmanager config
the operator renders from Git.

### Alertmanager UI

`https://alertmanager.k8s.internal.smigorx.eu`, for `authentik Admins` only.
Alertmanager has no authentication of its own, and its UI can silence any
alert, so the chart's Ingress carries the forward-auth Middleware in
[manifests/middleware.yaml](manifests/middleware.yaml). The provider is
`forward_single`, like the arr apps' (see `arr-stack/README.md`, "Authentik"),
and is the `alertmanager.yaml` key of `authentik/manifests/blueprints.yaml`.
Its `/outpost.goauthentik.io` path is routed by the `alertmanager-outpost`
Ingress in `authentik/manifests/outpost-ingress.yaml`.

`spec.externalURL` is set to the same host, so the links Alertmanager
generates point there rather than at the pod.

This fails open the same way the arr apps do: the
`traefik.ingress.kubernetes.io/router.middlewares` string
(`monitoring-authentik@kubernetescrd`) is not validated, and a wrong one serves
Alertmanager with no authentication. After any rename:

    curl -sk -o /dev/null -w '%{http_code}\n' https://alertmanager.k8s.internal.smigorx.eu/

Anything but a redirect to Authentik means it is open.

VMAlert's UI is still not exposed:

    kubectl -n monitoring port-forward svc/vmalert-vmks 8080

## Storage

All on `local-path-ssd`, fedora-server's SSD, as static PVs in
[manifests/ssd-volumes.yaml](manifests/ssd-volumes.yaml):

| Claim | Size | Holds |
| --- | --- | --- |
| `vmsingle-vmks` | 10Gi | metrics (~1.3GiB at 30 days) |
| `vlsingle-vmks` | 10Gi | logs (capped at 8GiB by `retentionMaxDiskSpaceUsageBytes`) |
| `vmks-grafana-ssd` | 1Gi | Grafana's SQLite database: users, preferences, anything built by hand in the UI |

They moved off `local-path-core` in November 2026. They were most of the
writes to the `md0` mirror, which shares a disk with the bulk pool, and every
database on the mirror queued behind them. The SSD is not mirrored, but it also
holds the OS and k3s's datastore: losing it loses the node, and this data with
it.

The PVs are static and pre-bound by `claimRef`, with `hostPath.type:
Directory`, so a pod waits in `ContainerCreating` rather than starting on an
empty directory. That is also how the data was moved: the new pods waited
while the old directories were copied in. The operator still creates
`vmsingle-vmks` and `vlsingle-vmks` itself; the `storageClassName` in
values.yaml is what makes them bind to these PVs. The old volumes on
`/mnt/nas/core/k3s` are Released and kept as a fallback until deleted by hand.

The dashboards in `manifests/dashboards/` are re-created from Git and need no
backup. None of the claims may fall back to k3s's default `local-path` class,
which is node-local and `reclaimPolicy: Delete`.

## Argo CD notes

- `ServerSideApply=true`: the operator's CRDs exceed the 256KiB annotation
  client-side apply writes.
- `SkipDryRunOnMissingResource=true`: `manifests/` holds VM* objects whose CRDs
  arrive in the same sync.
- The operator's admission webhook is disabled. Its certificate is generated
  at render time, so it would differ on every Argo CD refresh and the app would
  never settle Synced.
- Default rules are fetched by a sync Job that runs as a PostSync hook. What
  it creates is owned by its ServiceAccount, which Argo CD tracks, so they are
  cleaned up with the app rather than orphaned.
- Grafana installs the `victoriametrics-logs-datasource` plugin from
  grafana.com at start-up, so a Grafana restart needs internet access.
- `manifests/` is a kustomization, which Argo CD detects on its own, only so
  the dashboards can stay `.json` files. Its other files are listed under
  `resources:`, so a new manifest there needs a line too.
