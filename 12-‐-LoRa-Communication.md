# 12 — LoRa Communication

Complete reference for the **LoRa terrestrial communication subsystem** (RAK3172-SiP, Semtech SX1262, LoRaWAN 1.0.3). Covers ABP vs OTAA activation, EU868 / DR trade-offs, ETSI DCS compliance, packet formats, ChirpStack/TTN setup, and the key behavioral differences with the Argos satellite stack documented in [11 — Satellite Communication](11-‐-Satellite-Communication.md).

> **Source**: [`ports/nrf52840/core/hardware/lora_rak3172/`](../../ports/nrf52840/core/hardware/lora_rak3172/), [`core/services/lora_tx_service.cpp/hpp`](../../core/services/lora_tx_service.cpp), [`core/services/lora_packet_builder.hpp/cpp`](../../core/services/lora_packet_builder.hpp).
> **CMake**: `LORA_RAK3172=ON` — mutually exclusive with `ARGOS_SMD=ON`.

---

## Differences vs Argos Satellite (cheatsheet)

| Aspect | **Argos (KIM2 / SMD)** | **LoRa (RAK3172)** |
|---|---|---|
| **Coverage** | Global satellite (CLS / Kineis) | Terrestrial gateway-dependent (range 2-30 km LoS per DR) |
| **Module** | KIM2 (CLS) or STM32WL co-MCU (SMD) | RAK3172-SiP (SX1262) |
| **Bus** | UART (KIM / SMD-UART 9600) or SPI 2 MHz (SMD-SPI) | UART |
| **Protocol** | Argos legacy CLS (KIM) or A+ binary KMAC (SMD) | LoRaWAN MAC 1.0.3 |
| **Security** | A+ KMAC AES-128 (SMD only) | LoRaWAN AppKey + session keys (OTAA) / fixed keys (ABP) |
| **Power-off between TX** | Always — `SAT_PWR_EN=LOW` | Optional (`LORA_POWER_OFF_UNDERWATER`); default OFF → standby Stop2 ~1.7 µA |
| **First-TX latency (warm)** | ~155 ms (SMD FAST) | ~10 ms (standby wake) |
| **First-TX latency (cold)** | ~600-900 ms (SMD) / ~2 s (KIM) | ~2.8 s (cold boot + configure) |
| **Modulations** | LDK (12 B) / LDA2 (24 B) / VLDA4 (3 B) | SF7–SF12, BW 125/250 kHz — DR0-DR7 (EU868) |
| **Payload limit per TX** | 24 B (LDA2 max) | 51 B (DR0-DR2) → 222 B (DR4-DR5) |
| **Packet header** | 3-bit type field | 14-bit common header (type 3 + flags 4 + voltage 7) |
| **CRC** | LDA2: firmware CRC8 byte 23; LDK/VLDA4: modem-added | LoRaWAN MIC (4 B) added by stack |
| **GPS Multi format** | 3 fixes max per LDA2 frame, fixed 4-bit delta-time-loc | 5-15 fixes per frame (DR-dependent), per-entry 16-bit DELTA_T_MIN (newest-first) |
| **CloudLocate raw blob** | MEASC12 (12 B) or MEAS20 (20 B) | MEASC12 / MEAS20 / **MEAS50** (50 B, LoRa only) |
| **Sensor packet** | 5-bit self-describing mask, capped at 184 useful bits | 6-bit mask, AXL always includes die temp (budget permitting) |
| **Duty-cycle regulation** | None — Argos has its own ground-segment policy | **ETSI EN 300 220 enforced by RAK3172** (`AT+DCS=1`): 1 % on g1/g4, 0.1 % on g2, 10 % on g3 |
| **Adaptive Data Rate (ADR)** | N/A | Optional (`LORA_ADR`, default off for mobile turtle) |
| **TX cost (per packet, max payload)** | ~210 µAh per Doppler TX (Argos) | ~3.3 **µAh** at SF7 for 100 ms (120 mA × 0.1 s); ~120 mA peak |
| **Pass scheduling** | PASS_PREDICTION (mode 1) with AOP data | Any time — `LORA_DCS` enforces inter-TX gap |
| **Rate limiter (RLP01-03)** | Applies | Does **not** apply (rate limiter is Argos-only in current firmware) |

**Net implication for SURFACING_BURST**:
- Argos can fire **first ping at ~155 ms** post-surface; LoRa fires at ~10 ms warm (standby) but the configure path adds ~2.8 s if the RAK3172 was fully powered off (`LORA_POWER_OFF_UNDERWATER=ON` or cold boot).
- LoRa **DR3+ is the practical floor** for sea turtles with MEAS50 fastloc; lower DR works but with ToA ≥ 1 s and 50-300 s off-time afterwards which won't fit a 30 s surfacing.
- LoRa **payload budget is much larger** — you can pack 13 GPS fixes per packet on DR3 vs Argos's 3-fix LDA2 limit.

---

## What's new in v4.1.7 / v4.1.8 (LoRa-relevant)

- **SURFACING_BURST cached GPS/Fastloc on 1st ping** (`36ddd114`): Phase-1 surfacing burst previously sent pure status pings (battery only, no position) until a live fix arrived. Now the **1st ping carries the most recent cached position** between the last GPS fix and the last Fastloc/degraded PVT. If no cached position exists (first deployment, no prior fix ever), a single status-pure ping is sent then the burst is **silenced** (`m_is_surfacing_burst=false`, `m_awaiting_surfacing=true`) until the next surfacing event. END_OF_DOPPLER cooldown is armed for parity with the max-msg-reached branch. Scheduler change: the 1st-ping CloudLocate defer (waiting up to `GNSS_ACQ_TIMEOUT` for raw) is **skipped when any cached position is available** — 1st TX fires immediately at surface using the cache as "prepared underwater" content.
- **New cache `m_last_fastloc_log_entry`** in `ConfigurationStore` (RAM), populated by `gps_service::task_process_degraded_gnss_data` alongside the existing `m_last_gps_log_entry` FIX cache.
- **Skip `state_idle` on standby wake** (`e322fb26`, v4.1.8): when a packet is queued on standby wake, the LoRa state machine goes directly to TX (saving ~100 ms on the surface critical path — mirrors the Argos warm-packet skip). Guarded by `m_config_reload_pending` so a PARMW between dive warm-up and surface still drops the stale packet and reconfigures.
- **Log demotions on hot paths** (`e322fb26`): `state_power_on retry`, `state_standby_enter`, `state_transmit_enter`, progressive ping interval, 6 payload dumps (gps/sensor/status_burst including cached). LFS commit was ~50-300 ms per emit. ~5-10 min/day TX time recovered on a 1-yr deployment.
- **LPM readback** (`e322fb26`): `AT_GET_LPM` / `AT_GET_LPMLVL` enum entries + cmd table rows appended (existing ATCmd enum values stay stable — `AT_SLEEP_NOW` stays at 45). `LRP15 LORA_LP_MODE` docstring updated to reflect Stop1 (~3 µA, wake-on-UART1) vs Stop2 limitation on this PCB.
- **CloudLocate 1st STATUS skipped when FASTLOC_MODE=CLOUDLOCATE** (`654dcc9e`): the 1st surfacing-burst ping is deferred up to `GNSS_ACQ_TIMEOUT` waiting for raw data. Saves one TX per surfacing burst on the happy path. Safety fallback: if GPS never emits raw before the timeout, a normal STATUS ping fires.
- **`MAC_TX_TIMEOUT/MAC_ERROR` no longer arms AFTER_LAST_TX cooldown** (`dbcca4fe`): `is_tx_finished` now distinguishes `MAC_TX_DONE` from `MAC_TX_TIMEOUT/MAC_ERROR`.
- **AFTER_LAST_TX / AFTER_FIRST_GNSS only re-arm cooldown when NOT in cooldown** (`dea5d734`): DUTY_CYCLE / LEGACY / PASS_PREDICTION modes were creeping the cooldown timer forward by one interval per cycle (TX fired during cooldown reset `m_cooldown_armed`). Now gated.

---

## LoRa TX Service Behavioral Flows

### TX Scheduling Dispatch and Gates

The LoRa TX service gates every transmission through the following checks, then dispatches to one of three schedulers based on `ARGOS_MODE` (ARP01):

```mermaid
flowchart TD
  A["service_next_schedule_in_ms()"]
  B{"Low-battery profile active<br/>and SOC below<br/>LB_CRITICAL_THRESH?"}
  C["save_params then power down"]
  D{"ARGOS_MODE == OFF?<br/>ARP01"}
  E["SCHEDULE_DISABLED"]
  F{"ARGOS_MODE — ARP01"}
  G["schedule_duty_cycle<br/>hour mask ARP18"]
  H["schedule_legacy<br/>TR_NOM ARP05"]
  I["Phase 1 or Phase 2<br/>burst logic"]

  A --> B
  B -->|"Yes"| C
  B -->|"No"| D
  D -->|"Yes"| E
  D -->|"No"| F
  F -->|"DUTY_CYCLE"| G
  F -->|"LEGACY"| H
  F -->|"SURFACING_BURST"| I
```

> **Order matters here.** The critical-battery check runs *before* the mode
> test, so a tag below `LB_CRITICAL_THRESH` powers down whatever mode it is in —
> including `OFF`. Unlike the Argos service, LoRa has no cooldown or rate-limit
> gate on this path; the cooldown is consulted in the dive and surfacing
> handlers instead.

**Gates (executed in order before mode dispatch):**
1. **Mode OFF** — if `ARGOS_MODE = OFF`, service is disabled entirely
2. **Critical Battery** — if `LB_EN=1` and `SOC < LB_CRITICAL_THRESH`, board powers down
3. **Cooldown** (checked inside schedulers, not here) — when active, TX is held back by increasing next-schedule time

**Scheduler modes dispatch to:**
- **DUTY_CYCLE** — uses hourly mask (ARP09) to permit TX only in allowed hours
- **LEGACY** — fixed nominal period (TR_NOM / ARP05) with optional jitter (ARP02 / ARP03)
- **SURFACING_BURST** — phase-based: status heartbeat burst until GNSS fix, then position TX at nominal interval

### Packet Type Decision

Once a TX is scheduled, `service_initiate()` calls `m_scheduled_task`, which is set in `service_next_schedule_in_ms()` based on:

```mermaid
flowchart TD
    A["TX scheduled"]
    B{"Clock set<br/>and<br/>GNSS enabled?"}
    C["Use status<br/>heartbeat"]
    D["Enter<br/>depth-pile branch"]
    E{"Depth pile<br/>has eligible<br/>entries?"}
    F["Status heartbeat<br/>14-bit header:<br/>type, flags,<br/>battery only"]
    G{"SENSOR_TX_ENABLE<br/>AXL/ALS/PH/etc?"}
    H["GPS burst<br/>GPS_MULTI or<br/>GPS_SINGLE + deltas"]
    I["Sensor burst<br/>GPS + sensor<br/>bitmask + data"]
    
    A --> B
    B -->|Clock unset| C
    B -->|Clock set| D
    C --> F
    D --> E
    E -->|No eligible| F
    E -->|Yes| G
    G -->|Sensor disabled| H
    G -->|Sensor enabled| I
```

**Depth pile:** Accumulates up to `ARGOS_DEPTH_PILE` (ARP16) of the most recent GPS/Fastloc entries from GNSS and sensor services. Retrieved in `retrieve_gps()` or `retrieve_sensor_single()` calls. The pile is **not** emptied between surfacings (persists across dives), so older positions from prior surfacings can still be sent if fresh fixes are slow to arrive.

**Eligibility check:**
- Entry has `valid=true` and `burst_counter > 0` (retries remaining)
- Non-fix entries (CloudLocate, degraded PVT, NO_FIX) are **purged** when a real GPS fix arrives (see section [Handling failed GPS fixes](#handling-failed-gps-fixes-no_fix-in-the-pile))

### Device Error Backoff and Suspension

When a TX fails (radio error, MAC timeout, etc.), the service increments a consecutive-error counter and enters an exponential backoff. After 3 strikes, TX is suspended for 1 hour (configurable), then a probe transmission is allowed through:

```mermaid
sequenceDiagram
    participant Sched as Scheduler
    participant Svc as LoRaTxService
    participant KineisDevice
    
    Sched->>Svc: service_next_schedule_in_ms()
    Svc-->>Sched: return time_until_next_tx
    Sched->>Svc: service_initiate()
    Svc->>KineisDevice: send(packet)
    
    alt TX Success
        KineisDevice-->>Svc: KineisEventTxComplete
        Svc->>Svc: m_consecutive_device_errors = 0
        Svc-->>Sched: service_complete()
    else TX Fails (MAC_TX_TIMEOUT, MAC_ERROR, etc.)
        KineisDevice-->>Svc: KineisEventDeviceError
        Svc->>Svc: if m_is_tx_pending: m_consecutive_device_errors++
        
        alt Errors < 3
            Svc->>Svc: backoff = 2^(n-1) * 60s<br/>capped at 10m
            Svc->>Svc: m_sched.set_earliest_schedule<br/>(now + backoff)
            Svc-->>Sched: service_complete()<br/>with retry
        else Errors >= 3 (SUSPENSION)
            Svc->>Svc: m_device_error_suspend_until<br/>= now + 3600s (ARP_TX_ERROR_SUSPEND_S)
            Svc-->>Sched: service_complete()<br/>no reschedule
            Note over Svc: TX is SKIPPED<br/>for 1 hour
        end
    end
    
    alt After Suspension Expires
        Sched->>Svc: service_initiate() [PROBE]
        Note over Svc: m_consecutive_device_errors<br/>stepped back below MAX
        Svc->>KineisDevice: send(packet) [ONE ATTEMPT]
        
        alt Probe Succeeds
            KineisDevice-->>Svc: KineisEventTxComplete
            Svc->>Svc: m_consecutive_device_errors = 0
            Note over Svc: Suspension ends,<br/>normal TX resumes
        else Probe Fails
            KineisDevice-->>Svc: KineisEventDeviceError
            Svc->>Svc: m_consecutive_device_errors = MAX
            Svc->>Svc: m_device_error_suspend_until<br/>= now + 3600s
            Note over Svc: Suspension re-armed<br/>for another hour
        end
    end
    
    Note over Svc: Surface event or<br/>successful TX clears<br/>suspension sooner
```

**Constants:**
- `DEVICE_ERROR_MAX_CONSECUTIVE = 3`
- `DEVICE_ERROR_BACKOFF_BASE_MS = 60000` (1 min)
- `DEVICE_ERROR_BACKOFF_MAX_MS = 600000` (10 min)
- `LORA_TX_ERROR_SUSPEND_S = 3600` (1 hour, configurable at build time)

**Gate on error counting:** Only TX failures with `m_is_tx_pending=true` increment the counter. Warm-up or join failures that don't send a packet are logged but not counted, preventing false positives from blocking the service.

### SURFACING_BURST Flow

When the turtle surfaces and `ARGOS_MODE = SURFACING_BURST`, the TX service enters a two-phase burst:

```mermaid
sequenceDiagram
    participant SWS as Underwater<br/>Sensor
    participant GPS as GNSS Service
    participant TX as LoRaTxService
    participant Device as LoRa Device
    
    SWS->>TX: notify_peer_event(dry=true)
    activate TX
    Note over TX: m_is_surfacing_burst = true<br/>m_status_burst_count = 0<br/>m_has_gnss_fix_since_surfacing = false
    
    Note over TX: Phase 1: Status Burst
    loop Every SURFACING_BURST_INIT_S + (count-1) * SURFACING_BURST_STEP_S
        TX->>TX: m_status_burst_count++
        TX->>TX: Check cached position<br/>(last GPS fix or Fastloc)
        
        alt Cached position available
            TX->>Device: send(SENSOR packet<br/>with cached position)
        else No cached position
            TX->>TX: If FASTLOC_MODE=CLOUDLOCATE:<br/>wait GNSS_ACQ_TIMEOUT for raw
            alt Raw data arrived
                TX->>Device: send(CLOUDLOCATE packet)
            else Timeout (no raw)
                TX->>Device: send(STATUS heartbeat<br/>battery only)
                Note over TX: First ping only,<br/>no cache:<br/>silence burst<br/>m_is_surfacing_burst = false
            end
        end
        
        alt Max messages reached
            TX->>TX: m_is_surfacing_burst = false<br/>m_awaiting_surfacing = true
            break End burst
        end
    end
    
    GPS->>TX: notify_peer_event(FIX received)
    Note over TX: Phase 2: GNSS Position TX
    TX->>TX: m_has_gnss_fix_since_surfacing = true<br/>Purge non-fix entries from depth pile
    
    loop Until depth pile empty or max messages
        TX->>Device: send(GPS_MULTI or SENSOR<br/>with position(s))
        TX->>TX: Use TR_NOM (ARP05) interval
    end
    
    Note over TX: Burst ends, depths pile depleted
    TX->>TX: m_is_surfacing_burst = false<br/>m_awaiting_surfacing = true<br/>Schedule status heartbeat at TR_NOM
    
    deactivate TX
```

**Phase 1 — Status Burst (battery + optional position):**
- Fires immediately upon surface (or after DRY_TIME_BEFORE_TX)
- Progressive interval: `INIT_S + (count-1) × STEP_S`, capped at `MAX_S`
- Stops when `MAX_MSG` is reached or a GNSS fix arrives
- Each ping carries the most recent cached position (GPS or Fastloc) if available

**Phase 2 — GNSS Position TX:**
- Triggered by the first real GPS fix since surfacing
- TX immediately, then use nominal interval `TR_NOM` (ARP05)
- Empties depth pile of eligible entries (up to the count field limit, 4-bit = 15 max)
- Purges non-fix entries (CloudLocate, degraded PVT) before starting phase 2

**Post-burst:**
- Service sends status heartbeat at `TR_NOM` while waiting for next surfacing
- Cooldown starts on dive (not on surface) — parity with Argos

---

## Why ABP over OTAA for Turtles?

| | OTAA | ABP |
|---|---|---|
| **Time to first TX** | 13–146 s (supervised join window) | **~3–4s** (no join needed) |
| **After standby wake** | ~10ms (if already joined) | ~10ms |
| **Security** | Session key rotation | Fixed session keys |
| **Roaming** | Yes | No |
| **Counter sync** | Automatic | Manual (needs flash persistence) |

**Verdict: Use ABP for turtle trackers.** The 10–143 s saved at each surfacing is critical when the animal surfaces briefly.

> **Note:** ABP requires manual key provisioning on both the device and the network server (TTN/ChirpStack). Session keys are fixed for the device lifetime. Frame counter persistence is handled by the firmware via flash storage.

---

## Aggressive LoRa Configuration

### Firmware Parameters (DTE commands)

```bash
# === Join Mode: ABP (no join latency) ===
PARMW LRP07 0           # LORA_NJM = 0 (ABP)

# === ABP Credentials ===
PARMW LRP04 <DEVADDR>   # 8 hex chars from TTN
PARMW LRP05 <APPSKEY>   # 32 hex chars from TTN
PARMW LRP06 <NWKSKEY>   # 32 hex chars from TTN

# === Data Rate: DR5 (SF7) — fastest TX ===
# SF7 = ~5s TX for 51 bytes, ~100ms for small packets
# Range: ~2-3 km LOS (sufficient for coastal deployments with nearby gateways)
PARMW LRP10 5           # LORA_DR = 5 (SF7/125kHz)

# === ADR: OFF (mobile device) ===
# ADR assumes static device — network would lower DR over time
PARMW LRP11 0           # LORA_ADR = false

# === TX Power: Maximum ===
PARMW LRP12 0           # LORA_TXP = 0 (+16 dBm EIRP, EU868 max)

# === Unconfirmed TX (no ACK needed) ===
# Saves RX window time and avoids downlink dependency
PARMW LRP13 0           # LORA_CFM = false

# === Band: EU868 ===
PARMW LRP08 4           # LORA_BAND = 4 (EU868)

# === Low Power Mode: Standby (fast wake) ===
# Standby = 1.7µA, wake ~10ms vs Shutdown = 0µA, wake 2.5s
PARMW LRP15 1           # LORA_LP_MODE = 1 (standby)

# === FPort ===
PARMW LRP14 2           # LORA_FPORT = 2 (application port)

# === Class A (default, lowest power) ===
PARMW LRP09 0           # LORA_CLASS = 0 (Class A)
```

### TX Mode Configuration

```bash
# === Surfacing Burst Mode (optimal for turtles) ===
PARMW ARP01 5           # ARGOS_MODE = SURFACING_BURST

# === Burst timing ===
PARMW ARP40 5           # SURFACING_BURST_INIT_S = 5s (first status after 5s)
PARMW ARP41 10          # SURFACING_BURST_STEP_S = 10s (progressive interval)
PARMW ARP42 60          # SURFACING_BURST_MAX_S = 60s (cap)
PARMW ARP43 0           # SURFACING_BURST_MAX_MSG = 0 (unlimited status bursts —
                        #  OK in SURFACING_BURST; NEVER 0 in DOPPLER mode)

# === Include sensors in TX (per-sensor TX aggregation) ===
# There is no global SENSOR_TX_ENABLE param — each sensor has its own
# *_ENABLE_TX_MODE (0=OFF 1=ONESHOT 2=MEAN 3=MEDIAN):
PARMW AXP05 1           # AXL_SENSOR_ENABLE_TX_MODE = ONESHOT (AXL in TX packet)
                        # (pressure PRP04, thermistor THP06, sea-temp STP04, ...)

# === Nominal TX interval (after GNSS fix acquired) ===
PARMW ARP05 120         # TR_NOM = 120s (TX every 2 min when surfaced with GPS)

# === Dry time before TX ===
PARMW UNP02 3           # DRY_TIME_BEFORE_TX = 3s (minimal delay)

# === Depth pile (multi-GPS) ===
PARMW ARP16 4           # ARGOS_DEPTH_PILE = 4 (accumulate 4 GPS entries per packet)
```

> **Note** — `ARGOS_DEPTH_PILE` (ARP16) is also used by the LoRa stack despite the
> "ARGOS_" prefix. It sets the in-RAM capacity of the GPS pile and its retrieval
> slots: `ceil(depth / max_entries)` slots of up to `max_entries` entries, rotated
> on every GPS TX. The number of positions per GPS frame is
> `min(15, 1 + floor((8 × payload_limit − 104) / 66))`: **5** on DR0-DR2 (51 B),
> **13** on DR3 (115 B), **15** on DR4-DR5 (4-bit count field). On the Cyprus image
> (`LORA_MOTION_EXT`), GPS frames reserve 4 B for the MOTION block: **12** at DR3.
> See [Multi-GPS Entries per Packet](#multi-gps-entries-per-packet).
> The legacy DTE param `GNSS_NBLASTFIX_TOSEND` was removed in v4.x — use
> `ARGOS_DEPTH_PILE` instead. Some GUIs may still display "GNSS_NBLASTFIX_TOSEND"
> but should internally map to the same DTE key `ARP16`.

> **Bounded depth pile (v4.x)** — `ARGOS_DEPTH_PILE` now also limits the
> *effective* in-RAM capacity of the pile (previously it was hardcoded to 24 and
> the param only controlled retrieval slot rotation). When a new fix arrives on a
> full pile, the oldest entry is evicted via FIFO `pop_front()` **even if its
> retry burst is not yet complete**. This is intentional — short turtle
> surfacings cannot finish a full retry burst, so we prefer fresh data over stale
> retries. To keep zero retry loss, set `ARGOS_DEPTH_PILE ≥ NTRY_PER_MESSAGE × (fix arrival rate / TX rate)`.

> **GPS_MULTI v2 (breaking change v4.x)** — the per-packet timestamp encoding
> switched from a single 4-bit `delta_time_loc` global field to a per-entry
> 16-bit `DELTA_T_MIN` (minutes-back). Entries are now emitted **newest-first**.
> This fixes timestamp reconstruction when surfacings are irregular. The server
> decoder MUST be updated before flashing firmware that emits this format — see
> [12 — LoRa § Packet formats](#lora-packet-encoding-format).

### Timing Breakdown — Fastest Path (ABP + DR5 + Standby)

```
T=0.0s  Turtle surfaces → SWS detects dry
T=0.0s  BMA400 wakeup → GPS power on (if AXL pre-trigger enabled)
T=3.0s  DRY_TIME_BEFORE_TX expires → LoRaTxService reschedule
T=3.0s  RAK3172 wake from standby (~10ms)
T=3.1s  AT+SEND status heartbeat (battery) → TX ~100ms at SF7
T=3.2s  ✅ FIRST MESSAGE SENT (3.2s after surfacing)
T=5-15s GPS fix (warm start + AssistNow)
T=15.1s AT+SEND GPS position → TX ~200ms at SF7
T=15.3s ✅ GPS POSITION SENT
```

**Comparison with OTAA:**
```
T=0.0s  Surface → SWS
T=3.0s  RAK3172 wake → AT+JOIN
T=13-146s Join procedure (supervised window, see the calculation below)
T=146.1s AT+SEND status → ❌ too late, the turtle has dived again
```

> **The join window is 146 s**, not 83: `(8 × 7 s)` of airtime plus RX windows, `+ (7 × 10 s)` of interval between attempts, `+ 20 s` of margin — constant `JOIN_WINDOW_MS`, `ports/nrf52840/core/hardware/lora_rak3172/lora_rak3172.hpp:175-181`. The "8 attempts × 10 s worst case" formula given here until 2026-09 left out the cost of each attempt itself. This figure is also how long the radio stays on at each dispatch when no gateway is in range: it is what governs the battery budget while the network is unavailable.

### ABP cold-boot timing (after a DFU / battery swap)

The **cold-boot** path (RAK3172 module fully powered off, no preserved Stop2 standby) is taken only once, after a DFU or a battery change. Optimized in May 2026 for the shortest possible time to the 1st TX:

| Phase | Before optimization | After optimization | Detail |
|---|---|---|---|
| `power_on` boot wait | 2000 ms (hardcoded) | **1000 ms** initial + aggressive retry | `state_power_on()`: first AT_TEST ping at T+1000 ms (was T+2000 ms), 8 retries at 300 ms (was 4 at 500 ms), per-ping timeout 400 ms (was 2000 ms) |
| `configure`, 13 AT steps | ~150 ms × 13 = 1950 ms | **~120 ms × 13 = 1560 ms** | Inter-step delay 50 ms → **20 ms** in `state_configure()` (the blocking `send_AT` of ~50-100 ms remains; the scheduler still has ample room to tick BLE/sensors) |
| ABP transition to `idle` | 3 ticks of 100 ms (case 14→100→101→idle) | **1 tick (case 14 → idle directly)** | Short-circuit in `state_configure()` case 14: if `m_config.njm == 0` (ABP), skip the common path and `LORA_STATE_CHANGE(configure, idle)` directly |
| **Total cold boot → idle, ready to TX** | **~4350 ms** | **~2760 ms (-1.6 s, -37 %)** | |

**Waking from Stop2 standby** (the nominal cycle between 2 surfacings) stays at ~10 ms — already optimal, left untouched.

**Safety kept**: if the RAK3172 is slow to boot (cold, weak supply), the 8 retries with a 400 ms active wait absorb a boot of up to ~3 s; beyond that it falls into `state_error` after ~5.9 s (vs ~11 s before — a faster fail-fast when the module is really dead).

---

## Moored Mode — adaptive cadence for boat trackers (2026-08)

A vessel spends most of its life stationary: alongside, at anchor, on a buoy.
Pushing an identical position every minute burns battery and ETSI duty-cycle
for zero information. `MooredModeService` detects that and stretches both the
GNSS acquisition period and the TX interval until the boat moves again.

- **Parameter reference**: [09 — Parameters → Moored vs Underway
  Mode](09-‐-Parameters.md#moored-vs-underway-mode-2026-08-cyprus-boat-tracker)
- **How to choose the values** (radius, cadence, accelerometer debounce, profiles,
  common misconfigurations, commissioning checklist): [09 — Parameters →
  Configuring moored mode](09-‐-Parameters.md#configuring-moored-mode)

What follows is the LoRa-specific half.

### The heartbeat carries a position (MRP08)

While moored, the GNSS cadence is stretched. A TX's frame type is chosen when
it is scheduled, right after the previous TX: if the depth pile then holds no
eligible entry, the TX runs `LoRaTxService::process_status_burst()` when it
fires, even if a NO_FIX marker has entered the pile meanwhile. Before
this change that path could only send a **STATUS-PURE** frame (battery volts,
no position) on a periodic tracker: the "most recent cached position" branch
was gated behind `m_status_burst_count > 0`, a counter that only ever advances
inside a `SURFACING_BURST` phase-1, so it was unreachable in `LEGACY` /
`DUTY_CYCLE`.

`MOORED_TX_LAST_POS` (**MRP08**, default true) opens that branch when the
classifier is engaged. The hourly heartbeat then carries the most recent of the
last GPS fix and the last Fastloc/degraded PVT, as the ordinary **SENSOR**
packet (`build_sensor_packet`) — **no new frame type, no backend change**. The
battery field is refreshed at send time (from a sample at most 30 min old, see
[Parameters — Battery](09-‐-Parameters.md#battery--system-status-read-only)), so the
frame reports current volts with a cached position. That position is held in RAM with its original
timestamp: the frame repeats a position the tag already transmitted. The cache
is empty after a reboot, and the heartbeat is then a STATUS. While the GNSS
keeps failing, moored heartbeats can alternate a GPS frame carrying the NO_FIX
marker and this SENSOR (or STATUS) frame.

Both `MRP00` and `MRP08` default in a way that leaves existing LoRa turtle
deployments byte-identical: the branch is unreachable unless moored detection
is explicitly enabled.

### Duty cycle

With `LORA_DCS_ENABLE=ON` (mandatory in the EU — see the cheatsheet above),
stretching `MRP06` to an hour puts the tracker far below the 1 % g1 budget
while moored, which is exactly the headroom you want available for the burst of
position reports when the boat gets under way.

### ADR stays off

`LORA_ADR` (LRP11) must remain 0 even though a moored vessel *looks* static to
the network server. ADR would ratchet the data rate down while alongside, and
the boat would then leave the berth on a DR tuned for a stationary tracker
under a known gateway.

### Bench validation — no antenna, no boat

Build with the bench console (`--bench` implies `--debug`), then drive the
classifier with injected fixes over USB-CDC:

```
./scripts/build_linkitv4_lora_cyprus.sh --clean --bench
```

```
%OP
%MOORED                       # en=1 state=UNDERWAY ref=0 still=0/3 ...
%GPS 34.7500 33.0300          # plants the reference anchor
%GPS 34.7500 33.0300          # still 1/3
%GPS 34.7500 33.0300          # still 2/3
%GPS 34.7500 33.0300          # -> MOORED
%MOORED                       # state=MOORED d_last_fix=0.0 m
%SCHED                        # GNSS and LORATX periods must have stretched
%GPS 34.7550 33.0300          # ~550 m -> UNDERWAY + immediate TX
%SCHED                        # periods back to ARP11 / ARP05
```

`%MOORED` reports `en / state / ref / still / motion / radius / holdoff` plus
the live distance from the anchor — it is what makes calibrating `MRP01` and
the `AXP03`/`AXP04` accelerometer threshold a measurement rather than a guess.

### The one thing that needs real hardware

Everything above validates by injection. The accelerometer threshold does not:
`AXP03`/`AXP04` have to be set above the berth's roll and below a genuine
departure. Too sensitive and swell trips an exit every `MRP04`; too coarse and
the tracker waits for the next scheduled fix (up to `MRP05`) to notice the boat
left. Calibrate on the water, watching `%MOORED`'s `motion=` counter.

---

### MOTION debug block (Cyprus build, `LORA_MOTION_EXT`)

Firmware built with `scripts/build_linkitv4_lora_cyprus.sh` appends a 4-byte **MOTION** block to every uplink except CloudLocate: GPS_SINGLE, GPS_MULTI, SENSOR and STATUS. Every other LoRa build is unchanged. It is debug telemetry for tuning moored mode: it reads no sensor and changes no decision.

**Detection.** The block is byte-aligned. The base frame keeps its own zero padding, and the block is always the **last 4 bytes**. A decoder computes the base length from the type (plus `count` for GPS, `mask` and the fastloc flag for SENSOR). The block is present iff `payload_len == ceil(base_bits / 8) + 4` and its first nibble is `0x1`.

| Bits (MSB first) | Field | Encoding |
|---|---|---|
| 0-3 | tag | `0x1` = MOTION v1 |
| 4 | moored | 1 = the classifier is in MOORED |
| 5 | axl_holdoff | 1 = accelerometer exits suppressed by `MOORED_AXL_HOLDOFF_S` |
| 6-7 | reserved | 0 |
| 8-15 | wakeups | accelerometer wake-ups not yet carried by a transmitted frame, saturating at 255 |
| 16-23 | min_since_wakeup | whole minutes since the last wake-up; 254 = 254 min or more; 255 = no wake-up since boot, or RTC behind the wake-up. The RTC is always set at boot on LinkIt V4, from `LAST_KNOWN_RTC` or the virtual epoch 1: a wake-up stamped before the first GNSS fix of a boot is aged against that clock, and reads too old once the fix steps it to real UTC (254 after the virtual epoch) |
| 24-31 | min_since_axl_exit | whole minutes since the last accelerometer-driven MOORED → UNDERWAY exit; 254 = 254 min or more; 255 = no exit recorded, or RTC behind the stamp. The stamp lives in `.noinit`: it survives a warm reset (WDT, soft reset), not a power cut |

- **wakeups** counts every wake-up interrupt, including those the classifier ignores (hold-off, burst window, already under way). One physical movement produces several (~6/s on the bench), so the field saturates quickly under way. It is most informative at the mooring.
- **Which fix came from an accelerometer exit:** with `m = min_since_axl_exit`, the exit happened between `rx − (m + 1) × 60 s − TX latency` and `rx − m × 60 s`. The exit kicks a GNSS session at once, and a fix is timestamped at the start of its session (minute resolution). So a fix whose timestamp falls in that window, give or take a minute, came from the exit; any other fix is on the normal grid.
- **After a warm reset that brought the RTC back behind the stored exit stamp**, the firmware re-baselines the stamp to the current time, so the hold-off cannot freeze. The frames that follow then show `min_since_axl_exit` counting from that moment, with `axl_holdoff = 1` for `MOORED_AXL_HOLDOFF_S`, although no real exit happened.
- **Wake-ups can be reported twice, or lost.** Never sum `wakeups` across frames.
  - LinkCheck image: a frame completed with verdict 1 (no answer) keeps its wake-ups, and the next frame reports them again. If a gateway heard the first frame but its answer was lost, the IHM receives the same wake-ups twice. A frame with verdict −1 (unknown) consumes them, so they are lost if nobody heard it.
  - Image without LinkCheck: every TX_DONE consumes them, heard or not.
  - A frame that never reached the air consumes nothing. A frame cancelled mid-transmit whose TX_DONE still lands can repeat some in the next frame.
- **Sizes with the block:** STATUS 6 B, GPS_SINGLE 17 B, GPS_MULTI ×3 34 B (SF9 airtime 308.2 ms instead of 287.7 ms), SENSOR heartbeat 18 B.
- **Sizing:** GPS frames are built against the DR limit minus 4 B, so the maximum number of entries is 12 instead of 13 at DR3, and stays 5 at DR0.

```js
// bytes: full uplink payload; baseLen: ceil(base_bits / 8) of the decoded frame
function decodeMotion(bytes, baseLen) {
  if (bytes.length !== baseLen + 4) return null;
  const b = bytes.slice(baseLen);
  if ((b[0] >> 4) !== 0x1) return null;
  const age = (v) => (v === 255 ? null : v); // 254 means ">= 254 min"
  return {
    moored: (b[0] & 0x08) !== 0,
    axlHoldoff: (b[0] & 0x04) !== 0,
    wakeups: b[1],
    minSinceWakeup: age(b[2]),
    minSinceAxlExit: age(b[3]),
  };
}
```

## LoRa Credential Parameters

| Key | Param | Mode | Format | Length | Description |
|-----|-------|------|--------|--------|-------------|
| LRP01 | LORA_DEVEUI | ABP+OTAA | Hex | 16 chars | Device EUI (auto-generated from nRF52840 FICR if empty) |
| LRP02 | LORA_APPEUI | **OTAA only** | Hex | 16 chars | Application EUI (from TTN/ChirpStack) |
| LRP03 | LORA_APPKEY | **OTAA only** | Hex | 32 chars | Application Key (from TTN/ChirpStack) |
| LRP04 | LORA_DEVADDR | **ABP only** | Hex | 8 chars | Device Address |
| LRP05 | LORA_APPSKEY | **ABP only** | Hex | 32 chars | Application Session Key |
| LRP06 | LORA_NWKSKEY | **ABP only** | Hex | 32 chars | Network Session Key |
| LRP07 | LORA_NJM | Both | UINT | 0-1 | 0=ABP, 1=OTAA |

### Credential Validation

**Important:** The firmware validates credential length only at module configuration time (boot), not during PARMW. Invalid credentials (wrong length or non-hex characters) will cause a configuration error at the next boot.

Use `$SATVF#000;\r` to verify that module credentials match config store values. See [SATVF](06-‐-DTE-commands#satvf----communications-credentials-verify).

### Runtime hot reload (since May 2026)

Before: any credential / band / DR change via `PARMW` required an `RSTBW` (MCU reboot) for the RAK3172 to see the new values. The firmware now propagates them automatically via `LoRaDevice::reload_config_if_changed()`, triggered by the DTE action `CONFIG_UPDATED` at the end of each `PARMW`.

Behavior:
- If the device is **idle / standby / power_off** at PARMW time → the module is powered off immediately (`power_off_immediate`), and the next `send()` goes through the full configure again with the new values (cold boot ~2.8 s) — credentials/band/DR/etc. all pushed to the module again.
- If the device is **transmit / joining / configure / power_on** (busy) → a `m_config_reload_pending` flag is raised; the change is applied on return to idle, and the packet in flight is dropped cleanly with `KineisEventDeviceError` (the service re-queues it from the depth pile).
- If **bridge mode** (`LORABR=1`) is active → the change is **deferred** until `stop_bridge()`, so as not to kill the UART in the middle of a user passthrough.
- In OTAA, the session is invalidated automatically: `m_joined=false` + `m_is_configured=false` at the end of `write_credentials_from_config()` → clean re-Join on the next cycle.

**`RSTBW` is no longer needed** to apply credentials. `RSTBW` remains useful if you want a full reset for diagnostics.

### ABP Credential Provisioning (post-hot-reload)

```bash
# 1. Set join mode to ABP
PARMW LRP07=0

# 2. Write credentials (from TTN/ChirpStack device registration)
PARMW LRP04=<8_hex_chars>     # DEVADDR
PARMW LRP05=<32_hex_chars>    # APPSKEY
PARMW LRP06=<32_hex_chars>    # NWKSKEY

# 3. (Optional) Force an immediate write to the module, to check
SATVF 1
# Forces a write_credentials_from_config on the RAK + read-back.
# Not required — the next cycle would apply it anyway.

# 4. Verification
SATVF
# Response: match=1 if DEVADDR matches the module
```

### OTAA Credential Provisioning (post-hot-reload)

```bash
# 1. Set join mode to OTAA
PARMW LRP07=1

# 2. Write credentials (from TTN/ChirpStack application)
PARMW LRP02=<16_hex_chars>    # APPEUI
PARMW LRP03=<32_hex_chars>    # APPKEY

# 3. (Optional) Force the push + an immediate re-Join
SATVF 1
# write_credentials_from_config invalidates the current OTAA session
# (m_joined=false); the module re-joins at the next TX

# 4. Verification
SATVF
# Response: match=1 if DEVEUI + APPEUI + APPKEY match
```

**NJM change (OTAA ↔ ABP) via `SATVF 1`**: `write_credentials_from_config()` reads the module's current NJM before overwriting it, and if the value changes it **waits 3 s for the RUI3 reboot + banner drain** before sending the remaining credentials. Without this wait, AT+DEVADDR/APPSKEY/etc. went nowhere while the RAK silently rebooted.

> **GUI recommendation:** Show LRP02/LRP03 fields only when LRP07=1 (OTAA). Show LRP04/LRP05/LRP06 fields only when LRP07=0 (ABP). Validate hex format and length client-side before PARMW.

---

## Template upload — chunking required (MALLOC)

### The problem

The DTE decoder (`DTEDecoder::decode` in `dte_protocol.hpp`) uses `safe_sscanf`, which calls the *full* newlib `sscanf` (not nano — C++ exceptions are required). This implementation **allocates dynamically** to parse doubles (`%lf`) and gradually fragments the FreeRTOS heap (64 KB) with every param.

Combined with:
- the ~3 `std::string::substr` per parameter in the KEY_VALUE_LIST loop,
- the `payload.substr(payload_pos, npos)` at each arg_index (a full copy of the remaining payload),
- the `arg_list` / `key_values` vectors growing by doubling,

a single PARMW holding **~220 params** (a full template) exhausts the heap → `pvPortMalloc` returns NULL → `vApplicationMallocFailedHook()` → **MALLOC soft reset**.

Observed trace:
```
[INFO ] PMU reset type: MALLOC
[INFO ] PMU PC[1] = pvPortMalloc (heap_4.c:264)
[INFO ] PMU PC[2] = sscanf
[INFO ] PMU PC[3] = DTEDecoder::decode (dte_protocol.hpp:1642)
[INFO ] PMU PC[6] = DTEHandler::handle_dte_message
```

### The fix (GUI side)

**Split the template into PARMW chunks of at most 20 params** and send them sequentially, waiting for the `$O;PARMW#000;\r` response between chunks.

Why 20:
| Chunk size | Heap margin | Upload speed |
|---|---|---|
| 10 | very wide | slow (12 round-trips for 120 params) |
| **20** ⭐ | comfortable | good (6 round-trips for 120 params) |
| 30 | tight | fast but risky |
| 50+ | dangerous | do not do this |

The firmware persists each PARMW (config_store flush at the end of each command) — no need for an `RSTBW` or `SAVEW` call after the chunks.

### GUI pseudo-algorithm

```
template_params = parse_template_file()    # list of (key, value) pairs
chunks = split_into_chunks(template_params, size=20)

for i, chunk in enumerate(chunks):
    payload = ",".join(f"{k}={v}" for k, v in chunk)
    header = f"$PARMW#{len(payload):03X};"
    response = dte_send(header + payload + "\r", timeout_s=5)

    if response.startswith("$O;PARMW"):
        progress(i+1, len(chunks))
    elif response.startswith("$N;PARMW"):
        rejected_keys.extend(parse_rejected(response))
    else:
        retry(chunk, max=3) or abort()
```

### Firmware mitigation (long-term TODO)

Possible firmware solutions, not implemented yet (so as not to break what works today):
- **Replace `safe_sscanf` with `strtoul`/`strtod`**: newlib's `strto*` does not touch the heap. ~30 lines in `dte_protocol.hpp:1188-1232`.
- **Replace `substr()` with `std::string_view`** in the KEY_VALUE_LIST loop: ~0 allocations vs ~300 per template.
- **Raise `configTOTAL_HEAP_SIZE`** from 65536 to 98304 (96 KB) — the nRF52840 has 256 KB of RAM. Low risk.
- **Reuse the `_RESERVED_*` slots** instead of appending new params at the end (which, incidentally, also shrinks the template).

Do NOT enable `--specs=nano.specs` (the code uses C++ exceptions; nano newlib is built without exception support).

### Meanwhile — field workaround

If the firmware runs on a deployed device and you cannot update the GUI right away, **split** your template **by hand**:
1. First PARMW: 20 params (e.g. the `LRP*`)
2. Second: the next 20 (e.g. the `GNP*`)
3. And so on.

At 60-80 PARMW for ~150-200 params, the upload takes ~30-60 s instead of < 5 s in one go. Acceptable for a field device, especially since it no longer crashes.

---

## DR Trade-offs for Turtle Deployments

| DR | SF / BW | Sensitivity | Max PHY payload | App payload *(−13 B MAC)* | **Marine LoS range** | ToA at max payload | Off-time 1 % DC | Best for |
|----|---------|-------------|-----------------|---------------------------|-----------------------|-----------------|------------------|----------|
| **DR0** | SF12/125 kHz | **−137 dBm** | 51 B | ~38 B | **15-30 km** *(up to 50 km)* | ~2.5 s | ~250 s | Maximum range, few TX/h |
| DR1 | SF11/125 kHz | −134.5 dBm | 51 B | ~38 B | 12-20 km | ~1.5 s | ~150 s | Extended coverage |
| DR2 | SF10/125 kHz | −132 dBm | 51 B | ~38 B | 8-15 km | ~700 ms | ~70 s | Distant gateway |
| **DR3** | SF9/125 kHz  | −129 dBm | **115 B** | ~102 B | **6-10 km** | ~640 ms (112 B) | ~64 s | **Recommended trade-off** + MEAS50 floor |
| DR4 | SF8/125 kHz  | −126 dBm | 222 B | ~209 B | 3-6 km | ~330 ms (129 B) | ~33 s | Gateway at medium range |
| **DR5** | SF7/125 kHz  | −123 dBm | 222 B | ~209 B | **2-4 km** | ~180 ms (129 B) | ~18 s | **Nearby gateway** (< 3 km), max TX/h |

> **See the full table** (with the ToA of status / GNSS Multi per count, and a practical reading per turtle profile) → [12 — LoRa § DR Trade-offs](#dr-trade-offs-for-turtle-deployments).

**Recommendation per scenario:**
- **Nearby coastal gateway** (< 3 km, lagoon/buoy) → **DR5** — 15 fixes / packet, 18 s between TX, ideal for fast bursts
- **Coastal gateway at medium range** (3-8 km) → **DR3** — 13 fixes / packet, floor for MEAS50 fastloc
- **Offshore / long-range gateway** (> 10 km) → **DR0-DR1** — 5 fixes / packet, but a ~2-4 min cooldown between TX
- **With MEAS50 (CloudLocate fastloc 50 B) enabled** → DR3 minimum enforced by the firmware (auto-bump)

---

## DCS — Duty Cycle Setting (EU868 regulation)

### Why DCS exists

ETSI EN 300 220 mandates, in the EU868 band:

| Sub-band | Frequencies | Max duty cycle |
|---|---|---|
| g1 | 868.0 – 868.6 MHz | **1 %** |
| g2 | 868.7 – 869.2 MHz | 0.1 % |
| **g3** | **869.4 – 869.65 MHz** | **10 %** *(rare alternative channel)* |
| g4 | 869.7 – 870.0 MHz | 1 % |

The default LoRaWAN channels (868.1, 868.3, 868.5 MHz, then 867.1-867.9) fall in **g1** → **1 % duty cycle mandatory**. In practice, after each TX the module must wait **99 × ToA** before it may transmit again on the same sub-band.

> ⚠️ The regulation applies to the **transmitter** (the tag), not to the network. Whether the gateways are yours, TTN's or a private operator's, ETSI applies just the same. Owning the gateway does not exempt you from the 1 %.

### How the firmware applies DCS

The compile-time flag `LORA_DCS_ENABLE` (default **ON**) sends `AT+DCS=1` to the RAK3172 during the `state_configure` phase ([lora_rak3172.cpp:639](../../ports/nrf52840/core/hardware/lora_rak3172/lora_rak3172.cpp#L639)). The module then **enforces** the ETSI limit **itself**:

- Before each `AT+SEND`, the RAK3172 checks the airtime budget left on the sub-band
- If the budget is insufficient, it returns `AT_DUTYCYCLE_RESTRICTED` (or defers, depending on the RUI3 version)
- The LoRa service receives `KineisEventDeviceError` → exponential backoff ([lora_tx_service.cpp:770](../../core/services/lora_tx_service.cpp#L770))

**Practical impact on the firmware side**:
- The `m_status_burst_count` counter is incremented **before** TX → a packet dropped by DCS still counts towards `SURFACING_BURST_MAX_MSG`
- The fix's `burst_counter` is decremented in `retrieve()` **before** TX → a retry is consumed even if DCS blocks it

⇒ Consequence: at DR < 5 with a fast surfacing burst (INIT=5/STEP=1), some of the packets are silently lost. See the table below to adjust.

### Surfacing burst compliance per DR

With the default config (`INIT=5 s`, `STEP=1 s`, `MAX=30 s`) and a 2 B status packet (~15 B PHY):

| DR | Off-time 1 % | Min burst gap (5 s) | Phase 1 compliance | Recommendation |
|----|--------------|---------------------|--------------------|----------------|
| DR0 | ~98 s | 5 s | ❌ every gap too short | Lengthen: `INIT=120, STEP=10, MAX=300` |
| DR1 | ~65 s | 5 s | ❌ | `INIT=90, STEP=10, MAX=180` |
| DR2 | ~37 s | 5 s | ❌ | `INIT=60, STEP=5, MAX=120` |
| DR3 | ~16 s | 5 s | ⚠️ #1→#3 dropped | `INIT=20, STEP=2, MAX=60` |
| DR4 | ~10 s | 5 s | ⚠️ #1→#5 dropped | `INIT=10, STEP=2, MAX=30` |
| **DR5** | **~5 s** | **5 s** | **✅ just OK** | defaults are fine |

### Disabling DCS — testing only

```bash
# Build without DCS — ILLEGAL in an EU deployment
cmake -DLORA_RAK3172=ON -DLORA_DCS_ENABLE=OFF ...
```

Legitimate uses: RF tests in a Faraday cage, internal certification, range measurements in a controlled field. **Never in a field deployment in EU868**.

> Full compile-flag details → see the [`LORA_DCS_ENABLE`](#lora_dcs_enable-default-on) section below.

---

## Choosing a LoRaWAN network — TTN vs private

| Aspect | **Public TTN** | **Private network (ChirpStack via WisDM)** |
|---|---|---|
| Multi-gateway coverage | ✅ Community + roaming | ❌ Your gateways only |
| Cost | Free (Community) or TTS Enterprise (paid) | Free when self-hosted |
| Fair Use Policy | **30 s airtime / device / day** + 10 downlinks | **None** — you decide |
| NS hosting | TTI cloud | On the gateway (WisGate Edge) or your own server |
| Internet required | ✅ permanently, at the gateway | ❌ optional (local NS on the gateway) |
| ETSI EN 300 220 (DCS 1 %) | ✅ applies | ✅ applies (nothing changes) |
| Remote management | ✅ via TTI Console | ✅ via WisDM + ChirpStack UI |
| Ideal for | Coastal turtle in an area covered by TTN | Research vessel, isolated deployment, long project |

**Golden rule**: ETSI applies in both cases. The difference lies only in the application layer (who runs the AS/NS, and its own limits).

---

## Recommended configuration — TTN (public network)

### Firmware side (DTE commands)

Profile **"coastal MEAS50 + GNSS Multi"**, compliant with ETSI and the TTN Fair Use Policy:

```bash
# === Identity ===
PARMW LRP07 1                  # LORA_NJM = OTAA (recommended on TTN)
PARMW LRP08 4                  # LORA_BAND = EU868
PARMW LRP09 0                  # LORA_CLASS = A

# === Radio (fixed, to respect the Fair Use 30 s/day) ===
PARMW LRP10 3                  # LORA_DR = 3 (SF9, 6-10 km LoS, MEAS50 floor)
PARMW LRP11 0                  # LORA_ADR = 0 (FIXED — keeps TTN ADR from pushing towards DR0)
PARMW LRP12 0                  # LORA_TXP = 0 (max 14 dBm)
PARMW LRP13 0                  # LORA_CFM = 0 (unconfirmed — avoids the TTN downlink quota)

# === Surfacing burst compliant at DR3 (64 s off-time for MAX payload) ===
PARMW SBP01 20                 # SURFACING_BURST_INIT_S
PARMW SBP02 5                  # SURFACING_BURST_STEP_S
PARMW SBP03 90                 # SURFACING_BURST_MAX_S
PARMW SBP04 4                  # SURFACING_BURST_MAX_MSG (Fair Use quota limit)

# === Phase 2 GNSS ===
PARMW ARP05 90                 # TR_NOM = 90 s (> 64 s DR3 off-time)
PARMW ARP16 4                  # ARGOS_DEPTH_PILE = 4 fixes / packet
PARMW ARP19 3                  # NTRY_PER_MESSAGE = 3

# === Fastloc CloudLocate MEAS50 ===
PARMW GNP45 1                  # GNSS_FASTLOC_MODE = CLOUDLOCATE
PARMW GNP46 2                  # GNSS_CLOUDLOCATE_FORMAT = MEAS50
```

### TTN Fair Use budget at DR3 with this profile

- Status packet (~2 B): ToA ~165 ms
- GNSS Multi, 4 fixes (~38 B): ToA ~330 ms
- MEAS50 (52 B): ToA ~430 ms

A typical turtle, 4 surfacings / day with 1 status + 1 GNSS Multi per surfacing:
- 4 × (165 + 330) ms ≈ **2 s/day** → **well under the TTN quota of 30 s/day** ✅

### TTN Console side

In the device → **General settings**:
- **LoRaWAN version**: `1.0.3`
- **Regional Parameters**: `RP001 1.0.3 revision A`
- **Frequency plan**: `Europe 863-870 MHz (SF9 for RX2 - recommended)`
- **Resets frame counters**: ⚠️ `OFF` (not needed in OTAA) — `ON` only for ABP with frequent resets
- **RX2 data rate**: `3` (SF9, matches the RAK3172 config)
- **RX2 frequency**: `869.525 MHz`

**OTAA** activation is recommended on TTN (simpler key management). See the details in the [TTN Device Configuration](#ttn-the-things-network-device-configuration) section.

---

## Recommended configuration — private network (ChirpStack via WisDM)

### Architecture

```
[Tracker] ──── LoRa EU868 ────► [Your RAK gateway]
                                       │
                                       │ packet forwarder (UDP/MQTT/BasicStation)
                                       │
                                       ▼
                          [ChirpStack v4]
                          (WisGate Edge built-in OR own server)
                                       │
                                       │ HTTP / MQTT / gRPC integration
                                       ▼
                            [Your backend / GUI]
```

**WisDM** = the RAK console for pushing configuration to gateways remotely (packet forwarder selection, NS destination, OTA firmware updates, health monitoring). It **is not the NS** — it only configures where the gateway sends its uplinks.

### Setup steps

1. **Gateway**: RAK7268V2 / RAK7289 / WisGate Edge series
2. **WisDM**:
   - Register the gateway in WisDM (`https://wisdm.rakwireless.com`)
   - Push the "ChirpStack local" config if the gateway supports it (WisGateOS ships with ChirpStack)
   - **OR** push the "Custom UDP packet forwarder" config, pointing to your ChirpStack server
3. **ChirpStack**:
   - Create a tenant, an application and a device profile (see below)
   - Register your tracker (DevEUI, AppEUI, AppKey in OTAA — or DevAddr/keys in ABP)
4. **Tracker**: set the credentials that match ChirpStack (`PARMW LRP01-LRP06`)

### Recommended ChirpStack device profile

```yaml
# Device profile: "TurtleTracker_LoRaWAN_1.0.3"
mac_version: "1.0.3"
reg_params_revision: "A"
region: "EU868"
factory_preset_freqs: []          # standard EU868 channels
supports_class_b: false
supports_class_c: false
supports_join: true               # OTAA
mac_settings:
  rx1_delay: 1
  rx1_dr_offset: 0
  rx2_dr: 3                       # SF9
  rx2_freq: 869525000
adr:
  enabled: true
  algorithm: "default"
  min_dr: 3                       # FLOOR — protects your burst timing
  max_dr: 5                       # CAP — speeds up when close to a gateway
adr_ack_limit: 64
adr_ack_delay: 32
class_b: { enabled: false }
class_c: { enabled: false }
```

### Firmware side (DTE commands)

Profile **"coastal MEAS50 + adaptive ADR"** — you can afford ADR because your private NS has no Fair Use limit, and the device profile's `min_dr=3` guarantees that the burst timing stays valid even in the worst case:

```bash
# === Identity ===
PARMW LRP07 1                  # LORA_NJM = OTAA
PARMW LRP08 4                  # LORA_BAND = EU868
PARMW LRP09 0                  # LORA_CLASS = A

# === Radio with ADR (the NS optimizes SF/TXP over time) ===
PARMW LRP10 3                  # LORA_DR = 3 (start value; the NS may push it up to 5)
PARMW LRP11 1                  # LORA_ADR = 1 (ON — converges on the turtle's area)
PARMW LRP12 0                  # LORA_TXP = 0 (max 14 dBm; ADR may lower it)
PARMW LRP13 0                  # LORA_CFM = 0

# === Surfacing burst compliant at DR3, worst case (= ADR floor) ===
PARMW SBP01 20                 # SURFACING_BURST_INIT_S
PARMW SBP02 5                  # SURFACING_BURST_STEP_S
PARMW SBP03 90                 # SURFACING_BURST_MAX_S
PARMW SBP04 8                  # SURFACING_BURST_MAX_MSG = 8 (no Fair Use)

# === Phase 2 GNSS — more frequent TX allowed without Fair Use ===
PARMW ARP05 90                 # TR_NOM = 90 s
PARMW ARP16 8                  # ARGOS_DEPTH_PILE = 8 (max ~88 B, fits DR3)
PARMW ARP19 3

# === Fastloc CloudLocate ===
PARMW GNP45 1                  # GNSS_FASTLOC_MODE = CLOUDLOCATE
PARMW GNP46 2                  # GNSS_CLOUDLOCATE_FORMAT = MEAS50
```

### Advantages of a private network for a turtle project

- No Fair Use quota → longer bursts (`MAX_MSG=8` instead of 4)
- A deeper depth pile is possible (8 instead of 4) → better history per packet
- ADR usable without the risk of arbitrary drops by TTN
- A custom ADR algorithm is possible (Lua/JS in ChirpStack v4) — see the custom ADR section below
- The data stays with you (simpler GDPR compliance for scientific publication)

### WisDM notes

- WisDM changes nothing about ETSI compliance: your tracker remains subject to the 1 % DCS
- WisDM can push **OTA configs** to a fleet of gateways — useful if you deploy several sites
- WisDM handles OTA firmware updates of RAK gateways (a huge maintenance saving)
- Compatible with BasicStation (recommended) or the Semtech UDP packet forwarder (legacy)

### Custom ADR algorithm (ChirpStack v4)

For a slow-moving turtle, a more aggressive ADR towards DR5 when SNR > 15 dB can pay off:

```lua
-- ChirpStack ADR custom plugin (Lua)
function handle(req)
  local margin = req.snr_margin
  local current_dr = req.dr

  -- Excellent SNR → push to DR5 quickly
  if margin > 15 and current_dr < 5 then
    return { dr = math.min(current_dr + 2, 5), tx_power = 0, nb_trans = 1 }
  end
  -- Average SNR → DR4
  if margin > 5 then
    return { dr = math.max(3, math.min(current_dr, 4)), tx_power = 0, nb_trans = 1 }
  end
  -- Weak SNR → stay at the DR3 floor
  return { dr = 3, tx_power = 0, nb_trans = 1 }
end
```

---

## TTN (The Things Network) Device Configuration

### 1. Create Application

1. Go to [TTN Console](https://eu1.cloud.thethings.network/console/)
2. **Applications** → **+ Create application**
3. Application ID: `turtle-tracker-lora` (or similar)

### 2. Register Device (ABP)

1. In the application → **End devices** → **+ Register end device**
2. **Manually** → fill in:
   - **Frequency plan**: `Europe 863-870 MHz (SF9 for RX2 - recommended)`
   - **LoRaWAN version**: `LoRaWAN Specification 1.0.3`
   - **Regional Parameters version**: `RP001 Regional Parameters 1.0.3 revision A`
3. **Provisioning**:
   - **Activation mode**: `Activation by personalization (ABP)`
   - **DevEUI**: read it from the device (`PARMR LRP01`) or let it be auto-generated
   - **Device address**: Generate → copy for `PARMW LRP04`
   - **AppSKey**: Generate → copy for `PARMW LRP05`
   - **NwkSKey**: Generate → copy for `PARMW LRP06`

### 3. Device Settings (important for ABP)

In **General settings** → **Network layer**:

- **Frame counter width**: `32 bit` (default)
- **Resets frame counters**: `ON` — **CRITICAL for devices that power-cycle**
  - Without it, TTN rejects messages after a reboot (counter reset to 0)
- **RX1 delay**: `1 second` (default)
- **RX1 data rate offset**: `0`
- **RX2 data rate index**: `3` (SF9 — matches the RAK3172 default config)
- **RX2 frequency**: `869.525 MHz` (EU868 default)

In **General settings** → **Application layer**:

- **Skip payload crypto**: leave `OFF` (payload encrypted normally)

### 4. Payload Decoder (uplink formatter)

In **Payload formatters** → **Uplink** → **Custom Javascript formatter**:

```javascript
function decodeUplink(input) {
  var data = {};
  var bytes = input.bytes;

  // Packet type is in the FIRST 3 BITS (bit 7-5 of byte 0, MSB first)
  var pkt_type = (bytes[0] >> 5) & 0x07;

  var TYPES = {
    0: 'gps_single',    // 0b000
    1: 'gps_multi',     // 0b001
    2: 'sensor',        // 0b010
    3: 'status',        // 0b011
    4: 'cloudlocate'    // 0b100
  };
  data.packet_type = TYPES[pkt_type] || 'unknown';
  data.raw_hex = bytes.map(function(b){return b.toString(16).padStart(2,'0');}).join('');

  // TODO: Implement full bit-level decoder — see wiki "Satellite Message Format" § 2
  // Header layout: type(3) + flags(4) + voltage(7) = 14 bits (2 bytes, padded)
  // For CloudLocate: type(3) + format(2) + flags(4) + voltage(7) = 16 bits

  return { data: data };
}
```

> **Note:** A full decoder has to be implemented following the format defined in `LoRaPacketBuilder` (see [12 — LoRa § Packet formats](#lora-packet-encoding-format)).

### 5. Gateway Deployment

For a coastal turtle deployment:

- **Recommended gateway**: RAK7268V2 (Wisgate Edge Lite 2) or Kerlink iStation
- **Placement**: high up (>5m), with a clear view of the sea
- **Antenna**: omnidirectional 868 MHz, 5-8 dBi gain
- **Power**: PoE or solar + battery
- **Expected range**: 5-15 km over water (favorable propagation)

---

## Multi-GPS Entries per Packet

The firmware can send **several GPS positions** in a single LoRa packet, via the depth pile:

| DR | Max Payload | GPS entries per packet |
|----|-------------|----------------------|
| DR0-DR2 | 51 bytes | **5 entries** |
| DR3 | 115 bytes | **13 entries** (12 on the Cyprus image, MOTION block) |
| DR4-DR5 | 222 bytes | **15 entries** (capped by the 4-bit count field) |

**Multi-GPS format (v2):**
- 14-bit header + 4-bit count.
- entry[0] = newest: GPS_FULL, 86 bits (day, hour, min, lat, lon, speed, heading, altitude, numSV).
- Each older entry: 66 bits (lat 21, lon 22, speed 7, delta_t_min 16 = minutes before the previous entry). No global delta_time field.
- Size = `ceil((104 + 66 × (N − 1)) / 8)` bytes, +4 on the Cyprus image.

Set `DEPTH_PILE >= 4` to accumulate positions between surfacings.

---

## GPS position history (depth pile across surfacings)

The depth pile **persists across dives** (it is not emptied on a dive). Fixes
obtained at earlier surfacings stay in RAM and are sent at later surfacings,
until the pile empties or older entries are evicted.

### When is the history transmitted?

Historical positions are sent **only in Phase 2** of SURFACING_BURST, that is
**after the first real GPS fix of the current surfacing**. Before that fix
(Phase 1 = status burst + live CloudLocate), no historical position goes out —
only status packets or "live" CloudLocate packets (the current raw
measurement) are transmitted.

### Full flow

```
Surface 1 → fix A → stored [A]            → phase 2 → TX A
Dive (depth pile kept)
Surface 2 → fix B → stored [A, B]         → phase 2 → TX includes [A, B]
Dive
Surface 3 → no fix                        → phase 1 only
                                            → "live" CloudLocate sent
                                            → A and B stay in RAM, never sent
Dive
Surface 4 → fix C → stored [A, B, C]      → phase 2 → TX includes [A, B, C]
```

### FIFO eviction on a full pile

When `ARGOS_DEPTH_PILE` is reached (e.g. cap=4) and a new fix arrives:
- The **oldest** entry is evicted via `pop_front()` ([depth_pile.hpp:55](https://github.com/arribada/linkit-v4-core/blob/main/core/services/depth_pile.hpp#L55))
- This eviction is **unconditional** — even if the evicted entry has not
  finished its retries (`burst_counter > 0`)
- This is deliberate: on a turtle with short surfacings, keeping fresh data
  is worth more than finishing the retries of old positions.

```
[A, B, C, D] (full pile, cap=4)
   ↓ fix E arrives
[B, C, D, E]  (A evicted, any retries it had left are lost)
```

### Edge case — no fix for N surfacings

If the turtle gets no real fix for several surfacings in a row:
- Phase 1 sends status / live CloudLocate → OK, data collected
- Phase 2 never triggers → **the historical fixes stay frozen in RAM**
- At the next real fix (surfacing N), Phase 2 kicks in and sends the kept
  history (up to the `ARGOS_DEPTH_PILE` most recent entries)
- Fixes older than that cap are lost for good (FIFO)

**Intentional behavior**: reliably favor recent positions rather than risk
filling the pile with old data. If you need more history depth, raise
`ARGOS_DEPTH_PILE` (up to 24) — at the cost of more RAM.

---

## Handling failed GPS fixes (NO_FIX) in the pile

When the GPS fails to get a fix, the firmware generates a `NO_FIX` entry
(event_type=NO_FIX, valid=false). These entries would normally be sent in a
GPS Multi packet with `0xFF` markers in place of the position fields — but
that is **useless** in most cases and costs airtime.

### Rules applied

#### 1. NO_FIX skipped entirely (not cached) — `depth_pile.cpp:27-47`

If both conditions hold, the NO_FIX entry is **dropped straight away**:

- `GNSS_FASTLOC_MODE` (GNP45) ≠ OFF (= 1 DEGRADED_PVT or 2 CLOUDLOCATE)
- the **effective** Argos mode (`ARGOS_MODE`, ARP01, after the LB / out-of-zone / HAULED cascade) == `SURFACING_BURST`

In that case, `process_status_burst()` has a dedicated fastloc/CloudLocate
path that produces a far more useful packet (hAcc/numSV quality metadata or a
raw u-blox blob). Leaving the NO_FIX in the pile would only duplicate the TX
and waste airtime.

**Expected log**:
```
[INFO] DepthPileManager::notify_peer_event: skip NO_FIX (fastloc GNP45=1 + SURFACING_BURST)
```

#### 2. Deduplication of consecutive NO_FIX entries — `depth_pile.cpp:226-259`

Outside case 1, the NO_FIX still serves as a **heartbeat** ("device alive, no
sats"). A NO_FIX that lands on a NO_FIX at the tail of the pile **replaces** it
instead of being appended; the replaced marker takes the new date and fresh
credits. Where this applies depends on the build:

- **Standard LoRa build**: only outside the planned modes. In LEGACY, DUTY_CYCLE
  and PASS_PREDICTION every NO_FIX takes its own slot (v3 grid).
- **Cyprus image** (`LORA_LINKCHECK=1`, since `e79ebb30`): in every mode.

In every LoRa build, a valid non-FASTLOC fix purges every NO_FIX (and
CloudLocate / FASTLOC) entry from the pile, delivered or not, before its frame
is sent.

| GPS event sequence | Pile before | Pile after | Note |
|---|---|---|---|
| NO_FIX T1 | `[]` | `[NO_FIX(T1)]` | append |
| NO_FIX T2 | `[NO_FIX(T1)]` | `[NO_FIX(T2)]` | **replace** where dedup applies; otherwise append: `[NO_FIX(T1), NO_FIX(T2)]` |
| FIX T3 | `[..., NO_FIX(T2)]` | `[..., FIX(T3)]` | every marker purged, then the fix is sent |
| NO_FIX T4 | `[..., FIX(T3)]` | `[..., FIX(T3), NO_FIX(T4)]` | append (last = FIX) |

**Expected log** (replace):
```
[INFO] DepthPileManager: NO_FIX dedup — replaced previous NO_FIX (heartbeat refreshed)
```

### Summary table — NO_FIX behavior

| ARGOS_MODE | GNP45 | Incoming NO_FIX | Pile after |
|---|---|---|---|
| SURFACING_BURST | DEGRADED_PVT or CLOUDLOCATE | **Dropped** (fastloc does the job) | unchanged |
| SURFACING_BURST | OFF | Dedup if last = NO_FIX | at most 1 NO_FIX in a row |
| LEGACY / DUTY_CYCLE / PASS_PREDICTION | OFF or ON | Standard build: appended. Cyprus image: dedup if last = NO_FIX | Standard: one slot per NO_FIX until the next fix purges them. Cyprus: at most 1 NO_FIX in a row |

### What this avoids

Before these rules, a device without a fix for 4 consecutive surfacings:
- piled up **4 NO_FIX** entries
- sent a **33 B GPS Multi** packet with 4 × 50 bits of `0xFF` padding
- spent ≈ 300 ms of SF9 airtime for **zero** position information

After:
- **fastloc + SURFACING_BURST case**: no useless GPS Multi TX; a ~21 B fastloc packet is sent instead
- **Dedup case**: **1 NO_FIX** in the pile → GPS_SINGLE frame of 13 B (17 B with the MOTION block); the backend keeps its heartbeat

### FASTLOC ≠ NO_FIX

Note that `FASTLOC` entries (event_type=FASTLOC, **valid=true**) hold a **real
degraded position** (usable lat/lon with a high hAcc) — neither the skip nor
the dedup applies to them. They go through the depth pile normally.

---

## Auto DR Bump at Boot

Some LoRa messages do not fit at every DR. At each boot, the driver computes the largest packet the active config can generate and **forces `LORA_DR` to the lowest DR that carries it**.

**Triggers:**

| Config | Max size | Forced minimum DR |
|---|---|---|
| `GNP45=2` (CloudLocate) + `GNP46=2` (MEAS50) | 52 B | **DR ≥ 3** |
| Sensor packet > 51 B (theoretical; all sensors + fastloc = 39 B today) | variable | DR ≥ 3 or 4 |
| MEAS20, MEASC12, sensor ≤ 39 B | ≤ 22 B | no bump |

**Boot log when a bump happens:**
```
[WARN] LoRaDevice: max packet 52 B requires DR≥3 — bumping LORA_DR 0 → 3
```

The LORA_DR in flash keeps the user's value — the bump only acts on the runtime config sent to the RAK3172. To avoid the bump, reduce the packet size (e.g. switch from MEAS50 to MEAS20).

**Guarantee:** no packet is ever silently rejected because of its size. If MEAS50 is enabled and you set LORA_DR=0, the driver says in the log that it switches to DR3.

---

## Compile-Time Flags (LoRa-specific)

These two flags are CMake options, passed with `cmake -D...` or through the `build_linkitv4_lora.sh` script. They only take effect when `LORA_RAK3172=ON`.

### `LORA_DCS_ENABLE` (default: **ON**)

Controls sending `AT+DCS=<n>` to the RAK3172 during `state_configure`.

| Value | Effect | Use |
|---|---|---|
| `ON` (1) | The module applies the ETSI EN 300 220 limits: **1 % airtime** on g1/g4, **0.1 %** on g2, **10 %** on g3 | **Mandatory for production in the EU** — legally compliant |
| `OFF` (0) | Duty cycle disabled in the module — allows continuous TX | **RF tests in a Faraday cage only** — illegal in an EU deployment |

**How the module applies DCS**: when ON, if you attempt a TX whose airtime exceeds the hourly budget left on the current sub-band, the RAK3172 returns `AT_DUTYCYCLE_RESTRICTED` (or postpones the TX). Our driver logs `[ERROR] AT+SEND command failed` and retries through the service's 60 s backoff.

**At DR3 (SF9) with a 2 B status**: airtime ~120 ms → a 1 % DC allows ~300 TX/h/sub-band. Plenty. Never a hindrance in normal tracker use.

**Boot log** (DCS ON):
```
[TRACE] LoRaComm::send> AT+DCS=1
[TRACE] LoRaComm::rx< OK
```

### `LORA_POWER_OFF_UNDERWATER` (default: **OFF**)

Action taken by `LoRaTxService` on each *dive* event (a dive detected by the SWS).

| Value | Dive behavior | Next wake |
|---|---|---|
| `OFF` (default) | The module stays in its LP mode (`LORA_LP_MODE=1` → Stop2 ~1.7 µA) | **~10 ms** — a UART byte wakes the module from Stop2 |
| `ON` | `m_device.power_off_immediate()`: `SAT_PWR_EN=0` → **0 µA** | **~2 s** — full RAK3172 boot + `state_configure` run again (+ join in OTAA) |

**Consumption saved (ON vs OFF)** on a turtle that is underwater 95 % of the time:

| | Standby (OFF) | Shutdown (ON) | Saving |
|---|---|---|---|
| 1.7 µA × 8322 h/year | 14.15 mAh/year | 0 mAh/year | **~14 mAh/year** |

On a 700 mAh battery: 14 mAh = **2 % of the yearly budget**. A marginal gain.

**Cost (ON)**: if the turtle surfaces for 20 s and boot + join takes 10-15 s, you lose half of the TX window. In ABP, boot + configure = ~3 s, which is workable. In OTAA, it is prohibitive.

**Recommendations**:
- **Turtle tracker, short surfacings (ABP)** → `OFF` (default). A 10 ms standby wake + 1.7 µA is negligible.
- **Static tracker, long dives** (>1 h, rare surfacings) → `ON` pays off in ABP.
- **OTAA** → always `OFF`. A rejoin costs >10 s, which is not acceptable on a short surfacing.

**Boot log when enabled**:
```
[INFO] LoRaTxService: dive detected — powering off LoRa module (LORA_POWER_OFF_UNDERWATER=1)
[INFO] LoRaDevice::state_power_off_enter
```

### Build examples

```bash
# Default — EU production, standby kept (recommended for turtles)
./scripts/build_linkitv4_lora.sh

# Long-dive tracker, tight battery — cut power underwater
cmake -DLORA_POWER_OFF_UNDERWATER=ON ...

# Lab RF test — disable DCS (do NOT flash for EU operations)
cmake -DLORA_DCS_ENABLE=OFF ...
```

---

## Power Budget Estimate (ABP + DR5 + Standby)

| Phase | Duration | Current | Energy |
|-------|----------|---------|--------|
| Sleep (underwater) | ~95% of the time | ~3µA (nRF52840 + SWS) | minimal |
| RAK3172 standby | between TX | 1.7µA | minimal |
| Wake from standby | 10ms | ~10mA | 0.03 µAh |
| TX at SF7/+16dBm | ~100ms | ~120mA | 3.3 µAh |
| GPS acquisition | 5-30s | ~25mA | 35-210 µAh |
| **Total per cycle** | | | **~40-215 µAh** |

> **Unit correction (2026-08).** This column previously read **mAh** throughout.
> The arithmetic settles it: 120 mA × 0.1 s = 12 mA·s = **3.3 µAh**, not 3.3 mAh
> — the whole column was off by a factor of 1000. The *ratios* were right (a GPS
> acquisition still costs 10-60× a TX, which is the premise of
> [moored mode](#moored-mode--adaptive-cadence-for-boat-trackers-2026-08)), but
> anyone sizing a battery from the absolute figures would have concluded a
> 700 mAh cell could not survive a single day. Figures remain estimates from
> datasheet currents — measure on the bench before committing to a deployment.

With a 700mAh battery and 4 surfacings/day: **~180 days** of estimated autonomy (excluding leakage current and temperature). Note that this figure does **not** follow from the per-cycle column above (4 × 215 µAh ≈ 0.86 mAh/day would give years): the deployment life is dominated by the ~3 µA sleep floor, not by the acquisition/TX cycles.

---

## LoRa packet encoding format

The firmware sends **5 packet types** on the configured FPort (default `LRP14=2`). The type is identified by the **first 3 bits** of the payload. Bit packing is **MSB-first big-endian** (see [bitpack.hpp](../core/util/bitpack.hpp)).

### Overview

| Type ID | Name | Use case | Typical size |
|---|---|---|---|
| `0b000` | GPS_SINGLE | One entry: a valid position, or a NO_FIX marker (`valid`=0, sentinels). Can be an old position retrieved from the pile | 104 bits = 13 B (+4 B MOTION on Cyprus) |
| `0b001` | GPS_MULTI | 2 to 15 pile entries, newest first | `ceil((104 + (N−1)×66) / 8)` B (+4 B) |
| `0b010` | SENSOR | GPS + sensors (pH, pressure, AXL, etc.), fastloc PVT, or a cached position from the status burst (SURFACING_BURST phase 1, MOORED heartbeat with MRP08) | variable (+4 B) |
| `0b011` | STATUS | Battery only: a scheduled TX with no eligible pile entry and no position to send (LEGACY / DUTY_CYCLE heartbeat, SURFACING_BURST phase 1 without a cached position) | 14 bits = 2 B (+4 B) |
| `0b100` | CLOUDLOCATE | Raw GNSS measurements for cloud-side solving | 16 + blob×8 bits [+18-bit capture time], never a MOTION block |

### Standard header (14 bits — shared by GPS/SENSOR/STATUS)

```
┌──────────┬───────────┬───────────────┐
│ type     │ flags     │ battery       │
│ 3 bits   │ 4 bits    │ 7 bits        │
└──────────┴───────────┴───────────────┘
```

**Flags** (4 bits, MSB-first):
- bit 3: `is_out_of_zone` (1 = device outside the defined GPS zone)
- bit 2: `is_low_battery` — low battery, never critical:
  - Frames built from the pile (GPS, SENSOR): the low-battery regime, i.e. `LB_EN` on and the level under `LB_THRESHOLD`.
  - Frames built by the status burst (STATUS, CloudLocate, fastloc or cached-position SENSOR): `battery_monitor->is_battery_low()`, level under `LB_THRESHOLD` whatever `LB_EN`.
  - A confirmed critical level powers the tag down without transmitting, so no frame reports it.
- bit 1: `valid` — 1 = the newest entry (index 0, or the GPS block of a SENSOR) is a valid fix; 0 = sentinels in its lat/lon/etc. fields. Always 0 for STATUS and CloudLocate. Says nothing about the older entries of a GPS_MULTI, which carry their own sentinels.
- bit 0: `is_fastloc` (1 = the SENSOR packet holds a fastloc PVT, not a real fix)

**Battery** (7 bits):
- `voltage_mV = 2700 + encoded × 20`
- Range: 2700-5240 mV in 20 mV steps
- ⚠️ Dead zone < 2700 mV: everything encodes to 0. The decoder must display "≤ 2.7 V" when `encoded==0 && is_low_battery==1`
- `encoded == 127` → display "≥ 5.24 V"

### CloudLocate header (16 bits — NON-STANDARD)

```
┌──────────┬──────────┬───────────┬───────────────┐
│ type     │ format   │ flags     │ battery       │
│ 3 bits   │ 2 bits   │ 4 bits    │ 7 bits        │
└──────────┴──────────┴───────────┴───────────────┘
```

CloudLocate inserts a **2-bit format** field between type and flags:
- `0b00` = MEASC12 (12 B blob)
- `0b01` = MEAS20 (20 B blob)
- `0b10` = MEAS50 (50 B blob, LoRa-only)

The decoder must branch on `type==0b100` to read these 2 bits before the flags.

After the blob comes an optional field `flag(1)=1 | seconds_of_day(17)` (`capture_rtc % 86400`, UTC), present only when the capture time is known. A decoder reads it when at least 18 bits remain after the blob. Sizes without / with the time: MEASC12 14 / 17 B, MEAS20 22 / 25 B, MEAS50 52 / 55 B. A CloudLocate frame never carries the MOTION block.

### GPS_FULL block (86 bits — used in SENSOR with GPS, and as entry[0] of GPS_SINGLE/MULTI)

```
┌──────┬───────┬──────┬──────────┬───────────┬───────┬─────────┬──────────┬───────┐
│ day  │ hour  │ min  │ latitude │ longitude │ speed │ heading │ altitude │ numSV │
│ 5b   │ 5b    │ 6b   │ 21b      │ 22b       │ 7b    │ 8b      │ 8b       │ 4b    │
└──────┴───────┴──────┴──────────┴───────────┴───────┴─────────┴──────────┴───────┘
```

**Conversions** (decoding formulas):

| Field | Bits | Decoding | Invalid sentinel |
|---|---|---|---|
| latitude | 21 (bit 20=sign) | `(encoded & 0xFFFFF) / 10000.0 × (sign ? -1 : 1)` | `0x1FFFFF` |
| longitude | 22 (bit 21=sign) | `(encoded & 0x1FFFFF) / 10000.0 × (sign ? -1 : 1)` | `0x3FFFFF` |
| speed | 7 | `km/h = encoded × 2` (firmware: `min(127, trunc(gSpeed_mm_s × 3600 / 2 000 000))`, 2 km/h steps, truncated) ⚠️ **encoded == 127 = 254 km/h or more, or an invalid-entry sentinel: decide with the `valid` flag (index 0) or the lat/lon sentinels** | `0x7F` (collides with max) |
| heading | 8 | `degrees = encoded × 1.42` (max valid 254, sentinel 255) | `0xFF` |
| altitude | 8 | `meters = encoded × 40` (max valid 254 = 10160 m, sentinel 255) | `0xFF` |
| numSV | 4 | direct (0-15) | `0` when the fix is invalid |
| day | 5 | day of month 1-31 (UTC timestamp) | n/a (always present) |
| hour | 5 | hour 0-23 | n/a |
| min | 6 | minute 0-59 | n/a |

**Note**: the timestamp carries neither year nor month → long-term ambiguity. The decoder must rebuild the year/month using the server-side reception date as reference.

### GPS_MULTI delta entries (66 bits each)

For `N > 1` entries in GPS_MULTI:
- `entry[0]` = newest, GPS_FULL format with an absolute timestamp
- `entry[1..N-1]` = older entries, delta-encoded:

```
┌──────────┬───────────┬───────┬───────────────┐
│ latitude │ longitude │ speed │ delta_t_min   │
│ 21b      │ 22b       │ 7b    │ 16b           │
└──────────┴───────────┴───────┴───────────────┘
```

`delta_t_min[i]` = number of minutes between `entry[i-1]` and `entry[i]` (entry[i] is `delta_t_min[i]` minutes OLDER than entry[i-1]).

**Decoder reconstruction**:
```
t[0] = newest_absolute_timestamp  (from the GPS_FULL)
for i = 1..N-1:
    t[i] = t[i-1] - delta_t_min[i] × 60s
```

`delta_t_min == 0xFFFF` (sentinel) = ≥ 65535 min = ~45 days (very old entry).

### SENSOR packet — bitmask + sensor blocks

After the header, a **6-bit mask** says which blocks are present:

```
┌──────┬──────┬──────┬──────┬──────┬──────┐
│ gps  │ als  │ ph   │ pres │ tmp  │ axl  │
│ bit5 │ bit4 │ bit3 │ bit2 │ bit1 │ bit0 │
└──────┴──────┴──────┴──────┴──────┴──────┘
```

The blocks follow in the order `gps → fastloc_quality? → als → ph → pressure → sea_temp → axl`, **each present only if its bit in the mask is 1**.

| Block | Bits | Encoding |
|---|---|---|
| GPS_FULL | 86 | see the table above |
| FASTLOC_QUALITY | 60 | present if `is_fastloc==1` in the flags. fixType(2) + hAcc_m(16) + vAcc_m(16) + pDOP×10(8) + hDOP×10(8) + onTime_s(10) |
| ALS | 17 | raw uint17 light level from the LTR-303 (lux conversion table in the datasheet) |
| PH | 14 | `encoded = pH × 1000` → decoder `pH = encoded / 1000` (e.g. pH 7.200 = 7200) |
| PRESSURE | 15 + 14 | pressure(15) + press_temp(14), see the detailed formulas below |
| SEA_TEMP | 14 | `encoded = (°C + 126) × 100` → decoder `°C = encoded/100 − 126` (EZO-RTD, 0.01 °C steps, **ceiling +37.83 °C**). The builder divides the × 1000 cache by 10 — see the detailed formula |
| THERMISTOR | 14 | `encoded = (°C + 40) × 100` → decoder `°C = encoded/100 − 40` (RSPB only, steps 0.01°C, **same mask slot as sea_temp**) |
| AXL | 67 | axl_temp(14) + x_axis(15) + y_axis(15) + z_axis(15) + activity(8) — detailed formulas below |

### Exact formulas (firmware → wire → decoder)

⚠️ The `double → uint` conversion happens in [depth_pile.cpp:58-101](../core/services/depth_pile.cpp#L58-L101) BEFORE bit-packing. Here is the source of truth:

**Pressure**:
```
firmware : raw_15 = pressure_bar × 1000        (so raw_15 is directly in hPa)
decoder  : hPa    = raw_15                     (direct, no division)
         : bar    = raw_15 / 1000
         : Pa     = raw_15 × 100
ex       : 1.013 bar (sea level) → raw_15 = 1013 (hPa)
range    : 0 − 32.767 bar
```

**Pressure temperature**:
```
firmware : raw_14 = (°C + 40) × 100
decoder  : °C     = raw_14 / 100 − 40
ex       : 25.30 °C → raw_14 = 6530 ; −10 °C → raw_14 = 3000
range    : −40 to +123.83 °C (covers the LPS28DFW −40 to +85 °C)
```

**Sea temp (EZO-RTD)** — ⚠️ **the scale is NOT the same as on Argos**:
```
firmware : raw_14 = (°C + 126) × 100   (build_sensor_packet divides the
                                        (°C + 126) × 1000 cache by 10)
decoder  : °C     = raw_14 / 100 − 126
ex       : 20 °C → raw_14 = 14600      (on Argos, 21 bits: raw = 146000)
range    : −126 to +37.83 °C
```
The firmware caches a single value, at the scale of the widest field (× 1000,
the Argos one); the LoRa builder divides it by 10 for this field, under
`ENABLE_SEA_TEMP_SENSOR`. The wire encoding is therefore the one LoRa has
always sent, and the Argos field (21 bits) keeps its × 1000 and its own
decoding. **Do not carry a formula over from one transport to the other.**

History, because it produced real, wrong data:
```
before 2026-05 : this field received the × 1000 value undivided
                → 20 °C gave 146000, while the 14-bit field tops out at 16383
                → PACK_BITS truncated SILENTLY
                → every real sea temperature (> −109.6 °C) was wrong

2026-05 (5e566e07) : the cache moved to × 100 to fit here. LoRa fixed, but
                Argos — whose 21-bit field had no problem at all — lost a
                factor of 10 in resolution, and its documented decoder became
                wrong: 20 °C decoded there as −111.4 °C.

2026-09 : the scale goes back to × 100 on the LoRa wire (unchanged for this
                transport) and to × 1000 on the Argos side. Both decoders
                above are right.
```

**Range and ceiling**: with the +126 offset over 14 bits, this field covers
−126 to **+37.83 °C**. An immersed probe never reaches that ceiling; a probe
left in the sun on deck, or a shallow tropical lagoon, can exceed it — and the
truncation would be silent again. If this happens in operation, the offset
must be re-based (in the firmware **and** in the decoder).

**Beware of the shared slot**: this field carries SEA_TEMP *or* THERMISTOR,
depending on the sensor compiled in — different offsets (+126 versus +40). A
build cannot enable both (CMake refuses it), but the decoder must know which
one was compiled in.

**Thermistor (RSPB only)**:
```
firmware : raw_14 = (°C + 40) × 100
decoder  : °C     = raw_14 / 100 − 40
range    : −40 to +123.83 °C
```

**AXL die temp**:
```
firmware : raw_14 = (°C + 40) × 100
decoder  : °C     = raw_14 / 100 − 40
range    : −40 to +123.83 °C (BMA400 spec −40 to +85 °C)
```

**AXL X / Y / Z axes (15 bits each)**:
```
firmware : raw_15 = (g + g_range) × 1000
decoder  : g      = raw_15 / 1000 − g_range
```
⚠️ **`g_range` depends on the `AXL_SENSOR_MEASUREMENT_RANGE` parameter**:

| reg value | g_range | encoded raw range |
|---|---|---|
| 0 | ±2g | 0 to 4000 |
| 1 | ±4g | 0 to 8000 |
| 2 | ±8g | 0 to 16000 |
| 3 | ±16g | 0 to 32000 (15-bit max = 32767) |

The decoder **must read `AXL_SENSOR_MEASUREMENT_RANGE` via PARMR** to know how to decode. Without it, correct g values cannot be produced.

**AXL activity**:
```
firmware : raw_8 = port[4]                     (direct counter)
decoder  : activity = raw_8                    (0-255 raw)
```

**pH**:
```
firmware : raw_14 = pH × 1000
decoder  : pH = raw_14 / 1000
ex       : pH 7.200 → raw_14 = 7200
range    : 0 to 16.383 (covers pH 0-14)
```

**ALS (light level)**:
```
firmware : raw_17 = port[0]                    (raw LTR-303 driver value, raw lux)
decoder  : apply the LTR-303 datasheet conversion table
range    : 0 to 131071 (17 bits)
```

### "Timeout / no data" sentinels

If an enabled sensor has not reported in time, the firmware puts `0xFFFFFFFF` in the cache ([depth_pile.cpp:113-141](../core/services/depth_pile.cpp#L113-L141)). Once packed into the N-bit field, that becomes `(1 << N) − 1` (all bits set):

| Field | Encoded sentinel |
|---|---|
| ALS | `0x1FFFF` (17 bits) |
| pH | `0x3FFF` (14 bits) |
| Pressure | `0x7FFF` (15 bits) |
| Pressure temp / sea_temp / thermistor / AXL temp | `0x3FFF` (14 bits) |
| AXL X/Y/Z | `0x7FFF` each (15 bits) |
| AXL activity | `0xFF` (8 bits) |

**Decoder**: `if (encoded == (1 << bits) - 1) → display "TIMEOUT / NO DATA"`

### Full decoding example

Received payload: `6104` (hex) over 2 bytes = 14 useful bits (STATUS packet):

```
Bytes:  0x61     0x04
Bits:   011 0000 1  000001 00
        type flags  voltage (last bit of byte 0 + 6 high bits of byte 1) | padding
```

- type = `011` = STATUS
- flags = `0000` (not out of zone, not low battery, not valid, not fastloc)
- voltage = `1000001` = 65 → **2700 + 65×20 = 4000 mV**

### Payload limits per DR

See [DR Trade-offs](#dr-trade-offs-for-turtle-deployments). The firmware automatically bumps `LORA_DR` to the minimum required by the largest payload that can be enabled (see `LoRaDevice::load_config_from_store`).

### Server-side decoder spec

A ready-to-use prompt for implementing a decoder (Python / TS / other) in your GUI is provided separately in the repository. All bits are MSB-first big-endian — use a `bitstring` library (Python) or equivalent.