# AGENTS.md

## Repo layout

Bun workspace. App code lives in the `pwa/` module (`@remindit/pwa`); shared brand constants and domain entities live in `common/` (`@remindit/common`). Root `package.json` scripts delegate into the modules (`bun run <script>` works from the repo root). Platform modules (phased rollout, one feature branch each — see
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the rollout history,
[TODO.md](TODO.md) for active work): `@remindit/bff`
(PocketBase + Hono), `@remindit/web` (Rsbuild + TanStack Start),
`@remindit/admin` (Rsbuild + TanStack Start + Mantine). Repo-level config:
`.opencode/`, `opencode.jsonc`, `skills-lock.json`, `.hive/`, `.zed/`,
`LICENSE.txt`.

## Module instructions

Module-specific rules live next to each module — read the one for the module you are working in before making changes:

- [pwa/AGENTS.md](pwa/AGENTS.md) — app module (commands, Shark UI, docs, testing, lint/typecheck)
- [common/AGENTS.md](common/AGENTS.md) — shared entities & constants (source-only, typecheck)

## Devdocs — locations & update rules

Docs are **claims against the code** — keep them in sync in the same change
that moves the code. Lost context is cheaper to avoid than to re-derive; the
2026-09-05 devdocs review found every drift class this section guards against.

**Locations — edit the doc that owns the concern:**

| Doc | Owns | Touch when |
| --- | --- | --- |
| `docs/ROADMAP.md` | product versions (V1–V6+, wishlist) + product status | a product version ships or its scope changes |
| `docs/DECISIONS.md` | decision log (dated `D#` rows) | a decision is made — land it here, not just in a commit message |
| `docs/ARCHITECTURE.md` | platform architecture — topology, domain→collections, env convention (D9), rollout history, gates, open risks, gotchas | the platform's architecture or a convention changes |
| `TODO.md` | active / in-flight work (not a log of done things) | starting, blocking, or shipping work — **trim shipped sections to a one-line record** |
| `docs/DEPLOY-VPS.md` | VPS runbook (bm2, Caddy, backups, feedback teardown) | deploy topology / ops commands change |
| `docs/CADDY-LOCAL.md` | local HTTPS dev topology | local-proxy workflow changes |
| `pwa/DESIGN.md` | design system **as shipped** | visual tokens / component design change |
| `pwa/docs/DEV.md` | pwa architecture & state (stores, routes, i18n, testing) | pwa code contracts change |
| `pwa/docs/SYNC.md` | sync engine design (reconcile, realtime, groups) | sync semantics change |
| `pwa/docs/DEV-COMPONENTS.md` | Shark UI registry-vs-custom split + upstream update check | custom components / registry findings change |
| `pwa/docs/DEMOS.md` / `DEPLOY.md` / `LINKS.md` | demo generator gotchas / pwa deploy semantics / bookmarks | scenarios or deploy flow change; prune freely |
| `<module>/README.md` + `<module>/AGENTS.md` | the module's devdoc + agent rules | any material module change (bff, web, admin, common) |

**Rules for updates & additions:**

1. **Verify before writing.** Check the actual file/export/route/schema before
   documenting it — never guess, never document aspirational state. If a change
   is planned but not landed, say so explicitly ("deferred", "TODO") rather than
   describing it as reality.
2. **Same commit as the code.** Change docs when the code changes — a contract
   shape, store export, route, endpoint, component list, or env var. On renames,
   grep the docs for the old name.
3. **Enumerated surfaces drift fastest** (route tables, store-module tables,
   endpoint tables, custom-component sets, env tables) — re-verify these
   against source when the module changes.
4. **Decisions land in `docs/DECISIONS.md` as a dated `D#` row** + a note on
   the phase that shipped them. Don't leave the rationale only in a commit
   message.
5. **Prune, don't pile on.** Trim shipped plans from `TODO.md` to a one-line
   record (detail lives in git history); fold superseded runbooks into a
   pointer. Concise beats exhaustive — implementation detail belongs in code
   comments.
6. **Env vars:** adding/renaming one updates the root `.env.example` in the
   same commit (agreed gate in `docs/ARCHITECTURE.md` §Verification gates).
7. **i18n:** edit `common/messages/{en,ro}.json` (the source of truth) — never
   generated `src/paraglide` output.
8. **Gate:** docs-only changes skip typecheck/tests but still run `bun run lint`
   (Biome ignores markdown, so docs edits are lint-neutral by default).

## MCP servers (opencode.jsonc)

| Server | Purpose | When to use |
| --- | --- | --- |
| `ark-ui` | Ark UI docs search, props, examples, styling data-attributes | Shark UI work — Shark wraps Ark UI, so Ark's prop/styling data is authoritative. Feature code still imports Shark wrappers only. |
| `chrome-devtools` | Chromium control + performance traces, Lighthouse audits, CPU/network throttling, heap snapshots | PWA performance/accessibility audits and runtime debugging. |
| `playwright` | Headless chromium DOM automation via a11y snapshots | Manual browser flows that complement the Playwright suites (`bun run test:e2e`). |
| `pocketbase` | PocketBase schema/collection/record ops, API-rule testing, logs, backups | bff/ work only (schema reconcile, rule testing — never hand-edit collections in the PB Admin UI). Kept enabled via the root `.env` wrapper; see comment in opencode.jsonc. |
| `crawlberg` | Web scrape/crawl/map/batch | Mostly covered by the built-in webfetch/websearch tools; use for multi-page crawls. |

Both browser MCPs are kept deliberately: chrome-devtools owns performance tooling, playwright owns snapshot-driven automation. Together they are the largest context cost (~55 tool schemas) — drop one first if context pressure matters.

## Skills (.opencode/skills)

Project skills live in `.opencode/skills/` (the only path opencode.jsonc reads), tracked in `skills-lock.json`. Load on demand:

| Skill | When to load |
| --- | --- |
| `shark-ui` | Shark/Ark UI components — overlays, menus, collection controls, Field/forms, Tailwind v4 tokens |
| `nanostores` | PWA state architecture — atoms, maps, computed stores |
| `rsbuild-best-practices` | rsbuild.config.ts, bundling, assets, build debugging |
| `rstest-best-practices` / `rstest-debugging` | Writing Rstest tests / diagnosing runner, build, or performance issues |
| `vercel-react-best-practices` | React performance patterns (data fetching, bundle size) |
| `hono` | bff/ — Hono routes, RPC typing, middleware, Zod validation (official `honojs/skills`) |
| `tanstack-start` | web/ + admin/ — TanStack Start/Router patterns (official TanStack org) |
| `mantine-form` / `mantine-combobox` | admin/ — Mantine form & combobox components (official Mantine org) |
| `tailwind-4-docs` | Tailwind v4 specifics beyond shark-ui's token coverage |

Useful globals (`~/.agents/skills`): `bun` (repo default runtime), `pocketbase-best-practices` (bff/), `frontend-design` (DESIGN.md work), `customize-opencode` (only when editing `.opencode/` / opencode.jsonc).

Gotcha: `npx skills add <pkg>@<skill> -y` installs into `.agents/skills/` (the CLI's canonical dir, not read by this repo's opencode config) — move the skill folder into `.opencode/skills/` afterwards and keep the lock entry.

## Default to using Bun instead of Node.js.

- Use `bun <file>` instead of `node <file>` or `ts-node <file>`
- Use `bun install` instead of `npm install` or `yarn install` or `pnpm install`
- Use `bun run <script>` instead of `npm run <script>` or `yarn run <script>` or `pnpm run <script>`
- Use `bunx <package> <command>` instead of `npx <package> <command>`
- Bun automatically loads .env, so don't use dotenv.

## Cross-cutting

- `bun run typecheck` (repo root) covers both modules: `pwa/` then `common/`.
- Root scripts are pass-throughs to `pwa/`; module-owned tooling is documented in the module AGENTS.md files.

## Platform conventions (adding modules)

New modules (`bff`, `web`, `admin` — phased rollout in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)):

- Bun workspace package named `@remindit/<module>`, `"type": "module"`, own
  `dev/build/test/typecheck/lint` scripts, plus module `AGENTS.md` +
  `README.md` (devdoc). Biome covers the whole repo automatically
  (`biome.json` `files.includes: **`); root `bun run typecheck` gains the
  module when it lands.
- **Env (D9):** one root `.env` (gitignored) + committed root `.env.example`
  — no per-module env files. Root delegation scripts launch env-dependent
  processes with `cd <module> && bun --env-file=../.env run <script>` (verified:
  vars propagate into children; Rsbuild inlines `PUBLIC_*` from process.env).

## Vocabulary

The docs terminology standard is `vocabulary.json`: the user action is **sign in** / **sign out**
(noun **sign-in**), matching the app's buttons; *login* and *logout* are retired in prose and stay
only in API and route paths and the OS login session. The table below is generated from the config
by `vocab table --write AGENTS.md` and checked by `vocab table --check AGENTS.md`.

| canonical | means | retires | notes |
| --- | --- | --- | --- |
| **sign in** | authenticate into the app (noun: sign-in); the UI button says Sign in | *login* | login stays for API and route paths (/api/auth/login, /login), the OS login session, and the historical login-link flow |
| **sign out** | end the signed-in session; the UI button says Sign out | *logout* | logout stays for the /api/auth/logout path and endpoint shorthand |
