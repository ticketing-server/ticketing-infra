# 0002 — Event Contracts

- **Status:** Proposed
- **Date:** 2026-12-19
- **Scope:** ticketing-common and event-driven microservices

## Context

Microservices need to exchange events through consistent contracts that are independent of their persistence models and HTTP responses.

## Considered options

1. Independent contracts in each microservice.
2. Shared contracts through ticketing-common.
3. An external Schema Registry.

## Decision

Initially centralize event contracts in @ticketing-server/common.

Use TypeScript for static typing and Zod for runtime validation.

Serialize messages as UTF-8 JSON.

## Implementation guidelines

Each event will include:

- eventId.
- subject.
- schemaVersion.
- occurredAt.
- producer.
- optional correlationId.
- optional causationId.
- data.

Subjects will follow this convention:

`ticketing.<domain>.<event>.v<schema-version>`

The contract version will start at 1.

The entity version will start at 0 and will be independent of the contract version.

Prices will be represented as integers in cents.

The initial contracts will be:

- TicketCreated.
- TicketUpdated.
- TicketSnapshot.
- OrderCreated.
- OrderCancelled.

Breaking changes will require a new contract version.

## Consequences

### Positive

- Consistency between producers and consumers.
- Runtime message validation.
- Explicit contract evolution.
- Reduced duplication.

### Negative

- Coupling to a shared library.
- Versions and deployments must be coordinated.

## Acceptance criteria

- [ ] Typed contracts.
- [ ] Validation through Zod.
- [ ] Versioned subjects.
- [ ] Published through GitHub Packages.
- [ ] ESM compatibility.

## References

- https://zod.dev/
- https://semver.org/
- https://docs.nats.io/nats-concepts/subjects
