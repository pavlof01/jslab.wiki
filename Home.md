# JSLab

[JSLab](https://jslab.su) is a compiler explorer for JavaScript engines. Paste a snippet, run it on **V8**, **SpiderMonkey**, **JavaScriptCore** and **Hermes**, and read the bytecode each engine emits. It also walks V8's compilation pipeline stage by stage and steps through ECMAScript abstract operations — `ToNumber`, `ToPrimitive`, `==`, `+` and friends — against the spec text.

This wiki is the reader-facing documentation for the repository. The README covers the quick start; the pages here explain how the pieces fit together and how to work on them.

## Start here

- [[Getting Started]] — clone with submodules, `docker compose up`, a first request
- [[Architecture]] — the services, how a run flows through them, the design decisions
- [[API Reference]] — `POST /api/run`, limits, rate limits, API keys, trace endpoints
- [[Engine Flags]] — the full per-engine flag catalog

## Under the hood

- [[Engines]] — how each engine service wraps its binary; sandboxing; base images
- [[Trace Service]] — the engine262-based spec tracer
- [[Frontend]] — routes, state, design system, component conventions
- [[Sharing and Embedding]] — share links, iframe embeds, oEmbed
- [[Configuration]] — every environment variable, per service

## Working on JSLab

- [[Development]] — per-service dev loops, formatting, git hooks, commit conventions
- [[Testing]] — unit suites, coverage, Playwright e2e, nightly engine checks
- [[CI Workflows]] — what each GitHub Actions workflow does and when it runs
- [[Deployment]] — k3s + Traefik, overlays, NetworkPolicy, secrets, monitoring
- [[Releasing]] — release-please, the changelog, rolling back
- [[Security]] — threat model, what is in scope, how to report
- [[Troubleshooting]] — the errors people actually hit
- [[Roadmap]]

## Links

- Repository: https://github.com/pavlof01/jslab
- Live site: https://jslab.su — public API reference: https://jslab.su/api/docs
- engine262 fork with trace instrumentation: https://github.com/pavlof01/engine262
- Prebuilt engine images: https://hub.docker.com/u/pavlof01
