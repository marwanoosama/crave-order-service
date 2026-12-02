# Crave Order Service

Owns order state, online (Kashier) and cash payments, delivery assignment, restaurant
finance and live updates. PostgreSQL is the authority for orders and money; Redis holds
short-lived coordination — never the decisions.

**Stack:** Node.js · TypeScript · Express · PostgreSQL · Redis · RabbitMQ · Socket.IO

## System design

```mermaid
flowchart LR
    Clients["customer · restaurant · agent · admin apps"]
    API["order-service :4000"]
    WS["Socket.IO at /ws"]
    Core["core-service"]
    Kashier["Kashier"]
    MQ{{"RabbitMQ<br/>core.events in · order.events out"}}
    Redis[("Redis<br/>geo presence · offers · dedupe<br/>caches · socket fan-out")]
    PG[("PostgreSQL<br/>per region: eg · ksa<br/>hot + archive clusters")]

    Clients -->|JWT · HTTP| API
    Clients -->|JWT · WebSocket| WS
    API --> PG
    API --> Redis
    WS --> Redis
    API <-->|"API key · prices, address,<br/>stock, permissions"| Core
    API <-->|payment session| Kashier
    Kashier -->|HMAC-signed webhook| API
    MQ -->|catalog + RBAC refresh| API
    API -->|domain change + outbox row, one tx| MQ
```

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending_payment: online order
    [*] --> placed: COD order
    pending_payment --> placed: Kashier webhook (HMAC-verified)
    pending_payment --> cancelled: unpaid 15 min sweep
    placed --> accepted: restaurant
    placed --> rejected: restaurant
    placed --> cancelled: customer ≤60s · restaurant · admin
    accepted --> preparing: restaurant
    preparing --> ready: restaurant
    ready --> assigned: assignment worker
    assigned --> picked: assigned agent
    picked --> delivered: assigned agent
    accepted --> cancelled
    preparing --> cancelled
    ready --> cancelled: restaurant · admin
    delivered --> [*]
    rejected --> [*]
    cancelled --> [*]
```

`assigned` and `delivered` are not writable through the public status endpoint — the
assignment and settlement paths write them. Every accepted transition stamps its
`<verb>_at` column, writes its outbox event in the same transaction, and publishes
`order.status_changed` to customer and branch rooms after commit.

## Delivery assignment — the race

Redis arbitrates the first accept; a conditional PostgreSQL update makes the database the
final authority. Only one agent can own a still-ready order.

```mermaid
sequenceDiagram
    participant W as assignment worker
    participant DB as regional PostgreSQL
    participant R as Redis
    participant WS as Socket.IO
    actor A as delivery agent
    participant API as order API

    W->>DB: read ready + unassigned batch (per region tick)
    W->>R: GEOSEARCH near branch · filter stale/busy agents
    W->>R: store offer with TTL (SET NX)
    W->>WS: task.offered to candidate rooms
    A->>API: accept order
    API->>R: claim order (SET NX)
    API->>DB: UPDATE only if still ready and unassigned
    DB-->>API: commit winning agent
    API->>R: mark agent busy · clear offer
    API->>WS: task.assigned to winner · offer.cancelled to losers
    API->>WS: order.status_changed to customer and branch
```

Rejections and expired offers re-offer on later ticks; past the attempt limit an
`assignment.exhausted` alert reaches admins and the order stays ready. Admins can
force-assign directly.

## Settlement — one transaction on `delivered`

COD collection, commission (branch bps), service- and delivery-fee adjustments,
restaurant balance `+= subtotal − commission`, agent earning (unique per delivery →
idempotent), order status and the `order.delivered` outbox row all commit together —
or not at all. Redis and WebSocket effects happen only after commit.

## Sharding, partitioning, snapshots

- `X-Region` (or `region` query fallback) selects a regional PostgreSQL database —
  currently `eg` and `ksa`, each with hot and archive clusters.
- Inside each database, `orders` is range-partitioned monthly by `created_at`;
  `npm run partitions:create` maintains the next 12 months (schedule monthly).
- Money is integer minor units + currency. Items, address text, branch coordinates and
  prices are snapshotted at placement, so later catalog or address edits never rewrite
  order history.

## Messaging and idempotency

- Inbound `core.events`: manual acks, Redis `SET NX` event-ID dedupe (24 h), dead-letter
  queue.
- Outbound: domain change and `order.events` row commit together; the worker drains each
  regional outbox with `FOR UPDATE SKIP LOCKED` and broker confirmations. Analytics
  consumes `order.placed` from here.
- The generic `Idempotency-Key` middleware caches responses in Redis for 24 h; payment
  webhooks and ledger rows additionally use database uniqueness.
- WebSocket delivery is not a durable log — `GET /api/orders/:publicId` is the recovery
  path after reconnect.

## Run

```bash
cd backend
npm ci
cp .env.example .env   # regions + regional DBs, Redis, RabbitMQ, core URL + API key, KASHIER_*
docker compose up -d postgres redis rabbitmq   # postgres :5433 · redis :6380 · rabbit :5673
npm run migrate:all        # hot + archive for every region
npm run partitions:create
npm run dev       # API on :4000, Socket.IO at /ws
npm run worker    # assignment ticks · core.events consumer · outbox drain
```

## Docs

[System design](docs/system-design.md) · [API contracts](docs/api-contracts.md) ·
[Database design](docs/database-design.md) ·
[Business logic](docs/business-logic/orders.md) — payments, deliveries, agents, RBAC and
restaurant finance live alongside it ·
[Order lifecycle (platform)](https://github.com/marwanoosama/crave-platform/blob/master/docs/order-lifecycle.md)
