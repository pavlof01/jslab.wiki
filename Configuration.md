# Configuration

Every service reads its environment once at startup through a Zod schema and refuses to start on a bad value, naming the service in the error. Defaults below are the schema defaults; production values that differ are set in `infra/k8s/base/api-configmap.yaml` and the Deployments' `env:`; the local values are in `docker-compose.yml`.

## API gateway (`apps/api/src/config.ts`)

| Variable                           | Default                           | Meaning                                                                                                      |
| ---------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `PORT` / `HOST`                    | `8080` / `0.0.0.0`                |                                                                                                              |
| `REDIS_URL`                        | `redis://redis:6379`              | Cache, rate limits and API keys                                                                              |
| `ENGINE_V8_URL`                    | `http://engine-v8:8080`           |                                                                                                              |
| `ENGINE_HERMES_URL`                | `http://engine-hermes:8080`       |                                                                                                              |
| `ENGINE_SM_URL`                    | `http://engine-spidermonkey:8080` |                                                                                                              |
| `ENGINE_JSC_URL`                   | `http://engine-jsc:8080`          |                                                                                                              |
| `TRACE_SERVICE_URL`                | `http://trace-service:8080`       |                                                                                                              |
| `CACHE_TTL_SECONDS`                | `600`                             | Positive cache entries                                                                                       |
| `NEGATIVE_CACHE_TTL_SECONDS`       | `30`                              | Deterministic failures (bad input, engine timeout)                                                           |
| `RATE_LIMIT_PER_MIN`               | `60`                              | Anonymous _general_ bucket                                                                                   |
| `RATE_LIMIT_HEAVY_PER_MIN`         | `20`                              | Anonymous _heavy_ bucket — engine spawns                                                                     |
| `TRACE_RATE_LIMIT_PER_MIN`         | `30`                              | Anonymous _trace_ bucket                                                                                     |
| `API_KEY_RATE_LIMIT_PER_MIN`       | `240`                             | A key's general and trace quota                                                                              |
| `API_KEY_HEAVY_RATE_LIMIT_PER_MIN` | `60`                              | A key's heavy quota — deliberately not 240                                                                   |
| `API_KEY_ISSUE_PER_HOUR`           | `5`                               | Keys one IP may mint per hour                                                                                |
| `API_KEY_TTL_SECONDS`              | `2592000` (30 days)               | Key lifetime                                                                                                 |
| `API_KEY_MAX_PER_ISSUER`           | `10`                              | Live keys one IP may hold                                                                                    |
| `REDIS_COMMAND_TIMEOUT_MS`         | `300`                             |                                                                                                              |
| `MAX_TIMEOUT_MS`                   | `5000`                            | Upper clamp for `options.timeoutMs`                                                                          |
| `MIN_TIMEOUT_MS`                   | `250`                             | Lower clamp — below it even a trivial snippet only ever times out                                            |
| `DEFAULT_TIMEOUT_MS`               | `2000`                            |                                                                                                              |
| `MAX_FLAGS`                        | `10`                              | Flags considered per request                                                                                 |
| `MAX_SOURCE_LENGTH`                | `20000`                           | Characters of `sourceText`                                                                                   |
| `REQUEST_BODY_LIMIT_BYTES`         | `524288`                          | 512 KB                                                                                                       |
| `LOG_LEVEL`                        | `info`                            |                                                                                                              |
| `TRUST_PROXY_HOPS`                 | `1`                               | Fastify `trustProxy` hop **count** — how many proxies sit between the pod and the client; `0` trusts nothing |
| `CLIENT_IP_HEADER`                 | `cf-connecting-ip`                | Header read before `req.ip`; set to `""` when not behind Cloudflare (Compose does)                           |
| `NODE_ENV`                         | —                                 | Response caching is on **only** when `production`                                                            |

The engine and trace URLs are a `Record<EngineKind, string>`, so a new engine in the flag catalog is a compile error here until its URL is configured.

## Engine services

All four share `engineEnvBase` from `packages/engine-runtime/src/config.ts`. These defaults are a contract with the gateway (it clamps timeouts against `MAX_TIMEOUT_MS`, sizes its cache guard against `MAX_OUTPUT_BYTES`), so they live in the base schema only.

| Variable             | Default            | Meaning                                                                          |
| -------------------- | ------------------ | -------------------------------------------------------------------------------- |
| `PORT` / `HOST`      | `8080` / `0.0.0.0` |                                                                                  |
| `MAX_TIMEOUT_MS`     | `5000`             |                                                                                  |
| `DEFAULT_TIMEOUT_MS` | `2000`             |                                                                                  |
| `MAX_OUTPUT_BYTES`   | `2097152` (2 MB)   | Combined stdout + stderr cap; past it the process is killed and output truncated |
| `MAX_FLAGS`          | `10`               |                                                                                  |
| `MAX_SOURCE_LENGTH`  | `20000`            |                                                                                  |
| `MAX_CONCURRENCY`    | `4`                | Engine processes per pod; excess `/run` requests get `429` + `Retry-After`       |
| `LOG_LEVEL`          | `info`             |                                                                                  |

Each engine adds only what is its own:

| Service               | Variable        | Default           | Notes                                                                                          |
| --------------------- | --------------- | ----------------- | ---------------------------------------------------------------------------------------------- |
| `engine-v8`           | `D8_PATH`       | `/opt/v8/d8`      |                                                                                                |
| `engine-v8`           | `MAX_HEAP_MB`   | `1536`            | `--max-old-space-size`; keep it under the pod's memory limit                                   |
| `engine-hermes`       | `HERMES_PATH`   | `/usr/bin/hermes` | Compose sets `/usr/local/bin/hermes`                                                           |
| `engine-jsc`          | `JSCSHELL_PATH` | `jsc`             | `JSC_PATH` is still read for older manifests, then scrubbed — jsc treats `JSC_*` as VM options |
| `engine-spidermonkey` | `SM_PATH`       | `js`              |                                                                                                |

## Trace service (`apps/trace-service/config.ts`)

| Variable            | Default            |
| ------------------- | ------------------ |
| `PORT` / `HOST`     | `8080` / `0.0.0.0` |
| `MAX_TIMEOUT_MS`    | `5000`             |
| `MAX_SOURCE_LENGTH` | `20000`            |
| `LOG_LEVEL`         | `info`             |

## Frontend (`apps/frontend/src`)

Read on the server only; nothing here is `NEXT_PUBLIC_*`.

| Variable                  | Default                           | Meaning                                                                                                      |
| ------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `JSLAB_BACKEND_URL`       | `http://localhost:8080`           | The gateway, for `/api/run` and `/api/trace/execute/*`; `http://api:8080` in Compose and Kubernetes          |
| `JSLAB_TRACE_BACKEND_URL` | falls back to `JSLAB_BACKEND_URL` | Send trace executions to a different gateway                                                                 |
| `TRACE_SERVICE_URL`       | `http://localhost:8085`           | The trace service, for `/api/trace/functions`, `/api/spec/:name` and the SSR initial trace                   |
| `JSLAB_REMOTE_SITE`       | unset                             | When set, the catalog and spec HTML are fetched from that site's `/api/...` instead of a local trace service |
| `SITE_ORIGIN`             | `https://jslab.su`                | Canonical URLs, `robots.txt`, the sitemap, share links; must be an absolute URL                              |
| `NODE_ENV`                |                                   |                                                                                                              |

## Test and script variables

| Where                     | Variable                                                              | Meaning                                                                                           |
| ------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `e2e/`                    | `E2E_BASE_URL` (`http://localhost:3000`)                              | The site under test                                                                               |
| `e2e/`                    | `E2E_GATEWAY_URL` (`http://localhost:8080`)                           | Where `gateway.spec.ts` looks for the gateway; those tests skip themselves when it is unreachable |
| `apps/api` tests          | `TEST_REDIS_URL`                                                      | Runs `app.redis.test.ts` against a real Redis (CI's `api-redis` job)                              |
| `scripts/smoke-test.sh`   | `JSLAB_BASE_URL`, `JSLAB_SMOKE_UA`, `JSLAB_SMOKE_TOKEN`, `CURL_FLAGS` | Target site, the browser User-Agent Cloudflare expects, an optional WAF-skip token                |
| `scripts/validate-k8s.sh` | `KUSTOMIZE_PATH`, `KUSTOMIZE_FLAGS`, `POLICY_DIR`, `KUBE_VERSION`     | Which overlay to render and validate                                                              |
| `docker-compose.e2e.yml`  | `RATE_LIMIT_*` = `100000`                                             | Lifts anonymous limits so a whole browser suite can share one address                             |
