# Testing

Four layers, each catching what the one below cannot: hermetic unit and integration suites per workspace, a Redis-backed gateway suite, a Playwright suite against a running stack, and a nightly run of the engine services on their real binaries.

## Unit and integration suites

| Workspace                 | Runner       | What it pins                                                                                                                                                                                                                                                                                                                                                                                                               |
| ------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apps/api`                | Vitest       | The gateway's request pipeline through `app.inject()`: flag normalization, the cache key and its timeout bucket, rate-limit buckets and their `Retry-After`, API-key issuance and revocation, and how an engine's answer maps to HTTP (429 through, 5xx → 502, 408 → 504, non-JSON → 502, unreachable → 502). Redis is an in-memory fake; the engine is undici's `MockAgent`, so the production request path is what runs. |
| `packages/engine-runtime` | Vitest       | Flag sanitizing, the concurrency gate's 429, output truncation, the preludes a spec declares, and that `startEngineServer` binds and shuts down cleanly.                                                                                                                                                                                                                                                                   |
| `apps/engine-*`           | Vitest       | Each engine's spec — the command line it builds, its version parser.                                                                                                                                                                                                                                                                                                                                                       |
| `apps/trace-service`      | Vitest       | The operations registry, operator detection, spec HTML, value serialization, and the execute paths end to end through the worker sandbox, including what a caller gets for input that does not parse.                                                                                                                                                                                                                      |
| `apps/frontend/src`       | Jest (jsdom) | The route handlers under `app/api/`, the server-side gateway helpers, the stores, and the playground's behaviour.                                                                                                                                                                                                                                                                                                          |

```bash
cd apps/api && npm test                    # any workspace: npm test
cd apps/trace-service && npm test          # needs the engine262 submodule
cd apps/frontend/src && npm run test:watch
```

Two things must exist first, or packages fail in ways that look like broken code:

```bash
git submodule update --init --recursive          # trace-service tests need engine262
npm --prefix packages/engine-runtime run build   # api and the engines import its dist
```

### trace-service and decorators

engine262 is vendored as TypeScript that decorates its classes. Vite transforms the tree against the root tsconfig, which does not enable decorators, so esbuild leaves them in — and the vitest runner cannot parse them. The failure is a bare `SyntaxError: Invalid or unexpected token` with no file or line, on whichever suites reach engine262. `vitest.config.mts` therefore transforms `engine262/src/**` itself with `experimentalDecorators`; without that plugin 7 of the 11 suites do not load.

### Against a real Redis

CI's `api-redis` job starts `redis:7-alpine` and runs only the Redis-gated suite:

```bash
cd apps/api && TEST_REDIS_URL=redis://localhost:6379 npx vitest run src/app.redis.test.ts
```

## Coverage

Every package has `test:coverage`, writing a text summary, `coverage-summary.json` and an lcov report into `coverage/` (gitignored). Measured 2026-08-20 on `main`:

| Package                   | Tests | Statements | Branches | Functions |
| ------------------------- | ----: | ---------: | -------: | --------: |
| `apps/api`                |   102 |      76.4% |    63.4% |     85.9% |
| `packages/engine-runtime` |    55 |      88.1% |    79.4% |     86.8% |
| `apps/trace-service`      |   178 |     10.2%¹ |     6.6% |     14.5% |
| `apps/frontend/src`       |   359 |      87.9% |    85.3% |     75.8% |

¹ Almost all of trace-service's code runs **inside the worker thread**, which the coverage provider in the main process cannot instrument — the tracing files report near zero while being exercised end to end. Read it as "how much runs on the main thread". These numbers are a snapshot, not a gate: CI runs `npm test`, not `test:coverage`, and nothing fails a build for dropping. Details in [`docs/test-coverage.md`](https://github.com/pavlof01/jslab/blob/main/docs/test-coverage.md).

## End-to-end (Playwright)

`e2e/` holds browser tests against a **running stack** — the only layer that traverses every seam at once: real browser → real Monaco → Next.js proxy → gateway → engine service → real binary → back. 113 tests in 16 files at the time of writing; the table in [`e2e/README.md`](https://github.com/pavlof01/jslab/blob/main/e2e/README.md) says what each file covers (playground run, engines, flags, samples, history, share, view; both spec visualizers; the V8 pipeline; embeds and oEmbed; the Next route handlers and the gateway over real HTTP; navigation and SEO; resilience when a layer misbehaves; accessibility; the API-key rate limiter over real Redis).

```bash
# 1. The stack as CI sees it: production targets, no bind mounts, anonymous limits lifted
docker compose -f docker-compose.yml -f docker-compose.e2e.yml up --build -d

# 2. Playwright
cd e2e
npm ci
npx playwright install --with-deps chromium
npm test              # or: npm run test:ui
```

Point it at a deployed site instead with `E2E_BASE_URL=https://jslab.su npm test`. `E2E_GATEWAY_URL` (default `http://localhost:8080`) is where `gateway.spec.ts` looks for the gateway; those tests skip themselves when it is unreachable.

The plain dev stack is **not** a substitute: the gateway only caches under `NODE_ENV=production`, so the cache tests fail, and every browser request reaches the gateway from the frontend container's address, so the whole suite would share one 60-per-minute budget. The override lifts the anonymous limits; `ratelimit.spec.ts` probes the limiter through an API key's own budget instead.

The suite assumes the stack is healthy — it does not start it. In CI (`e2e.yml`) it runs on the release PR, on any PR labelled `e2e`, nightly at 03:30 UTC, and on demand with an optional `base_url` — not on every PR. Selectors are role- and label-based (engine chips are `role="checkbox"`, the run button is the word `run`, the trace transport is `prev` / `play` / `next` with a `Step N of M` label); when UI copy changes, `helpers/playground.ts` and the affected spec are what to update.

## Nightly engine checks

CI's matrix runs the shared runtime against `node` as a stand-in binary. `nightly-engines.yml` (04:00 UTC daily, or on demand) is the only place a **real** engine binary meets the HTTP wrapper: it brings up the four engine services on their real base images with Compose, checks that V8 emits real Ignition mnemonics, and — the thing no unit test can prove — that the lockdown shim actually stops a snippet from reading `/etc/hostname` inside a real `d8` and a real `jsc` realm.

## Smoke checks

- `scripts/smoke-test.sh` hits the public site (`JSLAB_BASE_URL`, default `https://jslab.su`) with a browser User-Agent — Cloudflare answers a default `curl` UA from a datacenter IP with 403 before the request ever reaches Traefik. `smoke-public.yml` runs it every two hours.
- Every service deploy ends with a smoke check inside the cluster; the api's posts `print(6*7)` to `/api/run` and expects `42`, proving gateway → engine → binary rather than just "the pod booted".
- `scripts/validate-k8s.sh` renders an overlay with kustomize and validates it with kubeconform and the Conftest policy in `infra/policy/`. CI's `k8s-manifests` job does the kubeconform half for `base`, `prod`, `dev` and every per-service slice.
