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
| GNSS_EN=1, 2-3 fixes | Long GNSS | LDA2 | 192 bits (incl. CRC8 byte) |
| GNSS_EN=0 | Doppler | VLDA4 | 24 bits |
| Sensor TX enabled | Sensor packet | LDA2 | 192 bits (184 data + CRC8 byte) |

> Long GNSS now packs **3 fixes max** per LDA2 frame (down from 4). For
> `ARGOS_DEPTH_PILE > 3`, the firmware emits `ceil(N/3)` packets to drain
> the pile; slots holding a single fix become short LDK packets. See the
> [Long Packet section in the Satellite Message Format wiki](10-‐-Satellite-Message-Format.md#12---long-packet-gnss-multi-fix).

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

The most advanced mode for marine animals with brief surfacings. Designed for sea turtles, cetaceans, and other marine species that surface briefly and unpredictably.

### Complete Flow

```
SURFACE DETECTED (SWS)
  │
  ╔══════════════════════════════════════════════════════════╗
  ║  PHASE 1: DOPPLER BURST                                  ║
  ║  Immediate satellite contact for Doppler positioning      ║
  ╚══════════════════════════════════════════════════════════╝
  │
  ├─ Tick #1 (immediate): Doppler VLDA4 (24 bits, battery only)
  │   → TCXO warmup skipped for fastest first contact
  │   → Satellite estimates position from frequency shift (~5-10 km)
  │
  ├─ Tick #2+: depends on GNSS_FASTLOC_MODE (GNP45)
  │   │
  │   ├─ FASTLOC_MODE=0 (OFF):
  │   │   → Doppler VLDA4 (same as tick #1)
  │   │
  │   ├─ FASTLOC_MODE=1 (DEGRADED_PVT):
  │   │   → If GPS has a 2D/3D fix that fails quality filters:
  │   │     send Fastloc LDA2 (192 bits, position + quality metadata)
  │   │   → Position improves with each tick as GPS refines its fix
  │   │   → If no degraded PVT: send Doppler VLDA4
  │   │
  │   └─ FASTLOC_MODE=2 (CLOUDLOCATE):
  │       → If GPS has raw measurement snapshot:
  │         send CloudLocate packet (MEASC12=LDK 12B or MEAS20=LDA2 20B)
  │       → Server computes position from satellite signal snapshot
  │       → Fallback to Degraded PVT, then Doppler if no raw measurement
  │
  ├─ Timing: init_s, init_s+step_s, init_s+2×step_s, ... capped at max_s
  ├─ Limit: SURFACING_BURST_MAX_MSG ticks total (Doppler + Fastloc + CloudLocate)
  │
  ╔══════════════════════════════════════════════════════════╗
  ║  GPS FIX ARRIVES (normal, passes hAcc/hDOP filters)       ║
  ║  → STOP Phase 1 immediately                               ║
  ║  → Switch to Phase 2                                       ║
  ╚══════════════════════════════════════════════════════════╝
  │
  ╔══════════════════════════════════════════════════════════╗
  ║  PHASE 2: GNSS TX                                         ║
  ║  Precise position from GPS fix                             ║
  ╚══════════════════════════════════════════════════════════╝
  │
  ├─ GNSS TX #1: immediate after fix
  ├─ GNSS TX #2+: every TR_NOM seconds
  ├─ Each fix sent NTRY_PER_MESSAGE times (via depth pile burst_counter)
  │   → ARP19=0: send once per fix
  │   → ARP19=3: send 3 times per fix (60s apart)
  ├─ New GPS fix → new burst_counter (ARP19 retransmissions)
  ├─ No more eligible fixes in depth pile → stop TX
  │
  ╔══════════════════════════════════════════════════════════╗
  ║  GPS TIMEOUT (no normal fix obtained)                      ║
  ╚══════════════════════════════════════════════════════════╝
  │
  ├─ FASTLOC_MODE=2: raw measurement → depth pile → CloudLocate TX
  ├─ FASTLOC_MODE=1: degraded PVT → depth pile → Fastloc TX
  ├─ FASTLOC_MODE=0: no fix → Doppler only
  │
  ╔══════════════════════════════════════════════════════════╗
  ║  DIVE DETECTED (SWS)                                       ║
  ║  → Everything stops immediately                            ║
  ║  → SMD module powered off                                  ║
  ║  → Cooldown timer starts (MIN_SURFACE_CYCLE_INTERVAL_S)    ║
  ╚══════════════════════════════════════════════════════════╝
```

### Parameters

| Parameter | DTE Key | Default | Phase | Description |
|-----------|---------|---------|-------|-------------|
| SURFACING_BURST_INIT_S | ARP40 | 5 | 1 | Delay before Doppler #2 (seconds) |
| SURFACING_BURST_STEP_S | ARP41 | 1 | 1 | Increment per subsequent Doppler |
| SURFACING_BURST_MAX_S | ARP42 | 30 | 1 | Maximum Doppler interval cap |
| SURFACING_BURST_MAX_MSG | ARP43 | 0 | 1 | Max tick messages in Phase 1 (0=unlimited) |
| TR_NOM | ARP05 | 60 | 2 | GNSS TX interval (seconds) |
| NTRY_PER_MESSAGE | ARP19 | 0 | 2 | Retransmissions per GPS fix (0=once) |
| MIN_SURFACE_CYCLE_INTERVAL_S | UNP20 | 2700 | — | Cooldown between surfacing cycles (seconds) |
| GNSS_FASTLOC_MODE | GNP45 | 0 | 1 | 0=OFF, 1=DEGRADED_PVT, 2=CLOUDLOCATE |
| GNSS_CLOUDLOCATE_FORMAT | GNP46 | 0 | 1 | 0=MEASC12 (12B, LDK), 1=MEAS20 (20B, LDA2) |

### Phase 1 tick priority

At each Doppler burst tick (except tick #1 which is always Doppler), the firmware selects the best available data:

```
1. CloudLocate raw measurement (FASTLOC_MODE=2)  → LDK or LDA2
2. Degraded PVT (FASTLOC_MODE≥1)                 → Fastloc LDA2
3. Doppler (fallback)                             → VLDA4
```

The first available option is used. CloudLocate takes priority over Degraded PVT because the cloud server often computes a better position than the on-device degraded fix.

### Two independent counters

| Counter | Controls | Parameter | Scope |
|---------|----------|-----------|-------|
| Doppler burst count | All Phase 1 ticks (Doppler, Fastloc, CloudLocate) | ARP43 (SURFACING_BURST_MAX_MSG) | Per surfacing event |
| Depth pile burst_counter | Phase 2 GNSS retransmissions per fix | ARP19 (NTRY_PER_MESSAGE) | Per GPS fix |

These counters are **completely independent**. The Doppler burst limit does not affect GNSS TX, and vice versa.

### Historical positions in Phase 2

The depth pile **persists across dives** — it is not cleared on submersion.
Fixes obtained in previous surfacings remain in RAM and are transmitted in
later Phase 2 bursts, until the pile drains naturally or older entries are
evicted by the FIFO cap.

**Key implications:**

- Phase 2 (and therefore the transmission of any historical fix) is triggered
  **only by a fresh real fix in the current surfacing**. If a surfacing
  produces no fix, Phase 2 is never entered and historical fixes stay frozen
  in RAM, waiting for the next successful fix.
- When `ARGOS_DEPTH_PILE` (ARP16) is reached and a new fix arrives, the
  **oldest** entry is evicted via FIFO `pop_front()` — even if its retry
  burst was not yet complete. This is an intentional trade-off favoring
  fresh positions over stale retries on short surfacings.
- To carry more history, increase `ARGOS_DEPTH_PILE` (up to 24, paid in RAM).
  Lower values (e.g. 1 for UW model) send only the latest fix per Phase 2.

Example timeline with `ARGOS_DEPTH_PILE=4`:

```
Surfacing 1 → fix A         → pile = [A]      → Phase 2 sends A
Surfacing 2 → fix B         → pile = [A, B]   → Phase 2 sends [A, B]
Surfacing 3 → no fix        → Phase 1 only    → pile unchanged
Surfacing 4 → fix C         → pile = [A, B, C]→ Phase 2 sends [A, B, C]
Surfacing 5 → fix D         → pile = [A,B,C,D]→ Phase 2 sends [A,B,C,D]
Surfacing 6 → fix E         → pile = [B,C,D,E]→ A evicted, Phase 2 sends [B,C,D,E]
```

### Modulation switching

With adaptive modulation (`ARP54=1`), the firmware automatically switches RCONF between modulations:

| Message type | Modulation | Size | When |
|-------------|------------|------|------|
| Doppler | VLDA4 | 24 bits (3 bytes) | Phase 1 tick (no GPS data) |
| Fastloc | LDA2 | 192 bits (24 bytes) | Phase 1 tick (degraded PVT) |
| CloudLocate MEASC12 | LDK | 128 bits (16 bytes) | Phase 1 tick (raw snapshot) |
| CloudLocate MEAS20 | LDA2 | 192 bits (24 bytes) | Phase 1 tick (raw snapshot) |
| GNSS Short | LDK | 96 bits (12 bytes) | Phase 2 (single fix) |
| GNSS Long | LDA2 | 192 bits (24 bytes, 3 fixes max + CRC8) | Phase 2 (multi-fix depth pile) |
| Sensor | LDA2 | 192 bits (24 bytes, 184 data + CRC8) | Phase 2 (GPS + sensors) |

After each TX, the firmware pre-switches to VLDA4 so the next surfacing's first Doppler can be sent without delay. Exception: if the GPS is still acquiring with a degraded PVT (next tick will likely be Fastloc/LDA2), the pre-switch is skipped to avoid unnecessary RCONF churn.

### TCXO warmup optimization

| TX | TCXO warmup | Reason |
|----|-------------|--------|
| First TX after surfacing | **Skipped (0s)** | Fastest first satellite contact. PA boot (160ms) includes 50ms TCXO stabilization. |
| All subsequent TX | **Config value (ARP35)** | Full warmup for optimal RF quality |

### Post-burst behavior

After the Doppler burst ends (max messages reached or GPS fix transitions to Phase 2):

- If a **GPS fix arrives** (even after burst limit): Phase 2 GNSS TX activates immediately
- If **depth pile exhausts** (all NTRY sent): service waits for next GPS fix or next surface event
- If **no GPS fix and no dive**: no TX — the service is disabled until next UW→SURFACE transition
- A **second GPS fix** after depth pile exhaustion triggers a new immediate GNSS TX with fresh NTRY counter

**Key behavior:** Doppler messages are only sent during Phase 1 (reset at each surfacing). GNSS messages are sent at each GPS fix regardless of Phase 1 status. These are two independent message types with independent counters.

### Cooldown

After a successful surfacing cycle (Doppler + GNSS), the cooldown timer (`MIN_SURFACE_CYCLE_INTERVAL_S`, default 2700s = 45 min) prevents redundant TX if the animal surfaces again quickly. During cooldown:

- No GPS acquisition
- No satellite TX
- SWS is paused to save power
- Passive surfacing count is incremented (telemetry)
- A wake timer fires after cooldown expires to restart SWS and services

### Cooldown trigger modes

| Mode | DTE Key UNP30 | Value | When cooldown arms |
|------|---------------|-------|-------------------|
| AT_SURFACE | 0 | Immediately on surface detection | Arms before any TX |
| END_OF_DOPPLER | 1 | When Doppler phase ends (GPS fix or max msg) | Arms after burst |
| AFTER_FIRST_GNSS | 2 | After first GNSS TX with GPS data | Arms after useful data sent |
| AFTER_LAST_TX | 3 | After every TX with GPS data or during burst | Most conservative |

All modes: cooldown timer **starts on the next dive** (not on arming). Checked on subsequent surfaces via `is_in_cooldown()`. If active, all services are skipped and SWS is paused until the timer expires.

### CloudLocate details

CloudLocate uses raw GNSS signal measurements captured by the u-blox M10Q, sent to a cloud server (u-blox CloudLocate / Thingstream) which computes the position using precise ephemerides.

**Advantages over on-device GPS fix:**
- Works with as few as **1-2 visible satellites** (vs 4+ for on-device)
- Snapshot captured in **1-5 seconds** (vs 30-120s for cold start fix)
- Server has perfect ephemeris data (no stale almanac issue)
- Position accuracy: 10-500m depending on format and conditions

**Formats:**

| Format | Blob size | Satellite packet | Accuracy | Use case |
|--------|-----------|-----------------|----------|----------|
| MEASC12 | 12 bytes | LDK (fits in 128 bits) | ~100-500m | Argos: minimal bandwidth |
| MEAS20 | 20 bytes | LDA2 (fits in 192 bits) | ~50-200m | Argos: better accuracy |
| MEAS50 | 50 bytes | LoRa only | ~10-50m | LoRa: best accuracy (large payload) |

**Fallback chain at GPS timeout:**
```
CloudLocate raw available? → YES → send raw measurement → server computes position
                             NO ↓
Degraded PVT available?    → YES → send degraded GPS fix → position known but imprecise
                             NO ↓
No data                    → send "no fix" → Doppler only on next surfacing
```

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

# First-TX Latency Optimizations (since v4.1.5)

For SURFACING_BURST in particular (priority #3 in [CLAUDE.md](../CLAUDE.md): first TX after surface must be FAST), four optimizations have been layered to bring end-to-end Doppler #1 latency from ~2.0 s down to ~155 ms in the warm case.

| Optim | Commit | Saving | Mechanism |
|-------|--------|--------|-----------|
| Pre-warm Doppler packet | `555c324f` | Build is moved off the critical path | `prepare_doppler_packet()` called at dive event (UW=true) and on each peer-event while underwater (battery + ADC available). Packet is ready in RAM when surface arrives. Refresh threshold 1 h. |
| Skip `state_idle` on warm-packet path | `acf24506` | ~40-100 ms | When `m_packet_buffer.length() > 0` at end of `state_load_kmac`, go straight to `transmit_pending` instead of routing through `state_idle` first. |
| Shorten VDD discharge after dive | `acf24506` | ~50-100 ms | If `now - m_last_power_off_ms >= 5 s` (natural decay during dive), skip the redundant VDD discharge wait at next power-on. The sealed turtle case always satisfies this. |
| Cold-reboot STM32WL on every soft reset | `6018ace9` | Avoids cascade failure | Eliminates the "looks like a regression but isn't" pattern where leftover STM32WL state from previous SPI session produces INVALID_CMD bursts. See [19 — SMD Timing Optimizations § 2](19-‐-SMD-Timing-Optimizations-and-Autofallback.md#2-the-cold-reboot-gotcha-must-respect). |

**End-to-end latency budget** (typical sealed deployment, ANO data fresh):

```
T+0      Surface event (SWS L1-L5 detection)
T+0      ArgosTxService::notify_peer_event(UW=false) → m_is_surfacing_burst=true
T+0      service_next_schedule_in_ms → return 0 → schedule_at(now)
T+5ms    process_doppler_burst() — pre-built packet retrieved
T+10ms   SmdSat::send() → power_on() → state_starting
T+25ms   state_powering_on (FAST 20 ms + VDD-decay skip)
T+55ms   state_idle_pending (SPI boot 30 ms)
T+115ms  state_load_kmac (TCXO=0 if warm, LPM, skip explicit KMAC reload)
T+125ms  state_transmit_pending (skip state_idle)
T+135ms  initiate_tx SPI cmd, VPA released
T+155ms  RF modulation ACTIVE on antenna  ← critical path end
```

Cold-path (full re-init, ANO stale): ~600-1400 ms — see [19 — SMD Timings § 3.4](19-‐-SMD-Timing-Optimizations-and-Autofallback.md#34-cumulative-gain-fast-vs-safe).

# Rolling rate limiter — applies to ALL TX

`RATE_LIMIT_EN` (RLP01, off by default) caps total Argos TX in a sliding window (default 10 / hour). When the limit is reached, **even the first ping of a SURFACING_BURST is deferred**. This is the single intentional exception to "first-TX fast" priority — battery preservation (priority #2) wins over latency (priority #3).

See [20 — Rate Limiter](20-‐-Rate-Limiter.md) for design and field-debugging.

# HAULED mode override

When the device has been dry for > `HAULED_IDLE_THRESHOLD_H` hours (default 24 h, opt-in via `HAULED_DETECT_EN`), the comm-side params are overridden to a conservative HAULED profile (typically LEGACY mode + 2 h interval + GNSS off or REUSE_LAST). Cooldown / rate-limit gates still apply on top.

See [21 — HAULED-Mode Auto-detection](21-‐-HAULED-Mode-Auto-detection.md) for full state machine and parameter overrides.

# SMD timing FAST/SAFE autofallback

On `ARGOS_SMD=1` boards (LinkIt V4 SMD, RSPB), the SMD module's timing constants are runtime-selectable between **FAST** (default, ~155 ms first TX) and **SAFE** (v4.1.4 timings, ~330 ms first TX). After 3 consecutive errors, the autofallback engages SAFE and persists `SMD_DEGRADED_MODE=1`. Retest FAST after `m_safe_trust_window_hours` (initial 1 h, doubles on each failure, cap 24 h).

See [19 — SMD Timing Optimizations & Autofallback](19-‐-SMD-Timing-Optimizations-and-Autofallback.md).

# GNSS Strategy: REUSE_LAST

When `gnss_strategy = BaseGnssStrategy::REUSE_LAST` (e.g. via `HMP13=1` in HAULED mode, or any future per-phase override from Plan 2), the depth-pile cache is consulted instead of powering on the GPS. A cached fix older than `GNSS_REUSE_FIX_MAX_AGE_S` (GNP50, default 24 h) is rejected, and the firmware falls back to Doppler-only TX automatically. This is the **standard low-power positioning path** when the animal is unlikely to have moved (HAULED, deep sleep cycles).

---

*Last updated: 2026-05-22*
