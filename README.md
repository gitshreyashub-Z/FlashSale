# FlashSale

High-concurrency flash-sale seat booking engine with Redis atomic holds, MongoDB transactional outbox, and a virtual waiting room.

## Stack (WIP)
- MongoDB 7 replica set (durable source of truth)
- Redis 7 (Lua atomic seat holds + FIFO queue)
- Redis Streams (AOF durable event bus)
- Express / Node 20 backend
