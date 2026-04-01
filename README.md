# Testmesh

**Distributed Load Testing Platform** — Generate realistic API traffic at scale from multiple regions simultaneously, with live P50/P95/P99 metrics streamed to your browser as it happens.

---

## The Problem

Your laptop can physically send ~500 req/s at best. That's not enough to realistically test an API that will face 10,000 concurrent users on launch day.

**Testmesh solves this by distributing the load across multiple independent Shooter Agents** — each assigned a fraction of the total RPS — all firing simultaneously while a central aggregator collects and reports what they find, in real time.

---

## Architecture

![Testmesh Architecture](./docs/assets/image.png)

> _Original design sketch:_
> ![Design Sketch](./docs/assets/sketch.png)

---

## How It Works

```
You write a test config (target URL, RPS, duration, regions)
        │
        ▼
API validates & saves it to Postgres, enqueues job in BullMQ
        │
        ▼
Orchestrator shards RPS across N Shooter Agents
  (broadcast via Redis Pub/Sub — all agents start simultaneously)
        │
        ▼
Shooter Agents fire HTTP requests using:
  • Token Bucket (exact rate control)
  • undici.Pool (connection reuse)
  • worker_threads (CPU parallelism)
        │
        ▼
Raw latency samples stream to Redis Streams
        │
        ▼
Metrics Aggregator computes P50 / P95 / P99
  (via HDR Histogram — O(1) insert, O(1) read)
        │
        ▼
Results flush to ClickHouse every 2 seconds
        │
        ▼
Your browser receives live updates via SSE
  (Server-Sent Events — plain HTTP, auto-reconnects)
```

---

## Services

| Service           | Directory            | Role                                     |
| ----------------- | -------------------- | ---------------------------------------- |
| **API**           | `apps/api`           | Config intake, SSE live stream, auth     |
| **Orchestrator**  | `apps/orchestrator`  | Shard RPS, broadcast start via Pub/Sub   |
| **Shooter Agent** | `apps/shooter-agent` | Fire HTTP requests at exact RPS          |
| **Aggregator**    | `apps/aggregator`    | Compute percentiles, write to ClickHouse |
| **Dashboard**     | `apps/web`           | Live chart — P50/P95/P99 over time       |

---

## Tech Stack

| Layer          | Technology                 |
| -------------- | -------------------------- |
| Language       | TypeScript + Node.js       |
| Monorepo       | Turborepo + Bun            |
| HTTP client    | `undici` (connection pool) |
| Parallelism    | `worker_threads`           |
| Rate control   | Token Bucket algorithm     |
| Queue          | BullMQ (Redis-backed)      |
| Broadcast      | Redis Pub/Sub              |
| Data pipeline  | Redis Streams              |
| Percentiles    | `hdr-histogram-js`         |
| Metadata DB    | Postgres + Prisma          |
| Metrics DB     | ClickHouse                 |
| Browser stream | SSE (plain Express)        |
| Config parsing | `js-yaml` + `zod`          |
| Containers     | Docker + Docker Compose    |

---

## Quick Start

```bash
# 1. Install dependencies
bun install

# 2. Start infrastructure
docker compose up -d redis postgres clickhouse

# 3. Setup databases
cd packages/db && bunx prisma migrate dev
bun run packages/clickhouse/scripts/setup.ts

# 4. Start all services
bun turbo dev

# 5. Submit a test
curl -X POST http://localhost:3001/tests \
  -H "Content-Type: application/json" \
  -d '{"target":"https://httpbin.org/get","rps":500,"duration":"30s","regions":["local"]}'

# 6. Open the dashboard
open http://localhost:3000
```

---

## Documentation

| Doc                                               | Description                                          |
| ------------------------------------------------- | ---------------------------------------------------- |
| [Overview](./docs/01-overview.md)                 | Problem statement and what Testmesh does             |
| [Architecture](./docs/02-architecture.md)         | System design, component map, design decisions       |
| [Components](./docs/03-components.md)             | Deep-dive into each service with code examples       |
| [Data Flow](./docs/04-data-flow.md)               | Step-by-step request lifecycle end to end            |
| [Tech Stack](./docs/05-tech-stack.md)             | Libraries and why each was chosen                    |
| [Key Concepts](./docs/06-key-concepts.md)         | Token bucket, HDR histogram, SSE, Pub/Sub vs Streams |
| [Local Development](./docs/07-local-dev.md)       | Docker setup, env vars, dev commands                 |
| [Learning Roadmap](./docs/08-learning-roadmap.md) | 4-week plan to learn everything needed to build this |

---

## Key Design Decisions

**Why Pub/Sub for the start signal?**  
All agents must receive the start signal at the same instant. A queue delivers to one consumer; Pub/Sub broadcasts to all simultaneously.

**Why Redis Streams for latency samples?**  
If the aggregator lags, Pub/Sub would drop samples. Streams persist them until acknowledged.

**Why SSE instead of WebSockets for the dashboard?**  
The browser only needs server → browser data. SSE is simpler, works over plain HTTP/2, and auto-reconnects for free via `EventSource`.

**Why ClickHouse instead of Postgres for metrics?**  
At 10k req/s you produce millions of metric rows per test. ClickHouse is columnar — appends are fast, time-range queries are fast, and storage is 10× compressed.

**Why Token Bucket for rate control?**  
`setInterval` drifts. A token bucket is deterministic — it guarantees exactly N requests per second regardless of how long each request takes.
