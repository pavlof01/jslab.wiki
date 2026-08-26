# Development

How to work on one service at a time, keep the tree formatted, and land a change. The canonical version of this page is [`CONTRIBUTING.md`](https://github.com/pavlof01/jslab/blob/main/CONTRIBUTING.md); `CLAUDE.md` at the repo root carries the same conventions for AI assistants.

## Prerequisites

- **Node.js 22** — every Dockerfile and CI job uses `node:22`; `.nvmrc` says `22`.
- **Docker** with Compose for the full stack (the engine services need real `d8`, `hermes`, `jsc` and `js` binaries, which the images provide).
- Optional: a k3s cluster and [Skaffold](https://skaffold.dev/) for full-stack Kubernetes work — see [[Deployment]].

## One-time setup

```bash
git clone --recurse-submodules https://github.com/pavlof01/jslab.git
cd jslab
npm install                                   # repo-root tooling only: Prettier, ESLint, commitlint, git hooks
git config push.recurseSubmodules on-demand   # push engine262 before the superproject
git config blame.ignoreRevsFile .git-blame-ignore-revs   # optional
```

The root `package.json` is **not** a workspace root. It installs nothing but the shared tooling, and its `prepare` script points `core.hooksPath` at the tracked `.githooks/` directory — that is all it does. Each service under `apps/` and `packages/` has its own `package.json` and lockfile.

### The submodule

The trace service imports engine262 from `apps/trace-service/engine262` directly. A commit here can point at an engine262 commit that only exists on your machine; push that and every workflow dies in `actions/checkout` with `upload-pack: not our ref <sha>`. `push.recurseSubmodules on-demand` makes `git push` push the submodule first; `.githooks/pre-push` refuses a push outright when a gitlink is missing from the submodule's remote and prints the command to fix it; CI's `submodule-gitlinks` job checks again.

## Working on a single service

Install dependencies inside the service directory (`npm ci`), then `npm run dev`.

| Service            | Directory                                                                                 | Dev command     | Port                                |
| ------------------ | ----------------------------------------------------------------------------------------- | --------------- | ----------------------------------- |
| API gateway        | `apps/api/`                                                                               | `npm run dev`   | 8080                                |
| Frontend (Next.js) | `apps/frontend/src/`                                                                      | `npm run dev`   | 3000                                |
| Trace service      | `apps/trace-service/`                                                                     | `npm run dev`   | 8080 (Compose publishes it on 8085) |
| Engines            | `apps/engine-v8/`, `apps/engine-hermes/`, `apps/engine-jsc/`, `apps/engine-spidermonkey/` | `npm run dev`   | 8080                                |
| Shared runtime     | `packages/engine-runtime/`                                                                | `npm run build` | —                                   |

The API, trace service and engines all default to port 8080 — set `PORT` when running more than one outside Docker. Three gotchas:

- **The gateway and the engines** consume `@jslab/engine-runtime` as a `file:` dependency (`install-links=true` in `.npmrc`), and npm copies it into `node_modules` as-is — so build it first: `cd packages/engine-runtime && npm ci && npm run build`. After changing engine-runtime's **own dependencies**, a consumer's lockfile keeps the old ranges even after `rm -rf node_modules && npm ci`; reinstall it by specifier in each consumer (`npm install @jslab/engine-runtime@file:../../packages/engine-runtime`) and confirm with `npm ls <dep>` that there is one deduped copy.
- **Engine services** expect the binary on disk (`D8_PATH`, default `/opt/v8/d8`, …). Without it, prefer `docker compose up` — the wrapper starts, but every run fails.
- **The frontend** generates its Chakra recipe types from `style/theme.ts`; `postinstall`, `prelint` and `prebuild` run `npm run typegen` for you. Run it by hand after changing a recipe or a style if your editor disagrees.

Docker images for the api and the engines bake in `packages/engine-runtime`, so they build from the repo root (`docker build -f apps/api/Dockerfile -t jslab-api .`); the frontend and trace service build from their own directory. Every Dockerfile has a `dev` and a production target; Compose and Skaffold build `dev`, CI the default.

## Per-service commands

| Workspace                 | Typecheck / lint                                                      | Tests                                          |
| ------------------------- | --------------------------------------------------------------------- | ---------------------------------------------- |
| _(repo root)_             | `npm run ci` — Prettier + ESLint over the whole tree bar the frontend | —                                              |
| `apps/frontend/src`       | `node_modules/.bin/tsc --noEmit -p tsconfig.json`, `npm run lint`     | `npm test` (Jest, jsdom), `npm run test:watch` |
| `apps/api`                | `npm run lint` (`tsc --noEmit`)                                       | `npm test` (Vitest)                            |
| `apps/trace-service`      | `npm run typecheck`                                                   | `npm test` (Vitest; needs the submodule)       |
| `apps/engine-*`           | `npm run lint` (`tsc --noEmit`)                                       | `npm test`                                     |
| `packages/engine-runtime` | `npm run lint`                                                        | `npm test` (Vitest)                            |

## Formatting and linting

[Prettier](https://prettier.io) formats the whole tree and [ESLint](https://eslint.org) lints it; `.prettierrc` and `eslint.config.mjs` at the root are the configs.

```bash
npm run check      # formatting + lint, read-only
npm run ci         # what CI runs: the same two checks
npm run check:fix  # apply the safe fixes from both
npm run format     # prettier --write .
npm run lint       # eslint .
```

- **Suppress at the site, with a reason:** `// eslint-disable-next-line <rule> -- why` on the line directly above the code (between JSX children: `{/* eslint-disable-next-line <rule> -- why */}`). A second comment line in between makes the directive target that comment instead. `reportUnusedDisableDirectives` is `error` in both configs, so a stale suppression fails CI rather than lingering. Turn a rule off in a config only when it is wrong for the whole repo, and say why next to it.
- **Two ESLint installs, no overlap.** `apps/frontend/src` has its own (it needs `eslint-config-next`); the root one ignores `apps/frontend/**` and covers everything else. `eslint-config-prettier` is last in both, so no lint rule fights the formatter.
- **Warnings do not fail CI**; errors do. `@typescript-eslint/no-explicit-any` is a warning because `any` at a framework boundary is sometimes the honest type — don't add new ones without cause.
- `.git-blame-ignore-revs` exists for whole-tree reformats, but is currently empty: the Prettier adoption was squash-merged together with behavioural changes, so ignoring it would misattribute real edits. CI's `history` job fails when a listed SHA is not an ancestor of the branch, because git and GitHub both skip an unknown SHA silently.

## Git hooks (`.githooks/`)

| Hook         | What it does                                                                                                                                                                                                            |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pre-commit` | Runs Prettier and `eslint --fix` over the **staged** files and re-stages them. A file staged only in part (`git add -p`) is checked but never rewritten. `git commit --no-verify` skips it; CI still checks everything. |
| `commit-msg` | Validates the subject against `commitlint.config.mjs`.                                                                                                                                                                  |
| `pre-push`   | Blocks the push when a submodule gitlink is not on the submodule's remote.                                                                                                                                              |

The directory is tracked on purpose — hooks kept in an install-generated directory silently do nothing in a `git worktree` checkout that was never installed.

## Commit subjects

Conventional commits, enforced locally by `commit-msg` and again by CI's `history` job and the `pr-title` workflow. Since the repository squash-merges, the **PR title becomes the commit subject on `main`**, and that subject is what release-please turns into the changelog — write `feat`/`fix` subjects for a reader of the release notes.

- Types: `feat`, `fix`, `chore`, `docs`, `ci`, `test`, `refactor`, `perf`, `style`, `infra`, `revert`. Scopes are open; use the service: `feat(frontend): …`, `fix(api): …`, `chore(ci): …`.
- The header is capped at **100 characters including the ` (#123)`** GitHub appends when squashing.
- `feat!:` or a `BREAKING CHANGE:` footer is a **major** bump — see [[Releasing]] before using one.

## Frontend component conventions

Three rules hold across `apps/frontend/src`; the first two are lint rules, the third is checked in review. See [[Frontend]] for the full text: `const Name: React.FC<Props> = () => {}` with a default export; props are a `type`, not an `interface`; an inline props literal must fit on one line.

## Pull requests

- Keep PRs small and focused — one change per PR.
- Run `npm run check` at the root plus the typecheck and tests for the workspaces you touched; CI runs the same commands.
- Conventional-commit title with the service as scope.
- Update the docs when behaviour changes: README, `docs/infra.md`, `CLAUDE.md` — and these wiki pages.
- Security issues do **not** go in a public issue; see [[Security]].
- `CODE_OF_CONDUCT.md` applies.

## Full stack on Kubernetes

```bash
skaffold dev --port-forward -n jslab   # rebuild + redeploy on change; ports 3000 / 8080 / 8085
kubectl apply -k infra/k8s/base        # one-off deploy
```

See [[Deployment]] for the topology, overlays and the Apple Silicon note.
