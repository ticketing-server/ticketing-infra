# 0006 — Initial Data Synchronization

- **Status:** Proposed
- **Date:** 2026-12-19
- **Scope:** ticketing-tickets, ticketing-orders

## Context

Some tickets were created before the messaging infrastructure was introduced.

These records have no historical events stored in JetStream and must be synchronized with ticketing-orders' local collection.

## Considered options

1. Delete and recreate the tickets.
2. Copy data directly between databases.
3. Artificially generate TicketCreated events.
4. Publish snapshots of the current state.

## Decision

Implement a backfill process using TicketSnapshot events.

Each snapshot will represent a ticket's current state and retain its original version.

## Implementation guidelines

- Run the backfill from ticketing-tickets.
- Process records using a cursor or pagination.
- Publish snapshots through the Transactional Outbox.
- Preserve original identifiers and versions.
- Allow the process to be run repeatedly.
- Do not overwrite newer versions.
- Temporarily pause order creation during initial synchronization.
- Verify convergence before enabling purchase operations.
- Do not fabricate historical events.

## Consequences

### Positive

- Existing data is preserved.
- Synchronization without sharing databases.
- Projections can be rebuilt.

### Negative

- An additional administrative process is required.
- Concurrent events during synchronization must be managed.

## Acceptance criteria

- [ ] All existing tickets are available in orders.
- [ ] Identifiers and versions match.
- [ ] Rerunning the backfill does not create duplicates.
- [ ] Stale snapshots do not overwrite newer information.

## Related ADRs

- ADR 0004 — Transactional Outbox.
- ADR 0005 — Ticket Projection.
