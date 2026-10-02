# Flash-Sale Booking Engine with Virtual Waiting Room (MERN edition, $0)

**Stack (all free/open source):** MongoDB 7 (replica set) · Express/Node 20 · React + Vite · Redis 7 (Lua) · Redis Streams (event bus) · k6 · optional LangGraph.js + Ollama.

```
React ──REST/SSE──► Express ─► Waiting room (token bucket + FIFO ZSET, HMAC tokens)
                          └─► HOLD  (Redis Lua: check+pop seats+TTL hold, atomic)
 PSP webhook ───────────────► CONFIRM (idempotency key → Redis seat step → Mongo txn: bookings + hold + outbox)
                          └─► RELEASE (keyspace-notification + ZSET sweeper + Mongo sweeper)
 Mongo outbox ──relay──► Redis Stream (AOF) ──► consumer (notifications, analytics; dedupe)
 Reconciler: detects Redis restart/failover (run_id), closes gate, rebuilds from Mongo, reopens.
```

## Run
```bash
make up          # mongo, redis, redis-bus, backend:8080, frontend:5173
make seed        # creates item "concert-1" (50 seats)   -> open http://localhost:5173
make test-lua    # needs a local redis on :6379 (flushes it!)
make load        # k6 burst on item "drop-1" (HOLD_TTL_SEC=20), prints VERIFY json at the end
make verify      # oversell invariant check
make chaos       # kills Redis x2 and restarts backend mid-load, then verifies
cd ops-agent && npm i && ITEM=drop-1 npm start   # optional LangGraph post-run report (Ollama optional)
```
Scale knobs: `VUS`, `SEATS`, `ADMIT_RATE`, `ADMIT_BURST`, `MAX_ACTIVE`, `HOLD_TTL_SEC`.

## Invariant checked by `/admin/verify/:id`
`booked ≤ total`, no duplicate seats, and (when quiescent) `booked + redisFree + heldSeats == total`.

## Honest notes
* Redis is the fast path and may lose state; MongoDB's unique index `(itemId, seatId)` is the final arbiter.
* Event bus is at-least-once; "exactly-once booking" = idempotent webhook + unique index + consumer dedupe.
* `userId` is client-supplied (demo). Put real auth in front for production.
* Swap Redis Streams for Kafka by replacing `src/relay.js` only (outbox contract is unchanged).
* The LangGraph agent is an optional ops tool; the booking path uses no LLM.
