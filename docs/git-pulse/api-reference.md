# Git Pulse REST API Reference

This document describes the public and internal REST API endpoints exposed by **Git Pulse Server**.

- **Production Endpoint**: `https://git-pulse-server.vercel.app/api/v1`
- **Interactive Swagger Documentation**: `https://git-pulse-server.vercel.app/api/docs`
- **Default Local Port**: `http://localhost:6101/api/v1`

---

## 1. Health & Telemetry

### `GET /health`

Lightweight liveness probe (zero database or peer calls) returning live service status and version.

**Response (200 OK)**:

```json
{
  "status": "ok",
  "service": "git-pulse-server",
  "version": "0.10.0",
  "timestamp": "2026-11-26T12:00:00.000Z"
}
```

### `GET /health-full`

Deep readiness probe verifying local PostgreSQL (`SELECT 1`) and active `service_connections`. Returns HTTP `200 OK` when the local service and database are healthy (even if a peer connection is degraded/unreachable), and HTTP `503 Service Unavailable` only when the local database check fails.

---

## 2. Authentication & IAM (Central Gateway SSO)

### `GET /auth/me`

Retrieves authenticated user session information.

**Headers**:

- `Cookie: git_pulse_session=<JWT>`

**Response (200 OK)**:

```json
{
  "user": {
    "id": "uuid-v4",
    "username": "developer",
    "email": "dev@example.com",
    "avatarUrl": "https://avatars.githubusercontent.com/u/123",
    "role": "USER",
    "isActive": true
  }
}
```

### `POST /auth/login`

Authenticates user with username & password or development bypass.

### `POST /auth/register`

Creates a local shadow profile and issues a session cookie.

### `POST /auth/google`

Forwards Google credential or token to Central Gateway via authenticated S2S call, syncing local user profile.

### `POST /auth/sso/callback`

Exchanges OAuth2 authorization code with PKCE verification against Central Gateway IAM.

### `POST /auth/logout`

Clears session cookies and terminates the active session.

---

## 3. GitHub Workspace & Token Vault

### `GET /github/status`

Returns connection status, username, linked avatar, and granted scopes.

**Response (200 OK)**:

```json
{
  "isConnected": true,
  "gitUsername": "octocat",
  "gitAvatar": "https://avatars.githubusercontent.com/u/583231",
  "authType": "PAT",
  "tokenStatus": "ACTIVE",
  "hasExcessiveScopes": false,
  "scopes": ["repo", "read:user"],
  "expiresAt": "2026-12-31T23:59:59.000Z"
}
```

### `POST /github/pat`

Validates Personal Access Token with GitHub API, verifies scopes, derives user-specific key with HKDF, encrypts with AES-256-GCM, and stores in PostgreSQL.

**Rate Limit**: `@Throttle` 5 requests/min.

**Request Body**:

```json
{
  "token": "github_pat_..."
}
```

### `DELETE /github/disconnect`

Irrevocably removes GitHub account association and purges encrypted token from database with audit logging.

### `GET /github/activity`

Fetches pull requests, issues, and commit history across developer's contributed repositories within a given timeframe.

**Query Parameters**:

- `since` (optional, ISO 8601): Beginning of activity window.

---

## 4. AI Providers, BYOK Vault & Availability Probing

### `GET /ai/connections`

Lists the authenticated user's saved personal AI provider connections (masked keys and live discovered model catalogs only; never returns plaintext keys).

### `POST /ai/connections`

Verifies a personal AI provider API key (`GROQ` or `GOOGLE_GEMINI`) live, extracts supported text-generation models and any expiration metadata, encrypts the key per-user with HKDF + AES-256-GCM, and stores it in `ai_connections`.

**Rate Limit**: `@Throttle` 5 requests/min.

### `POST /ai/preview-models`

Validates an unsaved AI provider API key live and returns the discovered list of available models (`valid`, `maskedKey`, `suggestedLabel`, `expiresAt`, `models`) without persisting anything to the database.

**Rate Limit**: `@Throttle` 10 requests/min.

### `POST /ai/connections/:id/refresh-models`

Decrypts a saved AI connection key, fetches the latest live model catalog from the provider API, and refreshes `availableModels` and `lastVerifiedAt` (marking `REVOKED` if the token is rejected).

**Rate Limit**: `@Throttle` 10 requests/min.

### `PATCH /ai/connections/:id` & `DELETE /ai/connections/:id`

Rotates/updates (`PATCH`, max 5 req/min) or deletes (`DELETE`) a saved personal AI connection owned by the user.

### `POST /ai/check-availability`

Performs a live, lightweight availability probe for the selected `{ engine, connectionId?, model }`:

- **`GITHUB_MODELS`**: Verifies active GitHub token, checks `https://models.github.ai/catalog/models` JSON catalog availability, and returns `availableModels` dynamically when JSON catalog data is returned.
- **`GOOGLE_GEMINI`**: Verifies model metadata (`GET /models/{model}`) and sends a minimal 1-token `:generateContent` (`maxOutputTokens: 1`) readiness probe so Free Tier `limit: 0` quota, `404` model removals, `503` overload, and slow/timeout endpoints are detected before summarization (marking `REVOKED` only on `401`/`403` or invalid-key `400`).

### `POST /ai/summarize`

Synthesizes daily standup bullets using the selected AI provider (`GITHUB_MODELS` or `GOOGLE_GEMINI`) and persists the result in `report_histories`.

**Request Body**:

```json
{
  "prs": [
    {
      "repo": "owner/repo",
      "title": "feat: integrate personal gemini vault",
      "commits": ["feat: add ai_connections", "test: add availability specs"]
    }
  ],
  "engine": "GOOGLE_GEMINI",
  "connectionId": "uuid-connection-id",
  "model": "gemini-2.5-flash",
  "tone": "STANDUP_BULLETS",
  "language": "vi",
  "customPrompt": ""
}
```

**Response (200 OK)**:

```json
{
  "success": true,
  "bullets": [
    "Tích hợp AI Provider Vault hỗ trợ kết nối Google Gemini API Key cá nhân.",
    "Bổ sung kiểm tra trạng thái khả dụng mô hình theo thời gian thực."
  ],
  "rawText": "...",
  "modelUsed": "gemini-2.5-flash",
  "engine": "GOOGLE_GEMINI"
}
```

---

## 5. Report History & Bookmarks

### `GET /reports`

Lists historical standup reports generated by the user.

### `DELETE /reports/:id`

Deletes a specific standup report by ID.

---

## 6. Parabol Standup Integration

### `GET /parabol/connections`

Lists the user's connected Parabol PAT entries (`label`, `parabolName`, `parabolEmail`, `maskedPrefix`, `expiresAt`, `isActive`; never returns plaintext tokens).

### `POST /parabol/verify-token`

Validates an unsaved Parabol Personal Access Token live against `viewer` and returns profile metadata (`valid`, `suggestedLabel`, `name`, `email`, `maskedPrefix`, `expiresAt`, `teams`) without storing anything (`@Throttle` 10 req/min).

### `POST /parabol/connections`

Verifies a Parabol Personal Access Token against `viewer`, extracts any expiration metadata, encrypts it per-user via HKDF-SHA256 + AES-256-GCM, and saves it in `parabol_connections` (`@Throttle` 5 req/min).

### `PATCH /parabol/connections/:id/active`

Switches the active Parabol PAT connection for the authenticated user and clears cached standup meetings.

### `DELETE /parabol/connections/:id`

Deletes a saved Parabol connection and logs a `PARABOL_DISCONNECT` audit entry (`@Throttle` 5 req/min).

### `GET /parabol/standups`

Queries active Parabol Standup meetings (`TeamPromptMeeting` where `endedAt` is `null`) and their prompts. Supports optional `?meetingUrl=` lookup for direct meeting links.

### `POST /parabol/standups/submit`

Formats standup bullets as TipTap JSON and calls `upsertTeamPromptResponse` (defaults to Private Draft; optionally calls `shareTeamPromptResponses` when `shareImmediately: true`) (`@Throttle` 10 req/min).

---

## 7. Model Context Protocol (MCP) & Scoped Keys

### `GET /mcp/keys`, `POST /mcp/keys`, `DELETE /mcp/keys/:id`

Manages personal scoped MCP API keys (`gp_mcp_...`) for external IDE/Agent integrations (protected by `JwtAuthGuard`; key creation `@Throttle` 5 req/min). Plaintext tokens are returned once on `POST /mcp/keys` and stored exclusively as SHA-256 hashes in `mcp_api_keys`.

### `POST /mcp` (Stateless Streamable HTTP JSON-RPC 2.0)

Authenticated via `Authorization: Bearer gp_mcp_...` (`McpAuthGuard`, `@Throttle` 60 req/min). Exposes:

- **GitHub Tools**: `get_github_status`, `get_github_workspaces`, `switch_active_github_account`, `get_github_activity`, `resolve_pull_request`.
- **PR Task Group Tools**: `list_task_groups`, `create_task_group`, `batch_create_task_groups`, `update_task_group`, `delete_task_group`, `add_prs_to_task_group`, `remove_pr_from_task_group`, `sync_task_pr_states`.
- **AI Summarization & Report Tools**: `list_ai_connections`, `check_ai_availability`, `summarize_prs_ai` (account BYOK Gemini/Groq), `save_report` (persists external agent summary as `MCP_AGENT`), `list_reports`, `get_report`, `delete_report`.
- **Settings & Parabol Tools**: `get_user_settings`, `update_user_settings`, `list_parabol_connections`, `switch_active_parabol_connection`, `list_parabol_standups`, `submit_parabol_standup`.
- **Resources & Prompts**: `gitpulse://activity/recent`, `gitpulse://tasks/active`, `gitpulse://reports/latest`, `gitpulse://settings/profile`, plus `create-task-from-current-prs` and `daily-standup-pipeline`.

`GET /mcp` and `DELETE /mcp` return `405 Method Not Allowed` per stateless Streamable HTTP specification.

---

## 8. Auto Daily Standup (`AutoStandupModule`)

### `GET /reports/summaries`, `GET /reports/submissions`, `DELETE /reports/submissions/:id`

Paginated endpoints powering the 2-tab **Work Report History** modal (`?page=1&pageSize=8`, `pageSize` clamped `5..50`). `GET /reports/summaries` returns `{ items, total, page, pageSize, totalPages }` for generated AI summaries; `GET /reports/submissions` returns paginated platform delivery logs (`report_submissions`) covering manual Web UI (`MANUAL`), MCP (`MCP`), and scheduled/manual Auto Daily Standup (`AUTO_CRON`, `AUTO_MANUAL`) runs.

### `GET /auto-standup`

Returns the current user's `AutoStandupConfig` jobs list (`jobs[]`) and global readiness checklist (`githubReady`, `aiReady`, `parabolReady`) (`JwtAuthGuard`).

### `POST /auto-standup/jobs`, `PUT /auto-standup/jobs/:id`

Creates or updates an Auto Daily Standup job (`name`, `enabled`, `timezone` IANA, `runTime` `HH:mm`, ISO `weekdays` `1..7`, `includePersonal`, `includedOrgs`, `aiEngine`, `aiConnectionId`, `aiModel`, `aiFallbackModels`, `reportPlatform` `PARABOL`, `parabolConnectionId`, `parabolMeetingId`, `parabolPromptId`, `shareImmediately`). Validates the target Parabol meeting live when enabled and automatically upserts a dedicated `standup-<configId>` job on Central Gateway Cron Broker (`POST /api/v1/cron/jobs`).

### `DELETE /auto-standup/jobs/:id`

Deletes the specified Auto Daily Standup job and removes its registered cron job from Central Gateway Cron Broker (`DELETE /api/v1/cron/jobs/:cronJobId`).

### `POST /auto-standup/jobs/:id/run-now`

Manually runs today's Auto Daily Standup pipeline for the specified job (`@Throttle` 3 req/min), persisting `SUCCESS`, `SKIPPED_NO_ACTIVITY`, or `FAILED`.

### `POST /auto-standup/sync-cron`

Re-synchronizes all of the user's Auto Daily Standup jobs on Central Gateway Cron Broker and removes any deprecated shared tick job if present (`@Throttle` 5 req/min).

### `POST /internal/cron/daily-standup/:configId`

Internal Cron Broker webhook guarded exclusively by `CronSecretGuard` (`X-Cron-Secret`, `@SkipThrottle()`). Evaluates and executes the single specified job idempotently (`@@unique([configId, runDate])`).

---

## 9. Service-to-Service (S2S) Protocol

Inbound S2S requests from Central Gateway or Wonderlab require:

| Header            | Description                       | Example                  |
| :---------------- | :-------------------------------- | :----------------------- |
| `X-S2S-Service`   | Identity slug of sending service  | `central-gateway`        |
| `X-S2S-Timestamp` | Epoch timestamp in ms             | `1794934500000`          |
| `X-S2S-Signature` | HMAC-SHA256 hex digest of payload | `a3b8...`                |
| `Authorization`   | Optional fallback Bearer token    | `Bearer <shared_secret>` |
