# 04 — Link: WebSocket, HTTP and what a bad link does

## What you will learn

- Justify protocol choice from data characteristics: WebSocket for telemetry and video, HTTP
  for a still image.
- Read a raw HTTP request — request line, headers, body, length — and say what a partial
  transfer corrupts.
- Design an application framing scheme and name its failure modes.
- Explain backpressure, heartbeat and backoff as one reliability mechanism.

## Why it matters on a satellite

A spacecraft has two kinds of traffic. Commands and telemetry are small, frequent and
latency-sensitive; payload images are large, bursty and tolerant of delay. In orbit those
become the TT&C link and the payload downlink. On this prototype the same distinction shows
up as WebSocket for the live stream and HTTP for the image file. Learning when each fits is
the point.

## Concept

**Two protocols, one reason each.** WebSocket keeps one full-duplex connection open, with
tiny framing overhead, so it suits telemetry, video and commands. HTTP is request/response,
so it suits a file that is sent once and acknowledged. A photo goes over HTTP `POST /upload`
to port 8080 with the filename in `X-File-Name`, the synchronised telemetry in
`X-Sensor-Data`, and the JPEG as the body. Telemetry, video and commands share one WebSocket
connection instead.

**Binary frames need a type byte.** Text frames carry JSON. Binary frames carry one leading
byte — `0x01` for video, `0x02` for a photo — followed by the JPEG. One connection, three
frame types, distinguished by a single byte. A framing scheme like this cannot detect
corruption on its own: there is no sequence number and no checksum, so a damaged frame shows
up as a broken image, not a rejected packet.

**Backpressure is a drop policy.** A video frame is skipped when the send queue already holds
more than five items, and the queue is flushed on reconnect. The alternative — queueing
without bound — grows memory until the board fails. Dropping the newest frame is the correct
choice because an old frame has no value.

**Heartbeat and backoff keep the connection honest.** The sender pings every 30 s and drops
the connection if no pong arrives in 20 s; the relay uses 15 s and 5 s. On reconnect, the
delay doubles from a base value with a random component, so several devices do not reconnect
in lockstep and storm the network. Upon reconnect each node re-registers its identity and
resumes.

**A raw request is a state machine.** The relay parses the request line and headers by hand,
reads exactly `Content-Length` bytes into `/images/`, and deletes the partial file if the
transfer falls short. Reading an HTTP request yourself — not through a library — is what
makes the protocol concrete.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/sender/websocket.cpp` | Client loop, commands, telemetry and video send | `wsClientTask()`, `sendFrameViaWS()`, `wsSendTask()` |
| `code/sender/transmitter.cpp` | Photo upload over HTTP | `transmitTask()` |
| `code/receiver/tcp_server.cpp` | Upload endpoint, raw HTTP parse | `parseHTTPRequest()`, `tcpServerTask()` |
| `code/receiver/websocket.cpp` | Relay WebSocket client, photo forward | `wsClientTask()`, `sendPhotoViaWS()` |

| Constant | Value | Where |
|---|---|---|
| Video type byte | `0x01` | `sender/websocket.cpp` |
| Photo type byte | `0x02` | `receiver/websocket.cpp` |
| Video drop threshold | > 5 queued | `sendFrameViaWS` |
| Send queue depth | 10 | `sender.ino` |
| Heartbeat (sender) | 30 s / 20 s | `sender/websocket.cpp` |
| Heartbeat (relay) | 15 s / 5 s | `receiver/websocket.cpp` |
| Upload port | 8080 | `receiver/config.example.h` |

## Do this

1. **Read a request.** Run the system, trigger a capture, and log the raw bytes the relay
   receives before parsing. Reconstruct the request line, the three custom headers and the
   `Content-Length`, and check the body length against it.
2. **Break the link.** Disconnect the access point while streaming and watch the queue depth
   and the drop threshold in the serial log. Record how long the sender takes to declare the
   link dead and what it does to the queue.
3. **Frame the frames.** In the console, dump the first byte of each binary message for a
   minute and confirm you see only `0x01` and `0x02`.
4. **Add integrity.** Add a two-byte sequence number to the binary frame and count gaps at
   the console over ten minutes. Report how many frames the current scheme silently loses.
5. **Compare protocols.** Write down, for telemetry, video and a photo: which protocol, which
   direction, and why. Defend the answer in one line each.

| Measurement | Value | Unit |
|---|---|---|
| Time to declare link dead | | s |
| Frames dropped during outage | | frames |
| Binary frames of type 0x01 / 0x02 | | counts |
| Sequence gaps over 10 min | | frames |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| Two frames interleaved on the wire | Two tasks wrote the socket without the mutex | Ordered access to a shared handle |
| Queue grows without bound | No drop policy | Bounded queues require a discard rule |
| Truncated image on the SD card | Transfer ended short of `Content-Length` | A partial write is worse than no write |
| Stale connection never detected | No heartbeat | Ping/pong is liveness, not data |
| Devices reconnect in a burst | No jitter in backoff | Randomised delay prevents storms |

## Check yourself

1. Why does telemetry use WebSocket while a photo uses HTTP? State the data characteristic
   that decides each.
2. What does a one-byte type prefix let the receiver do, and what failure can it not detect?
3. Why is the queue flushed on reconnect rather than drained?
4. What does exponential backoff with jitter prevent?
5. The relay deletes a partial file on a short transfer. Why is that better than keeping it?

## What's next

The photo arrives at the relay and must live somewhere before it is forwarded. Module 05 asks
how the relay stores it, names it, and why it forwards instead of streaming.
