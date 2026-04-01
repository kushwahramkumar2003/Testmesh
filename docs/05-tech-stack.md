# Tech Stack — Why Each Technology Was Chosen

## Runtime & Language

### TypeScript + Node.js
- **Why:** You already know it. The I/O-heavy nature of HTTP request generation is well-suited to Node's event loop when combined with `worker_threads` for CPU parallelism.
- **Monorepo:** Turborepo — `turbo run dev` starts all services simultaneously with correct dependency order.

---

## HTTP Layer

### `undici` — Fast HTTP Client (Shooter Agent)
- **Why not axios/fetch?** Both are serial by default (one pending request at a time).
- `undici.Pool` manages a configurable connection pool — e.g., 50 persistent connections to the target, all used concurrently.
- It's the same client Node's built-in `fetch` uses internally — it's fast by design.

```typescript
import { Pool } from 'undici';

const pool = new Pool('https://api.xyz.com', {
  connections: 50,          // 50 concurrent sockets
  pipelining: 0,            // no HTTP pipelining (safer for most APIs)
});

// Each request is non-blocking — dispatched to the pool
const { statusCode } = await pool.request({
  path: '/checkout',
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: '{"cart_id":"abc"}',
});
```

---

## Parallelism

### `worker_threads` — CPU Parallelism (Shooter Agent)
- **Why:** A single async event loop can handle maybe 1,000 req/s before CPU becomes the bottleneck. Multiple threads each run their own event loop.
- Threads communicate via `postMessage` — latency samples flow back to the main thread for batching before `XADD`.
- Each thread gets `assignedRps / threadCount` and its own Token Bucket.

### Token Bucket — Rate Control
- **Why not `setInterval`?** `setInterval(fn, 1)` does not give you 1000 calls/second. Timers in Node drift.
- Token bucket: deterministic, drift-free, works correctly across thread sleep/wake cycles.
- Reference: [Wikipedia — Token Bucket](https://en.wikipedia.org/wiki/Token_bucket)

---

## Queue & Pub/Sub

### BullMQ — Job Queue (API → Orchestrator)
- **Why:** Durable, Redis-backed. Jobs survive API restarts. Built-in retry, delayed jobs, and repeatable jobs (for scheduled tests).
- The API just does `queue.add('run-test', { testRunId })` — that's it.

### Redis Pub/Sub — Broadcast (Orchestrator → Agents)
- **Why Pub/Sub here?** All agents must receive the start signal at the same instant. Pub/Sub delivers to all subscribers simultaneously.
- Alternative (Redis Streams) doesn't fit here — you don't want each agent picking one message from a queue; you want all of them to get the same message.

### Redis Streams — Raw Sample Buffer (Agents → Aggregator)
- **Why not Pub/Sub here?** The aggregator might lag. Pub/Sub drops messages if the consumer is slow. Streams are persistent — messages wait until acknowledged.
- `XREADGROUP` with consumer groups = at-least-once delivery + parallel consumption if you scale the aggregator.

---

## Databases

### Postgres + Prisma — Metadata
- **Why:** Relational data — test runs, users, configs, status transitions. You already know Prisma from previous projects.
- Volume is low — one row per test, updated a handful of times.

### ClickHouse — Time-Series Metrics
- **Why not Postgres?** At 10k req/s, you produce ~5 metric rows/second. That's 1.5M rows in 5 minutes per test. Postgres starts struggling at that volume for range queries.
- ClickHouse is columnar — appends are fast, time-range scans are fast, storage is compressed 10×.
- You already used ClickHouse in your uptime monitor project (`@repo/clickhouse`).

---

## Streaming to Browser

### SSE (Server-Sent Events) via plain Express
- **Why not WebSocket?** The dashboard only needs **server → browser** data. SSE is simpler, works over plain HTTP/2, auto-reconnects via `EventSource` in the browser, and needs zero extra libraries.
- WebSocket is bidirectional — overkill for a live chart.

```typescript
// Server:
res.setHeader('Content-Type', 'text/event-stream');
res.write(`data: ${JSON.stringify(metrics)}\n\n`);

// Browser:
const es = new EventSource('/tests/abc-123/stream');
es.onmessage = e => chart.update(JSON.parse(e.data));
```

---

## Percentile Math

### `hdr-histogram-js` — P50/P95/P99 Computation
- **Why not just sort and index?** 10k req/s × 120 seconds = 1.2M samples to sort per flush. Too slow, too much memory.
- HDR Histogram records in O(1), reads any percentile in O(1), uses fixed memory (~1–3MB), and is accurate to within 0.1%.

---

## Config Parsing & Validation

### `js-yaml` + `zod`
- `js-yaml` parses YAML test config files into plain JS objects
- `zod` validates the structure with a schema — produces clear error messages for invalid configs

```typescript
const TestConfigSchema = z.object({
  target: z.string().url(),
  method: z.enum(['GET', 'POST', 'PUT', 'DELETE']).default('GET'),
  rps: z.number().int().min(1).max(100_000),
  duration: z.string().regex(/^\d+[smh]$/), // e.g., "5m", "30s", "1h"
  regions: z.array(z.string()).min(1).max(10),
  headers: z.record(z.string()).optional(),
  body: z.string().optional(),
});
```

---

## Containerization

### Docker + Docker Compose (Local Agent Scaling)
- Each Shooter Agent runs as a Docker container
- `docker-compose.yml` defines the full local stack: API, Orchestrator, 3 Agents, Aggregator, Redis, Postgres, ClickHouse
- Spinning up an extra agent = `docker-compose up --scale shooter-agent=5`

---

## Full Library Reference

| Library | Package | Usage |
|---|---|---|
| Fast HTTP client | `undici` | Shooter Agent request pool |
| Worker parallelism | `node:worker_threads` | Per-agent thread pool |
| Job queue | `bullmq` | API → Orchestrator |
| YAML parsing | `js-yaml` | Test config files |
| Config validation | `zod` | Schema validation |
| Percentile math | `hdr-histogram-js` | P50/P95/P99 |
| ORM | `prisma` | Postgres access |
| SSE | Plain Express | Dashboard stream |
| Containers | `docker` + `docker-compose` | Local multi-agent setup |
