# Trace Service

`apps/trace-service/` powers the `/type-conversion` and `/equality` pages. It runs a fork of [engine262](https://github.com/engine262/engine262) — a JavaScript-in-JavaScript implementation of ECMA-262 — instrumented to record every step of the abstract operations it executes. The fork lives at [pavlof01/engine262](https://github.com/pavlof01/engine262), branch `jslab/trace-instrumentation`, vendored as a git submodule at `apps/trace-service/engine262`.

Unlike the engine services it spawns no binary and does not use `packages/engine-runtime`: engine262 runs inside a worker thread of the Node process.

## Endpoints

These are the service's own routes (port 8080 in the container; Compose and Skaffold publish it on `localhost:8085`). The gateway proxies the two `execute` routes as `/api/trace/execute/*`; the frontend calls `/functions` and `/spec/:name` directly.

| Route                           | Purpose                                                                                                                                   |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /healthz`                  | `{ ok: true }`                                                                                                                            |
| `GET /functions`                | The catalog: `available_functions`, `function_meta` (category + arity), `supported_operators`, and a description of the execute endpoints |
| `POST /execute/type-conversion` | `{ functionName, input, preferredType? }` — trace one unary abstract operation                                                            |
| `POST /execute/equality`        | `{ input }` — parse a binary expression, pick the spec algorithm, trace it                                                                |
| `GET /spec/:functionName`       | The ECMA-262 clauses that operation can reach, as HTML for the spec panel; `404` for an unknown name; cached for an hour in production    |

Request and response shapes are on [[API Reference]].

## What can be traced

Everything comes from one table, `src/server/operations.ts`. Each entry names the engine262 call, its category and the spec clauses its panel shows; the client-facing list, the request schema's enum, the dispatch and the spec panel are all derived from it.

### Unary operations (`type-conversion`)

| Operation       | Spec clauses shown                                                  |
| --------------- | ------------------------------------------------------------------- |
| `ToNumber`      | ToNumber, StringToNumber, StringNumericValue, the ToPrimitive chain |
| `ToNumeric`     | ToNumeric, the ToPrimitive chain, ToNumber                          |
| `ToString`      | ToString, Number::toString, the ToPrimitive chain                   |
| `ToBoolean`     | ToBoolean                                                           |
| `ToPrimitive`   | the ToPrimitive chain (honours `preferredType`)                     |
| `ToObject`      | ToObject                                                            |
| `ToPropertyKey` | ToPropertyKey, the ToPrimitive chain, ToString, Number::toString    |
| `ToLength`      | ToLength, ToNumber, the ToPrimitive chain                           |
| `ToIndex`       | ToIndex, ToNumber, the ToPrimitive chain                            |

"The ToPrimitive chain" is `ToPrimitive → OrdinaryToPrimitive → GetMethod → GetV → ToObject → Get → Call` — the path any conversion takes when it has to call back into user code (`valueOf`, `toString`, `Symbol.toPrimitive`).

### Binary expressions (`equality`)

The input is split on the first operator found (longest first, so `===` wins over `==`) and dispatched:

| Operator | Algorithm                                             | Post-processing                                            |
| -------- | ----------------------------------------------------- | ---------------------------------------------------------- |
| `==`     | `IsLooselyEqual(a, b)`                                |                                                            |
| `!=`     | `IsLooselyEqual(a, b)`                                | result negated                                             |
| `===`    | `IsStrictlyEqual(a, b)`                               |                                                            |
| `!==`    | `IsStrictlyEqual(a, b)`                               | result negated                                             |
| `<`      | `AbstractRelationalComparison(a, b, LeftFirst=true)`  | `undefined` → `false`                                      |
| `>`      | `AbstractRelationalComparison(b, a, LeftFirst=false)` | operands swapped; `LeftFirst=false` keeps evaluation order |
| `<=`     | `AbstractRelationalComparison(b, a, LeftFirst=false)` | `true` or `undefined` → `false`, otherwise `true`          |
| `>=`     | `AbstractRelationalComparison(a, b, LeftFirst=true)`  | same transform                                             |
| `+`      | `ApplyStringOrNumericBinaryOperator(a, "+", b)`       |                                                            |

The response reports which algorithm actually ran (`effectiveAlgoId`) and the operator it detected (`detectedOperator`); `root` holds the invocation tree, with sub-algorithms nested inside the steps that called them.

## The sandbox

`src/server/execute/` runs each trace in a **worker thread** (`sandbox.ts`, `worker.ts`, bootstrapped by `worker-bootstrap.mjs`) rather than on the request thread:

- The input expression is evaluated by engine262 itself, so user code — a `valueOf` that loops forever, an object with ten thousand getters — is bounded by an execution **budget**. Exceeding it kills the worker and yields `400 execution_budget_exceeded`: a client error, because a retry would burn the same CPU.
- The worker serves one trace at a time; a concurrent request gets `429 trace_worker_busy` with `Retry-After: 1`, the same backpressure contract the engine services use.
- `parse.ts` handles expression parsing only; `serialize.ts` turns engine262 values and the trace tree into JSON.

The instrumentation itself — how engine262 reports each step — is `src/trace/index.mts`.

## Spec panel

`GET /spec/:functionName` assembles HTML from `ecma-spec.html`, a checked-in copy of the relevant ECMA-262 clauses, using the clause list for that operation from the registry (`FUNCTION_ALGOS`). `BinaryExpression` has a curated reading order covering all four algorithms plus the numeric operations they can reach. The text reproduces the [ECMA-262 specification](https://tc39.es/ecma262/), © Ecma International.

## Configuration

| Variable            | Default   | Meaning                             |
| ------------------- | --------- | ----------------------------------- |
| `PORT`              | `8080`    |                                     |
| `HOST`              | `0.0.0.0` |                                     |
| `MAX_TIMEOUT_MS`    | `5000`    | Upper bound on a trace's wall clock |
| `MAX_SOURCE_LENGTH` | `20000`   | Longest `input` accepted            |
| `LOG_LEVEL`         | `info`    |                                     |

The config module lives at the package root (`apps/trace-service/config.ts`), not under `src/`.

## Working on it

```bash
cd apps/trace-service
git submodule update --init --recursive   # nothing builds or tests without engine262
npm ci
npm run dev         # tsx watch → localhost:8080
npm test            # vitest
npm run typecheck   # what CI runs (npm run build is the same check and emits nothing)
```

- **Adding an operation** is one entry in `operations.ts` (call + category + clause list) plus its clauses in `ecma-spec.html`.
- engine262 is vendored as TypeScript that uses decorators. `vitest.config.mts` transforms `engine262/src/**` with `experimentalDecorators` itself; without that plugin most suites fail to load with a bare `SyntaxError: Invalid or unexpected token`. See [[Testing]].
- The `deploy-trace-service` workflow also triggers on `.gitmodules`, and CI's `submodule-gitlinks` job fails when the superproject points at an engine262 commit that is not on the fork's remote. Set `git config push.recurseSubmodules on-demand` once — see [[Development]].
