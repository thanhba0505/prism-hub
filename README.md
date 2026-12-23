<div align="center">

# Prism Hub

**Centralized engineering workspace, unified documentation, AI coding rulebook, and orchestration hub for the Prism ecosystem.**

[![License: MIT](https://img.shields.io/badge/License-MIT-6366f1?style=flat-square)](LICENSE)
[![Node v24](https://img.shields.io/badge/Node-v24.x-10b981?style=flat-square&logo=node.js)](https://nodejs.org)
[![pnpm 12.11.2](https://img.shields.io/badge/pnpm-12.11.2-f69220?style=flat-square&logo=pnpm)](https://pnpm.io)
[![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-0284c7?style=flat-square&logo=postgresql)](docker-compose.yml)

[📖 Documentation Index](docs/README.md) • [🤖 Unified AGENTS.md](AGENTS.md) • [📋 Contributing Guide](CONTRIBUTING.md)

</div>

---

## 🌌 Ecosystem Repositories (`services/`)

| Service             | Sub-Repository                                                                                               | Standard Ports (`Client / Server`) | Local DB (`127.0.0.1:5432`) | Live Production                                                                |
| :------------------ | :----------------------------------------------------------------------------------------------------------- | :--------------------------------: | :-------------------------- | :----------------------------------------------------------------------------- |
| **Central Gateway** | [`thanhba0505/central-gateway`](https://github.com/thanhba0505/central-gateway) (`services/central-gateway`) |          `5100` / `5101`           | `central_gateway`           | [central-gateway-client.vercel.app](https://central-gateway-client.vercel.app) |
| **Firstlight**      | [`thanhba0505/firstlight`](https://github.com/thanhba0505/firstlight) (`services/firstlight`)                |          `7100` / `7101`           | `firstlight`                | [firstlight-client.vercel.app](https://firstlight-client.vercel.app)           |

---

## 📦 Repository Architecture

```text
prism-hub/
├── AGENTS.md                   # Single unified AI coding rulebook (global + both service scopes)
├── CONTRIBUTING.md             # Trunk-based workflow, Conventional Commits, Definition of Done
├── Makefile                    # Color-coded orchestration CLI (global + <service>-* commands)
├── docker-compose.yml          # Shared PostgreSQL 16 container on 127.0.0.1:5432
├── docker/postgres/            # init-databases.sql creating central_gateway and firstlight
├── scripts/                    # Bootstrap, local-DB safety guardrails, status & multi-service runner
├── .agents/skills/             # Consolidated & namespaced AI skills across all services
├── docs/
│   ├── shared/                 # Architecture, dev cookbook, DB safety, CI/CD, testing, AI agents
│   ├── central-gateway/        # Central Gateway specs, API contracts & Slack Block Kit routing
│   └── firstlight/             # Firstlight Ambient Zen architecture, FX & local-first sync specs
└── services/                   # Git submodules tracking origin/develop of each sub-repository
    ├── central-gateway/
    └── firstlight/
```

---

## 🚀 Quick Start

```bash
# 1. Clone Prism Hub and bootstrap submodules, envs, Postgres, dependencies & local DBs:
git clone https://github.com/thanhba0505/prism-hub.git
cd prism-hub
make init

# 2. View color-grouped commands:
make help

# 3. Start everything (both clients + both servers):
make start
```

### Common Orchestration Commands

- **Global (All Services / Shared Infra)**:
  - `make status` — Inspect PostgreSQL status, submodule branches, dirty trees & live ports
  - `make db-up` / `make sync-db` — Ensure shared PostgreSQL 16 + sync Prisma schemas safely (blocked on remote/Neon URLs)
  - `make check` — Run `pnpm check` sequentially across both services
  - `make git-sync` — Pull latest `origin/develop` across clean submodules
  - `make stop` — Free dev ports `5100/5101`, `7100/7101`
- **Per-Service (`central-gateway-*` / `gateway-*`, `firstlight-*`)**:
  - `make central-gateway-start` (or `make gateway-start`) / `make gateway-sync-db` / `make gateway-check`
  - `make firstlight-start` / `make firstlight-sync-db` / `make firstlight-migrate` / `make firstlight-check`

---

## 📚 Documentation Index

Start at [docs/README.md](docs/README.md) for the complete index of shared platform standards and per-service technical documentation.

---

## 📄 License

Licensed under the [MIT License](LICENSE) © 2026 **thanhba0505**.
