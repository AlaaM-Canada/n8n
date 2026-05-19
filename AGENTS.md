# n8n Development Guide

## Cursor Cloud specific instructions

### Overview

n8n is a workflow automation platform (monorepo). The backend (Express/TypeScript) and frontend (Vue 3/Vite) are in `packages/`. It uses SQLite by default — no external database needed for development.

### Quick Reference

| Action | Command |
|--------|---------|
| Install deps | `pnpm install` |
| Build all | `pnpm build` |
| Run (production mode) | `pnpm start` |
| Run (dev mode, all) | `pnpm dev` |
| Run (backend only) | `pnpm dev:be` |
| Run (frontend only) | `pnpm dev:fe` |
| Lint | `pnpm lint` |
| Tests (all) | `pnpm test` |
| Tests (specific pkg) | `pnpm test --filter=<package-name>` |
| Typecheck | `pnpm typecheck` |

### Running the application

- **After a fresh build** (`pnpm build`), use `pnpm start` to run in production mode on port 5678. This is the most resource-efficient way to verify the application works.
- **For development** with hot reload, use `pnpm dev`. Note: this starts many parallel watchers (TypeScript, Vite, nodemon) and is very memory/CPU intensive. On resource-constrained VMs, prefer `pnpm dev:be` (backend only) or `pnpm start` + manual rebuild.
- The editor UI is served at `http://localhost:5678`.

### Important caveats

- `pnpm build` must be run at least once before `pnpm start` or `pnpm dev` will work. The CLI depends on compiled output from other packages.
- The `pnpm dev` command uses turborepo with `--parallel` which starts all watchers simultaneously. If the VM is under heavy memory pressure, some watchers may fail silently.
- SQLite database is stored in `~/.n8n/` by default. Delete this directory to reset state between test runs.
- The 2 test failures in `n8n-core` (`request-helper-functions.test.ts`) related to HTTP agent options are pre-existing in the repository and not caused by environment issues.
- When running tests for packages that depend on the database (`@n8n/db`, `n8n`), SQLite is used automatically. No PostgreSQL setup needed for unit/integration tests.

### Package manager

This project uses pnpm 10.12.1 (enforced via `packageManager` field in `package.json`). The `preinstall` script blocks `npm install`. Always use `pnpm`.
