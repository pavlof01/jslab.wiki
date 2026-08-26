# Engines

Each of the four engine services is a thin HTTP wrapper around one command-line shell. They share one implementation — `packages/engine-runtime` — and differ only in an `EngineSpec` that says which binary to run, how to run it and what to lock down.

## The shared runtime

`startEngineServer(spec)` (`packages/engine-runtime/src/index.ts`, with the app in `app.ts`) gives every engine the same surface:

- `POST /run` — `{ sourceText, options?: { flags?, timeoutMs? } }` → `{ ok, stdout, stderr, artifacts: [], meta }`
- `GET /healthz` — `{ ok, engine, version }`; `version` comes from a probe that runs once at startup, never per request
- `GET /openapi.json` — when the spec sets `openapiTitle` (engine-v8 does)

What happens on `/run`:

1. **Validate** the body with Zod; `sourceText` must be non-empty.
2. **Sanitize flags** with `sanitizeFlags()` over `flagCatalog[engine]` — the same function and catalog the gateway already ran. Rejected flags come back in `meta.droppedFlags`.
3. **Concurrency gate.** A pod runs at most `MAX_CONCURRENCY` (4) engine processes at once. Above that the service answers `429` with `Retry-After: 1` — not `503`, because the gateway would fold a 5xx into a generic `502` and lose the backpressure signal.
4. **Temp dir.** A fresh `mkdtemp` directory (prefix per engine) receives `snippet.js` and every prelude script. `invoke()` gets their absolute paths, in load order, as `preludePaths`.
5. **Spawn** the binary with the arguments `invoke()` built, `SIGKILL`ed at `timeoutMs`. stdout and stderr are captured; when their combined size passes `MAX_OUTPUT_BYTES` (2 MB) the process is killed and `meta.outputTruncated: true` plus `meta.outputLimitBytes` are set.
6. **Reply.** A timeout is `408 { ok: false, error: "execution timed out" }` (the gateway turns it into `504`); a spawn failure is `500`.

### Lockdown

`blockedGlobals` on a spec makes the runtime generate an in-realm shim (`lockdown.ts`) that replaces each named global with a stub that throws, and hands its path back as the first entry of `preludePaths` so it loads before the snippet. Set it for any shell that **executes** the snippet; compile-only shells need none. The `nightly-engines` workflow proves the shim holds inside the real `d8` and `jsc` binaries, not just in unit tests — see [[Testing]].

## The four engines

|                       | V8                                                                     | Hermes                                                                                 | JavaScriptCore                                                                                                  | SpiderMonkey                                         |
| --------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Engine key            | `v8`                                                                   | `hermes`                                                                               | `jsc`                                                                                                           | `sm`                                                 |
| Binary                | `d8` — `D8_PATH`, default `/opt/v8/d8`                                 | `hermes` — `HERMES_PATH`, default `/usr/bin/hermes` (Compose: `/usr/local/bin/hermes`) | `jsc` — `JSCSHELL_PATH`, default `jsc` on `PATH`                                                                | `js` — `SM_PATH`, default `js` on `PATH`             |
| Command line          | `d8 --max-old-space-size=<MAX_HEAP_MB> <flags> lockdown.js snippet.js` | `hermes -dump-bytecode <flags> snippet.js`                                             | `jsc -d <flags> lockdown.js console-shim.js snippet.js`                                                         | `js <flags> -e <wrapper>` with the temp dir as cwd   |
| Executes the snippet? | Yes                                                                    | No — compiles and dumps                                                                | Yes                                                                                                             | No — the wrapper disassembles `new Function(source)` |
| Locked-down globals   | `read`, `readbuffer`, `readline`                                       | —                                                                                      | `readFile`, `writeFile`, `openFile`, `load`, `run`, `runString`, `readline`, `checkSyntax`, `checkModuleSyntax` | —                                                    |
| Preludes              | lockdown shim                                                          | —                                                                                      | lockdown shim, then a `console` shim mapping `console.*` to `print`                                             | —                                                    |
| Version probe         | `d8 -e 'print(version())'`                                             | `hermes --version` → `<release> (HBC <bytecode version>)`                              | none — the shell cannot report one, so `/healthz` says `null`                                                   | `js --version` → `JavaScript-C…`                     |
| Flag order            | sorted                                                                 | sorted                                                                                 | as given (`sortFlags: false`)                                                                                   | sorted                                               |
| Base image            | `pavlof01/v8-d8:latest`                                                | `pavlof01/hermes:latest`                                                               | `pavlof01/jsc:debug`                                                                                            | `pavlof01/spidermonkey:debug`                        |

Per-engine notes:

- **V8** — `--max-old-space-size` comes from `MAX_HEAP_MB` (1536) and is kept under the pod's memory limit so a greedy script hits a JavaScript `RangeError` instead of OOM-killing the pod. Everything you see from V8 is flag-driven; with no flags `d8` prints only what the snippet prints.
- **Hermes** — `-dump-bytecode` is always on. `-O` runs the optimizer first; `-strict` compiles in strict mode.
- **JavaScriptCore** — `-d` is always on. The shell has no `console`, hence the shim. The service scrubs `JSC_PATH` out of the child's environment and names its own setting `JSCSHELL_PATH`, because jsc parses every `JSC_*` environment variable as a VM option.
- **SpiderMonkey** — the shell runs a small wrapper (`-e`) that reads `snippet.js` from the temp dir, compiles it with `new Function(source)` and disassembles it with `dis()` (falling back to `disassemble()` / `disassembleScript()` in other builds). A compile error prints `ERROR: compile failed` and exits 1. `--baseline-eager` / `--ion-eager` change what the JIT tiers do, but the snippet body is never executed.

## Engine base images

The binaries themselves are built by the Dockerfiles in `engines/dockerfiles/`:

| Dockerfile                                      | Produces                       | Source                                                                 |
| ----------------------------------------------- | ------------------------------ | ---------------------------------------------------------------------- |
| `Dockerfile.v8` (plus `.amd` / `.arm` variants) | `d8`                           | `depot_tools` → `fetch v8` → `gclient sync`; tip of tree at build time |
| `Dockerfile.hermes`                             | `hermes`, `hermesc`, `hbcdump` | `facebook/hermes`, `main`                                              |
| `Dockerfile.jsc`                                | `jsc`                          | WebKit at `WEBKIT_REF` (default `main`)                                |
| `Dockerfile.spidermonkey`                       | the `js` shell                 | Firefox tag `FIREFOX_TAG` (default `FIREFOX_134_0_RELEASE`)            |

Prebuilt images are published under the [`pavlof01/*` Docker Hub namespace](https://hub.docker.com/u/pavlof01). The engine service Dockerfiles take them as build args (`V8_BASE_IMAGE`, `HERMES_BASE_IMAGE`, `JSC_BASE_IMAGE`, `SPIDERMONKEY_BASE_IMAGE`), so you can point at your own layer that already contains the binary. Because those tags are mutable (`latest`, `debug`), Renovate pins their digests in the service Dockerfiles; a new binary reaches production through a Renovate PR, never through a silent rebuild.

`scripts/utils/verify-engines.sh` pulls each published image and checks that the binary answers (version, a trivial eval, a bytecode dump). `scripts/v8_flag_explorer.sh` runs `d8` over a list of flags and saves each output to a file — handy when deciding whether a flag is worth adding to the catalog.

## Adding a flag

Add a `FlagSpec` to the engine's list in `packages/engine-runtime/src/flags.ts`:

```ts
{ flag: "--trace-gc", description: "Log garbage-collection events.", category: "gc" }
```

A value-bearing flag also sets `takesValue: true` and a `valuePattern`; it is then accepted only as `--flag=value` and only when the value matches. The gateway, every engine service, `/api/flags`, the OpenAPI document and the frontend's pickers pick it up on the next build — there is no second list to update. The full catalog is on [[Engine Flags]].

## Adding an engine

1. Add its key and flags to `flagCatalog`. `ENGINE_KINDS` is derived from the catalog, so the gateway's `engineBaseUrls()` stops compiling until you add an `ENGINE_<NAME>_URL` setting to `apps/api/src/config.ts` and map it there.
2. Create `apps/engine-<name>/` with a `config.ts` (extend `engineEnvBase` with the binary path and nothing else), a `spec.ts` (`buildEngineSpec(config): EngineSpec`) and a `server.ts` that calls `startEngineServer`. Copy an existing Dockerfile — the api and engine images build from the repo root.
3. Wire it into `docker-compose.yml`, `skaffold.yaml`, `infra/k8s/base/` (Deployment, Service, the NetworkPolicy allowlist, the api ConfigMap), a `deploy-engine-<name>.yml` workflow and the CI matrix in `ci.yml`.
4. Add the key to the frontend's `EngineKey` enum, give it a tab label and a bytecode grammar for highlighting.
