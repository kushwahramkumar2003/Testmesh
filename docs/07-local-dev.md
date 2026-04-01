# Local Development Setup

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| Node.js | ≥ 20 | [nodejs.org](https://nodejs.org) |
| Bun | latest | `curl -fsSL https://bun.sh/install \| bash` |
| Docker | ≥ 24 | [docs.docker.com](https://docs.docker.com/get-docker) |
| Docker Compose | v2 | Bundled with Docker Desktop |

---

## Infrastructure Services (Docker)

Start Redis, Postgres, and ClickHouse with a single command:

```bash
# From project root
docker compose up -d redis postgres clickhouse
```

### `docker-compose.yml` (planned)

```yaml
version: '3.9'
services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: testmesh
      POSTGRES_USER: testmesh
      POSTGRES_PASSWORD: testmesh
    ports:
      - "5432:5432"

  clickhouse:
    image: clickhouse/clickhouse-server:24
    ports:
      - "8123:8123"   # HTTP interface
      - "9000:9000"   # Native interface
    ulimits:
      nofile:
        soft: 262144
        hard: 262144

  # Run N shooter agents locally
  shooter-agent:
    build: ./apps/shooter-agent
    environment:
      REDIS_URL: redis://redis:6379
    depends_on:
      - redis
    deploy:
      replicas: 3   # 3 agents locally → change with: docker compose up --scale shooter-agent=5
```

---

## Environment Variables

Create a `.env` file at the project root:

```bash
# Databases
DATABASE_URL=postgresql://testmesh:testmesh@localhost:5432/testmesh
CLICKHOUSE_URL=http://localhost:8123
CLICKHOUSE_DATABASE=testmesh

# Redis
REDIS_URL=redis://localhost:6379

# API
PORT=3001
JWT_SECRET=your-dev-secret-here

# Agent Identity (set per-agent container in production)
AGENT_ID=local-agent-1
AGENT_REGION=local
```

---

## Running the Monorepo

```bash
# Install dependencies (from root)
bun install

# Run all services in development mode
bun turbo dev

# Or run individually:
bun turbo dev --filter=api
bun turbo dev --filter=orchestrator
bun turbo dev --filter=aggregator
bun turbo dev --filter=web
```

Turborepo starts services in dependency order automatically.

---

## Database Setup

```bash
# Run Prisma migrations (Postgres schema)
cd packages/db
bunx prisma migrate dev --name init
bunx prisma generate

# ClickHouse DDL (run once)
# The @repo/clickhouse package exposes a setup script:
bun run packages/clickhouse/scripts/setup.ts
```

---

## Running a Test Locally

Once all services are running:

```bash
# Submit a test config
curl -X POST http://localhost:3001/tests \
  -H "Content-Type: application/json" \
  -d '{
    "target": "https://httpbin.org/get",
    "method": "GET",
    "rps": 100,
    "duration": "30s",
    "regions": ["local"]
  }'

# Response: { "testId": "abc-123", "status": "PENDING" }

# Stream live results
curl -N http://localhost:3001/tests/abc-123/stream
# → data: {"P50":120,"P95":310,"P99":780}
# → data: {"P50":118,"P95":305,"P99":790}
# ...
```

Or open `http://localhost:3000` in your browser to see the live dashboard.

---

## Scaling Agents Locally

```bash
# Start with 5 shooter agents instead of 3
docker compose up --scale shooter-agent=5

# Check how many are running
docker compose ps shooter-agent
```

The Orchestrator auto-detects running agents via their presence keys in Redis.

---

## Useful Dev Commands

```bash
# View logs for a specific service
docker compose logs -f api
docker compose logs -f shooter-agent

# Connect to Redis CLI
docker compose exec redis redis-cli

# Connect to ClickHouse HTTP interface
curl "http://localhost:8123/?query=SELECT+count(*)+FROM+testmesh.metrics"

# Prisma Studio (visual DB browser)
cd packages/db && bunx prisma studio
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Agents not receiving start signal | Redis Pub/Sub channel mismatch | Check `REDIS_URL` matches across services |
| Metrics not appearing in dashboard | Aggregator not running | `bun turbo dev --filter=aggregator` |
| ClickHouse connection refused | Container not healthy yet | Wait 10s after `docker compose up` |
| `undici` errors from agent | Target URL unavailable | Use `https://httpbin.org` for local testing |
| Worker threads crash | Bun version incompatibility | Ensure Node ≥ 20 for `worker_threads` |
