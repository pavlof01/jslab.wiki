# Frontend

`apps/frontend/src/` is a Next.js 16 (App Router, Turbopack) application in React 19, styled with Chakra UI v3 and driven by Zustand stores. Mind the directory: the frontend's `package.json`, `next.config.ts` and `node_modules` live in `apps/frontend/src/`, not `apps/frontend/`; only the Dockerfile sits one level up.

## Pages

| Route                         | Component                                                      | What it is                                                                                                                                                            |
| ----------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/`                           | `app/(landing)/page.tsx`                                       | Landing page, with a live abstract-functions demo                                                                                                                     |
| `/playground`                 | `app/_components/PlaygroundClient.tsx`                         | Multi-engine runner: Monaco editor, one output tab per enabled engine, a flag picker per engine, samples, run history, diff against the previous run, share and embed |
| `/v8-pipeline`                | `app/v8-pipeline/components/PipelineClient.tsx`                | One function through Tokens → AST → Ignition → Sparkplug → Maglev → TurboFan → Deopt, with real `d8` runs filling the stages                                          |
| `/type-conversion`            | `app/type-conversion/page.tsx` → `AbstractFunctionsVisualizer` | Step through `ToNumber`, `ToPrimitive`, … with the spec text beside it (`initialCategory="typeConversion"`)                                                           |
| `/equality`                   | `app/equality/page.tsx` → the same visualizer                  | `==`, `===`, relational comparison and `+` (`initialCategory="equality"`)                                                                                             |
| `/embed/playground`           | `app/embed/playground/EmbedPlaygroundClient.tsx`               | The playground without site chrome, for iframes; `noindex`                                                                                                            |
| `/embed/bytecode`             | `app/embed/bytecode/EmbedBytecodeClient.tsx`                   | A static snapshot of one run, for articles; `noindex`                                                                                                                 |
| `/robots.txt`, `/sitemap.xml` | `app/robots.ts`, `app/sitemap.ts`                              | Generated from `lib/tools.ts`, the same list the header navigation uses                                                                                               |

`app/abstract-functions-visualizer/` is a shared implementation directory, **not** a route — only `/type-conversion` and `/equality` mount it.

## Route handlers (`app/api/*`)

The browser never talks to the gateway directly; these Next.js route handlers do, so the gateway can stay inside the cluster network.

| Handler                                     | Talks to                                    | Notes                                                                                                                                                |
| ------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app/api/run/route.ts`                      | gateway `POST /api/run`                     | Forwards `x-forwarded-for`, `cf-connecting-ip` and `x-api-key`; 15 s proxy timeout; a gateway that is down becomes `503`, an unreadable answer `502` |
| `app/api/trace/execute/[category]/route.ts` | gateway `POST /api/trace/execute/:category` | Same forwarding; `JSLAB_TRACE_BACKEND_URL` can point traces at a different gateway                                                                   |
| `app/api/trace/functions/route.ts`          | trace-service `GET /functions`, directly    | Legacy direct path                                                                                                                                   |
| `app/api/spec/[functionName]/route.ts`      | trace-service `GET /spec/:name`, directly   | Legacy direct path; the name is allowlisted                                                                                                          |
| `app/embed/oembed/route.ts`                 | —                                           | The oEmbed provider — see [[Sharing and Embedding]]                                                                                                  |

The SSR fetch in `app/abstract-functions-visualizer/server-data.ts` also calls the trace service directly. Those direct paths are why the Kubernetes NetworkPolicy still allows frontend → trace-service; once the gateway proxies them, that hole closes.

Server-side helpers live in `lib/server/`: `gateway.ts` (URL resolution, header forwarding, `proxyToGateway`), `flags.ts` (fetches the whole `/api/flags` catalog server-side), `engineVersions.ts` (`/api/engines`), `traceService.ts`.

## State

- **`store/useEngineOutputs.ts`** is the playground store: the code, which engines are enabled (V8 is always on), the per-engine `flags` map, outputs, status and the diff toggle. Every engine accepts flags, so the toolbar renders one `FlagSelector` per enabled engine that has catalog entries.
- **`app/abstract-functions-visualizer/store.ts`** is the visualizer's store; its background work (spec HTML, debounced tracing, playback, catalog) is in `effects.ts` next to it.
- Run history and custom snippets persist in `localStorage` (`lib/runHistory.ts`, `lib/customSamples.ts`, `lib/storage.ts`).

`lib/api.ts` is the client for `POST /api/run`; it normalizes failures into `{ status, message, retryAfterSeconds }` so the UI can say "wait 12 s" on a `429` rather than "HTTP 429".

## Samples

`lib/samples.ts` exports two catalogs: `samples` — short snippets (closures, try/catch, typed arrays, async flow, generators, a `d8` native call) — and `v8Samples`, twelve annotated V8-internals examples (Smi vs HeapNumber, holey arrays, the element-kind cascade, `delete` vs `undefined`, dictionary mode, hidden-class order, ConsString, deoptimization, inline caches, `arguments` vs rest, destructuring bytecode). Each catalog entry carries the V8 flags its sample needs, and loading a sample switches them on; a default sample restores `--print-bytecode` and `--allow-natives-syntax`. A nightly job runs every sample on a real d8 and fails when one of its annotations stops matching. `lib/v8Intrinsics.ts` documents the `%`-intrinsics the playground's reference panel lists.

## Design system

Chakra UI v3, and the design system _is_ the theme in `style/`:

- `theme.ts` — the tokens; registers everything below. Colour comes from one vocabulary: `surface.*`, `rule.*`, `ink.*`, `accent`, `status.*`. The header's height is the `sizes.header` token (`h="header"`, `top="header"`), not a CSS variable.
- `textStyles.ts` — kinds of text (`label`, `code`, `body`, …); `layerStyles.ts` — kinds of surface (`panel`, `section`, `overlay`).
- `recipes.ts` — controls (`button` with variant × typeface × size, `band`, `chip`, `link`, `input`); `slotRecipes.ts` — the components that portal (menu, select, dialog, drawer, popover), kept apart because their Ark anatomies cannot enter a server module.

Call sites wear it through props — `textStyle`, `layerStyle`, `variant` — with no second styling layer and no `chakra.*` factory. Portal components stay Chakra; presentational ones are compositions in `components/ui/`. `npm run typegen` (`chakra typegen style/theme.ts`) regenerates the recipe types, and `postinstall`, `prelint` and `prebuild` run it for you; run it by hand after changing a recipe if your editor disagrees about a variant prop.

Syntax highlighting is Shiki (`lib/shiki.ts`) with TextMate grammars for each engine's bytecode dialect; the diff view uses the `diff` package (Myers) over the previous run of the **same** engine — two engines' outputs are never diffed against each other.

## Conventions (enforced by ESLint)

- A component is `const Name: React.FC<Props> = () => { … }` with `export default Name;` at the end of the file — never a function declaration (`react/function-component-definition`). A second component in the same file keeps a named `export const`. An async server component (`app/**/page.tsx`) cannot be typed `React.FC`, so it stays `const Page = async ({ … }: Props) => { … }`; a `memo(...)` component keeps its named function inside the wrapper.
- Props are a `type`, not an `interface` (`@typescript-eslint/consistent-type-definitions`, `.tsx` only): `type Props` for a file's single component, `<Name>Props` when exported or when the file holds several. An inline props literal is fine only while the signature fits on one line.
- `apps/frontend/src` has its **own** ESLint install and config (it needs `eslint-config-next`); the root config ignores `apps/frontend/**`.

## Commands

```bash
cd apps/frontend/src
npm ci
npm run dev          # Next.js dev server with Turbopack → localhost:3000
npm run build        # production build
npm run lint         # ESLint (runs typegen first)
npm run test         # Jest, jsdom
npm run test:watch
npm run typegen      # Chakra recipe/style types
node_modules/.bin/tsc --noEmit -p tsconfig.json   # typecheck (there is no tsc on PATH)
```

Outside Docker the route handlers fall back to `http://localhost:8080` for the gateway and `http://localhost:8085` for the trace service — the ports Compose and Skaffold publish. The variables are on [[Configuration]].
