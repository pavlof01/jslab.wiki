# Troubleshooting

The errors people actually hit, and what they mean.

## Building and running locally

**`upload-pack: not our ref <sha>` in `actions/checkout`, or CI's `submodule-gitlinks` job is red.**
The superproject points at an engine262 commit that only exists on your machine. Push the submodule's branch to the fork, then push again. Run `git config push.recurseSubmodules on-demand` once so `git push` does it for you; the `pre-push` hook refuses the push and prints the fix.

**trace-service does not build, test or start; imports from `engine262/...` fail.**
The submodule is not checked out: `git submodule update --init --recursive`.

**`SyntaxError: Invalid or unexpected token` with no file or line, in trace-service's vitest.**
engine262's decorators are reaching the runner untransformed. `vitest.config.mts` is supposed to transform `engine262/src/**` with `experimentalDecorators`; that plugin is missing or broken. See [[Testing]].

**`Cannot find module '@jslab/engine-runtime'` (or its `dist/`) in the api or an engine.**
Build the shared runtime first: `cd packages/engine-runtime && npm ci && npm run build`, then `npm ci` in the consumer.

**A dependency bump in `packages/engine-runtime` did not reach the api or the engines.**
Each consumer's lockfile records engine-runtime's dependency ranges and never re-reads them, even after `rm -rf node_modules && npm ci`. Reinstall by specifier in each consumer — `npm install @jslab/engine-runtime@file:../../packages/engine-runtime` — and check `npm ls <dep>` shows one deduped copy.

**`EADDRINUSE` on 8080.**
The api, the trace service and every engine default to 8080. Set `PORT` when running more than one outside Docker.

**An engine service starts but every run fails with a spawn error.**
The binary is not on disk (`D8_PATH`, `HERMES_PATH`, `JSCSHELL_PATH`, `SM_PATH`). Outside the Docker images there is no `d8`/`hermes`/`jsc`/`js`; use `docker compose up`.

**jsc behaves strangely when started by hand.**
Any `JSC_*` environment variable is parsed by jsc as a VM option. The service's own setting is `JSCSHELL_PATH` for that reason, and it scrubs `JSC_PATH` from the child's environment.

**The editor complains about a Chakra `variant` / `textStyle` prop that exists.**
Recipe types are generated: `cd apps/frontend/src && npm run typegen`.

**`npm install` at the repo root did not install any service.**
It is not a workspace root; it only installs Prettier, ESLint, commitlint and points `core.hooksPath` at `.githooks/`. Install inside each service directory.

## Requests and output

**`meta.cacheHit` is always `false` locally; the cache tests fail.**
The gateway only caches under `NODE_ENV=production`. Use the production-target stack: `docker compose -f docker-compose.yml -f docker-compose.e2e.yml up --build`.

**The e2e suite hits `429` all over the place.**
Against the plain dev stack every browser request reaches the gateway from the frontend container's address, so the suite shares one 60-per-minute budget. The e2e override lifts the anonymous limits.

**A flag "does nothing".**
Check `meta.droppedFlags` — the allowlist rejected it, and the playground shows a notice. Common causes: a typo, a value on a flag that takes none (`--trace-opt=1`), a value-bearing flag without a value or with a value outside its pattern, or more than 10 flags. The catalog is on [[Engine Flags]].

**`429 engine busy` with `Retry-After: 1`.**
The engine pod's concurrency gate (`MAX_CONCURRENCY`, 4) is full. It is not the rate limiter — retry after a second.

**`504` on a snippet that runs fine elsewhere.**
The engine killed it at `timeoutMs` (clamped to 5000 ms max). Deterministic timeouts are negatively cached for 30 s, so an immediate retry returns the same `504` from cache.

**Output ends abruptly, `meta.outputTruncated: true`.**
Combined stdout + stderr passed 2 MB (`MAX_OUTPUT_BYTES`) and the process was killed. `--print-all-code` and `--print-flag-values` get there easily; narrow with `--print-bytecode-filter=<name>`.

**`401 invalid API key` on a key that worked yesterday.**
Keys expire after 30 days, and under Redis memory pressure a key can be LRU-evicted earlier. Mint a new one with `POST /api/keys`.

**V8 output contains no bytecode.**
V8 prints nothing unless asked: add `--print-bytecode`. The other three engines dump bytecode by default.

**`%DebugPrint` / `%OptimizeFunctionOnNextCall` is a syntax error.**
Add `--allow-natives-syntax`.

## Kubernetes

**`rosetta error: failed to open elf at /lib64/ld-linux-x86-64.so.2` (Apple Silicon).**
An `amd64` engine binary inside an `arm64` container. Stop `skaffold dev` and restart with `--check-cluster-node-platforms=false --cache-artifacts=false`. If the old error keeps coming back with `cacheHit: true`, flush Redis: `kubectl -n jslab run tmp-redis --rm -it --image=redis:7-alpine --restart=Never -- redis-cli -h redis FLUSHALL`.

**"Could not connect" from a fresh debug pod, then it works.**
A NetworkPolicy race on k3s + flannel: rules are applied a few seconds after the pod starts. Use a long-lived debug pod and `kubectl exec` into it, or sleep before curling. See [[Deployment]].

**`kubectl debug` cannot see the service's environment.**
Ephemeral debug containers do not inherit the app container's env. Use the main container or pass env explicitly.

**A resource I deleted from the manifests is still in the cluster.**
Deploys `kubectl apply` without `--prune`. Delete it by hand.

**The public smoke check fails with a Cloudflare block page.**
Cloudflare answers a default `curl` User-Agent from a datacenter IP with 403 before Traefik ever sees the request. `scripts/smoke-test.sh` sends a browser UA (`JSLAB_SMOKE_UA`); if the edge challenges on IP reputation alone, provision a WAF skip rule keyed on the `x-smoke-token` header and set `JSLAB_SMOKE_TOKEN`. This is the fix, not a rollback.

**kubelet logs `FreeDiskSpaceFailed ... freed 0 bytes`.**
The node is under kubelet's 85 % image-GC trigger but above whatever else is filling it. Apply `infra/node/` — the lower GC thresholds and the daily prune timer — over SSH. See [[Deployment]].

**A workflow-trigger change is not taking effect on the open release PR.**
`pull_request` runs read workflow files from the PR's head, and release-please only rebuilds its branch on a releasable commit. Click "Update branch" or land the next `feat`/`fix`.

## Git and CI

**`commit-msg` rejected my message.**
Conventional-commit types only (`feat`, `fix`, `chore`, `docs`, `ci`, `test`, `refactor`, `perf`, `style`, `infra`, `revert`), header ≤ 100 characters including the ` (#123)` GitHub appends on squash.

**The pre-commit hook says a file is "staged only in part".**
You used `git add -p`; the hook checks that file but will not rewrite it, because re-staging would sweep in the hunk you left out. Run `npm run check:fix` yourself if the checks fail.

**`history` job: "<sha> is not an ancestor of this branch".**
A SHA in `.git-blame-ignore-revs` was rewritten by a squash or rebase merge. Replace it with the SHA that actually landed, or drop the line.

**A stale `eslint-disable` comment fails CI.**
`reportUnusedDisableDirectives` is `error`. Remove the directive — or check that it is on the line directly above the code, with no other comment in between.
