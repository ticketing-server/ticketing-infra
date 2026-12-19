# 0001 — Use NATS JetStream

- **Status:** Proposed
- **Date:** 2026-12-19
- **Decision makers:** Ticketing Platform
- **Scope:** All event-driven microservices

## Context

Ticketing Platform uses a polyrepo architecture based on independent microservices.

The original implementation from the Microservices with Node JS and React course uses NATS Streaming for asynchronous communication.

NATS Streaming has been superseded by NATS JetStream. The project needs a modern messaging technology that can synchronize data between microservices without sharing their databases.

## Decision drivers

- Compatibility with Node.js 24 and ECMAScript Modules.
- Message persistence.
- Asynchronous communication.
- Event recovery.
- Durable consumers.
- Horizontal scalability.
- Compatibility with Docker and Kubernetes.
- Moderate operational complexity.

## Considered options

1. NATS Streaming.
2. NATS JetStream.
3. RabbitMQ.
4. Apache Kafka.

## Decision

Use NATS JetStream as the messaging infrastructure for Ticketing Platform.

The microservices will use the official NATS.js packages for Node.js and JetStream.

The infrastructure will be managed from ticketing-infra.

## Consequences

### Positive

- Persistence built into NATS Server.
- Support for event replay.
- Durable consumers.
- Control over acknowledgements and retries.
- Publication deduplication within a configurable window.
- Lower initial operational complexity.

### Negative

- An additional infrastructure dependency.
- Storage and consumer monitoring is required.
- Duplicate delivery is possible.
- Idempotent consumers must be implemented.
- Eventual consistency must be managed.

## Implementation guidelines

- Use durable pull consumers.
- Use persistent storage.
- Provision streams and consumers from ticketing-infra.
- Use explicit acknowledgements.
- Use stable, pinned dependency versions.
- Do not expose NATS publicly.

## Acceptance criteria

- [ ] NATS Server running through Docker.
- [ ] JetStream enabled.
- [ ] Persistent storage configured.
- [ ] NATS CLI available.
- [ ] Connection compatible with Node.js 24.
- [ ] Infrastructure ready for Kubernetes.

## Related ADRs

- ADR 0003 — Event Delivery Semantics.
- ADR 0004 — Transactional Outbox.
- ADR 0007 — Transactional Inbox.

## References

- https://docs.nats.io/concepts/jetstream
- https://github.com/nats-io/nats.js
- https://github.com/nats-io/k8s
