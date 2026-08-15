# CLAUDE.md

Guidance for Claude Code when working in this repository.

> **Status: dormant since 2026-05-10** (last commit on `main`). Expect stale
> dependencies and CI config; verify before assuming anything still works.

## What this is

`www-joymify` (package name `joymify-portal`) is the Joymify portal website:
**SvelteKit 2 + Svelte 5 (runes) + TypeScript + Tailwind CSS 4**, with
shadcn-svelte / bits-ui components and `@sveltejs/adapter-node` for a Node
server build.

⚠️ **`README.md` is stale `create-next-app` boilerplate — this is NOT a
Next.js project.** Trust `package.json` and `svelte.config.js`.

## Layout

- `src/routes/` — SvelteKit routes (includes `api/` server routes).
- `src/lib/` — components, stores, data, styles, types.
- `Dockerfile`, `kube/`, `.circleci/`, `.github/` — container + deploy plumbing.

## Commands (pnpm)

```bash
pnpm install
pnpm dev            # vite dev server
pnpm build          # vite build (adapter-node)
node build          # serve the production build
pnpm test           # vitest run
pnpm check          # svelte-kit sync + svelte-check
pnpm lint           # prettier --check + eslint
pnpm format         # prettier --write
```

## Conventions

- No `.release.json` → ps-release-workflow does **not** apply here; normal
  workspace rules do: trunk-based, short-lived `feature/` / `fix/` / `docs/`
  branches, squash-merge PRs, no direct commits to `main`.
- Svelte 5 runes syntax only (`$state`, `$derived`, `$props`) — no Svelte 4
  patterns (`export let`, `$:` reactivity, `on:click`).
