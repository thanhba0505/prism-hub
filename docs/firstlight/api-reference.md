# Firstlight — REST API Reference

Base URL (local): `http://localhost:7101/api/v1`  
Swagger UI (dev): `http://localhost:7101/api/docs`

All endpoints enforce NestJS global `ValidationPipe` (`whitelist: true, forbidNonWhitelisted: true, transform: true`).

---

## 1. Health

### `GET /api/v1/health`
Returns server liveness, PostgreSQL connectivity, and root `package.json` version.

**Response (`200 OK`)**
```json
{
  "status": "ok",
  "service": "firstlight-server",
  "version": "0.1.0",
  "database": "connected",
  "timestamp": "2026-12-02T07:00:00.000Z"
}
```

---

## 2. Authentication (Central Gateway BFF Proxy)

### `POST /api/v1/auth/login`
Validates credentials (`username`, `password`, optional `rememberMe`) against Central Gateway `POST /api/v1/auth/login`, upserts the local `users` shadow profile, and sets the `HttpOnly` `firstlight_session` JWT cookie.

### `POST /api/v1/auth/register`
Registers a new Prism Hub account (`username`, optional `email`, `password`) via Central Gateway `POST /api/v1/auth/register`, syncs the local shadow user, and sets `firstlight_session`.

### `POST /api/v1/auth/google`
Verifies a Google Identity Services ID token (`credential`) via Central Gateway `POST /api/v1/auth/google` and issues `firstlight_session`.

### `GET /api/v1/auth/session`
Returns `{ authenticated: boolean, user: UserProfile | null }`. Never returns `401` so Guest Mode initializes cleanly without console errors.

### `GET /api/v1/auth/me` *(Requires `JwtAuthGuard`)*
Returns `{ user }` for the authenticated session.

### `POST /api/v1/auth/logout`
Clears `firstlight_session` cookie.

---

## 3. Startpage Config & Cloud Sync *(Requires `JwtAuthGuard`)*

### `GET /api/v1/startpage`
Fetches the authenticated user's complete `StartpageSnapshot` (`config`, `workspaces` with nested `bookmarks` and `focusTasks`).

### `GET /api/v1/startpage/meta`
Lightweight single-row metadata check returning `{ revision: number, updatedAt: string | null }` so signed-in clients can detect remote edits on other devices without pulling the full payload on every new tab.

### `PUT /api/v1/startpage/sync`
Atomically persists the full startpage snapshot (`config`, `workspaces`, `bookmarks`, `focusTasks`) inside a single Prisma transaction, incrementing `revision`.

**Request Body (`SyncStartpageDto`)**
- `mood`: `'dawn' | 'daylight' | 'dusk' | 'midnight'`
- `autoCircadian`: `boolean`
- `fxPreset`: `'rays' | 'firefly' | 'constellation' | 'aurora'`
- `motionPaused`: `boolean`
- `motionAmplitude`: `number` (`30`–`150`)
- `blurPx`: `number` (`0`–`40`)
- `surfaceOpacity`: `number` (`35`–`95`)
- `searchEngine`: `'Google' | 'Perplexity' | 'GitHub' | 'DuckDuckGo'`
- `activeWorkspaceSlug`: `string`
- `scratchpad`: `string`
- `widgetVisibility`: `{ solar, tilt, focus, notes, eco, grain, weather, locale?, clockFormat?, showSeconds?, showQuickBangs?, openInNewTab?, weatherLocation?, customBangs? }`
- `workspaces`: `Array<{ slug, name, bookmarks[], focusTasks[] }>`

---

## 4. Weather Proxy (Public, Cached)

### `GET /api/v1/weather?lat=10.8231&lon=106.6297`
Proxies current temperature, WMO weather code/condition, and local daily `sunriseMinutes` / `sunsetMinutes` from Open-Meteo with a 15-minute in-memory TTL cache keyed by rounded coordinates (`0.1°`). Falls back gracefully if upstream is unavailable.
