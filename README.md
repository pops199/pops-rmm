# PoPs RMM

A self-hosted, multi-tenant **Remote Monitoring & Management (RMM) + asset-management hub** for
an IT Manager / MSP to remotely inventory, manage, and asset-track every computer (and related
device) across multiple client companies — with strong tenant isolation and a security-first
architecture.

## Documents

- **[`PLAN.md`](PLAN.md)** — the authoritative build brief: architecture, data model, security
  rules (non-negotiable), and the phased build plan.
- **[`DEVICE_DATA_SPEC.md`](DEVICE_DATA_SPEC.md)** — the device data contract: exactly what the
  agent collects from a computer and how it maps to the General / Files / Details tabs.

## Architecture

| Component | Stack | Role |
|---|---|---|
| **Agent** (data plane) | Go (single signed static binary, Windows-first) | Installed on each managed PC; outbound-only WSS, cert-pinned; collects inventory, brokers file sessions. **Not containerized.** |
| **API / backend** | Node + TypeScript (Fastify) | Control plane: auth, multi-tenant data access over Postgres RLS, WSS relay broker, audit. |
| **Console** | React + TypeScript (Vite) | The browser UI; per-company branded, data-dense. |
| **Database** | PostgreSQL + Row-Level Security | Multi-tenant store; RLS as a hard isolation backstop. |
| **Packaging** | Docker + Docker Compose | The whole server stack runs with `docker compose up`. |

## Security first

Multi-tenant isolation is enforced server-side (app-layer **and** Postgres RLS); agents connect
outbound only and pin the server key; every privileged action is audited immutably; no arbitrary
remote shell in v1. See `PLAN.md` §10 — those rules are non-negotiable.

## Status

Early build. Start with **Phase 0** (Docker stack up → Postgres schema with RLS → console login
with optional 2FA + RBAC) per `PLAN.md` §11.

---
*Build assisted with [Claude Code](https://claude.com/claude-code).*
