# 0003 — Event Delivery Semantics

- **Status:** Proposed
- **Date:** 2026-12-19
- **Scope:** All event-driven microservices

## Context

Distributed systems can experience disconnections, transient errors, duplicate deliveries, and failures during message processing.

## Considered options

1. At-most-once delivery.
2. At-least-once delivery.
3. Exactly-once processing as a global distributed guarantee.

## Decision

Use at-least-once delivery together with idempotent consumers.

Publishers must wait for JetStream's storage acknowledgement.

Consumers must acknowledge messages only after successfully completing their persistence operations.

## Implementation guidelines

- Use durable pull consumers.
- Use explicit acknowledgements.
- Use eventId as the deduplication identifier.
- Implement retries with exponential backoff and jitter.
- Classify transient and permanent errors.
- Implement a Dead Letter Queue and recovery mechanisms.
- Monitor pending events and redeliveries.
- Do not assume global ordering across streams.
- Control logical ordering through entity versions.

## Consequences

### Positive

- Greater fault tolerance.
- Recovery of pending messages.
- Reliable processing.

### Negative

- Duplicate deliveries are possible.
- Greater consumer complexity.
- Inconsistencies may need to be reconciled.

## Acceptance criteria

- [ ] Messages are not acknowledged before the commit.
- [ ] Duplicate messages do not produce additional effects.
- [ ] Transient errors are retried.
- [ ] Permanent errors can be isolated and diagnosed.

## References

- https://docs.nats.io/concepts/jetstream
- https://docs.nats.io/nats-concepts/jetstream/consumers
