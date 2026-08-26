# Security

JSLab runs untrusted JavaScript **on purpose**: the engine services exist to execute whatever a visitor types. The design question is therefore not "how do we stop code from running" but "how do we make sure it cannot reach anything". The policy text is [`SECURITY.md`](https://github.com/pavlof01/jslab/blob/main/SECURITY.md).

## Reporting a vulnerability

Please use GitHub's [private vulnerability reporting](https://github.com/pavlof01/jslab/security/advisories/new) rather than a public issue. Expect an acknowledgement within a few days — this is a side project maintained by one person.

## Scope

**Not** vulnerabilities on their own:

- Running arbitrary JavaScript inside an engine shell, crashing it, or exhausting its own process memory or CPU budget.
- Output from an engine binary, including whatever it prints about its internals.
- Denial of service achieved purely by staying inside the published rate limits.

**In scope:**

- Escaping an engine process — reading files outside its sandbox, reaching the network, executing anything on the host, or affecting another request's run.
- Reaching a service that should be unreachable; engines are only meant to be callable from the gateway.
- Bypassing the flag allowlist, the source-size limit, the execution timeout, or the per-IP and per-key rate limits.
- Anything that lets one caller read another caller's snippets, results or API key.

## How the layers hold

| Layer             | Mechanism                                                                                                                                                                                                                                                                                                                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Process           | Every engine runs as a non-root user with a read-only root filesystem, no capabilities, `seccompProfile: RuntimeDefault`, and `/tmp` on an `emptyDir`.                                                                                                                                                                                                                                                        |
| Flags             | Client flags are filtered against a per-engine allowlist in **both** the gateway and the engine service, from the same catalog in `packages/engine-runtime`, so the two cannot drift. Anything else is dropped and reported in `meta.droppedFlags`. Value-bearing flags accept only values matching a pattern. See [[Engine Flags]].                                                                          |
| In-realm lockdown | `d8` and `jsc` expose filesystem primitives as ordinary globals (`read`/`readbuffer`/`readline`; `readFile`/`writeFile`/`load`/`run`/…), none gated behind a droppable flag. Both services load a shim before the snippet that replaces them with throwing stubs. The nightly workflow verifies this inside the real binaries. SpiderMonkey and Hermes only compile and disassemble — the snippet never runs. |
| Budget            | A wall-clock timeout (`SIGKILL`), a 2 MB output cap, and a per-pod concurrency gate on every engine; V8 additionally caps its heap under the pod limit. Spec traces run in a worker thread that is killed outright when it exceeds its budget.                                                                                                                                                                |
| Network           | A NetworkPolicy denies all ingress and egress by default. Only the gateway may reach the engines and the trace service; engines and the trace service get no egress beyond DNS; engines cannot talk to each other. See [[Deployment]].                                                                                                                                                                        |
| Input size        | 512 KB request bodies, 20 000-character snippets and trace inputs, at most 256 flag strings on the wire before the sanitizer even runs — bounding the allocation a request can force.                                                                                                                                                                                                                         |
| Rate limits       | Layered general / heavy / trace buckets per IP or per key; invalid keys are charged to the anonymous budget before the `401`, so guessing costs the same as any other traffic. Fails open on a Redis outage rather than locking everyone out. See [[API Reference]].                                                                                                                                          |
| Identity          | The client IP is taken from `CF-Connecting-IP`, which Cloudflare overwrites and a client cannot forge; `X-Forwarded-For` is read under a fixed hop count. IPs and API keys are **hashed** before they become Redis key names, so a Redis dump yields no usable credential and a caller cannot flood Redis with distinct keys.                                                                                 |
| Static analysis   | CodeQL runs on every push and PR and weekly.                                                                                                                                                                                                                                                                                                                                                                  |

## Known trade-offs

- API keys share the Redis instance with the cache under `allkeys-lru`. Records are hashed and TTL'd, but under memory pressure a key can be evicted before its TTL — a revoked-feeling `401` with no audit trail. Avoiding that needs a non-evicting policy or a separate store; an infra decision, not something the key module can fix alone.
- The frontend still has a direct network path to the trace service for two catalog endpoints. It is limited to those and will close once the gateway proxies them.
- `/embed/*` is served with `Content-Security-Policy: frame-ancestors *` so embeds work on arbitrary third-party pages. That is only acceptable because nothing under `/embed` is authenticated or state-changing — keep it that way.
