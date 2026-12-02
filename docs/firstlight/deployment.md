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

## 2. Environment Variables

### Server (`services/firstlight/server/.env.local`)
| Variable | Description | Local Default |
| :--- | :--- | :--- |
| `PORT` | NestJS API port | `7101` |
| `DATABASE_URL` | PostgreSQL 16 connection string | `postgresql://postgres:postgres@127.0.0.1:5432/firstlight?schema=public` |
| `JWT_SECRET` | Signing secret for `firstlight_session` cookies | dev placeholder |
| `CORS_ORIGINS` | Comma-separated allowed browser origins | `http://localhost:7100` |
| `CENTRAL_GATEWAY_URL` | Central Gateway backend URL for PKCE token exchange | `http://localhost:5101` |
| `OAUTH_CLIENT_ID` | Registered OAuth2 client ID in Central Gateway | `firstlight-client` |

### Client (`services/firstlight/client/.env.local`)
| Variable | Description | Local Default |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Firstlight NestJS API base URL | `http://localhost:7101/api/v1` |
| `NEXT_PUBLIC_GATEWAY_URL` | Central Gateway frontend URL for SSO redirect | `http://localhost:5100` |
| `NEXT_PUBLIC_OAUTH_CLIENT_ID` | OAuth2 client ID for PKCE authorize request | `firstlight-client` |

---

## 3. Production Database Safety

- **Never** run manual Prisma migrations or seeds against remote Neon production databases from local machines.
- Production migrations execute exclusively inside automated Release builds (`v*.*.*`).
