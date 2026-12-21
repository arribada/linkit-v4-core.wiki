How to activate, configure, and deploy a LinkIt V4 / RSPB tracker.

---

# What the Tracker Does

The LinkIt V4 is a GPS/satellite wildlife tracker. Once deployed, it autonomously:

1. Acquires GPS positions at configurable intervals
2. Transmits positions via Argos satellite (or LoRaWAN) — no cellular coverage needed
3. Detects underwater/surface transitions (marine models) and adapts behavior
4. Manages battery life with automatic low-power modes

Data is received through the Argos/Kineis satellite network and made available on the CLS/Kineis web platform.

---

# Board Variants at a Glance

| Tracker | Use Case | Communication | Power Control |
|---------|----------|---------------|---------------|
| **LinkIt V4 SMD** | Marine (turtles, seals) | Argos satellite (SMD) | Reed switch on/off |
| **LinkIt V4 KIM** | Marine / terrestrial | Argos satellite (KIM2) | Reed switch on/off |
| **LinkIt V4 LoRa** | Terrestrial (gateway range) | LoRaWAN | Reed switch on/off |
| **RSPB** | Birds | Argos satellite (SMD) | TPL5111 auto-wakeup |

---

# Power On / Off (LinkIt V4)

The tracker uses a **reed switch** activated by a magnet. Switching on is a plain
3-second hold. Every other action (enter or exit configuration, power off) asks for
a **confirmation gesture**: hold, release, then re-engage the magnet **within
3 seconds**.
<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/c7ccf2ff-038e-4747-8975-46104ee5374c" />

The LEDs described in this section (magnet, gestures, boot, power-down, configuration)
always light, whatever `LED_MODE` says. `LED_MODE` only gates the operational
events (GNSS, Argos TX, surface and dive).

## Power On (from Off state)

1. Place the magnet on the reed switch area: the LED turns **solid white**
2. Hold for **3 seconds**: the tracker boots and the LED **flashes white quickly**
3. **Take the magnet away**
4. The LED **flashes green** for 5 s (battery OK; **flashing yellow** if the battery
   is low), then goes off: the tracker is in operational mode

There is no confirmation gesture at power-on. If you take the magnet away before the
3 seconds, the LED goes off and the count is lost; put the magnet back to start a new
3-second hold. Without a completed hold within 30 s, the tracker goes back to sleep.

> **Do not keep the magnet on after the white flashing starts.** About 3 s after
> boot the hold counts as a configuration gesture: the LED **flashes blue
> quickly**, and releasing then re-engaging the magnet puts the tracker in
> **configuration mode** instead of operational mode. If you see the blue blink,
> take the magnet away and wait 3 s without touching it: the gesture is cancelled
> and the tracker goes on to operational mode.

## Enter Configuration Mode (from Operational state)

1. Place the magnet: the LED turns **solid white** (magnet detected)
2. Hold for **3 seconds**: the LED **flashes blue quickly** (config confirmation)
3. Release the magnet: the blue blink continues
4. Re-engage **within 3 seconds** to confirm
5. The LED **flashes blue** (slow): BLE advertising has started, no phone connected
   yet. It turns **solid blue** once a phone is connected

## Exit Configuration Mode

1. Place the magnet while in configuration: the LED turns **solid white**
2. Hold for **3 seconds**: the LED **flashes green quickly** (exit config confirmation)
3. Release the magnet: the green blink continues
4. Re-engage **within 3 seconds** to confirm
5. The LED **flashes green** for 5 s, then goes off: the tracker is back in
   operational mode

> **BLE is switched off on exit** (fixed 2026-08-26). Until that fix, leaving
> configuration **while a phone was connected** left the beacon advertising
> permanently: `stop()` requests an *asynchronous* disconnect, the disconnect event
> landed after the state change, and the SDK advertising module restarted
> advertising on it, with an unlimited duration, so it never stopped again. With
> no client connected the bug did not show, which is why it looked intermittent.
> Deployed devices on older firmware keep a BLE radio advertising at a 40 ms
> interval for the whole mission: a silent battery drain on a sealed unit, and the
> tracker stays discoverable and connectable in the field.

## Power Off

1. Place the magnet: the LED turns **solid white**
2. At **3 seconds** the LED **flashes blue quickly**: this is the configuration
   prompt, **keep holding**
3. At **6 seconds** the LED **flashes red quickly** (power-off confirmation)
4. Release the magnet: the red blink continues
5. Re-engage **within 3 seconds** to confirm
6. The LED **flashes white very quickly** for 5 s (shutting down)
7. **Take the magnet away**: while it is still there, the LED **blinks magenta
   slowly** (one short flash per second)
8. The LED goes off: the tracker is in storage

> **Timeout:** if you don't re-engage within 3 seconds, the action is cancelled and
> the tracker returns to its previous state (LED off in operational mode, slow blue
> blink in configuration).

> **Step 7 is not optional.** The confirmation in step 5 leaves the magnet on the
> case, and the same magnet satisfies the 3-second power-**on** hold about 9.5 s
> later: the tracker used to come straight back up and go into the storage box
> running a full GNSS schedule, looking switched off. It now waits (up to 60 s,
> slow magenta blink) for the magnet to leave before entering storage. If the
> magnet is still there after 60 s (or the reed is stuck active), the tracker
> **switches back on**: solid white, then the normal power-on sequence. A unit with
> a failed switch therefore stays recoverable, but a magnet left on the case for
> more than a minute after a power-off means the tracker is running again.

## Magnet left on a running tracker

If the magnet stays on an operational tracker, the LED goes solid white, then
flashes blue quickly at 3 s and red quickly at 6 s, and keeps flashing red for as
long as the magnet is there (the LED goes off by itself after about 11 minutes, the
LED freeze safety, but the gesture is still pending). Taking the magnet away without
re-engaging it cancels everything after 3 s: nothing has changed.

## Waking a Stored Tracker

Hold the magnet for **3 seconds** (see Power On above). Storage is a true System
OFF (~8-20 µA) woken by the reed switch, and every wake has to earn its boot. A
brief magnetic transient (a stray magnet in a transport case, another tracker's
magnet) wakes the chip, finds no magnet a few milliseconds later and goes straight
back to sleep: nothing is logged and no LED fires, so a rejected wake and an
undisturbed tracker look identical from outside. A magnet that stays a little
longer but less than 3 s lights the LED solid white, then off when it leaves; the
tracker goes back to sleep at most 30 s later.

> Plugging USB into a stored tracker does **not** bring it up: the wake is
> unqualified like any other and it returns to System OFF. Wake it with the magnet
> first, then connect.

## Timing Reference

| Parameter | Value |
|-----------|-------|
| Power-on hold | 3 seconds (no confirmation) |
| Power-on retry window | 30 seconds, then back to sleep |
| Short hold (enter/exit config) | 3 seconds |
| Long hold (power off) | 6 seconds |
| Confirmation window (release then re-engage) | 3 seconds |
| Shutdown white flashing | 5 seconds |
| Wait for magnet removal after power-off | 60 seconds max |
| PreOperational (green/yellow flashing) | 5 seconds |

## RSPB Tracker

The RSPB board uses an external TPL5111 timer: it powers on/off automatically. If a magnet is present at boot, the tracker enters configuration mode directly.

---

# LED Indicators

The RGB LED provides visual feedback on the tracker state. "Quick" blinks have a
50 ms period, the default blink a 500 ms period.

### Magnet, gestures, power

| LED Pattern | Color | Meaning |
|-------------|-------|---------|
| Solid | White | Magnet detected (any state, including the 3 s power-on hold) |
| Quick blink | Blue | 3 s hold reached: enter configuration, release then re-engage to confirm |
| Quick blink | Green | 3 s hold reached in configuration: exit configuration, release then re-engage to confirm |
| Quick blink | Red | 6 s hold reached: power off, release then re-engage to confirm |
| Fast blink (125 ms) | White | Booting |
| Very fast blink (50 ms), 5 s | White | Shutting down (power-off confirmed, battery critical, BLE inactivity timeout) |
| Slow blink (150 ms on / 850 ms off) | Magenta | **Power-off held up, take the magnet away.** Emitted by `storage_off_check()` before entering storage, with every rail but the MCU's already cut. Cannot be confused with Argos TX: that one is solid and only occurs in Operational |
| Blink (100 ms period) for 300 ms | Red | Boot modulo skip: device alive but not its turn, powering down (RSPB) |

### Boot and configuration

| LED Pattern | Color | Meaning |
|-------------|-------|---------|
| Blink, 5 s | Green | PreOperational, battery OK (then off: operational) |
| Blink, 5 s | Yellow | PreOperational, battery low (then off: operational) |
| Blink | Red | Error / PreOperational error (invalid configuration) |
| Blink | Blue | Configuration mode, BLE advertising, no phone connected |
| Solid | Blue | Configuration mode, phone connected |
| Short flash (200 ms) every 10 s | Yellow | Configuration mode, GNSS backup-cell charge requested over DTE in progress |
| Solid | Yellow | Battery critical (LinkIt: ~2 min, then shutdown unless the battery has recovered) |

### Operation

| LED Pattern | Color | Meaning |
|-------------|-------|---------|
| Flashing slow | Cyan | GPS acquisition in progress (`LEDGNSSOn`) |
| Double-blink (~500 ms, 120 ms cadence) | Cyan | **CloudLocate raw captured**: GNP53 ended the session on first raw measurement (`LEDGNSSCloudLocateReady`) |
| Double-blink (~500 ms, 120 ms cadence) | Green / Red | **GNSS end-of-session, rail kept on (deep-idle)**: M10Q in PMREQ-backup (~10 µA). Green = had a valid fix; Red = no fix (`LEDGNSSDeepIdle`) |
| Fast-blink (~500 ms, 50 ms cadence ≈ 10 Hz) | Green / Red | **GNSS end-of-session, rail cut (power-off)**: full M10Q power-off, next session cold-boots. Green = had a valid fix; Red = no fix (`LEDGNSSPowerOff`) |
| Solid (1.5 s) | Red | Legacy GNSS no-fix fallback (`LEDGNSSOffWithoutFix`, shortened from 3 s): only fires when neither deep-idle nor power-off event was emitted |
| Flash (100 ms) | Green | Surface detected (underwater → surface transition) |
| Flash (100 ms) | Blue | Dive detected (surface → underwater transition) |
| Solid | Magenta | Argos satellite transmission in progress (also fires during `SATDP` cert/calibration regardless of `LED_MODE`) |
| Blink (200 ms period) | Red | Argos configuration incompatible with `GNSS_EN=0` (e.g. `PASS_PREDICTION` without GNSS): no TX will be scheduled, check the configuration |

### Firmware update

| LED Pattern | Color | Meaning |
|-------------|-------|---------|
| Alternating | Blue/White | OTA firmware upload in progress (BLE transfer) |
| Solid (1.5s) | Green | OTA upload CRC verified, resetting to apply |
| Flashing | Red | OTA upload CRC failed |
| Flashing fast (3s) | Green | Firmware update applied successfully (after reboot) |

The SWS calibration and test commands (`SWSCAL`, `SWSTST`) drive the LED directly
while they run; see [13 - Underwater & Behavioral Modes](13-‐-Underwater-and-Behavioral-Modes.md).

> **LED Mode:** the operational LEDs (GNSS, surface/dive, Argos TX) can be configured to be always on (`ALWAYS`), active for the first 24 hours only (`HRS_24`), or off (`OFF`) via the `LED_MODE` parameter. This saves battery on long deployments. Magnet, gesture, boot, configuration, error and battery-critical LEDs are never gated.

---

# Connecting to the Tracker

## Via BLE (Configuration Mode)

1. Put the tracker in configuration mode (magnet gesture above)
2. Use one of these tools to connect via Bluetooth Low Energy:
   - **Linkit Device Config Tool (GUI)** — graphical configuration tool, available at **<https://devices.arribada.org>**. Use it to provision credentials, push parameter templates, run DFU firmware updates over BLE, and pull field logs. Recommended for non-developers.
   - **pylinkit** — Python command-line tool (for scripting and automation)

## Via USB (LinkIt V4 only)

LinkIt V4 boards expose a USB CDC serial port when connected via USB. You can use any serial terminal (115200 baud) to send DTE commands directly.

---

# Basic Configuration

Parameters are read and written using DTE commands. The most common parameters:

> ⚠️ Before sealing a device, check the [deployment configuration rules](09-%E2%80%90-Parameters#deployment-configuration-rules) — a handful of parameter combinations can silence or drain a deployed tracker. Also note: flashing firmware across a config-version bump **factory-resets all parameters except the Argos IDs** — re-provision over BLE afterwards.

## GPS

| Parameter | Key | Description | Typical Value |
|-----------|-----|-------------|---------------|
| GNSS Enable | GNP01 | Enable/disable GPS | 1 (enabled) |
| GNSS Acquisition Timeout | GNP05 | Max seconds to wait for fix | 240 |
| GNSS Dynamic Model | GNP11 | Motion model (0=Portable, 5=Sea, 6=Airborne) | 5 (marine) or 6 (birds) |
| Trigger on Surfaced | GNP25 | Start GPS immediately on surface detection | 1 |

## Argos Satellite TX

| Parameter | Key | Description | Typical Value |
|-----------|-----|-------------|---------------|
| Argos Mode | ARP01 | TX mode (0=Off, 1=PassPrediction, 2=Legacy, 5=SurfacingBurst) | 5 (marine) or 1 (birds) |
| TX Interval | ARP05 | Seconds between transmissions (TR_NOM) | 60 |
| Dry Time Before TX | UNP02 | Wait N seconds at surface before first TX | 0 |

## Underwater Detection (marine models)

| Parameter | Key | Description | Typical Value |
|-----------|-----|-------------|---------------|
| Underwater Enable | UNP01 | Enable surface/dive detection | 1 |
| Detection Source | UNP10 | 0=SWS, 1=Pressure, 2=GNSS, 3=SWS+GNSS | 0 (SWS) |
| Sampling Freq (surface) | UNP04 | Seconds between SWS samples at surface (FLOAT, ≥ 0.1) | 10 |
| Sampling Freq (underwater) | UNP03 | Seconds between SWS samples underwater (FLOAT, ≥ 0.1, e.g. `0.1` = 100 ms) | 2 |

## Battery Management

| Parameter | Key | Description | Typical Value |
|-----------|-----|-------------|---------------|
| Low Battery Threshold | PPP01 | Voltage (mV) to enter low-battery mode | 3400 |

## Example: Configure via DTE Commands

```
 Enable GPS with sea model, 240s timeout
$PARMW#019;GNP01=1,GNP05=240,GNP11=5

 Argos surfacing burst mode, 60s interval
$PARMW#010;ARP01=5,ARP05=60

 Enable underwater detection (SWS), fast sampling
$PARMW#017;UNP01=1,UNP10=0,UNP03=2

 Read back all parameters to verify
$PARMR#000;
```

---

# Typical Deployment Scenarios

## Marine Turtle

- **Argos Mode:** Surfacing Burst (`ARP01=5`) — Doppler bursts on surface, then GPS positions
- **Underwater Detection:** SWS enabled (`UNP01=1, UNP10=0`)
- **GPS Model:** Sea (`GNP11=5`)
- **GPS Trigger on Surfaced:** Yes (`GNP25=1`)

See the [Parameters page](09-‐-Parameters.md) for the full parameter reference (range, defaults, encoding) and [Satellite Communication § TX modes](11-‐-Satellite-Communication.md#part-b--tx-modes-arp01) for the per-mode decision guide.

## Bird Tracking (RSPB)

- **Argos Mode:** Pass Prediction (`ARP01=1`) — TX during satellite passes
- **Underwater Detection:** Disabled (`UNP01=0`)
- **GPS Model:** Airborne (`GNP11=6`)
- **Duty Cycling:** TPL5111 auto-wakeup, controlled by `BOOT_COUNTER_MODULO`

See [RSPB Behavior](14-‐-RSPB-Mortality-Tracker.md) for details.

---

# Retrieving Data

## Satellite Data (Argos/Kineis)

Transmitted data is available on the **CLS/Kineis ArgosWeb** platform. The tracker ID is linked to your Argos program number.

## On-Device Logs

Sensor data is also logged to on-board flash memory. To retrieve logs:

```
 List available log files
$DUMPD#006;GNSS01
$DUMPD#006;AXL001
$DUMPD#006;PRESS1

 Dump all logs
$DUMPD#000;
```

Logs are CSV-formatted and include timestamps.

---

# Firmware Update (DFU)

The tracker supports over-the-air firmware updates via BLE:

1. Put the tracker in configuration mode
2. Connect with the LinkIt GUI or `nrfutil`
3. Upload the DFU package (`.zip` file)
4. LED alternates blue/white during update
5. Tracker reboots automatically on success

See [Programming](04-‐-Programming.md) for details.

---

# Troubleshooting

| Symptom | Possible Cause | Action |
|---------|---------------|--------|
| No LED response to magnet | Battery dead or tracker off | Charge battery, try magnet gesture again |
| Red flashing LED | Error state | Check debug log via USB/UART |
| Yellow solid LED | Battery critical | Charge immediately |
| No GPS fix (red flash after cyan) | Poor sky view, antenna issue | Ensure clear sky view, check antenna connection |
| No satellite TX | Argos mode off, or underwater | Check `ARP01` is not 0, check `UNP01` |
| BLE not visible | Not in config mode | Perform 3s magnet gesture to enter config |

---

# Next Steps

- [Parameters Definition](09-‐-Parameters.md) — Full parameter list, ranges, defaults, encodings
- [DTE Commands Reference](06-‐-DTE-commands.md) — Complete command protocol
- [Board Variants](05-‐-Boards.md) — Hardware differences between boards
- [Underwater & Behavioral Modes](13-‐-Underwater-and-Behavioral-Modes.md) — UW detection, SWS algorithm, cooldown, HAULED
- [Satellite Communication](11-‐-Satellite-Communication.md) — KIM / SMD SPI / SMD UART, all 6 Argos TX modes, message formats, decision guide
- [RSPB Tracker](14-‐-RSPB-Mortality-Tracker.md) — Bird tracker, duty cycling, mortality
- [Developer Quick Start](02-‐-Developer-quick-start.md) — Building firmware from source
