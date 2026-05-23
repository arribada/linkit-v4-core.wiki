# 18 — Time-based Defenses & RTC Strategy

Reference architecture for **time-based features** (cooldown, rate limiter, HAULED-mode, GNSS REUSE_LAST, ANO staleness, LED 24-h window) and how the RTC is managed across sealed-device deployments that may **never see a GNSS fix** for weeks or months.

> **Added in**: Plan 1 (commits `a54a06f2`, `bc11660b`) + correctifs (2026-05).
> **Target audience**: firmware contributors, field engineers debugging sealed turtle deployments.

---

## 1. Why this matters

LinKit v4 deployments target **sealed wildlife trackers**, often running for **months to years** without ever obtaining a GNSS fix. Marine turtles spend the vast majority of their time underwater; cold-start GPS requires both a clear sky and tens of seconds at surface. Every time-based feature depends on a notion of "elapsed time" that must remain meaningful **regardless of**:

- whether GNSS has ever synchronized the RTC
- watchdog resets mid-deployment
- brown-out (POF) interrupting flash writes
- single-bit corruption in noinit RAM or LFS param files

This document describes the architecture that makes those features reliable across the full deployment lifecycle.

---

## 2. RTC lifecycle

```
                  ┌──────────────────────────────────────────────┐
                  │                                              │
   Cold first boot ─────► main.cpp restore (validated, ≤ 2100)   │
   LAST_KNOWN_RTC=0 ──┐   ↓                                      │
                      │   ├─ if last_rtc > 0: rtc->settime()     │
                      │   └─ if rtc still !is_set: settime(1)    │
                      │       ↓                                  │
                      │   Virtual RTC (= 1 + uptime)             │
                      │       ↓                                  │
                      │   Periodic config flush (every 30 min)   │
                      │   M1a save: LAST_KNOWN_RTC = rtc->gettime()
                      │       ↓                                  │
   WDT reboot ◄───────┘   ↓                                      │
                          ↓                                      │
                  GNSS first fix arrives:                        │
                  m10qasync.cpp::rtc->settime(real_utc)          │
                          ↓                                      │
                  Real RTC (Unix epoch, drifts ~20 ppm)          │
                          ↓                                      │
                  M1a continues saving real values               │
                          ↓                                      │
                  More GNSS fixes: rtc resynced                  │
                          │                                      │
                          └──────────────────────────────────────┘
```

### 2.1 Restore validation (boot path)

At every boot, `LAST_KNOWN_RTC` is read from LFS flash. Validation rules:

| Value | Action |
|-------|--------|
| `0` | Skip restore. Virtual RTC fallback fires (`rtc->settime(1)`). |
| `1` to `4 102 444 800` (≤ year 2100) | Accept and apply. |
| `> 4 102 444 800` | Reject as corrupt, treat as `0`. |

The lower bound is deliberately wide-open: RSPB's TPL5111 pseudo-RTC chain stores small values during the pre-GNSS phase, and sealed LinkIt V4 deployments rely on saved virtual-RTC values for cross-WDT continuity. Tighter validation would defeat both use cases.

### 2.2 Virtual RTC fallback

When `LAST_KNOWN_RTC = 0` (cold first boot or rejected corruption), the firmware falls back to `rtc->settime(1)`. From this point:

- `rtc->is_set()` returns true everywhere → gating logic works.
- `rtc->gettime()` ≈ uptime seconds since boot (+1 offset).
- **Relative-time math (deltas) remains correct** — cooldown, HAULED idle threshold, rate limiter window, REUSE_LAST age check all work.
- **Absolute UTC is wrong** — features needing real UTC (PASS_PREDICTION, human-readable log timestamps) must check `rtc->gettime() >= 946684800` (year 2000 sentinel) themselves.

### 2.3 Periodic save (M1a)

`GenTracker::periodic_config_flush()` runs every 30 minutes. Before saving params, it writes the current `rtc->gettime()` to `LAST_KNOWN_RTC` (any value > 0, virtual or real). Without this:

- Sealed LinkIt V4 without GNSS would reset RTC to `1` on every WDT, losing noinit-state continuity entirely.
- RSPB's pseudo-RTC chain depends on this mechanism for cross-cycle continuity.

---

## 3. Boot-fail counter & sealed-device recovery

Added in commit `ee81573a`. Located at [core/sm/gentracker.cpp](core/sm/gentracker.cpp).

### 3.1 Mechanism

A struct `s_bootfail_noinit` lives in `.noinit` RAM (survives reset, lost on power-off):

```cpp
struct BootFailNoinit {
    uint16_t consecutive_failures;   // bumped at each BootState::entry
    uint8_t  factory_reset_attempted; // 1 = already tried
    uint8_t  _pad;
    uint16_t crc;                     // CRC16 over the above
};
```

Bumped at every `BootState::entry()`. Cleared on successful entry to `OperationalState`.

### 3.2 Recovery cascade

| consecutive_failures | Action |
|---------------------|--------|
| 1–2 | Normal boot, ErrorState → soft reset retry |
| **3** | Trigger `configuration_store->factory_reset()`, set `factory_reset_attempted=1`, then soft reset |
| 4 | Counter resumed; if Operational reached → reset to 0 |
| **5** | Fall through to `OffState` (permanent off, magnet wake required) |

In **CPPUTEST** builds, the cascade is disabled (recovery requires real PMU reset). The counter is also reset at `BootState::entry()` under `#ifdef CPPUTEST` to prevent contamination between tests.

### 3.3 Exception barriers

5 strategic try/catch barriers added throughout the codebase to prevent any single subsystem panic from cascading into a permanent freeze:

- `GenTracker::periodic_config_flush()` — `save_params()` exceptions caught
- `OperationalState::exit()` — every destructive step independently wrapped (`save_params`, LED dispatch, `ServiceManager::stopall`, BLE stop, battery monitor unsubscribe)
- `BootState::entry()` — `factory_reset()` itself wrapped
- `ServiceManager::stopall()` — per-service try/catch + WDT kick between each
- `GenTracker::kick_watchdog()` posts to scheduler at high priority every ~13.5 min (90 % of WDT period)

Result: a sealed turtle facing an unexpected exception in any single service cannot brick — the failing path is logged, the FSM proceeds, and the boot-fail counter + factory_reset cascade is the last-resort recovery.

---

## 4. Cooldown gates (post-cycle quiescence)

Added in commits `dea5d734`, `0077087c`. Located in [core/services/service.cpp](core/services/service.cpp) (ServiceManager) and consulted by `GPSService::service_next_schedule_in_ms`, `ArgosTxService::service_next_schedule_in_ms`, `SWSAnalogService::service_next_schedule_in_ms`.

### 4.1 Arming triggers (COOLDOWN_TRIGGER_MODE, UNP30)

| Mode | Value | Cooldown armed when |
|------|-------|---------------------|
| `SURFACE` | 0 | At each surface detection event |
| `END_OF_DOPPLER` | 1 | At end of Doppler burst phase |
| `AFTER_FIRST_GNSS` | 2 | After 1st GNSS TX of SURFACING_BURST |
| `AFTER_LAST_TX` (default) | 3 | At end of full SURFACING_BURST cycle |

### 4.2 Persistence

Cooldown state (`s_cooldown_noinit`) is in `.noinit` RAM, CRC16-validated:

```cpp
struct CooldownNoinit {
    std::time_t last_cycle_time;   // RTC seconds (virtual or real)
    uint16_t    passive_count;
    uint16_t    crc;
};
```

Saved via `ServiceManager::save_cooldown_state()` at cycle end + at every passive surfacing during cooldown. Restored at `ServiceManager::startall()`. **Survives WDT reset but not power-off**.

### 4.3 Gate behavior

When in cooldown, the 3 services check `is_in_cooldown(now)` at the top of their `service_next_schedule_in_ms` and return `SCHEDULE_DISABLED`. This **kills any latent scheduled task** (GPS service was already posted from boot, ArgosTx was reschedule()'d, SWS was sampling) without changing FSM state.

`enter_cooldown_sleep()` additionally pauses SWS sampling (no `pause_for_cooldown` for non-UW services since they're already gated). On exit, SWS is restarted with a forced first-time detection (re-emits current state).

---

## 5. Defense layers — summary table

| Defense | Failure handled | Location | Recovery time |
|---------|----------------|----------|---------------|
| **CRC16 on noinit structs** | Single-bit flip in RAM | All `_noinit` structs (cooldown, rate-limiter, hauled-mode, bootfail) | Immediate (struct zero'd on mismatch) |
| **Virtual RTC fallback** | Cold boot without GNSS | `main.cpp` boot path | Immediate (rtc=1) |
| **M1a periodic RTC save** | WDT reset losing virtual time | `gentracker.cpp::periodic_config_flush` (30 min) | At most 30 min lost |
| **LAST_KNOWN_RTC restore validation** | Flash corruption (POF mid-write) | `main.cpp::restore` (range check) | Fallback to virtual RTC |
| **POF handler doesn't save_params()** | Brown-out mid-flush corrupting LFS | `nrf_pmu.cpp` (commit `12fdd581`) | Prevents corruption |
| **Boot-fail counter** | Any boot path freezes | `gentracker.cpp::BootState` | 1 boot per soft reset, factory_reset at 3, OffState at 5 |
| **5 exception barriers** | Single subsystem throws | `gentracker.cpp`, `service.cpp` | Caught, logged, FSM continues |
| **Cooldown gate** | Latent tasks posted before cycle complete | All 3 services' `service_next_schedule_in_ms` | Active until cooldown expires |
| **WDT 15-min** | Genuine CPU hang | `nrf_pmu.cpp::start_watchdog` | Hard reset after 15 min |
| **WDT kicks in long ops** | Long flash op exhausts WDT | BootState mount/format, stopall per-service | Refreshed budget |

---

## 6. Field-debugging cheatsheet

Counters exposed via diagnostics (STATR or logs):

| Counter | Meaning | Threshold for concern |
|---------|---------|----------------------|
| `bootfail_noinit.consecutive_failures` | Boots since last successful Operational | > 1 = something blocking init |
| `m_diag.dive_timeout_count` (SWS) | `UW_MAX_DIVE_TIME` exceeded | > 1/day = sensor drift or misconfig |
| `m_diag.force_surface_count` (SWS) | Cascade level 3 fired | > 0 = sustained sensor issue |
| `m_diag.stuck_recovery_count` (SWS) | Air baseline collapse recovery | > 0 = dry-electrode reading anomaly |
| `m_diag.invalid_adc_count` (SWS) | SAADC returned invalid value | > 60 in a row = ADC hardware issue |
| `RateLimiter::m_passive_count` | TX requests blocked by rate limit | Track per deployment configuration |
| `HauledModeService::m_dive_count` | UW events since last HAULED engagement | High = animal active |

---

## 7. Known gaps (deferred to V4.2+)

| # | Gap | Where | Why deferred |
|---|-----|-------|--------------|
| F1 | `m_safe_trust_window_hours` not persisted | SMD autofallback | Reboots rare on sealed turtles |
| F2 | `m_safe_mode_since_ms` reset on reboot | SMD autofallback | Same |
| F5 | No WDT kick in `write_credentials_from_config` | SMD credentials write | ~720 ms blocking, fits in 15-min budget |
| — | No adaptive water DOWN recalib | SWS detection | See [sws_adaptive_water_down.md](../sws_adaptive_water_down.md). Risk vs. reward not justified pre-deploy. |

---

## 8. References

- `[main.cpp]` — restore + virtual RTC fallback
- `[gentracker.cpp::BootState]` — boot-fail counter + factory_reset cascade
- `[gentracker.cpp::periodic_config_flush]` — M1a save + exception barriers
- `[service.cpp::ServiceManager]` — cooldown noinit + stopall hardening
- `[nrf_pmu.cpp]` — WDT init, POF handler (no save_params)
- Plan 1 design rationale — see CLAUDE.md §8 "Recent work / current trajectory" and commits `a54a06f2`, `bc11660b` (off-tree planning artifacts not synced to repo)
- Time-based defenses architecture — `.claude/time-based-defenses-architecture.md`
- Robustness audit — `.claude/review-robustesse-deploy.md`