# Learning Roadmap

This roadmap assumes you already know: TypeScript, Node.js, Express, Redis basics (Streams, brPop), Postgres + Prisma, ClickHouse basics, BullMQ. Based on your previous uptime monitor project.

**Honest estimate: ~4 weeks of focused part-time learning to be comfortable with everything.**

---

## Week 1 — Communication Primitives

### Day 1–2: SSE (Server-Sent Events)
**Simplest new concept. Start here for an early win.**

What to learn:
- `res.setHeader('Content-Type', 'text/event-stream')` — what this header does
- The `data: ...\n\n` format — what the double newline means
- `EventSource` in the browser — how auto-reconnect works
- How to clean up the interval when the client disconnects (`req.on('close', ...)`)

Exercise: Build a mini server that streams the current server time to the browser every second. Display it live on a webpage with `EventSource`. Done in an afternoon.

---

### Day 3–5: WebSockets (deeper understanding)
**You've touched WS — now understand it properly.**

What to learn:
- The WebSocket handshake (upgrade request) — how HTTP becomes WS
- Message framing — text vs binary frames
- Ping/Pong heartbeat — why connections go stale without it
- Handling reconnection on the client side (exponential backoff)
- `ws` library in Node: `wss.on('connection', ws => ...)`, `ws.send(...)`, `ws.on('message', ...)`

Exercise: Build a multi-person chat with `ws`. One person types, everyone connected sees it within 100ms. Understand when the connection drops and how to detect it.

---

### Day 6–7: Redis Pub/Sub vs. Streams (the distinction that matters)
**You know Streams from your uptime monitor. Now learn where Pub/Sub fits.**

What to learn:
- `PUBLISH channel message` / `SUBSCRIBE channel` — the Pub/Sub model
- Why messages are lost if no subscriber is listening (fire-and-forget)
- The difference: Pub/Sub = broadcast to all now, Streams = persist until consumed
- When to use each: synchronous coordination (Pub/Sub) vs. reliable data pipeline (Streams)

Exercise: Build a mini notification system. Publisher sends "user signed up". Three subscribers (different processes) receive and log it. Then kill one subscriber, publish again — confirm the killed process misses it. Understand why that's acceptable for coordination signals.

---

## Week 2 — Performance Core

### Day 8–9: `worker_threads`
**The hardest new Node.js concept. Give it proper time.**

What to learn:
- How `worker_threads` differs from `child_process` (threads share memory, processes don't)
- Creating a worker: `new Worker('./worker.js', { workerData: { id: 1 } })`
- Communicating: `parentPort.postMessage(data)` ↔ `worker.on('message', cb)`
- `SharedArrayBuffer` for zero-copy shared memory between threads (optional but powerful)
- Error handling — a crashed worker thread doesn't crash the main process (handle `worker.on('error', ...)`)

Exercise: Main thread spawns 4 workers. Each worker counts to 1,000,000 in a tight loop. Main thread collects the totals via `postMessage`. Without workers, this would block the event loop. With workers, your main thread stays responsive.

---

### Day 10: `undici` + Connection Pooling
**One focused day is enough.**

What to learn:
- Why `fetch` / `axios` are slow for bulk requests (new connection per request or serial)
- `undici.Pool` — constructor options: `connections`, `pipelining`
- `pool.request({ path, method, headers, body })` — the dispatch API
- How to handle errors: `UND_ERR_CONNECT_TIMEOUT`, `UND_ERR_SOCKET`

Exercise: Write a script using `undici.Pool` that fires 500 GET requests to `https://httpbin.org/get` concurrently. Measure total time. Then try with 5 connections vs. 50 connections vs. plain `fetch`. Compare.

---

### Day 11–13: Token Bucket Algorithm
**This is the make-or-break concept. Spend real time here.**

What to learn:
- Understand the algorithm mathematically: tokens = min(capacity, tokens + elapsed × rate)
- Implement from scratch in TypeScript (don't copy-paste — implement it)
- Test it: does it actually produce exactly N requests per second over 60 seconds?
- Understand what happens when requests take longer than 1/RPS seconds (backpressure)
- Integrate with `worker_threads`: each thread gets its own bucket with `rps / threadCount` capacity

Exercise: Implement TokenBucket. Combine with `undici.Pool` and `worker_threads`. Fire at exactly 500 req/s to `httpbin.org` for 30 seconds. Count actual requests sent. Acceptable range: 490-510 on average. Iterate until you hit that.

This exercise alone is worth a full project — it IS the core of the Shooter Agent.

---

## Week 3 — Data & Config

### Day 14–15: HDR Histogram
**Two days: one to understand the concept, one to use the library.**

What to learn:
- Why sorting 1M numbers is too slow (O(n log n) is ~20M operations per flush)
- The histogram bucket approach — how it achieves O(1) record and read
- What "2 significant digits of precision" means in HDR context
- `hdr-histogram-js` API: `build()`, `recordValue()`, `getValueAtPercentile()`, `reset()`
- Why P99 > P95 > P50 > Average for understanding user experience

Exercise: Generate 1 million random latency values (normal distribution around 200ms with some outliers). Feed into HDR Histogram. Compare P50/P95/P99 vs. the sorted ground truth. Verify accuracy is within 1%.

---

### Day 16: YAML + Zod
**Very achievable in a day.**

What to learn:
- `js-yaml`: `yaml.load(str)` → JS object, `yaml.dump(obj)` → string
- `zod` schema definition for the TestConfig shape
- `.safeParse()` vs `.parse()` — use `safeParse` and return validation errors to the user
- Handling optional fields with `.optional()` and defaults with `.default()`

Exercise: Write a Zod schema for a test config. Write 5 YAML files — 3 valid, 2 invalid. Run all 5 through your parser+validator. Confirm valid ones parse correctly, invalid ones produce readable error messages.

---

### Day 17–19: Docker Basics
**Three days: enough to containerize a Node app and run multi-container stacks.**

What to learn:
- Writing a `Dockerfile` for a Node.js app: base image, `COPY`, `RUN npm install`, `CMD`
- `.dockerignore` — don't copy `node_modules`
- `docker build`, `docker run`, `docker ps`, `docker logs`
- `docker-compose.yml`: services, env, ports, `depends_on`, `volumes`
- `docker compose up`, `docker compose down`, `--scale`

Exercise: Containerize your Shooter Agent. Write a `docker-compose.yml` that spins up Redis + 3 instances of the agent. Run a mock test. Confirm all 3 agents subscribe to Pub/Sub and fire requests.

---

## Week 4 — Integration

### Day 20: BullMQ Repeatable Jobs
**One day — you already know BullMQ basics.**

What to learn:
- `queue.add('test', data, { repeat: { cron: '0 2 * * *' } })` — cron syntax
- How to remove a repeatable job: `queue.removeRepeatable(...)`
- Viewing scheduled jobs via BullMQ's `getRepeatableJobs()`

Exercise: Schedule a test to run every 5 minutes. Verify it fires at the right time. Remove the schedule. Done.

---

### Days 21–28: Wire Everything Together

Build the project service by service in this order:

```
Day 21-22: API Service (config intake + Postgres + BullMQ enqueue)
Day 23-24: Orchestrator (BullMQ worker + Pub/Sub broadcast)
Day 25-26: Shooter Agent (token bucket + undici + worker_threads + Redis Streams)
Day 27:    Metrics Aggregator (XREAD + HDR Histogram + ClickHouse)
Day 28:    API SSE endpoint + basic dashboard
```

Test each service alone before wiring to the next. Use `redis-cli SUBSCRIBE` and `XREAD` commands to verify messages are flowing correctly at each stage.

---

## The One Concept That Makes or Breaks This

> **Token bucket rate control in the Shooter Agent**

Everything else is a day or two of focused learning. The token bucket deserves a full week of focus and iteration — specifically getting the combined system (token bucket + undici Pool + worker_threads) to hit a precise RPS target consistently.

When your agent can sustain exactly 3,333 req/s for 5 minutes without drifting ±5% — you've cracked the hardest engineering problem in this project.

---

## What You Already Know (No Need to Re-Learn)

From your uptime monitor and previous projects:

- ✅ TypeScript + Node.js monorepo structure (Turborepo)
- ✅ Redis Streams (XADD, XREAD, consumer groups)
- ✅ Postgres + Prisma
- ✅ ClickHouse event ingestion (`@repo/clickhouse` package)
- ✅ BullMQ job queues (basic)
- ✅ Express REST API
- ✅ Worker processes pulling jobs from queues
- ✅ WebSockets (basic)
- ✅ Zod (likely)

**Genuinely new:** SSE, token bucket, `worker_threads` deeply, `undici` pooling, HDR Histogram, Redis Pub/Sub (as a coordination primitive), Docker Compose multi-service.
