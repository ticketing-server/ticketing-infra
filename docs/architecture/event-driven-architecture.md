# Event-Driven Architecture

## Overview

Ticketing Platform uses an architecture of independent microservices that exchange events through NATS JetStream.

Each microservice owns its data and maintains its own database.

## Technology stack

- Node.js 24 LTS.
- TypeScript.
- Express 5.
- MongoDB.
- Mongoose.
- Zod.
- NATS JetStream.
- Docker.
- Kubernetes.
- GitHub Packages.

## Messaging topology

### Streams

| Stream | Subjects |
|---|---|
| TICKETS | ticketing.tickets.> |
| ORDERS | ticketing.orders.> |
| DEAD_LETTER | ticketing.dlq.> |

### Event catalog

| Event | Producer | Consumer |
|---|---|---|
| TicketCreated | tickets | orders |
| TicketUpdated | tickets | orders |
| TicketSnapshot | tickets | orders |
| OrderCreated | orders | tickets |
| OrderCancelled | orders | tickets |

### Durable consumers

| Consumer | Stream |
|---|---|
| orders-ticket-projection | TICKETS |
| tickets-order-reservation | ORDERS |

## Reliability patterns

- Transactional Outbox.
- Transactional Inbox.
- Idempotent Consumer.
- Optimistic Concurrency Control.
- Explicit Acknowledgements.
- Exponential Backoff.
- Dead Letter Queue.

## Consistency model

The system uses eventual consistency between microservices and local transactions to protect persistence operations.

Distributed transactions and shared databases are not used.

## Known limitations

Asynchronous ticket reservations introduce inconsistency windows between order creation and reservation application.

Before introducing real payments, a Saga for confirming and rejecting reservations should be evaluated.

## Architecture decisions

See the decision index in [Architecture Decision Records](../adr/README.md).
