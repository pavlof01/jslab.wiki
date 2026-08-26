# Engine Flags

Every flag a client may pass is listed in one place — `flagCatalog` in [`packages/engine-runtime/src/flags.ts`](https://github.com/pavlof01/jslab/blob/main/packages/engine-runtime/src/flags.ts) — and served live at `GET /api/flags`. The gateway and every engine service run the same `sanitizeFlags()` over that catalog, so a flag can never be accepted by one layer and dropped by the other. This page is the catalog rendered; the source is authoritative.

## How flags are filtered

- A flag must start with `-` and match a catalog entry **by name**. `--print-bytecode ` (trailing space) is trimmed first; `print-bytecode` (no dashes) is rejected.
- A flag that takes a value is accepted only as `--flag=value`, and only when the value matches its pattern. A plain flag given a value (`--trace-opt=1`) is rejected.
- Duplicates are dropped after the first occurrence, so a second `--print-bytecode-filter=` cannot override the first inside the engine.
- Only the first `MAX_FLAGS` (10) entries of the list are considered; padding the request with junk does not raise the budget.
- Accepted flags are sorted for a stable cache key, except for JavaScriptCore, where order is preserved.
- Everything rejected comes back verbatim in `meta.droppedFlags` — but only when that flag _name_ never reached the engine. A rejected duplicate of an accepted flag is not reported, because the flag did run.

## Applied server-side (never pass these)

| Engine         | Always on                                              |
| -------------- | ------------------------------------------------------ |
| V8             | `--max-old-space-size=<MAX_HEAP_MB>` (1536 by default) |
| Hermes         | `-dump-bytecode`                                       |
| JavaScriptCore | `-d`                                                   |
| SpiderMonkey   | a `dis()` wrapper passed with `-e`                     |

So Hermes, JSC and SpiderMonkey dump bytecode with an empty flag list; V8 prints nothing extra unless you ask.

## V8 (`d8`) — 36 flags

| Flag                                | Category      | What it does                                                                                                    |
| ----------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------- |
| `--allow-natives-syntax`            | runtime       | Enable `%`-prefixed runtime intrinsics such as `%OptimizeFunctionOnNextCall`.                                   |
| `--no-liftoff`                      | wasm          | Skip the Liftoff wasm baseline tier; compile with TurboFan directly.                                            |
| `--no-wasm-async-compilation`       | wasm          | Compile WebAssembly synchronously so output stays ordered.                                                      |
| `--print-all-code`                  | codegen       | Dump every code object V8 generates (very large output).                                                        |
| `--print-all-exceptions`            | diagnostics   | Print every thrown exception, including caught ones.                                                            |
| `--print-ast`                       | parser        | Print the abstract syntax tree produced by the parser.                                                          |
| `--print-break-location`            | diagnostics   | Print source positions used as debugger break locations.                                                        |
| `--print-builtin-code`              | codegen       | Disassemble V8's built-in code objects.                                                                         |
| `--print-builtin-size`              | codegen       | Report the code size of each built-in.                                                                          |
| `--print-bytecode`                  | bytecode      | Print Ignition bytecode for every compiled function.                                                            |
| `--print-bytecode-filter=<pattern>` | bytecode      | Limit `--print-bytecode` to functions matching this name pattern (supports `*`). Value: `[A-Za-z0-9_$*.]{1,64}` |
| `--print-code`                      | codegen       | Disassemble generated machine code.                                                                             |
| `--print-code-verbose`              | codegen       | Disassemble generated code with relocation and metadata detail.                                                 |
| `--print-deopt-stress`              | optimization  | Print deoptimization points visited under deopt stress.                                                         |
| `--print-flag-values`               | diagnostics   | Print every V8 flag and its effective value.                                                                    |
| `--print-maglev-code`               | optimization  | Disassemble code produced by the Maglev mid-tier compiler.                                                      |
| `--print-maglev-deopt-verbose`      | optimization  | Explain each Maglev deoptimization in detail.                                                                   |
| `--print-maglev-graph`              | optimization  | Print the Maglev IR graph.                                                                                      |
| `--print-maglev-graphs`             | optimization  | Print the Maglev IR graph after each phase.                                                                     |
| `--print-opt-code`                  | optimization  | Disassemble optimized (TurboFan) code.                                                                          |
| `--print-opt-source`                | optimization  | Print the source of functions that get optimized.                                                               |
| `--print-regexp-bytecode`           | regexp        | Print the bytecode of the regexp interpreter.                                                                   |
| `--print-regexp-code`               | regexp        | Disassemble compiled regexp code.                                                                               |
| `--print-regexp-graph`              | regexp        | Print the regexp compiler's graph.                                                                              |
| `--print-scopes`                    | parser        | Print the scope chain the parser built.                                                                         |
| `--print-turbolev-frontend`         | optimization  | Print the Turbolev frontend graph.                                                                              |
| `--print-turbolev-inline-functions` | optimization  | Print functions inlined by Turbolev.                                                                            |
| `--print-wasm-code`                 | wasm          | Disassemble compiled WebAssembly code.                                                                          |
| `--print-wasm-stub-code`            | wasm          | Disassemble WebAssembly stub code.                                                                              |
| `--trace-deopt`                     | optimization  | Log every deoptimization with its reason.                                                                       |
| `--trace-ic`                        | inline-caches | Log inline-cache state transitions (monomorphic → polymorphic → megamorphic).                                   |
| `--trace-ignition`                  | bytecode      | Trace bytecode execution in the Ignition interpreter.                                                           |
| `--trace-maps`                      | object-shapes | Log hidden-class (Map) creation and transitions.                                                                |
| `--trace-maps-details`              | object-shapes | Log hidden-class transitions with per-property detail.                                                          |
| `--trace-opt`                       | optimization  | Log which functions get optimized and when.                                                                     |
| `--trace-opt-verbose`               | optimization  | Log optimization decisions with the reasoning behind them.                                                      |

Useful combinations:

- **Bytecode of one function only:** `--print-bytecode --print-bytecode-filter=myFn`
- **Watch optimization happen:** `--allow-natives-syntax --trace-opt --trace-deopt`, then call `%OptimizeFunctionOnNextCall(f)` in the snippet
- **Hidden classes and ICs:** `--trace-maps --trace-ic` on a loop that builds objects with properties in different orders
- **The Maglev graph:** `--allow-natives-syntax --print-maglev-graph` with `%OptimizeMaglevOnNextCall(f)`

## Hermes (`hermes`) — 3 flags

| Flag                   | Category     | What it does                                             |
| ---------------------- | ------------ | -------------------------------------------------------- |
| `-O`                   | optimization | Enable Hermes optimizations before emitting bytecode.    |
| `-gc-sanitize-handles` | gc           | Move objects on every allocation to surface handle bugs. |
| `-strict`              | runtime      | Compile the snippet in strict mode.                      |

## SpiderMonkey (`js`) — 2 flags

| Flag               | Category     | What it does                                                        |
| ------------------ | ------------ | ------------------------------------------------------------------- |
| `--baseline-eager` | optimization | Compile with the Baseline JIT immediately instead of after warm-up. |
| `--ion-eager`      | optimization | Compile with the IonMonkey optimizing JIT immediately.              |

## JavaScriptCore (`jsc`) — 1 flag

| Flag | Category | What it does                                                            |
| ---- | -------- | ----------------------------------------------------------------------- |
| `-d` | bytecode | Dump JSC bytecode for the compiled script. Already applied server-side. |

## Categories

`bytecode`, `codegen`, `optimization`, `inline-caches`, `object-shapes`, `parser`, `regexp`, `wasm`, `gc`, `diagnostics`, `runtime`. The frontend's flag picker groups by them; they carry no behaviour.

## Adding a flag

Add a `FlagSpec` to the engine's array in `flags.ts`; both the gateway and every engine pick it up on their next build, and so do `/api/flags`, the OpenAPI document and the frontend pickers. See [[Engines]] for the value-bearing form and for adding a whole engine.
