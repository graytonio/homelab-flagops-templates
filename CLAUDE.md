# Homelab GitOps Project - CLAUDE.md

This project uses plain GitOps with ArgoCD to manage a homelab Kubernetes deployment.
Every value lives in this repo — there is no external config source.

## Project Overview

- **Rendering**: native ArgoCD Helm sources (one wrapper chart per app under `apps/`)
- **GitOps**: ArgoCD manages all deployments
- **Source Control**: This repository is managed by ArgoCD Autopilot
- **Environment**: Production deployments to Kubernetes clusters

## Structure

```
.
├── bootstrap/          # ArgoCD bootstrapping manifests
├── projects/           # Environment definitions (AppProject, ApplicationSet)
├── apps/               # Application Helm charts and configs
│   ├── infrastructure/ # Infrastructure services
│   │   ├── external-dns
│   │   ├── external-secrets
│   │   ├── metallb
│   │   ├── longhorn
│   │   ├── traefik
│   │   ├── observability
│   │   ├── gotify
│   │   ├── reloader
│   │   └── db-operators
│   └── user-apps/      # User-facing applications
│       ├── homeassistant
│       ├── homepage
│       ├── radarr
│       ├── sonarr
│       ├── overseerr
│       ├── pirate-ship
│       ├── discord-file-sync-bot
│       └── muster           # agent workflows; see apps/muster/README.md
├── projects/           # Environment YAML files
└── readme.md
```

## Configuration Values

All configuration is written literally in each app's `values.yaml` (and, rarely,
`templates/`). There is no templating layer in front of Helm: what
`helm template <app>-production apps/<app> -n <app>` renders locally is exactly
what ArgoCD applies. Shared values are simply repeated where used:

| Value | Used for |
|-------|----------|
| `graytonward.com` | base domain for every ingress host |
| `10.0.0.90` / `10.0.0.91` | private / public Traefik LoadBalancer IPs |
| `10.0.0.92` | AdGuard DNS LoadBalancer IP |
| `10.0.0.90-10.0.0.100` | MetalLB `prod` address pool |
| `dc.graytonward.com` | public CNAME target for external-dns |
| `10.0.0.50` | TrueNAS (NFS server for media volumes, truenas-scale endpoint) |
| uid `1001` / gid `568` | NFS media ownership in pirate-ship |

Secrets are never inlined — they come from AWS Secrets Manager via
ExternalSecrets (see below); values files only reference Secret *names*.

> **History:** until 2026-11 values were injected at render time by the
> `flagops` CMP plugin from Flagsmith (`[{ env "..." }]` expressions). When the
> Flagsmith account was locked on 2026-11-06, every lookup returned 403, the
> plugin silently dropped `values.yaml`, and ArgoCD auto-synced (with prune)
> chart *defaults* — deleting coder's Postgres cluster and PVC and gotify's
> data PVC. Do not reintroduce a render-time external config source.

## Adding a New Application

### 1. Create app directory structure

```bash
mkdir -p apps/<app-name>/templates
```

### 2. Create Chart.yaml

```yaml
apiVersion: v2
name: <app-name>
description: <brief description>
type: application
version: 0.1.0

dependencies:
  - name: <dependency-name>
    repository: <helm-repo-url>
    version: <version>
    alias: <alias>  # Optional: for multi-instance deployments
```

### 3. Create values.yaml

```yaml
# App-specific configuration here, written as literal values.
# Hostnames use the base domain directly, e.g. myapp.graytonward.com
```

### 4. Create templates/ (if using Helm templates)

Place Kubernetes manifests here. Common patterns:
- `deployment.yaml`
- `service.yaml`
- `ingress.yaml`
- `secret.yaml`
- `configmap.yaml`

### 5. Set permissions

```bash
chmod 644 apps/<app-name>/*.yaml
```

## Common Helm Dependencies

### Infrastructure Dependencies

| App | Repository | Purpose |
|------|------------|---------|
| metallb | https://metallb.github.io/metallb | Baremetal LoadBalancer |
| longhorn | https://charts.longhorn.io | Block storage |
| traefik | https://traefik.github.io/charts | Ingress controller |
| cert-manager | https://charts.jetstack.io | TLS certificates |
| external-dns | https://charts.bitnami.com/bitnami | DNS management |
| observability | https://grafana.github.io/helm-charts | Monitoring |

### External Service Dependencies

Some apps use custom repositories:
- `https://charts.graytonward.com` - External service wrappers
- `https://bjw-s-labs.github.io/helm-charts/` - app-template and related

## Updating Helm Dependencies

### Automated Version Updates via Renovate

Helm version updates are managed through **Renovate PRs**:

1. Renovate automatically checks for Helm chart updates
2. Opens PRs for version changes with breaking change detection
3. Merges PRs automatically when:
   - No breaking changes detected
   - Or breaking changes addressed in PR description
4. Post-merge monitoring is automatic via:
   - ArgoCD sync verification
   - Service health check endpoints
   - Alerting if deployments fail

> **CRITICAL**: Renovate only bumps version numbers in `Chart.yaml`. It **never** updates `values.yaml`.
> For major version bumps with breaking schema changes, you **must** manually rewrite `values.yaml`
> before or alongside merging the PR, or ArgoCD will fail to sync after the merge.

**Renovate PR review workflow:**
1. Check PR title for major version bump (e.g. `1.x → 4.x` = major, research required)
2. Fetch official migration guide for the chart: `gh release list -R <org>/<repo>` or chart docs
3. Check if `values.yaml` schema changed — if so, rewrite it before merging
4. For safe (minor/patch) bumps: merge and monitor ArgoCD
5. For major bumps: prepare `values.yaml` migration on a branch, merge with the PR, then monitor

> For the full batch workflow — parallel per-PR research subagents, one-at-a-time
> merge-then-verify, ArgoCD rollout tracking, PVC-safety snapshots, and the
> render-and-diff technique for verifying major bumps — see the
> `renovate-pr-rollout` skill (`.claude/skills/renovate-pr-rollout/SKILL.md`).

### Manual Dependency Updates (if needed)

**Update all dependencies:**
```bash
# From repository root
cd apps/<app>
helm dependency update .
helm dependency list .
```

**Validate changes before merging PR:**
```bash
cd apps/<app>
helm lint .
helm template . --debug
```

## Environment Configuration

### Projects Directory

Each environment has a YAML file defining:
- `AppProject` - ArgoCD project with permissions
- `ApplicationSet` - Dynamically creates applications from `apps/**/Chart.yaml`

### ApplicationSet Template

The ApplicationSet:
1. Scans `apps/**/Chart.yaml` files
2. Creates one Application per app, named `<app>-production`, deploying to namespace `<app>`
3. Renders it as a native Helm source with `releaseName: <app>-production` and
   `skipCrds: true` (charts' `crds/` directories are never applied by ArgoCD —
   pre-install or upgrade those CRDs manually, see Troubleshooting)
4. Auto-syncs with `prune` and `selfHeal`, using server-side apply

## Secrets Management

### External Secrets Integration

Apps can sync secrets from AWS Secrets Manager via `external-secrets`:

1. Create ExternalSecret manifest in `templates/secret.yaml`
2. Reference the secret in `values.yaml`
3. Ensure `external-secrets` app is deployed first

### Secret Template Example

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: {{ include "traefik.secret.name" . }}
spec:
  secretStoreRef:
    name: default
    kind: ClusterSecretStore
  target:
    creationPolicy: Owner
    deletionPolicy: Retain
  data:
    - secretKey: ADMIN_TOKEN
      remoteRef:
        conversionStrategy: JSONPatch
        key: traefik-admin-token
        property: token
```

## Troubleshooting

### ArgoCD Sync Issues

**Sync stuck or failed:**
```bash
kubectl -n argocd get application <app-name> -o yaml
```

Check for:
- Resource conflicts (ignoreDifferences not enough)
- Missing dependencies (wait for other apps to deploy)
- CRD conversion webhook issues (common with Bitnami charts)
- Stale CRDs after a chart major bump (see below)

**"field not declared in schema" / sync status `Unknown`:**
Helm never upgrades CRDs already installed in the cluster, even on a major
version bump — it only installs ones that are missing. If a chart's new
manifests use fields the live CRD schema doesn't have, ArgoCD's comparison
fails outright (sync status `Unknown`, a `ComparisonError` condition) or, once
partially fixed, `SyncError` naming the still-missing fields. The workload
itself isn't affected until the sync completes, so this is a stuck sync, not
a live incident. Fix: pull the new chart version, apply its `crds/*.yaml`
directly (`kubectl apply --server-side --force-conflicts -f
new/<chart>/crds/<file>.yaml`), diff against the live CRD first to confirm
the change is additive. A chart's own CRDs can add fields across more than
one version, so re-check the sync error after each apply — don't assume one
pass covers everything. See the `renovate-pr-rollout` skill for the full
case study (postgres-operator v1→v2).

**`spec.strategy.rollingUpdate: Forbidden` after a chart adds `type: Recreate`:**
When a chart version starts setting `spec.strategy.type: Recreate` on a
Deployment that is live with the default `RollingUpdate`, the sync fails with:
```
Deployment.apps "<name>" is invalid: spec.strategy.rollingUpdate: Forbidden:
may not be specified when strategy `type` is 'Recreate' (retried 5 times)
```
The chart's manifest sets `type: Recreate` but does not null out the
`rollingUpdate` block, and ArgoCD's strategic-merge apply *retains* the block
already on the live object — so the merged result is invalid. Nothing is
broken: the old ReplicaSet keeps running, so this is a stuck sync, not an
incident. Fix by patching the live object so both fields change atomically:
```bash
kubectl -n <ns> patch deployment <name> --type merge \
  -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
```
Confirm the apply now validates before re-syncing — a server-side dry run
proves it without touching anything:
```bash
kubectl -n <ns> patch deployment <name> --type merge --dry-run=server \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"<c>","image":"<new-image>"}]}}}}' \
  -o jsonpath='{.spec.strategy}{"\n"}'
```
No repo change is needed — once the live object is correct, future syncs match.

> **CRITICAL — ArgoCD will NOT retry on its own after this.** The operation
> exhausts its 5 retries and stops; `selfHeal` does *not* re-attempt a failed
> sync for the same revision. `.status.reconciledAt` keeps advancing (ArgoCD is
> refreshing fine) while `.status.operationState.finishedAt` stays frozen at the
> original failure — **always compare those two timestamps** before assuming a
> fix didn't work. The `SyncError` condition also persists verbatim from the
> pre-fix attempt, so it will keep describing a problem you already fixed.
> A `argocd.argoproj.io/refresh=hard` annotation is **not** enough (it refreshes,
> it does not sync). Recovery needs an explicit manual trigger (below), the
> ArgoCD UI's Sync button, or a new commit on `main` giving the app a fresh
> target revision.

**Trigger sync without argocd CLI** (use when `argocd` binary is unavailable):
```bash
kubectl patch application <app-name> -n argocd --type merge \
  -p '{"operation":{"initiatedBy":{"username":"admin"},"sync":{"revision":"HEAD"}}}'
```

**Force sync (with argocd CLI):**
```bash
kubectl -n argocd argocd app set <app-name> --sync-policy-prune=false
kubectl -n argocd argocd app sync <app-name>
```

**Watch sync status:**
```bash
kubectl -n argocd get application -w
# Or for a single app:
kubectl -n argocd get application <app-name> -o jsonpath='{.status.sync.status} {.status.health.status}'
```

**Checking which git revision an Application synced:**
Applications use a single `spec.source`, so the synced revision is
`.status.sync.revision`. (Before 2026-11 they were multi-source, which leaves
that field empty and records the revision at
`.status.history[-1:].revisions[0]` instead — reading both covers either case.)
```bash
kubectl -n argocd get application <app-name> \
  -o jsonpath='{.status.sync.revision}{.status.history[-1:].revisions[0]}'
```
When scripting "did my merge land" checks, compare this against the merge
commit SHA (`gh pr view <n> --json mergeCommit -q '.mergeCommit.oid'`), and
also require `.status.sync.status == Synced`,
`.status.health.status == Healthy`, and
`.status.operationState.phase == Succeeded` together — ArgoCD's aggregate
"Healthy" status can lag a few seconds behind reality (check
`kubectl get pods` directly), and StatefulSet/DaemonSet rollouts (e.g.
ArgoCD's own redis-ha-server, observability's Alloy) can sit at
"Progressing" for several minutes during ordinal-by-ordinal replacement —
normal, not a failure, as long as no pod is actually crash-looping.

**Verifying a change renders what you expect — render with ArgoCD's own Helm version:**
`argocd-repo-server` bundles its own Helm (v4.3.3 with ArgoCD v3.6.7, seen
2026-12-16; it can change with every ArgoCD bump, so always check with
`kubectl -n argocd exec deploy/argocd-repo-server -c argocd-repo-server -- helm version --short`).
Helm minor versions differ in edge cases (e.g. a `null` value overriding a
subchart default was kept by one 4.x release and dropped by another), so a
local `helm template` on a different version can disagree with production.
The reliable pre-merge check is: render with the matching Helm version, then
`kubectl diff --server-side` the output against the live cluster:
```bash
helm dependency build apps/<app>
helm template <app>-production apps/<app> -n <app> \
  $(kubectl api-versions | sed 's/^/-a /') > /tmp/render.yaml
yq eval 'select(.kind != null) | .metadata.namespace = (.metadata.namespace // "<app>")' \
  /tmp/render.yaml | kubectl diff --server-side --force-conflicts -f -
```
Expected noise: Helm hook resources (`helm.sh/hook` — ArgoCD runs these as
sync hooks, so they never exist as live objects) and kubectl's
`last-applied-configuration` annotation. Anything else is a real change.

**ArgoCD caches rendered manifests per git revision.** If a render was wrong
because of something outside git (a broken Helm repo, a transient fetch
failure), fixing the cause does not fix the Application — it keeps applying
the cached bad render until a new commit or a hard refresh:
`kubectl -n argocd annotate application <app> argocd.argoproj.io/refresh=hard --overwrite`.
Failed renders are cached too (`Manifest generation error (cached)`).

**ArgoCD redis-ha deadlock (all apps stuck at sync `Unknown`, `failed to list refs: EOF`):**
If the Redis master pod dies and sentinel failover aborts (`-failover-abort-no-good-slave`),
`argocd-redis-ha-server-0` restarts forever trying to replicate from the dead
master, and because the StatefulSet is `OrderedReady`, ordinals 1 and 2 are
never recreated. Redis is only a cache (emptyDir), so the fix is
`kubectl -n argocd delete pod argocd-redis-ha-server-0`; it re-bootstraps as
master and the others follow. This hid the Flagsmith outage for 19 days in
2026-11 — if many apps go `Unknown` at once, check redis first.

**A controller crash-loops with `too many open files`:**
That is almost always the node's inotify instance limit, not file descriptors.
`fs.inotify.max_user_instances` is a per-user pool shared by *every* root
process on a node (k3s, containerd, and all root containers), and the Ubuntu
default of 128 is easily exhausted; whichever file-watching controller asks
next exits. The `node-tuning` app (`apps/node-tuning`) raises it on every
node via a privileged DaemonSet — tune the values in its `values.yaml`, never
by hand on a node. Check the live value with
`kubectl -n observability exec <node-exporter-pod> -- cat /host/proc/sys/fs/inotify/max_user_instances`.

**postgres-operator (Spilo) rejects `sslmode=disable`:**
The Zalando postgres-operator's Spilo image ships a `pg_hba.conf` with `hostssl`-only rules — any connection
string using `sslmode=disable` gets rejected outright (`pg_hba.conf rejects connection ... no encryption`),
even though the app-side driver may retry indefinitely without a clear top-level error in `kubectl get pods`
(shows as a crash-looping/retrying app container, not a Postgres-side failure). Use `sslmode=require` (or omit
`sslmode` entirely, which most drivers default to something SSL-compatible like `prefer`) in any
`CONNECTION_URL`-style DSN pointed at a `postgresql` CRD-backed database in this cluster.

**A postgres-operator image bump rolls EVERY managed Postgres cluster:**
Bumping the operator (even a patch, e.g. v2.0.1 → v2.0.2) makes the new operator
pod re-evaluate every `postgresql` CR it manages and perform a rolling update on
each — it recreates the master pod of **all** clusters, in parallel, within
seconds of starting:
```
performing rolling update  cluster-name=gotify/gotify-postgresql
cannot perform switch over before re-creating the pod: no replicas
recreating old master pod "gotify/gotify-postgresql-0"
```
Every cluster in this repo (`coder`, `gotify`, `pirate-ship`) runs a **single
pod with no replicas**, so there is no failover — this is a real, simultaneous
outage of all three databases, observed at ~88s. Dependent apps generally
survive it (their drivers reconnect; the app pods do not restart), and PVCs are
untouched, but plan for it:

- **Never rate a postgres-operator bump "safe to merge" off a chart diff.** This
  behavior lives in the operator's runtime, not in `values.yaml`, `templates/`,
  or the CRDs — a clean three-way chart diff showing only image tags tells you
  nothing about it. Treat every operator bump as the **highest** risk tier and
  merge it off-peak.
- Watch `kubectl get pods -A | grep postgresql` immediately after the sync
  completes, not just the ArgoCD status — ArgoCD reports `Synced/Healthy` for
  `db-operators-production` while the databases underneath are still
  `ContainerCreating`.
- Verify data continuity afterward by diffing PVC `volumeName` + creation
  timestamp against a pre-merge baseline, **and** by querying a database
  directly (e.g. `kubectl -n gotify exec gotify-postgresql-0 -c postgres --
  psql -U postgres -d gotify -tAc "select count(*) from
  information_schema.tables where table_schema='public';"`). A matching PVC name
  alone proves nothing — see the `renovate-pr-rollout` skill's Phase 4.

### Common Chart Issues

**Bitnami external-dns:**
- Use alias pattern: `repository: {... alias: <name>}`
- Requires two deployments (public + private)
- Uses sidecar webhook for AdGuard integration

**Longhorn:**
- May need storageclass permissions
- Verify Node affinity settings
- Ingress host is `longhorn.graytonward.com`
- **No backup target is configured** (`backuptargets.longhorn.io/default` is
  unavailable) — a deleted PVC is unrecoverable. Volumes use reclaim policy
  `Delete`, so pruning a PVC (or a `postgresql` CR, whose operator deletes its
  PVC) destroys the data immediately.

**Traefik (v36+):**
- JSON schema validation is strict — unknown properties in values.yaml fail the sync
- `ports.web.redirections` renamed to `ports.web.http.redirections` in v36+
- Sub-chart aliased blocks (e.g. `privateingress:`, `publicingress:`) are validated against the Traefik chart's JSON schema — do not put custom keys (like `host:`) inside them. Instead, use a top-level `hosts:` key in your wrapper chart's `values.yaml` and reference it from `templates/ingress.yaml` as `{{ .Values.hosts.private }}`.

**k8s-monitoring (Grafana, v4):**
Major schema rewrite from v1 → v4. See migration section below.

**ArgoCD bootstrap:**
- Large CRDs (e.g. `applicationsets.argoproj.io`) exceed the 262KB client-side apply annotation limit
- The `bootstrap/argo-cd.yaml` Application **must** have `ServerSideApply=true` in syncOptions
- `repository.credentials` key in argocd-cm was removed in v3; use labeled `repo-creds` Secrets instead

**Release-name-dependent resource naming (app-template and similar charts):**
- ArgoCD Application/Helm release names in this repo are typically `<app>-production`, not just `<app>`.
- Helm's default fullname template uses `<release-name>-<chart-name>` (or just `<release-name>` if it already contains the chart name) unless `fullnameOverride` is set.
- Any app that does **not** set `fullnameOverride` will therefore get resources named with the `-production` suffix baked in — e.g. a PVC ends up `gotify-production-data`, not `gotify-data`.
- This matters for any major-version migration that pins/renames resources (e.g. bjw-s app-template v5's `forceRename`): compute the pinned name using the **actual live release name**, then verify it against the real cluster resource (`kubectl get pvc -n <namespace>`) before merging — a mismatch here silently orphans the old PVC. See the `renovate-pr-rollout` skill for the full render-and-diff verification technique.

### AppOrder Dependencies

Some apps must deploy in order:
1. **metallb** - Load balancer first
2. **longhorn** - Storage
3. **external-secrets** - Secret syncing
4. **external-dns** - DNS (depends on adguard)
5. **traefik** - Ingress (depends on cert-manager)
6. **Apps** - Deploy after infrastructure

## Git Workflow

### Before committing changes

```bash
# Validate Helm charts
cd apps/<app>
helm lint .

# Test rendering
helm template . --debug

# Diff against live with ArgoCD's Helm version (see Troubleshooting)
```

### Commit guidelines

- Update `.gitignore` if needed
- Add `Chart.lock` when dependencies change
- Include both `Chart.yaml` and `values.yaml` in commits
- Keep templates in a `templates/` subdirectory

## CI/CD Integration

This repo is managed by ArgoCD Autopilot. Changes trigger:
1. Git push
2. ArgoCD detects changes
3. ApplicationSet creates/updates Applications
4. ArgoCD renders each app with native Helm
5. Deployments sync to clusters

## Quick Reference

| Task | Command/Location |
|------|------------------|
| View deployed apps | `kubectl get apps -n argocd` |
| Check ArgoCD status | `kubectl -n argocd get application -A` |
| Trigger manual sync | `kubectl patch application <name> -n argocd --type merge -p '{"operation":{"initiatedBy":{"username":"admin"},"sync":{"revision":"HEAD"}}}'` |
| List Helm dependencies | `helm dependency list apps/<app>/` |
| Render Helm chart | `helm template <app>-production apps/<app>/ -n <app>` |
| Hard-refresh an app (drop cached render) | `kubectl -n argocd annotate application <name> argocd.argoproj.io/refresh=hard --overwrite` |
| Check ApplicationSet | `kubectl -n argocd get applicationset production -o yaml` |
| Pre-install a CRD (server-side) | `curl -sL <crd-url> \| kubectl apply --server-side -f -` |

## Support

For issues:
1. Check ArgoCD diff view for sync issues
2. Review Helm logs in Kubernetes
3. Check `projects/production.yaml` for the ApplicationSet template

---

## Helm Upgrade Assessment

### Check for Available Updates

Run this to find all apps with newer versions available:

```bash
cd /home/graytonio/repos/homelab-flagops-templates/apps
for dir in */; do
  if [ -f "$dir/Chart.yaml" ]; then
    name=$(basename "$dir")
    echo "== Checking $name =="
    # Check for new versions available
    repo=$(grep "repository:" "$dir/Chart.yaml" | head -1 | awk '{print $2}')
    current=$(grep "version:" "$dir/Chart.yaml" | grep -v "^apiVersion" | awk '{print $2}')
    if [ -n "$repo" ] && [ -n "$current" ]; then
      chart=$(basename "$dir")
      echo "Current: $current from $repo"
      # Find latest version
      latest=$(curl -s "https://$repo/charts/$chart/index.yaml" | \
        grep -E "^name:|^version:" | grep "name: $chart" | grep -v "^name: [a-z]*$chart" | \
        head -1 | awk '{print $2}' | head -1)
      if [ -n "$latest" ] && [ "$latest" != "$current" ]; then
        echo "Latest: $latest (diff: $(echo $latest $current | tr ' ' '\n' | sort | uniq | tail -1))"
      fi
    fi
    echo ""
  fi
done
```

### Least Disruptive Upgrade Strategy

**Priority order (safe to upgrade):**

1. **Low risk** - Non-critical infrastructure (logging, monitoring):
   - `observability` (k8s-monitoring)
   - `gotify` (notification server)
   - `homepage` (web portal)

2. **Medium risk** - Configuration-focused services:
   - `reloader` (configmap watcher)
   - `discord-file-sync-bot`
   - `pirate-ship` (servarr)

3. **Higher risk** - Core infrastructure:
   - `metallb` (load balancer) ⚠️ **Never upgrade during traffic**
   - `longhorn` (storage) ⚠️ **Requires storageclass changes**
   - `external-dns` ⚠️ **DNS record management**
   - `external-secrets` ⚠️ **Secret syncing**
   - `traefik` (ingress) ⚠️ **Route changes during deploy**

4. **Highest risk** - Stateful dependencies:
   - `db-operators` ⚠️ **Database migration concerns**

**Renovate workflow:**
1. Renovate PR opens → review breaking change notes
2. Check ArgoCD diff for expected changes
3. For low/medium risk: merge PR, monitor ArgoCD
4. For high risk: merge in off-peak hours, verify services

**Renovate handles:**
- Dependency version checking
- Breaking change detection
- PR merging when safe
- Post-merge deployment monitoring

**Manual upgrade command (if needed):**
```bash
helm dependency update apps/<app>/
git add apps/<app>/Chart.yaml apps/<app>/Chart.lock
git commit -m "chore: upgrade <app> to v<version>"
git push  # Triggers ArgoCD sync
```

---

## Major Version Migration Notes

### k8s-monitoring v1 → v4 (Grafana)

Complete schema rewrite. Key changes:

| v1 key | v4 key |
|--------|--------|
| `externalServices.prometheus` / `externalServices.loki` | `destinations.<name>` map |
| `metrics.enabled` / `metrics.cost.enabled` | `clusterMetrics.enabled: true` + `collector: alloy` |
| `logs.pod_logs.enabled` | `podLogsViaLoki.enabled: true` + `collector: alloy-logs` |
| `logs.cluster_events.enabled` | `clusterEvents.enabled: true` + `collector: alloy-logs` |
| `alloy` / `alloy-logs` top-level keys | `collectors.alloy` / `collectors.alloy-logs` map |
| `prometheus-operator-crds` dependency | Removed entirely |

Every feature block (`clusterMetrics`, `hostMetrics`, `podLogsViaLoki`, `clusterEvents`) **must** have an explicit `collector:` field.

`alloy-logs` **must** include `presets: [filesystem-log-reader, daemonset]` or pod log collection fails.

**Alloy Operator CRD bootstrap problem:**
v4 uses the `collectors.grafana.com/Alloy` CRD managed by the alloy-operator. ArgoCD will refuse to sync ("synchronization tasks are not valid") if this CRD doesn't exist yet because the operator and CRs are in the same Helm release. Fix: pre-install the CRD manually:
```bash
curl -sL "https://github.com/grafana/alloy-operator/releases/download/alloy-operator-0.5.2/collectors.grafana.com_alloy.yaml" \
  | kubectl apply --server-side -f -
```

**extraConfig `forward_to` references:**
In v4, destination names are used directly (with hyphens converted to underscores) in Alloy config:
```alloy
# destination named "grafana-cloud-prometheus" becomes:
forward_to = [prometheus.remote_write.grafana_cloud_prometheus.receiver]
```
Old v1 internal component names like `prometheus.relabel.metrics_service.receiver` no longer exist.

**extraConfig discovery components:**
v4 does not provide global `discovery.kubernetes` components. If your `extraConfig` scrapes services or pods, declare them explicitly at the top of `extraConfig`:
```alloy
discovery.kubernetes "services" {
  role = "service"
}
discovery.kubernetes "pods" {
  role = "pod"
}
```

---

### Traefik v36+ Schema Changes

- `ports.web.redirections` → `ports.web.http.redirections`
- Sub-chart alias blocks (`privateingress:`, `publicingress:`) are validated against Traefik's JSON schema. Never add non-Traefik keys (e.g. `host:`) directly inside these blocks. Use a top-level `hosts:` block in the wrapper chart's `values.yaml`:

```yaml
# values.yaml (wrapper chart level, not inside alias block)
hosts:
  private: traefik.private.graytonward.com
  public: traefik.public.graytonward.com

privateingress:
  ports:
    web:
      http:
        redirections:
          entryPoint:
            to: websecure
            scheme: https
            permanent: true
```

---

### ArgoCD v2 → v3 Upgrade Procedure

**Pre-upgrade steps (do before merging PR):**

1. Update **both** the image tag AND the install manifest URL in `bootstrap/argo-cd/kustomization.yaml`:
   ```yaml
   images:
   - name: quay.io/argoproj/argocd
     newTag: v3.3.6   # update image tag

   resources:
   - https://raw.githubusercontent.com/argoproj/argo-cd/v3.3.6/manifests/ha/install.yaml  # must match!
   ```

2. (No other image edits needed — the `images:` transformer retags every `quay.io/argoproj/argocd` container.)

3. Migrate `repository.credentials` (removed in v3). Create a `repo-creds` labeled Secret before merging:
   ```bash
   kubectl create secret generic argocd-github-repo-creds \
     -n argocd \
     --from-literal=type=git \
     --from-literal=url=https://github.com/ \
     --from-literal=username=<git-username> \
     --from-literal=password=<git-token> \
     --dry-run=client -o yaml \
     | kubectl label --local -f - argocd.argoproj.io/secret-type=repo-creds -o yaml \
     | kubectl apply -f -
   ```
   Then remove the `repository.credentials` literal from the `argocd-cm` configMapGenerator.

4. Ensure `bootstrap/argo-cd.yaml` has `ServerSideApply=true` in syncOptions (required for large v3 CRDs):
   ```yaml
   syncPolicy:
     syncOptions:
     - allowEmpty=true
     - ServerSideApply=true
   ```

**Post-upgrade:**
- Watch the `argo-cd` application sync; it self-manages so it will rolling-restart its own pods
- If sync gets stuck on CRD size limit error, apply ServerSideApply patch to the live Application:
  ```bash
  kubectl patch application argo-cd -n argocd --type merge \
    -p '{"spec":{"syncPolicy":{"syncOptions":["allowEmpty=true","ServerSideApply=true"]}}}'
  ```

---

## Current Deployed Versions (as of 2026-04-02)

| App | Version |
|-----|---------|
| ArgoCD | v3.3.6 |
| k8s-monitoring | 4.0.0 |
| traefik (public + private) | v39.x |
| longhorn | (latest at time of upgrade) |
| external-secrets | v2.x |
| postgres-operator | (latest at time of upgrade) |

---

*Last updated: 2026-04-02*

## Tool Permissions

Curl commands are enabled for fetching release notes, Helm chart indexes, and external documentation. Use curl with these patterns:

- `curl -sL <url>` - Fetch release notes and documentation
- `curl -s <url>` - Fetch raw YAML/JSON data
- `curl -s --retry 3 --retry-delay 2 <url>` - Retry failed requests

Curl is safe to use for:
- Fetching GitHub release notes
- Checking Helm repository indexes
- Getting external documentation
- Validating API responses

Never use curl to:
- Upload sensitive data
- Send requests to untrusted endpoints without review
- Bypass authentication requirements

## GitHub CLI for PR Research

When researching PRs and their changes, always use the GitHub CLI (`gh`) instead of fetching directly from GitHub URLs:

- `gh pr view <number> --json title,createdAt,state,url -q '.title'`
- `gh pr diff <number> --name-status` - See what files changed
- `gh pr list --state all` - List all PRs

Use `gh` because:
- It provides structured JSON output for parsing
- It's faster than browser-based fetches
- It respects your auth token for private repos
- The CLI tool can be called repeatedly without rate limiting issues