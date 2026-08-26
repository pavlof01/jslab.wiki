# API Reference

The gateway publishes its own OpenAPI document at `GET /api/openapi.json` and a browsable reference at [`/api/docs`](https://jslab.su/api/docs). This page is the narrative version: what each endpoint does, what the limits are, and what the error codes mean.

Base URLs:

- Public: `https://jslab.su`
- Local Compose stack: `http://localhost:8080` (the gateway) or `http://localhost:3000` (through the frontend's route handlers — same paths, same bodies)

Bodies are JSON; the request body limit is 512 KB.

## Endpoints

| Endpoint                                  | Purpose                                                                                   |
| ----------------------------------------- | ----------------------------------------------------------------------------------------- |
| `POST /api/run`                           | Run a snippet on one engine                                                               |
| `GET /api/flags`                          | The per-engine flag catalog, with descriptions and categories                             |
| `GET /api/engines`                        | Each engine key with the version string its binary reports                                |
| `POST /api/trace/execute/type-conversion` | Trace one abstract operation (`ToNumber`, `ToPrimitive`, …) on a value                    |
| `POST /api/trace/execute/equality`        | Trace a binary expression (`{} == ![]`, `1 < "2"`, `[] + {}`) through the spec algorithms |
| `POST /api/keys`                          | Mint a self-service API key                                                               |
| `DELETE /api/keys`                        | Revoke the key presented in the request                                                   |
| `GET /api/openapi.json`, `GET /api/docs`  | OpenAPI document and the reference UI                                                     |
| `GET /healthz`                            | Liveness: `{ ok: true, redis: "<ioredis status>" }`                                       |
| `GET /metrics`                            | Prometheus metrics                                                                        |

Two more paths exist under `/api` but are served by the **frontend**, not the gateway: `GET /api/trace/functions` (the trace catalog) and `GET /api/spec/:functionName` (rendered ECMA-262 clauses as HTML). See [[Trace Service]].

## `POST /api/run`

### Request

```json
{
  "engine": "v8",
  "sourceText": "function add(a, b) { return a + b } add(1, 2)",
  "options": {
    "flags": ["--print-bytecode"],
    "timeoutMs": 2000
  }
}
```

| Field               | Type     | Rules                                                                                                                           |
| ------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `engine`            | string   | One of `v8`, `hermes`, `sm` (SpiderMonkey), `jsc`                                                                               |
| `sourceText`        | string   | Non-empty; at most **20 000** characters (`MAX_SOURCE_LENGTH`)                                                                  |
| `options.flags`     | string[] | Optional. Filtered against the engine's allowlist (see [[Engine Flags]]); the first **10** entries are considered (`MAX_FLAGS`) |
| `options.timeoutMs` | integer  | Optional. Clamped into **[250, 5000]**; default **2000**                                                                        |

### Response

```json
{
  "ok": true,
  "stdout": "…",
  "stderr": "…",
  "artifacts": [],
  "meta": {
    "durationMs": 91,
    "engine": "v8",
    "cacheHit": false
  }
}
```

- `artifacts` is part of the contract but every engine currently returns it empty — all output is text on `stdout` / `stderr`.
- `meta` can also carry:
  - `droppedFlags: string[]` — flags the allowlist rejected, echoed verbatim.
  - `outputTruncated: true` and `outputLimitBytes` — the combined output hit the 2 MB cap (`MAX_OUTPUT_BYTES`) and was cut.
  - `retryAfter: number` — seconds to wait, on a `429`.
- A run whose snippet throws still comes back `ok: true` with the engine's error text on `stderr`; `ok: false` means the run itself could not complete.

### Status codes

| Status | Meaning                                                                                                                 |
| ------ | ----------------------------------------------------------------------------------------------------------------------- |
| `200`  | Ran (or served from cache)                                                                                              |
| `400`  | Validation failed (`error` names the field), or the engine reported bad input                                           |
| `401`  | An API key was presented but is invalid or expired                                                                      |
| `429`  | A rate-limit bucket is exhausted, or the engine pod's concurrency gate is full (`"engine busy"`). Carries `Retry-After` |
| `502`  | The engine service was unreachable, answered 5xx, or returned something that is not JSON                                |
| `503`  | The gateway itself is under pressure (event-loop lag or memory); `Retry-After: 10`                                      |
| `504`  | The engine killed the run at the timeout                                                                                |

### Caching

Cache entries are keyed by `engine + sourceText + sorted flags + ceil(timeoutMs/100)` and live for `CACHE_TTL_SECONDS` (600). A deterministic failure — a `400` or a `504` — is cached for `NEGATIVE_CACHE_TTL_SECONDS` (30) so a snippet that reliably fails does not burn an engine slot on every hit. Infrastructure failures (`502`, `429`) are never cached. Caching is disabled entirely unless `NODE_ENV=production`, so a local Compose stack always reports `cacheHit: false`.

## Rate limits

Counters live in Redis, in fixed one-minute windows, and are layered per **bucket**. Every response carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` for the bucket that was checked last; a `429` adds `Retry-After` and `meta.retryAfter`.

| Bucket    | Spent by                                                            | Anonymous (per IP) | With an API key         |
| --------- | ------------------------------------------------------------------- | ------------------ | ----------------------- |
| `general` | Every request to `/api/run`, `/api/engines`, `/api/trace/execute/*` | 60 / min           | 240 / min               |
| `heavy`   | A `/api/run` **cache miss** — the requests that spawn a process     | 20 / min           | 60 / min (separate cap) |
| `trace`   | Every `/api/trace/execute/*` request                                | 30 / min           | 240 / min               |

A key deliberately does **not** lift the heavy bucket to 240: that would turn one key into a 12× amplifier over the anonymous engine-spawning budget. Presenting an invalid key first spends from the anonymous general bucket and then gets a `401`, so guessing keys costs exactly what any other traffic from that address costs.

If Redis is unreachable the limiter **fails open** and logs; the engines still have their own per-pod concurrency gates.

The client IP is read from `CF-Connecting-IP` when present (Cloudflare overwrites it on every request, so it cannot be forged) and otherwise from `req.ip` under a trusted-hop count. See [[Deployment]] for what to set when you are not behind Cloudflare.

## API keys

There is no account system. A key is an opaque bearer token stored (hashed) in Redis with its own quota.

```bash
# Mint one — the Content-Type header is required
curl -sS -X POST https://jslab.su/api/keys -H 'content-type: application/json' -d '{}'
```

```json
{
  "ok": true,
  "apiKey": "jslab_0123456789abcdef0123456789abcdef",
  "rateLimitPerMin": 240,
  "expiresInSeconds": 2592000,
  "usage": "Send the key as an 'x-api-key' header or 'Authorization: Bearer <key>' on /api/run and /api/trace/*."
}
```

- Issuance is limited to **5 keys per hour per IP**, and one IP may hold at most **10 live keys**; a key expires after **30 days**.
- Send it as `x-api-key: <key>` or `Authorization: Bearer <key>`. The frontend's `/api/run` proxy forwards `x-api-key` untouched.
- `DELETE /api/keys` with the key in either header revokes it: `200 { ok: true }`, `404` if it was already gone, `400` if no key was presented.
- Keys share the Redis instance with the cache under `allkeys-lru`, so under memory pressure a key can be evicted before its TTL; that surfaces as an unexpected `401`. Mint a new one.

## `GET /api/flags`

```json
{
  "ok": true,
  "engines": {
    "v8": [
      {
        "flag": "--print-bytecode",
        "description": "Print Ignition bytecode for every compiled function.",
        "category": "bytecode"
      },
      {
        "flag": "--print-bytecode-filter",
        "description": "…",
        "category": "bytecode",
        "takesValue": true,
        "valuePattern": "^[A-Za-z0-9_$*.]{1,64}$"
      }
    ],
    "hermes": ["…"],
    "sm": ["…"],
    "jsc": ["…"]
  }
}
```

The same table, rendered, is on [[Engine Flags]]. Not rate-limited; built once at startup.

## `GET /api/engines`

Fans out to each engine's `/healthz` (2 s timeout per probe) and reports the version its binary printed at startup. Values below are illustrative — the live answer is whatever the deployed binaries say.

```json
{
  "engines": [
    { "engine": "v8", "ok": true, "version": "14.3.0 (candidate)" },
    { "engine": "hermes", "ok": true, "version": "0.15.0 (HBC 96)" },
    { "engine": "sm", "ok": true, "version": "JavaScript-C134.0" },
    { "engine": "jsc", "ok": true, "version": null }
  ],
  "meta": { "cacheHit": false }
}
```

`version` is `null` for a binary that has no way to say (jsc). The answer is cached in Redis for 60 s; a fan-out where every engine failed is not cached. Spends from the general bucket.

## Trace endpoints

Both proxy to the trace service and spend from the general and trace buckets.

### `POST /api/trace/execute/type-conversion`

```json
{ "functionName": "ToNumber", "input": "[1]", "preferredType": "number" }
```

- `functionName` — one of `ToNumber`, `ToNumeric`, `ToString`, `ToBoolean`, `ToPrimitive`, `ToObject`, `ToPropertyKey`, `ToLength`, `ToIndex`.
- `input` — a JavaScript expression as a string (at most 20 000 characters). It is evaluated inside engine262 before the operation runs.
- `preferredType` — optional hint for `ToPrimitive` (`"string"` or `"number"`).

### `POST /api/trace/execute/equality`

```json
{ "input": "{} == ![]" }
```

`input` is a binary expression with one of `==`, `!=`, `===`, `!==`, `<`, `>`, `<=`, `>=`, `+`. The service parses out the operator, picks the spec algorithm (`IsLooselyEqual`, `IsStrictlyEqual`, `AbstractRelationalComparison`, `ApplyStringOrNumericBinaryOperator`) and traces it.

### Response

```json
{
  "success": true,
  "functionName": "BinaryExpression",
  "effectiveAlgoId": "IsLooselyEqual",
  "detectedOperator": "==",
  "result": { "type": "boolean", "value": true },
  "root": { "…": "the algorithm invocation tree; sub-algorithms nest inside call steps" }
}
```

| Status | `code`                      | Meaning                                                                                       |
| ------ | --------------------------- | --------------------------------------------------------------------------------------------- |
| `200`  | —                           | Traced                                                                                        |
| `400`  | —                           | The input did not parse or the operation threw; `error` says what                             |
| `400`  | `execution_budget_exceeded` | The input needed more steps or time than the sandbox allows — a retry would burn the same CPU |
| `429`  | `trace_worker_busy`         | The worker is busy; `Retry-After: 1`                                                          |
| `500`  | `internal_error`            | The worker crashed                                                                            |

## Metrics

`GET /metrics` exposes, besides the default Node process metrics:

- `jslab_api_runs_total{engine, outcome}` — `ok`, `cache_hit`, `engine_busy`, `error`
- `jslab_api_cache_events_total{result}` — `hit` / `miss`
- `jslab_api_rate_limited_total{budget}` — which bucket rejected
- `jslab_api_run_duration_seconds{engine, outcome}` — histogram

Nothing scrapes them by default; see the monitoring section of [[Deployment]].

## Examples

Hermes bytecode with optimizations on:

```bash
curl -sS https://jslab.su/api/run -H 'content-type: application/json' \
  -d '{"engine":"hermes","sourceText":"function f(x){return x*2} f(21)","options":{"flags":["-O"]}}'
```

V8, only the bytecode of one function, plus inline-cache tracing:

```bash
curl -sS https://jslab.su/api/run -H 'content-type: application/json' \
  -d '{"engine":"v8","sourceText":"function hot(o){return o.x} for(let i=0;i<5;i++) hot({x:i})","options":{"flags":["--print-bytecode","--print-bytecode-filter=hot","--trace-ic"]}}'
```

Trace `[] + {}`:

```bash
curl -sS https://jslab.su/api/trace/execute/equality -H 'content-type: application/json' \
  -d '{"input":"[] + {}"}'
```
