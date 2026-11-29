# Module walkthroughs

Seven modules, in the order a datum moves: bus, payload, scheduler, link, recorder,
ground segment, console. Each one names its flight analogue, points at the code, states the
mechanism, and ends with what you should be able to do and one change to try.

Figures are the architecture diagrams used in the accompanying paper. They describe the same
system the code implements, with the same names.

![Star topology: every node connects to the backend as a WebSocket client; the acquisition
node also posts images to the relay over HTTP/TCP](../images/topology.png)

![What travels between the nodes: sensor data, video frames and images upward, control
commands down](../images/data-flow.png)

---

## 1. Sensor acquisition — three devices on one bus

![Acquisition task flow: initialise, wait 3 s, take the I2C mutex, read, release, queue](../images/flow-sensors.png)

**Flight analogue.** Housekeeping and attitude sensing. Temperature and humidity stand in for
thermal monitoring of the bus; illuminance and UV index stand in for illumination-dependent
power and for space situational awareness work; the accelerometer supplies the gravity
vector, which yields tilt but not a full attitude solution.

**Code.** `lib/IWA.*` (AHT21), `lib/ILB.*` (LTR-390UV), `lib/IIA.*`
(KXTJ3-1057, with LIS2DH12 detection), `sender/sensors.cpp`.

**Mechanism.** One bus, 100 kHz, SDA 26 and SCL 27, three 7-bit addresses: AHT21 at `0x38`,
LTR-390UV at `0x53`, KXTJ3 at `0x0F`. The AHT21 returns 20-bit raw counts, converted in the
driver as `raw / 0x100000 * 200 - 50` for temperature and `raw / 0x100000 * 100` for
humidity. The accelerometer driver switches the device out of standby to force a fresh
conversion on each read, then returns it to standby. Each device is initialised with up to
three retries; after that the sensor task reads every 3 s inside one mutex-protected
transaction, so a task that loses the bus cannot interleave half a frame of data. A failed
read is reported as `-999` and filtered by the console.

**Learn.**
- Map a datasheet register table to driver calls: control register, measurement command,
  data registers, status register.
- Explain why a full-scale range and an output data rate are chosen together, and what
  resolution each choice costs.
- Convert raw counts to engineering units and carry the unit through to the display.
- Justify a mutex over a queue for a bus that cannot serve two transactions at once.

**Try.** Change the accelerometer full scale from ±2 g to ±8 g and re-measure the noise
floor at rest. State the resolution you lose.

---

## 2. Imaging payload — frame capture and compression

![Capture task: wait for command, acquire image, copy to cache, build the HTTP POST](../images/flow-capture.png)

**Flight analogue.** A COTS imaging payload: fixed optics, hardware JPEG encoder, limited
frame buffer, downlink bandwidth as the binding constraint.

**Code.** `sender/camera.cpp`, `lib/camera_pins.h`, `lib/board_config.h`.

**Mechanism.** The OV2640 is configured for QVGA (320 × 240), JPEG, quality 18, 20 MHz XCLK,
two frame buffers in PSRAM, `CAMERA_GRAB_LATEST`. The DVP bus carries eight data lines plus
PCLK, VSYNC and HREF; the SCCB pins are a second, separate control bus. The frame task runs
on a 66 ms period and copies each frame into a preallocated 25 KB buffer, so the driver
frame is returned at once while the copy is still queued for transmission. Frames larger
than the buffer are dropped rather than reallocated.

**Learn.**
- Separate a payload's control interface from its data interface.
- Size a frame buffer from resolution, compression ratio and worst-case scene content.
- Trade JPEG quality against bytes per frame, and bytes per frame against achievable fps.
- Explain why the driver frame is copied and returned instead of held.

**Try.** Drop `jpeg_quality` from 18 to 10, log `fb->len` for 100 frames at both settings,
and plot the bandwidth you saved against the artefacts you introduced.

---

## 3. Onboard task architecture — a schedule under constraints

![Two cores, seven tasks, priorities 4 down to 1, communication on core 0 and acquisition on core 1](../images/tasks.png)

![ESP32 dual-core roles: protocol CPU carries the Wi-Fi and TCP/IP stack, application CPU takes the payload work](../images/dual-core.png)

**Flight analogue.** The onboard computer's software architecture: several periodic and
event-driven jobs sharing one processor, with hard bounds on memory and latency.

**Code.** `sender/sender.ino`, `sender/globals.h`, `sender/globals.cpp`.

**Mechanism.** Seven tasks, split by workload character. Core 0 carries the I/O-bound work —
command handling, the WebSocket client loop, the send drain and the photo upload. Core 1
carries the compute- and timing-sensitive work — frame capture, sensor polling, photo
capture. Priorities run 4, 3, 2, 2, 2, 1, 1, so the network client preempts everything and
the background jobs yield. Three bounded queues carry the streams: 5 photo packets, 5 frame
pointers, 10 outgoing WebSocket items. Four mutexes guard the I2C bus, the Wi-Fi stack, the
frame index and the WebSocket handle. The photo task blocks on a notification rather than
polling; the frame task is suspended while the link is down.

**Learn.**
- Assign priorities by period and criticality, and state what preempts what.
- Choose between a queue, a task notification and a mutex for a given interaction.
- Bound every buffer, name the drop policy, and name the resource each mutex protects.
- Explain why capture and transmission are separated by a queue instead of a function call.

**Try.** Move `sensorTask` to core 0 at priority 2, run for ten minutes, and compare the
telemetry interval jitter against its nominal 3 s period.

---

## 4. Link layer — one connection, two protocols, three frame types

![Video task: suspend while the link is down, copy frames into the circular buffer, discard
the frame when the send queue is blocked](../images/flow-video.png)

![HTTP polling versus one WebSocket connection](../images/http-vs-websocket.png)

**Flight analogue.** TT&C plus payload downlink. The command path is small, bidirectional
and latency-sensitive; the payload path is large, bursty and tolerant of delay.

**Code.** `sender/websocket.cpp`, `sender/transmitter.cpp`,
`receiver/tcp_server.cpp`, `receiver/websocket.cpp`.

**Mechanism.** Telemetry, video and commands share one WebSocket connection. Text frames
carry JSON; binary frames carry a one-byte type (`0x01` video, `0x02` photo) followed by the
JPEG. A photo takes a different route: HTTP `POST /upload` to port 8080, with the filename in
`X-File-Name`, the synchronised telemetry in `X-Sensor-Data`, and the JPEG as the body. The
relay parses the request line and headers by hand, reads exactly `Content-Length` bytes into
`/images/`, and deletes the partial file if the transfer falls short. Backpressure is a
threshold, not a retry: a video frame is skipped when the send queue already holds more than
five items, and the queue is flushed on reconnect. Heartbeat runs at 30 s ping / 20 s pong
timeout on the acquisition node and 15 s / 5 s on the relay, with automatic reconnection.

**Learn.**
- Justify protocol choice from data characteristics rather than fashion.
- Design an application framing scheme, and say what it cannot recover from.
- Read a raw HTTP request: request line, headers, body, length.
- Implement backpressure as a drop policy and prove memory stays bounded.
- Explain heartbeat, timeout and exponential backoff as one reliability mechanism.

**Try.** Add a two-byte sequence number and a CRC-16 to the binary frame, then measure how
many corrupted frames the current scheme would have shown as broken images.

---

## 5. Recorder and store-and-forward — the downlink that waits

![Relay node: ESP32-WROOM-32, microSD socket, camera connector left unused](../images/node-relay.jpg)

![Relay task: accept the POST, create the image file, write it, create the JSON, write the telemetry](../images/flow-store.png)

**Flight analogue.** The payload data-handling unit and its solid-state recorder: data
arrives faster than the link can carry it, so it is stored and downlinked when the link is
available.

**Code.** `receiver/sd_card.cpp`, `receiver/http_server.cpp`,
`receiver/tcp_server.cpp`.

**Mechanism.** SPI at CS 5, MOSI 13, MISO 12, SCK 14; two directories created at boot,
`/images` and `/sensor_data`; each photo stored as `photo_N.jpg` with its telemetry as
`photo_N.json` under the same stem. The relay also serves `/latest_photo`, `/photos` and
`/sensor_data` on port 80, so a stored image is retrievable without the backend. Forwarding
is best effort: images above 100 KB are not pushed over WebSocket.

**Learn.**
- Pair a payload product with its metadata so the record stays interpretable afterwards.
- Design a file naming and directory scheme that survives a reboot.
- Compute recorder occupancy from image size, capture cadence and mission duration.
- Describe what store-and-forward buys and what it costs in latency.

**Try.** Compute how many 12 KB images fill a 4 GB card, then implement oldest-first
overwrite and state which mission phase that policy would lose.

---

## 6. Ground segment — roles, fan-out, history

![Backend and frontend: WebSocket server, connection manager, SQLite store, 60-point circular buffer](../images/backend-frontend.png)

**Flight analogue.** The mission control system: it terminates links, knows which asset is
which, records everything, and presents one consistent picture to every operator.

**Code.** `server/app.py`, `server/handlers.py`,
`server/connection_manager.py`, `server/database.py`.

**Mechanism.** Two ports: 5001 for WebSocket with the `arduino` subprotocol, 5000 for HTTP.
A client declares itself `sender`, `receiver` or `frontend` in its first message; silence for
5 s closes the connection. Sender text frames are parsed, re-timestamped, written to SQLite
and broadcast; binary frames are forwarded untouched to keep latency low. Each frontend gets
its own bounded queue of 20 and its own sender task, so a slow console drops its own frames
instead of stalling the others. The last 60 readings sit in memory, and a newly connected
console receives them immediately as a `history` message. HTTP serves the page,
`/api/sensor/latest` and `/api/capture`.

**Learn.**
- Design a role handshake and defend a timeout for it.
- Separate the ingest path from the fan-out path, and bound each queue independently.
- Choose SQLite for structured, modest-volume records and say where it stops working.
- Serve a late-joining client a consistent history without blocking the live stream.

**Try.** Add `GET /api/history?minutes=30` backed by SQLite, and have the console request it
on reconnect instead of relying on the 60-reading cache.

---

## 7. Operator console — from raw frames to a decision

![The console: status LEDs, live sensor tiles, three trends, 3D acceleration vector, photo and video](../images/hmi.png)

![3D acceleration vector panel: arrow length is magnitude, direction is the body-frame vector](../images/hmi-3d.png)

**Flight analogue.** The operator's display: the only place where telemetry, imagery and
commands meet a human.

**Code.** `web/index.html`, `web/js/*.js`.

**Mechanism.** Native ES modules, no framework. Chart.js holds a 30-point sliding window with
fixed axis ranges so a trend cannot be rescaled into looking calm. Three.js draws the
acceleration vector with `ArrowHelper`, length clamped and colour mapped to magnitude, with
orbit controls. Binary frames arrive as `ArrayBuffer`; the console slices off the type byte,
wraps the rest in a Blob, assigns an object URL and revokes the previous one. Reconnection
doubles from 1 s up to 30 s with up to 1 s of jitter. Data failing a range check is discarded
before it reaches a chart.

**Learn.**
- Validate at the boundary and define the valid range for every quantity.
- Align timestamps from three different clocks: device uptime, server epoch, browser now.
- Explain why a bounded window plus fixed axes is a correctness choice, not a style choice.
- Describe the full path of an operator command to a physical sensor.

**Try.** Add a live vector-magnitude trace next to the 3D view and confirm that a stationary
board reads 1.00 g ± sensor noise.
