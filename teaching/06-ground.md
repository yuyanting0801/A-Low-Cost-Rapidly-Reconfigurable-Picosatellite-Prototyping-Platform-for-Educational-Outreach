# 06 — Ground: roles, fan-out, history

## What you will learn

- Design a role handshake and defend a timeout for it.
- Separate the ingest path from the fan-out path, and bound each queue independently.
- Choose SQLite for structured, modest-volume records, and say where it stops working.
- Serve a late-joining client a consistent history without blocking the live stream.

## Why it matters on a satellite

The ground segment is where the spacecraft meets people. It terminates the links, knows
which asset is on each connection, records everything, and presents one consistent picture to
every operator. It is also the place where one slow or faulty client must not degrade the
others. This module is the backend's version of the scheduler in module 03 — the same
concerns, now in an event loop instead of a real-time kernel.

## Concept

**Every connection declares a role.** The first message a client sends is its identity:
`sender`, `receiver` or `frontend`. Silence for 5 s closes the connection. The handshake
exists because the server cannot guess what is on the other end of a socket, and the timeout
exists because a socket that never identifies is a resource leak.

**Ingest and fan-out are separate.** Sender text frames are parsed, re-timestamped, written to
SQLite and broadcast. Binary frames are forwarded untouched to keep latency low. The server
never blocks one path on the other: a slow storage write does not delay a live frame.

**Every client gets its own queue.** Each frontend has a bounded queue of 20 and its own
sender task, so a slow console drops its own frames instead of stalling the others. This is
the same bounded-queue idea from module 03, moved from a FreeRTOS queue to an
`asyncio.Queue`.

**History is two stores.** The last 60 readings sit in an in-memory ring buffer so a newly
connected console receives them immediately as a `history` message. The full series is
persisted in SQLite — a lightweight embedded database that fits structured, modest-volume
records. The memory buffer is fast but small; the database is durable but slower. Use each for
what it is good at.

**Two ports, two jobs.** Port 5001 is the WebSocket hub with the `arduino` subprotocol; port
5000 serves HTTP — the page, `/api/sensor/latest` and `/api/capture`. The division mirrors
the client-side one from module 04: persistent connections for streaming, short requests for
discrete operations.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/server/app.py` | Entry point, both servers | `main()`, `serve()`, `start_http_server()` |
| `code/server/handlers.py` | WebSocket and HTTP handlers | `ws_handler()`, `handle_capture()`, `handle_sensor_latest()` |
| `code/server/connection_manager.py` | Role registry, per-client queues, fan-out | `ConnectionManager`, `broadcast_to_frontends()` |
| `code/server/database.py` | SQLite schema and the memory ring | `init_db()`, `store_sensor_data()`, `sensor_history` |

| Constant | Value | Where |
|---|---|---|
| WebSocket port | 5001 | `server/config.py` |
| HTTP port | 5000 | `server/config.py` |
| Identity timeout | 5 s | `handlers.py` |
| Per-frontend queue | 20 | `server/config.py` |
| In-memory history | 60 readings | `server/config.py` |

## Do this

1. **Watch the handshake.** Connect a raw WebSocket client and send nothing for six seconds.
   Confirm the server closes it, then reconnect and identify correctly.
2. **Prove fan-out isolation.** Open two consoles, throttle one, and confirm the other keeps
   streaming. Note which queue fills and what the code does at the bound.
3. **Read the history message.** Connect a fresh console and capture the first text frame.
   Confirm it carries the last readings and compare with `SELECT` from `sensor_data.db`.
4. **Query SQLite.** Run `SELECT COUNT(*), MAX(timestamp) FROM sensor_history;` and explain
   how the in-memory 60 and the table relate.
5. **Add an endpoint.** Implement `GET /api/history?minutes=30` backed by SQLite and have the
   console request it on reconnect instead of relying on the 60-reading cache.

| Measurement | Value | Unit |
|---|---|---|
| Time to close an unidentified client | | s |
| History entries on fresh connect | | readings |
| Rows in `sensor_history` after 30 min | | rows |
| Console that kept streaming while the other stalled | | yes/no |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| New clients get no history | Cache empty at connect | Seed the cache, or query the database |
| One slow console stalls everyone | Fan-out shares one queue | Per-client queues bound the damage |
| Server memory grows under load | Unbounded queue | Bounded queues with a drop policy |
| A socket hangs forever | No identity or heartbeat timeout | Liveness checks on every connection |
| Event loop freezes | A blocking call in an async handler | Async code must not block |

## Check yourself

1. Why must a client identify itself before anything else, and why is 5 s the right order of
   magnitude for the timeout?
2. Why does each frontend need its own queue rather than one shared queue?
3. What is stored in SQLite and what is kept only in memory, and why the split?
4. Why is a video frame forwarded untouched instead of being parsed?
5. Which port would you use for a one-off status query, and why?

## What's next

The backend delivers telemetry and imagery to the browser. Module 07 asks how the console
turns raw frames into a display an operator can trust — and what can silently corrupt that
trust.
