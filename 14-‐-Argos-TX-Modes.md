# Argos TX Modes — Complete Reference

The Argos mode (`ARGOS_MODE`, DTE key `ARP01`) determines how and when satellite transmissions are scheduled. The firmware supports 6 modes, each suited to different deployment scenarios.

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          ARGOS TX MODES                                │
├──────────┬──────────┬──────────┬──────────┬──────────┬────────────────┤
│   OFF    │  PASS    │  LEGACY  │  DUTY    │ DOPPLER  │  SURFACING    │
│  (0)     │  PRED(1) │   (2)    │ CYCLE(3) │  (4)     │  BURST (5)   │
│          │          │          │          │          │               │
│ No TX    │ TX on    │ TX every │ TX in    │ 3-byte   │ Doppler then │
│          │ sat pass │ TR_NOM   │ enabled  │ Doppler  │ GNSS burst   │
│          │          │ seconds  │ hours    │ only     │ on surfacing │
└──────────┴──────────┴──────────┴──────────┴──────────┴────────────────┘
```

---

## Common Parameters (all modes)

These parameters affect all active modes:

| Parameter | DTE Key | Default | Description |
|-----------|---------|---------|-------------|
| ARGOS_MODE | ARP01 | 2 | Mode selector (0-5) |
| ARGOS_TCXO_WARMUP_TIME | ARP35 | 5 | Crystal warmup before TX (seconds). Skipped on 1st TX after surfacing in SURFACING_BURST. |
| ARGOS_TX_JITTER_EN | ARP31 | true | Random ±5s jitter to avoid satellite collisions |
| ARGOS_RX_EN | ARP32 | true | Enable Kineis AOP downlink reception |
| ARGOS_RX_MAX_WINDOW | ARP33 | 900 | RX window duration (seconds) |
| ARGOS_ADAPTIVE_MODULATION | ARP54 | false | Auto-select modulation per packet type (VLDA4/LDK/LDA2) |
| ARGOS_RADIOCONF_LDK | ARP51 | (factory) | Radio config for LDK modulation (16-byte hex) |
| ARGOS_RADIOCONF_LDA2 | ARP52 | (factory) | Radio config for LDA2 modulation (16-byte hex) |
| ARGOS_RADIOCONF_VLDA4 | ARP53 | (factory) | Radio config for VLDA4 modulation (16-byte hex) |

### Underwater interaction (all modes)

| Parameter | DTE Key | Default | Description |
|-----------|---------|---------|-------------|
| UNDERWATER_EN | UNP01 | false | Enable SWS underwater detection |
| DRY_TIME_BEFORE_TX | UNP02 | 0 | Delay after surfacing before TX allowed (seconds) |
| MIN_SURFACE_CYCLE_INTERVAL_S | UNP20 | 2700 | Cooldown between active surface cycles (0=disabled). See [UW Behavior](11-‐-Linkit-UW-Behavior). |

---

## Mode 0: OFF

No Argos TX. GPS may still acquire fixes (if GNSS_EN=1) but nothing is transmitted via satellite.

---

## Mode 1: PASS_PREDICTION

Transmit only when Argos/Kineis satellites are predicted to be overhead, using AOP (Argos Orbital Parameters) data from the PASPW allcast database.

```
  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
  │  No satellite │     │  Satellite   │     │  No satellite │
  │  → IDLE       │────>│  overhead    │────>│  → IDLE       │
  │  (no TX)      │     │  → TX burst  │     │  (no TX)      │
  └──────────────┘     └──────────────┘     └──────────────┘
       wait...          PP_MIN_DURATION          wait...
```

### Parameters

| Parameter | DTE Key | Default | Range | Description |
|-----------|---------|---------|-------|-------------|
| PP_MIN_ELEVATION | PPP01 | 15.0 | 0-90 | Min satellite elevation angle (degrees) |
| PP_MAX_ELEVATION | PPP02 | 90.0 | 0-90 | Max satellite elevation angle (degrees) |
| PP_MIN_DURATION | PPP03 | 30 | 0-max | Min pass duration to trigger TX (seconds) |
| PP_MAX_PASSES | PPP04 | 1000 | 1-max | Max passes to compute in prediction |
| PP_LINEAR_MARGIN | PPP05 | 300 | 0-max | Time buffer around predicted pass window (seconds) |
| PP_COMP_STEP | PPP06 | 10 | 1-max | Prediction computation resolution (seconds) |
| TR_NOM | ARP05 | 60 | 30-1200 | TX interval during the satellite pass window |

### Notes

- Requires valid AOP data (loaded via `$PASPW` command or Argos RX downlink)
- Most energy-efficient mode when satellite passes are well predicted
- Falls back to no TX if AOP data is stale or unavailable

---

## Mode 2: LEGACY

The simplest active mode. Transmit at a fixed periodic interval.

```
  ──── TR_NOM ────>──── TR_NOM ────>──── TR_NOM ────>
  │                │                │                │
  TX#1             TX#2             TX#3             TX#4
  (GNSS packet)    (GNSS packet)    (GNSS packet)    ...
```

### Parameters

| Parameter | DTE Key | Default | Range | Description |
|-----------|---------|---------|-------|-------------|
| TR_NOM | ARP05 | 60 | 30-1200 | TX interval (seconds) |
| GNSS_EN | GNP01 | true | bool | Include GPS position. If false: sends Doppler only. |
| ARGOS_DEPTH_PILE | ARP16 | 16 | 1-24 | GPS fixes accumulated per TX packet |
| DLOC_ARG_NOM | ARP11 | 3 | index | Delta-time-loc code for multi-fix packet timing |
| ARGOS_TIME_SYNC_BURST_EN | ARP30 | true | First TX aligned to Argos time slot |

### NTRY_PER_MESSAGE

**Ignored in LEGACY** (treated as UINT_MAX internally). Each GPS fix is stored once in the depth pile and transmitted through the slot rotation mechanism.

### Packet types

| Condition | Packet | Modulation | Size |
|-----------|--------|------------|------|
| GNSS_EN=1, 1 fix | Short GNSS | LDK | 96 bits |
| GNSS_EN=1, 2-4 fixes | Long GNSS | LDA2 | 224 bits |
| GNSS_EN=0 | Doppler | VLDA4 | 24 bits |
| Sensor TX enabled | Sensor packet | LDA2 | ≤192 bits |

---

## Mode 3: DUTY_CYCLE

TX only during specific UTC hours, controlled by a 24-bit bitmask.

```
  Hour: 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 ...
  Mask: 1  1  1  1  0  0  0  0  1  1  1  1  0  0  0  ...
        ████████████            ████████████
        TX allowed              TX allowed
        (TR_NOM interval)       (TR_NOM interval)
```

### Bitmask format

```
Bit:   23 22 21 20 19 18 17 16 15 14 13 12 11 10  9  8  7  6  5  4  3  2  1  0
Hour:   0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
```

| Example | Hex | Description |
|---------|-----|-------------|
| 24/7 | `FFFFFF` | Equivalent to LEGACY |
| Night only (0-7 UTC) | `FF0000` | 8 hours per day |
| 3 windows | `0F0F0F` | Hours 4-7, 12-15, 20-23 |

### Parameters

Same as LEGACY, plus:

| Parameter | DTE Key | Default | Range | Description |
|-----------|---------|---------|-------|-------------|
| **DUTY_CYCLE** | **ARP18** | 000000 | 24-bit hex | Hourly bitmask (1=TX allowed) |

### NTRY_PER_MESSAGE

**Ignored in DUTY_CYCLE** (treated as UINT_MAX), same as LEGACY.

---

## Mode 4: DOPPLER

Minimal 3-byte packets. No GPS data — Kineis estimates position from Doppler frequency shift of the transmitted signal (~5-10 km accuracy).

```
  ──── TR_NOM ────>──── TR_NOM ────>
  │                │                │
  Doppler (3B)     Doppler (3B)     Doppler (3B)
  [batt|lb_flag]   [batt|lb_flag]   [batt|lb_flag]
```

### Packet format (24 bits = VLDA4)

```
┌──────────┬──────────────────┬───────────┬──────────┐
│ Header   │ Battery voltage  │ Low batt  │ Padding  │
│ 3 bits   │ 7 bits           │ 1 bit     │ 13 bits  │
│ 0b011    │ (mV-2700)/20     │ 0/1       │ 0        │
└──────────┴──────────────────┴───────────┴──────────┘
```

### Parameters

| Parameter | DTE Key | Default | Range | Description |
|-----------|---------|---------|-------|-------------|
| TR_NOM | ARP05 | 60 | 30-1200 | TX interval (seconds) |

**Ignored:** GNSS_EN, ARGOS_DEPTH_PILE, NTRY_PER_MESSAGE, DLOC_ARG_NOM (no GPS data).

### Use case

- Low-battery fallback mode (`LB_ARGOS_MODE = 4`)
- When only coarse Kineis Doppler positioning is needed
- Minimum energy per TX (~0.45 mWh vs ~0.60 mWh for GNSS)

---

## Mode 5: SURFACING_BURST

The most advanced mode for marine animals with brief surfacings. See [Linkit UW Behavior](11-‐-Linkit-UW-Behavior) for the full state machine, timelines, and configuration examples.

```
SURFACE ──> Phase 1: Doppler burst ──> GNSS fix? ──> Phase 2: GNSS TX ──> DIVE
            (progressive intervals)     YES ↗         (TR_NOM interval)
                                        NO  ↘ wait... or dive aborts
```

### Quick parameter summary

| Parameter | DTE Key | Default | Phase | Description |
|-----------|---------|---------|-------|-------------|
| SURFACING_BURST_INIT_S | ARP40 | 5 | 1 | Initial Doppler delay |
| SURFACING_BURST_STEP_S | ARP41 | 1 | 1 | Increment per Doppler |
| SURFACING_BURST_MAX_S | ARP42 | 30 | 1 | Max Doppler interval cap |
| SURFACING_BURST_MAX_MSG | ARP43 | 0 | 1 | Max Doppler messages (0=unlimited) |
| TR_NOM | ARP05 | 60 | 2 | GNSS TX interval |
| NTRY_PER_MESSAGE | ARP19 | 0 | 2 | Retries per GPS fix in depth pile |
| MIN_SURFACE_CYCLE_INTERVAL_S | UNP20 | 2700 | — | Cooldown between cycles |

### Key difference with other modes

- **NTRY_PER_MESSAGE is active** (not ignored) — controls how many times each GPS fix is retransmitted via the depth pile burst_counter
- **Cooldown** applies to any TX (Doppler or GNSS), not just GPS-bearing TX
- **TCXO warmup** is skipped on 1st TX after surfacing
- **Adaptive modulation** (ARP54) auto-switches between VLDA4 (Doppler) and LDK (GNSS)

---

## Low Battery Mode

When battery drops below `LB_THRESHOLD` (%), the device switches to a parallel set of parameters:

| Normal param | LB equivalent | DTE Key | Description |
|-------------|---------------|---------|-------------|
| ARGOS_MODE | LB_ARGOS_MODE | LBP04 | Mode in low battery |
| TR_NOM | LB_ARGOS_TX_REPETITION | LBP06 | TX interval in LB |
| GNSS_EN | LB_GNSS_EN | LBP05 | GPS in LB |
| DUTY_CYCLE | LB_ARGOS_DUTY_CYCLE | LBP07 | Duty cycle mask in LB |
| ARGOS_DEPTH_PILE | LB_ARGOS_DEPTH_PILE | LBP08 | Depth pile in LB |
| GNSS_ACQ_TIMEOUT | LB_GNSS_ACQ_TIMEOUT | LBP09 | GPS timeout in LB |
| NTRY_PER_MESSAGE | LB_NTRY_PER_MESSAGE | LBP11 | Retries in LB |
| SHUTDOWN_NTIME_SAT | LB_SHUTDOWN_NTIME_SAT | LBP14 | Session TX limit in LB |

**Typical LB config for turtles:** `LB_ARGOS_MODE=5` (keep SURFACING_BURST), `LB_GNSS_EN=0` (Doppler only), `LB_ARGOS_TX_REPETITION=120` (double interval).

---

## Zone Mode

When out-of-zone detection is enabled (`ZONE_ENABLE_OUT_OF_ZONE_DETECTION_MODE=1`), the device switches to zone-specific parameters when outside the configured geofence:

| Normal param | Zone equivalent | DTE Key |
|-------------|-----------------|---------|
| ARGOS_MODE | ZONE_ARGOS_MODE | ZOP11 |
| TR_NOM | ZONE_ARGOS_REPETITION_SECONDS | ZOP10 |
| DUTY_CYCLE | ZONE_ARGOS_DUTY_CYCLE | ZOP12 |
| ARGOS_DEPTH_PILE | ZONE_ARGOS_DEPTH_PILE | ZOP08 |
| NTRY_PER_MESSAGE | ZONE_ARGOS_NTRY_PER_MESSAGE | ZOP13 |
| GNSS_ACQ_TIMEOUT | ZONE_GNSS_ACQ_TIMEOUT | ZOP17 |

---

## Decision tree: which mode to use?

```
Is the animal marine (dives)?
  YES → SURFACING_BURST (mode 5)
        + UNDERWATER_EN=1
        + MIN_SURFACE_CYCLE_INTERVAL_S=2700

  NO → Does the animal move continuously?
        YES → LEGACY (mode 2) with TR_NOM=60-300
        NO  → DUTY_CYCLE (mode 3) to save battery during inactive hours

Do you have good AOP data and want maximum battery life?
  YES → PASS_PREDICTION (mode 1)

Is the tracker in low-battery emergency?
  YES → DOPPLER (mode 4) or LB_ARGOS_MODE=4
```

---

*Last updated: 2026-03-30*
