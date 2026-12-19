# Architecture Decision Records

This directory contains the cross-cutting architectural decisions for Ticketing Platform.

## ADR Index

| ID | Decision | Status |
|---|---|---|
| 0001 | [Use NATS JetStream](0001-use-nats-jetstream.md) | Proposed |
| 0002 | [Event Contracts](0002-event-contacts.md) | Proposed |
| 0003 | [Event Delivery Semantics](0003-event-delivery-sematics.md) | Proposed |
| 0004 | [Transactional Outbox](0004-transactional-outbox.md) | Proposed |
| 0005 | [Ticket Projection](0005-ticket-projection.md) | Proposed |
| 0006 | [Initial Data Synchronization](0006-initial-data-synchronization.md) | Proposed |
| 0007 | [Transactional Inbox](0007-transactional-inbox.md) | Proposed |

## Conventions

- Use sequential four-digit numeric identifiers.
- Use kebab-case file names.
- Create new ADRs from `template.md`.
- Document alternatives and consequences.
- Do not delete historical decisions.
- Reference superseded decisions.
- Update this index when adding an ADR.

## References

- https://adr.github.io/
- https://adr.github.io/madr/
