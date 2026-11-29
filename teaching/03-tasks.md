# 03 — Tasks: one processor, several deadlines

## What you will learn

- Assign tasks to cores and priorities, and predict what preempts what.
- Choose between a queue, a task notification, a mutex and suspension for a given
  interaction.
- Bound every buffer and name the drop policy when the bound is reached.
- Explain static versus dynamic allocation and where fragmentation comes from.

## Why it matters on a satellite

A spacecraft runs many jobs on few processors under a hard memory limit. The onboard
computer must poll sensors, capture images, run the radio and answer commands without any
one job starving another or exhausting memory. FreeRTOS on the ESP32 is a real-time
scheduler — the same family of machinery used on flight software — and this module is where
the prototype teaches the discipline behind it.

## Concept

**A task is a job with a priority.** The scheduler runs the highest-priority task that is
ready; a higher priority preempts a lower one. This prototype creates seven tasks and pins
them to cores by workload character: Core 0 takes the I/O-bound work (command handling,
WebSocket client, send drain, photo upload), Core 1 takes the compute- and timing-sensitive
work (frame capture, sensor polling, photo capture). Priorities run 4, 3, 2, 2, 2, 1, 1 — the
WebSocket client outranks everything because a starved network task drops the link.

**Queues move data between tasks.** Three bounded queues carry the streams: 5 photo packets,
5 frame pointers, 10 outgoing WebSocket items. Bounded is the point: when a queue fills, the
producer drops the newest item instead of blocking or growing without limit. Dropping
outdated data is the correct behaviour under congestion — old frames are worthless anyway.

**Notifications signal events.** The photo task blocks on a notification and wakes when a
capture command arrives. Blocking costs nothing; polling costs CPU. The frame task is
suspended while the link is down, so the node stops generating frames nobody can send, and is
resumed at the fixed rate on reconnect.

**Mutexes protect shared resources.** Four of them guard the I2C bus, the Wi-Fi stack, the
frame index and the WebSocket handle. The I2C bus cannot serve two transactions at once; the
Wi-Fi stack is not reentrant; the frame index and the socket must not be touched by two tasks
simultaneously. Each mutex exists because one specific resource would corrupt without it.

**Memory is planned, not left to chance.** Two 25 KB frame buffers are allocated in PSRAM
up front. Still images are allocated from the PSRAM heap when captured and freed after
upload; because captures are infrequent the heap recovers between them. A heap integrity
check runs every 30 s. The contrast is the lesson: static for what is constant, dynamic for
what is rare.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/sender/sender.ino` | Task creation, core pinning, object creation | `createFreeRTOSObjects()`, `createAndStartTasks()` |
| `code/sender/globals.h` | Structures and shared handles | `SensorData`, `FrameBuffer`, queue and mutex handles |
| `code/sender/sensors.cpp` | The periodic sensor task | `sensorTask()`, `safeReadSensorData()` |
| `code/sender/camera.cpp` | The capture and frame tasks | `captureFrameTask()`, `captureTask()` |
| `code/sender/websocket.cpp` | The client loop and send drain | `wsClientTask()`, `wsSendTask()` |

| Task | Core | Priority | Role |
|---|---|---|---|
| `wsClientTask` | 0 | 4 | WebSocket client loop |
| `captureFrameTask` | 1 | 3 | Grab and send frames |
| `wsSendTask` | 0 | 2 | Drain the send queue |
| `transmitTask` | 0 | 2 | Photo upload |
| `sensorTask` | 1 | 2 | Periodic sensor poll |
| `commandTask` | 0 | 1 | HTTP server |
| `captureTask` | 1 | 1 | Single photo capture |

## Do this

1. **Map the schedule.** From the table above, write down which task preempts which on each
   core, then confirm one pair by adding a debug print when both run in the same tick.
2. **Add a task.** Create a heartbeat task that blinks an LED or prints every second at
   priority 1 on core 0. Verify it runs, then raise it to priority 5 and describe what changes.
3. **Move a task.** Move `sensorTask` to core 0 at priority 2 and measure the sensor interval
   jitter against the nominal 3 s. Explain the difference from the Core 1 placement.
4. **Watch the queues.** Add a print of `uxQueueMessagesWaiting` for the three queues every
   second while streaming. Note which queue fills first and what the code does at the bound.
5. **Watch memory.** Print `ESP.getFreeHeap()` and `ESP.getFreePsram()` every 5 s for ten
   minutes of streaming and captures. Confirm the heap stays flat.

| Measurement | Value | Unit |
|---|---|---|
| Sensor interval jitter, Core 1 | | ms |
| Sensor interval jitter, Core 0 | | ms |
| Peak queue depth | | items |
| Free heap, start / end | | bytes |
| Free PSRAM, start / end | | bytes |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| Board resets with a watchdog message | A task starved or blocked without yielding | Tasks must release the CPU |
| A high-priority task runs forever | It never blocks or delays | A scheduler is cooperative in the gaps |
| Queue fills and frames vanish | Drop policy reached its bound | Bounded queues discard by design |
| Random crash under load | Stack overflow in a small task | Task stack size is part of the design |
| `malloc` fails after hours | Heap fragmentation | Static allocation where size is constant |

## Check yourself

1. Which task preempts `captureTask`, and why does that ordering exist?
2. A frame is produced every 66 ms. If the send queue holds 10 and five are pending, what
   happens to the next frame, and why is that the right behaviour?
3. For each of these, name the mechanism used and why: waking the photo task, guarding the
   I2C bus, moving frames between capture and send, stopping frames while offline.
4. Why are the two frame buffers allocated once at boot, while a photo is allocated on demand?
5. Why does the node suspend the frame task instead of just dropping frames when offline?

## What's next

The scheduler produces data and hands it to a queue. Module 04 asks what happens to that data
on its way to the backend, and what the system does when the link breaks.
