# CI Workflows

Everything under `.github/workflows/`. Production is updated by the `deploy-*` workflows on every push to `main` that touches a service; a release is a name attached afterwards (see [[Releasing]]).

## At a glance

| Workflow                                                                                                              | Runs on                                                                        | Does                                                                                              |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| `ci.yml`                                                                                                              | every PR; push to `main`                                                       | The quality gate — see below                                                                      |
| `pr-title.yml`                                                                                                        | PR opened / edited / reopened (`pull_request_target`)                          | Lints the PR title with the repo's commitlint config — it becomes the squash commit's subject     |
| `e2e.yml`                                                                                                             | the release PR; a PR labelled `e2e`; nightly 03:30 UTC; manual (`base_url`)    | Builds the Compose stack to its production targets and runs the Playwright suite ([[Testing]])    |
| `nightly-engines.yml`                                                                                                 | daily 04:00 UTC; manual                                                        | Engine services on their real binaries: bytecode sanity plus the lockdown security probe          |
| `codeql.yml`                                                                                                          | push to `main`; PRs; weekly Monday 05:00 UTC                                   | CodeQL static analysis                                                                            |
| `smoke-public.yml`                                                                                                    | every 2 hours; manual (`base_url`)                                             | `scripts/smoke-test.sh` against the public site through Cloudflare                                |
| `deploy-api.yml`, `deploy-engine-{v8,hermes,jsc,spidermonkey}.yml`, `deploy-frontend.yml`, `deploy-trace-service.yml` | push to `main` matching the service's paths; manual (`image_tag` for rollback) | Verify → build → push to Docker Hub → SSH to the VPS → apply the service's manifest slice → smoke |
| `deploy-infra.yml`                                                                                                    | push to `main` touching `infra/**`; manual                                     | SSH to the VPS and `kubectl apply -k` the prod overlay                                            |
| `manual.yml` (`deploy-all`)                                                                                           | manual                                                                         | Build, push and deploy every service at once                                                      |
| `release.yml`                                                                                                         | push to `main`                                                                 | release-please: opens/updates the release PR, or tags the release after it merges                 |
| `reusable-deploy-service-vps.yml`                                                                                     | called by the `deploy-*` workflows                                             | The shared per-service deploy                                                                     |

## `ci.yml` — the quality gate

| Job                  | What it checks                                                                                                                                                                                                                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lint`               | `npm run ci` at the root: `prettier --check .` and `eslint .` over every workspace except the frontend                                                                                                                                                                                                                  |
| `<workspace>` ×8     | A matrix leg per workspace — `engine-runtime`, `api`, `engine-v8`, `engine-hermes`, `engine-jsc`, `engine-spidermonkey`, `trace-service`, `frontend`: `npm ci`, typecheck/lint, tests. Legs that consume `@jslab/engine-runtime` build it first; every leg checks out submodules recursively. 15-minute timeout per leg |
| `submodule-gitlinks` | Every submodule gitlink in `HEAD` exists on the submodule's own remote — the error it translates is `upload-pack: not our ref <sha>`                                                                                                                                                                                    |
| `history`            | commitlint over every commit in the PR (or what a push introduced), and every SHA in `.git-blame-ignore-revs` is an ancestor of the branch                                                                                                                                                                              |
| `api-redis`          | The gateway's Redis-gated suite against a real `redis:7-alpine` service                                                                                                                                                                                                                                                 |
| `k8s-manifests`      | `kustomize build` + `kubeconform -strict` for `infra/k8s/base`, `prod`, `dev` and each `prod/services/<svc>` slice. `infra/policy/ingress.rego` is deliberately not run here — one of its rules needs the out-of-band TLS secrets, so it only passes against a live cluster                                             |
| `quality-gate`       | Aggregates all of the above with `if: always()` and fails if any did. It exists so branch protection can require **one** check that keeps working when the matrix gains a service                                                                                                                                       |

## The per-service deploy

`reusable-deploy-service-vps.yml`, called with the service's context, Dockerfile, image name, Deployment/container names and a smoke check:

1. **Verify** — `npm ci` plus the service's `verify_command` (typecheck and tests), building `packages/engine-runtime` first when `needs_engine_runtime` is set.
2. **Build and push** the image to Docker Hub (`pavlof01/jslab-<service>`), tagged with the commit SHA.
3. **Deploy** — SSH to the VPS and `kubectl apply` the service's slice from `infra/k8s/prod/services/<svc>/` with the image tag rewritten. `kubectl apply` runs without `--prune`, so a resource removed from the manifests has to be deleted by hand.
4. **Smoke** — a request from inside the cluster; the api's is `POST /api/run` with `print(6*7)` expecting `42`.

Path filters: each `deploy-engine-*` and `deploy-api` also trigger on `packages/engine-runtime/**`; `deploy-trace-service` also on `.gitmodules`; every one on its own workflow file and the reusable one.

**Rollback** is re-running the service's workflow with `image_tag` set to an earlier 40-character commit SHA: verification and build are skipped, and the manifests are rendered from that commit. Only SHAs reachable from `origin/main` can be redeployed — see [[Releasing]].

Required secrets: `DOCKERHUB_USERNAME` / `DOCKERHUB_TOKEN`; `SSH_HOST` / `SSH_USER` / `SSH_KEY` (optionally `SSH_PORT`, `SSH_FINGERPRINT`); `RELEASE_BOT_APP_ID` / `RELEASE_BOT_PRIVATE_KEY` for release-please; `JSLAB_SMOKE_TOKEN` only if Cloudflare starts challenging the smoke runner.

## Dependencies (Renovate)

`renovate.json` manages **only** Dockerfile, GitHub Actions and Kubernetes image versions — npm dependencies are deliberately left out, because eight lockfiles would drown the dashboard and CI installs with `npm ci` anyway. One batched run per week (`before 6am on monday`), no automerge; container images land as one grouped PR, actions as another, pinned to digests (engine base tags such as `pavlof01/v8-d8:latest` are mutable, so the digest is what makes a build reproducible). Majors wait for approval on the dependency dashboard; security fixes may open at any time.

## Concurrency and timeouts

Every workflow declares a concurrency group so a newer run cancels the older one (except `release`, which must finish). Each job carries a timeout — a wedged install once billed 68 minutes against the six-hour default.
