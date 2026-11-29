# outbox

A small Go demo of the **transactional outbox pattern**, using PostgreSQL as the
database and Redis Pub/Sub as the message broker.

The repo has two versions of the same "create an order, then emit an
`orders.created` event" flow, so you can compare the problem with the fix.

| Version | Approach | What can go wrong |
| --- | --- | --- |
| [`v1/`](v1/main.go) | Write the order to Postgres, then publish to Redis directly | The two steps are not atomic. If the process crashes or Redis is down after the insert, the order exists but no event is ever sent (a "dual write" problem). |
| [`v2/`](v2/main.go) | Write the order **and** an outbox row in one DB transaction; a relay publishes outbox rows to Redis | The event is only recorded if the order is committed. The relay retries until the publish succeeds, so delivery is at-least-once. |

## How v2 works

```
createOrder()                         relay() (every 1s)
┌──────────── one transaction ────────────┐   ┌───────────────── one transaction ─────────────────┐
│ INSERT INTO orders ...                  │   │ SELECT ... FROM outbox WHERE state = 'pending'    │
│ INSERT INTO outbox (topic, message) ... │   │   ORDER BY created_at LIMIT 1                     │
│ COMMIT                                  │   │   FOR UPDATE SKIP LOCKED                          │
└─────────────────────────────────────────┘   │ PUBLISH <topic> <message>   → Redis               │
                                              │ UPDATE outbox SET state = 'processed', ...        │
                                              │ COMMIT                                            │
                                              └───────────────────────────────────────────────────┘
```

- **`createOrder`** inserts into `orders` and `outbox` in the same transaction.
  Either both rows are saved or neither is.
- **`relay`** claims the oldest pending outbox row with `FOR UPDATE SKIP LOCKED`,
  so several relay instances can run at once without picking the same row. It
  publishes the message to Redis and marks the row `processed`.
- **`startRelay`** calls `relay` once a second. In the demo it runs as a
  goroutine in the same process; in a real system it could be its own service.

## Schema

[`schema.sql`](schema.sql) creates two tables:

- `orders`: `id`, `product`, `quantity`
- `outbox`: `id`, `topic`, `message` (jsonb), `state` (`pending` / `processed`),
  `created_at`, `processed_at`

Docker Compose loads it into Postgres automatically the first time the
container starts.

## Running it

Requirements: Go 1.26+ and Docker.

```sh
# 1. Start Postgres (port 5432) and Redis (port 6379)
docker compose up -d

# 2. In another terminal, watch the events arrive
docker compose exec redis redis-cli SUBSCRIBE orders.created

# 3. Run either version
go run ./v1
go run ./v2
```

Connection settings are hard-coded in both programs:
`postgres://postgres:postgres@localhost:5432/postgres` and `localhost:6379`.

To inspect the outbox after running v2:

```sh
docker compose exec postgres psql -U postgres -c "SELECT id, topic, state, created_at, processed_at FROM outbox;"
```

To start over with empty tables, run `docker compose down -v`. The schema
script only runs on a fresh volume.

## Limitations

This is a teaching demo, not production code:

- **Duplicates are possible.** The relay publishes before it commits the
  `processed` update. If the commit fails after a successful publish, the
  message is sent again on the next tick. Consumers should be idempotent (for
  example, de-duplicate by `order_id`).
- **Redis Pub/Sub does not store messages.** If no subscriber is connected when
  the relay publishes, the event is lost even though the outbox row is marked
  `processed`. A durable broker (Redis Streams, Kafka, RabbitMQ, and so on)
  would close this gap.
- **One message per tick.** The relay handles a single row per second, which is
  fine for a demo but slow under load. Batching or looping until the outbox is
  empty would help.
- **No cleanup.** Processed outbox rows are never deleted.
- In `v2/main.go`, `time.Sleep(5)` between the two orders sleeps for 5
  nanoseconds, not 5 seconds, so both orders are created almost at once.
