# Firstlight — Architecture & Local-First Sync Specification

**Firstlight** is the customizable **Ambient Zen** personal browser startpage of the **Prism Hub** ecosystem (`services/firstlight`, ports `7100` / `7101`, PostgreSQL database `firstlight`).

---

## 1. Core Design Goals

1. **Instant First Paint (`< 100ms`, Zero Loading Spinner)**:
   - A browser startpage opens dozens of times per day. Firstlight renders immediately from a versioned local snapshot (`localStorage` key `firstlight:state:v1` with safe in-memory fallback) before any network request completes.
   - Guest visitors can fully customize themes, workspaces, bookmarks, focus tasks, and scratchpad notes without signing in.
2. **Seamless Cloud Sync via Central Gateway SSO**:
   - Signing in through **Central Gateway** (`OAuth2 Authorization Code + PKCE S256`) upgrades the local snapshot into cloud-synced state stored in PostgreSQL (`StartpageConfig`, `Workspace`, `Bookmark`, `FocusTask`), keeping work laptops, personal machines, and multiple browsers effortlessly in sync.
3. **Calm Ambient Motion with Strict Performance Discipline**:
   - Features `HorizonLightField` (boosted inverse-parallax dawn orbs, concentric horizon arcs + cursor spotlight mask, floating Zen artifacts, and a 60fps 5-state Luminous Ray & Swarm `<canvas>` engine).
   - Automatically enters idle sleep (`cancelAnimationFrame`) when the pointer exits and particles settle, pauses immediately on tab blur / `visibilitychange` / header `Pause (M)` toggle, and respects `prefers-reduced-motion`.

---

## 2. System Topology

```mermaid
flowchart LR
  Browser["Browser Startpage<br/>Next.js 15 (:7100)"]
  Local["Local Snapshot Cache<br/>(Instant Render < 100ms)"]
  API["Firstlight API<br/>NestJS 10 (:7101 /api/v1)"]
  DB[("PostgreSQL 16<br/>firstlight")]
  GW["Central Gateway<br/>OAuth2 PKCE + S2S (:5101)"]
  Meteo["Open-Meteo API<br/>(Cached Weather)"]

  Browser <--> Local
  Browser <-->|JWT HttpOnly Cookie + Debounced Sync| API
  API <--> DB
  API <-->|PKCE Token Exchange| GW
  API -->|15m TTL Cache| Meteo
```

---

## 3. Data Model (`services/firstlight/server/prisma/schema.prisma`)

| Table | Purpose | Key Columns |
| :--- | :--- | :--- |
| `users` | Shadow IAM profile synced from Central Gateway | `id`, `username`, `email`, `role`, `avatarUrl`, `isActive` |
| `startpage_configs` | Per-user appearance, FX, and layout preferences | `userId` (unique), `schemaVersion`, `revision`, `mood`, `autoCircadian`, `fxPreset`, `motionPaused`, `motionAmplitude`, `blurPx`, `surfaceOpacity`, `audioVolume`, `searchEngine`, `zenIntention`, `activeWorkspaceSlug`, `scratchpad`, `widgetVisibility` (JSON) |
| `workspaces` | User bookmark/task spaces (`Dev`, `Work`, `Personal`, `Reading`) | `id`, `userId`, `slug`, `name`, `sortOrder` (`@@unique([userId, slug])`) |
| `bookmarks` | Speed Dial Dock & bookmark items per workspace | `id`, `workspaceId`, `label`, `glyph`, `url`, `accentHex`, `sortOrder` |
| `focus_tasks` | Daily focus items per workspace | `id`, `workspaceId`, `text`, `isDone`, `sortOrder` |

---

## 4. Sync & Conflict Strategy

- **Optimistic Revisioning (`revision` integer)**:
  - Each successful `PUT /api/v1/startpage/sync` increments `revision` atomically inside a Prisma transaction.
  - On first sign-in (`GET /api/v1/startpage`), if the user has no cloud record yet, the server auto-provisions default workspaces or accepts the client's local snapshot via `PUT /api/v1/startpage/sync`.
- **Portability**:
  - Full JSON export (`Export JSON`) and validated JSON import (`Import JSON`) allow users to back up or share setups even in Guest Mode.
