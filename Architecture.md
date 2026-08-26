# Architecture

JSLab is a small set of stateless HTTP services behind one gateway. The browser talks to the Next.js frontend; the frontend's route handlers forward to the Fastify API gateway; the gateway is the only thing that talks to the engines, the trace service and Redis.

```mermaid
flowchart LR
  browser((Browser)) -->|POST /api/run| frontend["Next.js frontend :3000"]
  frontend -->|POST /api/run| api["Fastify API gateway :8080"]
  api <--> redis[("Redis — cache, rate limits, API keys")]
  api -->|POST /run| v8["engine-v8 · d8"]
  api -->|POST /run| hermes["engine-hermes · hermes -dump-bytecode"]
  api -->|POST /run| jsc["engine-jsc · jsc -d"]
  api -->|POST /run| sm["engine-spidermonkey · js shell + dis()"]
  api -->|POST /execute/*| trace["trace-service · engine262"]
  frontend -.->|"GET /functions, /spec/:name"| trace
```

## Services

| Service                                                           | Directory                  | What it is                                                                                                                           |
| ----------------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `frontend`                                                        | `apps/frontend/src/`       | Next.js 16 app: playground, V8 pipeline, spec visualizers, embeds. Its `app/api/*` route handlers proxy to the gateway.              |
| `api`                                                             | `apps/api/`                | Fastify gateway: validation, flag allowlist, Redis cache, rate limits, API keys, OpenAPI, Prometheus metrics. The sole orchestrator. |
| `engine-v8`, `engine-hermes`, `engine-jsc`, `engine-spidermonkey` | `apps/engine-*/`           | Thin HTTP wrappers around one CLI binary each. All four are a `startEngineServer(spec)` call into the shared runtime.                |
| `trace-service`                                                   | `apps/trace-service/`      | Runs a trace-instrumented engine262 in a worker thread to produce step-by-step traces of ECMAScript abstract operations.             |
| `redis`                                                           | image `redis:7-alpine`     | Response cache, rate-limit counters, API-key records.                                                                                |
| `@jslab/engine-runtime`                                           | `packages/engine-runtime/` | The shared engine implementation **and** the flag catalog. Consumed as a `file:` dependency by the gateway and the four engines.     |

Engine services are **stateless**: no inter-service calls, no shared state, nothing persisted. They can be scaled, restarted or replaced independently, and the NetworkPolicy keeps them from reaching anything but the gateway that called them (see [[Deployment]]).

## Request flow for a run

```mermaid
sequenceDiagram
  participant B as Browser
  participant F as Frontend (Next.js)
  participant A as API gateway
  participant R as Redis
  participant E as Engine service
  B->>F: POST /api/run { engine, sourceText, options }
  F->>A: POST /api/run (forwards x-forwarded-for, cf-connecting-ip, x-api-key)
  A->>A: validate · clamp timeout · sanitize flags
  A->>R: spend from the general bucket
  A->>R: cache lookup (production only)
  alt cache hit
    R-->>A: cached body
  else cache miss
    A->>R: spend from the heavy bucket
    A->>E: POST /run { sourceText, options: { flags, timeoutMs } }
    E->>E: concurrency gate → temp dir → spawn binary with timeout
    E-->>A: { ok, stdout, stderr, artifacts: [], meta }
    A->>R: store (TTL 600 s, or 30 s for a deterministic failure)
  end
  A-->>F: ApiResponse + meta.durationMs / engine / cacheHit / droppedFlags
  F-->>B: JSON
```

Step by step:

1. **Normalize.** The gateway parses the body against a Zod schema, caps `sourceText` at 20 000 characters, clamps `timeoutMs` into `[250, 5000]` (default 2000) and runs the client's flags through `sanitizeFlags()` from the shared catalog. A rejected flag is not an error — it comes back in `meta.droppedFlags` so a typo is visible instead of silently producing a clean run with missing output.
2. **Meter.** Every request spends from the caller's _general_ bucket. Only a cache miss — the thing that actually spawns a process — spends from the _heavy_ bucket. The numbers are in [[API Reference]].
3. **Cache.** The key is `engine + sourceText + sorted flags + ceil(timeoutMs / 100)`; bucketing the timeout keeps near-identical requests on one entry. Requests that hash to a key already in flight share its result instead of each spawning an engine. Caching is only on under `NODE_ENV=production`.
4. **Run.** The engine service validates again, sanitizes again with the same catalog, takes a slot in its per-pod concurrency gate, writes the snippet (plus any prelude scripts) to a temp dir and spawns the binary. Combined output is capped at 2 MB and the wall clock at the clamped timeout.
5. **Answer.** The gateway maps engine failures to HTTP (`408` → `504`, `5xx` → `502`, `429` passes through with `Retry-After`) and adds `meta.durationMs`, `meta.engine` and `meta.cacheHit`.

## Trace requests

`POST /api/trace/execute/type-conversion` and `/equality` follow the same shape but proxy to the trace service and spend from the _general_ and _trace_ buckets rather than _heavy_. The trace service runs each request in a worker thread with an execution budget; see [[Trace Service]].

Two catalog endpoints — `GET /api/trace/functions` and `GET /api/spec/:functionName` — are still served by the frontend straight from the trace service, which is why the frontend keeps a network path to it. The gateway does not proxy those yet.

## Design decisions worth knowing

- **One engine implementation, four specs.** Each `apps/engine-*/src/spec.ts` only states what differs: the binary, the flags applied server-side, which globals to lock down, how to read the version. Everything else — schema, sanitizer, concurrency gate, temp dir, spawn, output cap, `/healthz` — is `packages/engine-runtime`. See [[Engines]].
- **The flag catalog cannot drift.** `flagCatalog` in `packages/engine-runtime/src/flags.ts` is imported by the gateway _and_ by every engine through the same `file:` dependency. `EngineKind`, the request enum, `/api/flags` and the OpenAPI document are all derived from it, so adding an engine to the catalog is a compile error in the gateway's URL map until someone decides where that engine lives.
- **Engines that execute get a lockdown.** `d8` and `jsc` run the snippet, and both shells expose file-system primitives as plain globals. The runtime generates an in-realm shim that replaces them with throwing stubs and loads it before the snippet. SpiderMonkey and Hermes only compile and disassemble; nothing runs. See [[Security]].
- **Redis is shared on purpose, and hashed.** Cache entries, rate-limit windows and API-key records live in one `allkeys-lru` instance. Client identities and keys are hashed before they become Redis key names, so a dump yields nothing usable.
- **Nothing is read at import time.** `buildApp({ config, redis })` assembles the gateway from an explicit context; `server.ts` is the only place that reads the environment or opens a socket. That is what lets the whole request pipeline be tested through `app.inject()` with a fake Redis.

## Repository layout

```
apps/
  api/                  Fastify gateway
  frontend/src/         Next.js app (package.json lives here, not in apps/frontend/)
  engine-v8/            d8 wrapper          ┐
  engine-hermes/        hermes wrapper      │ all four: config.ts + spec.ts + server.ts
  engine-jsc/           jsc wrapper         │ over @jslab/engine-runtime
  engine-spidermonkey/  js-shell wrapper    ┘
  trace-service/        engine262 tracer (engine262/ is a git submodule)
packages/engine-runtime/ shared engine runtime + flag catalog
engines/dockerfiles/    Dockerfiles that build the engine binaries themselves
infra/                  kustomize overlays, NetworkPolicy, node-level config, OPA policy
e2e/                    Playwright suite against a running stack
scripts/                smoke test, manifest validation, engine-image checks
docs/                   infra map, releasing, test-coverage notes
```

Deeper diagrams of the Kubernetes topology live in [`docs/infra.md`](https://github.com/pavlof01/jslab/blob/main/docs/infra.md).
