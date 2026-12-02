# Firstlight — Deployment & Operations

Follows the unified Prism Hub deployment architecture (`docs/shared/ci-cd-and-deployment.md` and `docs/shared/database.md`).

---

## 1. Local Development

From the `prism-hub` root:

```bash
make firstlight-install
make firstlight-sync-db
make firstlight-start
```

- **Client:** `http://localhost:7100`
- **Server:** `http://localhost:7101/api/v1` (Swagger: `http://localhost:7101/api/docs`)
- **Database:** `postgresql://postgres:postgres@127.0.0.1:5432/firstlight`

---

## 2. Production Infrastructure

| Resource | Identifier / Endpoint | Notes |
| :--- | :--- | :--- |
| **Neon PostgreSQL 18** | Project `firstlight` (`lucky-brook-23169478`, `aws-us-west-2`, org `org-wispy-frog-53984234`) | Pooled `DATABASE_URL` + Direct `DIRECT_URL` stored as Vercel secrets |
| **Vercel Client** | `firstlight-client` (`https://firstlight-client.vercel.app`) | Root: `client`, Framework: Next.js, Node `24.x`, Health: `/health` |
| **Vercel Server** | `firstlight-server` (`https://firstlight-server.vercel.app`) | Root: `server`, Framework: NestJS (`server/api/index.ts`), Node `24.x`, Health: `/api/v1/health` |
| **GitHub Actions** | `ci.yml`, `deploy.yml`, `release-drafter.yml`, `git-activity.yml` | Official Releases (`v*.*.*`) merge `develop -> main`, bump versions, trigger Vercel Deploy Hooks, and verify live `/health` |

---

## 3. Environment Variables

### Server (`services/firstlight/server/.env.local` & Vercel `firstlight-server`)
| Variable | Description | Local Default |
| :--- | :--- | :--- |
| `PORT` | NestJS API port | `7101` |
| `DATABASE_URL` | Pooled PostgreSQL connection string | `postgresql://postgres:postgres@127.0.0.1:5432/firstlight?schema=public` |
| `DIRECT_URL` | Direct PostgreSQL connection string for Prisma migrations | `postgresql://postgres:postgres@127.0.0.1:5432/firstlight?schema=public` |
| `JWT_SECRET` | 256-bit signing secret for `firstlight_session` cookies | dev placeholder |
| `CORS_ORIGINS` | Comma-separated allowed browser origins | `http://localhost:7100` |
| `CENTRAL_GATEWAY_API_URL` | Central Gateway backend URL for PKCE token exchange | `http://localhost:5101` |
| `CENTRAL_GATEWAY_CLIENT_ID` | Registered OAuth2 client ID in Central Gateway | `firstlight` |

### Client (`services/firstlight/client/.env.local` & Vercel `firstlight-client`)
| Variable | Description | Local Default |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Firstlight NestJS API base URL | `http://localhost:7101/api/v1` |
| `NEXT_PUBLIC_GATEWAY_URL` | Central Gateway frontend URL for SSO redirect | `http://localhost:5100` |
| `NEXT_PUBLIC_GATEWAY_CLIENT_ID` | OAuth2 client ID for PKCE authorize request | `firstlight` |
| `NEXT_PUBLIC_WONDERLAB_URL` | Wonderlab web URL for Ecosystem card | `http://localhost:4100` |
| `NEXT_PUBLIC_GITPULSE_URL` | Git Pulse web URL for Ecosystem card | `http://localhost:6100` |

### GitHub Repository Secrets (`thanhba0505/firstlight`)
- `GATEWAY_URL`: `https://central-gateway-server.vercel.app/api/v1`
- `GATEWAY_SECRET_KEY`: Shared Central Gateway notification bearer secret (for `#ci-cd`, `#deployments`, `#git-activity`)
- `VERCEL_SERVER_DEPLOY_HOOK`: Vercel Deploy Hook URL for `firstlight-server` (`main`)
- `VERCEL_CLIENT_DEPLOY_HOOK`: Vercel Deploy Hook URL for `firstlight-client` (`main`)

---

## 4. Production Database Safety

- **Never** run manual Prisma migrations or seeds against remote Neon production databases from local machines.
- Production migrations execute exclusively inside automated Release builds (`v*.*.*`).
