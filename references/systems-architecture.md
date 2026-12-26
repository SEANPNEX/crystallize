# Systems & Architecture Scouting Lens

Load this lens when a user starts from rough operational or engineering goals—such as "never lose user data," "works offline and syncs cleanly," "safe if webhooks retry," "fast without overbuilding," or "easy to debug when something breaks"—without naming the underlying architectural patterns or trade-offs.

## High-Leverage Contrast Axes

Resolve ownership of truth, failure semantics, and scale envelope before picking schemas or frameworks:

- **State & Sync Topology**
  - `Local-First Sync Engine (CRDT / Rebase-on-Sync)` (instant local writes, full offline support, automatic conflict resolution; higher sync complexity)
  - `Server-Authoritative Optimistic Cache` (server owns canonical state; client caches and reconciles via queries/mutations; simplest correctness model)
  - `Last-Write-Wins (LWW)` (timestamp or version-stamped overwrite; lightweight when concurrent edits to the same field are rare)
  - `Operational Transformation (OT)` (centralized server transforms concurrent edits; specialized for rich collaborative text)
- **Delivery & Mutation Safety**
  - `Idempotency Key + Transactional Outbox` (guarantees side effects happen once even across retries and process crashes)
  - `At-Least-Once Queue + Idempotent Consumer` (durable background job delivery paired with deduplication on execution)
  - `Strict Atomic Transaction Boundary` (single database transaction covers all coupled writes—no distributed coordination needed)
  - `Best-Effort Fire-and-Forget` (acceptable only for telemetry or non-critical notifications where occasional drops are fine)
- **Failure Handling & Backpressure**
  - `Exponential Backoff with Jitter + Circuit Breaker` (protects flaky downstream services from retry storms)
  - `Dead-Letter Queue (DLQ) + Replay` (isolates poison messages for inspection and safe reprocessing without stalling healthy work)
  - `Stale-Cache Fallback` (serves last-known-good response when an upstream dependency times out)
  - `Fail-Fast Strict Validation` (rejects malformed inputs at the boundary with clear diagnostics rather than limping onward)
- **Storage & Query Shape**
  - `Embedded Single-Writer (SQLite WAL / DuckDB)` (zero ops overhead, microsecond local reads, handles far more load than most apps need)
  - `Client-Server Transactional RDBMS` (multi-writer concurrency, strong relational constraints, mature operational tooling)
  - `Append-Only Event Log / Ledger` (immutable audit trail and replayability; ideal for financial balances or state history, adds read-projection cost)
  - `Ephemeral KV / Cache Layer` (low-latency TTL storage for derived state—never the sole source of truth)
- **Integration & Transport**
  - `Synchronous Request-Response (RPC / REST)` (clear failure feedback and simple mental model for user-initiated actions)
  - `Signed Webhooks + Async Processing` (push notifications verified cryptographically and acknowledged quickly before heavy work)
  - `Server-Sent Events (SSE) / WebSockets` (unidirectional live updates via SSE vs. bidirectional low-latency messaging via WebSockets)
  - `Cursor / ETag Polling` (resilient, firewall-friendly incremental sync when sub-second push is unnecessary)

## Live-Search Targets: Public Examples & Top-10% Best Practices

Use live search both when grounding introduced terms and during Phase 4 before finalizing the implementation direction:

- **Public term examples & canonical references:** Pull clean, verified public links from official engine and runtime documentation (SQLite WAL, PostgreSQL, DuckDB), AWS Builders' Library, Stripe/Cloudflare/Tailscale engineering writeups, Martin Fowler's architecture pattern references, and current IETF/W3C specifications rather than generating synthetic illustrations.
- **Top-10% best-practice queries before finalizing the plan:** Actively search for battle-tested production invariants matching the workspace language and scale tier (single-user local tool vs. small-team SaaS vs. high-throughput service)—idempotency-key lifecycle/TTL and transactional outbox polling vs. CDC trade-offs, jittered exponential backoff and retry-budget math, connection pooling and write-lock contention tuning, crash-safe atomic writes and graceful shutdown, and structured observability contracts.

## Common Traps & Negative Constraints to Probe

Explicitly surface and rule out costly architectural mistakes early:
- **NOT distributed-systems theater:** introducing microservices, message brokers, or CRDTs when a single process plus SQLite or Postgres handles 100x the real workload.
- **NOT non-idempotent retries:** blindly retrying payments, emails, or external writes creates silent duplicates on timeouts.
- **NOT dual-write inconsistency:** writing to a database and a queue or external API without an outbox or reconciliation path causes silent drift on crashes.
- **NOT silent failure swallowing:** catching errors without structured logging, surfaceable status, or recovery hooks makes production bugs invisible.
- **NOT premature abstraction:** designing generic plugin layers or provider interfaces before a second real consumer exists.

## Interactive Board Demo & Example-File Blueprints

Turn abstract reliability and sync trade-offs into clickable step-through simulations on `crystallize-board.html`:

- **Delivery & mutation safety:** Provide a clickable **"Send Request -> Inject Timeout -> Retry"** simulator where `Idempotency Key + Transactional Outbox` shows one deduplicated ledger entry while naive retry visibly creates a duplicate charge/side effect.
- **State & sync topology:** Build a two-client **"Go Offline -> Edit Both -> Reconnect"** simulator contrasting `Local-First Sync (CRDT)` automatic merge vs. `Last-Write-Wins (LWW)` silent overwrite vs. `Server-Authoritative Optimistic Cache` rollback.
- **Failure & backpressure:** Add a live failure-rate slider showing request queues and latency under `Exponential Backoff + Jitter + Circuit Breaker` vs. naive tight-loop retries.
- **Visuals & example files:** Pair each simulation with a labeled inline SVG sequence/topology diagram and concrete inspectable files (`outbox-schema.sql`, `idempotency-middleware.ts`, `retry-config.yaml`, or an excerpt from the workspace's existing handler/schema).
