# 0005 — Ticket Projection

- **Status:** Proposed
- **Date:** 2026-12-19
- **Scope:** ticketing-tickets, ticketing-orders

## Context

ticketing-orders needs ticket information to create orders, but must not access the ticketing-tickets database directly.

## Considered options

1. Query the tickets database directly.
2. Make synchronous HTTP requests.
3. Maintain a local projection through events.

## Decision

Maintain a local ticket projection in ticketing-orders.

ticketing-tickets will be the source of truth for descriptive data and the current ticket price.

ticketing-orders will be the source of truth for orders and will retain the agreed price at the time each order is created.

## Implementation guidelines

- Consume TicketCreated, TicketUpdated, and TicketSnapshot.
- Retain the original ticket identifier.
- Store prices in cents.
- Retain the original entity version.
- Apply updates through atomic operations.
- Ignore compatible stale events.
- Detect version gaps.
- Detect conflicting data for the same version.
- Do not change the historical price of existing orders.

## Consequences

### Positive

- Microservice independence.
- Local queries.
- Reduced dependence on synchronous requests.

### Negative

- Controlled data duplication.
- Eventual consistency.
- Synchronization and reconciliation are required.

## Acceptance criteria

- [ ] New tickets appear in orders.
- [ ] Identifiers match.
- [ ] Versions are synchronized correctly.
- [ ] Stale events do not overwrite newer data.
- [ ] Orders retain their historical price.

## Related ADRs

- ADR 0002 — Event Contracts.
- ADR 0006 — Initial Data Synchronization.
- ADR 0007 — Transactional Inbox.
