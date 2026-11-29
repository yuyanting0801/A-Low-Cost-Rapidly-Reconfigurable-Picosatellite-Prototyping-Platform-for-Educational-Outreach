# 07 — Console: a display an operator can trust

## What you will learn

- Validate data at the boundary and define the valid range for every quantity.
- Align timestamps from three different clocks: device uptime, server epoch, browser now.
- Explain why a bounded window with fixed axes is a correctness choice, not a style choice.
- Describe the full path of an operator command down to a physical sensor read.

## Why it matters on a satellite

The console is the only place telemetry, imagery and commands meet a human. An operator
makes decisions from it, so it must not lie: a value out of range, a trend that looks calm
because the axis rescaled, or a leaked object URL that slowly freezes the page are all
failures of the ground segment, not the spacecraft. This module is about the correctness of
presentation.

## Concept

**Validate at the boundary.** The console checks every reading against a hard range before it
reaches a chart or tile: temperature −40…80 °C, humidity 0…100 %, UV 0…20, illuminance
0…20 000 lx, acceleration within ±8 g. A failed read arrives as `-999` and is discarded here.
Validation at the edge means bad data never propagates into a display or a saved record.

**Three clocks, one timeline.** The sensor stamps readings in seconds since boot, the backend
re-timestamps them in Unix seconds, and the browser has its own clock. The console converts
milliseconds to seconds, and the charts plot "seconds ago" from the browser's now. Getting
the unit wrong — ms treated as s — shifts every point by a factor of a thousand, and no
amount of chart polish fixes it.

**Fixed axes are a decision.** The charts use a 30-point sliding window with fixed ranges.
Auto-scaling axes make any trend look dramatic and any calm period look flat; fixed axes mean
a change of 2 °C looks the same on Monday and Friday. Bounded windows keep the render cheap
and the browser stable over long sessions.

**Frames become objects, and objects must be revoked.** Binary frames arrive as an
`ArrayBuffer`; the console slices off the type byte, wraps the JPEG in a `Blob`, and assigns
an object URL. Each new frame revokes the previous URL. Forgetting the revoke leaks memory —
invisible for ten minutes, fatal in a mission-length session.

**A command is a round trip.** The Capture button sends `{"type":"capture"}` over the
WebSocket to the backend, which relays it to the sender, which notifies the photo task. The
resulting image returns the long way through the relay. One click, five subsystems, and a
chain the operator should be able to draw from memory.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/web/index.html` | Page structure and panels | `sensor-panel`, `captureBtn`, `videoStream` |
| `code/web/js/websocket.js` | Connection, routing, reconnect | `connectWebSocket()`, `triggerCapture()` |
| `code/web/js/sensors.js` | Validation, panels, frames and photos | `isValidSensorData()`, `processVideoFrame()` |
| `code/web/js/charts.js` | Sliding-window trends | `initCharts()`, `addDataPoint()` |
| `code/web/js/three3d.js` | 3D acceleration vector | `initThree()`, `updateArrow()` |

| Constant | Value | Where |
|---|---|---|
| Chart window | 30 points | `web/js/config.js` |
| Reconnect base / max | 1 s / 30 s, with jitter | `web/js/config.js` |
| Video type byte | `0x01` | `web/js/websocket.js` |
| Photo type byte | `0x02` | `web/js/websocket.js` |
| Acceleration valid range | ±8 g | `web/js/sensors.js` |

## Do this

1. **Trace the click.** Press Capture and write the full path of the command and of the
   returning image, naming the file or task at each hop. Then confirm one hop in the code.
2. **Feed a bad value.** Temporarily send a reading outside the valid range and confirm the
   console rejects it before any chart updates.
3. **Watch memory.** In the browser, sample the page's memory while streaming for ten
   minutes. Confirm it stays flat, and explain what would happen if object URLs were not
   revoked.
4. **Fix the axes.** Read the fixed axis ranges and explain what each would conceal if it
   auto-scaled. State which range a real operator must never allow to rescale.
5. **Add a magnitude trace.** Plot the acceleration vector magnitude next to the 3D view and
   confirm a stationary board reads 1.00 g ± sensor noise.

| Measurement | Value | Unit |
|---|---|---|
| Round-trip hops, command | | steps |
| Round-trip hops, image | | steps |
| Rejected readings observed | | count |
| Page memory drift over 10 min | | MB |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| Trends look calm but data changed | Axes auto-scaled | Fixed ranges are a correctness choice |
| Page slows over a long session | Object URLs leaked | Revoke every object URL |
| Values off by 1000× | Milliseconds treated as seconds | Timestamp units are part of the data |
| Valid data discarded | Range check too strict | Validate against the sensor spec |
| Photo never appears | Wrong type byte, or frame dropped upstream | Trace the frame end to end |

## Check yourself

1. Why is validation done at the boundary rather than in each chart?
2. Name the three clocks in the system and the conversion the console applies.
3. Why are the chart axes fixed, and what would auto-scaling hide?
4. What is revoked when a new frame arrives, and what happens if it is not?
5. Draw the Capture command's path from click to image, naming each hop.

## What's next

You have seen the whole chain: sense, schedule, send, store, serve, display, command. The
capstone asks you to instrument one end-to-end capture and attribute its latency to a stage —
the same skill, now with the whole system under your hands.
