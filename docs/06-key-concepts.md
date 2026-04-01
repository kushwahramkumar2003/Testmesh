# Key Concepts

Understanding these six concepts is 80% of the intellectual work in this project. Everything else is stitching them together.

---

## 1. Token Bucket — Exact Rate Control

**The problem:** You want to fire exactly 3,333 req/s. If you just call `setInterval(() => sendRequest(), 0)` in a loop, you'll either overwhelm your own machine or drift badly from the target rate.

**The solution:** Token Bucket — the industry-standard algorithm for rate limiting.

### How It Works

Imagine a bucket that holds tokens:
- The bucket has a **capacity** equal to your target RPS (e.g., 3,333 tokens)
- Tokens are added at a fixed rate — 3,333 tokens per second
- Each outgoing request **consumes 1 token**
- If the bucket is empty → **wait** (don't send)

```
Second 0:   Bucket = 3333 tokens
  → fire 3333 requests (each costs 1 token)
  → Bucket = 0 tokens

Second 1:   Bucket refills to 3333 tokens
  → fire 3333 more requests
  → Bucket = 0 tokens

...exactly 3333/s, every second
```

**Why it's better than setInterval:**
- Works correctly even when requests take different amounts of time
- Handles burst capacity naturally (bucket can hold up to 1 second of tokens)
- No drift over time

### Implementation Sketch

```typescript
class TokenBucket {
  private tokens: number;
  private lastRefill: number;

  constructor(private rps: number) {
    this.tokens = rps;
    this.lastRefill = Date.now();
  }

  async consume(): Promise<void> {
    // Refill based on how much time has passed
    const now = Date.now();
    const elapsed = (now - this.lastRefill) / 1000;
    this.tokens = Math.min(this.rps, this.tokens + elapsed * this.rps);
    this.lastRefill = now;

    if (this.tokens < 1) {
      // Wait until we have a token
      const waitMs = ((1 - this.tokens) / this.rps) * 1000;
      await sleep(waitMs);
      return this.consume();
    }

    this.tokens -= 1;
    // Caller can now send one request
  }
}
```

**This is the make-or-break concept of the whole project.** Get this wrong and your load test produces garbage numbers.

---

## 2. HDR Histogram — Efficient Percentile Computation

**The problem:** At 10,000 req/s you receive 600,000 latency samples per minute. To compute P99 naively you'd sort all 600,000 numbers — O(n log n) — every few seconds. That's too slow and memory-hungry.

**The solution:** HDR (High Dynamic Range) Histogram — a data structure that:
- Records a latency value in **O(1)** (constant time, no sorting)
- Reads any percentile in **O(1)**
- Uses **fixed memory** regardless of sample count (~1-3 MB)
- Is accurate to within **0.1%**

### How It Works (Conceptually)

HDR Histogram pre-allocates a set of buckets covering `[0ms, maxMs]` at configurable precision. Each `record(value)` increments the count in the appropriate bucket. Reading P99 is just scanning buckets until you've covered 99% of the total count.

It's analogous to keeping a tally chart rather than a list — the tally takes O(1) to update and you can read "what's the 99th mark?" instantly.

### Why P99 > Average

| Request # | Latency |
|---|---|
| 1-99 | 100ms |
| 100 | 8,000ms |

- **Average:** ~180ms — looks fine
- **P99:** 8,000ms — reveals the outlier

P99 tells you what your *worst 1% of users* experience. Average hides it entirely.

---

## 3. SSE — Server-Sent Events

**The problem:** You want the browser to show live metric updates without polling every second.

**The solution:** SSE — a plain HTTP connection that the server holds open and writes chunks to over time.

### Compared to WebSockets

| | SSE | WebSocket |
|---|---|---|
| Direction | Server → Browser only | Bidirectional |
| Protocol | Plain HTTP | Custom WS protocol |
| Browser API | `EventSource` | `WebSocket` |
| Auto-reconnect | **Built-in** | Manual |
| Library needed | **None** | None |
| Use case | Live feeds, dashboards | Chat, games |

For a metrics dashboard (data only flows from server to browser), SSE is the simpler, correct choice.

### Server Code

```typescript
app.get('/tests/:id/stream', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.flushHeaders(); // Send headers immediately to open the connection

  const send = (data: object) => {
    res.write(`data: ${JSON.stringify(data)}\n\n`);
  };

  const interval = setInterval(async () => {
    const metrics = await getLatestMetrics(req.params.id);
    send(metrics);
  }, 2000);

  req.on('close', () => clearInterval(interval)); // Clean up on disconnect
});
```

### Browser Code

```javascript
const source = new EventSource('/tests/abc-123/stream');

source.onmessage = (event) => {
  const metrics = JSON.parse(event.data);
  updateChart(metrics);
};

// source.onerror: browser auto-reconnects after a delay. Free.
```

---

## 4. Redis Pub/Sub vs. Redis Streams

These are two different Redis primitives. The project uses **both**, for different reasons. Mixing them up is a common mistake.

### Redis Pub/Sub

- **Deliver to:** All current subscribers simultaneously (broadcast)
- **Persistence:** None — if a subscriber isn't connected when you publish, the message is lost
- **Use case in Testmesh:** Orchestrator → Agents **start signal**. All agents must get it at once. If an agent isn't running yet, it shouldn't start anyway.

```
PUBLISH test:start:abc '{"rps":3334,"url":"..."}' 
→ All subscribing agents receive simultaneously
```

### Redis Streams

- **Deliver to:** Consumer groups pick up messages one at a time (queue-like) **and** acknowledge them
- **Persistence:** Messages stay in the stream until explicitly acknowledged
- **Use case in Testmesh:** Agents → Aggregator **raw latency samples**. Don't lose samples if the aggregator is temporarily slow.

```
XADD raw:samples:abc * latencyMs 240 statusCode 200
→ Persisted in stream, waiting for consumer group to read + ACK
```

### Decision Rule

> **If you'd be okay losing the message if the receiver is down → Pub/Sub**  
> **If you need guaranteed delivery → Streams**

---

## 5. Worker Threads — CPU Parallelism in Node.js

**The problem:** Node.js runs on a single thread. A single async loop can generate maybe 800-1,000 req/s before the CPU that runs the event loop becomes the bottleneck — not the network or the target API.

**The solution:** `worker_threads` — spawn multiple threads, each with its own event loop, each generating a fraction of the total RPS.

### mental model

```
Main Thread
  │
  ├── worker_thread 1: handles 833 req/s → its own event loop
  ├── worker_thread 2: handles 833 req/s → its own event loop
  ├── worker_thread 3: handles 833 req/s → its own event loop
  └── worker_thread 4: handles 834 req/s → its own event loop
          ↓
      Total: 3,333 req/s from one agent process
```

### Communication

Workers send latency data back to the main thread via `postMessage`:

```typescript
// In worker thread:
parentPort!.postMessage({ latencyMs: 240, statusCode: 200 });

// In main thread:
worker.on('message', (sample) => {
  // Batch samples and XADD to Redis
});
```

---

## 6. Connection Pooling (undici.Pool)

**The problem:** Opening a new TCP connection for every HTTP request is expensive — 3-way handshake + TLS handshake takes 50-200ms before the request even starts.

**The solution:** Keep a pool of persistent connections open to the target. Reuse them for every request.

```
Without pooling:          With undici Pool (50 connections):
  Request 1: connect+send   Request 1:  use connection 1
  Request 2: connect+send   Request 2:  use connection 2
  ...                       ...
  Request N: connect+send   Request 50: use connection 50
                            Request 51: wait for first to free, then reuse
```

With a pool of 50 persistent connections you can sustain ~50 concurrent in-flight requests with no connection overhead on any of them after the first batch.
