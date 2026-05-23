# 20 — Rate Limiter (RLP01–RLP03)

A **rolling-window TX cap** to bound battery usage in edge scenarios where the device would otherwise burst more often than the deployment budget allows. Off by default — opt-in only.

> **Added in**: Plan 1, commit `a54a06f2` (2026-05).
> **Source**: [`core/services/rate_limiter.cpp/hpp`](../../core/services/rate_limiter.cpp).

---

## 1. Motivation

LinKit v4 already has several TX-cadence mechanisms:

- `ARGOS_TX_REPETITION` (LEGACY, DUTY_CYCLE) — inter-TX interval per mode
- `MIN_SURFACE_CYCLE_INTERVAL_S` — minimum between surface cycles
- `SURFACING_BURST_INITIAL_INTERVAL / STEP / MAX` — Doppler burst spacing
- COOLDOWN_TRIGGER_MODE — when to arm cooldown after a cycle

These are **per-event** or **per-cycle**. None enforces a **total budget over time** — a device that detects 50 surfaces in 12 hours could fire 50 cycles regardless of any per-cycle setting. The Rate Limiter caps that.

Use cases:

- **Predictable battery budget**: cap at e.g. 10 TX/hour → known max current draw
- **CLS contract compliance**: Argos contracts often specify max messages/day per device
- **Storm scenarios**: floating debris with the tracker bouncing surface/UW dozens of times can otherwise produce sustained TX bursts

The rate limiter is **always applied** when enabled — including the first ping of a SURFACING_BURST. This is the **single Plan 1 exception to priority #3** (first-TX-fast): when battery (priority 2) and first-TX-fast conflict, battery wins. Documented in [CLAUDE.md §5](../CLAUDE.md).

---

## 2. Mechanism

### 2.1 Sliding window

A ring buffer in `.noinit` RAM stores the timestamps of recent TXes:

```cpp
struct RateLimiterNoinit {
    std::time_t ring[MAX_CAP];     // up to 32 timestamps (compile-time bound)
    uint16_t    count;             // current entries
    uint16_t    head;              // next write index
    uint16_t    crc;               // CRC16 over the above
};
```

`MAX_CAP = 32` is the hard upper bound on `RATE_LIMIT_MAX_TX`. Sets the noinit footprint (~200 bytes).

### 2.2 Per-TX bookkeeping

`RateLimiter::record_tx(now)` is called at every Argos TX (just before send). When enabled:
- Push `now` to ring
- Compute CRC, save struct
- Persist to `.noinit` (survives WDT reset, lost on power-off)

When disabled (`RATE_LIMIT_EN=0`), this is a no-op.

### 2.3 Gate check

`RateLimiter::is_blocked(now, &reschedule_in_s)` is consulted at the top of `ArgosTxService::service_next_schedule_in_ms`. Returns true if:
- `RATE_LIMIT_EN = true`
- Count of timestamps in the window `[now - RATE_LIMIT_WINDOW_S, now]` >= `RATE_LIMIT_MAX_TX`

When blocked, `reschedule_in_s` is set to the time until the oldest in-window TX falls out — i.e. the soonest moment one TX slot becomes free. The Argos service reschedules itself for that time.

### 2.4 RTC robustness

The rate limiter works with the **virtual RTC fallback** ([Time-based Defenses](18-‐-Time-based-Defenses-and-RTC-Strategy.md#22-virtual-rtc-fallback)) because it uses **relative-time deltas only** (`now - ring[i]`).

On real-RTC sync (transition virtual → real epoch), `reset_for_rtc_sync()` clears the ring — otherwise the old virtual-time timestamps (~uptime seconds) would appear billions of seconds in the past after the jump to real UTC, breaking the windowed math harmlessly but spamming WARN logs.

---

## 3. Parameters

| Key | Name | Encoding | Default | Range | Meaning |
|-----|------|----------|---------|-------|---------|
| **RLP01** | `RATE_LIMIT_EN` | BOOL | `false` | 0/1 | Master enable. When false, the rate limiter is a no-op. |
| **RLP02** | `RATE_LIMIT_WINDOW_S` | UINT | 3600 | 60–86400 | Sliding window duration in seconds. |
| **RLP03** | `RATE_LIMIT_MAX_TX` | UINT | 10 | 1–32 | Max TX allowed in a rolling window. Capped at `MAX_CAP=32`. |

### Example configurations

- **Default (10 TX/h)**: `RLP01=1, RLP02=3600, RLP03=10` — typical Argos contract floor
- **Hourly burst floor (30/h)**: `RLP02=3600, RLP03=30` — higher-budget deployment
- **Daily cap (100/day)**: `RLP02=86400, RLP03=32` — ⚠️ note MAX_CAP=32, can't go higher without firmware change
- **Off (default)**: `RLP01=0` — relies on per-cycle cadence only

---

## 4. Interaction with other gates

### 4.1 With COOLDOWN

Rate limiter and cooldown are **independent and stacked**. Both must pass for a TX to fire.

```
service_next_schedule_in_ms():
    if (is_in_cooldown(now)) return SCHEDULE_DISABLED
    if (RateLimiter::is_blocked(now, ...)) return time_until_slot_free * 1000
    ... (normal scheduling)
```

A device in cooldown that exits cooldown into a rate-limited state will still wait for the rate limiter.

### 4.2 With HAULED-Mode

When `HAULED-Mode` engages ([21 — HAULED](21-‐-HAULED-Mode-Auto-detection.md)), the `HAULED_ARGOS_MODE` override applies but the rate limiter **stays active** — TXes still count toward the rolling cap. The HAULED override is about mode + TR_NOM, not about bypassing the limiter.

### 4.3 With SURFACING_BURST

The most important interaction. **The rate limiter applies to every Argos TX, including the immediate Doppler #1 at surface detection**.

If a device exits cooldown and the rate-limiter is blocking, the surface event is **lost as a "passive surfacing"** (counted via `ServiceManager::notify_passive_surfacing()`) and no TX fires. The next surface event will retry.

This is the intentional trade-off: battery preservation > opportunistic first-TX latency.

---

## 5. State persistence behavior

| Event | Ring buffer behavior |
|-------|---------------------|
| Normal TX | Push timestamp |
| Disable rate limiter (RLP01=0 mid-deploy) | Ring kept, no new writes; queries return false |
| Re-enable | Ring resumes counting from where it was |
| WDT reset | Survives via `.noinit` + CRC16 validation |
| Power-off (storage mode) | Lost; cold boot starts with empty ring |
| RTC virtual → real transition | Ring cleared (`reset_for_rtc_sync()`) |
| CRC mismatch at boot | Ring zero'd |
| All ring entries `> now` at restore | Cleared (likely real → virtual rollback during dev) |

---

## 6. Debugging

`m_diag` counters exposed via STATR or logs:

- `RateLimiter::s_noinit.count` — current entries in ring
- `passive_count` — surface events lost to rate-limit gate

If `passive_count` > 0 in field data: the device is configured tighter than the actual surface frequency. Either increase `RATE_LIMIT_MAX_TX` or reconsider the deployment plan.

If `passive_count = 0` after a month with `RATE_LIMIT_EN=1`: the limit isn't biting → maybe over-conservative; relax for V4.2+ deployments.

---

## 7. Test coverage

- Unit tests: see `tests/src/...` (search for `RateLimiter` and `RLP01`)
- TurtleSimulation includes scenarios with high surfacing frequency to validate the cap

All Plan 1 tests pass at the latest commit (verified 2026-05).

---

## 8. Future direction (Plan 2 — DEFERRED)

The rate limiter is **prerequisite infrastructure** for the future Phase Sequencer (Plan 2 stub). Per-phase TX caps will sit on top of the rolling rate limiter — whichever is more restrictive applies. See `.claude/plan-2-sequencer.md` for the deferred design.

---

## 9. References

- Source: [`core/services/rate_limiter.cpp/hpp`](../../core/services/rate_limiter.cpp)
- Plan 1 design rationale: see CLAUDE.md §8 + commits `a54a06f2`, `bc11660b` (off-tree planning artifacts)
- Robustness audit: `.claude/review-robustesse-deploy.md`