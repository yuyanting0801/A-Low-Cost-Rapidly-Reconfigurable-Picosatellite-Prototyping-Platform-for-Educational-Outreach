# Study guide

A guide for the student, not the reference manual. It walks through the seven modules of
this prototype in the order a datum moves: sensors, camera, scheduler, link, recorder,
ground segment, console. Each module tells you what you will learn, why it matters on a
satellite, the concept behind it, where it lives in the code, what to do on the bench, what
goes wrong, and how to check yourself.

## The seven modules

| Module | Question it answers |
|---|---|
| [01 — Sensors](01-sensors.md) | How does a spacecraft know its own state? |
| [02 — Camera](02-camera.md) | How much data does an imaging payload produce? |
| [03 — Tasks](03-tasks.md) | How does one processor meet several deadlines at once? |
| [04 — Link](04-link.md) | How does data leave the spacecraft, and what happens when the link fails? |
| [05 — Recorder](05-recorder.md) | Where does data wait when the link is not available? |
| [06 — Ground](06-ground.md) | How does an operator see and command the spacecraft? |
| [07 — Console](07-console.md) | What makes a display trustworthy? |

Each module is self-contained, but the order matters. Module 3 is the pivot: the first two
produce data, the last four move and present it. If you cannot explain the scheduler in
module 3, you will not be able to explain backpressure in module 4.

The quick reference in [`../modules.md`](../modules.md) covers the same seven modules in one
screen each. Read that for orientation, and use this guide to go deep.

## How to use one module

1. **Before the bench**, read *What you will learn*, *Why it matters on a satellite* and
   *Concept*. Read the code in *Where it lives in the code* with the file open.
2. **On the bench**, follow *Do this* and fill in the record table. Record units and
   conditions, not just numbers.
3. **After**, do *Check yourself* in writing, then read *When it goes wrong* and confirm you
   can tell each symptom from each cause.

## What you need before you start

Two assembled nodes on the same 2.4 GHz network, the backend running on a laptop, a serial
terminal that timestamps lines, and the firmware toolchain: Arduino IDE with the ESP32 core,
`ArduinoJson`, and `WebSockets` by Markus Sattler. Build instructions are in the
[main README](../../README.md).

## Vocabulary you will meet in every module

| Flight term | Code term in this repository |
|---|---|
| Onboard computer (OBC) | Acquisition node, `code/sender/` |
| Payload data handling / solid-state recorder | Storage-relay node, `code/receiver/` |
| Housekeeping telemetry | `sensorTask`, `{"type":"sensor"}` |
| Payload downlink | `POST /upload`, then `0x02` frames |
| TT&C uplink | `{"type":"capture"}`, `POST /capture` |
| Store-and-forward | SD write followed by WebSocket forward |
| Ground station / MCS | `code/server/`, ports 5000 and 5001 |
| Operator console | `code/web/`, the browser page |

## What this guide does not cover

Orbital mechanics, attitude determination beyond the gravity vector, RF link budgeting in
dB, radiation and thermal qualification, and flight software standards. The prototype is a
data-handling chain on the ground. It gives you the complete chain from sensor to operator;
it does not put that chain in orbit.
