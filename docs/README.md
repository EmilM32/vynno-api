# Vynno API Documentation

Planning and architecture docs for the **Vynno backend**. This repository implements the HTTP API, persistence, and authentication. The SvelteKit UI lives in a separate frontend repository ([`vynno`](https://github.com/EmilM32/vynno)).

Brand: say **VIN-oh**. Public name is Vynno.

## Contents

| Document | Purpose |
| --- | --- |
| [working-agreement.md](./working-agreement.md) | How we write PRD, ADRs, and plans |
| [prd.md](./prd.md) | Product requirements, goals, non-goals |
| [domain-model.md](./domain-model.md) | Entities, relationships, server-enforced rules |
| [api-contract.md](./api-contract.md) | REST + JSON DTO contract the SPA already speaks |
| [local-production.md](./local-production.md) | Daily driver on this machine (binary + Compose) |
| [roadmap.md](./roadmap.md) | What has shipped; what is later |
| [backlog.md](./backlog.md) | Deferred work |
| [adr/](./adr/) | Architecture Decision Records |
| [plans/](./plans/) | In-flight implementation plans (none currently) |

## Stack

| Layer | Choice | Reference |
| --- | --- | --- |
| Language / HTTP | Go + Gin | — |
| Persistence | PostgreSQL, goose, sqlc | [ADR-0009](./adr/0009-persistence.md) |
| Auth | HttpOnly session cookie + remember-me | [ADR-0008](./adr/0008-authentication.md) |
| Mail | SMTP via `Mailer` port; Mailpit locally | [local-production.md](./local-production.md#mail) |
| Avatars | BYTEA + public `/v1/avatars/:id` | [ADR-0010](./adr/0010-avatar-storage.md) |
| Host | Owner’s machine; binary + Compose Postgres | [local-production.md](./local-production.md) |
| Operator docs | OpenAPI from Gin routes; Swagger UI at `/swagger/` | [api-contract.md](./api-contract.md) |

Also decided: read-only MCP for one account ([ADR-0016](./adr/0016-readonly-mcp.md)), day totals ([ADR-0018](./adr/0018-day-totals.md)). Project/session rules and tenancy live in [domain-model.md](./domain-model.md); `/v1` wire details (pagination, activity types, account preferences) live in [api-contract.md](./api-contract.md).

Later work: [backlog.md](./backlog.md) / [roadmap.md](./roadmap.md).
