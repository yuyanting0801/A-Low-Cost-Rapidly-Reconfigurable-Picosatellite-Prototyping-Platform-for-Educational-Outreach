# Ground Pico-Satellite Data-Handling Prototype

Two ESP32 nodes, a Python ground segment and a browser console that together reproduce the
payload chain of a picosatellite. The acquisition node carries the sensor suite and the
camera payload; the storage-relay node receives payload images, stores them, and forwards
them to the ground; the backend classifies connections, persists telemetry and fans data
out to every operator console. Everything runs on the ground over Wi-Fi.

The repository exists to teach the embedded side of that chain. Each directory is one flight
element, and each element carries knowledge a satellite engineer is expected to hold: bus
arbitration, real-time scheduling under memory limits, application framing across an
unreliable link, and the operator's view of the same data.

<img src="images/overview.png" alt="The two nodes and the ground interface: acquisition kit, storage-relay kit, Wi-Fi link, web console" width="100%">

## 1. Flight elements and their ground stand-ins

| Flight element | Stand-in in this repository |
|---|---|
| Onboard computer and payload suite | Acquisition node: ESP32-WROOM-32, OV2640 camera, three I2C sensors |
| Payload data handling and solid-state recorder | Storage-relay node: ESP32 + microSD over SPI |
| Payload downlink (X-band analogue) | Relay → backend WebSocket forwarding over Wi-Fi |
| TT&C uplink | `{"type":"capture"}` command from the console |
| Ground station and mission control system | Python backend: connection registry, fan-out, SQLite history |
| Operator console | Browser HMI: tiles, trends, 3D attitude vector, imagery |

<img src="images/node-acquisition.jpg" alt="Acquisition node: stacked xChips, OV2640 on the camera connector, microSD socket, ESP32-WROOM-32 module" width="380">

The chain is complete end to end; the environment is not. There is no orbital dynamics, no
radiation or thermal-vacuum qualification, and the link is 2.4 GHz Wi-Fi rather than an
allocated RF band.

## 2. System overview

<img src="images/architecture.png" alt="Three layers: acquisition and storage-relay nodes at the bottom, backend in the middle, frontend at the top" width="100%">

Six hops, in order:

1. The sensor task reads AHT21, LTR-390UV and KXTJ3 over the shared I2C bus every 3 s,
   holding the bus mutex for the whole transaction.
2. Telemetry is serialised to JSON, queued, and sent to the backend, which timestamps it,
   appends it to SQLite and broadcasts it to every frontend.
3. The frame task grabs a QVGA JPEG every 66 ms, copies it into a 25 KB PSRAM buffer and
   sends it with a `0x01` type byte.
4. A capture command wakes the photo task through a task notification; it takes one frame
   plus the current sensor reading and posts both to the relay.
5. The relay writes `/images/photo_N.jpg` and `/sensor_data/photo_N.json`, answers `200 OK`,
   then forwards the image to the backend with a `0x02` type byte.
6. The backend pushes each message into a bounded per-console queue; the console decodes the
   frame into an object URL, renders it, and revokes the previous one.

The backend is the only WebSocket server in the system. Both nodes and every console are
clients, which keeps one registry of roles and one fan-out path.

## 3. Teaching map

| Module | Flight subsystem | Embedded concepts | Outcome |
|---|---|---|---|
| `lib/*`, `sender/sensors.cpp` | Payload sensor bus | I2C addressing · register maps · range/rate trade-offs · bus mutex | Configure a sensor from its datasheet; defend its range and rate |
| `sender/camera.cpp` | Imaging payload | DVP timing · JPEG · PSRAM frame buffers · fps vs bandwidth | Size a frame buffer; compute the link budget |
| `sender/sender.ino`, `sender/globals.*` | OBC task architecture | Tasks · priorities · rate ordering · queues · mutexes · core affinity | Place a task; justify its core and priority |
| `sender/websocket.cpp`, `sender/transmitter.cpp`, `receiver/tcp_server.cpp` | TT&C and payload downlink | Framing · type bytes · HTTP POST · backpressure · heartbeat · backoff | Explain WebSocket for telemetry, HTTP for a photo |
| `receiver/sd_card.cpp`, `receiver/http_server.cpp` | Recorder, store-and-forward | SPI · file naming · paired records · capacity policy | Design a downlink schedule for one pass |
| `server/*` | Ground station MCS | Role registration · fan-out · bounded queues · SQLite | Add a service without breaking fan-out |
| `web/*` | Operator console | Validation · time alignment · sliding window · command uplink | Trace one click down to a sensor read |

Each row is a section of **[teaching/modules.md](teaching/modules.md)**: flight analogue, code map,
mechanism, task flow diagram, what to learn, and one change to try. Read them in table order.

For the full treatment, **[teaching/](teaching/README.md)** is a self-paced study
guide: each module explains the concept, maps it to the code, gives a bench lab with a record
table, lists the ways it fails, and ends with self-check questions.

## 4. End-to-end lab: one capture command

<img src="images/flow-websocket.png" alt="WebSocket session: identification, heartbeat loop, telemetry and video upload, release command, image return" width="620">

<img src="images/flow-upload-http.png" alt="Upload path: POST /upload with X-File-Name, X-Sensor-Data and Content-Length, SD write, 200 OK" width="480">

Log a timestamp at each of these five points, then work out the stage shares yourself:

| Stage | Instrumentation point | What it exposes |
|---|---|---|
| Capture | `captureTask` before and after `esp_camera_fb_get` | Sensor and encoder time |
| Upload | `transmitTask` around `http.POST` | Request build, TCP handshake, transfer |
| Store | `tcpServerTask` around the SD write | Block size vs card latency |
| Downlink | `ws_handler` on receipt and on broadcast | Parse and fan-out cost |
| Display | `ws.onmessage` in the console | Blob creation and paint |

A failed capture can come from any of the five. A lab report names the stage, not the symptom.

## 5. Operator console

<img src="images/hmi.png" alt="The console at work: status LEDs, live tiles, three trends, 3D acceleration vector, latest photo and live video" width="460">

The console is the end of the chain and the start of the next command. Everything it shows
arrives as WebSocket frames from the backend; everything the operator does leaves as one
JSON message on the same connection.

## 6. Knowledge checklist

**Satellite systems**
- [ ] Trace one payload datum from transducer to operator display, naming the subsystem at each hop.
- [ ] Separate housekeeping telemetry from payload data and explain why they take different paths.
- [ ] Explain store-and-forward, and why a downlink is scheduled rather than continuous.

**Onboard software**
- [ ] Place a task on a core, assign its priority, and defend the resulting schedule.
- [ ] Choose between queue, notification, mutex and suspension for a given interaction.
- [ ] Bound every buffer and name the drop policy at the bound.
- [ ] Explain static versus dynamic allocation and where fragmentation comes from.

**Sensors and payload**
- [ ] Configure a sensor from its register map: range, rate, resolution, mode.
- [ ] Convert raw counts to engineering units and keep the unit attached to the number.
- [ ] Size a frame buffer from resolution, compression and frame rate.

**Communications**
- [ ] Justify WebSocket for telemetry and video, HTTP for a still image.
- [ ] Design a type-byte framing scheme and state its failure modes.
- [ ] Implement backpressure, heartbeat and backoff as one mechanism.

**Ground segment and operations**
- [ ] Register roles and fan out to many consoles without a slow one stalling the rest.
- [ ] Persist a time series and serve history to a late joiner.
- [ ] Measure end-to-end latency stage by stage and attribute a failure to a stage.

## 7. Build and run

Backend, Python 3.9+:

```bash
pip install websockets aiohttp aiohttp-cors
python server/app.py
```

Open `http://<backend-host>:5000`.

Firmware, Arduino IDE with the ESP32 core, `ArduinoJson` and Markus Sattler's `WebSockets`:

1. Copy `sender/config.example.h` to `config.h` and `receiver/config.example.h` to
   `config.h`, then set Wi-Fi credentials, static IPs, gateway and subnet.
2. Put the same addresses in `server/config.py` and `web/js/config.js`.
3. Flash `sender/sender.ino` and `receiver/receiver.ino`.

Both sketches include `../lib/...`, so `lib` stays next to the two sketch folders.

| Port | Node | Service |
|---|---|---|
| 5001 | Backend | WebSocket hub, subprotocol `arduino` |
| 5000 | Backend | HMI page, `/api/sensor/latest`, `/api/capture` |
| 8080 | Relay | `POST /upload` from the acquisition node |
| 80 | Relay | `/latest_photo`, `/photos`, `/sensor_data` |
| 80 | Acquisition | `POST /capture`, `GET /sensor`, `GET /stream` (MJPEG) |

## 8. Repository layout

```
lib/        shared drivers (IWA / ILB / IIA), camera pin map, sensor registers
sender/     acquisition node: camera, sensors, Wi-Fi, HTTP server, WebSocket, uploader
receiver/   relay node: SD card, upload server, file server, WebSocket client
server/     ground segment: config, database, connection manager, handlers, entry point
web/        console: index.html, stylesheet, ES modules (charts, 3D, sensors, WebSocket)
images/     architecture and task-flow figures
teaching/   self-paced study guide, plus the quick-reference walkthrough
```

## 9. Extension tasks

1. **Sequence and CRC.** Add sequencing and a checksum to the binary frames, then quantify
   frame loss instead of inferring it.
2. **Downlink scheduler.** Store images on the relay and forward them at a configured rate
   rather than immediately, so the link sees a schedule.
3. **Power budget.** Sample `ESP.getFreeHeap()` and the radio duty cycle, and build a power
   budget for one orbit from the measured numbers.
4. **Tilt estimation.** Turn the accelerometer vector into roll and pitch, and state why a
   second sensor type is needed for yaw.
5. **Late-join history.** Persist and replay a 30-minute window so a console opened late
   reconstructs the pass.
6. **Image quality ladder.** Run a capture sweep at four JPEG qualities, plot bytes against
   quality, and pick an operating point from the downlink budget.

## 10. Datasheets and further reading

| Component | Datasheet |
|---|---|
| ESP32-WROOM-32 | [Espressif](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf) |
| AHT21 temperature and humidity | [Aosong (ASAIR)](https://www.aosong.com/) |
| LTR-390UV illuminance and UV | [Lite-On](https://optoelectronics.liteon.com/) |
| KXTJ3-1057 accelerometer | [Rohm / Kionix](https://www.rohm.com/products/sensors-mems/accelerometer-ics/kxtj3-1057-product) |

Read the ESP32 I2C and SPI chapters first, then the sensor register maps used in `lib`,
then the paper for the architecture rationale.

## 11. Credits and licence

Drivers in `lib` are adapted from third-party projects:

| Files | Origin | Licence |
|---|---|---|
| `IWA.h`, `IWA.cpp` | [domino4com/IWA](https://github.com/domino4com/IWA) | CC BY-NC-SA 4.0 |
| `ILB.h`, `ILB.cpp` | [domino4com/ILB](https://github.com/domino4com/ILB) | CC BY-NC-SA 4.0 |
| `IIA.h`, `IIA.cpp` | [domino4com/IIA](https://github.com/domino4com/IIA) by Bjarke Gotfredsen | file header states MIT; upstream states CC BY-NC-SA 4.0 |
| `lis2dh12_reg.h` | STMicroelectronics | BSD-3-Clause |
| `camera_index.h`, `camera_pins.h`, `board_config.h` | Espressif ESP32 camera example | Apache-2.0 |

The CC BY-NC-SA 4.0 files carry attribution, non-commercial and share-alike terms: keep the
credit, do not use them commercially, keep adaptations under the same licence.

MIT for the rest of the project — see [LICENSE](LICENSE).
