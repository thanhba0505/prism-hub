# AGENTS.md — Prism Hub Unified AI Coding Guidelines

Authoritative engineering rulebook for AI coding assistants operating anywhere in the **Prism Hub** ecosystem (`services/central-gateway` and `services/firstlight`).

> [!CRITICAL]
>
> ### 🚨 Mandatory Workspace, Submodule & Standard Ports Protocol
>
> 1. **Primary Hub Workspace**: Operate from the `prism-hub` root workspace, editing target service files under `services/<service>/`. All consolidated documentation lives in `docs/` (`docs/shared/` + `docs/<service>/`) and all skills live in `.agents/skills/`.
> 2. **Parallel Worktrees & Standard Ports**: Git worktrees and isolated agent workspaces (e.g. `git worktree`, subagent/swarm `share` or `branch` modes) are permitted for parallel AI coding; clean up temporary worktrees once merged/landed. Primary dev servers run on their assigned standard ports:
>    - **Central Gateway**: Client `http://localhost:5100` | Server `http://localhost:5101` (`/api/v1`)
>    - **Firstlight**: Client `http://localhost:7100` | Server `http://localhost:7101` (`/api/v1`)
>    - **Database**: Shared PostgreSQL 16 on `127.0.0.1:5432` (`central_gateway`, `firstlight`)
> 3. **Sub-Repo Trunk-Based Execution Workflow**:
>    ```bash
>    cd services/<service>
>    git fetch origin && git checkout -B <type>/<task-name> origin/develop
>    # Edits & verification (`make <service>-check` from hub root or `pnpm check` inside service):
>    pnpm check
>    # Direct push to develop & cleanup:
>    git fetch origin && git rebase origin/develop && git push origin HEAD:develop
>    git checkout develop && git pull origin develop && git branch -d <type>/<task-name>
>    ```
>    After pushing submodule changes, update the submodule pointer in `prism-hub` when appropriate (`git submodule update --remote --merge`).

---

## 1. Ecosystem Overview & Tooling

- **Runtime & Package Manager**: Node `v24.x` (`.nvmrc`), `pnpm@12.11.2`. Never use `npm` or `yarn`.
- **Makefile Orchestration**:
  - **Global (Unprefixed)**: `make init`, `make start`, `make db-up`, `make sync-db`, `make check`, `make status`, `make git-sync`, `make stop`, `make clean`.
  - **Per-Service (`<svc>-*`)**: `make central-gateway-*` (short alias `make gateway-*`), `make firstlight-*` (e.g. `make gateway-start`, `make gateway-sync-db`, `make firstlight-start`, `make firstlight-migrate NAME=...`).
- **Consolidated Documentation**: Never re-create `docs/`, `AGENTS.md`, `CONTRIBUTING.md`, `.agents/`, or `docker-compose.yml` inside `services/<service>/`; child repositories maintain only `README.md` pointing back here.

---

## 2. Security & Production Database Guardrails

- **Zero Secret Leaks**: Never commit `.env*` or API tokens (only `.env.example` templates belong in Git).
- **Client Env Boundaries**: Only `NEXT_PUBLIC_*` variables may appear in `client/` code. Never bundle DB credentials, Slack bot tokens, or S2S/encryption keys into frontend code.
- **Production Database Safety & Migration Protocol (NON-NEGOTIABLE)**:
  - **STRICTLY FORBID** executing manual or ad-hoc database migrations, schema pushes, or seed scripts (`prisma migrate deploy`, `prisma db push`, `prisma db seed`) against remote **Neon** production databases from local terminal or agent turns.
  - Production migrations run **exclusively** inside official automated Release builds (`v*.*.*`).
  - Hub DB commands enforce `scripts/check-local-db.sh` (rejects any `DATABASE_URL` whose hostname is not `127.0.0.1`, `localhost`, or `::1`).
- **CORS**: Explicit origin whitelisting (`CORS_ORIGINS` / `CORS_ORIGIN`), strictly scoped to browser frontends, never to server-to-server HTTP traffic.
- **Service-to-Service (S2S) & Vault Standard**:
  - Dynamic connections stored in PostgreSQL `service_connections` (`slug`, `domain`, `apiPrefix`, `apiKey`, `incomingSecret`, `isActive`). Never introduce static backend gateway secrets where S2S registry applies.
  - Secrets at rest encrypted via AES-256-GCM (`enc:v1:<iv>:<tag>:<ciphertext>`) using `s2s-vault.util.ts` and dedicated 256-bit `S2S_ENCRYPTION_KEY` (production fail-fast).
  - Inbound S2S verified via `S2SAuthGuard` (`crypto.timingSafeEqual`) with HMAC-SHA256 signatures and 5-minute (`300,000ms`) replay window (`X-S2S-Service`, `X-S2S-Timestamp`, `X-S2S-Signature`); outbound calls use `S2SService.call(...)`.

---

## 3. Universal Code, TypeScript & Verification Standards

- **Strict Zero-`any` Policy**:
  - Forbidden: `any`, `Record<string, any>`, `Array<any>`, `@ts-ignore`, `@ts-nocheck`.
  - Use `unknown` + runtime narrowing / type guards or constrained generics `<T extends Record<string, unknown>>`.
- **Explicit Contracts & Null Safety**: Define explicit interfaces/DTOs for all domain entities, props, state, and endpoints. Handle optionality via `?.`, `??`, or guard clauses; avoid `!`.
- **NestJS & Next.js Conventions**:
  - **NestJS Backends**: Global `/api/v1` prefix, `GET /api/v1/health`, `/api/docs` Swagger (dev), global `ValidationPipe` (`whitelist: true, forbidNonWhitelisted: true, transform: true`), and `class-validator` DTOs.
  - **Next.js Frontends**: App Router (`src/app/(public)/`, `src/app/admin/`), default to React Server Components (`'use client'` strictly for hooks/events/browser APIs), `@/` path alias.
- **Clean Code**: Guard clauses, early returns (max 2 levels of nesting), single-purpose functions, zero duplicate logic, grouped imports.
- **Minimum Font Size (`>= 12px`) Across ALL Apps**: Strictly forbid text smaller than `12px` (`text-xs`). Never use `text-[11px]`, `text-[10px]`, `text-[8px]`, etc.
- **Concise, Human-First UI Copy (Anti-Verbose / Zero Tech-Jargon UI)**:
  - **Buttons & Checkboxes (`1–3` words, pure action verbs)**: Use direct, natural labels like `Đăng nhập`, `Đăng ký`, `Đăng xuất`, `Ghi nhớ`, `Lưu`, `Đồng bộ ngay`, `Đặt lại` (or concise English equivalents). Never cram secondary effects or technical explanations into control labels (forbid patterns like `Đăng nhập & Đồng bộ cài đặt`, `Ghi nhớ phiên đăng nhập 30 ngày`, `Tải & Đồng bộ cài đặt từ Cloud ngay`, `Đăng xuất & về mặc định`).
  - **Headings, Subtitles & Status Labels**: Keep copy natural and user-facing; never expose internal architecture, caching strategies, or engineering jargon in end-user UI (forbid `Cache-First (< 50ms)`, `Local Cache`, `BFF`, `OAuth2 PKCE`, etc.). Omit redundant subtitles whenever the UI is already self-explanatory.
  - **Single-Line Badges & Section Headers**: Keep status pills and card headers short with `whitespace-nowrap` so they never awkwardly wrap onto multiple lines.
- **Zero-Layout-Shift Symmetric Scrollbars (`scrollbar-gutter: stable both-edges`, `5px`)**: All root/viewport and inner vertical scroll containers (`html`, `.custom-scrollbar`, `.gp-scroll-area`, `.overflow-y-auto`) must enforce `scrollbar-gutter: stable both-edges` with ultra-slim `5px` `::-webkit-scrollbar` pills, WCAG 1.4.11 (`>= 3:1`) contrast tokens, `@media (prefers-contrast: more)` overrides, and `@supports not selector(::-webkit-scrollbar)` `scrollbar-width: thin` Firefox fallbacks.
- **React Anti-Re-render Standard**:
  - **Zero Derived State in `useEffect`**: Compute inline during render or with `useMemo`.
  - **Event-Driven Side Effects**: Trigger mutations/dispatches inside event handlers (`onClick`, `onSubmit`), reserving `useEffect` strictly for external systems (DOM listeners, Canvas, Workers, WebSockets).
  - **Form Watcher Isolation**: Isolate `useWatch` / `watch()` to leaf components or read via `getValues()`.
  - **`useRef` for High-Frequency State**: Store animation handles, Canvas contexts, workers, and iteration counters in `useRef`, throttling React state updates.
  - **Component Granularity**: Split controls from heavy canvas/data siblings; stabilize callbacks passed to `React.memo` children via `useCallback`.
- **Unified Verification (`make <svc>-check` / `pnpm check`)**:
  - Always run `pnpm check` (`format:check`, `lint` `--max-warnings 0`, `typecheck`, `test`) before claiming completion.
  - Keep `pnpm build` / `make <svc>-build` separate from `pnpm check` so local verification stays fast and never rewrites `.next/` while `next dev` is running; run explicit `pnpm build` only when verifying production packaging or before releases (CI runs its own isolated `build` job).
  - Follow lean, core-only testing (`docs/shared/testing-and-quality.md`): test math engines, security/crypto logic, auth/permissions, and high-value E2E; forbid bloat unit tests for UI wrappers, static dictionaries, or pass-through mocks.
- **Dev Server Standard (`pnpm dev` Only)**:
  - **STRICTLY run `pnpm dev` / `pnpm dev:client` / `pnpm dev:server`** (or `make start` / `make <svc>-start`).
  - **NEVER run `pnpm start` or `next start`** locally — `next start` locks to an immutable `BUILD_ID` and breaks styles/chunks (`400 Bad Request`) whenever `pnpm build` or `next build` updates `.next/`.

---

## 4. Git Workflow, Versioning & Releases (All Sub-Repos)

- **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`, `ci:` — strictly in English.
- **Direct Merge to `develop`**: No PRs needed for agent tasks; branch off `origin/develop`, verify with `pnpm check`, rebase onto `origin/develop`, push `HEAD:develop`, and clean up the task branch.
- **Single Source of Truth for Versioning**: Root `package.json` (`version`) is authoritative across client (`next.config.ts`) and server (`version.ts`). Never bump versions on regular commits or draft releases; versions bump exclusively on official releases (`release: [published]` or tag `v*.*.*`).
- **Automated Production CD**: Published releases merge `origin/develop` into `main` (`--no-ff`), bump & tag version, sync back to `develop`, trigger Vercel Deploy Hooks, update live GitHub Deployment environments (`in_progress` ⏳ -> `success` 🟢 / `failure` ❌) via `scripts/verify-deployment.sh`, and route alerts through Central Gateway.

---

## 5. Service Scope: `services/central-gateway/`

Refer to [`.agents/skills/gateway-frontend-design/SKILL.md`](.agents/skills/gateway-frontend-design/SKILL.md), [`.agents/skills/gateway-auth-sso/SKILL.md`](.agents/skills/gateway-auth-sso/SKILL.md), and [`docs/central-gateway/`](docs/central-gateway/architecture.md).

- **Role**: Ecosystem **IAM Master**, **OAuth2 Authorization Code + PKCE (`S256`)** SSO Hub, Slack Block Kit notification broker, Cron Broker (`CronModule`), and admin user/service control plane.
- **Guards**: Backend S2S endpoints enforce `ApiKeyGuard` (strict HMAC-SHA256); notification endpoints enforce `NotificationAuthGuard` (S2S HMAC or timing-safe `Bearer GATEWAY_SECRET_KEY`); user/admin management uses `AdminOrS2SGuard`. Session cookies (`gateway_session`) must be `HttpOnly`, `SameSite: Lax`, and `Secure` in production.
- **UI Standard ("Cosmic Violet & Frosted Glass")**: Deep sky gradient (`#130624` -> `#631f8f`), frosted cards (`backdrop-blur-2xl`, `bg-white/[0.08]`, `border-white/20`), capsule pill inputs, glowing solid white action buttons, isolated canvas starfield + mountain/pine silhouettes respecting `prefers-reduced-motion`.

---

## 6. Service Scope: `services/firstlight/`

Refer to [`.agents/skills/firstlight-frontend-design/SKILL.md`](.agents/skills/firstlight-frontend-design/SKILL.md) and [`docs/firstlight/`](docs/firstlight/architecture.md).

- **Role**: Customizable **Ambient Zen** personal browser startpage (`http://localhost:7100`, API `http://localhost:7101/api/v1`, PostgreSQL `firstlight`).
- **Cache-First `< 50ms` Paint + BFF Cloud Sync**: Renders instantaneously from safe `localStorage` (`firstlight:state:v1` with in-memory fallback) using default settings when uncached, updating local cache on every change and syncing to PostgreSQL (`GET /api/v1/startpage`, `PUT /api/v1/startpage/sync`) when signed in via **Central Gateway BFF Auth** (`POST /api/v1/auth/login`, `/register`, `/google`, `firstlight_session` `HttpOnly` cookie, `GET /api/v1/auth/session` never-401).
- **UI Standard ("Ambient Zen")**:
  - 4 Circadian themes (`dawn`, `daylight`, `dusk`, `midnight`) with View Transitions API circular reveal and optional auto-circadian switching.
  - `HorizonLightField` v2 boosted inverse-parallax backdrop + cursor-revealed concentric horizon arcs + 60fps 5-state Luminous Ray & Swarm `<canvas>` engine (`rays`, `firefly`, `constellation`, `aurora`) with automatic idle-sleep, Pause (`M`), input opacity softening (`0.35`), and `prefers-reduced-motion` compliance. All physics/RAF handles strictly live in `useRef`.
  - Centered Smart Omnibar (`z-30` with equal-width `136px` non-clipping Search Engine dropdown `z-50`, `F` focus shortcut badge, & bangs `!gh`, `!ai`, `!mdn`, `!yt`, `!g`, `!ddg` supporting empty-Enter homepage open), Solar Trajectory Arc + Clock hero, 3D-tilt glass widget cards (`Daily Focus`, `Quick Scratchpad`, `Prism Hub`), clean centered Floating Magnetic Speed Dial Dock (`overflow-visible`, non-clipping tooltips & right-click context/add popovers, zero `window.prompt()`/`window.alert()`), Customize Drawer (`⌘,`), Account Drawer + `/login` page, and 4-Theme Gallery.

---

## 7. Non-Negotiable Agent Rules & Knowledge Persistence

1. **Read Before Writing**: Inspect target files and specs before editing.
2. **No Fake Completions**: Never claim completion without executing verification (`pnpm check` / `make <svc>-check` / script tests) and observing outputs.
3. **No Scope Creep**: Deliver strictly what was requested.
4. **Continuous Knowledge Persistence**: Whenever the user establishes an ongoing engineering rule, architectural standard, or workflow convention, autonomously update this `AGENTS.md`, `docs/`, and `.agents/skills/` within the same turn.
