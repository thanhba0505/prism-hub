# Git Pulse Security Architecture & Cryptographic Protocols

Git Pulse enforces enterprise-grade security standards to guarantee that developer credentials, personal access tokens, and cross-service communications remain isolated and uncompromised.

---

## 1. Threat Model & Design Principles

1. **Zero Raw Token Exposure**: Raw GitHub tokens are never stored in plaintext, logged to disk, or transmitted to downstream third-party analytics.
2. **Cryptographic Tenant Isolation**: Even if database rows are compromised, tokens cannot be decrypted in bulk because each user possesses an isolated derived key.
3. **No Dev Leaks in Production**: Production environments strictly require high-entropy 256-bit encryption keys and fail fast at startup if keys are missing or malformed.

---

## 2. GitHub Token Vault (AES-256-GCM + Per-User HKDF)

When a developer connects a GitHub Personal Access Token or OAuth credential:

1. **Key Derivation (HKDF-SHA256)**:
   A dedicated Data Encryption Key ($\text{DEK}_{\text{user}}$) is derived dynamically in memory using HMAC-based Extract-and-Expand Key Derivation:
   $$\text{DEK}_{\text{user}} = \text{HKDF-SHA256}(\text{MasterKey}, \text{Salt}=\text{userId}, \text{Info}=\text{"git-pulse-token-v1"}, 32)$$
2. **Authenticated Encryption (AES-256-GCM)**:
   - A unique 12-byte cryptographically secure initialization vector (IV) is generated via `crypto.randomBytes(12)`.
   - The token is encrypted with AES-256-GCM producing ciphertext and a 16-byte authentication tag.
   - The encrypted text, IV, tag, and key version are stored in `git_accounts`.
3. **Key Rotation & Versioning**:
   - Every encrypted record includes `keyVersion`.
   - Key rotation occurs with zero service downtime.

---

## 3. Zero-Leak Log Redaction

All logger streams, exception filters, and telemetry pipelines employ automated regex redaction to intercept and sanitize accidental token leaks:

- **Classic GitHub Tokens**: `ghp_[a-zA-Z0-9]{36}` -> `[REDACTED_GITHUB_TOKEN]`
- **Fine-Grained PATs**: `github_pat_[a-zA-Z0-9_]{82}` -> `[REDACTED_GITHUB_TOKEN]`
- **OAuth Access Tokens**: `gho_[a-zA-Z0-9]{36}` -> `[REDACTED_GITHUB_TOKEN]`
- **Personal AI Keys (`AIza...`, `sk-...`, `gsk_...`)**: Replaced with `[REDACTED_AI_KEY]` before logs or HTTP error responses.
- **Parabol / Bearer Tokens (`pbl_...`, `pat_...`, `Bearer ...`)**: Replaced with `[REDACTED_PARABOL_TOKEN]` / `Bearer [REDACTED_TOKEN]` before logs or HTTP error responses.
- **Scoped MCP API Keys (`gp_mcp_...`)**: Replaced with `[REDACTED_MCP_TOKEN]` before logs or HTTP error responses. Stored exclusively as SHA-256 `tokenHash` in `mcp_api_keys` (verified via `crypto.timingSafeEqual`) with explicit per-tool scope enforcement (`McpAuthGuard`).
- Parabol Personal Access Tokens in `parabol_connections` use the same **AES-256-GCM + Per-User HKDF-SHA256** encryption vault as `git_accounts` and `ai_connections`.

---

## 4. S2S Vault (Encryption-at-Rest for Microservices)

Central Gateway and Wonderlab pre-shared API keys and secrets stored in PostgreSQL are encrypted at rest using AES-256-GCM envelope encryption (`enc:v1:<iv>:<tag>:<ciphertext>`) via `s2s-vault.util.ts`:

- Inbound requests are verified timing-safely via `crypto.timingSafeEqual`.
- Clock skew is capped at 5 minutes (`300,000ms`) to thwart replay attacks.
- Scheduled standup triggers (`POST /api/v1/internal/cron/daily-standup/:configId`) are guarded by `CronSecretGuard`, comparing SHA-256 digests of `X-Cron-Secret` and `CRON_SECRET` via `crypto.timingSafeEqual` and failing closed (`503`) if `CRON_SECRET` is unset. Any execution error persisted to `auto_standup_runs.error_message` is sanitized through `redactTokens`.

---

## 5. Security Audit Trail (`token_audit_logs`)

All token state transitions trigger immutable audit logs:

| Action           | Description                              | Logged Metadata                                |
| :--------------- | :--------------------------------------- | :--------------------------------------------- |
| `PAT_SAVE`       | New token connected                      | IP address, User-Agent, Granted scopes, Expiry |
| `ACTIVITY_FETCH` | Token decrypted for activity fetch       | IP address, User-Agent, Status                 |
| `AI_SUMMARIZE`   | Token decrypted for AI synthesis         | Model name, PR count                           |
| `DISCONNECT`              | Token permanently wiped                  | IP address, User-Agent                         |
| `TOKEN_REVOKED`           | GitHub 401 detected, token auto-disabled | Timestamp, Failure reason                      |
| `PARABOL_PAT_VERIFY`       | Unsaved Parabol PAT validated live       | IP address, User-Agent, Status                 |
| `PARABOL_PAT_SAVE`        | Parabol PAT verified and encrypted       | IP address, User-Agent, Status                 |
| `AI_KEY_PREVIEW`          | Unsaved AI key validated live            | IP address, User-Agent, Provider               |
| `PARABOL_STANDUP_SUBMIT`  | Standup response pushed to Parabol       | Meeting ID, Shared flag, Status                |
| `PARABOL_DISCONNECT`      | Parabol PAT permanently wiped            | IP address, User-Agent                         |
| `MCP_KEY_CREATE`          | Scoped MCP key generated                 | Key label, granted scopes, IP, User-Agent      |
| `MCP_KEY_REVOKE`          | MCP key revoked                          | Key label/ID, IP, User-Agent                   |
| `MCP_TOOL_CALL`           | MCP tool invoked                         | Tool name, status, sanitized error if failed   |
| `MCP_REPORT_SAVE`         | External agent summary saved             | Report ID, bullet count                        |

Sensitive token values are strictly excluded from audit metadata.
