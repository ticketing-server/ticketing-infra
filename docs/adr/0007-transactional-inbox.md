# 0007 — Transactional Inbox

- **Status:** Proposed
- **Date:** 2026-12-19
- **Scope:** All event-consuming microservices

## Context

JetStream uses a delivery strategy that can result in the same event being received multiple times.

A consumer can also complete an operation in MongoDB and fail before acknowledging the message.

## Considered options

1. Rely exclusively on broker deduplication.
2. Track duplicates using local memory.
3. Use a Transactional Inbox.

## Decision

Implement a Transactional Inbox to persistently record processed events.

The event record and its business effects will be stored within the same MongoDB transaction.

## Implementation guidelines

- Maintain a local inbox_events collection.
- Create a unique compound index on consumerName and eventId.
- Perform processing and recording within a transaction.
- Acknowledge the message after the commit.
- Handle concurrent duplicate-key conflicts.
- Verify that the previous processing completed successfully.
- Maintain additional version controls.
- Coordinate any Inbox deletion policy with the replay strategy.

## Consequences

### Positive

- Idempotent processing.
- Safe recovery from redeliveries.
- Reduced risk of duplicate effects.

### Negative

- Additional storage.
- Greater transactional complexity.
- Record retention must be managed.

## Acceptance criteria

- [ ] A duplicate event does not produce additional effects.
- [ ] The Inbox record and effects are stored atomically.
- [ ] A failure before the commit allows the event to be reprocessed.
- [ ] A failure after the commit does not duplicate effects.

## Related ADRs

- ADR 0003 — Event Delivery Semantics.
- ADR 0004 — Transactional Outbox.

## References

- https://mongoosejs.com/docs/transactions.html
- https://microservices.io/patterns/communication-style/idempotent-consumer.html
