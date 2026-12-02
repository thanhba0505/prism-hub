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

## 2. Authentication & Central Gateway SSO

### `POST /api/v1/auth/sso/callback`
Exchanges a single-use Central Gateway OAuth2 authorization code + PKCE `code_verifier` (`S256`), upserts the local `users` shadow profile, auto-provisions default workspaces if new, and sets the `HttpOnly` `firstlight_session` JWT cookie.

**Request Body**
```json
{
  "code": "auth_code_from_gateway",
  "codeVerifier": "pkce_verifier_string",
  "redirectUri": "http://localhost:7100/auth/callback"
}
```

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
- `audioVolume`: `number` (`0`–`100`)
- `searchEngine`: `'Google' | 'Perplexity' | 'GitHub' | 'DuckDuckGo'`
- `zenIntention`: `string`
- `activeWorkspaceSlug`: `string`
- `scratchpad`: `string`
- `widgetVisibility`: `{ solar, tilt, capsule, focus, notes, eco, grain, weather }`
- `workspaces`: `Array<{ slug, name, bookmarks[], focusTasks[] }>`

---

## 4. Weather Proxy (Public, Cached)

### `GET /api/v1/weather?lat=10.8231&lon=106.6297`
Proxies current temperature and WMO weather condition from Open-Meteo with a 15-minute in-memory TTL cache keyed by rounded coordinates (`0.1°`). Falls back gracefully if upstream is unavailable.
