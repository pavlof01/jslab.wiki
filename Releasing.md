# Releasing

A release is a **name for a point of `main`**, nothing more. The deployable artifacts are Docker images tagged with the commit SHA, and they are deployed on every push to `main` — by the time a release PR exists, everything in it is already running in production. The release machinery only records which SHA a version refers to and writes the changelog. The current version is in `.release-please-manifest.json` (`0.2.0`, released 2026-08-26). The full text is [`docs/releasing.md`](https://github.com/pavlof01/jslab/blob/main/docs/releasing.md).

## The pipeline

### 1. Day to day — the only input

Branch → PR → conventional title → **squash-merge**. The PR title becomes the commit subject on `main` (`pr-title.yml` lints it), and that subject is the only thing release-please reads.

| Subject                                                | Version bump              | `CHANGELOG.md` section |
| ------------------------------------------------------ | ------------------------- | ---------------------- |
| `feat:`                                                | minor (`0.2.0` → `0.3.0`) | Features               |
| `fix:`                                                 | patch                     | Bug Fixes              |
| `perf:` · `refactor:` · `infra:` · `docs:` · `revert:` | patch                     | their own sections     |
| `chore:` · `ci:` · `test:` · `style:`                  | nothing                   | not listed             |
| `feat!:` or a `BREAKING CHANGE:` footer                | **major**                 | Features               |
| any subject with a `Release-As: X.Y.Z` footer          | exactly `X.Y.Z`           | —                      |

Two consequences of `release-please-config.json` worth knowing: a lone `docs:` (or `refactor:`, `infra:`, `perf:`) opens a release PR with a patch bump, because those types are visible changelog sections; and the first `feat!:` bumps straight to `1.0.0`, because `bump-minor-pre-major` is unset.

### 2. On every push to `main` — automatic

- `ci.yml` runs the quality gate.
- `deploy-*.yml` deploy the services whose paths changed. **Production is updated here, before any release.**
- `release.yml` mints a one-hour token for the `jslab-release-bot` GitHub App and runs [release-please](https://github.com/googleapis/release-please): it collects the commits since the last tag, computes the version, regenerates `CHANGELOG.md`, and opens or updates the rolling PR `chore(main): release X.Y.Z` (branch `release-please--branches--main--components--jslab`, label `autorelease: pending`). A `chore:`/`ci:` push leaves that PR untouched.

Because the PR is opened by the App rather than `GITHUB_TOKEN`, workflows run on it like on any other PR: `ci.yml` and `e2e.yml`, which builds the whole Compose stack to production targets and runs the browser suite. The release PR is the one place the full stack is exercised before a version name is attached. One catch: a `pull_request` run reads workflow files from the PR's **head**, and release-please only rebuilds its branch when a releasable commit lands — a change to a workflow's triggers reaches an open release PR only after "Update branch" or the next `feat`/`fix`.

### 3. Cutting the release — you

1. Open the release PR and read the `CHANGELOG.md` diff; that is the release notes.
2. Fix what needs fixing:
   - **A misleading entry** — edit the body of the _source_ PR and add a `BEGIN_COMMIT_OVERRIDE … END_COMMIT_OVERRIDE` block with the subject(s) you want; the next run regenerates the changelog from it.
   - **The GitHub Release text only** — edit the release PR's body; the Release is created from it, not from `CHANGELOG.md`.
   - **The version** — land an empty commit: `git commit --allow-empty -m "chore: release 1.0.0" -m "Release-As: 1.0.0"`.
3. Wait for the checks. The `main` ruleset requires none of them, so a red check does not block the merge — reading it is on you.
4. **Squash-merge.** The commit on `main` is `chore(main): release X.Y.Z (#NN)`. It touches only `package.json`, `package-lock.json`, `.release-please-manifest.json` and `CHANGELOG.md`, so no deploy path filter matches and nothing deploys.

### 4. After the merge — automatic

`release.yml` runs on the merge commit, finds the merged PR by its label, creates the GitHub Release `vX.Y.Z` (a lightweight tag on the merge commit; notes from the PR body), flips the label to `autorelease: tagged`, and counts the next release from this tag. The tag triggers nothing.

## Where a version lives

| Thing                        | Where                                                                                                                               |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| The repo / a release         | `.release-please-manifest.json` — the number release-please reads and bumps; the `vX.Y.Z` tag and the root `package.json` follow it |
| A running service            | its image tag = commit SHA (`kubectl -n jslab get deploy -o wide`)                                                                  |
| Service `package.json` files | frozen at `0.1.0` — inert; nothing resolves by them                                                                                 |
| Engine binaries              | reported live by `GET /api/engines`; pinned by image digests via Renovate                                                           |
| The engine262 fork           | the submodule gitlink                                                                                                               |

## Rolling back

Roll back a **service**, not a release: re-run its `deploy-*` workflow with `image_tag` set to a previous 40-character commit SHA; the workflow renders that commit's manifests automatically. The `vX.Y.Z` tag is how you find which SHA a version refers to. Only SHAs still reachable from `origin/main` can be redeployed — the 2026-08 history rewrite orphaned older images, so the window starts at `254dc60` (which is also `bootstrap-sha` in the release-please config).

## One-time setup (maintainer)

- The **`jslab-release-bot` GitHub App**, installed on this repository only, with `contents: write` and `pull requests: write`; its App ID and private key are the `RELEASE_BOT_APP_ID` / `RELEASE_BOT_PRIVATE_KEY` secrets. `GITHUB_TOKEN` cannot be used — a PR it opens triggers no workflows — and a personal token is tied to a person.
- **`CHANGELOG.md` is in `.prettierignore`**: release-please writes it with `*` bullets and its own spacing, and Prettier would fail the quality gate on every release PR.
