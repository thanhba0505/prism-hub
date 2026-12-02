# Git Pulse Architecture & Technical Specifications

This document outlines the architectural blueprint, security protocols, AI execution models, and data flows of **Git Pulse**.

```mermaid
graph TD
    User["Developer Browser (Next.js 15 Client)"] -->|HTTPS / WSS| Edge["Vercel Edge Network"]
    Edge --> ClientApp["git-pulse-client (Next.js 15 App Router on Vercel)"]
    Edge --> ServerAPI["git-pulse-server (NestJS 10 on Vercel Serverless)"]
    ServerAPI -->|Pooled Connection| NeonDB["Neon Lakebase PostgreSQL 16 (AWS Oregon)"]
    ServerAPI -->|HMAC-SHA256 S2S| Gateway["Central Gateway (IAM Master & SSO)"]
    ServerAPI -->|Decrypted Token| GitHubAPI["GitHub REST & Models API"]
    ServerAPI -->|Decrypted BYOK Key| GeminiAPI["Google Gemini API (v1beta)"]
    ServerAPI -->|Decrypted Parabol PAT| ParabolAPI["Parabol GraphQL API"]
```

---

## 1. Ecosystem Alignment (Prism Hub)

Git Pulse is a core intelligence layer within the **Prism Hub** ecosystem, delivering developer productivity analytics and automated standup report synthesis:

- **Git Pulse Client**: [git-pulse-app.vercel.app](https://git-pulse-app.vercel.app) (Local: `http://localhost:6100`)
- **Git Pulse Server**: [git-pulse-server.vercel.app/api/v1](https://git-pulse-server.vercel.app/api/v1) (Local: `http://localhost:6101`)
- **Central Gateway (SSO & IAM)**: [central-gateway-client.vercel.app](https://central-gateway-client.vercel.app) (Local: `http://localhost:5100` / `5101`)
- **Wonderlab**: [wonderlab.io.vn](https://wonderlab.io.vn) (Local: `http://localhost:4100` / `4101`)
- **Production Database**: Neon Lakebase PostgreSQL 16 (`us-west-2` AWS Oregon) with connection pooling.
- **Local Database**: PostgreSQL 16 Docker container on `127.0.0.1:5432` (`git_pulse`).

---

## 2. Authentication Architecture

### 2.1 Central Gateway IAM (Google SSO)

All users authenticate centrally through **Central Gateway**:

1. Git Pulse Client initiates Google Sign-In or OAuth2 with PKCE flow forwarding to `server/src/auth`.
2. Git Pulse Server communicates with Central Gateway via HMAC-signed Service-to-Service (S2S) requests.
3. Upon Gateway identity validation, Git Pulse syncs a local shadow profile in the `users` table and issues a secure HttpOnly session cookie (`git_pulse_session`). Offline JWT verification ensures sub-millisecond route guards with zero latency overhead.

### 2.2 Service-to-Service (S2S) Cryptographic Protocol

Cross-service communication between Git Pulse, Central Gateway, and Wonderlab enforces HMAC-SHA256 digital signatures with a strict 5-minute replay window:

- **Pre-Shared Symmetric Secrets**: Stored in `service_connections` PostgreSQL table (`slug`, `domain`, `apiKey`, `incomingSecret`).
- **Encrypted-at-Rest Secrets (S2S Vault)**: All secrets in PostgreSQL are encrypted using AES-256-GCM (`enc:v1:<iv>:<tag>:<ciphertext>`) via `s2s-vault.util.ts`. Production strictly enforces a dedicated 256-bit `S2S_ENCRYPTION_KEY`.
- **Cryptographic Headers**:
  - `X-S2S-Service`: Identity slug of sending service (`git-pulse`).
  - `X-S2S-Timestamp`: Epoch timestamp in ms (`Date.now()`). Max clock skew allowable: 5 minutes (`300,000ms`).
  - `X-S2S-Signature`: HMAC-SHA256 hex digest of `${timestamp}.${method}.${normalizedPath}.${canonicalBody}` signed with the decrypted shared secret.
- **Constant-Time Verification**: Enforces `crypto.timingSafeEqual` in `S2SAuthGuard` to prevent timing side-channel attacks.

### 2.3 GitHub Integration & Token Security (OAuth / PAT)

1. Developers link GitHub credentials via Personal Access Token (Fine-Grained or Classic) or 1-Click OAuth.
2. **Multi-Layer Cryptographic Hardening**:
   - Stored using **AES-256-GCM** with **Per-User HKDF Key Derivation**:
     $$\text{DEK}_{\text{user}} = \text{HKDF-SHA256}(\text{MasterKey}, \text{Salt}=\text{userId}, \text{Info}=\text{"git-pulse-token-v1"}, 32)$$
   - Production fail-fast: Server strictly requires 256-bit `GITHUB_TOKEN_ENCRYPTION_KEY` in production.
   - Key versioning (`keyVersion`) allows seamless zero-downtime key rotation.
3. **Least Privilege & Scope Guardrails**:
   - Detects over-privileged scopes (`delete_repo`, `admin:org`, `workflow`) and flags warnings on the client UI.
   - Tracks token expiration date (`expiresAt`) for Fine-Grained PATs.
4. **Lifecycle & Self-Healing**:
   - Automatic `REVOKED` status transition upon HTTP 401 Bad Credentials from GitHub API, halting background polling immediately.
   - User disconnect irrevocably purges encrypted tokens and logs a `DISCONNECT` audit record.
5. **Zero-Leak Redaction & Audit Logs**:
   - Global regex redaction for `ghp_`, `github_pat_`, and `gho_` tokens in logs and traces.
   - Detailed `token_audit_logs` record every decryption, save, and revocation with client IP and User-Agent.
   - Rate limited with NestJS Throttler (`@Throttle` 5 attempts/min on sensitive token routes).

---

## 3. Configurable AI Providers & Personal BYOK Vault

Git Pulse supports pluggable AI providers with **Zero Server Compute Costs** and live pre-flight model availability checks:

1. **Groq Cloud (Recommended Personal BYOK Vault in `ai_connections`)**:
   - High-speed LPU inference with 100% free tier (no credit card or Google Cloud billing required).
   - Users connect personal Groq API keys (`gsk_...` from `https://console.groq.com/keys`) via `POST /api/v1/ai/connections`, encrypted per-user with **AES-256-GCM + HKDF-SHA256** (`CryptoService`) and displayed in the UI as `Groq Cloud (<label>)`.
   - Models include `llama-3.3-70b-versatile`, `deepseek-r1-distill-llama-70b`, `llama-3.1-8b-instant`, `mixtral-8x7b-32768`.
   - Live availability checks target `https://api.groq.com/openai/v1/chat/completions` with 1-token probes and live model synchronization via `/models`.
2. **Google Gemini (Personal BYOK Vault in `ai_connections`)**:
   - Users connect personal Google AI Studio keys (`AIza...` or `AQ...`) via `POST /api/v1/ai/connections`, encrypted per-user with **AES-256-GCM + HKDF-SHA256** (`CryptoService`) and displayed in the UI as `Google Gemini (<label>)`.
   - Live model discovery (`GET /v1beta/models`) filters active standup text-generation models (prioritizing verified GA Flash/Flash-Lite tiers) and runtime availability probes (`GET /v1beta/models/{model}` + minimal 1-token `:generateContent`) verify key validity, Free Tier `limit: 0` quota, and model responsiveness whenever the user selects a provider/model.
3. **GitHub Models (Deprecated / Service Retired)**:
   - Previously targeted `https://models.github.ai/catalog/models` and `/inference/chat/completions`.
   - The service was officially retired by GitHub on July 30, 2026. Git Pulse availability check detects this status and cleanly notifies users to utilize Groq Cloud or Google Gemini.

---

## 4. Activity Scanner & Commit Selection Architecture

Git Pulse features a streamlined, focused activity scanner and cockpit:

1. **Three Focused Grouping Modes**:
   - **Tất cả (All)**: Unified view organized by Personal activity and Organizations.
   - **Theo Task (By Task)**: Groups activities under user-defined tracking tasks or unassigned backlog.
   - **Theo Repo (By Repo)**: Groups activities alphabetically by repository.
2. **Clean Activity Stream**:
   - Direct activity cards (`PrActivityCard`) present PR and commit information without cluttering individual selection checkboxes.
3. **Cockpit Commit Selector & Inline Scope Chips (`CommitScopeChips` / `CommitSelectionModal`)**:
   - Inline scope chips (`Personal`, plus individual Organizations) render directly inside the selected-commits box above the `Generate Report` CTA (`CockpitAiConsole`) and stay 2-way synced with `CommitSelectionModal` (`Chi tiết >`).
   - Allows fine-grained inspection and checkbox toggling of individual commits grouped by PR/Repo.
   - Persistent filter preferences: Personal and per-organization exclusion filters are stored in `localStorage` (`gitpulse:commit_filter:personal`, `gitpulse:commit_filter:excluded_orgs`, with fallback support for legacy `gitpulse:commit_filter:org`) and automatically applied to new scans.
   - The AI summarization pipeline (`api.ai.summarize`) filters PR activities strictly down to selected commits before prompt synthesis.

---

## 5. Parabol Daily Standup Integration (`parabol_connections`)

Git Pulse integrates directly with **Parabol GraphQL API** (`https://action.parabol.co/graphql`) so developers can submit their generated Daily Report directly into an active Parabol Standup (`TeamPromptMeeting`):

1. **Encrypted PAT Vault (`parabol_connections`)**:
   - Users connect Parabol Personal Access Tokens (`pat_...` with `USERS_READ`, `TEAMS_READ`, `MEETINGS_READ`, `MEETINGS_WRITE`) via the unified **Workspace Settings** (`Nền tảng báo cáo công việc` tab) or `ReportPlatformConnectModal` stacked above Settings.
   - `POST /api/v1/parabol/verify-token` auto-validates pasted tokens live, populates the suggested profile label & read-only expiration status, and encrypts saved tokens per-user with **AES-256-GCM + HKDF-SHA256** (`CryptoService`).
   - Connected accounts preserve stable creation order (`createdAt ASC`) with single-click default selection (`PATCH /api/v1/parabol/connections/:id/active`).
2. **Standup Discovery, Workspace UI & Direct Submission**:
   - `GET /api/v1/parabol/standups` lists active `TeamPromptMeeting` instances across the user's Parabol teams (or resolves a pasted `https://action.parabol.co/meet/<id>` link), cached per connection for 30s.
   - `POST /api/v1/parabol/standups/submit` serializes edited bullets (preserving `Today:` section framing) into Parabol's TipTap JSON format and calls `upsertTeamPromptResponse` (saving as a **Private Draft** by default, with an opt-in `shareImmediately` toggle that invokes `shareTeamPromptResponses`, and automatically calling `joinMeeting` + retrying if Parabol rejects with `Viewer is not meeting member` for unjoined team standups).
   - **Standup Output & Global UX**: `StandupOutputDock` stays visible with inline content-area loading skeletons and configurable quick-delivery actions; `ToastProvider` promotes notifications into the Top Layer (`popover="manual"` + `showPopover()`) anchored at top-right above active `<dialog>` modals; `CommandPalette` (`⌘K`) exposes quick commands for Git scans, commit selection, AI provider switching, Parabol submission, and unified settings.

---

## 6. Model Context Protocol (MCP) Server (`POST /api/v1/mcp`)

Git Pulse exposes a **Stateless Streamable HTTP** MCP Server (`@modelcontextprotocol/sdk` `McpServer` + `StreamableHTTPServerTransport`) directly inside `git-pulse-server` (`server/src/mcp/`) so Vercel Serverless deployments and local development (`http://localhost:6101/api/v1/mcp`) share 100% of domain services with zero duplicated business logic:

1. **Web vs. MCP Security Boundary**:
   - Credential onboarding (Gateway SSO, GitHub PAT/OAuth, AI BYOK keys, Parabol PATs, and scoped `gp_mcp_...` API keys) stays strictly on the Web UI (`SettingsModal` -> **MCP & AI Agents**).
   - Authenticated MCP clients (`Authorization: Bearer gp_mcp_...`) can execute day-to-day workflows: scanning GitHub activity, resolving PRs, creating/updating `TrackingTask` PR groups (`create_task_group`, `add_prs_to_task_group`, `sync_task_pr_states`), running dual-mode standup synthesis (`summarize_prs_ai` via account BYOK Gemini/Groq or `save_report` with `AiEngineType.MCP_AGENT`), updating non-secret `UserSettings`, and pushing drafts to Parabol (`submit_parabol_standup`).
2. **Scoped Key Storage (`mcp_api_keys`)**:
   - Raw `gp_mcp_...` tokens are displayed once at creation and stored solely as SHA-256 `tokenHash` digests with per-key scopes (`read:activity`, `write:activity`, `read:tasks`, `write:tasks`, `ai:summarize`, `read:reports`, `write:reports`, `read:settings`, `write:settings`, `write:parabol`) and optional expiration.

---

## 7. Auto Daily Standup (`AutoStandupModule` & Central Gateway Cron Broker)

Because `git-pulse-server` runs as a stateless Vercel Serverless function, scheduled standups use the **Central Gateway Cron Broker** (`POST /api/v1/cron/jobs`) rather than an in-process timer:

1. **Per-Job Exact Cron Synchronization (`standup-<configId>`)**:
   - Each user can configure one or more `AutoStandupConfig` jobs (`1-to-many` per user). Saving or updating a job (`POST /api/v1/auto-standup/jobs`, `PUT /api/v1/auto-standup/jobs/:id`) automatically registers/updates a dedicated cron job (`jobKey: standup-<configId>`, `endpointPath: /internal/cron/daily-standup/<configId>`) on Central Gateway via S2S HMAC-SHA256 matching the job's exact `HH:mm`, `timezone` (IANA), and `weekdays`, attaching `X-Cron-Secret` (`CRON_SECRET`) encrypted at rest inside Central Gateway. Deleting a job (`DELETE /api/v1/auto-standup/jobs/:id`) removes its corresponding job from Central Gateway and `cron-job.org`.
   - `CronSecretGuard` validates incoming triggers via constant-time `crypto.timingSafeEqual` on SHA-256 digests and fails closed (`503`) if `CRON_SECRET` is unset.
2. **Idempotent Per-Job Pipeline (`auto_standup_configs` / `auto_standup_runs`)**:
   - Evaluates the triggered job's local calendar date, ISO weekday (`1..7`), and `HH:mm` schedule (`20:00 Asia/Ho_Chi_Minh` by default).
   - Locks `(configId, runDate)` before invoking GitHub/AI/Parabol so retries never double-post and multiple jobs owned by the same user run independently on the same day.
   - Scans GitHub using each job's independent scope (`includePersonal`, `includedOrgs`), synthesizes bullets via the configured primary AI engine/model (`aiEngine`, `aiConnectionId`, `aiModel`, reusing `UserSettings.customPrompt` or `DEFAULT_AI_PROMPT`) with automatic sequential failover through `aiFallbackModels` (up to 5 fallback targets), and submits raw AI lines into the explicitly selected reporting platform/account/meeting (`reportPlatform`, `parabolConnectionId`, `parabolMeetingId`, `shareImmediately` Draft vs. Share). Missing or ended meetings record `FAILED` (`PARABOL_MEETING_NOT_FOUND`), zero-commit days record `SKIPPED_NO_ACTIVITY`, and outcomes log into `report_submissions` for viewing in the wide 2-tab paginated **Work Report History** modal (`StandupOutputDock` history button & `Header` user menu: **Summary History** / **Submission History**). Users manage schedules (inline status switches, platform badges, live AI model checks, and `ConfirmModal` confirmations) from `SettingsModal` -> **Standup Schedule**.
