# Dialogporten Flux manifests summary

This repo now separates workload definitions, environment overlays, and Flux wiring to support OCI-delivered manifests.

## Structure
- `manifests/`: Bases for apps, jobs, and common config. Per-environment overlays now live under `manifests/environments/<env>/` (apps + jobs grouped by env).
- `manifests/environments/<env>/`: Env entrypoint that pulls all overlays and sets image tags.
- `manifests/apps/<app>/base/`: Canonical per-app base manifests used by environment overlays.
- `manifests/environments/<env>/apps/<app>/`: Per-env app overlays that patch app bases.
- `manifests/environments/<env>/migration/`: The database migration `Job` (`manifests/jobs/web-api-migration-job/base/`) with the env's patch and migration-bundle image tag. See [Database migrations](#database-migrations).
- `flux/syncroot/`: Bootstrap namespace + `OCIRepository` + two Kustomizations: `dialogporten-migration` selects `./environments/<env>/migration`, and `dialogporten-apps` selects `./environments/<env>` within the manifests artifact. The `at23` overlay also has the `Receiver` for on-demand reconcile, makes `dialogporten-apps` wait for its rollout (see [Rollout health in at23](#rollout-health-in-at23)), and sends rollout results to `Altinn/dialogporten` (see [Flux results in at23](#flux-results-in-at23)).
- `flux/edge-syncroot/`: Edge proxy routing (Envoy Gateway `Backend`, `BackendTLSPolicy`, `HTTPRoute`). The base uses `*.placeholder.invalid` hostnames; each `<env>` overlay patches the public hostname and the backend hostname. `tt02` and `prod` include `components/platform-apim`, which sends traffic to the old APIM through the platform-owned `platform/platform-upstream` `Backend` (and its `BackendTLSPolicy`); APIM strips the `/dialogporten` prefix, so those routes do not rewrite GraphQL paths. `dp-dis-upstream` is still rendered there, unused, so cutover is removing the component. `at23` also includes `components/maintenance`; see [Maintenance mode at the edge](#maintenance-mode-at-the-edge). Published as `dialogporten/edge-syncroot:<env>`.
- `manifests/common/base/feature-metrics-collector.yaml`: OpenTelemetry Collector that sends the web APIs' feature metrics (cost allocation) to `dp-be-<env>-applicationInsights`, since the platform collector drops logs below Warning. Its image is pinned in the manifest, not in the env `images:` block.

## Flow
1. CI publishes Flux OCI artifacts to ACR (`altinncr.azurecr.io`) on every commit to `main`, and the syncroot only when it changes. See [Syncroot publishing](#syncroot-publishing).
2. `flux/syncroot/` defines an `OCIRepository` pointing to `oci://altinncr.azurecr.io/dialogporten/dialogporten-sync` with `tag: main`.
3. Flux pulls the OCI artifact. `dialogporten-migration` runs the migration `Job` from `./environments/<env>/migration`, and `dialogporten-apps` applies `./environments/<env>` once that `Job` has completed.
4. Application container images remain on GHCR and are pinned in `manifests/environments/<env>/kustomization.yaml`. The migration bundle is pinned in `manifests/environments/<env>/migration/kustomization.yaml`.

Current environments: `at23`, `tt02`, `yt01`, `prod`.

## Syncroot publishing
The platform's syncroot Kustomization applies `flux/syncroot/<env>` and waits up to 5 minutes for everything in it to be ready, including `dialogporten-apps`. Each new syncroot artifact starts that wait, so publishing it on every commit made it time out during slow rollouts ([#108](https://github.com/Altinn/dialogporten-manifests/issues/108)).

`publish-syncroot` therefore compares `flux/syncroot` with the published `dialogporten/syncroot:<env>` artifact (`flux diff artifact`) and pushes only when they differ. Flux builds the comparison tarball without timestamps or file owners, so unchanged files match. Any comparison error, such as a missing tag, counts as a difference, and the next run retries a failed push.

The syncroot still reconciles every hour, so a failed rollout still turns it not ready.

## On-demand reconcile
The `OCIRepository` polls every 10 minutes, so a published artifact can wait up to 10 minutes before the cluster notices it. An image-tag update asks the cluster to fetch it right away ([RFC 0017](https://github.com/Altinn/altinn-platform/blob/main/rfcs/0017-on-demand-flux-reconcile.md)):

1. `workflow-update-all-image-tags.yml` dispatches `publish-flux-artifacts.yml` with the `environment` whose tags changed.
2. After the app artifact is pushed, the `Trigger Flux reconcile` step calls the shared `Altinn/altinn-platform/actions/flux/trigger-reconcile` action for that environment.
3. The action posts to the webhook endpoint of the environment, `https://ops.<env>.dis.altinn.cloud/flux-webhook`, with the job's GitHub Actions OIDC token. The DIS edge gateway checks the token and the rate limits, then forwards the request to the Flux notification-controller in the DIS core cluster.
4. The `Receiver` `dialogporten-manifests` in `flux/syncroot/at23/dialogporten-receiver.yaml` verifies the token again and asks Flux to reconcile the `OCIRepository`. The `Kustomization` follows by itself when the source reports a new revision.

The `Receiver` has type `generic-oidc` and shares no secret. It accepts a token only when it is issued to this repository (matched on the immutable numeric repository and organization ids), for `refs/heads/main`, with the webhook endpoint of its environment as audience. A token for one environment is not accepted in another.

The trigger is best effort (`continue-on-error: true`): the request only tells Flux to check its source, and the next poll still picks the artifact up if it fails. A failed trigger shows as a failed step and does not send a Slack alert.

Only `at23` is triggered today. It is the only environment on DIS core, and only its syncroot overlay has the `Receiver`, because a cluster without Flux 2.9 rejects the `generic-oidc` type. Runs without an `environment` (pushes to `main`, manual dispatch without the input) skip the trigger and rely on polling.

The trigger does not tell CI whether the rollout succeeded. Flux reports that separately ([RFC 0019](https://github.com/Altinn/altinn-platform/blob/main/rfcs/0019-flux-workflow-notifications.md)); see [Rollout health in at23](#rollout-health-in-at23) and [Release of a Flux revision](#release-of-a-flux-revision).

## Rollout health in at23
In `at23`, `dialogporten-apps` has `healthChecks` on its five `Deployment`s and a 15-minute `timeout`, patched in `flux/syncroot/at23/kustomization.yaml`. Flux then marks it `Ready` only after every `Deployment` has rolled out, and sends the `Health check passed` event that RFC 0019 uses to report a successful rollout.

- Only the `Deployment`s are checked. `wait: true` would also wait for the `ApplicationIdentity`, `ExternalSecret`, `SecretStore` and `ScaledObject` resources, because Flux treats a custom resource whose `Ready` condition is not `True` as still in progress. One that stays not ready for a reason unrelated to the release would then fail the rollout after 15 minutes. A secret or identity problem that keeps the new pods from becoming ready still fails it.
- The list must match the `Deployment`s in the at23 overlay. An unlisted `Deployment` is not checked, and a listed one that no longer exists fails every reconcile after the full timeout.
- A rollout that stops making progress fails at the `Deployment`'s 10-minute progress deadline, without waiting for the full timeout. The 15 minutes leave room for a new node plus the 5-minute startup probe window.
- While it waits, the Kustomization does not start another reconcile, so a newer artifact is applied once the current wait ends. That is kustomize-controller's default; the opt-in `CancelHealthCheckOnNewRevision` feature gate would cancel the wait instead.
- The other environments are unchanged.

## Flux results in at23
`flux/syncroot/at23/dialogporten-flux-results.yaml` sends the results of at23 rollouts to `Altinn/dialogporten` as `repository_dispatch` events ([RFC 0019](https://github.com/Altinn/altinn-platform/blob/main/rfcs/0019-flux-workflow-notifications.md)):

- The `githubdispatch` `Provider` `dialogporten-github` posts with the token in the Secret `flux-dispatch-github-token`. The platform creates that Secret in `product-dialogporten` and renews the token every 30 minutes, so this repository does not define it.
- The `Alert` `dialogporten-reconciliation` sends only the `Health check passed` event of `dialogporten-apps`, which the receiving workflow treats as a successful rollout. Its `inclusionList` leaves out progress events, each of which would start a workflow run that only records it as ignored: for example the change set at the start of a rollout, or `Dependencies do not meet ready condition`, which `dialogporten-apps` repeats every 30 seconds while the migration runs. The `Alert` leaves out `dialogporten-migration`, because the workflow would treat the migration's `Health check passed` as a successful rollout.
- The `Alert` `dialogporten-errors` sends the errors of `dialogporten-apps`, `dialogporten-migration` and the `dialogporten-manifests` `OCIRepository`, so a failed rollout, migration or source arrives as a failed result. Source errors happen before `dialogporten-apps` gets an artifact. A failed migration `Job` stays failed until it is deleted or a new image tag replaces it, so the `Alert` reports a failure at every attempt, every 10 minutes.
- Both `Alert`s set `schema_version: "1"`, `product: dialogporten`, `environment: at23`, `cluster: dis-core-at23-aks` and `repository: Altinn/dialogporten`. `ci-cd-flux-reconciliation-result.yml` in `Altinn/dialogporten` rejects events with other values.
- Setting `suspend: true` on the `Alert`s stops the events without affecting the rollout ([altinn-platform#4383](https://github.com/Altinn/altinn-platform/issues/4383)).

## Release of a Flux revision
Flux sends the result of each at23 rollout to `Altinn/dialogporten` ([RFC 0019](https://github.com/Altinn/altinn-platform/blob/main/rfcs/0019-flux-workflow-notifications.md)). The event names the artifact (`revision`, `main@sha256:<digest>`) and the commit of this repository it was published from (`originRevision`, `main/<commit>`), but not the Dialogporten release. The receiving workflow gets that from `.github/actions/resolve-release`:

1. The action reads `manifests/environments/<env>/kustomization.yaml` at that commit. Every Dialogporten image must have the same tag.
2. An at23 tag is `<version>-<short commit>`, and the action finds the full commit among the commits on Dialogporten's `main`. The other environments deploy `<version>`, which only names a release tag, and a tag can be moved. The action leaves them unmapped until release tags are immutable ([altinn-platform#4387](https://github.com/Altinn/altinn-platform/issues/4387)).

A commit cannot change, so the mapping never reads a mutable tag, and a result never gets the release of another revision. When a step fails, `app_version` and `app_commit` are empty. Before a follow-up job relies on them, compare `app_version` with the version the environment runs; Dialogporten has no endpoint for that yet.

`test-resolve-release.yml` runs the action against real commits of both repositories.

## Database migrations
New app images must not start before their database migrations have run. Two Flux Kustomizations in `flux/syncroot/base/dialogporten-flux-kustomization.yaml` read the same artifact:

- `dialogporten-migration` applies the `web-api-migration-job` `Job` from `./environments/<env>/migration` with `wait: true`, so it is `Ready` only when the `Job` has completed. `force: true` replaces the `Job` when its image tag changes, because a `Job`'s pod template is immutable.
- `dialogporten-apps` has `dependsOn: dialogporten-migration`. kustomize-controller holds back a Kustomization whose dependency reads the same source until that dependency has applied the current artifact revision, so the apps of a new revision wait for the migration of that same revision.

If the migration fails, `dialogporten-migration` is not `Ready` and `dialogporten-apps` stays on its current images, so the running pods keep serving. The `Job` retries once (`backoffLimit: 1`). The Kustomization's 30-minute `timeout` only marks it not `Ready`; the `Job` keeps running up to its `activeDeadlineSeconds` of 24 hours.

To run the migration again with the same tag, delete the `Job`. Flux recreates it on the next reconcile of `dialogporten-migration`. For the same reason, the `Job` has no `ttlSecondsAfterFinished`: a `Job` deleted by its TTL would be recreated and run again.

The migration bundle takes EF Core's migration lock, so runs that start at the same time, for example one from another deploy pipeline against the same database, apply each migration only once.

`workflow-update-all-image-tags.yml` sets the new tag in both `manifests/environments/<env>/kustomization.yaml` and `manifests/environments/<env>/migration/kustomization.yaml`.

The `Job` uses the `dialogporten-secrets` Secret and the `web-api-migration-job` ServiceAccount, and `dialogporten-apps` creates both. On a cluster that has neither yet, the first migration cannot start, and `dialogporten-apps` waits for it. When onboarding an environment, patch `dependsOn` out of `dialogporten-apps` in its `flux/syncroot/<env>` overlay for the first rollout, then remove the patch.

## Search reindex in at23
The `reindex-search-job` CronJob is only a template: it stays suspended, and its schedule (`0 0 1 1 *`) is a placeholder. A run is a `Job` created from it by hand, with the reindex arguments for that run. This needs `kubectl` access to `dis-core-at23-aks` over the VPN, with rights to create Jobs in `product-dialogporten`. In the other environments, the reindex still runs as a Container App job through Altinn/dialogporten's dispatch workflows.

Check that no run is active (`kubectl get jobs -n product-dialogporten | grep reindex-search`), then start one:

```bash
kubectl --context dis-core-at23-aks -n product-dialogporten create job --from=cronjob/reindex-search-job \
  "reindex-search-$(date -u +%Y%m%d%H%M)" --dry-run=client -o json \
  | jq '.spec.ttlSecondsAfterFinished = 86400
        | .spec.template.spec.containers[0].args = ["reindex-dialogsearch", "--resume"]
        | .spec.template.spec.containers[0].env |= map(select(.name != "OTEL_EXPORTER_OTLP_ENDPOINT" and .name != "OTEL_EXPORTER_OTLP_PROTOCOL"))' \
  | kubectl --context dis-core-at23-aks -n product-dialogporten create -f -
```

- **Arguments:** replace `"--resume"` with the run's arguments. The modes are `--full`, `--since <ISO 8601 timestamp>`, `--resume` and `--stale-only`. The options are `--stale-first`, `--batch-size`, `--workers`, `--throttle-ms` and `--work-mem-bytes`. The Altinn/dialogporten janitor README describes them; the dispatch workflow defaults are a batch size of 2000 and 4 workers.
- **Progress:** `kubectl logs -f job/<name>`. The command removes the OTLP endpoint from the `Job` so the janitor logs to stdout. With the endpoint set, its logs go to the platform collector, which drops everything below Warning, so progress would not show anywhere.
- **Time limit:** the at23 `Job` has an `activeDeadlineSeconds` of 600. For a longer run, add `| .spec.activeDeadlineSeconds = <seconds>` to the `jq` filter. An interrupted run continues with `--resume`.
- **Cancel:** `kubectl delete job <name>`. The pod stops, and a later `--resume` run picks up the rebuild queue.
- **Capacity:** the container requests 4 CPUs and 8 GiB. If the pod stays `Pending`, no node has that much free.
- **Cleanup:** `ttlSecondsAfterFinished` deletes the finished `Job` after a day. Flux does not manage these Jobs, so it does not recreate them.

## Workflow failure alerts

- `workflow-update-all-image-tags.yml` updates tags from `repository_dispatch` and explicitly dispatches `publish-flux-artifacts.yml` after pushing a change. Its failure notification depends on the entire update job, including input validation and the publish dispatch.
- `publish-flux-artifacts.yml` runs on pushes to `main` and manual dispatch. Its failure notification waits for `publish-syncroot`, `publish-edge-syncroot`, and `publish-app-manifests`, reports all three results, and sends one alert if either job fails.
- Both use `workflow-send-ci-cd-status-slack-message.yml`, following Dialogporten's CI/CD Slack convention. The reusable workflow needs `SLACK_BOT_TOKEN` and `SLACK_CHANNEL_ID_FOR_CI_CD_STATUS` available to this repository; see [Failure notifications](../README.md#failure-notifications) for setup.
- Alerts contain operation context and a link to the failing run. They run without checkout or tool installation, JSON-encode dynamic text, and fail visibly on Slack delivery errors. Successful, skipped, and cancelled runs remain silent.

Change-maintenance rules are defined in `AGENTS.md`.

## Routing
Public traffic reaches Dialogporten through the edge proxy for `platform.<env>.altinn.cloud`,
which owns the `/dialogporten` mount point and forwards to
`dialogporten.<env>.dis-core.altinn.cloud`. Dialogporten is not published through APIM on
dis-core. The edge forwards web API paths with the prefix (`/dialogporten/api/...`,
`/dialogporten/health/...`), and the web APIs remove it themselves with
`UsePathBase("/dialogporten")`, which leaves unprefixed paths unchanged. GraphQL has no path
base, so the edge strips the prefix from `/dialogporten/graphql` and
`/dialogporten/graphql/stream`. On its own host, Traefik routes the paths as received, without
rewrites.

| Path | App |
| --- | --- |
| `/api/v{n}/enduser` or `/dialogporten/api/v{n}/enduser`, any API version | `web-api-eu` |
| `/graphql` (including `/graphql/stream`) | `graphql` |
| `/` (everything else) | `web-api-so` |

`web-api-eu` must match both forms. `web-api-so` runs the same image and serves the end-user
endpoints too, so end-user traffic that misses the `web-api-eu` route is answered without
errors and only shows up as missing `web-api-eu` traffic.

`service` serves nothing but health checks, so it has no route.

Linkerd reserves only the kubelet's probe paths (`/health/startup`, `/health/liveness`,
`/health/readiness`) for the node network (`manifests/common/base/linkerd-policies.yaml`).
Everything else, including `/health` and `/health/deep`, is open to the same callers as the
API, so availability checks from outside (for example through the dis edge) can read
`web-api-so`'s health via the `/` route. The split keeps node traffic off the API; it does not
keep other callers off the probe paths, because Linkerd matches paths case-sensitively and
ASP.NET routing does not (`/Health/liveness` arrives via `/`).

## Maintenance mode at the edge
`flux/edge-syncroot/components/maintenance` adds the `BackendTrafficPolicy`
`dialogporten-maintenance`. Envoy aborts every request it covers with 503 (`faultInjection`), and
`responseOverride` turns that into HTTP 503 with `Retry-After: 300`,
`Dialogporten-Maintenance: true` and the JSON body
`{"error": "Service temporarily unavailable for maintenance. Please try again later."}`. Status,
`Retry-After` and body are the same as in the APIM maintenance mode, and the
`Dialogporten-Maintenance` header lets clients such as the BFF tell maintenance apart from other
503s. The policy covers only the `maintenance-probe` rule, so no other path changes. `components/maintenance-mode` includes it and widens it to the whole
`HTTPRoute`, so no request reaches Dialogporten through the edge, including on rules added later.
Only `at23` has `components/maintenance` and the probe rule so far, so only at23 can use
maintenance mode. Another environment first needs both, in a change of its own, and a probe that
returns the maintenance response on its own hostname. Without the probe rule the policy has no
target, so turning maintenance mode on and off there would each drain the shared listener, as
described below, with no probe to check first.

To turn maintenance mode on, replace `../components/maintenance` with
`../components/maintenance-mode` in the overlay's `components`, and merge. To turn it off, restore
the line and merge. Do not turn it on before the probe below returns the full maintenance response.
A change applies when the edge fetches the new artifact: `publish-edge-syncroot` pushes it within
about two minutes of the merge, and the edge checks for a new artifact every 5 minutes, so expect
about 7 minutes after the merge. A stalled sync takes longer, so check the state instead of waiting
it out, on paths that normally reach Dialogporten. The probe below answers 503 in both states, so
it shows nothing here.

```sh
curl -si https://platform.at23.altinn.cloud/dialogporten/health
curl -si -X POST https://platform.at23.altinn.cloud/dialogporten/graphql
```

The edge runs several Envoy replicas. One that has lost its connection to Envoy Gateway keeps its
old routes until it reconnects, so one request can get the new state while another replica still
has the old one. Repeat each check on new connections, enough times to reach every replica with
high probability, and count the status codes together with the `Dialogporten-Maintenance` header:

```sh
check() { for i in $(seq 200); do curl -s -o /dev/null -D - "$@" | tr -d '\r' | awk 'NR == 1 {s = $2} tolower($1) == "dialogporten-maintenance:" {m = $2} END {print s, m}'; done | sort | uniq -c; }
check https://platform.at23.altinn.cloud/dialogporten/health
check -X POST https://platform.at23.altinn.cloud/dialogporten/graphql
```

Start the maintenance work only when both single requests return 503 with `Retry-After: 300`,
`Dialogporten-Maintenance: true` and the maintenance body, and every line of both repeated checks
reads `503 true`. A bare `503` line means that a replica still forwards requests, and they fail
upstream. After turning maintenance mode off, Dialogporten is reachable again once every line reads
`200` for `/health` and `401` for `/graphql`, and the single `/health` request returns the health
report.

The policy always covers `/dialogporten/maintenance-probe` in at23, so the response can be checked
without maintenance mode:

```sh
curl -si https://platform.at23.altinn.cloud/dialogporten/maintenance-probe
```

- 503 with `Retry-After: 300`, `Dialogporten-Maintenance: true`, `Content-Type: application/json`
  and the maintenance body: the policy works.
- 503 without `Retry-After` or `Dialogporten-Maintenance`, or without the body: the abort is in
  place, but the response override did not replace it.
- 404 from the app: the policy is not in effect, and the rule forwards like the default rule.

The policy adds Envoy's `custom_response` and `fault` filters to the shared `https` listener, and
Envoy Gateway writes the maintenance response into that listener, not into the routes. Envoy drains
the listener's connections for every tenant on it when the filters first appear, when they are
removed and whenever the response changes. A drain also closes long-lived connections, such as open
`graphql/stream` subscriptions, so announce such a change to the platform team and the other edge
tenants before merging it. Keep `components/maintenance` in place while maintenance mode is off:
switching to `components/maintenance-mode` then changes routes only, with no drain.

In maintenance mode:
- Health checks through the edge, such as `/dialogporten/health`, get the 503 too.
- Browser requests that need a CORS preflight, such as the GraphQL subscription stream, fail
  without the page seeing the 503: the preflight gets the 503 as well, and the response has no
  CORS headers.
- Subscription streams already open on `graphql/stream` when maintenance mode starts stay open;
  only new requests get the 503.
- There is no bypass.

## Scaling model
Apps autoscale with KEDA (`ScaledObject`, `keda.sh/v1alpha1`) rather than a plain
`HorizontalPodAutoscaler`. This mirrors the Container Apps `scale` rules in the
`dialogporten` repo (`.azure/applications/<app>/main.bicep`), which are KEDA rules
underneath, so both platforms stay on the same numbers during the migration.

| App | CPU trigger | Memory trigger | max replicas |
| --- | --- | --- | --- |
| `web-api-eu` | 50% | 70% | 20 |
| `web-api-so` | 70% | 70% | 10 |
| `graphql` | 70% | 70% | 10 |
| `service` | 70% | 70% | 10 |

`minReplicaCount` is 1 in every environment except `prod`, which patches it to 2 (4 for `web-api-eu`)
via `scaledobject-min.yaml`.

Container `resources` live in the app base at 1 CPU / 2Gi (requests == limits, as
Container Apps does); `yt01` and `prod` override to 2 CPU / 4Gi. The requests are
required, not cosmetic: KEDA's cpu/memory triggers read utilisation as a share of
the request, and report `<unknown>` without one.

Notes:
- KEDA (AKS managed add-on) must be present in the target cluster; the `ScaledObject`
  CRD is a hard dependency of these manifests.
- KEDA's admission webhook rejects a `ScaledObject` whose target Deployment is still
  owned by another HPA, so any pre-existing `HorizontalPodAutoscaler` must be deleted
  before these manifests reconcile.
- Use trigger-level `metricType: Utilization`. The `metadata.type` form used by the
  bicep templates was removed in KEDA 2.18.
