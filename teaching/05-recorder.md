# 05 — Recorder: store now, downlink later

## What you will learn

- Pair a payload product with its metadata so the record stays interpretable after the fact.
- Design a file and directory scheme that survives a reboot and grows without collision.
- Compute recorder occupancy from image size, capture cadence and mission duration.
- Explain what store-and-forward buys, and what it costs in latency.

## Why it matters on a satellite

A satellite is not above the ground station all the time. During a pass the link is there;
for the rest of the orbit it is not. So payload data is written to a solid-state recorder and
downlinked on a schedule — store-and-forward — rather than streamed live. The relay node in
this prototype plays that recorder: it accepts an image, writes it with its telemetry, and
forwards it when the link is available.

## Concept

**SPI, not I2C.** The SD card talks SPI: four data lines (CS 5, MOSI 13, MISO 12, SCK 14)
and no addressing, so it is faster than I2C and, for bulk storage, the right tool. I2C won the
sensor bus on convenience; SPI wins here on throughput.

**A record is two files.** Each capture is stored twice under one stem: `/images/photo_N.jpg`
holds the image, `/sensor_data/photo_N.json` holds the telemetry taken at the same instant.
A photograph without its sensor data is useless for analysis; pairing them by name is what
keeps the two tied after the fact. The relay also serves `/latest_photo`, `/photos` and
`/sensor_data` on port 80, so stored data is retrievable without the backend.

**Store-and-forward is a schedule.** The relay writes to the SD card, answers `200 OK`, and
only then forwards the image over WebSocket as a `0x02` frame. Forwarding is best effort:
images above 100 KB are not pushed. Storing before forwarding means a capture survives a
temporary link failure — the trade-off is that the operator sees the image after the write,
not instantly.

**Occupancy is arithmetic.** A 12 KB image every 5 minutes is 12 × 12 = 144 KB per hour,
about 3.5 MB per day, about 1.3 GB per year. A 4 GB card holds roughly 330 000 such images.
The calculation is simple; stating it before launch, instead of discovering a full card in
orbit, is the discipline.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/receiver/sd_card.cpp` | SPI init, directory creation, listings | `initSDCard()`, `getPhotoListJson()` |
| `code/receiver/tcp_server.cpp` | Accept upload, write image and JSON | `tcpServerTask()`, `parseHTTPRequest()` |
| `code/receiver/http_server.cpp` | Serve stored files | `httpServerTask()` |
| `code/receiver/websocket.cpp` | Forward the photo as `0x02` | `sendPhotoViaWS()` |

| Constant | Value | Where |
|---|---|---|
| SPI pins | CS 5, MOSI 13, MISO 12, SCK 14 | `receiver/config.example.h` |
| Directories | `/images`, `/sensor_data` | `sd_card.cpp` |
| Naming | `photo_N.jpg` + `photo_N.json` | `tcp_server.cpp` |
| Forward cap | 100 KB | `receiver/websocket.cpp` |
| File server port | 80 | `receiver/config.example.h` |

## Do this

1. **Inspect a record.** Trigger a capture, then pull `/photos` and `/sensor_data` from the
   relay. Confirm the image and its JSON share a stem, and read the JSON back into a table.
2. **Compute occupancy.** Measure a typical image size, pick a capture cadence, and compute
   storage per hour, per day and per year. Then compute how many images a 4 GB card holds.
3. **Design a schedule.** Instead of forwarding immediately, store images and forward them at
   one per ten seconds. Explain what the operator sees and what the recorder now guarantees.
4. **Find the cap.** Capture an image above 100 KB and confirm it is stored but not forwarded.
   State why the cap exists and what it protects.
5. **Recover a record.** Power-cycle the relay mid-session and confirm the stored images
   survive. Explain which part of the system must be durable and which can be volatile.

| Measurement | Value | Unit |
|---|---|---|
| Typical image size | | KB |
| Storage per day | | MB |
| Images per 4 GB card | | images |
| Image above 100 KB forwarded? | | yes/no |
| Records surviving reboot | | images |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| `SD Card init failed` | Wrong pins, power, or no card | SPI wiring and card detection |
| Upload fails with 500 | Directory missing | Create directories at boot |
| File truncated or unreadable | Write short of `Content-Length`, or no close | A partial write corrupts the record |
| Large image never appears at console | Exceeded the 100 KB forward cap | Best-effort forwarding has a bound |
| Card full | No overwrite policy | Capacity must be planned, not assumed |

## Check yourself

1. Why is the sensor data stored next to the image, and what would break if it were not?
2. Why does the relay store first and forward second, rather than forward and then store?
3. A 12 KB image every 5 minutes: state bytes per hour and images per 4 GB card.
4. Why does SPI, not I2C, carry the SD card traffic?
5. What is the operator-visible cost of store-and-forward?

## What's next

The relay forwards the photo, and the sensors stream telemetry, to a backend that must know
which connection is which. Module 06 asks how the ground segment registers roles and fans the
data out to every operator.
