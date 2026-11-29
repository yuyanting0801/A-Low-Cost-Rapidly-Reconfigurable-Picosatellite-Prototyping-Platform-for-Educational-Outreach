# 02 — Camera: an imaging payload on a desk

## What you will learn

- Separate a payload's control interface (SCCB) from its data interface (DVP).
- Size a frame buffer from resolution, colour depth and compression, and compute the
  resulting bit rate.
- Trade JPEG quality against bytes per frame, and explain why the frame is copied and
  returned instead of held.
- Spot the gap between a nominal frame period and a claimed frame rate.

## Why it matters on a satellite

The imaging payload dominates the data budget of most missions. Everything downstream —
downlink bandwidth, storage size, scheduling — is sized against the payload's output. If
you do not know how many bytes one frame costs and how fast frames are produced, you cannot
design the recorder or the link. The OV2640 here is a stand-in for any camera payload: the
optics and the flight lens are absent, but the data-handling problem is the same.

## Concept

**Two interfaces.** The camera has two buses. The SCCB pins (SIOD/SIOC) configure the sensor
— resolution, pixel format, quality — with register writes. The DVP bus carries pixels: eight
data lines plus PCLK (pixel clock), VSYNC (frame start) and HREF (line valid), driven by a
20 MHz XCLK. Configuring is slow and rare; pixels are fast and constant. Keep them separate
in your head because the code does.

**How much data.** A QVGA frame is 320 × 240 = 76 800 pixels. As raw RGB565 that is two bytes
per pixel, about 150 KB per frame. The hardware JPEG encoder compresses this to tens of
kilobytes — at the configured quality 18, typically 20–40 KB depending on the scene. That is
the whole point of JPEG on a payload: the optics see the same scene, but the downlink sees a
fraction of the bytes.

**Bit rate is the product.** At one frame every 66 ms the node produces about 15 frames per
second; at 30 KB each that is roughly 450 KB/s, about 3.6 Mbit/s. Change quality or frame rate
and the number moves linearly. This product — frames per second × bytes per frame — is the
number every later module is sized against.

**A number worth checking.** The code sets `pdMS_TO_TICKS(66)` and the comment next to it says
"~20 fps". 66 ms is about 15 fps; 20 fps needs 50 ms. Measure what the node actually achieves
and decide which statement is right. This kind of mismatch between a comment, a paper and a
measured number is ordinary engineering; the skill is noticing it.

**Why copy the frame.** The driver owns its frame buffer and needs it back to capture the next
frame. The code copies the JPEG into one of two preallocated 25 KB buffers in PSRAM, then
returns the driver buffer at once. A frame larger than 25 KB is dropped rather than
reallocated. The copy exists because the sending path outlives the driver buffer.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/sender/camera.cpp` | Init, frame grab task, photo capture task | `initCamera()`, `captureFrameTask()`, `captureTask()` |
| `code/lib/camera_pins.h` | Pin map for the DVP and SCCB buses | `Y2_GPIO_NUM` … `SIOD_GPIO_NUM` |
| `code/lib/board_config.h` | Camera default configuration | `CAMERA_GRAB_LATEST`, `FRAMESIZE_QVGA` |
| `code/sender/globals.*` | Frame buffer struct and array | `FrameBuffer`, `frameBuffers[NUM_FRAME_BUFFERS]` |

| Constant | Value | Where |
|---|---|---|
| Resolution | QVGA 320 × 240 | `initCamera` |
| Pixel format | JPEG, quality 18 | `initCamera` |
| XCLK | 20 MHz | `initCamera` |
| Frame period | 66 ms | `captureFrameTask` |
| Frame buffers | 2 × 25 KB, PSRAM | `sender.ino`, `camera.cpp` |
| Driver frame buffers | 2 | `initCamera`, `fb_count` |

## Do this

1. **Measure one frame.** In `captureFrameTask`, log `fb->len` for 200 frames. Report the
   distribution: minimum, median, maximum, and what the scene was.
2. **Compute the bit rate.** Multiply median frame size by the measured frame rate. Write the
   number in KB/s and Mbit/s, then check it against the 66 ms period you also measured.
3. **Sweep quality.** Rebuild at `jpeg_quality` 10 and 18, log 100 frames at each, and compare
   median size and the visible artefacts. Plot bytes against quality for a fixed scene.
4. **Find the buffer limit.** Force a scene that produces a frame above 25 KB and confirm the
   drop branch runs. Explain what that branch protects.
5. **Verify the period.** Measure the interval between frame timestamps over a minute and
   compare it with both 66 ms and the "20 fps" comment.

| Measurement | Value | Unit | Condition |
|---|---|---|---|
| Median frame size | | bytes | quality 18, fixed scene |
| Frame size spread | | bytes | min–max |
| Measured frame rate | | fps | |
| Bit rate | | Mbit/s | computed |
| Median size at quality 10 | | bytes | |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| Boot hangs with "No PSRAM" | PSRAM absent or disabled | Frame buffers live in PSRAM by design |
| Frames stutter every few seconds | A competing task shares the core | Capture timing needs isolation (module 03) |
| Occasional blank or partial frames | Frame exceeded 25 KB and was dropped | The buffer is a hard bound, not a soft one |
| Blocky, posterised image | Quality set too low | Bytes per frame traded against fidelity |
| `camera init failed` then restart | Wrong pins, or module not seated | The DVP pin map must match the board |

## Check yourself

1. What travels on the SCCB bus, and what travels on the DVP bus? Why keep them separate?
2. A QVGA RGB565 frame is 150 KB raw. At quality 18 the JPEG is about 30 KB. State the
   compression ratio and why the payload wants it.
3. What is the bit rate at 15 fps and 30 KB per frame? At 20 fps?
4. Why is the JPEG copied into a PSRAM buffer before the driver frame is returned?
5. The comment says "~20 fps" and the period is 66 ms. Which is consistent, and how would you
   settle it?

## What's next

Now you have a producer that emits tens of kilobytes at a steady rate, plus a sensor task
that needs the I2C bus periodically. Two producers, one processor, several deadlines. Module
03 asks how they share the machine.
