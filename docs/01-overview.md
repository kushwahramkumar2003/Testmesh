# Testmesh — Distributed Load Testing Platform

## What Problem Does This Solve?

**One line:** Your laptop can't send 10,000 req/s — so you distribute the work across many agents that each send a fraction, all firing simultaneously.

A single machine is physically capped at ~500 req/s. To realistically stress-test an API at scale you need a **coordinated army of workers** spread across regions, all hammering the target at the same time, while a central system collects and reports what they find — in real time.

---

## The Core Idea

Think of it as an army of robots all pressing F5 on your API at the same time:

- A **central brain** (Orchestrator) tells each robot how many times per second to press F5
- Each **robot** (Shooter Agent) follows that order using precise rate control
- A **reporter** (Metrics Aggregator) watches all the results and tells you how your API is performing — live, as it happens

---

## What You Can Do With Testmesh

| Use Case | Example |
|---|---|
| **Pre-launch stress test** | "Can my checkout API handle Black Friday traffic?" |
| **Regression testing** | "Did my latest deploy make things slower?" |
| **Capacity planning** | "At what RPS does P99 cross 1 second?" |
| **Regional comparison** | "Is my EU region slower than US-East?" |
| **Scheduled nightly tests** | "Run this every night at 2am and alert me if P99 spikes" |

---

## High-Level Flow

```
You write a test config
        │
        ▼
API validates & enqueues it
        │
        ▼
Orchestrator shards the RPS across agents
        │  (broadcast via Redis Pub/Sub)
        ▼
All Shooter Agents fire simultaneously
        │  (stream raw latency samples via Redis Streams)
        ▼
Metrics Aggregator computes P50 / P95 / P99
        │  (writes to ClickHouse every few seconds)
        ▼
You watch it live in your browser via SSE
```

---

## Navigation

| Document | What it covers |
|---|---|
| [Architecture](./02-architecture.md) | Full system design, component map, data flow |
| [Components](./03-components.md) | Deep-dive into each service |
| [Data Flow](./04-data-flow.md) | Step-by-step request lifecycle |
| [Tech Stack](./05-tech-stack.md) | Libraries, tools, and why each was chosen |
| [Key Concepts](./06-key-concepts.md) | Token bucket, HDR histogram, SSE, Pub/Sub vs Streams |
| [Local Development](./07-local-dev.md) | Running the full stack locally with Docker Compose |
| [Learning Roadmap](./08-learning-roadmap.md) | What to learn and in what order to build this |
