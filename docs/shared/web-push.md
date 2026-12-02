# Prism Hub — Shared Web Push Notification Specification (v1)

Authoritative specification for **per-app desktop/browser Web Push notifications** (W3C Push API + VAPID + Service Worker) across the Prism Hub ecosystem.

> [!IMPORTANT]
>
> **Origin Isolation Principle**: Because Wonderlab (`wonderlab.io.vn`), Central Gateway (`central-gateway-client.vercel.app`), and Git Pulse (`git-pulse-app.vercel.app`) run on independent origins and databases, **each service owns its own VAPID keys, `push_subscriptions` table, `/api/v1/push/*` endpoints, and `public/sw.js` Service Worker**. Users opt in strictly on the apps they actually use—never cross-prompted or spammed across unrelated apps—while every service shares the exact same payload format, API contract, and Service Worker behavior below.

---

## 1. Unified Payload Contract (`WebPushPayloadV1`)

All services serialize push notifications using this JSON structure:

```ts
export interface WebPushPayloadV1 {
  version: 1;
  app: 'git-pulse' | 'wonderlab' | 'central-gateway';
  eventType: string; // e.g. 'auto_standup.completed', 'push.test'
  title: string;
  body: string;
  url: string; // Relative path (e.g. '/?open=history') or absolute same-origin URL
  tag: string; // Dedupe key: '<app>-<eventType>-<entityId>-<date>'
  icon?: string; // Defaults to '/icons/push-192.png'
  badge?: string; // Defaults to '/icons/badge-72.png'
  renotify?: boolean; // Defaults to false
  timestamp: number; // Unix epoch ms
  meta?: Record<string, string | number | boolean | null>;
}
```

### Security & Anti-Spam Rules
- **Zero Secret Leakage**: Never embed tokens, API keys, passwords, or private diff/source snippets in `title`, `body`, or `meta` (notifications may appear on lock screens).
- **Stable Deduplication Tags**: Format `tag` deterministically per logical event (e.g. `git-pulse-auto-standup-<configId>-<runDate>`) so retries replace the existing OS banner instead of stacking duplicates.
- **Explicit User Opt-In**: Call `Notification.requestPermission()` strictly inside an explicit button click handler (never on page load).

---

## 2. Standard Prisma Schema (`push_subscriptions`)

Each service adopting Web Push adds the following model linked to its `User` table:

```prisma
model PushSubscription {
  id          String    @id @default(uuid())
  userId      String    @map("user_id")
  user        User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  endpoint    String    @unique @db.Text
  p256dh      String    @db.Text
  auth        String    @db.Text
  deviceLabel String    @map("device_label") @db.VarChar(120)
  userAgent   String?   @map("user_agent") @db.VarChar(255)
  isActive    Boolean   @default(true) @map("is_active")
  lastUsedAt  DateTime? @map("last_used_at")
  createdAt   DateTime  @default(now()) @map("created_at")
  updatedAt   DateTime  @updatedAt @map("updated_at")

  @@index([userId, isActive])
  @@map("push_subscriptions")
}
```

---

## 3. Standard REST API Contract (`/api/v1/push/*`)

All endpoints require user authentication (`JwtAuthGuard`) and rate limiting (`@Throttle` on mutations & test triggers).

| Method & Path | Purpose | Notes |
| :------------ | :------ | :---- |
| `GET /api/v1/push/vapid-public-key` | Returns `{ enabled: boolean, publicKey: string \| null }` | Gracefully returns `enabled: false` when VAPID env vars are unset. |
| `GET /api/v1/push/subscriptions` | Lists active subscriptions for the authenticated user | Returns `id`, `deviceLabel`, `endpoint`, `lastUsedAt`, `createdAt` (never exposes `p256dh`/`auth`). |
| `POST /api/v1/push/subscriptions` | Upserts a browser subscription by `endpoint` | Validates HTTPS endpoint (or localhost for tests), extracts readable `deviceLabel` from `User-Agent`, reassigns `userId` if a browser switches accounts. |
| `DELETE /api/v1/push/subscriptions/:id` | Removes a registered browser/device | Enforces `userId` ownership check (`404` if not found). |
| `POST /api/v1/push/test` | Sends a `push.test` notification to verify OS delivery | Accepts optional `{ endpoint?: string }` to target current browser or all user devices. |

---

## 4. Environment Variables (Per Service)

Generate a unique VAPID keypair per service via `npx web-push generate-vapid-keys`:

```dotenv
VAPID_PUBLIC_KEY=
VAPID_PRIVATE_KEY=
VAPID_SUBJECT=mailto:admin@prism-hub.local
```

- **Graceful Degradation**: If VAPID keys are omitted (e.g. fresh local setup or CI), `PushService` logs a warning, reports `enabled: false`, and silently skips outbound pushes without crashing the server or failing parent jobs.
- **Automatic Stale Cleanup**: Whenever a Push Service responds with HTTP `404` or `410 Gone`, `PushService` automatically deletes the dead `PushSubscription` record.

---

## 5. Service Worker & Next.js Headers (`public/sw.js`)

- `public/sw.js` listens for:
  - `push`: parses `WebPushPayloadV1`, resolves safe relative `url`, calls `self.registration.showNotification(...)`.
  - `notificationclick`: closes the banner, searches existing app windows via `clients.matchAll({ type: 'window', includeUncontrolled: true })`, navigates/focuses an open tab or calls `clients.openWindow(targetUrl)` when all tabs/windows are closed.
- `next.config.ts` serves `/sw.js` with `Cache-Control: no-cache, no-store, must-revalidate` and `Service-Worker-Allowed: /` so updates propagate immediately across Vercel deployments.

---

## 6. Ecosystem Adoption Status & Backlog

| Service | Status | Scope / Notes |
| :------ | :----- | :------------ |
| **Git Pulse** (`services/git-pulse`) | **Implemented** | Desktop Web Push for scheduled Auto Standup jobs (`CRON` runs: `SUCCESS`, `FAILED`, optional `SKIPPED_NO_ACTIVITY`), device management & test button in `SettingsModal` -> **Standup Schedule**. |
| **Wonderlab** (`services/wonderlab`) | **Backlog (Later)** | Adopt this v1 spec when user-facing browser alerts are needed for simulation request approvals or comment replies. |
| **Central Gateway** (`services/central-gateway`) | **Backlog (Later)** | Adopt this v1 spec when browser alerts are needed for admin/ops control-plane events alongside Slack notifications. |
