# Components — Deep Dive

## 1. API Service (`apps/api`)

The front door to the entire system. Every interaction starts here.

### Responsibilities
- Accept test config payloads (JSON or YAML)
- Validate config schema using `zod`
- Persist test run to Postgres (status: `PENDING`)
- Enqueue the job into BullMQ
- Expose `GET /tests/:id/stream` — an SSE endpoint that streams live P50/P95/P99 data to the browser

### Key Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/tests` | Submit a new load test config |
| `GET` | `/tests/:id` | Get test run metadata and current status |
| `GET` | `/tests/:id/stream` | SSE stream — live metrics for a running test |
| `DELETE` | `/tests/:id` | Abort a running test |
| `GET` | `/tests` | List all test runs (paginated) |

### SSE Implementation

```typescript
// No library needed — plain Express
app.get('/tests/:id/stream', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  const interval = setInterval(async () => {
    const metrics = await clickhouse.query(
      `SELECT P50, P95, P99, timestamp 
       FROM metrics 
       WHERE testId = '${req.params.id}' 
       ORDER BY timestamp DESC LIMIT 1`
    );
    res.write(`data: ${JSON.stringify(metrics)}\n\n`);
  }, 2000);

  req.on('close', () => clearInterval(interval));
});
```

---

## 2. Orchestrator (`apps/orchestrator`)

The brain that coordinates all agents for a given test run.

### Responsibilities
- Poll BullMQ for new test jobs
- Calculate per-agent RPS shards
- Publish the shard config to a Redis Pub/Sub channel
- Monitor test duration and publish a `STOP` signal when time is up
- Update test status in Postgres

### Sharding Logic

```typescript
function shard(totalRps: number, agentCount: number): number[] {
  const base = Math.floor(totalRps / agentCount);
  const remainder = totalRps % agentCount;
  return Array.from({ length: agentCount }, (_, i) =>
    i === 0 ? base + remainder : base
  );
}
// shard(10000, 3) → [3334, 3333, 3333]
```

### Pub/Sub Message Shape

```typescript
interface ShardConfig {
  testId: string;
  targetUrl: string;
  rps: number;           // this agent's assigned RPS
  durationMs: number;
  headers?: Record<string, string>;
  method: 'GET' | 'POST' | 'PUT' | 'DELETE';
  body?: string;
}
```

---

## 3. Shooter Agent (`apps/shooter-agent`)

The workhorse. Fires HTTP requests at an exact rate using a token bucket.

### Responsibilities
- Subscribe to the Redis Pub/Sub channel for its shard config
- Spawn `worker_threads` to parallelise request generation
- Use a **token bucket** to maintain exact RPS
- Use `undici` connection pool for high-throughput HTTP
- Stream raw latency samples to Redis Streams via `XADD`

### Internal Architecture

```
Shooter Agent Process
│
├── Main thread
│   ├── Subscribe to Redis Pub/Sub (receive shard config)
│   ├── Spawn N worker_threads
│   └── Token bucket: distribute per-thread RPS budget
│
├── worker_thread 1 → fires ~800 req/s using undici Pool
├── worker_thread 2 → fires ~800 req/s
├── worker_thread 3 → fires ~800 req/s
├── worker_thread 4 → fires ~800 req/s
└── worker_thread N → rest of assigned RPS
    Each thread records latency, posts to main via postMessage
```

### Token Bucket Rate Control

```typescript
class TokenBucket {
  private tokens: number;
  private lastRefill: number;

  constructor(private rps: number) {
    this.tokens = rps;
    this.lastRefill = Date.now();
  }

  async consume(): Promise<void> {
    const now = Date.now();
    const elapsed = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.rps, this.tokens + elapsed * this.rps);
    this.lastRefill = now;

    if (this.tokens < 1) {
      // Wait until next token is available
      const waitMs = (1 - this.tokens) / this.rps * 1000;
      await sleep(waitMs);
      return this.consume();
    }
    this.tokens -= 1;
  }
}
```

### Raw Sample Shape (written to Redis Streams)

```typescript
interface LatencySample {
  testId: string;
  agentId: string;
  url: string;
  method: string;
  statusCode: number;
  latencyMs: number;
  timestamp: number;
  error?: string;       // if request failed
}
```

---

## 4. Metrics Aggregator (`apps/aggregator`)

Consumes raw latency samples and produces percentile statistics.

### Responsibilities
- Read from Redis Streams via `XREAD` consumer group (for at-least-once delivery)
- Feed samples into an HDR Histogram
- Every N seconds, extract P50/P95/P99 and flush to ClickHouse
- Update test status in Postgres

### Why HDR Histogram?

Naive approach: collect all latency numbers → sort → pick percentile.
Problem: at 10,000 req/s for 5 minutes, that's **3 million numbers** to sort every flush.

HDR Histogram (High Dynamic Range):
- Fixed memory footprint regardless of sample count
- O(1) record, O(1) percentile read
- Accuracy within 0.1% up to configurable max value

```typescript
import { build } from 'hdr-histogram-js';

const histogram = build({
  lowestDiscernibleValue: 1,
  highestTrackableValue: 30_000, // max latency we'll track (ms)
  numberOfSignificantValueDigits: 2,
});

// On each incoming sample:
histogram.recordValue(sample.latencyMs);

// Every 2 seconds:
const snapshot = {
  testId,
  P50: histogram.getValueAtPercentile(50),
  P95: histogram.getValueAtPercentile(95),
  P99: histogram.getValueAtPercentile(99),
  timestamp: Date.now(),
};

// Reset for next window:
histogram.reset();
```

---

## 5. ClickHouse (Metrics Store)

Time-series store for all computed metrics.

### Why Not Postgres for Metrics?

| | Postgres | ClickHouse |
|---|---|---|
| Write throughput | ~10k rows/s | ~1M rows/s |
| Time-range queries | Slow (row scan) | Fast (columnar + partitioning) |
| Aggregations | Slow at scale | Fast built-in |
| Storage | Row-based | Columnar (10x compression) |

### Schema

```sql
CREATE TABLE metrics (
  testId       String,
  timestamp    DateTime64(3),
  P50          Float64,
  P95          Float64,
  P99          Float64,
  sampleCount  UInt64
) ENGINE = MergeTree()
ORDER BY (testId, timestamp);
```

---

## 6. Dashboard (`apps/web`)

A Next.js app that renders a live chart of percentile metrics.

### How Live Updates Work

```javascript
// The browser holds a persistent connection to the API
const source = new EventSource(`/api/tests/${testId}/stream`);

source.onmessage = (event) => {
  const metrics = JSON.parse(event.data);
  chart.update({
    P50: metrics.P50,
    P95: metrics.P95,
    P99: metrics.P99,
    timestamp: metrics.timestamp,
  });
};

source.onerror = () => {
  // Auto-reconnects after a brief delay — built into EventSource API
};
```

The browser reconnects automatically if the connection drops — this is free behaviour in the `EventSource` browser API.
