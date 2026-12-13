# Standalone Worker Fleet

Run Oxy's durable orchestrator as a separate Deployment so HTTP frontends
and queue workers scale independently.

Background and protocol design live in the oxygen-internal repo:

- PR oxy-hq/oxygen-internal#2409 (`feat/worker-fleet-separation`)
- `internal-docs/worker-fleet.md` on the same branch — the canonical
  dev/operator guide

The chart pieces below mirror that guide; if the two disagree, the
oxygen-internal doc wins.

## When to enable

| Mode | Chart config | Use when |
| --- | --- | --- |
| Single-instance | `worker.enabled: false` | Local dev / single-node. The `ide` StatefulSet drains the queue in-process. |
| HA (default) | `worker.enabled: true` | Production. The `ide` keeps its in-process workers and drives the compile / global queue; the worker fleet drains the `agentic_task_queue` and scales on queue depth independently of HTTP. |

Both deployments must point at the **same Postgres**. The durable queue
(`agentic_task_queue`) is the only coordination surface.

## Topology

```
+--------------------+         +--------------------+
| oxy serve (ide)    |         | oxy worker         |
| (StatefulSet x1)   |         | --health-port 8081 |
|                    |         | (Deployment xN)    |
|  HTTP + in-process |         |  Drains queue via  |
|  workers + compile |         |  SKIP LOCKED       |
+---------+----------+         +---------+----------+
          |                              |
          +----------+ Postgres +--------+
                     |
              agentic_task_queue
```

(A stateless `oxy serve --no-workers` fleet — see `serveFleet.*` — fronts the
compiled read paths in the full HA topology; it too drains nothing and leans on
the worker fleet + the `ide` for queue work.)

## Enabling

The worker fleet is on by default (prod-style HA). To tune it:

```yaml
worker:
  enabled: true                   # Worker Deployment renders (default)
  replicaCount: 2
```

The chart renders:

- `Deployment/{release}-oxy-app-worker` (N replicas of `oxy worker`)
- `Service/{release}-oxy-app-worker` (ClusterIP on the health port, for
  probes / in-cluster scrape only)
- `PodDisruptionBudget/{release}-oxy-app-worker-pdb` (minAvailable: 1)
- `ScaledObject/{release}-oxy-app-worker` when `worker.keda.enabled: true`
  (see "Autoscaling with KEDA" below)
- HPA when `worker.hpa.enabled: true` (see "HPA wiring" below; not together
  with `worker.keda`)

The `ide` StatefulSet is unaffected — it keeps its in-process workers and (when
`appServer.inprocGlobalWorker: true`) drives the global / compile queue.

Set `worker.enabled: false` for a single-instance install where the `ide`
StatefulSet drains the queue in-process and no worker resources are rendered.

## Key knobs (`worker.*`)

| Key | Default | Purpose |
| --- | --- | --- |
| `worker.enabled` | `true` | Master switch for the worker Deployment + Service + PDB + (optional) HPA. |
| `worker.replicaCount` | `2` | Worker pod count. Bump this OR `worker.resources` when individual workers peg. |
| `worker.image.repository` / `worker.image.tag` / `worker.image.pullPolicy` | inherited from `app.image*` | Pin worker fleet to a different image (canary). |
| `worker.healthPort` | `8081` | Port `oxy worker` binds `/healthz` + `/readyz` on. Used by both probes and the worker Service. |
| `worker.skipMigrations` | `true` | Passes `--skip-migrations` so worker replicas don't race the HTTP fleet's migrator. The HTTP StatefulSet is the canonical migrator on rollout. |
| `worker.env.OXY_WORKER_MAX_INFLIGHT` | `"32"` | Concurrent task cap per worker process. |
| `worker.env.OXY_WORKER_RECOVERY_INTERVAL_SECS` | `"30"` | Recovery loop (reaper pre-pass) cadence. |
| `worker.terminationGracePeriodSeconds` | `40` | Time between SIGTERM and SIGKILL. The worker's shutdown is at most 15 s at the default recovery interval (5 s health server + 10 s releasing claims), and 45 s when `OXY_WORKER_RECOVERY_INTERVAL_SECS` is below 30 (a 30 s wait for the recovery loop is added). The process then flushes telemetry (up to 5 s of metrics, 8 s per OTLP exporter, 2 s of captured stderr). Before lowering the interval below 30, set `60` (one OTLP exporter configured) or `70` (two). |
| `worker.pdb.enabled` | `true` | PDB so node rollouts don't drain the fleet to zero. |
| `worker.keda.enabled` | `false` | KEDA `ScaledObject` on outstanding work against capacity. Needs `worker.keda.maxReplicaCount` and `worker.keda.prometheus.serverAddress`. See "Autoscaling with KEDA". |
| `worker.hpa.enabled` | `false` | Native HPA on an external queue-depth metric. Off until you wire that metric (see "HPA wiring"). Prefer `worker.keda`. |
| `worker.inheritExternalSecrets` | `true` | Mount the same `externalSecrets.envSecretNames` / `fileSecrets` the HTTP fleet sees. |

## `--skip-migrations` rationale

All fleets share a Postgres. If every worker pod on rollout tried to
run migrations, they'd race for the same `INFORMATION_SCHEMA` /
`sea_orm_migrations` rows. To avoid that:

1. The pre-install/pre-upgrade `migrate` Job (`migrations.enabled: true`,
   the default) runs the full migrator ONCE before any pod rolls, and the
   `ide` StatefulSet boots with `OXY_SKIP_MIGRATIONS=1`. (With
   `migrations.enabled: false`, the `ide` becomes the canonical migrator and
   runs the advisory-lock-guarded in-process migrator on startup instead.)
2. Worker pods skip migrations (`worker.skipMigrations: true`, the
   default) and assume the schema is already up to date.

## Autoscaling with KEDA (`worker.keda`)

Off by default, and off renders nothing. On, the chart renders a `keda.sh/v1alpha1`
`ScaledObject` named like the worker Deployment, with one `prometheus` trigger.
The trigger reads the worker's own gauges (`oxy_queue_depth_queued`,
`oxy_queue_depth_claimed`, `oxy_worker_capacity`, `oxy_metrics_scrape_db_ok`),
which each worker serves at `/metrics` on its `health` port. No exporter and no
metrics adapter are involved. The recipe, and the reason for every aggregation
in the query, is in `internal-docs/worker-fleet.md` ("Deployment recipe (k8s)").

What it scales on:

```text
(queued tasks + claimed tasks) / (sum of every worker's OXY_WORKER_MAX_INFLIGHT)
```

as a `Value` metric against `worker.keda.threshold` (default `1`). The HPA that
KEDA creates therefore asks for
`ceil(outstanding work / (OXY_WORKER_MAX_INFLIGHT x threshold))` replicas,
between `minReplicaCount` and `maxReplicaCount`.

Before turning it on:

1. **KEDA is installed.** The operator and its CRDs must be in the cluster
   first, or the release fails on an unknown kind.
2. **The workers are scraped.** A scrape of the worker pods' `health` port must
   exist, and its series must carry the `job` label in
   `worker.keda.prometheus.job` (default `vm/oxy-worker`, a VMPodScrape named
   `oxy-worker` in namespace `vm`) and the release namespace in a `namespace`
   label. Every part of the query is pinned to both, so two releases scraped
   by one job stay apart.
3. **`worker.keda.prometheus.serverAddress` is set.** Any Prometheus-compatible
   query API works (VictoriaMetrics' vmsingle and vmselect serve the same one).
   The render fails without it.
4. **`worker.keda.maxReplicaCount` is set.** It has no default, and the render
   fails without it. The bound is Postgres: every Oxy process opens its own
   pool of `OXY_DATABASE_MAX_CONNECTIONS`. Add the serve fleet at its own
   maximum, the worker fleet at this maximum, and one surge pod for each
   Deployment during a rollout, and keep the total under the server's
   `max_connections`.
5. **A GitOps controller ignores the worker Deployment's `/spec/replicas`.**
   The Deployment still renders `replicas: worker.replicaCount`, so without
   that (ArgoCD: `ignoreDifferences` plus the `RespectIgnoreDifferences=true`
   sync option) every sync puts the count back.

`minReplicaCount` defaults to `worker.replicaCount`, so turning autoscaling on
never takes the fleet below its fixed size. It must be at least 1: the metrics
come from the workers, so a fleet at 0 has nothing left to scale up on.

How it behaves when the signal is missing:

- **Empty queue.** The queue gauges have no series for a kind with no rows. The
  query turns that into `0` when every scraped worker read the database
  (`min(oxy_metrics_scrape_db_ok) == 1`), and the fleet scales in.
- **A worker could not read the database, or no worker is scraped.** The query
  returns nothing, the trigger reports an error (`ignoreNullValues: "false"`),
  and the fleet keeps its current size. After
  `worker.keda.fallback.failureThreshold` failed reads KEDA applies its
  fallback, which is also the current size (`currentReplicasIfHigher`).

Scaling in cancels work: a worker that is removed hands its claimed tasks back
to the queue and another worker starts them again. The default
`worker.keda.behavior` waits 15 minutes and then removes at most a quarter of
the fleet every 5 minutes. Keep that window at or above your p95 task duration.

Do not enable `worker.keda` and `worker.hpa` together. The render fails, because
two autoscalers on one Deployment fight over its replica count.

## HPA wiring

The native HPA predates `worker.keda` and scales on queued tasks only, which is
not enough of a signal: when the fleet keeps up, every task is claimed and the
queued count reads zero in the middle of the work. Prefer `worker.keda`.

The HPA is **off by default** because it depends on a custom external
metric. The canonical query, taken from
`internal-docs/worker-fleet.md`:

```sql
SELECT count(*) FROM agentic_task_queue WHERE queue_status = 'queued';
```

Recommended pipeline:

1. Run `prometheus-postgres-exporter` against the same Postgres your
   Oxy deployment uses.
2. Add a custom query that maps the SQL above to a metric:
   `oxy_agentic_task_queue_depth` (override via `worker.hpa.metricName`).
3. Expose the metric through your cluster's external-metrics adapter
   (e.g. `k8s-prometheus-adapter`).
4. Flip `worker.hpa.enabled: true` and tune `queueDepthThreshold` so
   scale-up fires well before the reaper's visibility timeout (default
   5 min) — that way the queue can't back up faster than scale events.

The chart renders a v2 HPA with an `External` metric and an optional
`Resource` metric (CPU) as a fallback when `worker.hpa.cpuUtilization`
is set to a non-zero percentage.

## Image pinning

By default, the worker fleet inherits the HTTP fleet's image
(`app.image` + `app.imageTag` falling back to `Chart.AppVersion`).
Override `worker.image.tag` to pin a different tag — useful for canary
rollouts where you want to shift queue drainage to a candidate image
before flipping HTTP traffic.

## Punted (intentional first-cut limitations)

These follow the limitations called out in
`internal-docs/worker-fleet.md`:

- **Stranded-run sweep**: the standalone worker's recovery loop only
  runs a reaper pre-pass. Cloud-mode multi-workspace stranded-run replay
  still requires at least one HTTP pod with in-process workers.
- **HPA observability adapter**: the chart describes the metric, but
  does not deploy the exporter or adapter. Wire those yourself.
- **Worker scrape**: the chart does not render a Prometheus Operator
  `ServiceMonitor` or a VictoriaMetrics `VMPodScrape`. Add one against the
  worker pods' `health` port; `worker.keda` depends on it.
