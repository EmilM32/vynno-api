# Architecture Decision Records

Lightweight ADRs for the Vynno **API** repository.

An ADR earns a file only when it passes all three gates: **hard to reverse**, **surprising without context**, and a **real trade-off**. Most changes should write zero ADRs. Superseded or obsolete ADRs are deleted rather than kept as stubs (history lives in `git log`).

| ADR | Title | Status |
| --- | --- | --- |
| [0008](./0008-authentication.md) | Authentication | Accepted |
| [0009](./0009-persistence.md) | Persistence | Accepted |
| [0010](./0010-avatar-storage.md) | Avatar storage | Accepted |
| [0016](./0016-readonly-mcp.md) | Read-only MCP for one account | Accepted |
| [0018](./0018-day-totals.md) | Day totals endpoint | Accepted |

## Format

Each ADR captures: context, decision, consequences, alternatives. New decisions get the next number (`0019-…`). Template: [TEMPLATE.md](./TEMPLATE.md). Process: [../working-agreement.md](../working-agreement.md).
