# Roadmap

Where JSLab is and where it is going. The canonical list is the [Roadmap section of the README](https://github.com/pavlof01/jslab#-roadmap-overview); the changelog of what has shipped is [`CHANGELOG.md`](https://github.com/pavlof01/jslab/blob/main/CHANGELOG.md) and the [releases page](https://github.com/pavlof01/jslab/releases).

## Vision

A **compiler explorer for JavaScript engines** — a place to experiment, learn and visualize the internals of modern JIT compilers:

1. Provide a visual way to understand how JavaScript is executed.
2. Show the bytecode each engine emits, and V8's optimization stages.
3. Serve as an educational and research platform for JS internals.

## Phase 1 — Core MVP ✅

- Engine selector and preset flags
- Sandbox API `/api/run`
- Execution history and "Share session" links

## Phase 2 — Advanced analysis ✅

- AST tree visualization (`--print-ast`)
- Bytecode diff viewer (Myers diff + Shiki)
- V8 compilation pipeline diagram (Tokens → AST → Ignition → Sparkplug → Maglev → TurboFan → Deopt)
- ECMAScript abstract-operations step-through visualizer
- Hermes IR viewer

## Phase 3 — Community and docs

- Multi-engine playground ✅
- Embeddable playground and bytecode widgets (`/embed/*`, with oEmbed) ✅
- Inline opcode descriptions in the output panel ✅
- Standalone opcode documentation pages (`/docs/{engine}/{opcode}`)
- Snippet sharing and voting

## Phase 4 — Research lab

- V8 heap and log visualizer (`v8.log` upload)
- Flamegraph integration
- WebAssembly comparison layer
- AI "Explain" mode for bytecode and optimization traces

## Smaller items tracked in the code

- Proxy `GET /functions` and `GET /spec/:name` through the gateway, then close the frontend → trace-service NetworkPolicy hole ([[Deployment]]).
- Enable monitoring (`infra/k8s/monitoring`) once Grafana Cloud credentials exist, and the two alerts noted there ([[Deployment]]).
- `infra/k8s/hpa.todo.yaml` — a ready-to-enable HPA for the api.
- `artifacts` in the run response is part of the contract but always empty; binary artifacts (e.g. a bytecode blob) would go there ([[API Reference]]).

Ideas and requests are welcome as [issues](https://github.com/pavlof01/jslab/issues).
