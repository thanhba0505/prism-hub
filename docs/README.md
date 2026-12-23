# Prism Hub Documentation Index

Centralized architectural specifications, operational playbooks, and engineering standards for the **Prism Hub** ecosystem (**Central Gateway** and **Firstlight**).

---

## 1. Shared Ecosystem Guides (`docs/shared/`)

| Guide                                                             | Summary                                                                                                          |
| :---------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| [Ecosystem Architecture & Security](shared/architecture.md)       | Service topology, standard port table, S2S HMAC-SHA256 & AES-256-GCM Vault, and OAuth2 PKCE IAM sync.            |
| [Local Development & Makefile Guide](shared/development.md)       | Workspace initialization (`make init`), colored grouped Makefile commands, dev server rules (`pnpm dev` only).   |
| [Database & Neon Safety Protocol](shared/database.md)             | Shared PostgreSQL 16 (`127.0.0.1:5432`), local guardrails (`check-local-db.sh`), Neon production migration bans. |
| [CI/CD & Automated Releases](shared/ci-cd-and-deployment.md)      | Parallel CI jobs, Release Drafter, Vercel Deploy Hooks, live GitHub Deployments, and Slack routing.              |
| [Testing & Code Quality Standards](shared/testing-and-quality.md) | Strict Zero-`any` TypeScript, ESLint zero-warning policy, lean core-only testing, and React state discipline.    |
| [Web Push Notification Spec (v1)](shared/web-push.md)             | Per-app VAPID Web Push payload v1, `push_subscriptions` schema, `/api/v1/push/*` API, Service Worker, & backlog. |
| [AI Agents & Skills Architecture](shared/ai-agents.md)            | Unified `AGENTS.md`, namespaced `.agents/skills/` catalog, and Continuous Knowledge Persistence rules.           |

---

## 2. Service Documentation

### Central Gateway (`services/central-gateway`)

- [Architecture & Notification Broker](central-gateway/architecture.md)
- [REST API Reference (Notifications & OAuth2/IAM)](central-gateway/api-reference.md)
- [Slack App Setup & Block Kit Routing](central-gateway/slack-integration.md)
- [Deployment Architecture & Verification](central-gateway/deployment.md)

### Firstlight (`services/firstlight`)

- [Architecture & Local-First Sync Specification](firstlight/architecture.md)
- [REST API Reference](firstlight/api-reference.md)
- [Frontend Engineering & Ambient Zen Standards](firstlight/frontend.md)
- [Deployment Architecture & Operations](firstlight/deployment.md)

---

## 3. Repository Root Standards

- [Unified AI Coding Rules (`AGENTS.md`)](../AGENTS.md)
- [Contributing & Trunk-Based Git Workflow (`CONTRIBUTING.md`)](../CONTRIBUTING.md)
