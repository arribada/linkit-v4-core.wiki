# Overview

When `UNDERWATER_EN=1`, the tracker detects whether the animal is submerged
or at the surface. This is critical for marine deployments (turtles, seals, diving
birds): satellite TX is impossible underwater, so the device suspends all
transmissions while submerged and resumes only after the animal surfaces.

```
                         SURFACE                      UNDERWATER
                    +-----------------+            +-----------------+
                    |  GNSS active    |            |  GNSS suspended |
                    |  Argos TX OK    |  SWS wet   |  Argos TX OFF   |
                    |  Sensors active | ---------> |  Sensors active |
                    |                 |            |  (reduced rate)  |
                    |                 |  SWS dry   |                 |
                    |                 | <--------- |                 |
                    +-----------------+            +-----------------+
                           |                              |
                           v                              v
                     If cooldown expired:            deschedule() all
                     --> reschedule Argos TX         Argos & GNSS tasks
                     If cooldown active:
                     --> skip (save battery)
```


---

# How It Works

1. The **UW Detector Service** samples the saltwater switch at a configurable
   interval (`SAMPLING_SURF_FREQ` at surface, `SAMPLING_UNDER_FREQ` underwater)
2. When a state change is confirmed, the scheduler is notified via
   `notify_underwater_state()`
3. **Submerged**: Argos TX and GNSS are descheduled (no satellite communication
   possible underwater)
4. **Surfaced**: After `DRY_TIME_BEFORE_TX` seconds, Argos TX is rescheduled
   and GNSS can acquire a new fix

## Scheduler Integration

When the UW detector confirms a state change, it fires a `service_complete()`
callback with the new state. The schedulers react as follows:

**ArgosScheduler** (`notify_underwater_state`):
- **Submerged** (`state=true`): calls `deschedule()` — all pending Argos TX are cancelled
- **Surfaced** (`state=false`): sets `m_earliest_tx = now + dry_time_before_tx`, then `reschedule()` — Argos TX resumes after the configured surface delay

**GPSScheduler** (`notify_underwater_state`):
- **Submerged**: cancels ongoing GNSS acquisition, suspends scheduling
- **Surfaced**: resumes GNSS scheduling, allows new fix acquisition

## Surface Cycle Cooldown (`MIN_SURFACE_CYCLE_INTERVAL_S`)

For marine animals that surface frequently (sea turtles: up to 500 surfacings/day),
running a full GNSS + TX cycle on every surfacing drains the battery in months.
The **cooldown mechanism** limits how often full cycles execute.

### Cooldown Lifecycle

The cooldown is a two-step process: **arm** then **activate**.

1. **Arming**: a flag is set during the surfacing session based on `COOLDOWN_TRIGGER_MODE` (UNP30)
2. **Activation**: when the animal dives (UW event), if the flag is armed, `set_cycle_complete(now)` starts the timer
3. **During cooldown**: SWS is stopped, GPS and TX are disabled. A wake timer restarts SWS when cooldown expires.
4. **Expiry**: SWS restarts, detects next surface → full cycle resumes

### Trigger Modes (UNP30)

| Value | Mode | When cooldown is armed |
|-------|------|----------------------|
| 0 | AT_SURFACE | Immediately on surface detection. Full session still runs (Doppler + GPS + TX), but cooldown activates on next dive. |
| 1 | END_OF_DOPPLER | When Doppler phase ends: GNSS fix received OR max Doppler messages reached. |
| 2 | AFTER_FIRST_GNSS | After the first GNSS position message is successfully transmitted. |
| 3 | AFTER_LAST_TX | After every TX complete — timer restarts each time. **(Default, backward compatible.)** |

### Timeline Example (mode 3, default)

```
  Surface #1 → Doppler → GNSS fix → TX #1 (arm) → TX #2 (re-arm) → Dive → cooldown starts
      |
  Surface #2 (T+5 min) → cooldown active → SWS stopped → passive surfacing logged
  Surface #3 (T+20 min) → SWS still stopped → timer still running
  Surface #4 → cooldown timer expires → SWS restarts → detects surface → full cycle
```

### During Cooldown

- **SWS (UW_SENSOR)**: stopped via `pause_for_cooldown()` — no sampling, minimal power
- **GPS (GNSS)**: not rescheduled — no power-on
- **Argos/LoRa TX**: not rescheduled — no transmission
- **Other sensors** (pressure, AXL, thermistor): continue if configured for underwater operation
- **Reed switch**: always active (not a scheduled service)
- **Wake timer**: programmed for remaining cooldown duration, restarts SWS on expiry

### Behavior Notes

- `MIN_SURFACE_CYCLE_INTERVAL_S = 0` disables cooldown entirely (legacy behavior)
- **Default: 2700s (45 min)** — recommended for sea turtle deployments
- **Cooldown triggers on any TX** during the surfacing burst (Doppler or GNSS), not just GPS-bearing TX. Aborted cycles (e.g., turtle dives before GNSS fix, only Doppler sent) also trigger cooldown.
- **Passive surfacings** are counted and logged via `ServiceManager::notify_passive_surfacing()`

### Persistence

The cooldown timer is stored in **noinit RAM** with CRC protection.
It survives `PSEUDO_POWER_OFF` (soft reset) on LinkIt boards and is also saved
explicitly in `PMU::powerdown()`. On boot, `ServiceManager::restore_cooldown_state()`
restores the timer if the CRC is valid.

### Energy Impact

| Cooldown | Cycles/day | Battery life (est.) |
|----------|-----------|---------------------|
| 0 (off) | ~500 | ~5 months |
| 1200 (20 min) | ~50 | ~9 months |
| 2700 (45 min, default) | ~32 | ~14 months |
| 3600 (60 min) | ~24 | ~16 months |

### Configuration

```
# Set 45 min cooldown with trigger after first GNSS TX
$PARMW#010;UNP20=2700,UNP30=2\r

# Set 45 min cooldown with default trigger (after last TX)
$PARMW#00A;UNP20=2700\r
```


---

# Detection Source

The tracker uses **SWS (Saltwater Switch)** analog conductivity detection as its
sole underwater detection method. Previous sources (Pressure Sensor, GNSS, SWS+GNSS)
have been removed — the SWS analog algorithm with auto-calibration and 5-level
surface detection provides robust detection for all marine deployments.

The `UNDERWATER_DETECT_SOURCE` parameter (UNP10) has been retired. Detection is
enabled solely via `UNDERWATER_EN` (UNP01).

## Interaction with Battery Modes

Underwater detection operates independently of battery mode:
- In **Normal mode**: underwater suspends both GNSS and Argos TX
- In **Low Battery mode**: underwater suspends Doppler TX
- In **Critical mode**: device is off regardless


---

# Saltwater Switch (SWS) Algorithm

The SWS analog algorithm (`SWSAnalogService`) is the primary underwater detection
method for marine deployments. It uses RC time constant discrimination to measure
the electrical conductivity between two electrodes.

## Hardware Principle

A 100nF capacitor charges through the medium when the electrode is enabled.
The charge rate depends on the medium's resistance:

```
  Enable SWS pin -> wait adaptive delay (100-5000µs) -> read 14-bit ADC -> disable SWS pin

  Water (R~10k, tau=1ms):   at 1ms = 63% charged -> ADC ~2500-3000
  Wet film (R~50k, tau=5ms): at 1ms = 18% charged -> ADC ~500-1000
  Air (R=inf):               at 1ms = 0% charged  -> ADC ~0-300
```

The sample delay is now **adaptive** (100-5000µs, default 1ms) and adjusts based
on electrode contrast. Shorter delay improves discrimination when biofouling
narrows the water/air gap; longer delay gives stronger signal on clean electrodes.

Between samples (1s apart), the 1M pull-down fully discharges the cap
(tau=100ms, 5*tau=500ms < 1000ms).


---

# Auto-Calibration

## Initial Calibration (at boot)

```
  Boot
    |
    v
  Take 10 ADC samples, 100ms apart
    |
    v
  avg > 2500? --> Started in water: water=avg, air=avg/3
  avg <= 2500? --> Started in air: air=avg, water=min(air*3, air*5, observed_peak)
    |
    v
  Calculate threshold and store in noinit RAM with CRC16
```

## Dynamic Water Baseline (Exponential Moving Average)

When confirmed underwater (filtered > threshold_high), the water baseline adapts:
```
  new_water = 0.19 * current_reading + 0.81 * old_water
```

Protected by strict conditions:
- Value > threshold_current + hysteresis (truly underwater)
- Value >= 2000 (absolute minimum for seawater)
- Value >= air * 3 (bypassed if air >= 1000 to allow recovery)
- Value within expected range (>= 85% of water baseline or higher)
- Capped at observed peak ADC (prevents inflation above actual readings)

## Air Baseline Adaptation (at surface > 10s)

| Direction | Trigger | Formula | Rate |
|-----------|---------|---------|------|
| Upward (biofouling) | avg > air * 1.3 | air = 0.9*air + 0.1*avg | 10%/update |
| Downward (wet calib fix) | avg < air * 0.7 | air = 0.8*air + 0.2*avg | 20%/update |
| Timed recalibration | elapsed > 3600s | air = avg | 100% |

## Calibration Persistence

- Stored in noinit RAM (survives MCU soft reset)
- Protected by CRC16 checksum — corrupt data triggers fresh calibration
- Observed peak ADC stored separately with its own CRC


---

# Dynamic Threshold

The threshold is positioned as a percentage between air and water baselines.
The ratio adapts to the electrode contrast:

```
  threshold = air + (water - air) * ratio
  hysteresis = threshold * 4%

  Clean (contrast >= 8x):  ratio = 35%  -> threshold close to air
  Moderate (contrast >= 4x): ratio = 50% -> midpoint
  Low contrast (< 4x):    ratio = 40%  -> closer to air for detection

  Example: air=200, water=3000, contrast=15x, ratio=35%
    threshold = 200 + 2800 * 0.35 = 1180
    hysteresis = 1180 * 4% = 47
    threshold_high = 1227 (above this -> UNDERWATER)
    threshold_low  = 1133 (below this -> SURFACE)
```

## Dynamic Peak ADC Capping

The observed peak ADC (highest value ever read) caps:
- Water baseline estimates (air*3 never exceeds actual peak)
- threshold + hysteresis (never exceeds what the ADC produces)

This prevents the case where calibrating with wet electrodes (air=1200)
would estimate water=3600 and push threshold above actual readings (~3000).


---

# 5-Level Surface Detection

Five independent methods detect surfacing, ordered from fastest to slowest.
All require >= 1s underwater and adaptive proximity guard OK
(filtered < 95% of peak, relaxed to 99% when contrast < 5x for biofouled electrodes).

| Level | Speed | Condition | Use Case |
|-------|-------|-----------|----------|
| **L1** | 1 sample | Drop > 4% from previous raw | Sharp water exit |
| **L2** | 2 samples | 2 consecutive drops, cumulative > 3% | Gradual exit |
| **L3** | 3+ samples | MA3 trend down 3x, total > 4% | Noisy signal |
| **L4** | Variable | filtered < water * 92% | Absolute reference |
| **L5** | >10s | Drop > 10% from dive peak | Safety net |

When any level triggers:
1. State forced to surface
2. Air baseline updated via conservative EMA (15% weight, capped at 70% of water)
3. Surface lockout activated (UW_MIN_SURFACE_TIME, time-based)
4. Adaptive sample delay recalculated

For full algorithm details, see [13-SWS-Algorithm.md](13-SWS-Algorithm.md).


---

# Safety Mechanisms

```
  Max Dive Time — Escalating (default 7200s = 2h):
    Timeout 1-2: recalibrate water baseline, reset timer
    Timeout 3 (after 3 × max_dive_time = 6h default):
      FORCE SURFACE + 30s lockout (GPS/Argos TX window)
    Counter resets on any real state change
    ⚠ Setting UW_MAX_DIVE_TIME = 0 removes this safety net entirely

  Min Surface Time (default 2s):
    After any surface detection, ignore underwater for 2s
    Prevents oscillation from wet electrode at surface

  Proximity Guard (adaptive):
    Normal (contrast >= 5x): blocked if filtered >= 95% of max(water, dive_peak)
    Biofouling (contrast < 5x): relaxed to 99% — allows 1% gap detection
    Prevents false surface detection from normal underwater ADC noise
```


---

# Session Timeline Examples

## Normal dive cycle (clean electrode):

```
  T+0s     SWS reads ADC = 180 (air) -> SURFACE
           GNSS active, Argos TX scheduled

  T+10s    Turtle dives
           SWS reads ADC = 2900 > threshold_high (1227) -> UNDERWATER
           -> ArgosScheduler: deschedule()
           -> GPSScheduler: suspend

  T+70s    SWS reads ADC = 2850 -> still UNDERWATER
           Water baseline updated via EMA: 2900 -> 2890

  T+130s   Turtle surfaces
           SWS reads ADC = 2900 -> 1500 (wet electrode drying)
           L1: drop from prev_raw 2900 to 1500 = 48% > 4% -> SURFACE!
           Air EMA: 15% toward 1500, capped at 70% of water
           -> ArgosScheduler: reschedule()
           -> GPSScheduler: resume

  T+145s   SWS reads ADC = 300 (dried) -> still SURFACE
           Air baseline adapts down: 1500 -> 0.8*1500 + 0.2*300 = 1260
```

## Dive with biofouling (after months deployed):

```
  T+0s     Electrode has biofouling
           Air reads ~1000 (biofilm), Water reads ~2800
           Contrast = 2.8x -> ratio = 40%
           threshold = 1000 + 1800*0.40 = 1720, hysteresis = 69
           threshold_high = 1789

  T+10s    Turtle dives
           ADC = 2750 > 1789 -> UNDERWATER

  T+70s    Turtle surfaces
           ADC drops from 2780 to 2100 in 1 sample
           L1: (2780-2100)/2780 = 24% > 4% -> SURFACE in 1s!

  T+80s    At surface for 10s, readings settling ~1100
           Upward air adaptation: 1000*0.9 + 1100*0.1 = 1010
           Threshold adjusts for next cycle
```


---

# Argos TX Modes for Underwater Trackers

The Argos mode (`ARP01`) determines how satellite transmissions are scheduled.
For underwater trackers, the mode interacts with the dive/surface cycle.

| Mode | Value | Description |
|------|-------|-------------|
| OFF | 0 | No TX |
| PASS_PREDICTION | 1 | TX only during predicted satellite passes (requires AOP data) |
| LEGACY | 2 | Periodic TX at TR_NOM interval, regardless of satellite position |
| DUTY_CYCLE | 3 | TX only during enabled hours (24-bit bitmask, 1 bit per UTC hour) |
| DOPPLER | 4 | Doppler-only packets (3 bytes, no GPS) |
| SURFACING_BURST | 5 | Doppler burst on surface, then GNSS when fix available |

## Duty Cycle Mode (ARP01=3)

The 24-bit `DUTY_CYCLE` parameter (`ARP18`) controls which hours of the day TX is allowed:

```
Bit:   23 22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
Hour:   0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
```

Examples:
- `0xFFFFFF` — TX allowed 24/7 (equivalent to legacy mode)
- `0xFF0000` — TX allowed hours 0-7 UTC only
- `0x0F0F0F` — TX allowed hours 4-7, 12-15, 20-23 UTC

The scheduler scans forward from the current time to find the next valid TX slot within
the duty cycle mask. TX within permitted hours follows `TR_NOM` interval.

## Surfacing Burst Mode (ARP01=5)

Combines Doppler and GNSS transmissions for marine animals that surface briefly (turtles, seals). On surfacing, the device immediately sends rapid Doppler messages with progressive intervals, allowing satellites to compute a Doppler-based position while the GPS acquires a fix.

```
SURFACE DETECTED
  |
  +-- Phase 1: DOPPLER BURST (progressive intervals)
  |     T=0s                         -> TX Doppler #1 (immediate, no TCXO warmup)
  |     T=INIT_S                     -> TX Doppler #2
  |     T+=INIT_S + STEP_S           -> TX Doppler #3
  |     T+=INIT_S + 2*STEP_S         -> TX Doppler #4
  |     ...                          -> capped at MAX_S
  |
  +-- GNSS FIX ACQUIRED
  |     |
  |     v
  +-- Phase 2: GNSS TX (standard interval)
  |     Uses TR_NOM interval with GNSS/sensor packets
  |     Continues until next dive
  |
  +-- DIVE DETECTED -> reset, ready for next surfacing
```

### Progressive Interval Formula

```
Interval(N) = min(INIT_S + (N-1) * STEP_S, MAX_S)

Example with INIT_S=5, STEP_S=1, MAX_S=30:
  MSG#1:  0s  (immediate)
  MSG#2:  5s  after MSG#1
  MSG#3:  6s  after MSG#2
  MSG#4:  7s  after MSG#3
  ...
  MSG#27: 30s after MSG#26 (cap reached)
```

### Parameters

| Parameter | DTE Key | Default | Range | Description |
|-----------|---------|---------|-------|-------------|
| ARGOS_MODE | ARP01 | 2 | 0-5 | Set to 5 for Surfacing Burst mode |
| SURFACING_BURST_INIT_S | ARP40 | 5 | 1-120 | Initial Doppler interval (seconds). Min 1s for fast-surfacing animals. |
| SURFACING_BURST_STEP_S | ARP41 | 1 | 0-60 | Interval increment per message (seconds) |
| SURFACING_BURST_MAX_S | ARP42 | 30 | 5-600 | Maximum Doppler interval cap (seconds) |
| SURFACING_BURST_MAX_MSG | ARP43 | 0 | 0-255 | Maximum Doppler messages in phase 1. 0 = unlimited. When reached, Doppler phase stops even without GNSS fix. |
| TR_NOM | ARP05 | 60 | 30-1200 | GNSS TX interval after fix (seconds) |
| DRY_TIME_BEFORE_TX | UNP02 | 0 | 0-max | Delay before first TX after surfacing |

### Key Behaviors

- **SMD power management**: the SMD module is **fully powered off** (`SAT_PWR_EN=LOW`) between communication sessions. At each surfacing, the SMD boots, transmits, and powers off. LPM mode (ARP60) controls sleep between TX within the same session.
- **TCXO warmup** is written to SMD via SPI at every boot (RAM-only register). Automatically skipped (set to 0) on the first TX after surfacing from underwater.
- **KMAC profile** is persisted in SMD flash. Not reloaded at boot unless credentials (ID, ADDR, seckey) or RCONF have changed. Saves ~500ms per boot.
- **Credentials** (ID, ADDR, seckey) are written to SMD only when dirty (changed via DTE). When adaptive modulation is ON, the master RCONF (IDP14) is NOT written to avoid overwriting the per-modulation RCONF in flash. KMAC reload is forced after credential write.
- **First GNSS TX is immediate after fix** — no waiting for TR_NOM. This is consistent across all modes:

| Mode | First TX after GNSS fix | Subsequent TX |
|------|------------------------|---------------|
| LEGACY | Immediate (then reset TR_NOM timer) | TR_NOM |
| DUTY_CYCLE | Immediate (then reset timer) | Duty cycle |
| SURFACING_BURST | Immediate (phase 2) | TR_NOM |

- **time_sync_burst** is ignored in Surfacing Burst mode (Doppler first, not GNSS)
- **Duty cycle** is NOT enforced during Doppler phase, only in GNSS phase
- **Low Battery / Zone modes** can also use SURFACING_BURST (LBP04=5, ZOP11=5)
- If no GNSS fix is acquired before next dive, only Doppler data is available
- **Max Doppler limit** (ARP43): when set > 0, Doppler phase stops after this many messages even without GNSS fix. The service returns SCHEDULE_DISABLED — no more TX until next surfacing event. Recommended: **5-10** for sea turtles (limits energy on long surfacings).
- **Modulation pre-switch** (adaptive modulation + surfacing burst): after each TX complete, the firmware always pre-switches to VLDA4 while the SMD is still powered on (live SPI). The SMD powers off with VLDA4 in flash. The LDK switch for GNSS TX is done live in `process_gnss_burst` when the SMD is already on. This eliminates RCONF flash writes at boot.

### SMD Boot Budget (Surfacing Burst, adaptive modulation)

```
  power_on:         150ms   STM32WL boot (~25ms) + supply stabilization margin
  SPI boot wait:    100ms   SPI ready at ~30ms, 100ms = 3x margin
  ping:              30ms   Verify SPI communication
  KMAC load:          0ms   Skipped (profile persisted in SMD flash)
  TCXO write:        30ms   RAM-only register, written every boot
  TX setup:        1000ms   initiate_tx + TCXO warmup (0 after dive)
  TX poll:           500ms  is_tx_finished polling (VLDA4 24-bit)
  ─────────────────────────
  Total:           ~1.8s    (was ~9-14s with deferred RCONF + KMAC reload)
```

### Session Timeline Example

**Typical turtle surfacing (GPS fix in 11s):**

```
  T+0s     SWS detects surface -> SURFACING_BURST activated
  T+0s     SMD boot (~0.3s) → Doppler TX #1 (VLDA4, no RCONF write, TCXO skip)
  T+2s     Doppler TX #1 complete → pre-switch stays VLDA4
  T+5s     Doppler TX #2 (VLDA4, SMD still on from #1)
  T+7s     Doppler TX #2 complete
  T+11s    GPS fix acquired! → switch to GNSS phase
  T+11s    GNSS TX #1 (immediate, ensure_modulation LDK live, then TX)
  T+14s    GNSS TX #1 complete → pre-switch to VLDA4, SMD off
  T+74s    GNSS TX #2 (+60s TR_NOM, SMD boot, VLDA4 in flash, switch LDK live)
  T+100s   Turtle dives → SMD already off with VLDA4 in flash
           Total: 2 Doppler + 2 GNSS in 100s, SMD booted 2x
```

### DTE Configuration Example

```
 Enable Surfacing Burst mode
$PARMW#007;ARP01=5\r

 Progressive Doppler: 5s initial, +1s step, max 30s interval, max 10 messages
$PARMW#01E;ARP40=5,ARP41=1,ARP42=30,ARP43=10\r

 GNSS phase: 60s interval
$PARMW#007;ARP05=60\r

 Enable underwater detection with SWS, no dry time delay
$PARMW#00E;UNP01=1,UNP02=0\r
```

## Interaction with Underwater Detection

All Argos modes interact with the UW detector:
- **Submerged:** Argos TX descheduled regardless of mode
- **Surfaced:** TX resumes after `DRY_TIME_BEFORE_TX` seconds
- **Surfacing Burst:** First Doppler sent immediately (DRY_TIME_BEFORE_TX=0 recommended)


---

# Parameters Reference

## Underwater Detection

| Parameter | DTE Key | Type | Default | Description |
|-----------|---------|------|---------|-------------|
| UNDERWATER_EN | UNP01 | BOOL | 0 | Enable underwater detection (SWS analog) |
| DRY_TIME_BEFORE_TX | UNP02 | UINT | 0 | Seconds at surface before TX allowed |
| SAMPLING_UNDER_FREQ | UNP03 | FLOAT | 1.0 | Sampling interval underwater (seconds, supports fractions ≥ 0.1) |
| SAMPLING_SURF_FREQ | UNP04 | FLOAT | 10.0 | Sampling interval at surface (seconds, supports fractions ≥ 0.1) |
| UNDERWATER_DETECT_THRESH | UNP11 | FLOAT | 1.1 | Threshold for pressure sensor logging mode |

## SWS Analog Calibration

| Parameter | DTE Key | Type | Default | Description |
|-----------|---------|------|---------|-------------|
| SWS_ANALOG_HYSTERESIS | UNP22 | UINT | 4 | Hysteresis as % of threshold |
| SWS_ANALOG_CALIB_INTERVAL | UNP23 | UINT | 3600 | Air baseline recalibration interval (seconds) |
| UW_MAX_DIVE_TIME | UNP24 | UINT | 7200 | Escalating dive timeout: recalib × 2 then force surface. **0=disabled (⚠ removes safety net)** |
| UW_MIN_SURFACE_TIME | UNP25 | UINT | 2 | Surface lockout after detection (seconds) |


---

# Troubleshooting

## Underwater detection not working
- Check `UNDERWATER_EN` (UNP01) is 1
- Check `UNDERWATER_DETECT_SOURCE` (UNP10) is 0 (SWS)
- Verify SWS electrode wiring matches BSP definition
- Read `$SWSST` -> check that threshold_high < actual water ADC readings

## Device thinks it's always underwater
- Likely biofouling — reduce `UW_MAX_DIVE_TIME` for more frequent water baseline recalibration
- Check air baseline via `$SWSST` — if very high, biofouling or wet calibration
- The downward air adaptation (avg < air * 0.7) should auto-correct over time

## Device never detects dives
- Check `$SWSST`: if threshold_high > water readings, threshold is too high
- Check observed_peak: if 0, no peak learned yet (first boot needs one immersion)
- Check `sample_delay_us` in `$SWSST` output — delay auto-adapts

## Surface detection too slow
- L1 should detect in 1 sample for any drop > 4% from previous raw
- If readings drop slowly (biofouling), L2/L3 catch it in 2-5 samples
- Lower `SAMPLING_UNDER_FREQ` to 1s — or down to `0.1` (100 ms) for sub-second sampling
- Check proximity guard: readings must drop below 95% of peak to allow L-overrides

## Threshold exceeds actual water readings
- The observed_peak_adc caps threshold+hysteresis at the max ADC ever seen
- If peak=0 (first boot), do one immersion to learn it
- Check `$SWSST` for the observed_peak field (last value in response)

## Device not transmitting after surfacing
- Check `DRY_TIME_BEFORE_TX` — if set high, TX is delayed
- Verify Argos scheduler receives surface notification (enable DEBUG logging)
- Check `UNDERWATER_EN` is enabled

---

# LED Feedback on State Transitions

When `LED_MODE` is not `OFF`, the tracker flashes a brief LED on each underwater state change:

| Transition | Color | Duration | Description |
|-----------|-------|----------|-------------|
| Surface detected | **Green** flash | 100ms | Animal surfaced — TX will resume |
| Dive detected | **Blue** flash | 100ms | Animal submerged — TX suspended |

These are single 100ms flashes (~0.2µAh per event) — negligible power impact. Useful for bench testing and field verification without debug UART.

**Color choice rationale:** Blue (not cyan) for dive — cyan is already used for GNSS acquisition (slow flash). Blue is not used in Operational state (only in Configuration mode for BLE), so no ambiguity.

When `LED_MODE=OFF`, no LED fires on state transitions. The SWS Test Mode (`SWSTST`) provides continuous LED feedback (blue=underwater, yellow=surface) independently.

**Note:** During SWSTST, the SWS test mode overwrites LED state every ~2s. Reed switch feedback (white) may be briefly visible but gets overwritten. The reed switch itself continues to function normally — only the LED feedback is affected.

---

# Long-term inactivity: HAULED-Mode

Added in Plan 1 (commit `a54a06f2`, 2026-05). When the device fails to detect a dive event for `HAULED_IDLE_THRESHOLD_H` hours (default 24 h), it engages **HAULED mode** — overriding the comm-side configuration to a lower-cadence preset (typically LEGACY 2 h, GNSS off or REUSE_LAST).

Why this matters for sealed deployments:

- A bird tracker stuck in a tree, a turtle hauled on a beach or in a fisherman's boat — these scenarios would otherwise produce sustained surfacing-burst Argos cycles until the battery dies.
- HAULED is **fully reversible**: after `HAULED_RETURN_EVENTS` (default 3) confirmed dives, the device returns to AT_SEA mode automatically.
- State (`in_hauled`, `last_uw_event_rtc`, return counter) persists in `.noinit` RAM + CRC16 and survives WDT reset.

See [21 — HAULED-Mode Auto-detection](21-‐-HAULED-Mode-Auto-detection.md) for full state machine, parameters (HMP00–HMP13), and field-debugging guide.

---

# Robustness defenses for time-based features

The cooldown gate, HAULED-mode and rate limiter all depend on RTC-based deltas. Three defenses ensure they work reliably across the deployment lifecycle:

1. **Virtual RTC fallback** — when GNSS has never produced a fix, the firmware boots with `rtc->settime(1)` so `rtc->is_set()` returns true everywhere. Relative-time math works; only absolute UTC is wrong (cf [18 — Time-based Defenses](18-‐-Time-based-Defenses-and-RTC-Strategy.md)).

2. **Periodic LAST_KNOWN_RTC save (M1a)** — every 30 minutes, `GenTracker::periodic_config_flush()` writes the current RTC to flash. On WDT reset, the firmware restores from `LAST_KNOWN_RTC` (validated range 1 … year 2100) and re-arms all time-based features without loss of continuity.

3. **Cooldown gates in 3 services** — `GPSService::service_next_schedule_in_ms`, `ArgosTxService::service_next_schedule_in_ms`, and `SWSAnalogService::service_next_schedule_in_ms` all check `ServiceManager::is_in_cooldown(now)` at the top. This kills any latent scheduled task posted before cycle complete (boot path, surface event arriving early) without changing FSM state.

For the boot-fail counter and exception barriers that further protect sealed deployments against permanent freezes, see [18 — Time-based Defenses § 3](18-‐-Time-based-Defenses-and-RTC-Strategy.md#3-boot-fail-counter--sealed-device-recovery).

---

# Rolling rate limiter (RLP01–RLP03)

Added in Plan 1 (commit `a54a06f2`, 2026-05). When enabled (`RATE_LIMIT_EN=true`, off by default), caps the total number of Argos TXes inside a sliding window (default 10 TX / hour). Applies to **every TX** including the first ping of a SURFACING_BURST — the single Plan 1 exception to the "first-TX fast" priority. See [20 — Rate Limiter](20-‐-Rate-Limiter.md).

---

*Last updated: 2026-05-22*
