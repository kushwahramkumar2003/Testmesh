# Architecture — Testmesh

## System Architecture Diagram

### Your Hand-Drawn Sketch
> The original sketch that captures the mental model of the system:

![Original Sketch](./assets/sketch.png)

### Clean Architecture Diagram

![Testmesh Architecture](./assets/architecture.png)

---

## Component Map

| Component | Service Name | Role |
|---|---|---|
| Client (browser) | — | Submits test configs, views live results dashboard |
| **API Service** | `apps/api` | Validates config, enqueues jobs, exposes SSE stream |
| **Postgres** | shared DB | Stores test run metadata, status, user accounts |
| **BullMQ Job Queue** | Redis-backed | Persists submitted jobs for Orchestrator to pick up |
| **Orchestrator** | `apps/orchestrator` | Splits RPS, broadcasts start signal via Pub/Sub |
| **Redis Pub/Sub** | Redis channel | Broadcasts shard config to all agents simultaneously |
| **Shooter Agents** | `apps/shooter-agent` | Fire HTTP requests at exact RPS using token bucket |
| **Redis Streams** | Redis XADD/XREAD | Persistent buffer of raw latency samples |
| **Metrics Aggregator** | `apps/aggregator` | Computes P50/P95/P99, writes to ClickHouse |
| **ClickHouse** | shared DB | Append-only time-series store for metrics |
| **Dashboard** | `apps/web` | Live chart — reads metric stream via SSE |

---

## Architecture Principles

### 1. Stateless Agents
Shooter agents hold **zero state** between requests. All state lives in Redis. This means:
- You can add or remove agents at any time without affecting a running test
- A crashed agent can be restarted without data loss

### 2. Two Redis Primitives — Used for Different Reasons

| Primitive | Used For | Why |
|---|---|---|
| **Pub/Sub** | Orchestrator → Agents start signal | Broadcast: all agents must receive simultaneously |
| **Streams** | Agents → Aggregator latency samples | Persist: don't lose samples if aggregator lags |

### 3. Separation of Write and Read Paths

```
Write path: Agents → Redis Streams → Aggregator → ClickHouse
Read path:  Browser → API → ClickHouse (reads) → SSE response
```

These paths never block each other. The aggregator writing to ClickHouse doesn't affect how quickly the API reads from it.

### 4. Two Databases for Two Different Workloads

| Database | Workload | Why |
|---|---|---|
| **Postgres** | Relational, low-volume metadata | Test status, user auth, config storage |
| **ClickHouse** | High-volume append-only time-series | Millions of metric rows per test; fast range scans |

---

## Corrected Flow (vs. Original Sketch)

Your sketch was largely correct. Three clarifications:

### Correction 1: SSE path goes through API, not Aggregator

```
❌ Sketch:  Client ←── SSE ── Metrics Aggregator
✅ Correct: Client ←── SSE ── API ──reads── ClickHouse
```

The browser connects to the **API Service**, which reads from ClickHouse at intervals and pushes data to the browser. The Aggregator remains a pure write service with no client-facing connections.

### Correction 2: Orchestrator consumes Job Queue first, then Pub/Sub

```
❌ Sketch:  Orchestrator → Pub/Sub (direct)
✅ Correct: BullMQ → Orchestrator → Redis Pub/Sub → Workers
```

The API enqueues the job into BullMQ. The Orchestrator is a BullMQ worker that picks it up, calculates shards, then publishes to Pub/Sub.

### Correction 3: Aggregator also updates Postgres

The Aggregator doesn't just write to ClickHouse. It also flips test run status in Postgres:
- `PENDING` → `RUNNING` when the first metrics arrive
- `RUNNING` → `COMPLETED` when the test duration expires

---

## Monorepo Layout (Planned)

```
Testmesh/
├── apps/
│   ├── api/              # Express API — config intake, SSE, auth
│   ├── orchestrator/     # BullMQ worker — shard & broadcast
│   ├── shooter-agent/    # HTTP load generator — token bucket + undici
│   ├── aggregator/       # Percentile computation — HDR Histogram + ClickHouse
│   └── web/              # Next.js live dashboard
├── packages/
│   ├── db/               # Prisma client (Postgres)
│   ├── clickhouse/       # ClickHouse client + DDL helpers
│   ├── redis/            # Shared Redis client (BullMQ, Pub/Sub, Streams)
│   └── types/            # Shared TypeScript types (TestConfig, Metric, etc.)
└── docs/                 # This directory
```
