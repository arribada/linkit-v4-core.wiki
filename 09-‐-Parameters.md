This page describes every configurable parameter in detail: what it controls, how it affects device behavior, and recommended values for common deployment scenarios.

Parameters are read/written via the DTE protocol using 5-character keys (see [DTE Commands](https://github.com/arribada/linkit-v4-core/wiki/06-%E2%80%90-DTE-commands)). Default values can be overridden at deployment time using DTE configuration templates.

## Ready-made templates

Six commented profiles live in `template_conf/` in the repository, one per
deployment we run: turtle in Doppler / GNSS / CloudLocate, drifting buoy,
fixed station, and the RSPB Cyprus boat. Each documents *what would silence
the beacon* rather than only what the settings do. Validate any edit with:

```bash
python3 tools/check_template_conf.py template_conf/your_file.cfg
```

The checker reads the firmware parameter table directly, so it also catches
the two mistakes this page cannot prevent by being read: a **coded** parameter
given its value instead of its code (`ARP16=16` is refused; the code for a
16-deep pile is `10`), and a permitted set narrower than the decoder
(`HAULED_ARGOS_MODE` accepts 0-4, not 5).

---

## ⚠️ Legacy / Renamed parameters

Older firmware versions and some GUI/template files still reference parameters
that have been renamed or removed. The current firmware **rejects** these
legacy keys; provisioning tools should map them to the active equivalents.

| Legacy key (DTE rejected) | Active replacement | Notes |
|---------------------------|--------------------|-------|
| `GNSS_NBLASTFIX_TOSEND` | `ARGOS_DEPTH_PILE` (ARP16) | Same semantics: number of latest GPS fixes packed per TX. Used by both Argos and LoRa stacks. |
| `LB_GNSS_NBLASTFIX_TOSEND` | `LB_ARGOS_DEPTH_PILE` (LBP08) | Low-battery variant. |
| `LAST_FULL_CHARGE_DATE` (POT05) | *(removed)* | No reliable hardware "charge complete" signal on this platform. Slot reserved for future use. |

---

## Deployment configuration rules

⚠️ Hard rules learned from field incidents — violating any of these bricks, silences, or drains a deployed device:

| Rule | Why |
|------|-----|
| **`SHUTDOWN_NTIME_SAT` (PWP05) is RSPB-only, and now enforced** | Since 2026-08 PWP05 and LBP14 are declared `HAS_BOARD_RSPB`: off RSPB they are **absent from PARMR** and **refused by PARMW** (`$N;PARMW#005;PWP05`). "Session" means one duty cycle only where the TPL5111 cuts power at its end and the counter restarts at the next boot. On a permanently powered board `m_session_tx_count` resets only in `service_init`, so the parameter could only act as a **lifetime** cap — at TR_NOM=60 s a budget of 100 kills the beacon 100 minutes in. |
| **RSPB: set `SHUTDOWN_TIMER` (PWP01) > 0** (recommended 600) | The TPL5111 only *wakes* the board; power stays on until the firmware pulses `MCU_DONE`. A stuck session (GPS stall, wedged bus) with PWP01=0 never powers down → battery death. |
| **RSPB: `NTRY_PER_MESSAGE` (ARP19) = 0 recommended** | A finite N *below* `SHUTDOWN_NTIME_SAT` (e.g. 3 < 5) makes the depth pile go inert before the TX-count powerdown fires — the session then idles until `SHUTDOWN_TIMER`. 0 = replay until the NTIME_SAT powerdown. If a finite N is needed, keep N ≥ SHUTDOWN_NTIME_SAT. |
| **DUTY_CYCLE mode: avoid `DUTY_CYCLE` (ARP18) = 0x000000** | An all-zero hour mask is **not** "no hour enabled": the firmware treats it as "no restriction", logs an ERROR naming ARP18 and transmits on the nominal period (`TR_NOM`) around the clock (`ArgosTxScheduler::schedule_periodic`). A beacon that transmits at all hours drains the battery much faster than the intended window, so always set at least one hour. See [Satellite Communication, mode 3](11-%E2%80%90-Satellite-Communication). |
| **DOPPLER mode: never `SURFACING_BURST_MAX_MSG` (ARP43) = 0** | ARP43 also bounds the Doppler sequence in DOPPLER mode; 0 = unlimited → continuous Doppler TX until the battery dies. |
| **`ARGOS_RX_EN` (ARP32) now does something** | Kineis AOP downlink reception is **implemented** since the PREPASS v4.0 integration (2026-08). It only runs in `ARGOS_MODE=PASS_PREDICTION`, never during certification, and **never on low battery** — a receive window costs up to `ARGOS_RX_MAX_WINDOW` (15 min) of receiver power. Uploading AOP by `PASPW` still works and stays the fastest way to seed a tag. |
| **BLIND on: size airtime budgets ×retx_nb** | With `ARGOS_BLIND_EN=1` every logical TX airs `ARGOS_BLIND_RETX_NB` copies, and `SHUTDOWN_NTIME_SAT` + the rolling rate limiter count **all copies**. See [BLIND MAC Profile](#blind-mac-profile-module-owned-retransmission). |
| **`DUTY_CYCLE` mode: the factory default mask is `0x000000`** | Selecting `ARGOS_MODE=DUTY_CYCLE` (ARP01=3) without also setting ARP18 does not silence the tag: since 2026-08 the scheduler logs an ERROR (`duty-cycle mask is 0 ...`) and falls back to all 24 hours on the nominal period, so the tag transmits more often than the hour window you meant. Same for LBP05 in low-battery mode. |
| **`RATE_LIMIT_WINDOW_S` (RLP02) above ~49.7 days** | The reschedule delay is computed in 32-bit milliseconds. Windows over 4294967 s used to wrap and turn a very long wait into a near-immediate one — the inverse of the limiter's purpose. Now clamped, but there is no sane reason to configure a window that long. |
| **`ZONE_TYPE` (ZOP01) has exactly one valid value: 1 (CIRCLE)** | `decode_zone_type()` throws on anything else. The parameter table used to advertise 0 as permitted too, which offered a zone type that does not exist. |
| **Keep `LB_THRESHOLD` (LBP02) > `LB_CRITICAL_THRESH` (LBP12)** | Both are SOC percentages accepting 0..100 *independently*, and nothing in the parameter table catches an inverted pair. The asynchronous shutdown (`BatteryMonitorEventVoltageCritical` → `BatteryCriticalState`) is **not** gated and still fires at LBP12 — what you lose is the **pre-transmission** guard in `ArgosTxService`/`LoRaTxService`, which is nested inside `if (is_lb)` and refuses to start a high-current TX on an already-critical battery. With LBP02 ≤ LBP12 that guard never runs. The firmware warns at boot and on every `PARMW` (`system.log`); it does not block the write. |
| **MOORED on: arm the accelerometer BEFORE `MRP00`** | `AXP03` (wake threshold) defaults to **0.0**, and `AXLSensorService::sensor_init()` installs the wake-on-motion handler only when threshold *and* duration are non-zero with `AXP01=1`. Enable `MRP00` without that (or without `GNP26=1`) and the tracker has no sentinel: the only way out of the slow moored cadence is the next scheduled fix, i.e. up to `MRP05` blind — an hour or more of a boat under way going unreported. See [Configuring moored mode](#configuring-moored-mode). |
| **MOORED on: never `MOORED_AXL_HOLDOFF_S` (MRP04) = 0 on the water** | Swell trips the accelerometer; every trip drives an exit plus an immediate GNSS acquisition via GNP26, then a re-entry. With no hold-off that loop runs continuously and cancels the entire saving. 0 is a bench-only value. |
| **MOORED on: base params are the UNDER-WAY cadence** | `ARP05`/`ARP11` are what the tracker uses when moving; `MRP06`/`MRP05` replace them only while moored. Writing the slow values into the base params gives the exact inverse of the intended behaviour, with no error anywhere. |
| **Re-provision after flashing across a config-version bump** | The device keeps only `ARGOS_DECID`/`ARGOS_HEXID` and factory-resets everything else — see [Firmware upgrade note](#firmware-upgrade-note-config-versions-0x1f--0x20). **Never OTA-update deployed animals across a bump.** |

---

## Pushing a configuration in several batches

You do not have to send a whole configuration in one `PARMW`. A large set can be
split across several commands, and the device may be reset between them — this is
what `pylinkit_cli config push` does on a big file.

It is safe by design, and pinned by a regression test
(`PARMW_BatchedWritesDoNotClobberEachOther` in `tests/src/dte_handler_test.cpp`):

- `PARMW` writes **only** the keys it was handed into the in-RAM table. It never
  clears anything else.
- `serialize_config()` always writes the **complete** table to `config.dat`, so
  a save after batch 3 still carries what batches 1 and 2 set.
- A key the firmware does not know is skipped, logged, and returned in the `$N;`
  response — it does not abort the rest of the batch, and it does not reset
  anything.

The only thing that loses a value is a **config version bump**, which is a
different mechanism entirely — see
[Firmware upgrade note](#firmware-upgrade-note-config-versions-0x1f--0x20).

---

# Identity & Device Info

These parameters identify the device and its Argos credentials.

| Key | Name | Type | Default | Description |
|-----|------|------|---------|-------------|
| IDP12 | ARGOS_DECID | UINT | 0 | **Argos decimal platform ID.** Assigned by CLS when registering the device on the Argos system. Must match the Argos account. Without a valid ID, transmitted messages will not be processed by the Argos ground segment. |
| IDT06 | ARGOS_HEXID | HEX | 0 | **Argos hexadecimal platform ID.** The hex representation of the Argos ID, embedded in every transmitted packet header. Set automatically when writing ARGOS_DECID on SMD builds. |
| IDP11 | PROFILE_NAME | TEXT | "FACTORY" | **Human-readable deployment profile name.** Used to identify which configuration is loaded on the device (e.g., "RSPB_MORTALITY_V1", "TURTLE_UW_V2"). No functional effect, purely organizational. Max 128 characters. |
| IDP13 | ARGOS_SECKEY | TEXT | "" | **A+ security key** (SMD builds only). 128-bit AES key used for KMAC authentication in A+ protocol. Set via `PARMW`; auto-written to SMD hardware at next boot (dirty-flag mechanism). Triggers KMAC profile reload. To verify what's actually programmed in the SMD or force a re-write, use [SATVF](06-‐-DTE-commands.md#satvf----communications-credentials-verify). |
| IDP14 | ARGOS_RADIOCONF | TEXT | "" | **Master radio configuration.** TX power and frequency calibration data. Used when adaptive modulation is OFF. When adaptive modulation is ON, per-modulation RCONFs (ARP51/52/53) are used instead and this value is **not written** to the SMD at boot. |

**Read-only identity:**

| Key | Name | Description |
|-----|------|-------------|
| IDT02 | DEVICE_MODEL | Board name (e.g., "LinkIt V4", "RSPB") |
| IDT03 | FW_APP_VERSION | Firmware version string (e.g., "v4.0.1-abc1234") |
| IDT04 | HW_VERSION | Hardware version from BSP (e.g., "LINKIT V4 V1.0") |
| IDT10 | DEVICE_DECID | Unique device ID derived from nRF52840 hardware identifier |

---

# Argos Satellite TX

These parameters control how and when the device transmits to Argos satellites.

## Operating Mode

| Key | Name | Values | Description |
|-----|------|--------|-------------|
| ARP01 | ARGOS_MODE | OFF=0, PP=1, LEGACY=2, DUTY=3, DOPPLER=4, SURFACING_BURST=5 | **Argos transmission mode.** Determines how the device schedules satellite transmissions. **PASS_PREDICTION (1)**: Uses AOP satellite pass data to transmit only when a satellite is overhead — most power-efficient but requires valid AOP data. **LEGACY (2)**: Transmits at fixed intervals regardless of satellite positions — simple but wastes power on transmissions with no satellite overhead. **DUTY_CYCLE (3)**: Transmits during configurable time windows (24-bit mask, one bit per hour). **DOPPLER (4)**: Minimal 3-byte packets for Doppler-based positioning — no GPS data, satellites estimate position from frequency shift. Used in low battery mode. **SURFACING_BURST (5)**: Doppler burst on surface detection, then GNSS TX when fix available. See [Underwater & Behavioral Modes](13-%E2%80%90-Underwater-and-Behavioral-Modes) and [Argos TX Modes](11-%E2%80%90-Satellite-Communication). |

## Transmission Timing

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| ARP05 | TR_NOM | 30-1200s | **60** | **Nominal TX repetition period.** Time in seconds between consecutive satellite transmissions. Lower = more messages but higher power consumption. Argos requires minimum 30s between TX. For RSPB with SHUTDOWN_NTIME_SAT=3 and TR_NOM=60: 3 messages over ~3 minutes per session. |
| ARP19 | NTRY_PER_MESSAGE | 0-86400 | 0 | **TX repetitions per message.** Number of times each depth-pile entry (position/sensor message) is transmitted, one TX slot per repetition. In LEGACY/DUTY_CYCLE/PASS_PREDICTION: N>0 = exactly N transmissions (N sweeps of the depth pile) then the entry goes inert; **0 = unlimited replay** — the pile keeps cycling (A→B→C→A…) until newer fixes evict the entries. In SURFACING_BURST: 0 = transmit once per fix. Typical: 3-6 to bound airtime and power. |
| ARP35 | ARGOS_TCXO_WARMUP_TIME | 0-30s | 5 | **TCXO warmup time before TX.** Written to the SMD (SPI or `AT+TCXO_WU`, in ms) at every SMD power-on (RAM-only register on the SMD, not persisted in flash). Set to 0 for the first TX of each SMD power-on when the nRF die temperature is at least 5 °C, and for the first TX after a dive event (underwater detection), then restored to this value for the following TX. 5s is safe for most conditions. |
| ARP30 | ARGOS_TIME_SYNC_BURST_EN | BOOL | true | **Time-synchronized burst mode.** When enabled, the device aligns TX to Argos time slots for better satellite detection probability. Should be enabled for production deployments. |
| ARP31 | ARGOS_TX_JITTER_EN | BOOL | true | **TX jitter.** Adds small random timing offset to prevent collisions when multiple devices transmit simultaneously. Should be enabled when deploying multiple trackers. |

## Data Packing

| Key | Name | Values | Default | Description |
|-----|------|--------|---------|-------------|
| ARP16 | ARGOS_DEPTH_PILE | codes 1,2,3,4,8,9,10,11,12 -> depths 1,2,3,4,8,12,16,20,24 | 16 (code 10; UW: 1) | **The DTE value is a CODE, not the depth.** Codes 1-4 and 8 equal their depth, but 9=12, 10=16, 11=20, 12=24. Writing `ARP16=16` is refused (16 is not a code); a 16-deep pile is `ARP16=10`. **Depth pile — number of GPS fixes per message AND in-RAM cap.** Controls how many GPS positions are packed into a single Argos/LoRa packet. **Since v4.x it also bounds the effective in-RAM capacity of the pile** (previously hardcoded to 24): when the pile is full and a new fix arrives, the oldest entry is evicted via FIFO `pop_front()` *even if its retry burst is not finished*. This favors fresh data over stale retries — a deliberate trade-off for short turtle surfacings. **1**: Send only the latest fix (used with frequent TX). **16-24**: Accumulate many fixes before sending (pass-prediction history). UW model defaults to 1 because surface time is limited. |
| ARP11 | DLOC_ARG_NOM | AQPERIOD | 600 (SB: 3600) | **GNSS acquisition period.** GUI sends the **index** (0-15), firmware stores seconds. See BaseDeltaTimeLoc table below. |

### BaseDeltaTimeLoc — AQPERIOD index ↔ seconds (ARP11, ARP12, ZOP14)

| Index | Seconds | Label | Index | Seconds | Label |
|-------|---------|-------|-------|---------|-------|
| 0 | 0 | Disabled | 8 | 21600 | 6 hours |
| 1 | 600 | 10 min | 9 | 43200 | 12 hours |
| 2 | 900 | 15 min | 10 | 86400 | 24 hours |
| 3 | 1800 | 30 min | 11 | 60 | 1 min |
| 4 | 3600 | 1 hour | 12 | 120 | 2 min |
| 5 | 7200 | 2 hours | 13 | 300 | 5 min |
| 6 | 10800 | 3 hours | 14 | 1200 | 20 min |
| 7 | 14400 | 4 hours | 15 | 2700 | 45 min |

**Breaking v4.0.5:** Codes 6-10 remapped (old: 6=6h, 7=12h, 8=24h → new: 6=3h, 7=4h, 8=6h, 9=12h, 10=24h). Codes 11-15 are new. GUI must sort by duration for display, not by index.

## Duty Cycle

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| ARP18 | DUTY_CYCLE | 0-16777215 | 0 | **24-bit duty cycle mask** (one bit per UTC hour, **bit 23 = hour 0 (midnight UTC), bit 0 = hour 23**: the hour `h` is tested with `mask & (0x800000 >> h)`). Only used when ARGOS_MODE=DUTY_CYCLE. Each set bit enables TX during that hour. Example: `0x0F0F0F` = TX during hours 4-7, 12-15, 20-23 UTC; `0xFF0000` = hours 0-7; `0x000001` = hour 23 only. On the DTE wire the value is a **decimal** integer (`0x0F0F0F` is sent as `986895`). An all-zero mask (the default) is treated by the firmware as "all 24 hours" and logged as an error, so set at least one hour. |

### BLIND vs the self-paced modes

Two Argos modes pace their own repetitions on the nRF, so handing the module a
second burst has to be reasoned about rather than allowed by default.

**`SURFACING_BURST` — BLIND is refused, always.** The mode runs a progressive
Doppler cascade *and* a GNSS phase, both nRF-paced. A module-owned burst on top
puts every message on air twice: double the satellite budget, and a beacon
talking over itself. There is no configuration that makes this work; the pairing
is rejected outright.

**`DOPPLER` — BLIND is the operator's choice, under one condition.** The module
cannot repeat faster than **60 s**. The Doppler sequence spaces its messages by
`SURFACING_BURST_INIT_S` and grows by `SURFACING_BURST_STEP_S` until it settles
at `SURFACING_BURST_MAX_S`. So:

| `SURFACING_BURST_MAX_S` | Result |
|---|---|
| **< 60 s** | BLIND **refused**. The module would still be repeating the previous message when the nRF schedules the next. |
| **≥ 60 s** | BLIND **active**, and its period is set to `SURFACING_BURST_MAX_S` — **not** `ARGOS_BLIND_RETX_PERIOD_S` (ARP46). Aligning the two is what makes them coherent. |

Set `ARGOS_BLIND_EN = 1` with a tighter sequence and you get BASIC MAC, not an
error at push time. The device says which of the three happened, once, at
service start:

```
ArgosTxService: BLIND requested but REFUSED in SURFACING_BURST — ...
ArgosTxService: BLIND requested but REFUSED in DOPPLER — the sequence settles at
                SURFACING_BURST_MAX_S=30 s, below the 60 s the module needs ...
ArgosTxService: BLIND active — retx_nb=4 period=90 s (aligned on
                SURFACING_BURST_MAX_S, not ARGOS_BLIND_RETX_PERIOD_S)
```

## BLIND MAC Profile (module-owned retransmission)

Kineis KMAC **BLIND** profile (2026-07, config version 0x20): the satellite module itself retransmits each message `ARGOS_BLIND_RETX_NB` times, `ARGOS_BLIND_RETX_PERIOD_S` seconds apart, and reports a single `+TX` at the end of the whole burst. The nRF keeps pacing the *sequences* (`NTRY_PER_MESSAGE` = number of blind sequences per entry, `TR_NOM` = interval between sequences); the module owns the *copies within a burst*. Supported on KIM2 (`AT+KMAC=2`) and SMD (KMAC profile 2, UART and SPI transports); if the module firmware rejects the BLIND profile, the driver logs a warning and falls back to BASIC (single TX per command).

| Key | Name | Type | Range | Default | Description |
|-----|------|------|-------|---------|-------------|
| ARP44 | ARGOS_BLIND_EN | BOOL | 0/1 | false | **Enable the BLIND MAC profile.** false = BASIC (nRF-paced single TX). Global: applies to NORMAL/LB/Zone/HAULED alike. **Refused in SURFACING_BURST** — never available there. **Allowed in DOPPLER only if `SURFACING_BURST_MAX_S` ≥ 60 s**, and the module's period is then taken from the sequence, not from ARP46. See [BLIND vs the self-paced modes](#blind-vs-the-self-paced-modes). |
| ARP45 | ARGOS_BLIND_RETX_NB | UINT | 1-127 | 4 | **Module retransmissions per blind burst.** Clamped to 1..127 in the drivers (int8 on the module side). |
| ARP46 | ARGOS_BLIND_RETX_PERIOD_S | UINT | 60-65535 | 60 | **Seconds between the module's retransmissions** within a burst (module minimum 60 s). Distinct from TR_NOM, which spaces the blind *sequences*. **Ignored in DOPPLER**, where the period is aligned on `SURFACING_BURST_MAX_S` instead — see below. |

**Airtime accounting.** Every completed blind burst counts as `ARGOS_BLIND_RETX_NB` transmissions against `SHUTDOWN_NTIME_SAT` (PWP05) and the [rolling TX rate limiter](#rolling-tx-rate-limiter-plan-1-step-2) — those budgets bound *actual airtime*, not logical TX commands. Example: PWP05=12 with ARP45=4 powers down after **3** blind bursts. Size the budgets ×retx_nb.

**Burst duration.** Keep `ARP45 × ARP46` under 2 hours: the TX service extends its safety timeout by the burst duration, capped at 2 h — a longer burst would be cancelled mid-flight.

See [11 — Satellite Communication → BLIND MAC profile](11-%E2%80%90-Satellite-Communication#blind-mac-profile-module-owned-retransmission) for the behavior details.

## Firmware upgrade note (config versions 0x1F / 0x20)

Current config version: **0x20** (`0x1c07e800 | 0x20`, `config_store.hpp`).

- **0x1F** (2026-07): ARP36/ARP37 (`ARGOS_TX_NO_FIX_POLICY` / `ARGOS_LAST_KNOWN_MAX_AGE_S`) removed from the serialized config set — slots 223/224 back to reserved. (Required: the June builds serialized ARP36/37 *without* a version bump, so sequential deserialization could silently misalign every param after slot 222 on a cross-generation upgrade.)
- **0x20** (2026-07): added the BLIND MAC profile params `ARGOS_BLIND_EN`/`ARGOS_BLIND_RETX_NB`/`ARGOS_BLIND_RETX_PERIOD_S` (ARP44/45/46, slots 243-245).
- **0x20 kept** (2026-08) for slots 246-252 (orthogonal prepass + statuses) and again for slots 253-262 (moored mode, `MRP00`..`MRP08` + `MRT01`).

### When to bump, and when not to

| Change | Bump? |
|---|---|
| Parameters **appended at the end** of the table | **No.** Records are fixed-size and key-checked. Re-reading an older `config.dat` simply hits EOF on the new entries; `deserialize_config_entry()` returns false, the loop applies each default and **continues**, then rewrites the file. Every existing value is preserved. |
| An existing slot **removed or moved** | **Yes, mandatory.** Sequential deserialization would misalign and silently corrupt every parameter after it — this is exactly what ARP36/37 did in 2026-06. |
| A parameter's **type (variant index) changed** | **Yes.** The variant-index check resets that one param, but a size/type change in the middle of the file is a moved slot in disguise. |

**Consequence of an actual bump:** on first boot the device keeps **only**
`ARGOS_DECID`/`ARGOS_HEXID` and **resets every other parameter to factory
defaults**. Full **re-provisioning over BLE is required after flashing**.
**Never OTA-update deployed animals across a bump** — they would come back up on
factory parameters with no way to re-provision them in the field.

> ⚠️ **LoRa deployments: the recovery list does not cover you.** The two params
> preserved across a bump are the *Argos* identifiers. `LORA_DEVEUI`,
> `LORA_APPKEY`, `LORA_DEVADDR`, `LORA_APPSKEY` and `LORA_NWKSKEY` (LRP01-LRP06)
> are **not** in that list, so a bump wipes the LoRaWAN credentials and the
> device never rejoins the network — silently, with no error anywhere. This is
> the main reason the "append without bumping" rule above is a rule and not a
> preference. Extending `deserialize_config()`'s protected set to those five
> keys would make a future genuine bump survivable; until then, treat any bump
> on a deployed LoRa fleet as a full re-provisioning operation.

## No-Fix Behavior

v3 behavior (no parameter): in LEGACY / DUTY_CYCLE / PASS_PREDICTION, a no-fix GPS cycle caches a `NO_FIX` heartbeat entry, transmitted as a `0xFF`-position packet ("alive" signal + `delta_time_loc` grid filler). Repetitions (heartbeats included) are governed by `NTRY_PER_MESSAGE` (ARP19). *(The former `ARGOS_TX_NO_FIX_POLICY`/ARP36 and `ARGOS_LAST_KNOWN_MAX_AGE_S`/ARP37 params existed only 2026-06 → 2026-07 and were removed; slots 223/224 are reserved.)* See [Satellite Communication → No-fix behavior](11-%E2%80%90-Satellite-Communication#no-fix-behavior-v3-heartbeat).

---

# Argos Satellite RX

The device can receive downlink data from Argos satellites to update orbital prediction data (AOP).

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| ARP32 | ARGOS_RX_EN | BOOL | true | **Enable Kineis AOP downlink reception.** Implemented since 2026-08 (PREPASS v4.0 integration): the tag opens a receive window on a predicted satellite pass and decodes allcast AOP / constellation-status messages to refresh its own orbital table. Gated three ways — `ARGOS_MODE` must be `PASS_PREDICTION`, certification must be off, and **low battery disables it outright** (a window costs up to 15 min of receiver power, and the LB profile exists to do less). `PASPW` upload remains available and is still the fastest way to seed a new tag. |
| ARP33 | ARGOS_RX_MAX_WINDOW | 1-MAX | 900 | **Maximum RX window duration (seconds).** How long the device listens for a satellite downlink after TX. 900s = 15 minutes. Longer windows increase AOP update probability but consume more power. |
| ARP34 | ARGOS_RX_AOP_UPDATE_PERIOD | 0-MAX | 90 | **Minimum time between AOP updates (seconds).** Prevents redundant AOP processing if multiple downlinks are received in quick succession. |

**Read-only telemetry:**

| Key | Name | Description |
|-----|------|-------------|
| ART01 | LAST_TX | Timestamp of last successful transmission |
| ART02 | TX_COUNTER | Total number of transmissions since last reset |
| ART03 | ARGOS_AOP_DATE | Date of the loaded AOP bulletin (pass prediction data) |
| ART10 | ARGOS_RX_COUNTER | Number of successful RX receptions |
| ART11 | ARGOS_RX_TIME | Total time spent in RX mode (seconds) |

---

# GNSS (GPS)

These parameters control the u-blox M10Q GNSS module: when it runs, how it filters fixes, and how it interacts with underwater detection.

## Core Settings

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| GNP01 | GNSS_EN | BOOL | true | **Enable GNSS module.** When disabled, no GPS fixes are acquired. The device can still transmit Doppler-only packets (ARGOS_MODE=DOPPLER). |
| GNP04 | GNSS_NTRY | 0-255 | **Acquisition attempts before backing off.** 0 = no limit. |
| GNP05 | GNSS_ACQ_TIMEOUT | 10-600s | 120 (UW: 240) | **Warm/hot start acquisition timeout.** Maximum time the GNSS module runs when it has recent ephemeris data (warm start). If no valid fix within this time, GNSS powers off. UW model uses longer timeout (240s) because surface windows are precious. For RSPB: reduce to 90s to save battery on failed fixes. |
| GNP09 | GNSS_COLD_ACQ_TIMEOUT | 10-600s | 530 | **Cold start acquisition timeout.** Maximum time for first fix after power-on or when no almanac/ephemeris is available. Cold starts can take 1-10 minutes depending on sky visibility. For RSPB: reduce to 180s (3 min) as a battery-saving tradeoff. |
| GNP10 | GNSS_FIX_MODE | 2D=1, 3D=2, AUTO=3 | AUTO | **Fix mode.** AUTO lets the receiver choose 2D or 3D based on satellite geometry. 3D requires 4+ satellites but provides altitude. 2D works with 3 satellites but assumes fixed altitude. |
| GNP11 | GNSS_DYN_MODEL | 0-10 | PORTABLE (0) | **u-blox dynamic model.** Tells the GNSS receiver what kind of motion to expect, improving fix quality. **0 (PORTABLE)**: General use. **6 (AIRBORNE_1G)**: For birds — accepts high-speed, low-acceleration motion. **7 (AIRBORNE_2G)**: High-dynamics flight. Wrong model can prevent lock (e.g., PORTABLE rejects bird-speed motion). |

## Fix Filtering

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| GNP02 | GNSS_HDOPFILT_EN | BOOL | true | **Enable HDOP filter.** Reject fixes with poor geometric dilution of precision. |
| GNP03 | GNSS_HDOPFILT_THR | 2-15 | 2 | **HDOP filter threshold.** Fixes with HDOP > this value are rejected. Lower = stricter. 2 is very strict (requires good satellite geometry). |
| GNP20 | GNSS_HACCFILT_EN | BOOL | true | **Enable horizontal accuracy filter.** Reject fixes with estimated accuracy worse than threshold. |
| GNP21 | GNSS_HACCFILT_THR | 0-100000 | 5m | **Horizontal accuracy threshold (metres).** Fixes with hAcc above this are rejected. 5 m is strict; for RSPB relax to 10 m for faster fixes (shorter TTFF = less battery). The 100000 m ceiling is not cosmetic: the receiver compares in millimetres, and before 2026-08 the parameter was unbounded, so 4294968 wrapped to 704 mm effective and every real fix was silently discarded. |
| GNP22 | GNSS_MIN_NUM_FIXES | 1-MAX | 1 | **Consecutive valid fixes required.** Number of successive fixes passing all filters before accepting. Higher = more reliable but longer acquisition. 1 is sufficient for most deployments. |

## Triggers & Scheduling

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| GNP25 | GNSS_TRIGGER_ON_SURFACED | true | **Trigger GNSS when animal surfaces.** When the UW detector confirms surface state, immediately start GNSS acquisition. Essential for marine trackers — maximizes the chance of getting a fix during limited surface time. |
| GNP26 | GNSS_TRIGGER_ON_AXL_WAKEUP | false | **Trigger GNSS on accelerometer wakeup.** Start GNSS when the BMA400 detects motion. Useful for stationary deployments (e.g., nests) where the animal may not move for hours. |
| GNP28 | GNSS_TRIGGER_COLD_START_ON_SURFACED | false | **Force cold start on surfacing.** Discard cached data and do a full cold start when surfacing. Useful if the device has been underwater for so long that ephemeris is stale. |
| GNP23 | GNSS_COLD_START_RETRY_PERIOD | 1-MAX | 60s | **Cold start retry interval.** After a failed cold start, wait this many seconds before trying again. Prevents continuous GNSS drain after repeated failures. |
| GNP54 | GNSS_COLD_START_AFTER_NTRY | 0-255 | 0 (off) | **Auto cold start after N consecutive failed sessions.** 0 = disabled (no behavior change). N > 0: after N consecutive GNSS sessions with no fix (no PVT *and* no CloudLocate, counted across surfaces), the next acquisition does a TRUE cold start (BBR wipe) with the cold timeout — recovers a receiver stuck on stale/corrupt assistance without touching healthy tags. Suggested: 5. A deep-diving turtle may not give enough continuous sky to complete the cold start — this is a safety net, not a substitute for valid AssistNow/ANO. Prefer this over GNP28 for routine recovery. |
| GNP30 | GNSS_SESSION_SINGLE_FIX | BOOL | false | **Stop GNSS after first valid fix.** For RSPB: set to 1. Saves significant power by powering off GNSS immediately after one fix instead of continuing to acquire fixes for the depth pile. |

## AssistNow

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| GNP24 | GNSS_ASSISTNOW_EN | true | **Enable AssistNow Online.** Uses cached satellite data to speed up TTFF (time to first fix). Data is obtained from u-blox servers and loaded via `GNSSBR` bridge mode or pylinkit. |
| GNP27 | GNSS_ASSISTNOW_OFFLINE_EN | false | **Enable AssistNow Offline.** Uses pre-loaded almanac data valid for days/weeks. More useful for deployments without frequent BLE connections. Check status with `$GNSSA`. |
| GNP31 | GNSS_TOKEN | TEXT | "" | **AssistNow authentication token.** Required by u-blox servers for AssistNow data downloads. Obtain from u-blox Thingstream portal. |

## Advanced GNSS Settings

These parameters control the u-blox M10Q receiver's constellation selection, signal filtering, and AssistNow Autonomous orbit tolerance. They allow fine-tuning TTFF and fix reliability for specific deployment environments.

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| GNP40 | GNSS_CONSTELLATION_MASK | 0x01-0x3F | 15 (0x0F) | **Constellation bitmask.** Each bit enables a GNSS constellation. See bit definitions and examples below. Default 0x0F = GPS + Galileo + GLONASS + BeiDou (M10Q factory default, 4 concurrent constellations). GPS (bit0) should always be enabled. **Replaces** the old unimplemented GNP08 (GLONASS_CONST_SELECT). |
| GNP41 | GNSS_ORBMAXERR | 10-1000m | 300 | **AssistNow Autonomous maximum orbit error.** Controls how old the predicted orbit data can be before being rejected. Higher values extend the window where warm starts are possible (using ANA extrapolated orbits), at the cost of initial fix accuracy. 300m is a good tradeoff for wildlife tracking where getting any fix matters more than sub-meter precision. |
| GNP42 | GNSS_MIN_CNO | 0-50 dBHz | 10 | **Minimum carrier-to-noise ratio.** Satellites with signal strength below this threshold are ignored by the navigation engine. Lower = more satellites considered (but noisier). 10 dBHz works well for marine environments with clear sky view. Reduce to 6 if operating in canopy/urban environments. |
| GNP43 | GNSS_MIN_ELEV | 0-90° | 10 | **Minimum satellite elevation angle.** Satellites below this elevation above the horizon are ignored. Low-elevation signals suffer from atmospheric delay and multipath. 10° is appropriate for sea-level marine tracking (waves obstruct low satellites). Reduce to 5° for land-based tracking with terrain obstructions. |

### Constellation bitmask (GNP40) — Bit definition

The value is a 6-bit unsigned integer. Each bit independently enables one GNSS constellation. The firmware configures the u-blox M10Q receiver accordingly at each power-on.

| Bit | Hex | Decimal | Constellation | Signal | Coverage | Notes |
|-----|-----|---------|--------------|--------|----------|-------|
| 0 | 0x01 | 1 | **GPS** (USA) | L1 C/A | Global | **Always recommended.** Primary constellation, best almanac/ephemeris support. |
| 1 | 0x02 | 2 | **Galileo** (EU) | E1 | Global | Adds ~6-8 visible SVs. Excellent complement to GPS. |
| 2 | 0x04 | 4 | **GLONASS** (Russia) | L1 | Global | Adds ~6-8 visible SVs. Different orbital plane improves geometry. |
| 3 | 0x08 | 8 | **BeiDou** (China) | B1C | Global (best in Asia-Pacific) | Most useful in Asia-Pacific. M10Q uses B1C signal (not legacy B1I). |
| 4 | 0x10 | 16 | **QZSS** (Japan) | L1 C/A | Japan regional (~70-140°E) | Augments GPS over Japan/Oceania. No benefit elsewhere. |
| 5 | 0x20 | 32 | **SBAS** | L1 C/A | Regional (WAAS/EGNOS/MSAS) | Differential corrections for land use. **Not useful at sea** — wastes tracking channels. |

To compute the value: **add the decimal values** of each constellation you want to enable.

### Constellation bitmask — Common presets

| Value (dec) | Value (hex) | Binary | Constellations | Use case |
|-------------|-------------|--------|---------------|----------|
| **15** | 0x0F | 001111 | GPS + GAL + GLO + BDS | **Default.** M10Q factory config, 4 constellations max |
| **7** | 0x07 | 000111 | GPS + GAL + GLO | Global ocean, 3 constellations (slightly lower power) |
| **31** | 0x1F | 011111 | GPS + GAL + GLO + BDS + QZSS | Japan / East Asia |
| **63** | 0x3F | 111111 | All constellations | Maximum SVs, may slow TTFF on M10Q (channel sharing) |
| **3** | 0x03 | 000011 | GPS + GAL | Low power, fewer tracking channels |
| **1** | 0x01 | 000001 | GPS only | Minimum power, slowest TTFF |

> **M10Q hardware note:** The u-blox M10Q supports **4 concurrent major GNSS constellations** (GPS, Galileo, GLONASS, BeiDou). QZSS and SBAS are augmentation systems that do not count toward this limit — they overlay GPS and function only when GPS is enabled. The default 0x0F (GPS+GAL+GLO+BDS) matches the M10Q factory configuration and provides maximum satellite visibility for fastest TTFF.

## ANO Data & Fastloc

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| GNP44 | GNSS_ANO_STALE_DAYS | 0-365 | 5 | **AssistNow Offline (ANO) staleness threshold in days.** ANO data older than this is considered stale — the receiver falls back to cold start timeout instead of warm start. **0 = never discard** (use ANO regardless of age). 5 days is aggressive but ensures fresh orbital data for marine deployments where timing matters. Increase to 14-25 days if BLE updates are infrequent. |
| GNP45 | GNSS_FASTLOC_MODE | UINT (0-2) | 0 | **Fastloc mode.** `0`=OFF (no fallback), `1`=DEGRADED_PVT (send degraded GPS fix — ex-fastloc), `2`=CLOUDLOCATE (send raw GNSS measurement snapshot for cloud positioning). See [Satellite Message Format](11-%E2%80%90-Satellite-Communication). **Backward compatible:** old `false`=0, `true`=1. |
| GNP46 | GNSS_CLOUDLOCATE_FORMAT | UINT (0-2) | 0 | **CloudLocate measurement format** (only when GNP45=2). `0`=MEASC12 (12B, needs position hint, compatible with sensor messages), `1`=MEAS20 (20B, autonomous, LDA2 only on Argos), `2`=MEAS50 (50B, LoRa only). MEAS50 on Argos board automatically falls back to MEAS20. |
| GNP51 | GNSS_CLOUDLOCATE_ALWAYS | BOOL | false | **CloudLocate at every surface (override).** Default behavior captures raw measurements only on the FIRST surface acquisition of a session (cold-start path), then powers off as soon as a real fix arrives on subsequent warm surfaces — battery-friendly but no fallback if warm fix fails. When `true`, raw-meas is captured at EVERY SURFACING_BURST surface, regardless of whether a real fix is obtained, giving the cloud a position fallback even when warm-GPS misses the 30 s timeout. Trade-off: GPS stays on the full cold_acq_timeout each surface (~30 s with fresh ANO). Useful for short-surface species (turtles surfacing < 30 s). Requires `GNP45=2` and `ARGOS_MODE=SURFACING_BURST`. |
| ~~GNP47~~ | ~~GNSS_BCKP_CHARGE_INT~~ | ~~UINT~~ | — | **DEPRECATED 2026-05** — slot `_RESERVED_223`. Replaced by `GNP52 GNSS_DEEP_IDLE_AFTER_OFF_S`. DTE `PARMR/PARMW` on the old key returns `PARAM_KEY_NOT_FOUND`. Existing flash values are inert (slot reserved for flash-layout compat). |
| ~~GNP48~~ | ~~GNSS_BCKP_CHARGE_DUR~~ | ~~UINT~~ | — | **DEPRECATED 2026-05** — slot `_RESERVED_224`. Replaced by `GNP52 GNSS_DEEP_IDLE_AFTER_OFF_S`. |
| ~~GNP49~~ | ~~GNSS_BCKP_CHARGE_UW_ONLY~~ | ~~BOOL~~ | — | **DEPRECATED 2026-05** — slot `_RESERVED_225`. Recharging is now scoped per-session via `GNP52 GNSS_DEEP_IDLE_AFTER_OFF_S`, not gated on UW state. |
| GNP52 | GNSS_DEEP_IDLE_AFTER_OFF_S | UINT (0-4294967295 s) | 0 | **GNSS deep-idle window after end-of-session.** When non-zero, at the end of each GPS session the rail stays powered for this many seconds with the M10Q in `UBX-RXM-PMREQ` backup (~10-12 µA, wakes via EXTINT pulse). V_BCKP coin cell charges naturally during that window. Replaces the deprecated periodic backup-charge scheduler. Sentinels: `0` = disabled (immediate poweroff — default, current behavior); `0xFFFFFFFF` (4294967295) = never poweroff (rail always on, M10Q always in deep-idle — maximum battery economy for sealed 1-year deploys). Recommended per use-case: tortue short-surface `300` (5 min), bench validation `60`, max-battery sealed `4294967295`. See [10 — GPS Guide § Part D](10-‐-GPS-Guide.md#part-d--gnss-deep-idle-gnp52). |
| GNP53 | GNSS_CLOUDLOCATE_ONLY | BOOL | false | **CloudLocate-only mode.** When `true` AND `GNP45=2` (CLOUDLOCATE), the GPS session terminates immediately on first raw measurement (`GPSEventCloudLocateReady`) — no waiting for full PVT or `GNSS_ACQ_TIMEOUT`. Drops typical session 30-120 s → 5-15 s. Trade-off: no local lat/lon (position resolved cloud-side from raw uploaded via Argos). LED double-blinks CYAN at capture moment (`LEDGNSSCloudLocateReady`). Off by default. |

### Fastloc Algorithm

When `GNP45>=1` and the GNSS acquisition timeout expires without a fix passing quality filters:

1. During acquisition, every NAV-PVT report with a valid 2D/3D fix (but failing hAcc or hDOP filter) is evaluated
2. The fix with the **lowest hAcc** (best horizontal accuracy) is stored as the "degraded PVT"
3. At timeout (`max_nav_samples` reached), if a degraded PVT exists:
   - Firmware emits `GPSEventPVTDegraded` instead of `GPSEventMaxNavSamples`
   - GPS service logs the entry with `event_type = FASTLOC` and `valid = true`
   - TX service builds a dedicated fastloc packet with quality metadata
4. If no fix at all was obtained (not even a degraded 2D), the normal "no fix" path is used

**Important behaviors:**
- Fastloc does **not** set the "first fix found" flag — cold start timeout continues to be used on subsequent sessions
- Fastloc does **not** update the pass prediction scheduler position — avoids corrupting Argos pass scheduling with inaccurate coordinates
- Fastloc does **not** end the Doppler burst phase in SURFACING_BURST mode — satellite Doppler may compute a better position

### CloudLocate Algorithm

When `GNP45=2` (CLOUDLOCATE), the M10 receiver captures raw GNSS measurement snapshots (MEASC12/MEAS20/MEAS50) alongside normal PVT acquisition:

1. At `power_on()`, RXM-MEASC12/MEAS20/MEAS50 messages are enabled on the M10 UART
2. The M10 outputs raw measurement snapshots periodically while navigation runs
3. If a valid PVT fix is obtained → normal fix is used (CloudLocate data discarded)
4. If timeout without valid fix and raw measurements are available:
   - CloudLocate takes **priority** over DEGRADED_PVT
   - The latest raw blob is stored in the depth pile (overlaid on unused position fields)
   - TX service sends a CloudLocate packet (type 7 Argos, type 4 LoRa)
5. During surfacing burst: **progressive CloudLocate** — from the 2nd Doppler ping onwards, if raw data is available, a CloudLocate packet is sent instead of Doppler

**Sensor data:** When using MEASC12 format, sensor data can be included in the CloudLocate packet (93 bits available). With MEAS20/MEAS50, sensor data is not included (dedicated packet). A warning is logged at boot when sensor messages are impacted.

**Depth pile:** CloudLocate entries are stored with `event_type=CLOUDLOCATE`. If a real FIX arrives later, it takes priority over the CloudLocate entry.

---

# Underwater Detection

These parameters control how the device detects whether the animal is submerged. When underwater, GNSS and Argos TX are suspended to save power (satellite communication is impossible underwater). See [13 — Underwater & Behavioral Modes](13-‐-Underwater-and-Behavioral-Modes.md) for the full algorithm description.

## Core Settings

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| UNP01 | UNDERWATER_EN | false (UW: true) | **Enable underwater detection (SWS analog).** Must be enabled for marine deployments. When disabled, the device assumes it is always at the surface. |
| ~~UNP10~~ | ~~UNDERWATER_DETECT_SOURCE~~ | — | **Removed.** Only SWS analog is supported. Detection is enabled solely via UNP01. Slot 96 reserved. |
| UNP02 | DRY_TIME_BEFORE_TX | 0s | **Surface delay before TX.** Seconds the device must be at the surface before Argos TX is allowed. 0 = TX immediately on surfacing. Increase if false surface detections cause wasted TX attempts. |
| UNP20 | MIN_SURFACE_CYCLE_INTERVAL_S | **2700** | **Surface cycle cooldown (seconds).** Minimum time between surface cycles. **0 = disabled.** Default: **2700** (45 min). Timer persists in noinit RAM. During cooldown: SWS is stopped, GPS and TX are disabled. A wake timer restarts SWS when cooldown expires. Range: 0-86400. **Requires `UNDERWATER_EN=1`** — see the note below. |
| UNP30 | COOLDOWN_TRIGGER_MODE | **3** | **When to arm the cooldown timer.** The timer starts on the next dive after being armed. 0=AT_SURFACE (arm on surface detection), 1=END_OF_DOPPLER (arm when Doppler phase ends — GNSS fix or max messages), 2=AFTER_FIRST_GNSS (arm after first GNSS TX), 3=AFTER_LAST_TX (arm on every TX complete, timer restarts — default, backward compatible). |

> **The surface-cycle cooldown needs the underwater sensor.** It measures the
> gap between two successive **dives**, and both of its ends come from the SWS:
> it is armed on a dive (`ServiceManager::set_cycle_complete`, called from the
> TX services' underwater branch) and released by restarting the SWS so it
> re-emits a surface event (`ServiceManager::exit_cooldown_sleep`). With
> `UNDERWATER_EN=0` nothing can arm it and nothing could release it, so the
> firmware ignores it outright and says so once in the log:
>
> ```
> ServiceManager: MIN_SURFACE_CYCLE_INTERVAL_S=2700 is set but UNDERWATER_EN=0.
> The surface-cycle cooldown only applies between two dives and needs the
> underwater sensor at both ends, so it is ignored here. No effect on transmission.
> ```
>
> This matters beyond tidiness because the cooldown **survives a reboot** in
> `.noinit` RAM. A tag that ran with the sensor, took a cooldown, was then
> reconfigured to `UNDERWATER_EN=0` and rebooted would otherwise come back with
> that cooldown still stored: the TX service would gate itself on it, and the
> release path — which only ever looks for a UW_SENSOR service — would find
> nothing to restart. The beacon would stay silent for the rest of the
> deployment. Setting the interval on a tag with no underwater sensor is
> harmless; it simply does nothing.


## Sampling

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| UNP03 | SAMPLING_UNDER_FREQ | 1s | **Sampling interval underwater (seconds, FLOAT).** How often the SWS electrode is read while submerged. Lower = faster surface detection but more power. Sub-second values supported (e.g. `0.1` = 100 ms). Range: 0.1–86400 s. |
| UNP04 | SAMPLING_SURF_FREQ | 10s | **Sampling interval at surface (seconds, FLOAT).** How often the SWS electrode is read while at the surface. Sub-second values supported (e.g. `0.5` = 500 ms). Range: 0.1–86400 s. |
| UNP09 | SWS_DELAY_MIN_US | 50-15000 | **Minimum settle delay before an SWS sample (µs).** |
| UNP10 | SWS_DELAY_MAX_US | 100-30000 | **Maximum settle delay before an SWS sample (µs).** |
| UNP08 | UW_PIN_SAMPLE_DELAY_US | 1000µs | **Initial RC charge time before ADC read, in microseconds.** Seed value for the adaptive sample delay, clamped by UNP09/UNP10 (range 50–30000µs). Auto-adjusts based on electrode contrast. *Renamed from `UW_PIN_SAMPLE_DELAY` (was in ms) for unit consistency with UNP09/UNP10. Config version 0x1D→0x1E — old configs reset to default on first boot.* |
| UNP05 | UW_MAX_SAMPLES | 1 | **Max readings per detection cycle (multi-sample debounce).** The UWDetector takes up to this many samples per cycle, spaced by `UW_SAMPLE_GAP`, before deciding wet/dry. `1` = single-shot (the analog SWS path forces 1). Range 1+. |
| UNP06 | UW_MIN_DRY_SAMPLES | 1 | **Dry readings needed to confirm surface.** Within a cycle's batch, this many consecutive "dry" samples declares surface and ends the batch early. Higher = more debounce against splashes/spray. Range 1+. |
| UNP07 | UW_SAMPLE_GAP | 1000 (ms) | **Delay between consecutive samples within a detection batch.** Spaces out the multi-sample readings (only relevant when `UW_MAX_SAMPLES` > 1). Range 1+. |

## Safety

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| UNP24 | UW_MAX_DIVE_TIME | 7200s (2h) | **Escalating dive timeout.** First 2 timeouts recalibrate water baseline and reset timer. 3rd timeout (3 × value = 6h default) forces surface + 30s lockout to give GPS/Argos a TX window. Counter resets on any real surface detection. **⚠ 0 = disabled — removes the last safety net against biofouling.** |
| UNP25 | UW_MIN_SURFACE_TIME | **5s** | **Surface lockout after detection.** After detecting surface (via L1-L5 or threshold), ignore underwater readings for this duration. Prevents oscillation from wet electrode at surface. Range: 0-300 s. |
| UNP11 | UNDERWATER_DETECT_THRESH | 1.1 | **Pressure sensor logging threshold.** Used by PressureSensorService to trigger logging on depth transitions. |

## SWS Analog Calibration

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| ~~(old UNP20)~~ | ~~SWS_ANALOG_THRESHOLD_MIN~~ | — | **Removed.** Thresholds are now fully auto-calibrated. Slot 132 reused as GNP40. DTE key UNP20 reassigned to MIN_SURFACE_CYCLE_INTERVAL_S (slot 211). |
| ~~UNP21~~ | ~~SWS_ANALOG_THRESHOLD_MAX~~ | — | **Removed.** Superseded by dynamic observed peak tracking. Slot 133 reused as GNSS_ORBMAXERR (GNP41). |
| UNP22 | SWS_ANALOG_HYSTERESIS | 4% | **Hysteresis as percentage of threshold.** Higher = more stable transitions but slower detection. 4% is a good balance. |
| UNP23 | SWS_ANALOG_CALIB_INTERVAL | 3600s | **Air baseline recalibration interval.** After this time at surface, the air baseline is fully recalibrated to current readings. Handles slow biofouling drift. |

## Dive Mode

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| UNP12 | UW_DIVE_MODE_ENABLE | false | **Enable dive mode state machine.** Adds reed switch pause/resume for dive tracking. Specialized for dive-logging deployments. |
| UNP13 | UW_DIVE_MODE_START_TIME | 0 | **Dive mode start time.** Unix timestamp when dive mode was activated. |

---

# Low Battery Mode

> **They now take effect immediately (fixed 2026-08-27).** Both thresholds used
> to reach `BatteryMonitor` through its constructor only, from `init_battery()`
> at boot, and nothing ever wrote them again — so changing either over DTE did
> nothing until the next reboot, and a sealed tag cannot be rebooted on demand.
> `update_battery_level()` now pushes the configured pair before every sample.
> Measured on hardware: with a battery at ~66 %, raising LBP02 to 99 engages the
> low-battery profile immediately (tr_nom 60 → 900, depth 4 → 2, ntry 0 → 5) and
> lowering it back to 10 restores the nominal profile, with no reboot either way.
>
> **You cannot be locked out by this.** The battery monitor is subscribed in
> `OperationalState::entry()` and *unsubscribed* in its `exit()`, so a battery
> reading can never eject you from configuration mode; and the reed gesture is
> handled by `GenTracker::react(ReedSwitchEvent)` on the FSM base class, so it
> still works from `BatteryCriticalState` — on LinkIt that state gives ~2 min of
> LED before `OffState`, which is time enough to walk back in with a magnet.

> **Why both thresholds are percentages, not volts.** The voltage→SOC conversion
> happens once, in the battery monitor, from a discharge curve selected at build
> time (`BATTERY_CHEMISTRY`: NCR18650, CGR18650, S18650, LS17500…). Expressing
> the thresholds as SOC means "5%" is the same *remaining energy fraction* on a
> LinkIt 18650, an RSPB 402050 LiPo and a Li-SOCl2 primary — a volt-based
> threshold would have to be retuned per cell, and 3.6 V is ~50% on one
> chemistry and ~5% on another. Li-ion curves are also flat in the middle and
> steep at the ends, so a fixed voltage is a poor proxy for energy left; the
> curve lookup absorbs that non-linearity, and load-sag filtering stays inside
> the monitor rather than leaking into the decision logic.

When the battery drops below a threshold, the device switches to a reduced-power mode with different GNSS and Argos parameters. See [RSPB Battery Modes](https://github.com/arribada/linkit-v4-core/wiki/12-%E2%80%90-RSPB-Mortality-Tracker) for the full behavior description.

## Mode Control

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| LBP01 | LB_EN | false | **Enable low battery mode.** When battery SOC drops below LB_THRESHOLD, the device switches to LB parameters. Essential for RSPB deployments to maximize lifetime. |
| LBP02 | LB_THRESHOLD | 10% | **Battery percentage to enter LB mode.** When SOC < this value and LB_EN=1, the device uses LB parameters instead of normal ones. RSPB typical: 10-30%. **Must stay strictly greater than `LB_CRITICAL_THRESH` (LBP12)** — see [Deployment configuration rules](#deployment-configuration-rules). |
| LBP12 | LB_CRITICAL_THRESH | 5% | **Critical battery threshold.** Below this SOC, the device powers off immediately without any operation. Must stay strictly **below** `LB_THRESHOLD` (LBP02): the *pre-transmission* variant of this check only runs while the low-battery flag is set. Protects the battery from deep discharge. On RSPB, the TPL5111 keeps waking the device — once solar recharges above this threshold, operation resumes. |

## LB GNSS Settings

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| LBP06 | LB_GNSS_EN | true | **GNSS in LB mode.** Set to 0 for Doppler-only operation (no GPS). Saves significant power. Argos satellites estimate position from Doppler shift (~5-10km accuracy). |
| LBP09 | LB_GNSS_ACQ_TIMEOUT | 120s | **GNSS timeout in LB mode.** Shorter timeout to fail faster and save battery. |
| LBP07 | LB_GNSS_HDOPFILT_THR | 2 | **HDOP filter in LB mode.** Can be relaxed to accept lower-quality fixes. |
| LBP10 | LB_GNSS_HACCFILT_THR | 5m | **Accuracy filter in LB mode.** Same 0-100000 m range and same overflow history as GNP21. |

## LB Argos Settings

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| LBP04 | LB_ARGOS_MODE | LEGACY | **Argos mode in LB.** Typically LEGACY or DOPPLER. |
| ARP06 | TR_LB | 240s | **TX interval in LB mode.** Time between Doppler/LB transmissions. RSPB typical: 90s. |
| LBP11 | LB_NTRY_PER_MESSAGE | 4 | **TX repetitions in LB mode.** |
| LBP08 | LB_ARGOS_DEPTH_PILE | 1 | **Depth pile in LB mode.** Usually 1 (Doppler packets are small). |
| LBP05 | LB_ARGOS_DUTY_CYCLE | 0 | **Duty cycle mask in LB mode.** |
| ARP12 | DLOC_ARG_LB | 3600s | **GNSS period in LB mode.** |
| LBP14 | LB_SHUTDOWN_NTIME_SAT | 0 | **Number of TX before powerdown in LB mode (all boards).** 0 = use SHUTDOWN_TIMER only. Set to 2 for RSPB to send 2 Doppler messages then power off. Exposed on all builds — powerdown semantics differ by board: RSPB cuts power via TPL5111 (MCU_DONE pulse), LinkIt V4 issues a soft reset (pseudo power-off, wakes on reed switch). |

---

# Geofencing Zone

Define a circular zone around a reference point. When the device detects it is outside this zone, it switches to alternate Argos parameters (typically more aggressive TX).

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| ZOP04 | ZONE_ENABLE_OUT_OF_ZONE_DETECTION_MODE | false | **Enable geofencing.** When enabled, the device compares each GPS fix against the zone boundary. |
| ZOP01 | ZONE_TYPE | CIRCLE | **Zone shape.** Currently only CIRCLE is supported. |
| ZOP19 | ZONE_CENTER_LATITUDE | -48.8752 | **Zone center latitude** (decimal degrees, -90 to 90). |
| ZOP18 | ZONE_CENTER_LONGITUDE | -123.3925 | **Zone center longitude** (decimal degrees, -180 to 180). |
| ZOP20 | ZONE_RADIUS | 1000m | **Zone radius in meters.** |
| ZOP05 | ZONE_ENABLE_ACTIVATION_DATE | true | **Enable zone activation date.** Zone checking only starts after ZONE_ACTIVATION_DATE. Useful for delayed deployment. |
| ZOP06 | ZONE_ACTIVATION_DATE | 01/01/2020 | **Zone activation date** (DD/MM/YYYY HH:MM:SS). |

**Out-of-zone Argos overrides** (used when device is outside the zone):

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| ZOP11 | ZONE_ARGOS_MODE | LEGACY | Argos mode when out of zone |
| ZOP10 | ZONE_ARGOS_REPETITION_SECONDS | 240s | TX interval when out of zone |
| ZOP08 | ZONE_ARGOS_DEPTH_PILE | 1 | Depth pile when out of zone |
| ZOP12 | ZONE_ARGOS_DUTY_CYCLE | 0xFFFFFF | Duty cycle when out of zone |
| ZOP13 | ZONE_ARGOS_NTRY_PER_MESSAGE | 0 | TX repetitions when out of zone |
| ZOP14 | ZONE_GNSS_DELTA_ARG_LOC_ARGOS_SECONDS | 3600s | GNSS period when out of zone |
| ZOP15 | ZONE_GNSS_HDOPFILT_THR | 2 | HDOP filter when out of zone |
| ZOP16 | ZONE_GNSS_HACCFILT_THR | 5m | Accuracy filter when out of zone. Same 0-100000 m range and same overflow history as GNP21. |
| ZOP17 | ZONE_GNSS_ACQ_TIMEOUT | 240s | GNSS timeout when out of zone |

---

# Pass Prediction

These parameters tune the Prepass algorithm used in PASS_PREDICTION mode (ARP01=1) to compute when Argos satellites are overhead.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| PPP01 | PP_MIN_ELEVATION | 15.0° | **Minimum satellite elevation.** Ignore passes where the satellite is below this angle above the horizon. Higher = better signal but fewer passes. |
| PPP02 | PP_MAX_ELEVATION | 90.0° | **Maximum satellite elevation.** Usually 90° (zenith). |
| PPP03 | PP_MIN_DURATION | 30s | **Minimum pass duration.** Ignore passes shorter than this. Very short passes have poor reception. |
| PPP04 | PP_MAX_PASSES | 1000 | **Maximum passes to compute.** Limits computation time and memory. |
| PPP05 | PP_LINEAR_MARGIN | 300s | **Linear margin (seconds).** Time buffer added before/after computed pass window to account for prediction errors. |
| PPP06 | PP_COMP_STEP | 10s | **Computation step size.** ⚠️ **IGNORED since the PREPASS v4.0 migration** — the v4.0 engine is analytic and does not step through time. Kept so existing configurations still load. |
| PPP10 | PP_MIN_CULMINATION | 0° | **Minimum pass culmination (TX).** The *culmination* is the highest elevation a pass reaches, at its middle — it says how **good** a pass is, where `PP_MIN_ELEVATION` (PPP01) only says **when** the satellite becomes visible. A grazing pass lasts long enough to satisfy PPP01 yet stays so low that transmitting over it mostly wastes energy. `0` disables the filter (current behaviour). Range 0–90. |
| PPP11 | PP_RX_MIN_CULMINATION | 20° | **Minimum pass culmination (AOP downlink).** Same idea for the receive window, and stricter on purpose: a window is a fixed cost of up to `ARGOS_RX_MAX_WINDOW`, and spending it on a grazing pass buys a link that will not close. Range 0–90. |
| PPP12 | PP_POSITION_MARGIN_KM | 0 km | **Beacon position uncertainty.** Widens the visibility circle by this radius, so passes are predicted for a tag whose position is only known approximately. Range 0–100 km. |

## AOP gating and expiry (2026-08)

Prepass gating became **orthogonal to `ARGOS_MODE`**: previously only
`ARGOS_MODE=PASS_PREDICTION` (ARP01=1) consulted the AOP bulletin. `SAT_PREPASS_EN`
(PPP07) now lets any mode wait for a satellite window. `ARGOS_MODE=PASS_PREDICTION`
is kept as-is for backward compatibility — it still means "enable pass prediction",
and no migration is required.

**Silence is never a valid outcome.** When the AOP data cannot be used — none
stored, RTC unset, bulletin undated, or older than `SAT_AOP_MAX_AGE_DAYS` — the
device falls back to **periodic transmission** rather than staying mute. The same
applies when the current time sits outside every computed window.

| Key | Name | Range | Default | Description |
|-----|------|-------|---------|-------------|
| PPP07 | SAT_PREPASS_EN | BOOL | 0 | **Wait for a satellite pass before transmitting**, independently of `ARGOS_MODE`. `ARGOS_MODE=PASS_PREDICTION` implies this behaviour too. |
| PPP08 | SAT_AOP_MAX_AGE_DAYS | 1-90 | 14 | **AOP bulletin shelf life (days).** Past this age the orbital elements have drifted too far to be trusted and the device reverts to periodic TX. |
| PPP09 | SAT_PREPASS_MAX_WAIT_S | 0-604800 | 0 | **Longest wait for the next pass (seconds).** `0` = no cap. If the next window is further away than this, transmit periodically instead of waiting. |

### Prepass status (read-only, via `$STATR`)

| Key | Name | Description |
|-----|------|-------------|
| PPT01 | SAT_AOP_VALID | `1` when the stored AOP bulletin is currently usable. `0` covers four distinct causes, which the log distinguishes: no record, RTC not set, bulletin date absent, bulletin expired. |
| PPT02 | SAT_AOP_AGE_S | Age of the stored bulletin in seconds. Meaningless while `PPT01=0` for the "RTC not set" or "date absent" causes. |
| PPT03 | SAT_NEXT_PASS_TS | Unix timestamp of the next computed pass, `0` if none. |
| PPT04 | SAT_LAST_PASS_TS | Unix timestamp of the last pass used, `0` if none. |

> **Uploading AOP.** Bulletins are loaded through the `PASPW` DTE command from
> the host GUI. Satellite-downlinked AOP (allcast) is handled on a separate
> branch and is not merged yet — see
> [Satellite Communication](11-%E2%80%90-Satellite-Communication).

---

# Camera (RunCam)

Not compiled in by default on any board. A camera build is an explicit choice
(`CAM_ENABLE=1`, which sets `ENABLE_CAM_SENSOR=1`; mutually exclusive with
`BUZZER_ENABLE`, both need `GPIO_EXT_GPIO5`), and `CAM_CONTROL` says how the
camera is driven:

```bash
CAM_ENABLE=1 ./scripts/build_linkitv4_kim.sh          # CAM_CONTROL=BUTTON, KIM2
CAM_ENABLE=1 ./scripts/build_linkitv4_smd.sh --uart   # CAM_CONTROL=BUTTON, SMD UART
CAM_ENABLE=1 ./scripts/build_linkitv4_smd.sh          # CAM_CONTROL=UART,   SMD SPI
```

The parameters below are only advertised by `PARMR`/`PARMW` on such a build,
CAP06 on a `CAM_CONTROL=UART` build only.

**Pins and satellite-module compatibility (LinkIt V4).**

| | `CAM_CONTROL=BUTTON` (default) | `CAM_CONTROL=UART` |
|---|---|---|
| Rail (high = on) | P0.09 `CAM_PWR_EN` (`GPIO_EXT_GPIO4`) | P0.16 `CAM_PWR_EN` (`GPIO_EXT_GPIO5`) |
| Recording | P0.16 `CAM_PWR_BUTT`: high for 2 s = one press on the camera's power button | UARTE1, 115200 8N1: nRF TX P0.14 → camera RX, nRF RX P0.26 ← camera TX |
| KIM2 | compatible | **refused**: the KIM2 needs UARTE1 |
| SMD SPI | **refused**: P0.09 is its chip-select (SPIM2, [11](11-‐-Satellite-Communication.md) § A.2) | compatible: the one transport that frees UARTE1 |
| SMD UART | compatible — compiles, never run on hardware | **refused**: the SMD needs UARTE1 |
| LoRa RAK3172 | not built with a camera | **refused**: the RAK3172 needs UARTE1 |

CMake refuses the "refused" pairings at configure time. RSPB has no camera pins.

The power sequences run as scheduler tasks, so a session costs nothing to
GNSS / TX / SWS. The one place that blocks for the sequence is the shutdown
path (`Service::stop()`, the session timeout): there the camera must really
have closed its SD card file before the rail is cut. The cycle always starts
with the OFF period.

## UART control (`CAM_CONTROL=UART`)

The RunCam Device Protocol (RunCam's split cameras, the Split 4 among them) is
binary: `0xCC | command | payload | CRC-8/DVB-S2`. What it changes, and what it
does not:

- **Power stays on the rail.** On and off is a long press of the camera's
  power button, which the protocol cannot simulate — it only clicks. The camera
  is expected to boot when its rail comes up.
- **Recording goes over the UART**, and on the Split 4 it is still a
  **toggle**. Bench, 2026-10-26 (Split 4, features `0x0077`): POWER_BUTTON
  (`CC 01 01 E7`) starts AND stops a recording; START_RECORDING and
  STOP_RECORDING are **both ignored**. CAMERA_CONTROL is never acknowledged.
- **But the camera reports its card**, live: SDCARD_CAPACITY (setting 3,
  `"free/total"` MB) drops every second while it records (4–5 MB/s at 1080p60,
  visible 1 to 3.5 s after the start) and stops dropping within 1.4 s of the
  stop; REMAINING_TIME (setting 4, s) follows. So **every press is checked on
  the card** — the driver no longer believes, it measures, whenever the camera
  advertises settings access (`SETTINGS`, bit 4).
- **The camera's clock** (setting 6, `"YYYYMMDDTHHMMSS.0"`, writable) reads
  back **8 h ahead** of what was written (factory time zone). The driver writes
  UTC − 8 h, so the camera stamps its files in UTC.
- **A dead, unpowered or miswired camera is seen.** No answer to
  GET_DEVICE_INFO means no ON entry: the session closes with an OFF entry.

A session, as `RunCamUartDevice` runs it:

1. Rail on. One second later the UART opens (not with the rail: its RX
   pull-up would feed the camera's TX pin while the camera's own rails ramp up)
   and GET_DEVICE_INFO goes out, then once a second; each answer is read 200 ms
   after its request.
2. The camera answers: protocol and features are logged once. No command goes
   out before **7 s** after the rail, answered or not — a camera still booting
   drops commands without a word.
3. **Card check**: REMAINING_TIME = 0 (card full, missing or unusable) fails
   the session — no ON entry for a camera that films nothing.
   **Resolution**: RESOLUTION (setting 5) is read. If CAP07 asks for another one
   the camera offers, it is written — the camera only takes it up at its next
   boot — so the camera is **restarted through its rail**: first two free-space
   reads (an auto-recording camera is already filming, and a cut would end that
   file without its index; if so, one POWER_BUTTON stop, checked the same way),
   then the rail off 2 s (link down, TX low first), then the boot again from
   step 1. Once per session: a camera that reads back otherwise after it is left
   as it is. A refused write, or a name the camera does not offer, changes
   nothing.
4. **Clock**: the RTC's UTC time, less 8 h, when the RTC is set (not under
   AUTO: the file is already open).
5. **Start**, per CAP06, then two free-space reads **2.5 s** after it and
   **3 s** apart. At least **2 MB** written between them → ON. Otherwise one
   more POWER_BUTTON press (which also puts right a camera whose auto-record
   disagrees with CAP06, or a press the camera missed), checked the same way;
   still nothing → the session fails, camera measured in standby, rail cut.
6. At the end of the ON period: **stop**, per CAP06, then the same two reads.
   The card has stopped filling → link down with TX driven low → rail off
   (≥ 5.5 s after the stop: the MP4 index is written). Still filling → one
   more POWER_BUTTON press, up to two, each checked; after that the rail is cut
   regardless (logged) rather than hold the battery hostage.
7. No answer within **15 s**: the session fails and the next one tries again.
   Under TOGGLE and COMMANDS nothing was recording and the rail is cut at once.
   Under AUTO the camera is assumed recording from 7 s on — the broken line may
   be its TX — so it gets a blind stop first and the rail goes 3 s later.

Each settings read is looked for every 100 ms and sent once more if nothing
valid came back within 1.5 s (or a corrupt answer did). **A read that stays
unanswered is never guessed**: the press is believed, as on a camera without
settings access, which gets exactly the sequence of before the card checks
(start, 1.6 s, ON; stop, 3 s, rail off). A press is only ever repeated on a
measurement — a repeat is a toggle. Typical: ON ~13 s after the rail, OFF ~6 s
after the stop; worst case ~44 s and ~35 s (CAMService's safety timeout is 120 s
on these builds).

The checks read the card as a recording fills it: **the camera's loop
recording must be OFF**, or a full card reads as unable to record. The
blocking shutdown (`Service::stop()`, the safety timeout) stays blind: it never
presses twice, a stop already sent is waited out, not repeated.

**Pre-deployment test**: [`$CAMTST`](06-‐-DTE-commands.md#camtst----camera-test)
runs this session from configuration mode, with a few seconds of recording, and
answers with the card's numbers and an outcome.

**Wiring.** The camera takes the slot lines the SMD UART used, so **the SMD
module must no longer be electrically on P0.14 / P0.26** — its LPUART1 debug
TX lands on P0.26: left connected it drives against the camera's TX, and the
camera's idle-high TX feeds an SMD whose rail is cut. On a bench build,
`%SATLOG` with the camera off listens on P0.26 and tells whether anything still
drives it.

*Bench, 2026-10-26 — proven.* An SMD module (UART-AT firmware) left on these
lines is **back-powered through them** with its rail cut, and runs as soon as
its NRST is released: its UART then holds P0.26 and the camera's answers never
reach the nRF (no edge at all on the pin, `%CAM SNIFF`), while our commands
still reach the camera. The nRF holds SAT_RESET low from boot, so all is well
until the first SmdSat power-off — every one ends with `SAT_RESET` released to
high-Z (`$SMDDFU`, a TX session...). `%SATRST 0` (NRST held low) brings the
camera back at once, `%SATRST Z` masks it again; only an nRF reset clears it in
normal firmware. The camera sessions then fail cleanly (`NO_ANSWER`, rail cut),
nothing worse. So: an SMD on a camera board must run an SPI firmware that
leaves its UART pins unconfigured, or be off these lines. RunCam does not document the logic level: measure the camera's TX at
rest before connecting (3.3 V expected; 1.8 V would need a level shifter), share
the ground, and fit 1 kΩ series resistors. While the camera rail is on, VSYS is
held at 3.3 V (`GPIOPins::is_cam_rail_active`): at 2.3 V the camera's TX would
exceed the nRF pin's VDD + 0.3 V maximum. With the rail off the nRF TX is
driven low and RX has no pull-up, down to System OFF.

**Bench console** (`--bench`), `%CAM`:

| Command | Effect |
|---------|--------|
| `%CAM [STATE]` | Driver state, what the camera answered, CAP06, the recording the driver believes in (`rec`) and whether the card confirmed it (`verified`), the card last read (`free_mb`, `remaining_s`; −1 = not this session), `clock` set, captures, CRC errors, UART `rx_errors` |
| `%CAM ON` / `%CAM OFF` | The real sequences, CAP06 included |
| `%CAM PWR 1` / `0` | Rail only, no recording command, for manual exploration. `0` cuts without a stop: a recording in progress is lost |
| `%CAM INFO` | GET_DEVICE_INFO, decoded |
| `%CAM CTRL <0..4>` | CAMERA_CONTROL: 0 Wi-Fi/Mode (**three within 2 s in standby factory-reset the camera**), 1 power (record toggle), 2 change mode, 3 START_RECORDING, 4 STOP_RECORDING |
| `%CAM RAW <cmd> [byte..]` | Any command, hex; header and CRC added, one second of answer shown — for the settings commands (0x10 / 0x11 / 0x13) |
| `%CAM LINK` | The UART link's driver and peripheral state, raw (NrfUartAsync, libuarte, UARTE1 registers, pin configuration) — when the link seems deaf |
| `%CAM SNIFF` | GET_DEVICE_INFO, then both lines watched at the pin level for 60 ms: edges on our TX and on the camera's TX, and what libuarte received — tells a mute camera from a deaf nRF |
| `%SATRST 0` / `Z` | The satellite module's NRST by hand: held low (its boot state) or released to high-Z (what SmdSat leaves after a power-off) |

`INFO`, `CTRL` and `RAW` need the camera ON or held by `PWR 1`. Set CAP01=0
first for manual work, or CAMService runs its own sessions underneath.

| Key | Name | Type | Range | Description |
|-----|------|------|-------|-------------|
| CAP01 | CAM_ENABLE | BOOL | 0/1 | Enable the camera service (default 0 — must be set device-side). |
| CAP02 | CAM_TRIGGER_ON_SURFACED | BOOL | 0/1 | Start a capture on surfacing, if the camera is off. A capture already running is never cut short. |
| CAP03 | CAM_TRIGGER_ON_AXL_WAKEUP | BOOL | 0/1 | Start a capture on an accelerometer motion wake-up, if the camera is off. Same rule. |
| CAP04 | CAM_PERIOD_ON | UINT | 0..2³²-1 | Time the camera stays powered (s). 0 disables the service. |
| CAP05 | CAM_PERIOD_OFF | UINT | 0..2³²-1 | Time between captures (s). |
| LBP13 | LB_CAM_EN | BOOL | 0/1 | Camera enable in low-battery mode (with `LBP01`; default 0 = camera off in LB). |
| CAP07 | CAM_RESOLUTION | UINT | 0..4 | `CAM_CONTROL=UART` only. Recording resolution to apply: 0 keep the camera's own (default — nothing written), 1 1080P60, 2 1080P50, 3 1080P30, 4 720P60 — the four the Split 4 offers over its UART, not the 4K / 2.7K of its manual. Matched by name in the camera's own list. Applied by a camera restart in the next session that finds it different (see above), ~20 s more that once. Measured: the 1080p modes all write ~5 MB/s, 720P60 ~1.9 MB/s (2.6× the recording time). |
| CAP06 | CAM_REC_MODE | UINT | 0..2 | `CAM_CONTROL=UART` only. How the first start and stop are sent; it should match the camera's own auto-record setting (its OSD menu). 0 TOGGLE (default, **the Split 4 setting**): auto-record OFF, one power-button press to start, one to stop. 1 AUTO: auto-record ON, nothing sent at start, one press to stop; the camera's clock is not set. 2 COMMANDS: START/STOP_RECORDING first — the Split 4 ignores both (bench 2026-10-26): every session then costs a POWER_BUTTON fallback at the start, and a camera seen to ignore START is stopped with POWER_BUTTON straight away (the blocking shutdown included). On a camera with settings access a mismatch costs one extra press, checked on the card, not the session (`$CAMTST` reports `starts=2`); without it, every start becomes a stop. Read at every power-on. |

**Status keys** (`STATR`, read-only; CAT01-CAT06 `CAM_CONTROL=UART` only): what the last
camera session found, written at its end — in RAM, persisted by the store's
periodic flush, so readable after a recovery.

| Key | Name | Meaning |
|-----|------|---------|
| CAT00 | CAM_CONTROL_MODE | How this build drives the camera: 1 BUTTON, 2 UART. On **every** camera build, BUTTON included (absent without a camera, and from all firmware up to v4.2.0, whose camera is always BUTTON: `CAP01` listed by PARML), rewritten from the build at each STATR — the one key a configuration tool needs to know which camera screens to show |
| CAT01 | CAM_LAST_OUTCOME | How the last session ended: the `$CAMTST` status codes 0-6 (0 OK, 1 no answer, 2 no space, 3 not recording, 4 unverified, 5 stop failed, 6 link error); 255 = no session since the store was made |
| CAT02 | CAM_SD_FREE_MB | SD free space, MB (4294967295 = not read that session) |
| CAT03 | CAM_SD_TOTAL_MB | SD size, MB |
| CAT04 | CAM_REC_TIME_LEFT_S | Recording time the camera gave its card, s |
| CAT05 | CAM_RESOLUTION_READ | The camera's resolution as read, CAP07 codes (0 = unknown) |
| CAT06 | CAM_FEATURES | GET_DEVICE_INFO feature bits (119 = 0x0077, the Split 4; 0 = no answer) |

**Split 4 facts behind CAP07** (bench 2026-10-27): RESOLUTION is a
TEXT_SELECTION numbered **from 0** (0 1080P60, 1 1080P50, 2 1080P30, 3
720P60 — the camera refuses 4); a write is stored at once but only used from the
camera's next boot; its GET_SETTINGS listing always says `1080P60FPS`, whatever
the setting — only the detail value is true (the bench camera was found at
1080P50). That camera also **starts recording on its own at power-up**: with
CAP06 = 0 every session then costs one more press (the first stops that file,
the card says so, the second starts the session's) and leaves a short extra
file. Switch its auto-record off in its menu, or use CAP06 = 1.

The camera is usable underwater, so it is never descheduled by a dive and
ignores the surfacing cooldown (D.6 in
[Underwater & Behavioral Modes](13-%E2%80%90-Underwater-and-Behavioral-Modes)).

---

# Sensors

All sensors follow the same parameter pattern. Each sensor has:
- **ENABLE** — Turn the sensor on/off
- **PERIODIC** — Sampling period in seconds (0 = sample only when triggered)
- **ENABLE_TX_MODE** — How sensor data is included in satellite packets
- **ENABLE_TX_MAX_SAMPLES** — Maximum samples aggregated per TX event
- **ENABLE_TX_SAMPLE_PERIOD** — Sampling interval for TX data collection (ms)

## TX Aggregation Modes

| Value | Mode | Description |
|-------|------|-------------|
| 0 | OFF | Sensor data is not included in satellite packets |
| 1 | ONESHOT | Include the most recent single sample |
| 2 | MEAN | Include the average of all samples since last TX |
| 3 | MEDIAN | Include the median of all samples since last TX |

## Pressure Sensor (LPS28DFW)

Requires `ENABLE_PRESSURE_SENSOR` at build time. Measures barometric pressure, temperature, and computes altitude.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| PRP01 | PRESSURE_SENSOR_ENABLE | false | Enable pressure sensor |
| PRP02 | PRESSURE_SENSOR_PERIODIC | 0 | Sampling period (seconds). 0 = triggered only. |
| PRP03 | PRESSURE_SENSOR_LOGGING_MODE | ALWAYS (0) | **ALWAYS (0)**: Log every sample. **UW_THRESHOLD (1)**: Log only when depth crosses a threshold (reduces flash writes for UW deployments). |
| PRP04 | PRESSURE_SENSOR_ENABLE_TX_MODE | OFF | TX aggregation mode |
| PRP05 | PRESSURE_SENSOR_ENABLE_TX_MAX_SAMPLES | 1 | Max samples per TX |
| PRP06 | PRESSURE_SENSOR_ENABLE_TX_SAMPLE_PERIOD | 1000ms | TX sampling interval |
| PRP07 | PRESSURE_SENSOR_FULL_SCALE | 1260hPa (0) | **Full scale range.** 0 = 1260 hPa (standard atmospheric). 1 = 4060 hPa (for deep underwater pressure measurement up to ~30m depth). |

## Accelerometer (BMA400)

Requires `ENABLE_AXL_SENSOR`. 3-axis accelerometer with wakeup detection and activity monitoring.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| AXP01 | AXL_SENSOR_ENABLE | false | Enable accelerometer |
| AXP02 | AXL_SENSOR_PERIODIC | 0 | Sampling period (seconds) |
| AXP03 | AXL_SENSOR_WAKEUP_THRESH | 0.0g | **Wakeup threshold (g).** The acceleration level that triggers a wakeup interrupt. 0 = wakeup disabled. For mortality detection: any non-zero value detects movement. |
| AXP04 | AXL_SENSOR_WAKEUP_SAMPLES | 5 | **Wakeup samples.** Number of consecutive samples above threshold before triggering wakeup. Higher = fewer false triggers. |
| AXP08 | AXL_SENSOR_MEASUREMENT_RANGE | 0 | **Measurement range.** 0 = ±2g, 1 = ±4g, 2 = ±8g, 3 = ±16g. Lower range = better resolution. ±2g is sufficient for most wildlife tracking. |
| AXP09 | AXL_SENSOR_POWER_MODE | 0 | **Power mode.** 0 = Low Power, 1 = Normal, 2 = Sleep. Low Power is recommended for battery-operated deployments. |
| AXP05 | AXL_SENSOR_ENABLE_TX_MODE | OFF | TX aggregation mode |
| AXP06 | AXL_SENSOR_ENABLE_TX_MAX_SAMPLES | 1 | Max samples per TX |
| AXP07 | AXL_SENSOR_ENABLE_TX_SAMPLE_PERIOD | 1000ms | TX sampling interval |
| AXP10 | AXL_FIFO_ENABLE | false | **FIFO batch mode.** When true, read N samples from BMA400's hardware FIFO at each sample and return the average — improves noise rejection for sustained activity / mortality classification. When false (default), single-sample mode (legacy behavior). |
| AXP11 | AXL_FIFO_SAMPLE_COUNT | 50 | **Samples per FIFO batch** (range 1–170). Only used when `AXP10=true`. Higher = more averaging but adds I2C latency at sample time. |

## Thermistor (NTC)

Requires `ENABLE_THERMISTOR_SENSOR`. Reads temperature from an NTC thermistor via ADC.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| THP01 | THERMISTOR_SENSOR_ENABLE | false | Enable thermistor |
| THP02 | THERMISTOR_SENSOR_PERIODIC | 0 | Sampling period (seconds) |
| THP03 | THERMISTOR_SENSOR_VALUE | 0.0 | **Last reading (read-only).** Current temperature value in °C. Read via STATR. |
| THP04 | THERMISTOR_SENSOR_WAKEUP_THRESH | 0.0°C | **Wakeup threshold.** Temperature above which a wakeup event is generated. 0 = disabled. |
| THP05 | THERMISTOR_SENSOR_WAKEUP_SAMPLES | 0 | **Wakeup samples.** Consecutive readings above threshold before triggering. 0 = disabled. |
| THP06 | THERMISTOR_SENSOR_ENABLE_TX_MODE | OFF | TX aggregation mode |
| THP07 | THERMISTOR_SENSOR_ENABLE_TX_MAX_SAMPLES | 1 | Max samples per TX |
| THP08 | THERMISTOR_SENSOR_ENABLE_TX_SAMPLE_PERIOD | 1000ms | TX sampling interval |

## Barometer (CLS woodbuoy)

Requires `ENABLE_BARO_SENSOR`, on LinkIt only, and not on an SMD SPI build: the sensor's
supply switch `BARO_PWR_EN` is P0.06, which is the SMD's SPI MOSI there (CMake refuses
both). A Vaisala PTB110 (0–2.5 V for 800–1060 hPa) read through an ADS1115 on the
on-board I²C bus (0x48, AIN2). Its supply is switched on for a reading, with a 2 s
warm-up, and off after it. Built by `scripts/build_woodbuoy.sh`; on the air, see
[page 11 §F.16](11-‐-Satellite-Communication.md#f16-woodbuoy-sensor-packet-cls).

Merged from CLS's `dev/cls_102026` on 2026-10-28, where these keys sat at slots 266–270:
those slots belong to UNP26..DBP02 here. `config.dat` is read by key, so a woodbuoy's
stored values follow the move.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| BAP01 | BARO_SENSOR_ENABLE | false | Enable the barometer service |
| BAP02 | BARO_SENSOR_PERIODIC | 0 | Logging period (seconds), 0 = no periodic reading |
| BAP03 | BARO_SENSOR_ENABLE_TX_MODE | OFF | TX aggregation mode (the woodbuoy frame's pressure) |
| BAP04 | BARO_SENSOR_ENABLE_TX_MAX_SAMPLES | 1 | Max samples per TX |
| BAP05 | BARO_SENSOR_ENABLE_TX_SAMPLE_PERIOD | 1000ms | TX sampling interval |

## Other Sensors

These sensors follow the same ENABLE / PERIODIC / TX_MODE pattern. All require their respective `ENABLE_*` build flag.

**Ambient Light (LTR-303)** — Keys: LTP01-LTP06. Measures luminosity in lumens.

**pH Sensor (OEM)** — Keys: PHP01-PHP06. Measures pH value.

**Sea Temperature (RTD or TSYS01)** — Keys: STP01-STP06. High-precision ocean temperature.

**Conductivity-Depth-Temperature (CDT)** — Keys: CDP01-CDP05. Multi-parameter oceanographic sensor.

**Camera** — Keys: CAP01-CAP06 (CAP06 on `CAM_CONTROL=UART` builds only). Triggers an external camera on surfaced or accelerometer wakeup events.

## Mortality Detection (RSPB)

Requires `ENABLE_MORTALITY_SENSOR` at build time (auto-enabled on RSPB). Combines accelerometer activity, body temperature, and GPS stationarity to compute a mortality confidence percentage (0-100%) transmitted in every satellite sensor packet.

**WARNING:** Mortality detection requires AXL (`AXP01=1`), Thermistor (`THP01=1`), and GNSS (`GNP01=1`) to be enabled and active. If any sensor is disabled, the algorithm works with partial data only (biased toward ALIVE). The RSPB build script enables all three by default.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| MTP01 | MORTALITY_ENABLE | false | Enable mortality detection. When false, service is disabled, zero CPU/flash impact. |
| MTP02 | MORTALITY_ACTIVITY_THRESH | 10 | **Activity threshold (0-255).** BMA400 activity score below which the bird is considered immobile. At rest: ~0-5, walking: ~20-50, flying: ~100+. |
| MTP03 | MORTALITY_TEMP_THRESH | 25.0 | **Body temperature threshold (°C).** Below this = hypothermic. Live bird body temp ~38-42°C. Dead bird converges to ambient (~10-25°C). |
| MTP04 | MORTALITY_GPS_DISTANCE_THRESH | 50 | **Stationarity threshold (meters).** If GPS position moved less than this since last session AND speed < 0.1 m/s, bird is considered stationary. |
| MTP05 | MORTALITY_CONFIRM_DAYS | 3 | **Confirmation period (days).** Number of consecutive days with confidence >= 80% before status transitions to CONFIRMED. |
| MTP06 | MORTALITY_DUTY_CYCLE_MODULO | 0 | **Duty cycle when confirmed.** Replaces BOOT_COUNTER_MODULO when mortality is confirmed. **0 = disabled** (never modify duty cycle, just report confidence). Set > 0 to opt in. |
| MTP07 | MORTALITY_ORIGINAL_MODULO | 0 | **Backup modulo (read-only).** Auto-saved when mortality first confirmed. Used to restore original duty cycle on recovery. |

---

# Power Management (RSPB / TPL5111)

**TPL5111-gated parameters (RSPB only)** — PWP01, PWP02, PWP03, PWP04 are only implemented on `EXTERNAL_WAKEUP` builds. Their slots are reserved on all boards for stable indexing, but `PARML` omits them and `PARMW` rejects them on non-RSPB targets. They control the duty cycling behavior. See [RSPB Behavior](https://github.com/arribada/linkit-v4-core/wiki/12-%E2%80%90-RSPB-Mortality-Tracker) for the full description.

**Cross-board parameters** — PWP05 (`SHUTDOWN_NTIME_SAT`), PWP06 (`LAST_KNOWN_RTC`) and PWP07 (`LAST_TIME_SYNC`) are exposed on all builds. The powerdown semantics differ by board (see PWP05 note below).

| Key | Name | Default | Availability | Description |
|-----|------|---------|--------------|-------------|
| PWP01 | SHUTDOWN_TIMER | 0 | RSPB only | **Safety shutdown timer (seconds).** Maximum time the device stays awake per cycle. When this timer expires, the device powers down regardless of what it's doing. 0 = disabled. **RSPB recommended: 600s (10 min).** Prevents stuck sessions from draining the battery. |
| PWP03 | BOOT_COUNTER_MODULO | 2 | RSPB only | **Active cycle frequency.** The device runs an active cycle (GNSS + TX) every Nth TPL5111 wakeup. Intermediate wakeups just increment the counter and power off (~50ms). **Effective cycle period = WAKEUP_PERIOD × BOOT_COUNTER_MODULO.** With default 3600s × 2 = 2h. RSPB typical: 4 (~7h) or 5 (~8.75h). |
| PWP05 | SHUTDOWN_NTIME_SAT | 0 | All boards | **TX count before powerdown.** After sending this many satellite messages, the device calls `PMU::powerdown()`. 0 = disabled (only SHUTDOWN_TIMER controls session end). RSPB typical: 3-5. **Powerdown semantics depend on the board:** on RSPB, `MCU_DONE` is pulsed so the TPL5111 cuts VSYS (true power-off). On LinkIt V4 (SMD/KIM/LoRa), `PSEUDO_POWER_OFF` triggers a soft reset via `GPREGRET` — the device reboots into the pseudo power-off path and waits for reed switch re-engagement before starting another session. |
| PWP06 | LAST_KNOWN_RTC | 0 | All boards | **Flash-persisted RTC (read-only).** Updated on every GNSS session power-off, PMU powerdown, and RTCW command; the first GNSS synchronisation of each boot is committed to flash. On RSPB: used by the pseudo-RTC chain (`last_rtc + WAKEUP_PERIOD`) and therefore holds the instant the last run **booted** (the TPL5111 period runs wake to wake). On LinkIt V4: restored directly at boot — raised to the timestamp of the persisted GNSS DBD when that is newer — to enable MGA-ANO GNSS assistance and faster TTFF. |
| PWP07 | LAST_TIME_SYNC | 0 | All boards | **Last trusted time setting (read-only).** Epoch (UTC, s) of the last GNSS fix or `$RTCW`. On RSPB it bounds the pseudo-RTC: `±(10 s + 5 % × time since PWP07)`, 2 % once PWP08 is learnt — the TPL5111 period being set by a resistor. 0 = never synchronised, or cleared by a wake outside the TPL (magnet, watchdog, OTA) — a fix or `$RTCW` in such a run does not re-anchor, since the TPL phase is unknown: the pseudo-RTC is declared unbounded and not used as GNSS aiding. Appended 2026-10, no version bump. |
| PWP08 | WAKEUP_PERIOD_MEASURED_MS | 0 | RSPB only | **TPL5111 period measured on this board (read-only), in ms.** Learnt from successive GNSS fixes (error of the pseudo-RTC ÷ hops since the previous fix); used by the pseudo-RTC chain instead of PWP04 once within 10 % of it. 0 = not measured yet. Reset to 0 when PWP04 is written with a **different** value. A value far from PWP04 × 1000 means the fitted resistor does not give the configured period. Appended 2026-10, no version bump. |

**Read-only:**

| Key | Name | Availability | Description |
|-----|------|--------------|-------------|
| PWP02 | BOOT_COUNTER | RSPB only | Current boot counter value since last active cycle |
| PWP04 | WAKEUP_PERIOD | RSPB only | TPL5111 wakeup period in seconds. **Writable** (PWP04); compiled default `3600` via `build_rspb.sh` (`WAKEUP_PERIOD`). MUST match the fitted TPL5111 timing resistor — the firmware uses it to advance the pseudo-RTC between wakeups. |

---

# LED

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| LDP01 | LED_MODE | HRS_24 (1) | **Internal RGB LED behavior.** **OFF (0)**: LED always off — recommended for bird trackers (invisible, saves energy). **HRS_24 (1)**: LED active for the first 24 hours after boot — useful for initial deployment verification, then auto-disables. **ALWAYS (3)**: LED always active — useful for development and testing. Note: HRS_24 / ALWAYS only light the LED **during active events** (TX in progress, GNSS on, surface/dive transitions). Between events the LED is off — there is no "constantly lit" mode. |
| ~~LDP02~~ | ~~EXT_LED_MODE~~ | — | **DEPRECATED (slot 117 reserved).** External LED was an Icoteq Horizon / Artic-R2 era through-pot indicator. `EXT_LED_PIN` is **not wired** on LinkIt V4 or RSPB, so the param had no visible effect. Slot kept reserved (hidden from DTE PARMR/PARMW) for flash-layout backward compat. Old configs that still write LDP02 are silently ignored. |
| LDP03 | LED_HRS24_RTC_CUTOFF | 0 (unset) | **RTC epoch at which the HRS_24 window expires** (DATESTRING / time_t). Auto-set by `GPSService` at the first valid GNSS fix to `(GNSS RTC + 24h)`, then read by `ledsm.cpp` to gate LEDs in HRS_24 mode. **Effective only on EXTERNAL_WAKEUP boards (RSPB)** — needed there because `system_timer` resets on every TPL5111 hard wake-up, so an uptime-based window would never expire. On regular boards (LinkIt) the HRS_24 window is `system_timer->get_counter() < 24h` and LDP03 is neither written nor read. `0` = not yet anchored (first fix pending); HRS_24 mode keeps LEDs visible until the anchor is set. |

---

# Debug

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| DBP01 | DEBUG_OUTPUT_MODE | depends on build | **Debug log output interface.** Default depends on the build type — see below. **UART (0)**: Debug output on the J3 UART connector at 460800 baud. Default for RSPB Debug builds (no USB). Requires a USB-to-UART adapter. **USB_CDC (1)**: Debug output on the USB connector as a virtual serial port. Default for LinkIt V4 Debug builds (KIM, SMD, LoRa). Connect at 115200 baud 8N1. **BLE_NUS (2)**: Debug output over Bluetooth (Nordic UART Service). Available on all boards. Use nRF Connect app or `pylinkit --log`. **NONE (3)**: No debug output — **default for Release builds** (`CMAKE_BUILD_TYPE=Release` defines `NDEBUG`). UART/USB/BLE debug init is skipped entirely (`console_log = nullptr`), reducing idle power from ~1.9mA to ~10µA. `system.log` flash filesystem logging is unaffected and can be retrieved via BLE in configuration mode. |

> **Default value depends on build flavor** (see `ports/nrf52840/main.cpp`):
> - `NDEBUG` defined (CMAKE_BUILD_TYPE=Release) → **NONE (3)** on every board. Field default.
> - Debug build on RSPB → **UART (0)**
> - Debug build on LinkIt V4 (KIM/SMD/LoRa) → **USB_CDC (1)**
>
> The compile-time default can be overridden at runtime via `PARMW,DBP01,<mode>`. The override persists in flash. See [Building § Release build behaviour](03-‐-Building.md#release-build-behaviour--debug-output-is-off-by-default).

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| DBP02 | SYSTEM_LOG_LEVEL | INFO (3) | **Which lines the flash journal (`system.log`) keeps.** Since 2026-10. **INFO (3)**: one line per step (boot, state change, dive and surfacing, GNSS session, each transmission) plus every warning and error — what every earlier firmware wrote. **WARN (2)**: warnings and errors only; for a tag nobody will read again, a nominal day then writes almost nothing (3 lines in the simulated turtle day, against ~1250 at INFO). **ERROR (1)**: errors only. **OFF (0)**: nothing. Applies on every board and build. The **boot record is always written** — firmware version, reset cause, crash backtrace — because the level only takes effect at PreOperational entry; a value written over DTE applies when the tag leaves configuration. **The console is never filtered**, and neither is any other log (GNSS, sensors, SWS). Lower levels change what is recorded, never what the tag does. |

---

# Certification Test

These parameters are used for Argos TX certification and testing. Not used in normal operation.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| CTP01 | CERT_TX_ENABLE | false | **Enable certification TX mode.** The device repeats a fixed payload for TX power and frequency certification. It bypasses the `ARGOS_MODE` dispatch entirely — certification runs with `ARGOS_MODE=OFF` — and while it is set, GNSS is forced off and Argos RX is suppressed. It still respects the critical-battery and rate-limit gates. ⚠️ **Broken between 2025-07 and 2026-08**: the flag switched the service on and silenced GNSS, but nothing scheduled a burst, so the device sat awake, deaf and mute. Fixed, with tests. |
| CTP02 | CERT_TX_PAYLOAD | 27 bytes 0xFF | **Certification TX payload.** Fixed hex-encoded data transmitted in certification mode. |
| CTP03 | CERT_TX_MODULATION | LDA2 (1) | **Certification modulation.** 0 = LDK, 1 = LDA2, 2 = VLDA4. |
| CTP04 | CERT_TX_REPETITION | 60s | **Certification TX interval.** Seconds between certification bursts; the first one fires immediately. Values above ~49.7 days are clamped (the delay is computed in 32-bit milliseconds and used to wrap into a near-immediate retransmit — same class of bug as RLP02 above). |

---

# Adaptive Modulation & Radio Configuration

Per-modulation radio configurations and adaptive modulation control. When adaptive modulation is enabled, the firmware auto-selects LDK/LDA2/VLDA4 based on packet type.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| ARP51 | ARGOS_RADIOCONF_LDK | (device-specific) | **LDK radio configuration.** 16-byte hex string for LDK modulation parameters from Kineis. |
| ARP52 | ARGOS_RADIOCONF_LDA2 | (device-specific) | **LDA2 radio configuration.** 16-byte hex string for LDA2 modulation parameters from Kineis. |
| ARP53 | ARGOS_RADIOCONF_VLDA4 | (device-specific) | **VLDA4 radio configuration.** 16-byte hex string for VLDA4 modulation parameters from Kineis. |
| ARP54 | ARGOS_ADAPTIVE_MODULATION | false | **Adaptive modulation enable.** When ON, firmware auto-selects modulation (LDK/LDA2/VLDA4) based on packet type. When OFF, LDA2 is used for all packets. |

---

# Surfacing Burst

Parameters for the Surfacing Burst mode (ARP01=5). See [Underwater & Behavioral Modes](13-%E2%80%90-Underwater-and-Behavioral-Modes) for detailed session timeline.

## Doppler Phase

| Key | Name | Default | Range | Description |
|-----|------|---------|-------|-------------|
| ARP40 | SURFACING_BURST_INIT_S | 5 | 1-120 | **Initial Doppler interval (seconds).** Delay before the 2nd Doppler message. 1st message is always immediate. |
| ARP41 | SURFACING_BURST_STEP_S | 1 | 0-60 | **Interval increment per message.** Each subsequent Doppler adds this to the interval. 0 = fixed interval. |
| ARP42 | SURFACING_BURST_MAX_S | 30 | 5-600 | **Maximum Doppler interval cap (seconds).** Progressive interval is capped at this value. |
| ARP43 | SURFACING_BURST_MAX_MSG | 0 | 0-255 | **Maximum Doppler messages.** 0 = unlimited. When reached, Doppler phase stops even without GNSS fix. Recommended: 5-10 for sea turtles. |

---

# SMD Module Configuration

Parameters specific to the SMD satellite module hardware (`ARGOS_SMD=ON` builds only).

**Power management:** The SMD module is fully **powered off** (`SAT_PWR_EN=LOW`) between communication sessions. The LPM mode only affects idle waits *within* a session (e.g., between consecutive TX in a surfacing burst). At the end of each session, the host cuts power to the SMD.

| Key | Name | Default | Range | Description |
|-----|------|---------|-------|-------------|
| ARP60 | SMD_LPM_MODE | 0x01 | 0x01-0x1F | **SMD low-power bitmap for idle waits inside a session** (slot 214, readable and writable on `ARGOS_SMD=ON` builds). LinkIt encoding: `0x01`=NONE, `0x02`=SLEEP, `0x04`=STOP, `0x08`=STANDBY, `0x10`=SHUTDOWN. Applied when `ArgosTxService` initialises and written to the SMD (`write_lpm()`, SPI or `AT+LPM`) at each SMD power-on, unless the value is `0x01`, in which case nothing is written and the SMD keeps its own build default. **Warning, known defect in current firmware:** the value is sent unchanged, but the SMD firmware uses a different encoding (see table below), so every value other than `0x01` selects a different mode than its name. Keep `0x01` until the fix is released. |

**SMD firmware LPM encoding** (same in SMD firmware main and v2, AT and SPI): `0x00`=NONE, `0x01`=SLEEP, `0x02`=STOP, `0x04`=STANDBY, `0x08`=SHUTDOWN. The LinkIt bitmap is the SMD bitmap shifted left by one bit. The SMD treats the value as a mask of allowed modes: when its stack asks for a mode that is not allowed, it falls back to the next shallower allowed mode, or stays fully active if there is none. While the wake-up line is HIGH and the mask allows STANDBY or SHUTDOWN, the SMD does not enter any low-power mode.

**What current firmware actually does with each ARP60 value (LinkIt V4, wake-up pin present):**

| ARP60 | Byte sent to SMD | SMD reads it as | WKUP released in idle? | Result |
|-------|------------------|-----------------|------------------------|--------|
| `0x01` | none (write skipped) | module build default (main: SLEEP; v2: `0x0F`) | no | WKUP stays HIGH during the session, so no STANDBY/SHUTDOWN (and with the v2 default, no low-power mode at all). Safe, recommended. |
| `0x02` | `0x02` | STOP only | no | STOP can be entered even with WKUP HIGH; SLEEP requests are not honoured (module stays active). Over SPI the first transaction after STOP can be lost (driver retries). |
| `0x04` | `0x04` | STANDBY only | no | WKUP never released, so STANDBY is not entered, and no other mode is allowed. No effect in practice. |
| `0x08` | `0x08` | SHUTDOWN only (rejected by SMD builds without SHUTDOWN support, which then keep their default bitmap) | yes | SMD can enter SHUTDOWN (or STANDBY from its default bitmap) during idle lingering. Wake is a cold boot; the host waits only 50 ms and does not rewrite TCXO/LPM. Avoid. |
| `0x10` | `0x10` | SPI: invalid, rejected (warning logged). UART: masked to `0x00` (NONE) and accepted | yes | SPI: module keeps its default bitmap (v2: `0x0F`), so it can enter STANDBY/SHUTDOWN with WKUP LOW. UART: module stays active. Avoid. |

On RSPB V1 (no wake-up pin in the firmware BSP, SMD deep sleep not used) bits `0x08`/`0x10` are masked off by the driver, but `0x04` is still sent and read by the SMD as STANDBY with no host wake-up line. Keep `0x01` on RSPB.

### SPI / UART Commands

| Interface | Read | Write |
|-----------|------|-------|
| SPI | `0x11` → 1 byte bitmap | `0x12` (REQ) → ACK, then `0x13` + bitmap |
| UART | `AT+LPM=?` → `+LPM=0xNN` (v2 with a forced mode: `+LPM=0xNN,0xFF`) | `AT+LPM=0xNN` → `+OK` (hex only) |

Values on the wire are in the **SMD firmware encoding**: `0x00`=NONE, `0x01`=SLEEP, `0x02`=STOP, `0x04`=STANDBY, `0x08`=SHUTDOWN. They differ from the LinkIt `ARP60` encoding (see ARP60 above).

### Wakeup Pin (STANDBY/SHUTDOWN only)

LinkIt V4 only in the current firmware. RSPB V1: the BSP defines no `SAT_EXTWAKEUP` and SMD deep sleep is not used (whether PB3 is routed on the V1 PCB is still to be checked). RSPB V2 routes PB3, but there is no RSPB V2 BSP in the firmware yet. The nRF drives `SAT_EXTWAKEUP` (nRF P0.30, pull-down) to SMD pad P23 = PB3 (WKUP3, shared with SWO). PB3 is a level signal: while it is HIGH the SMD never enters STANDBY or SHUTDOWN; a rising edge wakes it from STANDBY/SHUTDOWN, and that wake is a cold boot of the STM32WL. When `ARP60` (LinkIt encoding) includes STANDBY (0x08) or SHUTDOWN (0x10), the driver uses the pin as follows:
- **idle_enter**: WKUP LOW → SMD can sleep between TX
- **idle_exit**: WKUP HIGH + 50ms delay → SMD wakes before next TX
- **power_on**: WKUP HIGH → ensure wake from cold start
- **stopped**: WKUP LOW → release before power cut
- WKUP is lowered in idle only when no packet is already queued, so the normal surfacing path (packet queued before power-on) never releases it.

> **Note:** after a STANDBY/SHUTDOWN wake the SMD has cold-booted: RAM settings (TCXO warm-up, forced LPM, and after SHUTDOWN the allowed LPM bitmap) are back to defaults, and the SMD firmware recommends waiting about 100 ms or polling `AT+PING=?` before talking to it. Current LinkIt firmware waits 50 ms and does not rewrite them. With current firmware, also note that `ARP60=0x08` is sent untranslated and selects SMD SHUTDOWN (see ARP60).
>
> **Warning:** the STANDBY wake path has not been validated on hardware. During a bench test (2026-09) an SMD that had accepted STANDBY stopped answering on SPI until it was power-cycled. Do not enable STANDBY/SHUTDOWN on deployed units.

---

# RSPB Configuration

RSPB-specific parameters (only on `BOARD=RSPB` builds).

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| RSP01 | RSPB_PACKET_FORMAT | 0 | **RSPB packet format.** 0 = RSPB Long (LDA2, 192-bit frame: 181 data + 3 reserved + 8-bit CRC, full sensors + AXL XYZ), 1 = RSPB Short (LDK, 122 bits, compact). |

---

# LoRa RAK3172 Configuration

These parameters are only available on `LORA_RAK3172=ON` builds (LinkIt V4 LoRa). They configure the RAK3172-SiP LoRaWAN module.

## Network Credentials

| Key | Name | Description |
|-----|------|-------------|
| LRP01 | LORA_DEVEUI | **Device EUI (read-only).** 16 hex chars. Unique identifier burned into the RAK3172 module. Cannot be changed. |
| LRP02 | LORA_APPEUI | **Application EUI.** 16 hex chars. Provided by the LoRaWAN network server (e.g., TTN, Chirpstack). |
| LRP03 | LORA_APPKEY | **Application key.** 32 hex chars. Secret key for OTAA join. Must match the network server configuration. |
| LRP04 | LORA_DEVADDR | **Device address** (ABP mode). 8 hex chars. |
| LRP05 | LORA_APPSKEY | **Application session key** (ABP mode). 32 hex chars. |
| LRP06 | LORA_NWKSKEY | **Network session key** (ABP mode). 32 hex chars. |

## Radio Configuration

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| LRP07 | LORA_NJM | 1 (OTAA) | **Network join mode.** 0 = ABP (pre-provisioned keys), 1 = OTAA (over-the-air activation). OTAA is recommended for most deployments. |
| LRP08 | LORA_BAND | 4 (EU868) | **Frequency band.** 0=EU433, 1=CN470, 2=RU864, 3=IN865, 4=EU868, 5=US915, 6=AU915, 7=KR920, 8=AS923-1, 9=AS923-2, 10=AS923-3, 11=AS923-4. Must match your regional regulations. |
| LRP09 | LORA_CLASS | 0 (A) | **LoRaWAN class.** 0=A (uplink-initiated, lowest power), 1=B (beacon-synchronized), 2=C (continuous RX). Class A is recommended for battery-operated wildlife trackers. |
| LRP10 | LORA_DR | 3 (SF9) | **Data rate.** 0=SF12 (longest range, lowest throughput), 5=SF7 (shortest range, highest throughput). DR3 (SF9) is a good compromise for wildlife tracking payloads. **Auto-bumped at boot** to the minimum DR that fits the active packet config — e.g. if CloudLocate MEAS50 (`GNP45=2`, `GNP46=2`) is enabled and `LORA_DR=0`, the driver forces DR≥3 and logs a WARN. See [12 — LoRa § DR Trade-offs](12-‐-LoRa-Communication.md#dr-trade-offs-for-turtle-deployments). |
| LRP11 | LORA_ADR | false | **Adaptive data rate.** Let the network server optimize the data rate based on signal quality. Useful in fixed deployments, less predictable for mobile wildlife trackers. |
| LRP12 | LORA_TXP | 0 | **TX power index.** 0 = maximum power (14 dBm for EU868). Higher index = lower power. |
| LRP13 | LORA_CFM | false | **Confirmed uplinks.** Request server acknowledgment for each message. Increases reliability but uses more airtime and battery (downlink RX windows). |
| LRP14 | LORA_FPORT | 2 | **Application FPort.** LoRaWAN port number (1-223). Used by the server to route messages to the correct application handler. |
| LRP15 | LORA_LP_MODE | 1 (standby) | **RAK3172 low-power mode.** 0 = stop mode (deepest sleep, slower wake), 1 = standby mode (faster wake, slightly higher idle current). |

---

# Rolling TX Rate Limiter (Plan 1 step 2)

Hard cap on Argos TX inside a sliding time window. Disabled by default.
Applies uniformly to **every** TX — including the first ping of a
`SURFACING_BURST` cycle. The battery-saving guarantee deliberately takes
precedence over the §5.3 first-TX-fast objective (CLAUDE.md). State persists
in `.noinit` RAM with CRC16: survives soft reset, resets on real power cut.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| RLP01 | RATE_LIMIT_EN | false | Master enable. |
| RLP02 | RATE_LIMIT_WINDOW_S | 3600 | Sliding window size in seconds. |
| RLP03 | RATE_LIMIT_MAX_TX | 10 | Max TX inside the window. Bounded **0..128** (ring buffer cap, bumped 32 → 128 in `143aedc9` for multi-day rolling windows). 0 disables the cap. Noinit footprint grew 256 → 1024 bytes. |

When the cap is hit, the scheduler reschedules the next TX to the moment the
oldest in-window entry rolls out (`oldest + WINDOW_S`).

# Hauled vs At-Sea Mode (Plan 1 step 3)

Auto-detects hauled-out animals from how long they have been continuously dry,
counted from their last surfacing (a long dive is not a dry spell). When
engaged, substitutes a narrow set of communication-side params (Argos mode,
TX interval, GNSS enable, GNSS strategy) — clones the LOW_BATTERY override
pattern. Priority cascade: **LOW_BATTERY > HAULED > OUT_OF_ZONE > NORMAL**.

Detection logic:
- AT_SEA → HAULED: dry now, and `(now - dry_since_rtc) > HAULED_IDLE_THRESHOLD_H × 3600`,
  `dry_since_rtc` being the last surfacing. A tag never seen in the water stays AT_SEA.
- HAULED → AT_SEA: `HAULED_RETURN_EVENTS` consecutive dive events (hysteresis)

State (in-hauled flag, counters, stamps) persists in `.noinit` RAM with CRC16 and a
layout tag. After a reset HAULED cannot engage until the SWS detector has reported
again (it does at its start). Cold boot conservatively resets to AT_SEA — the device
waits for evidence before substituting battery-saving params.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| HMP00 | HAULED_DETECT_EN | false | Master enable. |
| HMP01 | HAULED_IDLE_THRESHOLD_H | 24 | Hours continuously dry, since the last surfacing, before declaring HAULED. |
| HMP02 | HAULED_RETURN_EVENTS | 3 | Consecutive dives to return AT_SEA. |
| HMP10 | HAULED_ARGOS_MODE | LEGACY | Override `ARGOS_MODE` while hauled (uses same encoding as `ARP01`). **Restricted in `49687eec`** to `{LEGACY, DUTY_CYCLE, DOPPLER, PASS_PRED}` — SURFACING_BURST is silently auto-promoted to LEGACY at config read for legacy persisted configs; DTE PARMW rejects value 5. |
| HMP11 | HAULED_TR_NOM | 7200 | Override `TR_NOM` (TX interval, seconds) while hauled. |
| HMP12 | HAULED_GNSS_EN | false | Override `GNSS_EN` while hauled. |
| HMP13 | HAULED_GNSS_STRAT | 1 (REUSE_LAST) | GNSS strategy (`BaseGnssStrategy`): 0=FRESH (acquire new fix), 1=REUSE_LAST (use cached fix up to `GNP50` age), 2=OFF (Doppler-only). When OFF, `HMP12` is ignored. |

# Moored vs Underway Mode (2026-08, Cyprus boat tracker)

Auto-detects a stationary vessel — alongside, at anchor, on a mooring buoy —
and stretches both the GNSS acquisition period and the TX interval while it
stays put. Same override shape as HAULED above, so the priority cascade becomes
**LOW_BATTERY > HAULED > MOORED > OUT_OF_ZONE > NORMAL**. MOORED sits above
OUT_OF_ZONE on purpose: a vessel lying still far from its zone should stay
economical.

**Why the GNSS period and not just the TX interval.** On this platform a GNSS
acquisition (M10Q, ~25-30 mA for 10-60 s) costs 10 to 100× more than a LoRa TX
(~120 mA for ~100 ms). Throttling transmissions alone saves almost nothing —
the acquisitions are the bill. `MRP05` is the parameter that actually moves the
battery; `MRP06` mostly buys back ETSI duty-cycle headroom.

Detection logic (`core/services/moored_mode_service.cpp`):
- UNDERWAY → MOORED: `MOORED_ENTER_FIXES` consecutive fixes within
  `MOORED_RADIUS_M` of a **fixed reference anchor**.
- MOORED → UNDERWAY: one fix outside the radius, **or** a fix reporting
  `gSpeed > 1 m/s` (`MooredModeService::UNDERWAY_SPEED_MMS`, a hard "manifestly
  under way" exit), **or** `MOORED_EXIT_EVENTS` accelerometer wake-ups
  (debounced by `MOORED_AXL_HOLDOFF_S`).

The reference anchor is **not** re-centred while the vessel is stationary, and
that is the whole point: a boat creeping 30 m per fix stays "inside the radius"
relative to its previous position forever, but accumulates against a fixed
point and eventually crosses it. Re-centring on every fix would let the anchor
follow a dragging vessel out of the bay while still reporting "moored". The
anchor is replanted only when a fix is judged to be movement.

Only `GPSEventType::FIX` feeds the classifier. Fastloc, CloudLocate and
degraded PVT carry accuracy far coarser than a sensible `MRP01`, and would read
as movement on a boat that never left its berth.

State (flag, anchor, counters) persists in `.noinit` RAM with CRC16. Cold boot
conservatively resets to UNDERWAY — the device waits for evidence before
substituting battery-saving params.

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| MRP00 | MOORED_DETECT_EN | false | Master enable. While false the classifier accumulates no state at all, so every existing deployment is byte-identical. |
| MRP01 | MOORED_RADIUS_M | 150 | Stationarity radius (metres, 10..10000) around the reference anchor. Floored at 10 m in firmware — below that, GNSS noise alone on a stationary receiver reads as movement and the tracker never settles. |
| MRP02 | MOORED_ENTER_FIXES | 3 | Consecutive stationary fixes before MOORED engages. The very first fix of a deployment only plants the anchor and counts for nothing. |
| MRP03 | MOORED_EXIT_EVENTS | 2 | Accelerometer wake-ups needed to leave MOORED. 1 would trip on a single wave. |
| MRP04 | MOORED_AXL_HOLDOFF_S | 900 | Minimum interval between two wake-up-driven exits, 0..86400 s. **Do not set to 0 on the water**: swell trips the accelerometer, every trip costs a GNSS acquisition (via `GNP26`), and the economy evaporates. 0 is a bench-only setting. Capped at 24 h — a hold-off longer than `MRP05` is pointless, the scheduled acquisition catches the movement first. |
| MRP05 | MOORED_DLOC | 3600 (1 h) | GNSS acquisition period while moored — substitutes `ARP11` (`DLOC_ARG_NOM`). Same AQPERIOD code table as `ARP11`, so 1 h / 2 h / 3 h / 4 h / 6 h / 12 h / 24 h are all available. |
| MRP06 | MOORED_TR_NOM | 3600 | TX interval while moored — substitutes `ARP05` (`TR_NOM`). Shares `TR_NOM`'s 30 s floor but not its 1200 s ceiling; going well beyond it is the point. **Hard-capped at 86400 s (24 h)**, and not for cosmetic reasons: `LoRaTxScheduler::schedule_periodic()` walks forward in `period_ms` steps under an `elapsed <= 24 h` budget, so a period above 24 h overshoots in a single step and the search exits through its "no schedule found" throw — no TX planned at all. Reachable only when the candidate start time lands in the past (an RTC jump forward on GNSS sync is the realistic trigger); it could never happen before because `TR_NOM`'s own maximum is 1200 s. The cap also bounds a sealed tracker's worst-case silence to one day. |
| MRP07 | MOORED_GNSS_EN | true | Keep acquiring GNSS while moored. Only ever **narrows** the effective enable — a deployment with `GNP01=0` or certification mode active is never switched back on. Setting it false makes the accelerometer the *only* movement oracle: a vessel under tow, or drifting on a failed mooring with little vibration, would keep reporting its stale anchor. |
| MRP08 | MOORED_TX_LAST_POS | true | LoRa only. The moored heartbeat carries the last known position instead of a battery-only STATUS frame. Same SENSOR packet the backend already decodes — no format change. See [12 — LoRa Communication](12-‐-LoRa-Communication.md). |
| MRT01 | MOORED_STATE | 0 | **Read-only** (via `$STATR`). 0 = UNDERWAY, 1 = MOORED. The only way to ask a sealed tracker whether it believes it is moored. |

## Leaving MOORED is existing, proven firmware

No new code drives the exit path, which is deliberate — it is the part whose
failure would lose track of a boat:

1. The BMA400 GEN1 wake-on-motion interrupt fires (~3.5 µA sentinel).
2. `GNSS_TRIGGER_ON_AXL_WAKEUP` (**GNP26**) turns it into an immediate GNSS
   acquisition (`GPSService::service_is_triggered_on_event`).
3. The resulting fix lands outside `MRP01` → the classifier exits.
4. `LoRaTxService::notify_peer_event` already reschedules an immediate TX on a
   valid GNSS fix in LEGACY / DUTY_CYCLE.

**So `GNP26=1` and `AXP01=1` are effectively mandatory** for a deployment
running `MRP05` at hours. Without them the only way out of MOORED is the next
scheduled acquisition — up to `MRP05` of latency before anyone sees the vessel
move.

A false accelerometer exit is cheap by construction: it costs **one** GNSS
acquisition, which re-observes the vessel as stationary and re-enters MOORED
after `MRP02` fixes. That asymmetry is why `AXP03`/`AXP04` can be set
aggressively — but they still need calibrating above the berth's roll (see the
`%MOORED` bench command in the LoRa page).

## Configuring moored mode

Three things have to be true before the mode is safe to enable, and they are
easy to get wrong in a way that is silent until the boat is at sea.

1. **The accelerometer must be armed.** `AXP03` (wake threshold) defaults to
   **0.0**, and `AXLSensorService::sensor_init()` installs the wake-up handler
   only when threshold **and** duration are both non-zero and `AXP01=1`. Leave
   `AXP03` at its default and there is no sentinel at all — the only way out of
   MOORED becomes the next scheduled acquisition, i.e. up to `MRP05` of blind
   time. Set `AXP01`, `AXP03`, `AXP04` **and** `GNP26=1` before `MRP00=1`.
2. **GNSS must stay on** (`MRP07=1`) unless you have a specific reason. It is
   what notices a vessel dragging its mooring or under tow — motion an
   accelerometer barely registers.
3. **The base cadence must be the *under way* cadence.** `ARP05`/`ARP11` are what
   the tracker uses when moving; `MRP06`/`MRP05` replace them only while moored.
   A common mistake is to set the slow values in the base params and the fast
   ones in `MRP*` — which gives exactly the opposite of the intended behaviour.

### Order of operations

Write the sentinel first, the master switch last. In between, the tracker
behaves exactly as before.

```
# --- 1. Base cadence: what the boat does UNDER WAY -----------------------
PARMW ARP01 2      # ARGOS_MODE = LEGACY (periodic)
PARMW ARP05 60     # TR_NOM       = 60 s  TX   under way
PARMW ARP11 60     # DLOC_ARG_NOM = 60 s  GNSS under way

# --- 2. Sentinel: accelerometer + its GNSS trigger -----------------------
PARMW AXP01 1      # AXL_SENSOR_ENABLE — sentinel, NOT a payload
PARMW AXP03 0.15   # wake threshold (g) — MUST be non-zero, calibrate on the boat
PARMW AXP04 5      # wake duration (samples)
PARMW GNP26 1      # GNSS_TRIGGER_ON_AXL_WAKEUP -> immediate acquisition
PARMW AXP05 0      # AXL_SENSOR_ENABLE_TX_MODE = OFF (keep the frame small)

# --- 3. Moored behaviour -------------------------------------------------
PARMW MRP01 150    # radius (m)
PARMW MRP02 3      # stationary fixes to engage
PARMW MRP03 2      # accelerometer wake-ups to leave
PARMW MRP04 900    # anti-flapping hold-off (s)
PARMW MRP05 3600   # GNSS every 1 h while moored
PARMW MRP06 3600   # TX   every 1 h while moored
PARMW MRP07 1      # keep fixing while moored
PARMW MRP08 1      # heartbeat carries the last known position

# --- 4. Arm it -----------------------------------------------------------
PARMW MRP00 1
```

`AXP05` staying at OFF is not about the accelerometer costing power — it is
about frame size. Enabling `AXP01` alone already takes the largest sensor packet
from 106 bits (14 B) to 173 bits (22 B); that is still far below the 51 B
threshold at which the RAK3172 driver bumps the data rate, so `LRP10`
(`LORA_DR`) is left alone. Adding the accelerometer to the TX payload on top of
other sensors is what risks crossing it.

### Choosing the radius (MRP01)

`MRP01` must sit **above** the receiver's own scatter at the berth and **below**
the distance at which you would want to know the boat has moved.

| | Consequence |
|---|---|
| **Too small** (< ~50 m) | GNSS noise alone reads as movement. The counter resets constantly, MOORED never engages, and you pay the full under-way cadence forever — with no error anywhere. Symptom: `%MOORED` shows `still=` oscillating between 0 and 1. |
| **Too large** (> ~300 m) | The vessel can leave its berth, cross the marina and still read as "moored". Departure is then only caught by the accelerometer, or by the drift accumulating past the radius. |

Two contributions to size it against:

- **Receiver scatter at rest** — typically 5-15 m with a clear sky, worse against
  a quay wall or under a flybridge. Read it directly: park the tracker, watch
  `%MOORED`'s `d_last_fix=` over a few fixes.
- **Swing radius** — a boat on a mooring or at anchor swings around its anchor
  with a radius of roughly (chain scope + boat length). 30 m of chain on a 12 m
  hull gives a ~42 m radius, i.e. **~85 m across**, and the tracker sits at the
  far end of it. The reference anchor is planted wherever the boat happened to be
  on the first fix, so the radius has to cover the full swing, not half of it.

**150 m is a good default** for a marina berth or a short mooring. Push to
250-300 m for an anchorage with long scope; drop to 75-100 m only for a
finger-pontoon berth with a clear sky, and verify the scatter first.

### Choosing the entry delay (MRP02 × ARP11)

Time to engage = `MRP02 × ARP11`. With the defaults that is 3 × 60 s = **3
minutes** of stillness before the tracker slows down.

Raise `MRP02` if the boats routinely sit still while *not* berthed — waiting at a
lock, a fuel dock, a fishing drift. Every such pause engages MOORED and costs
one accelerometer trip (or one scheduled fix) to leave again. Lowering it below 3
is rarely worth it: the entry delay is minutes, the thing it guards against is
hours.

The first fix of a deployment only plants the reference anchor and counts for
nothing, so a cold start actually needs `MRP02 + 1` fixes.

### Choosing the moored cadence (MRP05 / MRP06)

This is where the battery is. Using the corrected figures from
[12 — LoRa Communication § Power Budget](12-‐-LoRa-Communication.md#power-budget-estimate-abp--dr5--standby)
— a GNSS acquisition is ~35-210 µAh, a TX cycle ~3.3 µAh, so **one acquisition
costs 10 to 60 transmissions**:

| Cadence | GNSS/day | TX/day | Rough energy/day |
|---|---|---|---|
| 60 s (under way) | 1440 | 1440 | ~50-300 mAh |
| `MRP05` = 3600 (1 h) | 24 | 24 | ~0.8-5 mAh |
| `MRP05` = 10800 (3 h) | 8 | 8 | ~0.3-1.7 mAh |

Order of magnitude only — measure on the bench before sizing a cell. The shape
is what matters: **going from 1 min to 1 h buys ~60×; going from 1 h to 3 h buys
another 3×.** The first step is nearly free in operational terms; the second
trades away resolution you may want.

Pick `MRP05` from how long you are willing to be blind if the accelerometer
misses a departure — that is the real cost, not the battery. **1 h is the sane
default.** Go to 2-3 h only once `AXP03` has been calibrated on the water and
`%MOORED` shows the sentinel firing reliably.

`MRP05` uses the AQPERIOD code table, so only these values are accepted:
60, 120, 300, 600, 900, 1200, 1800, 2700, 3600, 7200, 10800, 14400, 21600,
43200, 86400 s. `MRP06` is free-form seconds, 30..86400.

Keeping `MRP06 == MRP05` is the usual choice: one acquisition, one frame
carrying it. Setting `MRP06 < MRP05` sends intermediate heartbeats carrying the
cached position (`MRP08`) — useful if the operator wants a liveness signal more
often than a position, and it is cheap, but it is not where the battery is.

### Choosing the accelerometer debounce (MRP03 / MRP04)

A moored vessel is never truly still: swell, wake from passing traffic, crew
moving aboard. `AXP03`/`AXP04` set what the *hardware* calls motion; `MRP03` and
`MRP04` decide what the classifier does with it.

- **`MRP03`** — wake-ups required to leave. 1 trips on a single wave. 2 is the
  default. Above 3 you start delaying real departures.
- **`MRP04`** — minimum interval between two wake-up-driven exits. This is the
  parameter that protects the battery when `AXP03` is set too sensitively:
  without it, swell would trigger an exit, an immediate GNSS acquisition, a
  re-entry, and repeat. **Never 0 on the water.** 900 s bounds the worst case to
  ~4 acquisitions/hour — still far better than the 60/hour of the under-way
  cadence, so even a badly calibrated threshold degrades gracefully rather than
  cancelling the feature.

A false exit is cheap **by design**: it costs one acquisition, which re-observes
the vessel as stationary and re-enters MOORED after `MRP02` fixes. That
asymmetry is deliberate — it means you can set `AXP03` aggressively (favouring
"never miss a departure") and pay only in occasional wasted fixes.

### Profiles

| | Marina berth | Anchorage / mooring | Battery-critical | Bench |
|---|---|---|---|---|
| `MRP01` radius | 150 | 300 | 150 | 30 |
| `MRP02` enter | 3 | 3 | 2 | 2 |
| `MRP03` exit events | 2 | 2 | 3 | 1 |
| `MRP04` hold-off | 900 | 900 | 1800 | 0 |
| `MRP05` GNSS | 3600 | 3600 | 10800 | 300 |
| `MRP06` TX | 3600 | 3600 | 10800 | 300 |
| `MRP07` GNSS on | 1 | 1 | 1 | 1 |
| `MRP08` last pos | 1 | 1 | 1 | 1 |

The **bench** column is for injection testing only (`MRP04=0` and a 30 m radius
are both unsafe on the water). The **battery-critical** column trades departure
latency for life: up to 3 h blind if the accelerometer misses the departure.

### Common misconfigurations

| Symptom | Cause | Fix |
|---|---|---|
| Never engages; `%MOORED` shows `still=` stuck at 0 or 1 | `MRP01` below the receiver's scatter at the berth | Measure `d_last_fix=` at rest, set `MRP01` above the observed spread |
| Engages, then never leaves until the next scheduled fix | `AXP03=0` (default) → no wake-up handler installed at all, or `GNP26=0` | Set `AXP01`/`AXP03`/`AXP04` **and** `GNP26=1` |
| Engages and leaves constantly; no battery saving | `AXP03` too sensitive **and** `MRP04=0` | Restore `MRP04=900`, then raise `AXP03` |
| Heartbeat carries no position (battery volts only) | `MRP08=0`, or no valid fix has ever been cached | Set `MRP08=1`; confirm at least one `GPSEventType::FIX` was logged |
| Slow cadence while under way | Slow values written into `ARP05`/`ARP11` instead of `MRP06`/`MRP05` | Base params = under way; `MRP*` = moored |
| Tracker goes quiet entirely | `MRP06 > 86400` rejected at write time, or `ARP01=0` (`ARGOS_MODE=OFF`) | Check `PARMR ARP01,MRP06` |
| Position reported from the wrong place while moored | Expected: the heartbeat carries the **last known** fix, not a live one | Lower `MRP05`, or accept it — the anchor moves as soon as the vessel does |

### Commissioning checklist

**On the bench**, with `./scripts/build_linkitv4_lora_cyprus.sh --clean --bench`
and the `%MOORED` / `%GPS` / `%SCHED` console
(see [12 — LoRa Communication](12-‐-LoRa-Communication.md#bench-validation--no-antenna-no-boat)):

- [ ] `%MOORED` reports `en=1` after `PARMW MRP00 1`
- [ ] `MRP02 + 1` injected fixes at one position → `state=MOORED`
- [ ] `%SCHED` shows the GNSS and LORATX periods actually stretched
- [ ] The heartbeat is a SENSOR frame with a position, not STATUS-PURE
- [ ] An injected fix beyond `MRP01` → `state=UNDERWAY` and an immediate TX
- [ ] `%SCHED` back to `ARP11`/`ARP05`

**On the water**, the part injection cannot cover:

- [ ] Watch `d_last_fix=` at the berth for several fixes → confirms `MRP01`
- [ ] Watch `motion=` through a swell → `AXP03` must not trip continuously
- [ ] Cast off → `state=UNDERWAY` within seconds, not at the next `MRP05`
- [ ] Berth again → `state=MOORED` after `MRP02 × ARP11`

**From the ground**, on a sealed unit: `MOORED_STATE` (**MRT01**) is read-only
via `$STATR` and reports 0 = UNDERWAY / 1 = MOORED. It is the only way to tell a
quiet-because-moored tracker from a quiet-because-broken one.

# GNSS Strategy Reuse-Last (Plan 1 step 1)

| Key | Name | Default | Description |
|-----|------|---------|-------------|
| GNP50 | GNSS_REUSE_FIX_MAX_AGE_S | 86400 | Max age (seconds) of a cached GPS fix that may be reused when `BaseGnssStrategy::REUSE_LAST` is selected (e.g. via `HMP13`). Stale fixes fall back to Doppler-only. 0 disables reuse entirely. |

---

# SMD Diagnostic (Read-only via PARMR)

Internal SMD module state, exposed read-only for field-debug. Both are persisted in flash, survive reboot, and tell the field engineer "what timing profile is currently engaged" and "what modulation was last cached".

| Key | Name | Encoding | Default | Description |
|-----|------|----------|---------|-------------|
| SMP00 | SMD_DEGRADED_MODE | UINT (0-1) | 0 | **SMD autofallback state flag.** `0` = FAST timings active (default). `1` = SAFE timings active — `SmdSat::degraded_mode_engage()` flipped this after 3 consecutive errors (cf [11 — Satellite Communication § Part D](11-‐-Satellite-Communication.md#part-d--smd-timing-fastsafe-autofallback-smd-only)). When `1`, every SMD operation uses the v4.1.4 SAFE delay constants until the retest window elapses. Persists in flash to survive WDT reset. **Writable since `29af5362`**: `PARMW SMP00=0` accepted (operator clear path — manual SAFE-mode exit); `PARMW SMP00=1` rejected (manual SAFE engagement remains under exclusive autofallback control). Lazy sync of the runtime flag from the persisted param at the top of `send()` — `SMP00=0` takes effect on next TX without reboot. |
| SMP01 | ARGOS_CACHED_MODULATION | UINT (0-2) | 0 | **Cached Argos modulation enum** mirroring `SmdArgosModulation`. `0` = LDA2 (default), `1` = LDK, `2` = VLDA4. Set by SmdSat after the credentials-dirty path writes the master RCONF and reads it back via `read_radio_conf()`. Read-only via DTE — `switch_modulation()` and `write_credentials_from_config()` are the writers. Lets field engineers verify the device boots with the expected modulation without having to attach a logic analyser. |

---

# Battery & System Status (Read-only)

These values are read via `$STATR`:

> **How often the battery is sampled.** Routine refreshes (every configuration
> read the services make, TX and GNSS logs, packet battery fields) reuse a sample
> younger than **30 min** (`BatteryMonitor::SAMPLE_MAX_AGE_MS`, the spacing the
> critical-battery confirmation already required). Until 2026-10-27 every such
> read took a new sample — a 500 ms busy-wait on KIM builds, 100 ms on SMD/LoRa —
> about 4 000 times a day on a turtle profile. A `STATR` that returns `BATT_SOC` or
> `BATT_VOLTAGE` uses a sample at most 10 s old; `SENSR` always takes a new one;
> changing `LB_THRESHOLD` / `LB_CRITICAL_THRESH` takes one at the next refresh.

| Key | Name | Description |
|-----|------|-------------|
| POT03 | BATT_SOC | Battery state of charge (%). Fuel gauge on RSPB (STC3117), estimated from voltage on LinkIt V4 via the per-chemistry LUT selected at build time (`BATTERY_CHEMISTRY`, see [Building → Battery Chemistry Profiles](https://github.com/arribada/linkit-v4-core/wiki/03-%E2%80%90-Building#battery-chemistry-profiles)). For Li-SOCl2 (`BATT_CHEM_LS17500_2P`), SOC is intrinsically coarse — prefer `BATT_VOLTAGE` for fine-grained tracking. |
| POT06 | BATT_VOLTAGE | Battery voltage in volts (e.g., 3.85). Authoritative reading; preferred over `BATT_SOC` for Li-SOCl2 deployments. |
| SYT01 | RTC_CURRENT_TIME | Current RTC value as Unix timestamp. On RSPB, this is approximate between GNSS fixes. |

> POT05 (`LAST_FULL_CHARGE_DATE`) was removed in v4.x — see the Legacy /
> Renamed parameters table at the top of this page.
