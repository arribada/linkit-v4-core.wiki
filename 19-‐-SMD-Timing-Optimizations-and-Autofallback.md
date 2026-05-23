# 19 — SMD Timing Optimizations & Autofallback

The SMD satellite module (STM32WL co-MCU over SPI/UART, used by LinkIt V4 SMD and RSPB) has its timing values bracketed by a **runtime FAST/SAFE selector** with persistent autofallback. This page documents the rationale, the cold-reboot gotcha, and the autofallback flow.

> **Added in**: commits `d11bc759` (autofallback), `1439ace9` (3 validated reductions), `6018ace9` (cold-reboot STM32WL on every soft reset), `b8a462c2` (is_tx_finished cascade fix).

---

## 1. Why two sets of timings

The SMD module's STM32WL firmware has internal SPI/MAC state machines with delays that were measured conservatively in early integration. v4.1.4 SAFE timings work universally; FAST timings shave ~100 ms cumulatively on the boot path (post-cold-reboot retest validated 3 reductions on `SPI_BOOT_DELAY`, `DELAY_POWER_ON`, `DELAY_LOAD_KMAC` + `FIRST_TX_BASE_DELAY`).

**The trade-off**: FAST gives better first-TX latency (priority #3 in [CLAUDE.md](../CLAUDE.md) design priorities); SAFE gives proven cross-temperature, cross-batch robustness.

**Solution**: ship FAST timings as the default with a runtime autofallback that flips to SAFE on repeated failures, then optionally retests FAST after a trust window.

---

## 2. The cold-reboot gotcha (must respect)

After a **soft reset** (`nrfjprog --reset`, FSM-triggered `PMU::reset()`), the STM32WL co-MCU keeps state on its VDD decoupling caps for ~50 ms. That leakage shows up in the next SPI session as `INVALID_CMD` cascades — and **looks like a regression of whatever timing was just changed**.

**Before declaring an SMD timing reduction broken**: power-cycle or hold the device's reset button. A May 2026 cold-reboot retest validated 2 of 3 reductions that had been reverted as "regressions":

| Timing | Before | After | Status |
|--------|--------|-------|--------|
| `SMDSAT_SPI_BOOT_DELAY_FAST_MS` | 50 ms | **30 ms** | ✅ Validated |
| `SMDSAT_SPI_BOOT_DELAY_FAST_MS` | 50 ms | **30 ms** | ✅ Validated (STM32WL SPI ready ~30 ms post-reset) |
| `SMDSAT_DELAY_POWER_ON_FAST_MS` | 50 ms | **20 ms** | ✅ Validated |
| `SMDSAT_DELAY_LOAD_KMAC_FAST_MS` | 150 ms | **50 ms** | ✅ Validated (MAC poll retry interval) |
| `base_delay` (1st-TX TCXO settle) | 200 ms | **150 ms** | ✅ Validated (100 ms genuinely too aggressive) |

**Cumulative savings: ~150 ms** on the first-TX boot path (`SPI_BOOT_DELAY` -20 + `DELAY_POWER_ON` -30 + `LOAD_KMAC` -100 + `FIRST_TX_BASE_DELAY` -50 ≈ 200 ms — minus overlap with VDD-decay skip and warm-packet shortcut).

### 2.1 Mitigation in firmware

Commit `6018ace9` made the firmware **cold-reboot the STM32WL on every soft reset**: drives `SAT_PWR_EN` LOW, waits for the cap discharge, then re-enables. This makes soft resets behave identically to power-cycles. The cold-reboot gotcha is now invisible at runtime but **still applies to flashing during development** — always power-cycle before declaring a regression.

---

## 3. Timing tables

The active set is selected at runtime via `g_smdsat_use_safe_timings` (set by `degraded_mode_engage()`). Accessors live in [`smd_sat_registers.hpp`](../../ports/nrf52840/core/hardware/smd_sat/smd_sat_registers.hpp).

### 3.1 Boot / power-on delays

| Constant | FAST (default) | SAFE (autofallback) | Notes |
|----------|----------------|---------------------|-------|
| `SMDSAT_VDD_DISCHARGE` | 50 ms | 100 ms | Skipped if dive >5 s (natural decay) |
| `SMDSAT_DELAY_POWER_ON` | 20 ms | 50 ms | After SAT_PWR_EN HIGH |
| `SMDSAT_SPI_BOOT_DELAY` | 30 ms | 100 ms | STM32WL SPI ready wait |
| `SMDSAT_DELAY_LOAD_KMAC` | 50 ms | 150 ms | MAC poll retry interval |

### 3.2 TX path delays

| Constant | FAST | SAFE | Notes |
|----------|------|------|-------|
| `SMDSAT_TIMING_TX_POLL` | 200 ms | 200 ms | TX done poll interval (same in both — no reduction validated) |
| `smdsat_first_tx_base_delay` | 150 ms | 200 ms | TCXO settle before 1st TX |
| `SMDSAT_DELAY_CMD_TX` | 1000 ms | 1000 ms | Post-initiate_tx wait |
| `SMDSAT_DELAY_STATE_TICK` | 15 ms | 30 ms | Scheduler reschedule between state ticks |

### 3.3 SPI cmd pacing

| Constant | FAST | SAFE | Notes |
|----------|------|------|-------|
| `SMDSAT_DELAY_CMD_MS` | 30 ms | 60 ms | Pre-SPI-cmd pacing |
| `smdsat_spi_retry_delay` | 30 ms | 100 ms | After failed SPI cmd |
| `SMDSAT_SPI_MAX_RETRIES` | 3 | 3 | Same in both |

### 3.4 Cumulative gain (FAST vs SAFE)

| Path | FAST | SAFE | Δ |
|------|------|------|---|
| First Doppler TX (warm SMD, RCONF already programmed) | ~155 ms | ~310 ms | -150 ms |
| First Doppler TX (cold boot, full re-init) | ~600-900 ms | ~1.4 s | -500 ms (typical) |
| Successive TXes in same burst | ~250-300 ms | ~400-500 ms | -150-200 ms |

---

## 4. Autofallback mechanism

Located in [`smd_sat.cpp`](../../ports/nrf52840/core/hardware/smd_sat/smd_sat.cpp). Compiled only if `SMDSAT_AUTOFALLBACK_ENABLED=1` (default).

### 4.1 Engagement

```cpp
SMD_MAX_CONSECUTIVE_ERRORS = 3   // After 3 consecutive errors, engage SAFE
SMD_ERROR_COOLDOWN_MS = 30 min   // Then 30 min quiescence
```

At each `state_error_enter()`, `m_error_count` is incremented. On reaching 3:
- Set `g_smdsat_use_safe_timings = true` → all accessors return SAFE values
- Persist via `configuration_store->write_param(ParamID::SMD_DEGRADED_MODE, 1U)`
- Set `m_cooldown_until = now + 30 min` — SMD operations blocked during this window
- Notify `KineisEventDeviceError` → ArgosTxService session suspended (matched threshold)

### 4.2 Engagement also triggered by **cascade detection during TX**

`degraded_mode_note_tx_cancelled_during_cascade()` ([smd_sat.cpp:423](../../ports/nrf52840/core/hardware/smd_sat/smd_sat.cpp#L423)): if `state_transmitting` consumed ≥ 25 % of its polling budget without success **and** was externally cancelled (dive event mid-poll), counts as 1 toward the consecutive-error threshold. Otherwise dive-flapping devices would never accumulate enough timeout to trip the autofallback.

### 4.3 SAFE retest (degraded_mode_note_success)

After autofallback engaged, every successful TX in SAFE mode increments `m_safe_mode_tx_count`. Conditions to retest FAST:

- `m_safe_mode_tx_count >= 20` (SAFE_RETEST_MIN_TX) **AND**
- `hours_in_safe >= m_safe_trust_window_hours` (initial 1 h, doubles on each FAST retest failure, cap 24 h)

On retest success:
- `g_smdsat_use_safe_timings = false`
- `configuration_store->write_param(ParamID::SMD_DEGRADED_MODE, 0U)`

On retest failure (`degraded_mode_engage()` called again while already in SAFE):
- Window doubles (1 h → 2 h → 4 h → 8 h → 16 h → 24 h cap)
- TX count reset
- Persist new window... **WAIT — see known gap F1 below**

### 4.4 Known gaps (deferred, see [Time-based Defenses](18-‐-Time-based-Defenses-and-RTC-Strategy.md#7-known-gaps-deferred-to-v42))

- **F1**: `m_safe_trust_window_hours` **NOT persisted** to flash. After WDT reset in SAFE, window resets to 1 h regardless of where the doubling had reached. Acceptable because reboots on sealed turtles are rare.
- **F2**: `m_safe_mode_since_ms` stamped with `PMU::get_timestamp_ms()` (millis since boot, not RTC UTC) → late reboot triggers a full new trust window.
- **F5**: `write_credentials_from_config()` has ~720 ms blocking without WDT kick — fits comfortably in 15-min budget but flagged for future SPI cmd growth.

---

## 5. Cold-reboot of STM32WL (commit 6018ace9)

Located in `SmdSat::state_powering_on()`. Every entry executes:

```cpp
GPIOPins::init_pin(SAT_RESET);
GPIOPins::clear(SAT_RESET);              // RESET LOW
GPIOPins::clear(SAT_PWR_EN);             // power OFF
#ifdef SMD_VPA_PIN
GPIOPins::drive_low(SMD_VPA_PIN);        // PA rail OFF
#endif

// Skip discharge wait if dive >5 s ago (natural decay sufficient)
if (now - m_last_power_off_ms < VDD_NATURAL_DISCHARGE_MS) {
    nrf_delay_ms(smdsat_vdd_discharge_ms());
}

// then power ON with VPA still LOW (only released at TX-pending)
```

Result: every SMD power-on sees a freshly-booted STM32WL with reset SPI sequence counter. No more INVALID_CMD cascade on second TX after soft reset.

---

## 6. State machine

```
stopped ──(send→power_on)──→ starting ──→ powering_on
                                             │ (50-200ms power+reset)
                                             ↓
                                       idle_pending ──ping_fail×10──→ error
                                             │ (ping OK)
                              ┌──────────────┴ kmac_loaded?
                              │ YES               │ NO
                              ↓                   ↓
                            idle           load_kmac ──fail──→ error
                              │                   │ (MAC OK)
                              ↓ (packet)          ↓
                        transmit_pending ←────────┘
                              │
                              ↓ (initiate_tx)
                        transmitting ──poll_timeout──→ error
                              │ (TX done)
                              ↓
                           stopped (cycle)
```

### 6.1 State timeouts

| State | Counter init | Behavior on counter=0 |
|-------|--------------|------------------------|
| `idle_pending` | 10 ping retries | → `error` |
| `load_kmac` | 20 MAC poll iters | → `error` |
| `idle` | `idle_timeout_ms / tick` (clamped ≥ 1) | → `stopped` (idle timeout) |
| `transmit_pending` | 3 retries | → `error` |
| `transmitting` | `(tcxo_warmup × 1000 + 5000) / poll_ms` | → `error` (TX timeout) |

The `state_idle` counter clamp `≥ 1` (audit 2026-05 F3) prevents underflow if `idle_timeout < tick_interrupt_ms` (10 ms).

### 6.2 Error path

`state_error_enter()` increments `m_error_count`, fires `KineisEventDeviceError`, transits directly to `stopped`. The `state_error()` body is a defensive no-op with `DEBUG_WARN` (audit 2026-05 F4 — would surface a regression if `state_error_enter` ever fails to transit).

---

## 7. Modulation switching

Runtime modulation (LDA2 / LDK / VLDA4) switching is done via `switch_modulation()`. Two paths:

### 7.1 Online switch (SMD already powered)

Total ~400 ms blocking:
1. `set_radio_conf()` SPI cmd → 80 ms wait (STM32 processes)
2. `save_radio_conf()` → 120 ms wait (flash persistence ~100 ms)
3. `load_kmac_profil(1)` → 200 ms wait (MAC re-init)

### 7.2 Deferred switch (SMD stopped)

When `m_state == stopped`, the new RCONF is queued in `m_pending_rconf` and applied at next `state_load_kmac()` entry. Persists across the power cycle.

### 7.3 Modulation sync at TX complete

Once-per-device-boot, the first successful TX reads back the actual modulation via `read_radio_conf()` and aligns `m_modulation` with what's actually programmed in STM32 flash. Catches the case where master `ARGOS_RADIOCONF` was rewritten via DTE between sessions.

---

## 8. Build flags

| Flag | Default | Purpose |
|------|---------|---------|
| `ARGOS_SMD=1` | (per-board) | Compile SMD path (vs KIM2 or LoRa) |
| `SMD_UART=0` | (default for LinkIt V4 SMD) | Use SPI cmd layer (`smd_sat_cmd_spi.cpp`); set 1 for UART (RSPB) |
| `SMDSAT_AUTOFALLBACK_ENABLED=1` | yes | Enables FAST/SAFE autofallback machinery |
| `SMDSAT_USE_SAFE_TIMINGS=0` | 0 | Force-start in SAFE on next boot (debug) |

Build scripts:
- `./scripts/build_linkitv4_smd.sh` → LinkIt V4 SMD (SPI)
- `./scripts/build_rspb.sh` → RSPB (SPI, EXTERNAL_WAKEUP)
- Pass `-DGNSS_HAS_BACKUP_BATTERY=1` to enable BBR fast-path on M10Q (see [GPS Aggressive Configuration](16-‐-GPS-Aggressive-Configuration.md))

---

## 9. Field-debugging cheatsheet

| Symptom | Likely cause | Action |
|---------|--------------|--------|
| First TX always fails after fresh flash, OK after power-cycle | Cold-reboot gotcha — leftover STM32WL state | Power-cycle, then test |
| Repeated `state_error_enter` logs | Real SPI/MAC issue, autofallback engaging | Check SAT_PWR_EN rail, antenna, STM32WL firmware version |
| `SMD_DEGRADED_MODE = 1` persistent across boots | SAFE timings engaged in field | Read STATR for cause, check ambient temp / aging caps |
| TX OK but `is_tx_successful() = false` | MAC_TX_TIMEOUT (no satellite in view) — NOT an error | Normal, AFTER_LAST_TX cooldown not armed on this case (fix `dbcca4fe`) |
| Modulation TX mismatch ("requested mode != current") | Adaptive switch failed | Check per-mod RCONF availability (`refresh_modulation_availability()`) |

---

## 10. References

- Source: [`ports/nrf52840/core/hardware/smd_sat/`](../../ports/nrf52840/core/hardware/smd_sat/) (smd_sat.cpp/hpp, smd_sat_cmd_*.cpp, smd_sat_registers.hpp)
- Robustness audit: [`.claude/sws_robustness_analysis.md`](../sws_robustness_analysis.md) (mentions SMD interactions)
- Plan 1 hammock + correctifs — see commit messages and `.claude/plans/`