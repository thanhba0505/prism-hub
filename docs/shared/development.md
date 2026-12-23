# Local Development & Makefile Cookbook

---

## 1. Prerequisites

| Tool                   | Required Version       | Notes                                                                                  |
| :--------------------- | :--------------------- | :------------------------------------------------------------------------------------- |
| **Node.js**            | `v24.x` (`.nvmrc`)     | Verified with `v24.19.0`                                                               |
| **pnpm**               | `12.11.2`              | Strictly forbid `npm` or `yarn`                                                        |
| **PostgreSQL 16+**     | Port `127.0.0.1:5432`  | Uses running local Postgres if active, otherwise Docker Compose (`prism-hub-postgres`) |
| **GNU Make** & **Git** | Standard macOS / Linux | Built-in `make` (`3.81+`) and Git submodules support                                   |

---

## 2. One-Command Bootstrap (`make init`)

From a fresh clone of `prism-hub`:

```bash
git clone https://github.com/thanhba0505/prism-hub.git
cd prism-hub
make init
```

`make init` automatically performs all setup stages:

1. Verifies Node.js, `pnpm`, and Git prerequisites.
2. Runs `git submodule update --init --recursive` and attaches both submodules (`central-gateway`, `firstlight`) to branch `develop`.
3. Copies missing `.env.local` templates from `.env.example` without overwriting existing env files.
4. Ensures PostgreSQL is listening on `127.0.0.1:5432` and creates both databases (`central_gateway`, `firstlight`).
5. Installs workspace dependencies (`pnpm install`) and runs initial local database sync across both services.

---

## 3. Makefile Command Reference

- **Unprefixed commands** (`make <cmd>`) manage shared infrastructure or execute across **both services**.
- **Prefixed commands** (`make <service>-<cmd>`) target only `<service>` (`central-gateway`, `firstlight`), with **`gateway-*`** available as a short alias for `central-gateway-*`.

### Global Commands

| Command                                                 | Action                                                                                         |
| :------------------------------------------------------ | :--------------------------------------------------------------------------------------------- |
| `make help`                                             | Show color-grouped CLI menu (`Central Gateway` Magenta, `Firstlight` Yellow)                   |
| `make init`                                             | Full first-time workspace initialization                                                       |
| `make status`                                           | Check PostgreSQL connectivity, submodule Git branches/dirtiness, and live ports (`5100..7101`) |
| `make git-sync`                                         | Pull latest `origin/develop` cleanly across all clean submodules                               |
| `make install`                                          | Install dependencies for both monorepos                                                        |
| `make db-up` / `make db-down`                           | Start shared PostgreSQL (`127.0.0.1:5432`) or stop Docker Postgres container                   |
| `make db-reset`                                         | Interactive-confirmation local-only DB reset across both databases                             |
| `make sync-db` / `make db-generate`                     | Sync local Prisma clients & migrations (or regenerate Prisma clients) across both services     |
| `make start`                                            | Start DB + all 4 dev apps concurrently (`Ctrl+C` stops all child processes cleanly)            |
| `make start-clients` / `make start-servers`             | Start only both Next.js frontends OR only both NestJS backends                                 |
| `make stop`                                             | Terminate listeners occupying dev ports `5100,5101,7100,7101`                                  |
| `make check`                                            | Execute `pnpm check` (format, lint, typecheck, tests — excluding build) across both repos      |
| `make lint` / `typecheck` / `test` / `build` / `format` | Run target script across both repositories                                                     |
| `make clean`                                            | Delete `client/.next` and `server/dist` caches across both repositories                        |

### Per-Service Commands (`<svc>` = `central-gateway` | `gateway` | `firstlight`)

| Command                                                                             | Action                                                                                           |
| :---------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------- |
| `make <svc>-start`                                                                  | Run `make db-up` + `pnpm dev` (both client and server)                                           |
| `make <svc>-start-client` / `<svc>-start-server`                                    | Run only the Next.js frontend or NestJS backend                                                  |
| `make <svc>-stop`                                                                   | Free only `<svc>` dev ports                                                                      |
| `make <svc>-sync-db`                                                                | Verify local DB (`check-local-db.sh`) -> `db:generate` -> `db:migrate:deploy` (+ seed if fresh)  |
| `make <svc>-migrate [NAME=...]`                                                     | Verify local DB -> run `prisma migrate dev` after editing `schema.prisma`                        |
| `make <svc>-seed` / `<svc>-studio`                                                  | Verify local DB -> run `db:seed` or open Prisma Studio                                           |
| `make <svc>-db-generate`                                                            | Regenerate Prisma Client without touching the database                                           |
| `make <svc>-check`                                                                  | Run verification suite (`format:check`, `lint`, `typecheck`, `test` — no build)                  |
| `make <svc>-lint` / `typecheck` / `test` / `build` / `format` / `install` / `clean` | Run targeted maintenance or build checks inside `services/<svc>`                                 |

---

## 4. Dev Server Safety Standard (`pnpm dev` Only)

> [!CAUTION]
> **STRICTLY FORBID running `pnpm start` or `next start` for local development.**

- Always start development frontends via `make <svc>-start` / `make <svc>-start-client` (`next dev`).
- Running `next start` pins Next.js to an in-memory production `BUILD_ID`. Any concurrent `make build` or `pnpm build` rewrites `.next/` on disk, causing `400 Bad Request` asset lockouts and unstyled pages.
- `next dev` recompiles cleanly on demand and avoids build-ID desynchronization.
