# 0004 — Transactional Outbox

- **Status:** Proposed
- **Date:** 2026-12-19
- **Scope:** ticketing-tickets, ticketing-orders

## Context

Saving data in MongoDB and publishing events to NATS are independent operations.

If one operation succeeds and the other fails, the microservices can become inconsistent. This problem is known as dual writing.

## Considered options

1. Publish events directly after saving data.
2. Use distributed transactions.
3. Implement the Transactional Outbox.

## Decision

Implement the Transactional Outbox in each event-producing microservice.

The business change and its corresponding event will be stored in the same MongoDB transaction.

An Outbox Relay will subsequently publish pending events to NATS JetStream.

## Implementation guidelines

- Use MongoDB with transaction support.
- Maintain a local outbox_events collection.
- Use unique event identifiers.
- Implement leases to recover interrupted publications.
- Keep the same eventId across retries.
- Mark events as published only after the PubAck.
- Preserve publication order per aggregate.
- Do not automatically delete pending or failed events.
- Keep persistence outside ticketing-common.

## Consequences

### Positive

- Atomicity between business data and event records.
- Recovery from temporary broker unavailability.
- Reduced risk of event loss.

### Negative

- Additional storage.
- A publishing worker is required.
- Duplicate publications are possible.
- Eventual consistency.

## Acceptance criteria

- [ ] Business data and its event are stored atomically.
- [ ] Transaction failures do not produce partial data.
- [ ] Pending events survive restarts.
- [ ] The relay recovers interrupted publications.
- [ ] Logical ordering is preserved per aggregate.

## References

- https://www.mongodb.com/docs/manual/core/transactions/
- https://mongoosejs.com/docs/transactions.html
- https://microservices.io/patterns/data/transactional-outbox.html
