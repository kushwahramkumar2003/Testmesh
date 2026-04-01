# Data Flow — End to End

This document traces a single test run from browser click to live chart, step by step.

---

## Step 1 — User Submits a Test Config

**Who:** Browser (Client)  
**Where:** `POST /tests`

```json
{
  "target": "https://api.xyz.com/checkout",
  "method": "POST",
  "headers": { "Authorization": "Bearer <token>" },
  "body": "{\"cart_id\": \"abc123\"}",
  "rps": 10000,
  "duration": "5m",
  "regions": ["us-east-1", "eu-west-1", "ap-south-1"]
}
```

**What the API does:**
1. Validates against Zod schema (fails fast with clear errors if invalid)
2. Creates a `TestRun` row in Postgres with status `PENDING`
3. Pushes a BullMQ job with `testRunId` as payload
4. Returns `{ testId: "abc-123", status: "PENDING" }` to client

---

## Step 2 — Orchestrator Picks Up the Job

**Who:** Orchestrator service (BullMQ worker)

```
BullMQ fires a 'process' callback with the job payload
  → Orchestrator loads full config from Postgres by testId
  → Determines number of available agents (from Redis presence key or config)
  → Calculates shards: 10,000 rps ÷ 3 regions = [3334, 3333, 3333]
  → Updates Postgres: status = RUNNING
```

**Pub/Sub Broadcast:**
```
PUBLISH test:start:abc-123 '{"agentId":"us-east","rps":3334,"url":"...","durationMs":300000}'
PUBLISH test:start:abc-123 '{"agentId":"eu-west","rps":3333,"url":"...","durationMs":300000}'
PUBLISH test:start:abc-123 '{"agentId":"ap-south","rps":3333,"url":"...","durationMs":300000}'
```

All three agents receive their message **simultaneously**.

---

## Step 3 — Agents Start Firing

**Who:** Shooter Agent (×3)  
**Each agent independently:**

```
Receives shard config from Pub/Sub subscription
  → Spawns 4 worker_threads (or N based on CPU count)
  → Each thread gets: rps / threadCount = ~833 req/s budget
  → Token bucket initialised per thread
  → undici Pool created (50 connections to target)
  → Fire loop starts
```

**Fire loop (per thread):**
```
LOOP:
  await tokenBucket.consume()         // blocks until token available
  send HTTP request via undici pool   // non-blocking, uses connection pool
  record { statusCode, latencyMs }
  XADD raw:samples:abc-123 ...        // push to Redis Stream
END LOOP
```

---

## Step 4 — Raw Samples Flow Into Redis Streams

**Who:** Each Shooter Agent thread writes via `XADD`  
**Key:** `raw:samples:{testId}`

```
XADD raw:samples:abc-123 * testId abc-123 agentId us-east latencyMs 240 statusCode 200 timestamp 1711834800000
XADD raw:samples:abc-123 * testId abc-123 agentId eu-west latencyMs 310 statusCode 200 timestamp 1711834800001
... (thousands per second)
```

**Why Streams instead of Pub/Sub here?**

Pub/Sub: if the Aggregator is temporarily busy/restarting, messages are **lost**.  
Redis Streams: messages are **persisted** until the consumer acknowledges them. Consumer groups enable exactly-once processing even with multiple aggregator instances.

---

## Step 5 — Aggregator Reads and Computes

**Who:** Metrics Aggregator  
**How:** `XREADGROUP GROUP aggregators consumer-1 COUNT 500 BLOCK 100 STREAMS raw:samples:abc-123 >`

Every 2 seconds:
```
1. XREADGROUP → get up to 500 unprocessed samples
2. Feed each latencyMs into HDR Histogram
3. Compute P50 = histogram.getValueAtPercentile(50)
4. Compute P95 = histogram.getValueAtPercentile(95)
5. Compute P99 = histogram.getValueAtPercentile(99)
6. INSERT INTO clickhouse: { testId, P50, P95, P99, timestamp }
7. XACK → mark samples as processed
8. histogram.reset() → start fresh for next window
```

---

## Step 6 — Dashboard Receives Live Updates

**Who:** Browser (connected to `GET /tests/:id/stream`)

The API polls ClickHouse every 2 seconds and pushes results:

```
API reads: SELECT P50, P95, P99 FROM metrics WHERE testId='abc-123' ORDER BY timestamp DESC LIMIT 1
→ writes to SSE response: data: {"P50":120,"P95":310,"P99":780}\n\n
→ browser EventSource handler fires
→ chart.update() called
→ user sees chart update in real time
```

---

## Step 7 — Test Ends

When `durationMs` elapses:

```
Orchestrator publishes: PUBLISH test:stop:abc-123 '{"reason":"duration_elapsed"}'
  → All agents receive STOP signal
  → Agents drain in-flight requests (no new ones started)
  → Agents complete and exit
  → Aggregator processes remaining samples in the stream
  → Aggregator updates Postgres: status = COMPLETED
  → API SSE response closes naturally when no new rows arrive
  → Browser EventSource connection closes
```

---

## State Machine for a Test Run

```
PENDING           ← created by API, job queued
    │
    ▼  (Orchestrator picks up job)
RUNNING           ← agents firing, metrics streaming
    │
    ├──► COMPLETED ← duration elapsed, all samples processed
    │
    └──► FAILED    ← target unreachable, agent crashed, etc.
             │
             └──► ABORTED  ← user manually cancelled via DELETE /tests/:id
```

---

## What Happens If an Agent Crashes Mid-Test?

1. Redis Streams holds unacknowledged samples — they're not lost
2. If a replacement agent is spun up, it re-subscribes with the same `testId`
3. The Orchestrator monitors agent heartbeats (a separate Redis key with TTL)
4. If a heartbeat key expires, Orchestrator marks that agent's slice as `DEGRADED`
5. Test continues at reduced RPS; a `degraded` flag appears in the status

This is the **resilience property** of using Redis Streams over Pub/Sub for the data path.
