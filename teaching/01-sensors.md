# 01 — Sensors: three devices on one bus

## What you will learn

- Read a sensor datasheet and translate its register map into the driver calls that set
  range, resolution and output data rate.
- Compute an error budget — quantisation against accuracy — and say which one dominates.
- Explain why a shared bus needs mutual exclusion, and quantify how long a task waits for it.
- Diagnose a silent or stale sensor from its signature: no address, wrong address, stale
  conversion, clipped value.

## Why it matters on a satellite

Every satellite measures itself before it does anything else. Temperature and humidity are
housekeeping: they tell you the bus is within its thermal limits. Illuminance and UV feed
the power and payload state. The accelerometer gives the direction of gravity, which is the
start of attitude knowledge. The code here is the same shape as a flight sensor suite: one
bus, several addresses, a read schedule, and error handling when a device stops answering.

## Concept

**One bus, three addresses.** I2C puts a 7-bit address on every transaction, so three
devices share two wires as long as their addresses differ: AHT21 at `0x38`, LTR-390UV at
`0x53`, KXTJ3 at `0x0F`. At 100 kHz a byte costs about 90 µs including the acknowledge, so a
seven-byte read costs about 0.6 ms. The bus is not the expensive part of a measurement.

**Conversion time is the expensive part.** The AHT21 needs about 80 ms per conversion, and
the LTR-390UV needs settling delays of 100 ms and 400 ms for its two channels. One poll of
all three sensors therefore holds the bus for roughly half a second. At the 3 s reporting
period that is about 17 % of the time — and any task that needs the bus in that window
waits, up to the 1000 ms mutex timeout.

**Quantisation is not accuracy.** The AHT21 returns 20 bits across a 200 °C span, so one
count is 200 / 2²⁰ ≈ 0.19 mK. The datasheet accuracy is ±0.3 °C. Resolution is four orders of
magnitude finer than accuracy, so quoting the resolution as if it were precision is the
classic error. Humidity is the same: 20 bits over 100 %RH is about 0.1 %RH per count, against
±2 %RH accuracy.

**Two measurements behind one call.** The LTR-390UV measures illuminance and UV with
different settings — 18-bit at gain 3 for lux, 20-bit at gain 18 for UV — so `getData()`
reconfigures the device between the two, waits, and busy-waits on the status register. One
call is two measurements, which is why this driver is slower than the other two put together.

**What an accelerometer cannot tell you.** At rest the KXTJ3 reads the gravity vector, about
1 g along whichever axis points down. That gives tilt — roll and pitch — and the magnitude of
any extra acceleration, but no heading: yaw is unobservable from one accelerometer. A
spacecraft needs a second sensor type (magnetometer, star tracker, gyro) for full attitude.

**Where the code and the datasheet disagree.** `readSensor_AHTxx()` triggers a conversion and
reads the result immediately, without the 80 ms the datasheet specifies. A read that close to
the trigger returns the previous conversion, so the console temperature can be one sample old.
Find this in the code; the fix is a delay or a status poll, and the lesson is that datasheet
timing is part of the interface.

## Where it lives in the code

| File | Responsibility | Symbols to find |
|---|---|---|
| `code/lib/IWA.cpp` | AHT21 temperature and humidity | `begin()`, `readSensor_AHTxx()`, the two scaling formulas |
| `code/lib/ILB.cpp` | LTR-390UV illuminance and UV | `getData()`, `getLux()`, `getUVI()`, gain and resolution tables |
| `code/lib/IIA.cpp` | KXTJ3-1057, with LIS2DH12 fallback | `whichIMU()`, `axisAccel()`, `enable14Bit()`, standby toggling |
| `code/sender/sensors.cpp` | Initialisation, mutex-protected poll, 3 s task | `initSensors()`, `safeReadSensorData()`, `sensorTask()` |

| Constant | Value | Where |
|---|---|---|
| Bus clock | 100 kHz | `sender.ino`, `Wire.setClock` |
| Sensor period | 3 s | `sensorTask`, `pdMS_TO_TICKS(3000)` |
| Mutex timeout | 1000 ms | `safeReadSensorData` |
| Init retries | 3, 500 ms apart | `initSensors` |
| Accelerometer full scale | ±2 g default | `IIA::begin(range)` |
| Failure sentinel | `-999` | `sensors.cpp`, consumed by `web/js/sensors.js` |

## Do this

Work in pairs. Record every number with its unit and the condition under which it was taken.

1. **Enumerate the bus.** Run an I2C scanner and record the three addresses, matched to their
   part numbers.
2. **Convert by hand.** Add a debug print of the raw AHT21 bytes in `readSensor_AHTxx()`.
   Apply both scaling formulas yourself and compare with the value the library returns.
3. **Measure the poll.** Time `safeReadSensorData()` over ten calls. Report mean and spread,
   then compute the fraction of each 3 s period the bus is held.
4. **Change the range.** Rebuild with the accelerometer at ±8 g. Confirm the resolution drops
   from about 1 mg per count to about 4 mg per count, and that a drop test no longer clips.
5. **Inject a fault.** Disconnect the accelerometer while running. Watch `-999` appear on the
   serial line and then on the console, and explain why the console discards it.

| Measurement | Value | Unit | Condition |
|---|---|---|---|
| Poll duration | | ms | room temperature, still air |
| Bus duty cycle | | % | 3 s period |
| AHT21 raw count | | counts | |
| AHT21 converted by hand | | °C | |
| AHT21 converted by library | | °C | |
| Rest magnitude | | g | board flat |

## When it goes wrong

| What you see | What is happening | What to learn from it |
|---|---|---|
| All three sensors missing | SDA and SCL swapped, or no pull-ups | The bus is electrical before it is software |
| One sensor missing, others fine | Address conflict, or that device unpowered | 7-bit addressing and ACK |
| Readings plausible but frozen | Conversion time ignored; you read the previous result | Datasheet timing is part of the interface |
| Humidity pinned at 100 % | Value clipped at `0x100000` | Saturation is not a fault |
| Acceleration exactly 0, 0, 0 | Device left in standby | Register state and power modes |
| Values jump every other sample | Two tasks on the bus without the mutex | Critical sections |

## Check yourself

1. Why can three devices share one bus? What is the one thing each must be unique in?
2. Why does a 20-bit converter not give 20 bits of accuracy?
3. Compute the LSB in °C for a 20-bit converter over a 200 °C span, and the ratio to ±0.3 °C.
4. A poll holds the bus for 0.5 s every 3 s. State the duty cycle and the longest a capture
   task can be blocked behind it, given the 1000 ms mutex timeout.
5. A classmate says the accelerometer gives attitude. What exactly does it give, and what is
   missing for a full attitude solution?

## What's next

The bus costs half a second per poll and carries a few hundred bytes. The camera produces
tens of kilobytes per frame at twenty frames per second — orders of magnitude more data from
one device. Module 02 asks where that data goes and what it costs.
