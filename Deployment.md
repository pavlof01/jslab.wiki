# Deployment

Production is a single-node **k3s** cluster on a VPS behind **Cloudflare**, with **Traefik** as the ingress controller, everything in the `jslab` namespace. Manifests are kustomize overlays under `infra/k8s/`; CI applies them over SSH (see [[CI Workflows]]). This page is the operator's map; the deep dives are [`infra/README.md`](https://github.com/pavlof01/jslab/blob/main/infra/README.md) and [`docs/infra.md`](https://github.com/pavlof01/jslab/blob/main/docs/infra.md).

## Overlays

| Overlay                     | Purpose                                                                                                                                                                                         |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `infra/k8s/base`            | The full stack, closest to prod: Deployments, Services, the api ConfigMap, Ingress, Middleware, NetworkPolicy, PodDisruptionBudgets                                                             |
| `infra/k8s/prod`            | `base` + image tags rewritten by CI to the commit SHA. `prod/services/<svc>/` are single-service slices so each deploy workflow renders only its own (`--load-restrictor LoadRestrictionsNone`) |
| `infra/k8s/dev`             | The Skaffold overlay: local image names, hot-reload patches, `readOnlyRootFilesystem: false`, probes removed, **no** Traefik CRDs and **no** NetworkPolicies — use port-forward                 |
| `infra/k8s/monitoring`      | Grafana Alloy; **off by default** and referenced by nothing else                                                                                                                                |
| `infra/node/`               | Host-level k3s config and a systemd timer, applied over SSH — never by `kubectl`                                                                                                                |
| `infra/policy/ingress.rego` | Conftest/OPA check for ingress host/path collisions and dangling TLS secret references                                                                                                          |
| `infra/k8s/hpa.todo.yaml`   | A ready-to-enable HPA for the api                                                                                                                                                               |

```bash
kubectl kustomize infra/k8s/base
kubectl kustomize infra/k8s/prod
kubectl kustomize infra/k8s/dev --load-restrictor=LoadRestrictionsNone
kubectl kustomize infra/k8s/prod/services/api --load-restrictor=LoadRestrictionsNone
kubectl apply -k infra/k8s/base            # one-off deploy to a cluster of your own
kubectl -n jslab get pods,svc,ingress
```

## Images

The api and the four engine images bake in `packages/engine-runtime`, so they build from the **repo root**; the frontend and the trace service from their own directory:

```bash
docker build -t pavlof01/jslab-frontend apps/frontend
docker build -t pavlof01/jslab-trace-service apps/trace-service      # needs the engine262 submodule
docker build -f apps/api/Dockerfile -t pavlof01/jslab-api .
docker build -f apps/engine-v8/Dockerfile --build-arg V8_BASE_IMAGE=pavlof01/v8-d8:latest -t pavlof01/jslab-engine-v8 .
docker build -f apps/engine-hermes/Dockerfile --build-arg HERMES_BASE_IMAGE=pavlof01/hermes:latest -t pavlof01/jslab-engine-hermes .
docker build -f apps/engine-jsc/Dockerfile --build-arg JSC_BASE_IMAGE=pavlof01/jsc:debug -t pavlof01/jslab-engine-jsc .
docker build -f apps/engine-spidermonkey/Dockerfile --build-arg SPIDERMONKEY_BASE_IMAGE=pavlof01/spidermonkey:debug -t pavlof01/jslab-engine-spidermonkey .
```

Every Dockerfile has a `dev` and a production target; Compose and Skaffold build `dev`, CI the default. In production a running service's version is its image tag — the commit SHA (`kubectl -n jslab get deploy -o wide`).

## Ingress routing

Four Ingress objects share the same hosts and are disambiguated by explicit Traefik router priorities (higher wins):

| Priority | Ingress              | Paths                               | Backend  | Middleware               |
| -------- | -------------------- | ----------------------------------- | -------- | ------------------------ |
| 2000     | `jslab-frontend-api` | `/api/trace/functions`, `/api/spec` | frontend | `jslab-security-headers` |
| 1000     | `jslab-api`          | `/api`                              | api      | `jslab-security-headers` |
| 500      | `jslab-embed`        | `/embed`                            | frontend | `jslab-embed-headers`    |
| 10       | `jslab-frontend`     | `/`                                 | frontend | `jslab-security-headers` |

`/api/trace/execute/*` deliberately matches nothing at priority 2000, so it falls through to `/api` and reaches the **gateway** — the only place trace runs are rate-limited, charged to a key and counted in `/metrics`. Routing them to the frontend again would silently un-meter them. `jslab-embed` exists purely to swap the middleware: `jslab-security-headers` sets `X-Frame-Options: DENY`, `jslab-embed-headers` replaces it with `Content-Security-Policy: frame-ancestors *` so the iframes work (see [[Sharing and Embedding]]).

## Network policy

`networkpolicy.yaml` is **default-deny ingress and egress** for the namespace, with additive allowlists:

- DNS (port 53 → kube-system) for every pod.
- Ingress: traefik → frontend; {traefik, frontend} → api; {api, frontend} → trace-service; api → each engine; api → redis.
- Egress: api → engines + trace + redis; frontend → api + trace.
- **Engines and the trace service get no egress allow** beyond DNS. They execute untrusted JavaScript, so default-deny is what keeps a snippet from making outbound calls. Do not add broad egress to these pods. Engines cannot talk to each other.

The frontend → trace-service hole is a known leftover: `server-data.ts` (SSR initial trace) and the `/api/spec/[functionName]` and `/api/trace/functions` route handlers still call the trace service directly, and NetworkPolicy is L3/L4, so it cannot allow those paths while denying `/execute`. Once the gateway proxies them, drop the `app: frontend` selector from `trace-service-ingress` and `frontend-egress`.

## Pod security

All pods run `runAsNonRoot`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `seccompProfile: RuntimeDefault`, no capabilities, with `/tmp` from an `emptyDir`. PodDisruptionBudgets cover the api and the frontend.

## Client IP trust

The gateway rate-limits and issues keys per client IP, so the IP must be right. Two settings on the api:

- `TRUST_PROXY_HOPS` (default `1`) — Fastify's `trustProxy` as a hop **count**: the address that many entries in from the client end of `X-Forwarded-For`. jslab.su's only hop is Traefik.
- `CLIENT_IP_HEADER` (default `cf-connecting-ip`) — checked before `req.ip`. Cloudflare overwrites this header on every request reaching its edge, so it cannot be forged; that is what makes IP-based limiting safe behind Cloudflare.

Deploying without Cloudflare? Set `CLIENT_IP_HEADER=""` and make `TRUST_PROXY_HOPS` match your real proxy chain — otherwise `req.ip`, and with it every rate limit and the key-issuance cap, is attacker-controlled.

## Secrets and certificates (out of band)

Not in git; they exist on the cluster:

- `jslab-su-origin-tls`, `jslab-cc-origin-tls` — Cloudflare Origin certificates (Cloudflare set to Full (strict)), referenced by `ingress.yaml`. Recreate with `kubectl -n jslab create secret tls <name> --cert=... --key=...`.
- `alloy-grafana-cloud` — Grafana Cloud `remote_write` credentials; does not exist until monitoring is enabled.

## Deploys and rollbacks

- `deploy-*.yml` deploy the services whose paths changed on every push to `main`; `deploy-infra.yml` applies the prod overlay when `infra/**` changes. Both SSH to the VPS (host, user and fingerprint via secrets) and run `kubectl apply` **without `--prune`** — resources removed from the manifests must be deleted by hand.
- Roll back a **service**, not a release: re-run its `deploy-*` workflow with `image_tag` set to an earlier commit SHA. The `vX.Y.Z` tag tells you which SHA a version name refers to. Only SHAs still reachable from `origin/main` can be redeployed — the 2026-08 history rewrite orphaned older images, so the window starts at commit `254dc60`.
- `manual.yml` (`deploy-all`) rebuilds and deploys everything on demand.

## Monitoring (off by default)

The api exposes Prometheus metrics on `/metrics`; nothing scrapes them out of the box — which is how the node's disk once filled up invisibly. `infra/k8s/monitoring/` holds a Grafana Alloy agent that scrapes the gateway plus kubelet/cAdvisor (through the apiserver proxy) and `remote_write`s to Grafana Cloud. It is referenced by no other kustomization on purpose: without the credentials Secret it would crash-loop on a node with little headroom.

```bash
kubectl -n jslab create secret generic alloy-grafana-cloud \
  --from-literal=GRAFANA_CLOUD_PROM_URL='https://prometheus-prod-XX-prod-YY.grafana.net/api/prom/push' \
  --from-literal=GRAFANA_CLOUD_PROM_USER='<stack numeric id>' \
  --from-literal=GRAFANA_CLOUD_PROM_PASSWORD='<grafana.com API token, MetricsPublisher role>'
kubectl apply -k infra/k8s/monitoring
kubectl -n jslab logs deploy/alloy --tail=50
# kubectl delete -k infra/k8s/monitoring   # to disable
```

CI does not validate `monitoring/`; do it by hand (`kustomize build infra/k8s/monitoring | kubeconform -strict -summary -ignore-missing-schemas`). Alerts worth building first: node image filesystem above 80 %, and the gateway's 5xx / `rate_limited` rate. cAdvisor series are filtered to a keep-list to stay within a Grafana Cloud free tier.

## Node disk management

kubelet's default image-GC trigger is 85 %; the node sat at 84 % logging `FreeDiskSpaceFailed ... freed 0 bytes` while nothing pruned anything. Two host-level pieces in `infra/node/`, both applied over SSH:

1. **kubelet image-GC thresholds** — `k3s/config.yaml.d/10-image-gc.yaml` starts GC at 75 % and drains to 65 %; a drop-in, so the existing `/etc/rancher/k3s/config.yaml` is left alone. `scp` it into `/etc/rancher/k3s/config.yaml.d/` and `systemctl restart k3s` (containerd and the pods stay up).
2. **A daily prune** — `bin/jslab-image-prune.sh` runs `k3s crictl rmi --prune` only when the image filesystem is above 70 %, driven by `systemd/jslab-image-prune.{service,timer}`. It is a systemd timer and not a CronJob because pruning needs the containerd socket, and a pod that can mount that socket is root on a node shared with another tenant. The unit is conditioned on the socket existing, so stopping k3s for maintenance makes the run a no-op instead of dragging the cluster back up.

## Local Kubernetes (Skaffold)

```bash
skaffold dev --port-forward -n jslab      # builds 7 images, deploys infra/k8s/dev, forwards 3000 / 8080 / 8085
```

On Apple Silicon, if an engine image is `amd64` you will see `rosetta error: failed to open elf at /lib64/ld-linux-x86-64.so.2`; restart with `skaffold dev --port-forward -n jslab --check-cluster-node-platforms=false --cache-artifacts=false`. If the old error keeps coming back with `cacheHit: true`, flush Redis: `kubectl -n jslab run tmp-redis --rm -it --image=redis:7-alpine --restart=Never -- redis-cli -h redis FLUSHALL`.

## Debugging inside the cluster

Short-lived debug pods on k3s + flannel can hit a window where NetworkPolicy rules are not yet applied, so the first requests fail with "Could not connect". Use a long-lived pod:

```bash
kubectl -n jslab run debug-shell --rm -it --restart=Never --image=curlimages/curl:8.5.0 --command -- sleep 3600
kubectl -n jslab exec -it debug-shell -- curl -sS http://engine-v8:8080/healthz
kubectl -n jslab exec -it debug-shell -- curl -sS -H 'content-type: application/json' \
  -d '{"engine":"v8","sourceText":"1+1"}' http://api:8080/api/run
```

Ephemeral debug containers (`kubectl debug`) do not inherit the app container's environment; use the main container, or pass env explicitly, when inspecting secrets.
