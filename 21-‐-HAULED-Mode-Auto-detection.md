# 21 — HAULED-Mode Auto-detection (HMP00–HMP13)

Automatic detection of an **animal that has been hauled out** (beached / on land / dead in a tree) vs. one that is **at sea**. When HAULED is engaged, the device overrides a subset of comm-side params to a lower-cadence configuration to **stretch the battery during a prolonged inactive phase** — without losing the device entirely.

> **Added in**: Plan 1, commit `a54a06f2` (2026-05).
> **Source**: [`core/services/hauled_mode_service.cpp/hpp`](../../core/services/hauled_mode_service.cpp).

---

## 1. Why this matters

Three real-world scenarios this addresses:

- **Bird tracker hooked in a tree** — RSPB and other bird deployments often see the animal die or get stuck somewhere dry. Without HAULED detection, the device keeps surfacing-burst Argos TX-ing at full cadence until the battery is empty.
- **Turtle in a fisherman's boat / on a beach** — same story for marine. The device should keep tracking (we want to know where it is) but at a frugal cadence.
- **End-of-mission recovery in shipping container** — when biologists ship trackers back, devices stay dry for weeks before reuse.

HAULED engages **only when at-sea detection has been failing for hours**, and **disengages cleanly** when normal dive events resume. It is **fully reversible** — there is no permanent state change.

---

## 2. State machine

```
                       ┌─────────────────────────┐
                       │                         │
       (boot)          │       AT_SEA            │       (default)
   ─────────────►      │  m_dive_count > 0       │
                       │  m_last_uw_event_rtc=now│
                       │                         │
                       └────────────┬────────────┘
                                    │
                              (no UW for HAULED_IDLE_THRESHOLD_H hours)
                                    │
                                    ▼
                       ┌─────────────────────────┐
                       │       HAULED            │
                       │  uw_events_since_hauled │     (engaged)
                       │       counter           │
                       │  HAULED_* overrides     │
                       │      ACTIVE             │
                       └────────────┬────────────┘
                                    │
                              (HAULED_RETURN_EVENTS dive events)
                                    │
                                    ▼
                       ┌─────────────────────────┐
                       │       AT_SEA            │     (resumed)
                       └─────────────────────────┘
```

### 2.1 Engagement (AT_SEA → HAULED)

In `evaluate()` (called periodically):
- If `now - m_last_uw_event_rtc >= HAULED_IDLE_THRESHOLD_H * 3600` (default 24 h) **AND** `HAULED_DETECT_EN = true`:
  - Set `in_hauled = 1`
  - Reset `uw_events_since_hauled = 0`
  - Persist to noinit RAM + CRC16
  - DEBUG_INFO log

### 2.2 Disengagement (HAULED → AT_SEA)

In `on_underwater_event()` (called on every dive):
- If `in_hauled = 1`:
  - Increment `uw_events_since_hauled`
  - If `>= HAULED_RETURN_EVENTS` (default 3):
    - Set `in_hauled = 0`
    - Reset counter
    - Persist
    - DEBUG_INFO log

The **3-event return threshold** is intentional: a single spurious UW event (humidity, fog, false trigger) should NOT take the device back to AT_SEA. Three confirmed dives = device is genuinely back in the water.

### 2.3 Safety: detection-disabled drop

If `HAULED_DETECT_EN` is set to false **while in HAULED mode** (mid-deployment param change), `evaluate()` immediately drops back to AT_SEA. Prevents users getting stuck in HAULED after disabling the feature.

---

## 3. ConfigMode priority cascade

`ConfigurationStore` has an enum `ConfigMode` controlling which params are read from. The cascade (top wins):

```
1. LOW_BATTERY     (LBP01=1 + battery below LBP02 threshold)
2. HAULED          (HauledModeService.in_hauled = 1)
3. OUT_OF_ZONE     (geofence)
4. AT_SEA_SEQUENCED (Plan 2 stub — reserved, not implemented)
5. NORMAL          (default)
```

Each mode can override:
- `ArgosConfig` (mode, TR_NOM, tx_repetition, etc.)
- `GNSSConfig` (enable, strategy, acq_timeout, etc.)

For HAULED specifically, only a subset is overridden — see §4.

---

## 4. Parameters (HMP00–HMP13)

| Key | Name | Encoding | Default | Range | Meaning |
|-----|------|----------|---------|-------|---------|
| **HMP00** | `HAULED_DETECT_EN` | BOOL | `false` | 0/1 | Master enable. Off by default — opt-in. |
| **HMP01** | `HAULED_IDLE_THRESHOLD_H` | UINT | 24 | 1–8760 | Hours of "no UW event" before engaging HAULED. |
| **HMP02** | `HAULED_RETURN_EVENTS` | UINT | 3 | 1–10 | Consecutive UW events needed to disengage. |
| **HMP10** | `HAULED_ARGOS_MODE` | ENUM | 2 (LEGACY) | 0–5 | Argos mode override when HAULED. |
| **HMP11** | `HAULED_TR_NOM` | UINT | 7200 | 60–86400 | TX interval override (seconds). Applies to LEGACY/DUTY_CYCLE/DOPPLER. |
| **HMP12** | `HAULED_GNSS_EN` | BOOL | `false` | 0/1 | GNSS enable when HAULED. Default off to save battery. |
| **HMP13** | `HAULED_GNSS_STRAT` | UINT | 1 (REUSE_LAST) | 0–2 | GNSS strategy when HAULED. 0=FRESH, 1=REUSE_LAST, 2=OFF. |

### 4.1 What `HAULED_GNSS_STRAT` does

When the device is HAULED but `HAULED_GNSS_EN=1`:

| Value | Strategy | Effect |
|-------|----------|--------|
| `0` FRESH | Always try a fresh GNSS fix | Burns battery on the fix attempt |
| `1` REUSE_LAST | Reuse last cached fix from depth pile, no power-on | **Recommended for HAULED** — position likely unchanged |
| `2` OFF | No GPS position in payload | Doppler-only TX from satellite |

REUSE_LAST checks `GNSS_REUSE_FIX_MAX_AGE_S` (GNP50, default 24 h). If the cached fix is older, falls back to Doppler-only automatically. See [Argos TX Modes](14-‐-Argos-TX-Modes.md).

### 4.2 Sensible HAULED profile examples

#### Conservative ("stay alive as long as possible")
```
HAULED_DETECT_EN     = true
HAULED_IDLE_THRESHOLD_H = 48
HAULED_RETURN_EVENTS = 3
HAULED_ARGOS_MODE    = 2 (LEGACY)
HAULED_TR_NOM        = 14400  # 4-hour interval
HAULED_GNSS_EN       = false
HAULED_GNSS_STRAT    = 2 (OFF)
```
Total impact: 6 Doppler-only TX/day at ~70 µAh each = ~0.4 mAh/day. Survives years on a small budget.

#### Moderate ("track location at low cadence")
```
HAULED_DETECT_EN     = true
HAULED_IDLE_THRESHOLD_H = 24
HAULED_RETURN_EVENTS = 3
HAULED_ARGOS_MODE    = 2 (LEGACY)
HAULED_TR_NOM        = 7200   # 2-hour interval (default)
HAULED_GNSS_EN       = true
HAULED_GNSS_STRAT    = 1 (REUSE_LAST)
```
12 GNSS+Doppler TX/day, using cached fixes only. ~1 mAh/day.

#### Off (default)
```
HAULED_DETECT_EN = false
```
No HAULED engagement ever. Device behaves normally regardless of dry duration.

---

## 5. RTC robustness

HAULED relies on `last_uw_event_rtc` and the current RTC. Two robustness paths:

### 5.1 Virtual RTC (Plan 1 prerequisite)

`HauledModeService` works with the [virtual RTC fallback](18-‐-Time-based-Defenses-and-RTC-Strategy.md#22-virtual-rtc-fallback). Even if GNSS has never fixed and `rtc->gettime()` returns `1 + uptime_seconds`, the relative-time delta `now - last_uw_event_rtc` remains meaningful.

### 5.2 RTC rollback handling (M1b)

If `now < last_uw_event_rtc` (e.g. WDT reset + virtual RTC re-initializes to `1` while noinit retains `last_uw_event_rtc = 3600`):

**Before correctifs**: `return` blindly — leaves HAULED state machine frozen for the rest of the boot session.

**After correctifs (M1b)**: re-baseline `last_uw_event_rtc = now`. Time count restarts from the new RTC frame, but the `in_hauled` flag itself is preserved. After `HAULED_IDLE_THRESHOLD_H` hours from this point, HAULED can re-engage normally.

```cpp
if (now < s_noinit.last_uw_event_rtc) {
    DEBUG_WARN("HauledModeService: RTC rollback detected (now=%u, last=%u) — re-baselining",
               (unsigned)now, (unsigned)s_noinit.last_uw_event_rtc);
    s_noinit.last_uw_event_rtc = now;
    persist();
}
```

This is critical for sealed turtles: a WDT reset doesn't permanently misalign HAULED detection.

---

## 6. Noinit state

```cpp
struct HauledModeNoinit {
    std::time_t last_uw_event_rtc;  // RTC of last UW event
    uint8_t     in_hauled;          // 0 = AT_SEA, 1 = HAULED
    uint8_t     uw_events_since_hauled;  // counter for return threshold
    uint8_t     _pad[2];
    uint16_t    crc;                // CRC16 over the above
};
```

Survives WDT reset. Lost on power-off (clean restart from AT_SEA at next cold boot).

CRC mismatch at boot → struct zero'd, device starts in AT_SEA with no history. `evaluate()` will accumulate idle time from boot until threshold is reached again.

---

## 7. Interaction with other features

### 7.1 With Rate Limiter

Rate Limiter applies **on top of** HAULED. If HAULED sets `TR_NOM=7200` (2 h) but rate limiter caps at 10 TX/h, the rate limiter is the binding constraint. See [Rate Limiter](20-‐-Rate-Limiter.md#42-with-hauled-mode).

### 7.2 With Cooldown

Independent. Cooldown is about per-cycle quiescence; HAULED is about long-term mode override.

### 7.3 With LOW_BATTERY

LOW_BATTERY priority is higher than HAULED. If the battery drops below threshold while HAULED, the LOW_BATTERY override takes precedence — typically even more conservative cadence and possibly GNSS off.

### 7.4 With SWS Detection

`HauledModeService::on_underwater_event()` is called by `ServiceManager::notify_peer_event` when SWS emits `SERVICE_LOG_UPDATED` with `state=true`. So HAULED reset depends entirely on SWS detecting dives correctly. If SWS is stuck (see [SWS Algorithm](13-‐-SWS-Algorithm.md)), HAULED cannot reset.

The dive timeout cascade safety net ([SWS robustness](../sws_robustness_analysis.md)) ensures SWS isn't stuck for more than ~6 h, so HAULED can always eventually reset on a real-water deployment.

---

## 8. Field-debugging cheatsheet

### Reading HAULED state from a recovered device

`m_diag` counters (exposed via STATR):
- `in_hauled` — 1 if currently HAULED, 0 if AT_SEA
- `uw_events_since_hauled` — counter toward return threshold
- `last_uw_event_rtc` — RTC at last dive (virtual or real)

### Common scenarios

| Symptom | Diagnosis |
|---------|-----------|
| Device stops sending position after ~1 day, then sends every 2 h with no GNSS | HAULED engaged correctly. Animal is likely beached/dead. |
| Device sends every 2 h with cached GNSS position that doesn't change | HAULED engaged, REUSE_LAST gives stale position — expected behavior. |
| Device went HAULED and never came back even after fresh dives | SWS likely stuck. Check `dive_timeout_count`. |
| HAULED engaged within 24 h of deployment | Animal genuinely inactive — check biology. Could also be SWS calibration issue (false-surface). |
| `last_uw_event_rtc` huge (~billion seconds) | RTC rollback (virtual → real or vice versa); should self-heal via M1b. |

---

## 9. Future direction

Plan 2 (Phase Sequencer, deferred) builds on HAULED:
- AT_SEA_SEQUENCED phases can run during AT_SEA only
- HAULED engagement **pauses** the sequencer (saves `phase_idx`, resumes on AT_SEA return)
- See `.claude/plan-2-sequencer.md` for design notes

---

## 10. References

- Source: [`core/services/hauled_mode_service.cpp/hpp`](../../core/services/hauled_mode_service.cpp)
- Plan 1 design rationale: see CLAUDE.md §8 + commits `a54a06f2`, `bc11660b` (off-tree planning artifacts)
- Robustness audit: `.claude/review-robustesse-deploy.md` §B (WDT + virtual RTC)
- ConfigMode cascade: `core/configuration/config_store.hpp::get_config_mode()`
