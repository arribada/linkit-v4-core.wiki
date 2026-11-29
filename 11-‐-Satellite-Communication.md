# 11 — Satellite Communication (Argos: KIM / SMD SPI / SMD UART)

Consolidated reference for the Argos satellite communication subsystem: hardware variants, TX modes, first-TX optimizations, SMD timing autofallback, and complete message formats. Replaces former pages 10 (Satellite Message Format) and 14 (Argos TX Modes).

> **Source**: [`core/services/argos_tx_service.cpp/hpp`](../../core/services/argos_tx_service.cpp), [`ports/nrf52840/core/hardware/smd_sat/`](../../ports/nrf52840/core/hardware/smd_sat/), [`ports/nrf52840/core/hardware/kim2/`](../../ports/nrf52840/core/hardware/kim2/).

---

## Table of contents

- [Part A — Hardware variants (KIM2 / SMD SPI / SMD UART)](#part-a--hardware-variants-kim2--smd-spi--smd-uart)
- [Part B — TX modes (ARP01)](#part-b--tx-modes-arp01)
- [Part C — SURFACING_BURST first-TX latency optimizations](#part-c--surfacing_burst-first-tx-latency-optimizations)
- [Part D — SMD timing FAST/SAFE autofallback](#part-d--smd-timing-fastsafe-autofallback-smd-only)
- [Part E — Override modes (Low battery, Zone, HAULED)](#part-e--override-modes-low-battery-zone-hauled)
- [Part F — Message formats (bit layouts)](#part-f--message-formats-bit-layouts)
  - [F.17 Operator decoding guide: turtle profile (SURFACING_BURST + CloudLocate + DX1)](#f17-operator-decoding-guide-turtle-profile)
- [Part G — Depth pile aggregation](#part-g--depth-pile-aggregation)
- [Part H — Decision tree: which mode to use](#part-h--decision-tree-which-mode-to-use)
- [Part I — Implementation reference (file pointers)](#part-i--implementation-reference)

---

# Part A — Hardware variants (KIM2 / SMD SPI / SMD UART)

LinKit v4 supports three Argos transmitter variants, selected at build time and **mutually exclusive**. All use the u-blox M10Q GNSS independently of the radio choice.

| Variant | Module | Bus | Protocol | CMake flag | Build script |
|---|---|---|---|---|---|
| **KIM2** | CLS KIM2 | UART | Legacy Argos (CLS) | (default, no flag) | `./scripts/build_linkitv4_kim.sh` |
| **SMD SPI** | Arribada SMD (STM32WL co-MCU) | SPI 2 MHz, Mode 0 (nRF SPIM2) | A+ Binary (64-byte full-duplex frames) | `-DARGOS_SMD=ON` | `./scripts/build_linkitv4_smd.sh` |
| **SMD UART** | Same Arribada SMD module | Async UART 9600 8N1 (nRF UARTE1). Not validated on hardware in the current release: the build uses the KIM2 RX/TX orientation, which is swapped for the SMD on LinkIt V4 | A+ Text AT commands (`AT+CMD=…\r\n`, queries `AT+CMD=?`) | `-DARGOS_SMD=ON -DSMD_UART=ON` | Manual CMake (`build_linkitv4_smd.sh` does not forward `SMD_UART`) |

Both SMD transports implement the same abstract `SmdSatCmd` interface (`ports/nrf52840/core/hardware/smd_sat/smd_sat_cmd.hpp`), so the rest of the firmware is transport-agnostic. CI matrix exposes the variants as `KIM` / `SMD_SPI` / `SMD_UART`.

## A.1 KIM2 specifics

- **Module**: CLS KIM2 (legacy Argos)
- **Transport**: UART, text protocol
- **Modulation switching**: `kim2.cpp::switch_modulation()` — STBYM (standby), TX_MOD, KMAC re-init
- **Security**: no A+ KMAC — legacy CLS protocol only
- **First-TX path**: ~1.5–2 s warm, no FAST/SAFE autofallback (timings are fixed)
- **Lifecycle**: SMD-equivalent autofallback / cold-reboot protection **does not apply** — KIM2 has no co-processor with VDD-cap state leakage
- **Buil-time signal**: no `ARGOS_SMD` define → `ARGOS_KIM2=1`

## A.2 SMD SPI specifics

- **Module**: Arribada SMD (STM32WL co-MCU)
- **Pins (LinkIt V4)**: nRF SPIM2 on P0.08 (SCK), P0.06 (MOSI), P0.07 (MISO), **chip-select on P0.09** — i.e. `GPIO_EXT_GPIO3/1/2/4`. P0.09 is also the rail enable of the BUTTON camera (`CAM_PWR_EN`, `CAM_CONTROL=BUTTON`), so **that camera cannot go on an SMD SPI build**: the driver in `smd_sat_cmd_spi.cpp` owns the pin, and CMake refuses the pairing. What the SPI transport frees is UARTE1, and that is this build's camera option: `CAM_CONTROL=UART`, the RunCam Device Protocol on P0.14 / P0.26 with the rail moved to P0.16 (see [09 — Parameters](09-‐-Parameters.md), Camera). The SMD's own UART must then no longer be wired to those two lines.
- **Transport**: SPI 125 kHz, full-duplex 64-byte frames (binary protocol A+)
- **Security**: A+ KMAC authentication with 128-bit AES seckey (`IDP13 ARGOS_SECKEY`)
- **Modulation switching**: `smd_sat.cpp::switch_modulation()` — `set_radio_conf` (the SMD writes the RCONF to flash immediately) + `save_radio_conf` (no-op on the SMD, kept for KIM compatibility) + `load_kmac_profil(1)` to reload the MAC; deferred to the next power-on if the SMD is off
- **Persisted state in SMD flash**: KMAC profile, RCONF, TX modulation — **not reloaded** at boot unless credentials or RCONF have changed (saves ~500 ms per boot)
- **First-TX path** (warm, FAST timings): ~155 ms; **cold path** (full re-init, ANO stale): ~600–900 ms; SAFE timings: ~310 ms warm / ~1.4 s cold (see Part D)
- **FAST/SAFE autofallback**: persisted via `SMP00 SMD_DEGRADED_MODE` (see Part D)
- **Cold-reboot STM32WL on every soft reset**: `SAT_PWR_EN` LOW, ~500 ms VDD-cap discharge, then re-enable. Eliminates the "INVALID_CMD cascade after soft reset" pattern (commit `6018ace9`). Cold-reboot gotcha is now invisible at runtime — still applies to flashing during development.
- **TCXO warmup** (`ARP35`, written every boot, RAM-only register): set to 0 for the first TX of each SMD power-on when the nRF die is at or above 5 °C, and for the first TX after a dive event; restored for the following TX (priority #3)
- **VPA gating**: PA rail (`SMD_VPA_PIN`, RSPB only: the LinkIt V4 BSP has no VPA control pin) driven LOW while off/idle and released to high-Z only at TX-pending — power-saving + PA-protection

## A.3 SMD UART specifics

- **Same Arribada SMD module exposed over UART** instead of SPI
- **Transport**: text-based AT commands (`AT+CMD=<params>\r\n`)
- **CMake**: `ARGOS_SMD=ON` + `SMD_UART=ON` — compile defines `SMD_UART=1` instead of `SMD_SPI=1`
- **Cmd layer**: [`smd_sat_cmd_at.hpp`](../../ports/nrf52840/core/hardware/smd_sat/smd_sat_cmd_at.hpp) instead of `smd_sat_cmd_spi.cpp`
- **Same A+ KMAC semantics** as SMD SPI; same FAST/SAFE autofallback infrastructure (the driver-level FAST/SAFE delays in `smd_sat.cpp` are shared; the SPI-level delays such as inter-frame, retry and the 150 ms READ_SPIMAC_STATE delay do not apply, the AT layer uses its own per-command timeouts)
- **Used on RSPB** (build script `build_rspb.sh`) and as an alternate LinkIt V4 build variant
- **Leaves SPIM2 and P0.09 untouched**: `SmdSatCmdAt` is instantiated instead of `SmdSatCmdSpi`, and nothing else references `SPI_SATELLITE`. It is therefore the SMD transport for the BUTTON camera (`CAM_PWR_EN` on P0.09). The UART camera cannot go here: this transport keeps UARTE1 for the module
- **The cmd_delay / cmd cascade / opcode whitelist machinery is SPI-specific** — UART variant has different ones, less prone to the SPI cascade failure mode

## A.4 Cross-variant shared parameters

All variants honor the same DTE parameter set in the `ARP*` (Argos), `IDP*` / `IDT*` (identity), `CTP*` (certification), `SMP*` (SMD diagnostic — SMD only) namespaces. See [09 — Parameters](09-‐-Parameters.md) for the full reference.

| Variant | Identity | Credentials | Radio conf | Adaptive modulation | Autofallback |
|---|---|---|---|---|---|
| KIM2 | `IDP12 ARGOS_DECID`, `IDT06 ARGOS_HEXID` | (CLS-specific) | `IDP14 ARGOS_RADIOCONF` | `ARP54` | ❌ |
| SMD SPI | Same + `IDP13 ARGOS_SECKEY` | A+ KMAC | Same + `ARP51/52/53` per-modulation | `ARP54` | ✅ (SMP00) |
| SMD UART | Same | Same | Same | `ARP54` | ✅ (SMP00) |

`SATVF` DTE command verifies that the credentials programmed in the module match the config store values (see [06 — DTE commands](06-‐-DTE-commands.md)).

## A.5 Certification mode (`CTP*`)

Certification is a bench mode, not a deployment mode: the operator sets a fixed
payload (`CTP02`), a modulation (`CTP03`) and a period (`CTP04`), and the beacon
repeats that frame so a test house can measure power and frequency.

It is deliberately **outside** the `ARP01` dispatch of Part B. Setting `CTP01=1`
is what makes the Argos TX service run even with `ARGOS_MODE=OFF`; while it is
set, `get_gnss_configuration()` forces GNSS off and `ArgosRxService` refuses to
open a receive window. The first burst fires immediately, then one every `CTP04`
seconds. The critical-battery and rate-limit gates still apply — a certification
run must not be the thing that flattens a cell.

The module is programmed with `CTP03` before each frame, like every other burst,
so a certification frame cannot go out under the RCONF a previous ordinary TX
left loaded.

> ⚠️ **Broken from 2025-07 to 2026-08.** The scheduling branch had been commented
> out, so `CTP01=1` produced a beacon that was awake (service enabled), deaf
> (RX suppressed) and mute (nothing ever scheduled a burst). If you tested
> certification on a build from that window and saw nothing, that is why. Fixed
> and covered by five tests in `tests/src/argos_tx_test.cpp`.

---

# Part B — TX modes (ARP01)

The Argos mode (`ARP01`) determines how and when satellite transmissions are scheduled. 6 modes, each suited to different deployment scenarios.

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

### How a mode is chosen, and what runs before it

Every scheduling decision goes through `ArgosTxService::service_next_schedule_in_ms()`.
The gates below run **first, in this order, for every mode** — a mode is only
reached once none of them has taken the decision away.

```mermaid
flowchart TD
  S["service_next_schedule_in_ms()"] --> G1{"Surface-cycle cooldown active?<br/>UNP20 · needs UNDERWATER_EN=1"}
  G1 -- yes --> D1["No schedule until the cooldown ends"]
  G1 -- no --> G2{"Rate limit reached?<br/>RATE_LIMIT_EN"}
  G2 -- yes --> R1["Deferred by the limiter"]
  G2 -- no --> G3{"Battery critical?<br/>LB_CRITICAL_THRESH"}
  G3 -- yes --> D2["Save params, power down"]
  G3 -- no --> G4{"Certification enabled?<br/>CTP01"}
  G4 -- yes --> C["Certification burst<br/>CTP02 payload · CTP03 modulation"]
  G4 -- no --> G5{"Prepass gating?<br/>ARP55 SAT_PREPASS_EN"}
  G5 -- yes --> P["Earliest-TX floor set<br/>to the next satellite window"]
  G5 -- no --> M
  P --> M{"ARGOS_MODE — ARP01"}
  M -- "0 OFF" --> O["No transmission"]
  M -- "1 PASS_PREDICTION" --> PP["schedule_prepass()"]
  M -- "4 DOPPLER" --> DP["schedule_doppler()"]
  M -- "5 SURFACING_BURST" --> SB["schedule_surfacing_burst()"]
  M -- "2 LEGACY / 3 DUTY_CYCLE" --> GN{"GNSS_EN — GNP01"}
  GN -- "0" --> WO["schedule_without_gnss()<br/>Doppler payload"]
  GN -- "1" --> WG["schedule_with_gnss()<br/>GNSS payload from the depth pile"]
```

> ⚠️ **The prepass floor is only read by the periodic and prepass schedulers.**
> `DOPPLER` and the `SURFACING_BURST` burst pings compute their own delay and
> bypass it, so `SAT_PREPASS_EN=1` has no effect there even though the log
> announces an alignment. It works as documented in `LEGACY` and `DUTY_CYCLE`.

## B.1 Common parameters (all modes)

| Parameter | DTE Key | Default | Description |
|---|---|---|---|
| ARGOS_MODE | ARP01 | 2 | Mode selector (0-5) |
| ARGOS_TCXO_WARMUP_TIME | ARP35 | 5 | Crystal warmup before TX (seconds). SMD: forced to 0 on the 1st TX of each SMD power-on (die at or above 5 °C) and on the 1st TX after a dive event. |
| ARGOS_TX_JITTER_EN | ARP31 | true | Random ±5 s jitter to avoid satellite collisions |
| ARGOS_RX_EN | ARP32 | true | Kineis AOP downlink reception — **implemented since 2026-08**. Runs only in `PASS_PREDICTION`, never during certification, **never on low battery**. `PASPW` upload still works. |
| ARGOS_RX_MAX_WINDOW | ARP33 | 900 | RX window duration (s) — inert, see ARP32 |
| ARGOS_ADAPTIVE_MODULATION | ARP54 | false | Auto-select modulation per packet type (VLDA4/LDK/LDA2) |
| ARGOS_RADIOCONF_LDK | ARP51 | (factory) | Per-modulation radio config (SMD only) |
| ARGOS_RADIOCONF_LDA2 | ARP52 | (factory) | Per-modulation radio config (SMD only) |
| ARGOS_RADIOCONF_VLDA4 | ARP53 | (factory) | Per-modulation radio config (SMD only) |

### Device-error backoff and suspension (all modes)

A transmission the module refuses raises `KineisEventDeviceError`. Only an error
from a transmission **of ours** is counted — the module broadcasts to every
subscriber, so a failed reception used to be charged to the transmitter.

```mermaid
sequenceDiagram
  autonumber
  participant TX as ArgosTxService
  participant MOD as Argos module
  participant GPS as GPSService
  TX->>MOD: send()
  MOD-->>TX: DeviceError
  TX->>TX: service_cancel() — was a TX of ours in flight?
  Note over TX: no → not counted, no backoff
  TX->>TX: strike 1/3 → hold 60 s
  TX->>MOD: send()
  MOD-->>TX: DeviceError
  TX->>TX: strike 2/3 → hold 120 s
  TX->>MOD: send()
  MOD-->>TX: DeviceError
  TX->>TX: strike 3/3 → suspend
  Note over TX: probe deadline armed<br/>ARGOS_TX_ERROR_SUSPEND_S (3600 s)<br/>safety timeout cancelled, service reschedules ON the deadline
  alt A valid GPS fix arrives
    GPS-->>TX: SERVICE_LOG_UPDATED (valid)
    TX->>TX: strikes cleared, floor dropped, rescheduled at once
  else A surfacing event arrives
    TX->>TX: strikes cleared, rescheduled by the base class
  else The deadline expires
    TX->>TX: strike count steps back to 2 — exactly ONE probe TX
    TX->>MOD: send()
  end
```

| Behaviour | Value | Where it is set |
|---|---|---|
| Strikes before suspension | 3 | `DEVICE_ERROR_MAX_CONSECUTIVE` (compile-time) |
| Backoff ladder | 60 s, 120 s (capped 600 s) | `DEVICE_ERROR_BACKOFF_BASE_MS` / `_MAX_MS` |
| Suspension before one probe | 3600 s | `ARGOS_TX_ERROR_SUSPEND_S` (CMake; `0` = backoff only) |

A **NO_FIX** GNSS session does **not** clear the strikes — only a valid fix does.
Otherwise a tag under poor sky would keep powering a wedged radio for as long as
the sky stayed bad. In `SURFACING_BURST` the hold also spaces the burst pings;
in `DOPPLER` it does not (that mode has no early exit to lift it), but the
suspension still applies there.

### Underwater interaction (all modes)

| Parameter | DTE Key | Default | Description |
|---|---|---|---|
| UNDERWATER_EN | UNP01 | false | Enable SWS underwater detection |
| DRY_TIME_BEFORE_TX | UNP02 | 0 | Delay after surfacing before TX allowed (s) |
| MIN_SURFACE_CYCLE_INTERVAL_S | UNP20 | 2700 | Cooldown between active surface cycles (0=disabled). See [13 — Underwater & Behavioral Modes](13-‐-Underwater-and-Behavioral-Modes.md). |

## No-fix behavior (v3 heartbeat)

In **LEGACY**, **DUTY_CYCLE** and **PASS_PREDICTION** (v3 behavior, restored 2026-07): a GPS cycle that yields **no fix caches a `NO_FIX` entry** which is transmitted as a `0xFF`-position packet — an "alive" heartbeat. Each `NO_FIX` entry also **keeps its own slot on the uniform `delta_time_loc` grid** (no dedup, no purge when a real fix arrives), so multi-position packet dating stays exact. Every entry — real fix or heartbeat — is replayed per `NTRY_PER_MESSAGE` (ARP19): N>0 = exactly N transmissions, **0 = unlimited replay** until evicted by newer entries (FIFO capped at `ARGOS_DEPTH_PILE`).

PASS_PREDICTION with no satellite pass found (or no known position) goes **silent** until the next GPS entry (v3 behavior — no duty-cycle fallback).

**First-message gate (non-RSPB).** In LEGACY/DUTY_CYCLE/PASS_PREDICTION, **no message is sent this power session until a valid GPS fix has corrected the clock** — not even a NO_FIX heartbeat or the time-sync burst. This prevents transmitting a 0xFF position on a DTE/pseudo-RTC clock before the GPS has actually fixed in the field. **RSPB is exempt** (compile-time `BOARD_RSPB`): a boot-modulo session that ends with no fix still sends its empty (0xFF) position + sensor packet. The gate is per-boot (reset every power-on).

`SURFACING_BURST` keeps its own progressive cascade (CloudLocate → degraded fastloc → cached position → Doppler) and `HAULED` keeps `HAULED_GNSS_STRAT` (HMP13) — both unchanged.

**Dates.** A [Long packet](#f4-long-packet-gnss-multi-fix) carries up to 3 positions with a single base timestamp + `delta_time_loc`; decoders date them on the uniform grid `date(GPS[N]) = base − N × delta_time_loc`. The `0xFF` fillers preserve that grid for GPS cycles that RUN and fail. Cycles that never run (underwater gate, GPS cooldown, NTRY backoff) leave undated gaps: same limitation as v3.

> **History.** The configurable no-fix policy (`ARGOS_TX_NO_FIX_POLICY`/ARP36 + `ARGOS_LAST_KNOWN_MAX_AGE_S`/ARP37) and the "v2 skip fields" packet extension existed only 2026-06 → 2026-07 and were removed; slots 223/224 are reserved again.

## BLIND MAC profile (module-owned retransmission)

*New 2026-07 (config version 0x20): `ARGOS_BLIND_EN` (ARP44), `ARGOS_BLIND_RETX_NB` (ARP45), `ARGOS_BLIND_RETX_PERIOD_S` (ARP46).*

By default the firmware loads the Kineis **BASIC** KMAC profile: one message on air per TX command, the nRF paces every repetition. With `ARGOS_BLIND_EN=1` the driver loads the **BLIND** profile instead: for each TX command the **module itself** airs `retx_nb` copies spaced `retx_period_s` seconds apart, then reports a single `+TX` when the whole burst completes. Redundancy against missed satellite passes no longer costs an nRF wake-up per copy.

| | BASIC (default) | BLIND |
|---|---|---|
| Copies on air per TX command | 1 | `ARGOS_BLIND_RETX_NB` (1-127, default 4) |
| Spacing within the burst | — | `ARGOS_BLIND_RETX_PERIOD_S` (60-65535 s, default 60) |
| Paced by | nRF (`TR_NOM`, `NTRY_PER_MESSAGE`) | module (KMAC BLIND context) |
| `+TX` reported | per message | once, at end of burst |

Implementation notes:

- **Transports**: KIM2 (`AT+KMAC=2` with a packed `KNS_MAC_BLIND_usrCfg_t` context) and SMD (`load_kmac_profil(2)`, **both UART and SPI**). If the module firmware rejects profile 2, the driver logs a warning and **falls back to BASIC** — pre-BLIND module firmware keeps working unchanged.
- **`retx_nb` clamp**: the drivers clamp to **1..127** (the field is an int8 on the module side).
- **Mode gating**: BLIND is **force-disabled when the *effective* mode** (after low-battery / zone / HAULED override) **is SURFACING_BURST or DOPPLER** — those modes run their own nRF-paced burst, and a module-owned retransmission would double-transmit. `ARGOS_BLIND_EN` therefore only takes effect in LEGACY / DUTY_CYCLE / PASS_PREDICTION (including HAULED overrides resolving to those).
- **`NTRY_PER_MESSAGE` unchanged**: ARP19 still counts *blind sequences* per depth-pile entry on the nRF side; ARP45 counts *copies inside one burst*. Total airings per entry = `NTRY_PER_MESSAGE × retx_nb`.
- **Airtime accounting**: each completing burst adds `retx_nb` (not 1) to the session TX count — `SHUTDOWN_NTIME_SAT` (PWP05) and the [rolling rate limiter](#e4-rolling-rate-limiter--applies-to-all-tx-rlp01rlp03) bound **actual airtime**, so their budgets are consumed ×`retx_nb` per logical TX. Size them accordingly (e.g. PWP05=12 with ARP45=4 → powerdown after 3 bursts).
- **Safety timeout**: the TX service extends its per-TX watchdog by `retx_nb × retx_period_s`, **capped at 2 h** — keep the product under 2 hours or the burst gets cancelled mid-flight.

Parameter reference: [09 — Parameters → BLIND MAC Profile](09-%E2%80%90-Parameters#blind-mac-profile-module-owned-retransmission).

## B.2 Mode 0 — OFF

No Argos TX. GPS may still acquire fixes (if `GNSS_EN=1`) but nothing is transmitted via satellite.

## B.3 Mode 1 — PASS_PREDICTION

### Scheduling flow

```mermaid
sequenceDiagram
	autonumber
	participant Sched as Scheduler
	participant Time as RTC
	participant AOP as AOP Data
	participant TX as Transmit
	
	Sched->>AOP: Check AOP<br/>(PASPW)
	alt AOP missing or expired
		AOP-->>Sched: Stale/absent
		Sched->>Sched: Fall back to<br/>periodic mode
		Sched->>TX: TX at TR_NOM<br/>(ARP05)
	else AOP valid
		AOP-->>Sched: Usable
		Sched->>Time: Search 24 h window<br/>for satellite pass
		Time-->>Sched: Next pass epoch
		Sched->>Sched: Apply jitter<br/>Ensure min TR_NOM<br/>spacing
		Sched->>TX: TX during window<br/>(PP_MIN_ELEVATION/MAX)
	end
	Note over Sched: On next cycle or GPS update:<br/>re-evaluate AOP
```

## AOP format: Kineis allcast only (2026-08)

The `PASPW` upload and the downlink decoder share one codec, and since the
PREPASS v4.0 integration it accepts **only the Kineis allcast set**.

| | Old (A-DCS, now refused) | New (Kineis) |
|---|---|---|
| Allcast addresses | `0x0137`, `0x0BE5`, `0x0BE7`, `0x0D45`, `0x0D47` | `0x136` UTC · `0x26C` AOP mono-satellite · `0x35A` AOP multi-satellite · `0x443` / `0x575` / `0x62F` constellation status (2 / 10 / 17 satellites) |
| Source | CLS A-DCS allcast service | **`retrieve-kineis-aop`** (`api.groupcls.com/telemetry/api/v1`) |
| Frame layout | — | optional 8-bit transmitting-satellite address, then the 32-bit allcast address, then 1/2/3 blocks of 99/198/297 useful bits, then a CRC-16 (`X^16+X^12+X^5+1`) |

**The DTE command itself is unchanged**: `$PASPW#<len>;<binary>`. Only the
*content* changes. An old-format file is refused with `$N;PASPW#001;5`
(`VALUE_OUT_OF_RANGE`) and **the stored table is left untouched** — a refused
upload never half-writes the orbital database.

`ART03` (`ARGOS_AOP_DATE`) also changed meaning: it now carries the timestamp of
the **newest bulletin in the uploaded frame**, with a real time of day, instead
of a date at midnight. That is what makes the AOP age computable to better than
a day.

A reference capture lives in `tests/data/kineis_aop_20260827.hex` (478 bytes,
sha256 `fcf7b67e…c332b1`): 16 packets, 25 satellites, used by the codec
regression test.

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
|---|---|---|---|---|
| PP_MIN_ELEVATION | PPP01 | 15.0 | 0-90 | Min satellite elevation angle (degrees) |
| PP_MAX_ELEVATION | PPP02 | 90.0 | 0-90 | Max satellite elevation angle (degrees) |
| PP_MIN_DURATION | PPP03 | 30 | 0-max | Min pass duration to trigger TX (s) |
| PP_MAX_PASSES | PPP04 | 1000 | 1-max | Max passes to compute in prediction |
| PP_LINEAR_MARGIN | PPP05 | 300 | 0-max | Time buffer around predicted pass window (s) |
| PP_COMP_STEP | PPP06 | 10 | 1-max | Prediction computation resolution (s) |
| TR_NOM | ARP05 | 60 | 30-1200 | TX interval during the satellite pass window |

### Notes

- Requires valid AOP data (loaded via `$PASPW` command or Argos RX downlink)
- Most energy-efficient mode when satellite passes are well predicted
- Falls back to no TX if AOP data is stale or unavailable

## B.4 Mode 2 — LEGACY

The simplest active mode. Transmit at a fixed periodic interval.

### Scheduling flow

```mermaid
sequenceDiagram
	autonumber
	participant Service as ArgosTxService
	participant Sched as Scheduler
	participant TX as Transmit
	
	Service->>Sched: schedule_legacy()
	Sched->>Sched: Advance by<br/>TR_NOM (ARP05)
	Sched->>Sched: Add jitter<br/>(ARGOS_TX_JITTER_EN)
	Sched-->>Service: Next TX time
	Service->>TX: TX with GNSS/Doppler
	Note over Service: Repeat at<br/>nominal interval
```

### Parameters

| Parameter | DTE Key | Default | Range | Description |
|---|---|---|---|---|
| TR_NOM | ARP05 | 60 | 30-1200 | TX interval (s) |
| GNSS_EN | GNP01 | true | bool | Include GPS position. If false: Doppler only. |
| ARGOS_DEPTH_PILE | ARP16 | 16 | 1-24 | GPS fixes accumulated per TX packet |
| DLOC_ARG_NOM | ARP11 | 3 | index | Delta-time-loc code for multi-fix packet timing |
| ARGOS_TIME_SYNC_BURST_EN | ARP30 | true | First TX aligned to Argos time slot |

**`NTRY_PER_MESSAGE` bounds replay** in LEGACY: each depth-pile entry is transmitted exactly N times through the slot rotation (one TX slot per repetition, so N full sweeps of the pile), then goes inert. **0 = unlimited replay** — the pile keeps cycling until newer fixes evict the entries (pre-2026-07 firmware ignored ARP19 here and always behaved like 0).

### Packet types

| Condition | Packet | Modulation | Size |
|---|---|---|---|
| GNSS_EN=1, 1 fix | Short GNSS | LDK | 96 bits |
| GNSS_EN=1, 2-3 fixes | Long GNSS | LDA2 | 192 bits (incl. CRC8 byte) |
| GNSS_EN=0 | Doppler | VLDA4 | 24 bits |
| Sensor TX enabled | Sensor packet | LDA2 | 192 bits (184 data + CRC8 byte) |

> Long GNSS packs **3 fixes max** per LDA2 frame (down from 4). For `ARGOS_DEPTH_PILE > 3`, the firmware emits `ceil(N/3)` packets to drain the pile; slots holding a single fix become short LDK packets. See [Part F](#part-f--message-formats-bit-layouts).

## B.5 Mode 3 — DUTY_CYCLE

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
|---|---|---|
| 24/7 | `FFFFFF` | Equivalent to LEGACY |
| Night only (0-7 UTC) | `FF0000` | 8 hours per day |
| 3 windows | `0F0F0F` | Hours 4-7, 12-15, 20-23 |

### Scheduling decision

```mermaid
flowchart TD
  A["schedule_duty_cycle()"] --> Z{"Mask = 0x000000?<br/>ARP18 factory default"}
  Z -->|"Yes"| ZF["DEBUG_ERROR naming ARP18<br/>fall back to the nominal period<br/>so the beacon still transmits"]
  Z -->|"No"| B["Take the current hour<br/>from the RTC"]
  ZF --> D
  B --> C{"Is that hour's bit set?<br/>MSB-first: bit 23 = hour 0"}
  C -->|"Yes"| D["Schedule at TR_NOM<br/>ARP05"]
  C -->|"No"| E["Step forward by TR_NOM<br/>and test the next slot"]
  E --> F{"Any slot found<br/>within 24 h?"}
  F -->|"Yes"| D
  F -->|"No"| G["INVALID_SCHEDULE<br/>reported with mask and interval"]
```

> **A mask of `0x000000` used to silence the beacon for the whole deployment.**
> It is the factory default, so selecting `ARGOS_MODE=DUTY_CYCLE` and forgetting
> `ARP18` was a one-step mistake with no visible symptom. Since 2026-08 it falls
> back to the nominal period and says so at ERROR — a beacon transmitting too
> often is a configuration to correct, a mute sealed tag is a lost deployment.

### Parameters

Same as LEGACY, plus `ARP18 DUTY_CYCLE` (24-bit hex bitmask). `NTRY_PER_MESSAGE` behaves as in LEGACY (N>0 = N transmissions per entry, 0 = unlimited replay).

## B.6 Mode 4 — DOPPLER

Minimal 3-byte packets. No GPS data — Kineis estimates position from Doppler frequency shift (~5-10 km accuracy).

```
  ──── TR_NOM ────>──── TR_NOM ────>
  │                │                │
  Doppler (3B)     Doppler (3B)     Doppler (3B)
  [batt|lb_flag]   [batt|lb_flag]   [batt|lb_flag]
```

**Ignored**: `GNSS_EN`, `ARGOS_DEPTH_PILE`, `NTRY_PER_MESSAGE`, `DLOC_ARG_NOM` (no GPS data).

**Used**: messages within a sequence follow the progressive Doppler-phase intervals (`SURFACING_BURST_INIT_S`/`STEP_S`/`MAX_S`, ARP40-42); `SURFACING_BURST_MAX_MSG` (ARP43) ends the sequence, then `TR_NOM` pauses before the next one. ⚠️ **Never deploy DOPPLER with ARP43=0** — 0 = unlimited, the sequence never ends and the device transmits continuously until the battery dies. `ARGOS_BLIND_EN` (ARP44) is force-disabled in this mode.

### Burst sequence

```mermaid
sequenceDiagram
	autonumber
	participant Svc as ArgosTxService
	participant Msg as Message counter
	participant TX as Transmit
	participant Timer as Pause timer
	
	Svc->>Msg: Sequence #1 starts<br/>(count=0)
	Msg-->>Svc: Immediate dispatch
	Svc->>TX: Doppler #1
	TX-->>Svc: TX complete
	
	Msg->>Msg: count++
	Svc->>Svc: interval = INIT_S<br/>ARP40
	Svc->>TX: Doppler #2 in INIT_S
	TX-->>Svc: TX complete
	
	Msg->>Msg: count++
	Svc->>Svc: interval = INIT_S<br/>+ STEP_S ARP41
	Svc->>TX: Doppler #3 in (INIT_S + STEP_S)
	TX-->>Svc: TX complete
	
	rect rgba(200,150,255,0.3)
	note right of Svc: Progressive sequence<br/>continues, capped<br/>at MAX_S (ARP42)
	end
	
	Msg->>Msg: Reaches MAX_MSG<br/>ARP43?
	alt Yes - sequence ends
		Msg-->>Svc: Limit reached
		Svc->>Timer: Arm TR_NOM pause<br/>ARP05
		Timer-->>Svc: Wait TR_NOM seconds
		Svc->>Msg: Reset count=0
		Svc->>TX: Next sequence
	else No - continue
		Msg-->>Svc: Continue
	end
```

### Use case

- Low-battery fallback mode (`LB_ARGOS_MODE = 4`)
- When only coarse Kineis Doppler positioning is needed
- Minimum energy per TX (~0.45 mWh vs ~0.60 mWh for GNSS)

## B.7 Mode 5 — SURFACING_BURST

The most advanced mode for marine animals with brief surfacings. Designed for sea turtles, cetaceans, and other species that surface briefly and unpredictably.

### Complete flow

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
  ├─ Tick #2+: priority cascade (best available)
  │   │
  │   1. CloudLocate raw measurement (FASTLOC_MODE=2)  → LDK or LDA2
  │   2. Degraded PVT (FASTLOC_MODE≥1)                 → Fastloc LDA2
  │   3. Cached position branch (v4.1.8)               → GNSS Multi LDA2
  │   4. Doppler (fallback)                            → VLDA4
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
  ├─ Each fix sent NTRY_PER_MESSAGE times (depth pile burst_counter)
  │   → ARP19=0: once per fix
  │   → ARP19=3: 3 times per fix (60 s apart)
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

### Two-phase timing

```mermaid
sequenceDiagram
  autonumber
  participant SWS as Underwater sensor
  participant TX as ArgosTxService
  participant GPS as GNSS service
  participant Pile as Depth pile
  SWS->>TX: Surface detected
  TX->>TX: Phase 1 — Doppler #1 immediate<br/>TCXO warmup skipped
  Note over TX: Progressive spacing<br/>INIT_S, +STEP_S each ping,<br/>capped at MAX_S — ARP40/41/42<br/>bounded by MAX_MSG — ARP43
  alt A valid GPS fix lands
    GPS->>TX: SERVICE_LOG_UPDATED
    TX->>TX: Phase 2 — GNSS packets
    TX->>Pile: retrieve — MOST RECENT entries first
    Note over Pile: retrieve_latest is non-consuming;<br/>each entry is replayed<br/>NTRY_PER_MESSAGE times — ARP19
    TX->>TX: First GNSS TX immediate,<br/>then TR_NOM — ARP05
  else No fix before MAX_MSG
    TX->>TX: Burst ends on the message cap
  end
  TX->>Pile: Pile exhausted
  TX->>TX: Presence heartbeat at the nominal period<br/>until the next surfacing
  SWS->>TX: Dive detected
  TX->>TX: Deschedule, arm the cooldown if due — UNP20
```

> **The heartbeat is not idle time.** The three paths that end a burst used to
> return `SCHEDULE_DISABLED`, and only a dive-to-surface transition or a new
> valid fix could clear that state — so an animal that stopped diving and was
> not getting fixes went silent for the rest of the deployment. Since 2026-08 the
> service drops to a position-less Doppler at the **nominal** period instead. The
> burst cap (`ARP43`) still applies to the fast burst; the heartbeat sits an
> order of magnitude below it.

### Parameters

| Parameter | DTE Key | Default | Phase | Description |
|---|---|---|---|---|
| SURFACING_BURST_INIT_S | ARP40 | 5 | 1 | Delay before Doppler #2 (s) |
| SURFACING_BURST_STEP_S | ARP41 | 1 | 1 | Increment per subsequent Doppler |
| SURFACING_BURST_MAX_S | ARP42 | 30 | 1 | Maximum Doppler interval cap |
| SURFACING_BURST_MAX_MSG | ARP43 | 0 | 1 | Max tick messages in Phase 1 (0 = unlimited) |
| TR_NOM | ARP05 | 60 | 2 | GNSS TX interval (s) |
| NTRY_PER_MESSAGE | ARP19 | 0 | 2 | Retransmissions per GPS fix (0 = once) |
| MIN_SURFACE_CYCLE_INTERVAL_S | UNP20 | 2700 | — | Cooldown between surfacing cycles |
| GNSS_FASTLOC_MODE | GNP45 | 0 | 1 | 0=OFF, 1=DEGRADED_PVT, 2=CLOUDLOCATE |
| GNSS_CLOUDLOCATE_FORMAT | GNP46 | 0 | 1 | 0=MEASC12 (12 B, LDK), 1=MEAS20 (20 B, LDA2) |

### Cached-position TX for ping #2+ (v4.1.8 — commit `e322fb26`)

`process_doppler_burst()` has a cached-position branch for ping #2+ when no live CloudLocate raw or degraded PVT is available. Picks the most recent between cached GPS fix and cached Fastloc by LogHeader UTC timestamp:

```
ping #1                         → pre-warm fast path UNTOUCHED (priority #3, first-TX-fast)
ping #2+ live raw/degraded?     → existing CloudLocate / Fastloc branch
ping #2+ no live data?          → cached-position branch
ping #2+ cache empty?           → falls through to standard Doppler
ping #2+ modulation constraint? → falls through to standard Doppler
```

Cache is `m_last_gps_log_entry` and `m_last_fastloc_log_entry` in `ConfigurationStore` (RAM, populated by `gps_service::task_process_degraded_gnss_data` and PVT fixes). Ensures that even if the current surface fails to produce a fresh fix, ping #2+ still TX'es a position (the most recent known one) instead of a bare Doppler.

### Two independent counters

| Counter | Controls | Parameter | Scope |
|---|---|---|---|
| Doppler burst count | All Phase 1 ticks (Doppler, Fastloc, CloudLocate, cached) | ARP43 (SURFACING_BURST_MAX_MSG) | Per surfacing event |
| Depth pile burst_counter | Phase 2 GNSS retransmissions per fix | ARP19 (NTRY_PER_MESSAGE) | Per GPS fix |

**Completely independent**: Doppler burst limit does not affect GNSS TX, and vice versa.

### Historical positions in Phase 2

The depth pile **persists across dives** — not cleared on submersion. Fixes obtained in previous surfacings remain in RAM and are transmitted in later Phase 2 bursts, until the pile drains naturally or older entries are evicted by FIFO cap.

**Key implications**:
- Phase 2 is triggered **only by a fresh real fix in the current surfacing**. If a surfacing produces no fix, Phase 2 is never entered and historical fixes stay frozen in RAM, waiting for the next successful fix.
- When `ARGOS_DEPTH_PILE` is reached and a new fix arrives, the **oldest** entry is evicted via FIFO `pop_front()` — even if its retry burst was not yet complete. Intentional trade-off favoring fresh positions over stale retries.
- To carry more history, increase `ARGOS_DEPTH_PILE` (up to 24, paid in RAM). Lower values (e.g. 1 for UW model) send only the latest fix per Phase 2.

Example timeline with `ARGOS_DEPTH_PILE=4`:

```
Surfacing 1 → fix A         → pile = [A]         → Phase 2 sends A
Surfacing 2 → fix B         → pile = [A, B]      → Phase 2 sends [A, B]
Surfacing 3 → no fix        → Phase 1 only       → pile unchanged
Surfacing 4 → fix C         → pile = [A, B, C]   → Phase 2 sends [A, B, C]
Surfacing 5 → fix D         → pile = [A, B, C, D] → Phase 2 sends [A, B, C, D]
Surfacing 6 → fix E         → pile = [B, C, D, E] → A evicted, sends [B, C, D, E]
```

### Modulation switching

With adaptive modulation (`ARP54=1`), the firmware automatically switches RCONF between modulations:

| Message type | Modulation | Size | When |
|---|---|---|---|
| Doppler | VLDA4 | 24 bits (3 bytes) | Phase 1 tick (no GPS data) |
| Fastloc | LDA2 | 192 bits (24 bytes) | Phase 1 tick (degraded PVT) |
| CloudLocate MEASC12 | LDK | 128 bits (16 bytes) | Phase 1 tick (raw snapshot) |
| CloudLocate MEAS20 | LDA2 | 192 bits (24 bytes) | Phase 1 tick (raw snapshot) |
| GNSS Short | LDK | 96 bits (12 bytes) | Phase 2 (single fix) |
| GNSS Long | LDA2 | 192 bits (24 bytes, 3 fixes max + CRC8) | Phase 2 (multi-fix depth pile) |
| Sensor | LDA2 | 192 bits (24 bytes, 184 data + CRC8) | Phase 2 (GPS + sensors) |

After each TX, the firmware pre-switches to VLDA4 so the next surfacing's first Doppler can be sent without delay. Exception: if GPS is still acquiring with a degraded PVT (next tick likely Fastloc/LDA2), the pre-switch is skipped to avoid RCONF churn.

When `ARP54=0` (fixed master modulation), the firmware **respects the master modulation** for CloudLocate TX sites (commits `02be9b42`, `6ae572ba`):
- Previously, those 3 sites unconditionally overrode `m_scheduled_mode` to LDK for MEASC12 packets BEFORE checking the adaptive-modulation gate. With `ARP54=0` + master=LDA2, the SMD stayed at LDA2 while `send()` was called with LDK → "TX mode 1 != current modulation 0" warning. TX proceeded at LDA2 (no fatal error, payload fits), but log was misleading.
- Now the LDK/LDA2 override moves **inside the adaptive gate**. With `ARP54=0`, master modulation is kept (LDA2 fits 12 B MEASC12 with padding, 20 B MEAS20 fits LDA2). VLDA4 master with MEAS20 skips TX defensively rather than truncating.
- Uses `m_kineis.get_current_modulation()` at TX time — live SMD state, always matches what `send()` will use.

### Post-burst behavior

After the Doppler burst ends:
- **GPS fix arrives** (even after burst limit): Phase 2 GNSS TX activates immediately
- **Depth pile exhausts** (all NTRY sent): service waits for next GPS fix or next surface event
- **No GPS fix and no dive**: no TX — service disabled until next UW→SURFACE transition
- **Second GPS fix** after depth pile exhaustion: triggers new immediate GNSS TX with fresh NTRY counter

### Cooldown trigger modes (UNP30)

| Mode | DTE Key UNP30 | Value | When cooldown arms |
|---|---|---|---|
| AT_SURFACE | 0 | Immediately on surface detection | Before any TX |
| END_OF_DOPPLER | 1 | When Doppler phase ends (GPS fix or max msg) | After burst |
| AFTER_FIRST_GNSS | 2 | After first GNSS TX with GPS data | After useful data sent |
| AFTER_LAST_TX | 3 | After every TX with GPS data or during burst | Default — most conservative |

All modes: cooldown timer **starts on the next dive** (not on arming). See [13 — Underwater & Behavioral Modes2 § D](13-‐-Underwater-and-Behavioral-Modes.md#part-d--surface-cycle-cooldown).

### CloudLocate details

CloudLocate uses raw GNSS signal measurements captured by the u-blox M10Q, sent to a cloud server (u-blox CloudLocate / Thingstream) which computes the position using precise ephemerides.

**Advantages over on-device GPS fix**:
- Works with as few as **1-2 visible satellites** (vs 4+ for on-device)
- Snapshot captured in **1-5 s** (vs 30-120 s for cold start fix)
- Server has perfect ephemeris data (no stale almanac issue)
- Position accuracy: 10-500 m depending on format and conditions

**Formats**:

| Format | Blob | Argos packet | Accuracy | Use case |
|---|---|---|---|---|
| MEASC12 | 12 B | LDK (fits 128 bits) | ~100-500 m | Argos: minimal bandwidth |
| MEAS20 | 20 B | LDA2 (fits 192 bits) | ~50-200 m | Argos: better accuracy |
| MEAS50 | 50 B | LoRa only | ~10-50 m | LoRa: best accuracy |

**Fallback chain at GPS timeout**:
```
CloudLocate raw available? → YES → send raw measurement → server computes position
                             NO ↓
Degraded PVT available?    → YES → send degraded GPS fix → position known but imprecise
                             NO ↓
No data                    → send "no fix" → Doppler only on next surfacing
```

See [10 — GPS Guide § Part H](10-‐-GPS-Guide.md#part-h--cloudlocate--reuse_last) for GNP51 (`GNSS_CLOUDLOCATE_ALWAYS`), GNP53 (`GNSS_CLOUDLOCATE_ONLY`), and REUSE_LAST strategy.

---

# Part C — SURFACING_BURST first-TX latency optimizations

For SURFACING_BURST in particular ([CLAUDE.md priority #3](../CLAUDE.md): first TX after surface must be FAST), several optimizations have been layered to bring end-to-end Doppler #1 latency from ~2.0 s down to ~155 ms in the warm case.

| Optim | Commit | Saving | Mechanism |
|---|---|---|---|
| Pre-warm Doppler packet | `555c324f` | Build moved off the critical path | `prepare_doppler_packet()` called at dive event (UW=true) and on each peer-event while underwater (battery + ADC available). Packet ready in RAM when surface arrives. Refresh threshold 1 h. |
| Skip `state_idle` on warm-packet path | `acf24506` | ~40-100 ms | When `m_packet_buffer.length() > 0` at end of `state_load_kmac`, go straight to `transmit_pending` instead of routing through `state_idle`. |
| Shorten VDD discharge after dive | `acf24506` | ~50-100 ms | If `now - m_last_power_off_ms >= 5 s` (natural decay during dive), skip the redundant VDD discharge wait at next power-on. Sealed turtle case always satisfies this. |
| Cold-reboot STM32WL on every soft reset | `6018ace9` | Avoids cascade failure | Eliminates the "looks like a regression but isn't" pattern where leftover STM32WL state from previous SPI session produces INVALID_CMD bursts. |
| Log demotions on hot paths | `e322fb26` (v4.1.8) | ~5-10 min/day TX time recovered on 1-yr deployment | `argos_tx_service`: Doppler/GNSS interval + 11 payload dumps; `gps_service`: lat/lon dumps. LFS commit ~50-300 ms per emit was happening on hot paths. |
| FastLoc → GNSS promotion | `49687eec` | Real position beats Doppler when both eligible | `should_promote_doppler_to_gnss` promotes fresh FastLoc/FIX in pile to fill what would be a Doppler slot. Applied at SURFACING_BURST phase 1, LEGACY/DUTY_CYCLE/PASS_PRED `!gnss_en` branch, DOPPLER mode global. |
| Spacing-guard (uptime-based) | `49687eec` | Bounds back-to-back TX even with RTC reset | `m_last_tx_uptime_ms` updated on TX-complete; `apply_spacing_guard` defers immediate-schedule sites (Doppler #1, GNSS TX #1 after fix) by `surfacing_burst_init_s`. Uptime-based via `PMU::get_timestamp_ms()` — RTC-immune. |

## End-to-end latency budget (typical sealed deployment, ANO fresh)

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

Cold-path (full re-init, ANO stale): ~600-1400 ms — see [Part D § Cold-path budget](#cold-path-budget-cold-boot-ano-stale).

## TCXO warmup optimization

| TX | TCXO warmup | Reason |
|---|---|---|
| First TX of each SMD power-on (nRF die at or above 5 °C), and first TX after a dive event | **Skipped (0 s)** | Fastest first satellite contact. First TX poll after 150 ms (FAST) / 200 ms (SAFE). Below 5 °C the configured warm-up is kept on power-on (the dive-event path forces 0 regardless of temperature). |
| All subsequent TX | **Config value (ARP35)** | Full warmup for optimal RF quality |

---

# Part D — SMD timing FAST/SAFE autofallback (SMD only)

On `ARGOS_SMD=1` boards (LinkIt V4 SMD, RSPB), the SMD module's timing constants are runtime-selectable between **FAST** (default) and **SAFE** (v4.1.4 timings). All values live in `ports/nrf52840/core/hardware/smd_sat/smd_sat_registers.hpp`, switched by `g_smdsat_use_safe_timings` (set by `SmdSat::degraded_mode_engage()`).

> **KIM2 has no equivalent** — the legacy CLS protocol has fixed timing and no co-processor with VDD-cap state leakage.

## D.1 FAST vs SAFE table

| Constant | FAST | SAFE | Notes |
|---|---|---|---|
| `SMDSAT_VDD_DISCHARGE` | 50 ms | 100 ms | Skipped if dive > 5 s (natural decay) |
| `SMDSAT_DELAY_POWER_ON` | 20 ms | 50 ms | After `SAT_PWR_EN` HIGH |
| `SMDSAT_SPI_BOOT_DELAY` | 30 ms | 100 ms | STM32WL SPI ready wait |
| `SMDSAT_DELAY_LOAD_KMAC` | 50 ms | 150 ms | MAC poll retry interval |
| `smdsat_first_tx_base_delay` | 150 ms | 200 ms | TCXO settle before 1st TX |
| `SMDSAT_DELAY_STATE_TICK` | 15 ms | 15 ms | Scheduler reschedule between state ticks (single constant, no SAFE variant) |
| `SMDSAT_DELAY_CMD_MS` | 30 ms | 30 ms | Pre-SPI-cmd pacing (single constant, no SAFE variant) |
| `smdsat_spi_retry_delay` | 50 ms | 50 ms | After failed SPI cmd |
| `SPI_INTER_TX_DELAY` | 15 ms | 15 ms | FAST raised to equal SAFE after the 2026-05 field tests |
| `READ_SPIMAC_STATE cmd_delay` | 150 ms | 150 ms | Bumped 30 → 100 → 150 ms (`b8a462c2`, `6018ace9`) for STM async processing margin |

## D.2 Cumulative gain (FAST vs SAFE)

| Path | FAST | SAFE | Δ |
|---|---|---|---|
| First Doppler TX (warm SMD, RCONF already programmed) | ~155 ms | ~310 ms | -150 ms |
| First Doppler TX (cold boot, full re-init) | ~600-900 ms | ~1.4 s | -500 ms (typical) |
| Successive TXes in same burst | ~250-300 ms | ~400-500 ms | -150-200 ms |

## Cold-path budget (cold boot, ANO stale)

```
T+0         Surface event
T+5 ms      ArgosTxService::notify_peer_event → schedule_at(now)
T+50 ms     SmdSat::send() → power_on() → state_starting
T+150 ms    state_powering_on (50 ms VDD discharge FAST, 100 ms SAFE, skipped if the SMD was off for 5 s or more; the 500 ms cold-reboot discharge already ran in main.cpp at boot)
T+650 ms    state_idle_pending (SPI boot 30 ms, KMAC reload needed)
T+850 ms    state_load_kmac complete
T+1.0 s     state_transmit_pending (TCXO warmup default 5 s — typically pre-warmed to 0 on warm packets, here cold)
T+~1.4 s    initiate_tx, RF active   ← cold-path end
```

The 500 ms VDD discharge runs once per soft reboot (commit `6018ace9` cold-reboots STM32WL on every soft reset) — invisible vs the multi-second service startup that follows.

## D.3 Autofallback engagement

`SMD_MAX_CONSECUTIVE_ERRORS=3` (lowered 5 → 3 in `b8a462c2` to match `ArgosTxService::DEVICE_ERROR_MAX_CONSECUTIVE` so ArgosTx suspends and SmdSat flips to SAFE in lockstep).

At each `state_error_enter()`, `m_error_count` is incremented. On reaching 3:
- Set `g_smdsat_use_safe_timings = true` → all accessors return SAFE values
- Persist `SMD_DEGRADED_MODE=1` (SMP00) to flash → survives WDT reset
- Set `m_cooldown_until = now + 30 min` — SMD operations blocked during this window
- Notify `KineisEventDeviceError` → ArgosTxService session suspended

`degraded_mode_note_tx_cancelled_during_cascade()` (`b8a462c2`): if `state_transmitting` consumed ≥ 25 % of its polling budget without success AND was externally cancelled (dive event mid-poll), counts as 1 toward the consecutive-error threshold. Otherwise dive-flapping devices would never accumulate enough timeout to trip the autofallback. Hooked into `power_off_immediate()` (dive path) and `stop_send()` (service_cancel path).

`is_flash_op` opcode whitelist (`d692cd0b`, SMD B1): `READ_SPIMAC_STATE` (now 150 ms) was previously misclassified as a flash op, enabling the NOP-with-seq-bump retry path that Zephyr-derived code warns "causes sequence number desync with STM32". The anti-cascade fix was therefore at risk of re-creating the cascade it was meant to suppress. Whitelisted by opcode (DFU_* / WRITE_*).

## D.4 SAFE retest

After autofallback engaged, every successful TX in SAFE mode increments `m_safe_mode_tx_count`. Retest FAST when:
- `m_safe_mode_tx_count ≥ 20` (SAFE_RETEST_MIN_TX) **AND**
- `hours_in_safe ≥ m_safe_trust_window_hours` (initial 1 h, doubles on each FAST retest failure, cap 24 h)

On retest success: `g_smdsat_use_safe_timings = false`, `SMP00=0`.

## D.5 SMP00 DTE clear path (`29af5362`)

`SMP00` flipped from read-only to **writable** to give operators a manual recovery path:
- `PARMW SMP00=0` accepted — clears SAFE mode immediately, next TX uses FAST
- `PARMW SMP00=1` **rejected** — manual engagement remains under exclusive autofallback control (3 consecutive cascade errors detected by the driver)
- Lazy sync of `g_smdsat_use_safe_timings` from the persisted param at the top of `send()` — `SMP00=0` takes effect on next TX without reboot

A separate `PARMW round-trip` bug (`c28ca4a3`) was fixed: `permitted_values={0U}` on `SMD_DEGRADED_MODE` made the DTE decoder throw `DTE_PROTOCOL_VALUE_OUT_OF_RANGE` whenever the GUI wrote the slot back at its current value. The throw escaped the per-slot try/catch in `PARMW_REQ` (decoder runs BEFORE that loop), and was only caught at the top-level handler, which cleared the response. GUI then saw a timeout and "lost" the whole config read/write session. The "PARMW only accepts 0" policy is preserved by the explicit check already in `PARMW_REQ` (rejects via `rejected_keys` without throwing).

## D.6 Cold-reboot gotcha (must respect on developer flash)

After a **soft reset** (`nrfjprog --reset`, FSM-triggered `PMU::reset()`), the STM32WL co-MCU keeps state on its VDD decoupling caps for ~50 ms. That leakage shows up in the next SPI session as `INVALID_CMD` cascades — and **looks like a regression of whatever timing was just changed**.

Before declaring an SMD timing reduction broken: **power-cycle or hold reset**. Commit `6018ace9` made the firmware **cold-reboot the STM32WL on every soft reset** (drives `SAT_PWR_EN` LOW, waits for cap discharge, then re-enables). Cold-reboot gotcha is now invisible at runtime but **still applies to flashing during development** — always power-cycle before declaring a regression.

## D.7 Known persistence gaps (deferred)

- **F1**: `m_safe_trust_window_hours` not persisted. After WDT reset in SAFE mode, window resets to 1 h regardless of where doubling had reached.
- **F2**: `m_safe_mode_since_ms` stamped with `PMU::get_timestamp_ms()` (millis since boot), not RTC UTC → late reboot triggers a full new trust window.
- **F5**: no WDT kick in `write_credentials_from_config()` (~720 ms blocking) — fits in 15-min budget but flagged for future SPI cmd growth.

Deferred because reboots on sealed turtles are rare.

## D.8 Cooldown defensive fix (commit `dbcca4fe`)

`is_tx_finished` distinguishes `MAC_TX_DONE` from `MAC_TX_TIMEOUT/MAC_ERROR`. AFTER_LAST_TX cooldown no longer arms on failed TX. Modulation cast safety: `read_radio_conf` fixed STM32 `KNS_tx_mod_t → SmdArgosModulation` cast.

## D.9 ArgosTxService consecutive-device-error reset

`m_consecutive_device_errors` was previously only reset on `service_init` = boot. On a single-boot multi-year deployment, 3 early errors would suspend TX permanently even after SmdSat 30-min cooldown expires and autofallback flips to SAFE. Now reset on every UW→surface transition (commit `d692cd0b`, `argos_tx_service.cpp:537+`).

---

# Part E — Override modes (Low battery, Zone, HAULED)

## E.1 Low battery mode

When battery drops below `LB_THRESHOLD` (%), the device switches to a parallel set of Argos parameters:

| Normal param | LB equivalent | DTE Key | Description |
|---|---|---|---|
| ARGOS_MODE | LB_ARGOS_MODE | LBP04 | Mode in low battery |
| TR_NOM | LB_ARGOS_TX_REPETITION | **ARP06** (fw name `TR_LB`) | TX interval in LB, 30..1200 s |
| GNSS_EN | LB_GNSS_EN | LBP06 | GPS in LB |
| DUTY_CYCLE | LB_ARGOS_DUTY_CYCLE | LBP05 | Duty cycle mask in LB |
| ARGOS_DEPTH_PILE | LB_ARGOS_DEPTH_PILE | LBP08 | Depth pile in LB |
| GNSS_ACQ_TIMEOUT | LB_GNSS_ACQ_TIMEOUT | LBP09 | GPS timeout in LB |
| NTRY_PER_MESSAGE | LB_NTRY_PER_MESSAGE | LBP11 | Retries in LB |
| SHUTDOWN_NTIME_SAT | LB_SHUTDOWN_NTIME_SAT | LBP14 | Session TX limit in LB |

**Typical LB config for turtles**: `LB_ARGOS_MODE=5` (keep SURFACING_BURST), `LB_GNSS_EN=0` (Doppler only), `LB_ARGOS_TX_REPETITION=120` (double interval).

## E.2 Zone mode (geofence)

When out-of-zone detection is enabled (`ZONE_ENABLE_OUT_OF_ZONE_DETECTION_MODE=1`), the device switches to zone-specific parameters outside the configured geofence:

| Normal param | Zone equivalent | DTE Key |
|---|---|---|
| ARGOS_MODE | ZONE_ARGOS_MODE | ZOP11 |
| TR_NOM | ZONE_ARGOS_REPETITION_SECONDS | ZOP10 |
| DUTY_CYCLE | ZONE_ARGOS_DUTY_CYCLE | ZOP12 |
| ARGOS_DEPTH_PILE | ZONE_ARGOS_DEPTH_PILE | ZOP08 |
| NTRY_PER_MESSAGE | ZONE_ARGOS_NTRY_PER_MESSAGE | ZOP13 |
| GNSS_ACQ_TIMEOUT | ZONE_GNSS_ACQ_TIMEOUT | ZOP17 |

## E.3 HAULED mode

When the device has been dry for > `HAULED_IDLE_THRESHOLD_H` hours (default 24 h, opt-in via `HAULED_DETECT_EN`), the comm-side params are overridden to a conservative HAULED profile (typically LEGACY mode + 2 h interval + GNSS off or REUSE_LAST).

`HMP10 HAULED_ARGOS_MODE` allowed values were restricted (`49687eec`): **SURFACING_BURST is not allowed** — auto-promoted to LEGACY at config read for legacy persisted configs; DTE PARMW rejects value 5. Allowed: LEGACY, DUTY_CYCLE, DOPPLER, PASS_PREDICTION.

Cooldown / rate-limit gates still apply on top. See [13 — Underwater & Behavioral Modes2 § E](13-‐-Underwater-and-Behavioral-Modes.md#part-e--hauled-mode-auto-detection-hmp00hmp13) for full state machine.

## E.4 Rolling rate limiter — applies to ALL TX (RLP01–RLP03)

A **rolling-window TX cap** to bound battery usage in edge scenarios where the device would otherwise burst more often than the deployment budget allows. **Off by default — opt-in only.**

> **Added**: Plan 1, commit `a54a06f2` (2026-05). MAX_CAP bumped 32 → 128 in `143aedc9`.
> **Source**: [`core/services/rate_limiter.cpp/hpp`](../../core/services/rate_limiter.cpp).

### Motivation

LinKit v4 already has several TX-cadence mechanisms: `ARGOS_TX_REPETITION`, `MIN_SURFACE_CYCLE_INTERVAL_S`, `SURFACING_BURST_INITIAL_INTERVAL / STEP / MAX`, `COOLDOWN_TRIGGER_MODE`. These are **per-event** or **per-cycle**. None enforces a **total budget over time** — a device that detects 50 surfaces in 12 hours could fire 50 cycles regardless of any per-cycle setting. The Rate Limiter caps that.

Use cases:
- **Predictable battery budget**: cap at e.g. 10 TX/hour → known max current draw
- **CLS contract compliance**: Argos contracts often specify max messages/day per device
- **Storm scenarios**: floating debris with the tracker bouncing surface/UW dozens of times can otherwise produce sustained TX bursts

The rate limiter is **always applied** when enabled — including the first ping of a SURFACING_BURST. This is the **single Plan 1 exception to priority #3** (first-TX-fast): when battery (priority 2) and first-TX-fast conflict, battery wins. Documented in [CLAUDE.md §5](../../.claude/CLAUDE.md).

### Mechanism — sliding window (noinit + CRC16)

```cpp
struct RateLimiterNoinit {
    std::time_t ring[MAX_CAP];     // up to 128 timestamps (compile-time bound)
    uint16_t    count;             // current entries
    uint16_t    head;              // next write index
    uint16_t    crc;               // CRC16 over the above
};
```

`MAX_CAP = 128` is the hard upper bound on `RATE_LIMIT_MAX_TX`. Noinit footprint: 1024 bytes ring + 8 bytes meta + CRC.

`RateLimiter::record_tx(now)` is called at every Argos TX (just before send). When enabled: push `now` to ring, compute CRC, save struct, persist to `.noinit` (survives WDT, lost on power-off). When disabled (`RATE_LIMIT_EN=0`), this is a no-op.

`RateLimiter::is_blocked(now, &reschedule_in_s)` is consulted at the top of `ArgosTxService::service_next_schedule_in_ms`. Returns true if `RATE_LIMIT_EN = true` AND count of timestamps in `[now - RATE_LIMIT_WINDOW_S, now]` ≥ `RATE_LIMIT_MAX_TX`. When blocked, `reschedule_in_s` is the time until the oldest in-window TX falls out — the soonest moment one slot becomes free.

### RTC robustness

Works with the [virtual RTC fallback](10-‐-GPS-Guide.md#e3-virtual-rtc-fallback) because it uses **relative-time deltas only** (`now − ring[i]`). On virtual → real epoch transition, `reset_for_rtc_sync()` clears the ring — otherwise old virtual-time timestamps would appear billions of seconds in the past after the jump.

### Parameters

| Key | Name | Encoding | Default | Range | Meaning |
|---|---|---|---|---|---|
| **RLP01** | `RATE_LIMIT_EN` | BOOL | `false` | 0/1 | Master enable. When false, the rate limiter is a no-op. |
| **RLP02** | `RATE_LIMIT_WINDOW_S` | UINT | 3600 | 60–86400 | Sliding window duration (s). |
| **RLP03** | `RATE_LIMIT_MAX_TX` | UINT | 10 | 1–128 | Max TX allowed in a rolling window. Capped at `MAX_CAP=128`. |

### Example configurations

- **Default (10 TX/h)**: `RLP01=1, RLP02=3600, RLP03=10` — typical Argos contract floor
- **Hourly burst floor (30/h)**: `RLP02=3600, RLP03=30` — higher-budget deployment
- **Daily cap (100/day)**: `RLP02=86400, RLP03=100` — multi-day rolling window
- **Maximum (128/day)**: `RLP02=86400, RLP03=128` — at MAX_CAP
- **Off (default)**: `RLP01=0` — relies on per-cycle cadence only

### Interaction with cooldown / HAULED / SURFACING_BURST

**With cooldown** — independent and stacked. Both must pass:
```
service_next_schedule_in_ms():
    if (is_in_cooldown(now))             return SCHEDULE_DISABLED
    if (RateLimiter::is_blocked(now, ...)) return time_until_slot_free * 1000
    ... (normal scheduling)
```

**With HAULED** — `HAULED_ARGOS_MODE` override applies but rate limiter stays active.

**With SURFACING_BURST** — applies to every TX **including the immediate Doppler #1**. If the limiter is blocking, the surface event is **lost as a "passive surfacing"** (counted via `ServiceManager::notify_passive_surfacing()`) and no TX fires. Next surface event will retry.

### State persistence

| Event | Ring buffer |
|---|---|
| Normal TX | Push timestamp |
| Disable mid-deploy (RLP01=0) | Ring kept, no new writes; queries return false |
| Re-enable | Ring resumes counting |
| WDT reset | Survives via `.noinit` + CRC16 |
| Power-off (storage mode) | Lost |
| RTC virtual → real | Ring cleared (`reset_for_rtc_sync()`) |
| CRC mismatch at boot | Ring zeroed |
| All entries `> now` at restore | Cleared |

### Debugging counters

- `RateLimiter::s_noinit.count` — current entries in ring (compare with RLP03)
- `passive_count` — surface events lost to rate-limit gate

If `passive_count > 0` in field data: device is configured tighter than actual surface frequency. Either increase `RLP03` or reconsider deployment plan. If `passive_count = 0` after a month with `RLP01=1`: limit isn't biting → maybe over-conservative.

## E.5 Spacing-guard (uptime-based, RTC-immune)

Added in Plan 1 follow-up (`49687eec`). `m_last_tx_uptime_ms` in `ArgosTxService` is updated on TX-complete; `apply_spacing_guard` defers immediate-schedule sites (Doppler #1, GNSS TX #1 after fix) by `surfacing_burst_init_s`.

**Uptime-based** (uses `PMU::get_timestamp_ms()`), **immune to RTC reset**. Complements the rate limiter — guarantees minimum spacing even on virtual-RTC sealed devices that haven't synced. Where the rate limiter caps total volume in a rolling window, the spacing-guard prevents back-to-back firing of the *same* immediate-schedule site (e.g. two Doppler #1 within milliseconds across an RTC discontinuity).

## E.6 REUSE_LAST GNSS strategy

When `gnss_strategy = BaseGnssStrategy::REUSE_LAST` (e.g. via `HMP13=1` in HAULED, or any future per-phase override from Plan 2), the depth-pile cache is consulted instead of powering on GPS. A cached fix older than `GNSS_REUSE_FIX_MAX_AGE_S` (GNP50, default 24 h) is rejected, and the firmware falls back to Doppler-only TX automatically. Standard low-power positioning path when the animal is unlikely to have moved.

---

# Part F — Message formats (bit layouts)

All packets are packed **MSB-first** (big endian) using variable-length bit fields. The firmware uses `PACK_BITS()` from `core/util/bitpack.hpp` to build packets sequentially.

## F.1 Message type IDs (3-bit header)

Every frame starts with a **3-bit type header** (MSB first), except the **Doppler family**, whose whole first byte is `0x00`. A GNSS frame can never start with `0x00`: its header `000` is followed by the day of month, which is 1 to 31. The receiver identifies a frame from byte 0, the header and the payload size. A ready-made identification tree and decoder are in [F.17](#f17-operator-decoding-guide-turtle-profile).

| Type ID | First bits | Name | Modulation | Bits | When Used |
|---|---|---|---|---|---|
| none | byte 0 = `0x00`, VER = `00` | [Doppler, legacy](#f6a-legacy-doppler) | any | 24 | No GPS, battery only |
| none | byte 0 = `0x00`, VER = `01`, EXT = `0` | [DX1 Doppler](#f6b-dx1-doppler-turtle-extension) | any | 24 / 32 / 128 | Turtle: dive summary + SWS health inside the Doppler (v4.2.1+, `DIVE_INFO_MESSAGE` build) |
| none | byte 0 = `0x00`, VER = `01`, EXT = `1` | [DX1 dive frame](#f6c-dx1-dive-frame) | LDA2 | 192 | Turtle: last 5 dives + 24 h dry timeline, at most once per surfacing and per 2 h |
| 0 | `000` | [GNSS Short](#f3-short-packet-gnss-single-fix) | LDK or LDA2 | 96 | Single GPS fix + heading + altitude |
| 0 | `000` | [GNSS Long](#f4-long-packet-gnss-multi-fix) | LDA2 | 192 | Multi-fix GPS pile (header shared with Short, told apart by size: 24 B, Short is 12 or 16 B) |
| 1 | `001` | [Sensor](#f5-sensor-packet-gnss--sensors) | LDA2 | 192 | GPS + environmental sensors (LinkIt generic) |
| 2 | `010` | [Fastloc](#f7-fastloc-packet-degraded-gnss) | LDA2 | 192 | Degraded GPS fix + quality metadata (`GNP45=1`) |
| 3 | `011` | *(unused)* | | | Earlier versions of this page listed the Doppler here. It was never sent with this header: see the first row |
| 4 | `100` | [RSPB Long](#f9-rspb-long-packet-bird-tracker) | LDA2 | 192 | RSPB: GPS + all sensors + AXL XYZ + mortality |
| 5 | `101` | [RSPB Short](#f10-rspb-short-packet-bird-tracker-compact) | LDK | 122 | RSPB: GPS + compact sensors + mortality |
| 6 | `110` | [RSPB Doppler](#f11-rspb-doppler-packet) | VLDA4 | 24 | RSPB: battery SOC + activity + mortality |
| 7 | `111` | [CloudLocate](#f8-cloudlocate-packet-raw-gnss-measurements) | LDK/LDA2 | 128/192 | Raw GNSS measurement blob for cloud positioning (`GNP45=2`) |
| 1 | `001` | [Woodbuoy, temperature](#f16-woodbuoy-sensor-packet-cls) | LDK | 128 | CLS woodbuoy (`WOODBUOY_SENSOR_MSG`): same header as Sensor, told apart by its size (16 B, not 24 B) |
| 5 | `101` | [Woodbuoy, temperature + barometer](#f16-woodbuoy-sensor-packet-cls) | LDK | 128 | CLS woodbuoy: **same header and size as RSPB Short**: only the beacon's product tells them apart |

**Sizes on air.** The module pads every frame to its modulation, and KIM2 and SMD pad the same way: an LDK frame is always 16 B, an LDA2 frame is rounded up to a multiple of 4 B (4 to 24 B), a VLDA4 frame is 3 B. The same frame therefore reaches the ground with different lengths:

| Frame | VLDA4 | LDA2 | LDK |
|---|---|---|---|
| Doppler, legacy (24 bits) | 3 B | 4 B (1 zero byte) | 16 B (13 zero bytes) |
| DX1 Doppler | 3 B (head) | 4 B (head + CRC) | 16 B (head + CRC + behaviour block) |
| GNSS Short (96 bits) | does not fit | 12 B | 16 B (4 zero bytes) |
| CloudLocate MEASC12 (128 bits) | does not fit | 16 B | 16 B |
| GNSS Long, Sensor, Fastloc, CloudLocate MEAS20, DX1 dive frame | does not fit | 24 B | does not fit |

When **adaptive modulation** (`ARP54=1`) is enabled, the firmware picks the modulation per frame. With it off (the default, and the turtle templates) every frame goes out on the modulation of the master RCONF (`IDP14`). A frame the master cannot carry is either escalated to LDA2 (GNSS Short/Long, Fastloc) or gives its slot to a smaller frame (CloudLocate MEAS20 and the dive frame on an LDK master: Doppler or cached position instead).

## F.2 Error correction & CRC

- **LDK and VLDA4** modulations: CRC8 and BCH FEC are added by the satellite module (SMD or KIM2). The firmware payload is the raw user data only.
- **LDA2** modulation: the satellite module does **not** add CRC on air. To detect corruption, the firmware embeds a **CRC8 in byte 23** (last byte of every 192-bit LDA2 frame). CRC computed by `CRC8::checksum` over bits 0..183 (bytes 0..22): Argos-specific CRC8 with polynomial equivalent `0x1070 << 3` (= `0x8380`), init `0`, calculated bit-by-bit MSB-first (check value: `"123456789"` gives `0xF4`). The six 24-byte LDA2 frames carry this byte-23 CRC: Long, Sensor, Fastloc, RSPB Long, CloudLocate MEAS20 and the DX1 dive frame. Receivers MUST verify CRC8 and discard invalid frames.
- **DX1 head CRC**: the DX1 Doppler (4 B and 16 B views) and the DX1 dive frame also carry the same CRC8 computed over bytes 0..2 only, in byte 3. The 3-byte VLDA4 view has no room for it.
- **No firmware CRC**: GNSS Short and CloudLocate MEASC12 rely on the module. On an LDA2 master they go out with no CRC at all, so corruption cannot be detected on those two.

```python
def lda2_crc8(payload23: bytes) -> int:
    """Argos LDA2 CRC8 over the first 23 bytes (184 bits) of a frame."""
    crc = 0
    for b in payload23:
        crc ^= b << 8
        for _ in range(8):
            if crc & 0x8000:
                crc ^= 0x8380  # = 0x1070 << 3
            crc = (crc << 1) & 0xFFFF
    return (crc >> 8) & 0xFF

def verify_lda2(frame24: bytes) -> bool:
    assert len(frame24) == 24
    return lda2_crc8(frame24[:23]) == frame24[23]
```

## F.3 Short Packet (GNSS Single Fix)

**Type ID: 0 (`000`). 96 bits: 12 B on LDA2, 16 B on LDK (4 zero bytes).** Used when `ARGOS_DEPTH_PILE=1` or only one fix is available. Header `000` shared with Long Packet: receivers disambiguate by frame size (12 or 16 B = Short, 24 B = Long). Byte 0 is never `0x00` (the day is 1 to 31), which tells a 16-byte Short from a 16-byte Doppler.

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|---|---|---|---|
| 0 | 3 | Header | `0b000` |
| 3 | 5 | Day | Day of month (1-31) |
| 8 | 5 | Hour | Hour (0-23) |
| 13 | 6 | Minute | Minute (0-59) |
| 19 | 21 | Latitude | See [GPS Encoding](#f13-gps-coordinate-encoding) |
| 40 | 22 | Longitude | See [GPS Encoding](#f13-gps-coordinate-encoding) |
| 62 | 7 | Speed | `(ground_speed_m_s * 3600) / 2000000` |
| 69 | 1 | Out-of-zone | 1 = device outside geofence |
| 70 | 8 | Heading | `heading_degrees / 1.42` |
| 78 | 8 | Altitude | `altitude_mm / (1000 * 40)`. 255 = no 3D fix |
| 86 | 7 | Battery | `(voltage_mV - 2700) / 20` (0-127) |
| 93 | 1 | Low battery | 1 = battery below threshold |
| 94 | 2 | *(padding)* | Unused (zeros) |

**No valid GPS fix**: Latitude, longitude, and speed fields are filled with all 1s (`0x1FFFFF`, `0x3FFFFF`, `0x7F`).

### Decoding Example (Python)

```python
def decode_short_packet(data: bytes):
    """Decode a 12-byte Argos short packet."""
    bits = int.from_bytes(data, 'big')
    total = 96

    def extract(offset, width):
        return (bits >> (total - offset - width)) & ((1 << width) - 1)

    header   = extract(0, 3)    # Should be 0b000
    day      = extract(3, 5)
    hour     = extract(8, 5)
    minute   = extract(13, 6)
    lat_raw  = extract(19, 21)
    lon_raw  = extract(40, 22)
    speed_r  = extract(62, 7)
    ooz      = extract(69, 1)
    heading_r= extract(70, 8)
    alt_raw  = extract(78, 8)
    batt_raw = extract(86, 7)
    low_batt = extract(93, 1)

    # Decode latitude (21 bits, bit 20 = sign)
    if lat_raw & (1 << 20):
        lat = -((lat_raw & 0xFFFFF) / 10000.0)
    else:
        lat = lat_raw / 10000.0

    # Decode longitude (22 bits, bit 21 = sign)
    if lon_raw & (1 << 21):
        lon = -((lon_raw & 0x1FFFFF) / 10000.0)
    else:
        lon = lon_raw / 10000.0

    speed_kmh   = speed_r * 2000000 / 3600  # Back to mm/s, then /1000 for m/s
    heading_deg = heading_r * 1.42
    altitude_m  = alt_raw * 40 if alt_raw != 255 else None
    voltage_mV  = batt_raw * 20 + 2700

    # Check for invalid fix (all 1s)
    valid = not (lat_raw == 0x1FFFFF and lon_raw == 0x3FFFFF)

    return {
        'day': day, 'hour': hour, 'minute': minute,
        'latitude': lat if valid else None,
        'longitude': lon if valid else None,
        'speed_m_s': speed_kmh / 1000 if valid else None,
        'heading_deg': heading_deg,
        'altitude_m': altitude_m,
        'battery_mV': voltage_mV,
        'low_battery': bool(low_batt),
        'out_of_zone': bool(ooz),
        'valid': valid,
    }
```

## F.4 Long Packet (GNSS Multi-Fix)

**192 bits / 24 bytes (LDA2).** Used when `ARGOS_DEPTH_PILE > 1` and multiple fixes are available. Packs up to **3 GPS entries** per message.

> **Breaking change (firmware vNext)**: previously 224 bits / 28 bytes with 4 GPS entries. The 4th entry was already silently truncated by the SMD module to fit the 24-byte LDA2 frame, and the new firmware adds an 8-bit CRC at byte 23 + a 3-bit type header at bit 0 — so GPS[3] is dropped outright and the packet is now exactly 24 bytes.

### Bit Layout

| Bit Offset | Width | Field | Notes |
|---|---|---|---|
| 0 | 3 | Header | `0b000` (Type 0, shared with Short Packet) |
| 3 | 5 | Day | Day of most recent fix |
| 8 | 5 | Hour | |
| 13 | 6 | Minute | |
| 19 | 21 | GPS[0] Latitude | Most recent fix |
| 40 | 22 | GPS[0] Longitude | |
| 62 | 7 | GPS[0] Speed | |
| 69 | 1 | Out-of-zone | |
| 70 | 7 | Battery voltage | |
| 77 | 1 | Low battery | |
| 78 | 4 | Delta-time-loc | Time interval code between GPS entries |
| 82 | 21 | GPS[1] Latitude | |
| 103 | 22 | GPS[1] Longitude | |
| 125 | 21 | GPS[2] Latitude | |
| 146 | 22 | GPS[2] Longitude | |
| 168 | 16 | *(reserved)* | Zero-padded |
| 184 | 8 | CRC8 | Argos LDA2 CRC8 over bits 0..183 |

Header `000` is shared with Short Packet — receivers disambiguate by frame size (12 B LDK = Short, 24 B LDA2 = Long). GPS entries are stored **most recent first**. By default (version=0) the time of GPS[N] = timestamp - (N × delta_time_loc).

> **Note.** The short-lived "v2 skip fields" extension (bit 168 format-version + per-position
> skips, firmware 2026-06) was **removed 2026-07**: the frame is the plain legacy layout,
> bits 168+ are always zero and dating is the uniform `−N×Δ` rule.

### Depth pile drainage

With the 3-fix limit, deeper piles need more transmissions. With `ARGOS_DEPTH_PILE = N`, the pile is split into `ceil(N/3)` slots; slots that contain only one fix are emitted as **short packets (LDK 12 bytes)** instead of long packets.

| `ARGOS_DEPTH_PILE` | Slots | Per-slot fix count | Modulation per slot |
|---|---|---|---|
| 1 | 1 | 1 | LDK |
| 2 | 1 | 2 | LDA2 |
| 3 | 1 | 3 | LDA2 |
| 4 | 2 | 3 + 1 | LDA2 + LDK |
| 8 | 3 | 3 + 3 + 2 | LDA2 ×3 |
| 24 | 8 | 3 ×8 | LDA2 ×8 |

### Delta-Time-Loc Codes (4 bits, 0-15)

| Code | Interval | Code | Interval |
|---|---|---|---|
| 1 | 10 min | 9 | 12 hours |
| 2 | 15 min | 10 | 24 hours |
| 3 | 30 min | 11 | **1 min** |
| 4 | 1 hour | 12 | **2 min** |
| 5 | 2 hours | 13 | **5 min** |
| 6 | 3 hours | 14 | **20 min** |
| 7 | 4 hours | 15 | **45 min** |
| 8 | 6 hours | | |

Controlled by `ARP11` (DLOC_ARG_NOM).

**Breaking change v4.0.5**: Codes 6-10 re-mapped. Old: 6=6h, 7=12h, 8=24h. New: 6=3h, 7=4h, 8=6h, 9=12h, 10=24h. Codes 11-15 are new.

### Decoding Example (Python)

```python
def decode_gnss_long_packet(data: bytes):
    """Decode a 24-byte GNSS Long packet (LDA2, 192 bits with CRC8 byte 23)."""
    if len(data) != 24 or not verify_lda2(data):
        return {'error': 'invalid LDA2 frame (size or CRC8)'}

    bits = int.from_bytes(data, 'big')
    pos = 0
    def extract(width):
        nonlocal pos
        v = (bits >> (192 - pos - width)) & ((1 << width) - 1)
        pos += width
        return v

    if extract(3) != 0b000:
        return {'error': 'unexpected header (expected 000)'}

    result = {'day': extract(5), 'hour': extract(5), 'minute': extract(6), 'gps': []}
    # GPS[0] full
    lat0, lon0 = extract(21), extract(22)
    result['gps'].append({
        'lat': decode_latitude(lat0),
        'lon': decode_longitude(lon0),
        'speed_m_s': extract(7) * 2000000 / 3600 / 1000,
    })
    result['out_of_zone'] = bool(extract(1))
    result['battery_mV']  = extract(7) * 20 + 2700
    result['low_battery'] = bool(extract(1))
    result['delta_time_loc'] = extract(4)
    # GPS[1..2] lat/lon only
    for i in range(2):
        lat, lon = extract(21), extract(22)
        if lat == 0x1FFFFF and lon == 0x3FFFFF:
            result['gps'].append(None)
        else:
            result['gps'].append({'lat': decode_latitude(lat), 'lon': decode_longitude(lon)})
    # Per-entry time (most-recent-first), uniform grid:
    #   date(GPS[N]) = base - N * delta_time_loc
    return result
```

## F.5 Sensor Packet (GNSS + Sensors)

**192 bits / 24 bytes (LDA2).** Combines one GPS fix with environmental sensor data. Used when any sensor has `ENABLE_TX_MODE != OFF`.

The frame is always emitted at full LDA2 size so that **CRC8 lands at byte 23**. Useful sensor data fits in **184 bits** (`LDA2_DATA_BITS`). The adaptive LDK fallback for tiny sensor packets is disabled — sensor packets always go on LDA2.

### Base Fields (always present)

| Bit Offset | Width | Field | Encoding |
|---|---|---|---|
| 0 | 3 | Header | `0b001` (Type 1) |
| 3 | 5 | Day | |
| 8 | 5 | Hour | |
| 13 | 6 | Minute | |
| 19 | 21 | Latitude | |
| 40 | 22 | Longitude | |
| 62 | 7 | Speed | |
| 69 | 1 | Out-of-zone | |
| 70 | 7 | Battery voltage | |
| 77 | 1 | Low battery | |
| **78** | **5** | **Sensor mask** | MSB-first: ALS, PH, Pressure, SeaTemp, AXL (1=present, 0=absent) |

**= 83 bits base + mask** (3-bit header + 75 bits payload + 5-bit sensor mask). Sensor fields appended starting at bit 83 in the order **ALS → PH → Pressure → SeaTemp → AXL**, only for the bits set in the mask. The mask makes the packet **self-describing** — receivers no longer need an external sensor-config DB.

### Sensor Fields (appended in order if enabled with TX mode)

| Sensor | Width | Pre-encoding | Decode Formula |
|---|---|---|---|
| ALS (ambient light) | 17 bits | Raw ADC value | `value` (lumens raw) |
| pH | 14 bits | `pH * 1000` | `value / 1000.0` |
| Pressure (bar) | 15 bits | `pressure_hPa * 1000` | `value / 1000.0` (hPa) |
| Pressure (temp) | 14 bits | `(temp_C + 40) * 100` | `value / 100.0 - 40.0` (°C) |
| Sea temperature | 21 bits | `(temp_C + 126) * 1000` | `value / 1000.0 - 126.0` (°C) |
| Thermistor (RSPB) | 14 bits | `(temp_C + 40) * 100` | `value / 100.0 - 40.0` (°C) |
| AXL temp | 14 bits | `(temp_C + 40) * 100` | `value / 100.0 - 40.0` (°C) |
| AXL X-axis | 15 bits | `(accel_g + g_range) * 1000` | `value / 1000.0 - g_range` (g) |
| AXL Y-axis | 15 bits | *(same)* | *(same)* |
| AXL Z-axis | 15 bits | *(same)* | *(same)* |
| AXL activity | 8 bits | Raw (0-255) | `value` |
| Mortality confidence | 7 bits | Raw (0-100 %) | `value` (%) |

**g_range** depends on `AXP08` (AXL_SENSOR_MEASUREMENT_RANGE): 0=2.0g, 1=4.0g, 2=8.0g, 3=16.0g.

### Board-specific variants

**RSPB (bird tracker):**
- Thermistor uses 14 bits (offset +40, scale ×100) instead of sea temp's 21 bits
- Accelerometer: **activity only** (8 bits) — X/Y/Z axes and temp are dropped
- Mortality confidence appended (7 bits) if `ENABLE_MORTALITY_SENSOR`

**LinkIt V4 (marine):**
- Sea temperature uses 21 bits (offset +126, scale ×1000)
  - ⚠️ **LoRa uses a DIFFERENT scale for the same reading**: its field is 14 bits and
    carries `(°C + 126) × 100` (decoder `raw/100 − 126`). One value is cached firmware-side
    at this ×1000 scale and the LoRa builder divides by 10 for its narrower field. Never
    transpose a formula from one transport to the other — see page 12.
  - Between 2026-05-13 and 2026-09, this Argos field carried the ×100 value by mistake
    (a LoRa-motivated fix applied to the shared encoder). Sea temperatures decoded with
    the formula above over that window read ≈ −111 °C and should be discarded or rescaled
    as `raw/100 − 126`.
- Accelerometer: full format = temp(14) + X(15) + Y(15) + Z(15) + activity(8) = **67 bits**
- No mortality field

### AXL temperature redundancy rule

When AXL is included, its die temperature (14 bits) is included only if **no other temperature source is in the packet**:
- **Pressure present** → Pressure carries temperature. AXL temp dropped.
- **SeaTemp/Thermistor present** → temperature from that 21-bit field. AXL temp dropped.
- **Neither** → AXL temperature is the only source, kept.

If the total still exceeds **184 data bits**, the firmware truncates from AXL activity LSBs (preserving XYZ as the primary AXL signal). The only realistic combo where this happens is `Pressure + SeaTemp + AXL`, truncating AXL activity from 8 to 6 bits (range 0-63 instead of 0-255).

### Size examples

| Configuration | Bits |
|---|---|
| GPS only | 83 |
| GPS + Pressure | 83 + 29 = 112 |
| GPS + Pressure + AXL (AXL temp dropped) | 83 + 29 + 53 = 165 |
| GPS + AXL only (AXL temp kept) | 83 + 67 = 150 |
| GPS + ALS + pH + Pressure + Sea Temp | 83 + 17 + 14 + 29 + 21 = 164 |
| GPS + Pressure + Sea Temp + AXL (activity truncated 8→6) | 83 + 29 + 21 + 53 = 186 → 184 |
| GPS + ALS + pH + Pressure + Sea Temp + AXL (severe truncation) | 217 | **truncated to 184 — avoid this combo in deployments** |

### RSPB Sensor Packet (Fixed Layout)

The RSPB bird tracker uses a **fixed sensor combination**: Pressure + Thermistor + AXL (compact) + Mortality. Produces a predictable 133-bit packet on every transmission.

| Bit Offset | Width | Field | Encoding |
|---|---|---|---|
| 0 | 3 | Header | `0b001` (Type 1) |
| 3 | 5 | Day | |
| 8 | 5 | Hour | |
| 13 | 6 | Minute | |
| 19 | 21 | Latitude | |
| 40 | 22 | Longitude | |
| 62 | 7 | Speed | |
| 69 | 1 | Out-of-zone | |
| 70 | 7 | Battery voltage | |
| 77 | 1 | Low battery | |
| **78** | **15** | **Pressure (hPa)** | `pressure_hPa * 1000` |
| **93** | **14** | **Pressure temp** | `(temp_C + 40) * 100` |
| **107** | **14** | **Body temperature** | `(temp_C + 40) * 100` |
| **121** | **8** | **AXL activity** | Raw (0-255) |
| **129** | **7** | **Mortality confidence** | Raw (0-100) |

**Total: 136 bits / 17 bytes** — 48 bits free before CRC8 at byte 23.

**Body temperature (thermistor)**: NTC sensor. Live bird: ~38-42 °C. Dead bird converges to ambient (~10-25 °C). Below `MORTALITY_TEMP_THRESH` (default 25 °C) scores 30 points toward mortality.

**AXL activity (compact)**: BMA400 activity score (0-255). At rest: ~0-5, walking: ~20-50, flying: ~100+. Below `MORTALITY_ACTIVITY_THRESH` (default 10) scores 40 points toward mortality.

**Mortality confidence**: EMA-smoothed (0-100%). 0-49%: ALIVE, 50-79%: SUSPECTED, 80-100% sustained over `MORTALITY_CONFIRM_DAYS` (default 3): CONFIRMED.

### Generic decoder (Python)

```python
def decode_sensor_packet(data: bytes, g_range: float = 2.0):
    """Self-describing Argos sensor packet (LDA2, 24 bytes).
    No external sensor config needed — the 5-bit mask at offset 78 tells the decoder
    which sensors are present.
    """
    if len(data) != 24 or not verify_lda2(data):
        return {'error': 'invalid LDA2 frame (size or CRC8)'}

    bits = int.from_bytes(data, 'big')
    total = len(data) * 8
    pos = 0

    def extract(width):
        nonlocal pos
        val = (bits >> (total - pos - width)) & ((1 << width) - 1)
        pos += width
        return val

    result = {}
    header = extract(3)
    if header != 0b001:
        return {'error': f'unexpected header {header:03b} (expected 001)'}
    result['day']       = extract(5)
    result['hour']      = extract(5)
    result['minute']    = extract(6)

    lat_raw = extract(21)
    lon_raw = extract(22)
    result['latitude']  = decode_latitude(lat_raw)
    result['longitude'] = decode_longitude(lon_raw)
    result['speed']     = extract(7) * 2000000 / 3600 / 1000  # m/s
    result['out_of_zone'] = bool(extract(1))
    result['battery_mV'] = extract(7) * 20 + 2700
    result['low_battery'] = bool(extract(1))

    # 5-bit sensor mask (MSB-first): ALS, PH, Pressure, SeaTemp, AXL
    mask = extract(5)
    has_als      = bool(mask & 0b10000)
    has_ph       = bool(mask & 0b01000)
    has_pressure = bool(mask & 0b00100)
    has_seatemp  = bool(mask & 0b00010)
    has_axl      = bool(mask & 0b00001)
    result['sensor_mask'] = mask

    if has_als:
        result['als_raw'] = extract(17)
    if has_ph:
        result['ph'] = extract(14) / 1000.0
    if has_pressure:
        result['pressure_hPa'] = extract(15) / 1000.0
        result['pressure_temp_C'] = extract(14) / 100.0 - 40.0
    if has_seatemp:
        # SeaTemp on LinkIt V4 (marine), Thermistor on RSPB — same 21-bit slot
        result['sea_temp_or_thermistor_C'] = extract(21) / 1000.0 - 126.0
    if has_axl:
        # AXL temperature only if no other temperature source
        if not has_pressure and not has_seatemp:
            result['axl_temp_C'] = extract(14) / 100.0 - 40.0
        result['axl_x_g'] = extract(15) / 1000.0 - g_range
        result['axl_y_g'] = extract(15) / 1000.0 - g_range
        result['axl_z_g'] = extract(15) / 1000.0 - g_range
        activity_bits = min(8, 184 - pos)
        if activity_bits > 0:
            raw = extract(activity_bits)
            result['axl_activity'] = raw << (8 - activity_bits)  # left-align if truncated
            result['axl_activity_resolution_bits'] = activity_bits

    return result


def decode_latitude(raw):
    if raw & (1 << 20):
        return -((raw & 0xFFFFF) / 10000.0)
    return raw / 10000.0

def decode_longitude(raw):
    if raw & (1 << 21):
        return -((raw & 0x1FFFFF) / 10000.0)
    return raw / 10000.0
```

## F.6 Doppler family (no GNSS)

The position-less frames. Used in SURFACING_BURST before a GPS fix (ping #1 always, and pings #2+ when nothing else applies), in the presence heartbeat after a burst, in DOPPLER mode (`ARP01=4`), and in Low battery mode with `LB_GNSS_EN=0`. The ground segment computes a Doppler position from the reception instants alone, whatever the payload.

**Identification.** Byte 0 is `0x00`, frozen forever: the old "last position index" field, never used. Byte 1 is `BATT(7) | LB(1)`, also frozen. The top two bits of byte 2 are a version, `VER`:

| `VER` (byte 2, bits 7-6) | Bit 5 of byte 2 (`EXT`) | Frame |
|---|---|---|
| `00` | `0` | [F.6a Legacy Doppler](#f6a-legacy-doppler) (byte 2 is `0x00`) |
| `01` | `0` | [F.6b DX1 Doppler](#f6b-dx1-doppler-turtle-extension) |
| `01` | `1` | [F.6c DX1 dive frame](#f6c-dx1-dive-frame) (24 B) |
| `10`, `11` | | reserved, reject |

A decoder that only knows the legacy frame reads the battery of every member of the family correctly, since bytes 0 and 1 never change.

### F.6a Legacy Doppler

**24 bits.** On air: 3 B on VLDA4, 4 B on LDA2, 16 B on LDK (zero padding, see [F.1](#f1-message-type-ids-3-bit-header)).

| Bit Offset | Width | Field | Encoding |
|---|---|---|---|
| 0 | 8 | Marker | `0x00` |
| 8 | 7 | Battery voltage | `(voltage_mV - 2700) / 20` |
| 15 | 1 | Low battery | 1 = low battery |
| 16 | 8 | *(reserved)* | `0x00` |

Example: `006400` = 3700 mV, battery not low. `000B00` = 2800 mV, low battery. CRC8 and FEC are added by the SMD/KIM2 module on air and stripped before the payload reaches the decoder: the payload itself has no CRC field.

Sent instead of the DX1 Doppler on every build without `DIVE_INFO_MESSAGE`, and on a `DIVE_INFO_MESSAGE` build when `SWS_SENSOR_ENABLE_TX_MODE` (`UNP26`) is 0 or `UNDERWATER_EN` (`UNP01`) is 0. It is bit-exact with every firmware before v4.2.1.

### F.6b DX1 Doppler (turtle extension)

**Firmware v4.2.1 and later, build option `DIVE_INFO_MESSAGE=ON`, `UNP26` = 1 or 2, `UNP01` = 1.** The Doppler carries a summary of the turtle's diving and of the saltwater-switch (SWS) health. It replaces the legacy Doppler in every regime (all modes, low battery included). Reference: [`argos_packet_builder.cpp`](../../core/services/argos_packet_builder.cpp) `build_doppler_packet`, vectors in [`tests/src/dx1_doppler_test.cpp`](../../tests/src/dx1_doppler_test.cpp) (the wire contract).

One 16-byte image is built and **each modulation sends a prefix of it**, so a modulation change never cuts a field in half:

| Modulation | Bytes on air | What it carries |
|---|---|---|
| VLDA4 | 3 (bits 0-23) | battery, LB, DRY, DEND. No CRC |
| LDA2 | 4 (bits 0-31) | the same + head CRC8 |
| LDK | 16 (bits 0-127) | the same + head CRC8 + the behaviour and health block |

On an LDA2 master (the turtle templates) the DX1 Doppler is therefore **4 bytes**, and the detailed behaviour goes in the [dive frame](#f6c-dx1-dive-frame).

**Head (every view):**

| Bit Offset | Width | Field | Decode |
|---|---|---|---|
| 0 | 8 | Marker | `0x00` |
| 8 | 7 | `BATT` | mV = 2700 + 20 × code |
| 15 | 1 | `LB` | 1 = low battery |
| 16 | 2 | `VER` | `01` |
| 18 | 1 | `EXT` | `0` = Doppler |
| 19 | 3 | `DRY` | time spent dry over the last 24 h, class: see [codes](#dx1-codes) |
| 22 | 2 | `DEND` | how the dive that just ended finished: see [codes](#dx1-codes) |
| 24 | 8 | `CRC8` | CRC8 of bytes 0-2 ([F.2](#f2-error-correction--crc)). LDA2 and LDK views only |

**Behaviour and health block (LDK view only):**

| Bit Offset | Width | Field | Decode |
|---|---|---|---|
| 32 | 2 | `LATCH` | 1 = fields below latched at the last dive start. 2 = no dive since the tracker reset (boot, or entry into operational mode): only `BLIND`, `PARTIAL`, `SURF_SEQ` are meaningful |
| 34 | 1 | `BLIND` | 1 = the 24 h window overlaps a period where the SWS was not listening (cooldown, SWS test mode): counts are low |
| 35 | 1 | `PARTIAL` | 1 = less than 24 h since the tracker reset: `N_SURF` and `D_MAX` are unknown |
| 36 | 9 | `SURF_SEQ` | number of the last completed surfacing, 1..511 then back to 1. 0 = none yet |
| 45 | 3 | `RST` | warm resets since the last power-on, saturating at 7 |
| 48 | 7 | `PCT_DRY` | 0 = unknown (less than 12 h observed), else % of time dry over 24 h = code − 1 |
| 55 | 7 | `N_SURF` | surfacings in the 24 h window: E4M3 of (n + 1). 0 = unknown |
| 62 | 7 | `S_LAST` | duration of the last completed surfacing, E4M3 seconds. 0 = unknown |
| 69 | 7 | `D_PREV` | duration of the dive before it, E4M3 seconds. 0 = unknown |
| 76 | 7 | `D_MAX` | longest dive in the 24 h window, E4M3 seconds. 0 = unknown |
| 83 | 6 | `DELAY` | SWS sample delay, E3M3 of 50 µs units. 0 = unknown |
| 89 | 6 | `CONTRAST` | SWS water/air contrast × 10, E3M3. 0 = unknown or not calibrated |
| 95 | 4 | `DTO` | SWS dive timeouts, Q4 |
| 99 | 4 | `FSC` | SWS forced surfacings, Q4 |
| 103 | 4 | `SRC` | SWS stuck-detector recoveries, Q4 |
| 107 | 3 | `SURF_METHOD` | how the last surfacing was detected: 0 unknown, 1-5 detector level L1-L5, 6 forced / ADC fallback / other |
| 110 | 1 | `DFLOOR` | 1 = the adaptive SWS delay sits at its floor |
| 111 | 1 | `ADCF` | 1 = SWS ADC fault active |
| 112 | 16 | *(reserved)* | `0x0000` |

`DTO`, `FSC` and `SRC` are the SWS diagnostic counters, cumulative since power-on or a DTE clear.

**Timing: the Doppler describes the previous cycle.** `LATCH` to `D_MAX` are frozen when the animal dives, so during surfacing *k* they describe surfacing *k − 1* (`S_LAST`, `SURF_SEQ`) and the dive before it (`D_PREV`). The dive that has just ended is in the dive frame (`D_LAST`). Only `BATT`, `LB` and `DEND` are refreshed at the surface. All Doppler frames of one surfacing carry the same Argos message counter ([F.17](#mc-message-counter)).

<a id="dx1-codes"></a>
**DX1 codes** (shared by the Doppler and the dive frame):

- **E4M3** (7 bits) and **E3M3** (6 bits): quasi-logarithmic, value = `m` if `e = 0`, else `(8 + m) << (e − 1)`, with `e = code >> 3`, `m = code & 7`. The value is a **floor**: the true value lies between it and the next code. E4M3 saturates at code 127 = 245 760 s (68 h), E3M3 at code 63 = 960. Examples (E4M3): 31 = 60 s, 35 = 88 s, 65 = 1152 s, 77 = 3328 s, 98 = 20 480 s.
- **Q4** (4 bits, counters): 0-7 exact, then 8 = 8-15, 9 = 16-31, 10 = 32-63, 11 = 64-127, 12 = 128-255, 13 = 256-1023, 14 = 1024-4095, 15 = 4096 or more.
- **`DRY`** (3 bits): 0 unknown (less than 12 h observed), 1 below 2 %, 2 = 2-4 %, 3 = 4-8 %, 4 = 8-16 %, 5 = 16-32 %, 6 = 32-64 %, 7 = 64 % or more.
- **`DEND`** (2 bits): 0 unknown, 1 surfacing detected normally, 2 the SWS dive timeout fired at least once during the dive, 3 forced surfacing or ADC fault.
- **24 h window**: the four completed 6-hour blocks before the current one, counted from the tracker reset (not aligned on UTC).

Examples (from the test vectors): `00644D45` (LDA2) = 3700 mV, DRY 3 (4-8 %), DEND 1, CRC good. `00644D4541D8107D1C19A95200080000` (LDK) = the same head, `SURF_SEQ` 59, `PCT_DRY` 7 %, `N_SURF` 59, `S_LAST` ≥ 88 s, `D_PREV` ≥ 1152 s, `D_MAX` ≥ 3328 s, `DELAY` 1000 µs, contrast ≥ 14.4, detected at level L2.

### F.6c DX1 dive frame

**24 bytes, LDA2 only. Same build and parameters as the DX1 Doppler, plus `ARP01 = SURFACING_BURST`, `ARP54 = 0` and an LDA2 master.** Never the first TX of a surfacing, at most one per surfacing and one every 2 h. It takes a ping #2+ or a presence heartbeat that has no CloudLocate or degraded PVT to send. It goes after a cached position, except when no dive frame went on air for 6 h (or none since boot): then it goes before. A surfacing with no known dive and no known 2 h bin sends none. Reference: `build_dive_frame` and `ArgosTxService::dive_frame_due()`.

| Bit Offset | Width | Field | Decode |
|---|---|---|---|
| 0 | 24 | Head | as the DX1 Doppler, with `EXT` = `1` |
| 24 | 8 | `CRC8` | CRC8 of bytes 0-2 |
| 32 | 9 | `SURF_SEQ` | number of the surfacing **in progress** (the Doppler of the same surfacing says one less, unless the surfacing was forced) |
| 41 | 7 | `D_LAST` | the dive that just ended, E4M3 seconds |
| 48 | 28 | `D_H1`..`D_H4` | the four dives before it, newest first, E4M3 seconds each (7 bits) |
| 76 | 7 | `S_LAST` | as in the Doppler |
| 83 | 7 | `PCT_DRY` | as in the Doppler |
| 90 | 7 | `N_SURF` | as in the Doppler (24 h window) |
| 97 | 7 | `D_MAX` | as in the Doppler (24 h window) |
| 104 | 7 | `TEMP` | °C = (code − 21) / 2, −10 to +53 °C, 0 = unknown. nRF52840 die temperature at the last underwater SWS sample of dive `D_LAST`: a proxy for the water, inside the housing |
| 111 | 72 | `BIN[0]`..`BIN[11]` | % of time dry in 2 h UTC bins, 6 bits each, `BIN[0]` = the last completed bin. 0 = unknown (bin observed less than 1 h, or no trusted clock), else % dry = 2 × (code − 1) |
| 183 | 1 | `PHASE` | parity of the 2 h UTC bin index at TX time |
| 184 | 8 | `CRC8` | CRC8 of bytes 0-22 |

E4M3 and the other codes: see [DX1 codes](#dx1-codes). A dive duration of 0 means unknown (the first dives after a boot, a dive cut by a blind period).

**Dating the bins.** Bins are aligned on even UTC hours (00:00, 02:00, ...). With the reception time `t_rx` (UTC seconds): `cur = floor(t_rx / 7200)`, and if `cur mod 2 ≠ PHASE` the frame left in the previous bin and was received just after the edge, so `cur = cur − 1`. `BIN[k]` then covers UTC `[(cur − 1 − k) × 7200, (cur − k) × 7200)`. The bins are only filled when the beacon clock was set by GNSS or by the operator (`$RTCW`): a restored or virtual clock sends every bin as unknown.

Example: `00646DA51DC385063004620FCD9A203980D040D60E610103` = 3700 mV, DRY 3, DEND 1, `SURF_SEQ` 59, dives ≥ 1408, 1280, 1152, 1792 s and one unknown, `TEMP` 28.0 °C, bins 6, 0, 100, unknown, 50, 2, 0, 84, 0, 100, 2, unknown %, `PHASE` 1.

## F.7 Fastloc Packet (Degraded GNSS)

**Type ID: 2 (`010`). 192 bits / 24 bytes (LDA2).** Sent when `GNP45=1` (GNSS_FASTLOC_MODE=DEGRADED_PVT) and the GPS obtained a 2D/3D fix that failed quality filters (hAcc or hDOP too high).

### When is it sent?

- GNSS acquisition timeout expires (`GNP05` or `GNP09`)
- GPS obtained at least one 2D or 3D fix during the session
- That fix failed the hAcc filter (`GNP21`) or hDOP filter (`GNP03`)
- `GNP45 >= 1` (GNSS_FASTLOC_MODE = DEGRADED_PVT or CLOUDLOCATE)

If multiple degraded fixes were obtained, the one with the **lowest hAcc** is selected.

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|---|---|---|---|
| 0 | 3 | Header | `0b010` (type 2) |
| 3 | 5 | Day | |
| 8 | 5 | Hour | |
| 13 | 6 | Minute | |
| 19 | 21 | Latitude | |
| 40 | 22 | Longitude | |
| 62 | 7 | Speed | |
| 69 | 8 | Heading | |
| 77 | 8 | Altitude | |
| 85 | 7 | Battery | |
| 92 | 1 | Low battery | |
| **93** | **2** | **Fix type** | 0=none, 1=dead reckoning, 2=2D, 3=3D |
| **95** | **4** | **Num satellites** | 0-15 (capped) |
| **99** | **16** | **hAcc (m)** | Horizontal accuracy (0-65535) |
| **115** | **16** | **vAcc (m)** | Vertical accuracy (0-65535) |
| **131** | **8** | **pDOP ×10** | Position DOP × 10 (0-25.5) |
| **139** | **8** | **hDOP ×10** | Horizontal DOP × 10 (0-25.5) |
| **147** | **10** | **GPS on time (s)** | Seconds GPS was powered (0-1023) |
| 157 | 27 | *(reserved)* | Zero-filled |
| **184** | **8** | **CRC8** | LDA2 CRC8 over bits 0..183 |

**Total: 192 bits / 24 bytes** (157 useful + 27 reserved + 8 CRC).

The receiver identifies a Fastloc packet by header = `010` AND packet size = 192 bits (LDA2).

## F.8 CloudLocate Packet (Raw GNSS Measurements)

**Type ID: 7 (`111`). Variable size (128 or 192 bits).** Sent when `GNP45=2` (GNSS_FASTLOC_MODE=CLOUDLOCATE). Instead of computing a position on-device, the tracker captures a raw GNSS measurement snapshot from the u-blox M10 and transmits it as an opaque blob. The u-blox CloudLocate cloud service resolves the position server-side.

### Format Constraints

| Format | Size | Argos VLDA4 | Argos LDK | Argos LDA2 | LoRa |
|---|---|---|---|---|---|
| MEASC12 | 12 B | No | **Yes** | **Yes** | **Yes** |
| MEAS20 | 20 B | No | No | **Yes** | **Yes** |
| MEAS50 | 50 B | No | No | No | **Yes** (LoRa only) |

- **MEASC12** (12 B): Most compact. Requires position hint. Compatible with sensor messages on Argos (93 bits remaining).
- **MEAS20** (20 B): Autonomous (no position hint needed). Dedicated packet, no sensor data on Argos.
- **MEAS50** (50 B): LoRa only. Highest accuracy.

> **No cross-format substitution.** An earlier version of this page said MEAS50 "automatically falls back to MEAS20 on Argos". It does not, and has not since the strict format policy of 2026-06: the firmware transmits **only** the format `GNP46` selects, and if the receiver did not produce it this session nothing is sent (the log says `configured CloudLocate format N not available`). Since 2026-10 the driver does not even ask the receiver for the other formats — a single `CFG-MSGOUT` is written, for the configured one — so the ground segment will only ever see the format the operator set. Check that the CLS/processing account expects that one.

### Bit Layout — MEASC12 Format (LDK, 128 bits)

| Bit Offset | Width | Field | Notes |
|---|---|---|---|
| 0 | 3 | Header | `0b111` (type 7) |
| 3 | 2 | Format | `00` = MEASC12 |
| 5 | 96 | MEASC12 blob | 12 bytes opaque u-blox data |
| 101 | 7 | Battery | `(voltage_mV - 2700) / 20` |
| 108 | 1 | Low battery | 1 = below threshold |
| 109 | 1 | **Time-present flag** | `1` = capture time follows. `0` = no time — do not substitute the reception time (see the dating rule under MEAS20) |
| 110 | 17 | **Seconds-of-day** | UTC seconds since midnight (0..86399) of the measurement capture, **only if flag=1**. Combine with the day from the Argos Doppler pass for the absolute instant. |
| 127 | 1 | *(reserved)* | Zero-filled |

**Total: 128 bits / 16 bytes (LDK modulation)**.

> **Backward compatibility (2026-06):** the time-present flag occupies bit 109, which legacy firmware always left 0 (zero-padding). A decoder reads bit 109: `0` → legacy frame, ignore time; `1` → read the 17-bit seconds-of-day. Old archived frames decode unchanged.

### Bit Layout — MEAS20 Format (LDA2, 192 bits)

| Bit Offset | Width | Field | Notes |
|---|---|---|---|
| 0 | 3 | Header | `0b111` |
| 3 | 2 | Format | `01` = MEAS20 |
| 5 | 160 | MEAS20 blob | 20 bytes opaque u-blox data |
| 165 | 7 | Battery | |
| 172 | 1 | Low battery | |
| 173 | 1 | **Time-present flag** | `1` = capture age follows, and it is trustworthy. `0` = **do not date this frame** (see the dating rule below) |
| 174 | 10 | **Capture age** | Seconds between capture and TX, **only if flag=1**. Range **0..1022** since 2026-10 — 1023 is never emitted. Absolute instant = Argos reception time − age. MEAS20 uses **age** (not seconds-of-day) because only 11 bits fit before the CRC8 — the cloud already knows the reception time, and an age is immune to the tag's absolute clock error. |
| **184** | **8** | **CRC8** | LDA2 CRC8 over bits 0..183 |

**Total: 192 bits / 24 bytes (LDA2)**.

> **Backward compatibility (2026-06):** bit 173 was always 0 in legacy frames (zero-padding before CRC8). Decoders read it: `0` → no time (legacy); `1` → 10-bit age.

### Dating rule (changed 2026-10 — read before resolving any frame)

**`flag = 0` means "this frame cannot be dated", not "this frame is old firmware".** Until 2026-10 the flag was set whenever the tag happened to hold a non-zero clock, and the age field was then clamped into range. Two situations produced a confident-looking wrong answer:

- the clock went **backwards** between capture and transmission — a reset restores `LAST_KNOWN_RTC`, which the flash-write cadence can place up to half an hour in the past, while the blob survives in the depth pile. The clamp encoded age `0`, i.e. "captured just now";
- the age **exceeded** 1023 s — a surfacing burst re-sending a cached snapshot reaches that in seventeen minutes. Saturation encoded "captured 1023 s ago" for a blob that could be hours old.

Since 2026-10 the firmware withholds the flag in both cases, and the Argos live path drops the CloudLocate frame entirely in both (the burst sends a Doppler ping instead): on Argos an undated blob is also an unresolvable one. Consequences for the ground segment:

1. **Never substitute the reception time for a missing age.** On `flag = 0`, either discard the frame or resolve it as undated and mark the result as such. A wrong `DateTime` does not produce an error from the resolution service — it produces a position, in the wrong place, indistinguishable from a good one.
2. **An age of exactly 1023 identifies pre-2026-10 firmware.** Frames archived before this change may carry it, and their true age is unbounded; treat them as undated.
3. `flag = 1` now carries a positive assertion: the age was measured across an unbroken clock epoch and fits the field exactly.

The same reasoning does **not** apply to MEASC12, whose seconds-of-day field carries the tag's absolute clock error by construction (there is no second reading to difference it against). That is the main reason MEAS20 is the format of choice on Argos.

> ⚠️ **The "Cloud Resolution" block below is UNVERIFIED** and is known to be wrong in at least two respects: it tells the caller to send the raw reception time as `DateTime`, which contradicts the dating rule above (the age must be subtracted), and its endpoint, field names and authentication have never been checked against u-blox's published CloudLocate API. Do not implement a ground-side resolver from it without confirming the current API contract with u-blox first.

The MEASC12 variant (128 bits) does **not** carry a firmware CRC. On LDK the SMD/KIM2 module adds its own. On an LDA2 master (adaptive off) it goes out as a 16-byte LDA2 frame with no CRC at all, so a corrupted MEASC12 cannot be detected there: on an LDA2 master, prefer MEAS20.

### Cloud Resolution

```
POST https://locationapi.services.u-blox.com/v1/unipos/s2s/location/get
Authorization: Bearer <GNP31 token>
Content-Type: application/json

{
    "GNSSMeasurements": "<base64-encoded blob>",
    "DateTime": "<ISO8601 timestamp of satellite reception>"
}
```

For MEASC12, also provide `ApproximateLocation`. Returns: `{"Location": {"Lat": ..., "Lon": ..., "Unc68": 50.0}}`.

### Sensor Data Compatibility

| Format | Sensor data in Argos packet? | Sensor data in LoRa packet? |
|---|---|---|
| MEASC12 | **Yes** (93 bits available) | **Yes** |
| MEAS20 | No (29 bits — battery only) | **Yes** |
| MEAS50 | N/A (Argos incompatible) | **Yes** |

When sensor data is not available in the packet, a `DEBUG_WARN` is emitted at boot.

## F.9 RSPB Long Packet (Bird Tracker)

**Type ID: 4 (`100`). 192 bits / 24 bytes (LDA2).** 181 useful data bits, 3 reserved, then CRC8 at byte 23. RSPB-dedicated format with GPS, full pressure (value + temp), body temperature, accelerometer X/Y/Z + activity, and mortality confidence. Used when `RSP01 = 0` (RSPB_LONG).

| Bit Offset | Width | Field |
|---|---|---|
| 0 | 3 | Header `0b100` (type 4) |
| 3 | 5 | Day |
| 8 | 5 | Hour |
| 13 | 6 | Minute |
| 19 | 21 | Latitude |
| 40 | 22 | Longitude |
| 62 | 7 | Speed |
| 69 | 1 | Out-of-zone |
| 70 | 7 | Battery voltage |
| 77 | 1 | Low battery |
| 78 | 15 | Pressure |
| 93 | 14 | Pressure temp |
| 107 | 14 | Body temp (thermistor) |
| 121 | 15 | AXL X |
| 136 | 15 | AXL Y |
| 151 | 15 | AXL Z |
| 166 | 8 | AXL activity |
| 174 | 7 | Mortality confidence |
| 181 | 3 | *(reserved)* |
| **184** | **8** | **CRC8** |

**Total: 192 bits / 24 bytes** (181 useful + 3 reserved + 8 CRC).

## F.10 RSPB Short Packet (Bird Tracker, Compact)

**Type ID: 5 (`101`). 122 bits / 16 bytes (LDK).** Same as RSPB Long but **without pressure temperature** (14 bits saved). Used when `RSP01 = 1` (RSPB_SHORT).

| Bit Offset | Width | Field |
|---|---|---|
| 0 | 3 | Header `0b101` (type 5) |
| 3 | 5 | Day |
| 8 | 5 | Hour |
| 13 | 6 | Minute |
| 19 | 21 | Latitude |
| 40 | 22 | Longitude |
| 62 | 7 | Speed |
| 69 | 1 | Out-of-zone |
| 70 | 7 | Battery voltage |
| 77 | 1 | Low battery |
| 78 | 15 | Pressure (no temp) |
| 93 | 14 | Body temp (thermistor) |
| 107 | 8 | AXL activity |
| 115 | 7 | Mortality confidence |

**Total: 122 bits.** Fits in LDK (128 bits max) with 6 bits spare.

## F.11 RSPB Doppler Packet

**Type ID: 6 (`110`). 24 bits / 3 bytes (VLDA4).** RSPB-specific Doppler with bird status data. Used when mortality detection enabled and no GPS fix (LB mode, Doppler-only).

| Bit Offset | Width | Field | Encoding | Decode |
|---|---|---|---|---|
| 0 | 3 | Header | `0b110` (type 6) | RSPB Doppler |
| 3 | 7 | Battery SOC | Raw percentage (0-100) | `raw` % |
| 10 | 7 | Activity | `activity_score / 2` (0-127) | `raw * 2` (0-254) |
| 17 | 7 | Mortality confidence | Raw percentage (0-100) | `raw` % |

**Total: 24 bits.** Fills VLDA4 exactly.

**vs the [legacy Doppler](#f6a-legacy-doppler)** (byte 0 = `0x00`): it sends battery voltage (7b) + low battery flag (1b) + 8 bits unused. RSPB Doppler replaces this with SOC% + activity + mortality: complete bird status in 3 bytes. The DX1 extension is compiled out on RSPB.

**Mortality without GPS**: In LB mode, the mortality algorithm runs with activity + temperature only (no GPS stationarity). Confidence can reach ~70% max without GPS. See [14 — RSPB Mortality Tracker](14-‐-RSPB-Mortality-Tracker.md).

## F.12 Certification Packet

Custom payload for Argos TX power and frequency certification. Not used in production. Controlled by `CTP01-CTP04`.

## F.13 GPS coordinate encoding

Used identically by all Argos packets (and LoRa).

**Latitude (21 bits)**:
- Positive (North): `encoded = latitude * 10000`
- Negative (South): `encoded = (|latitude| * 10000) | (1 << 20)`
- Resolution: 0.0001° (~11.1 meters)

**Longitude (22 bits)**:
- Positive (East): `encoded = longitude * 10000`
- Negative (West): `encoded = (|longitude| * 10000) | (1 << 21)`
- Resolution: 0.0001° (~11.1 meters at equator)

**Decode**:
```
if (bit 20 set for lat / bit 21 set for lon):
    value = -(raw & mask) / 10000.0
else:
    value = raw / 10000.0
```

## F.14 Common field encodings

| Field | Bits | Encode | Decode | Unit | Range |
|---|---|---|---|---|---|
| Battery voltage | 7 | `(mV - 2700) / 20` | `raw * 20 + 2700` | mV | 2700-5240 |
| Speed | 7 | `(m/s * 3600) / 2000000` | `raw * 2000000 / 3600` | mm/s | 0-127 units |
| Heading | 8 | `degrees / 1.42` | `raw * 1.42` | degrees | 0-360 |
| Altitude | 8 | `mm / (1000 * 40)` | `raw * 40` | meters | 0-10160 m, 255 = invalid |
| Latitude | 21 | See above | See above | degrees | ±90 |
| Longitude | 22 | See above | See above | degrees | ±180 |

## F.15 Quick reference: decode all sensor values

| Sensor | Bits | Encoded As | Decode to Physical | Range |
|---|---|---|---|---|
| ALS | 17 | Raw ADC | `raw` lumens | 0-131071 |
| pH | 14 | `pH * 1000` | `raw / 1000` | 0.000-16.383 |
| Pressure | 15 | `hPa * 1000` | `raw / 1000` hPa | 0-32.767 hPa |
| Pressure temp | 14 | `(°C + 40) * 100` | `raw / 100 - 40` °C | -40 to +123.83 °C |
| Sea temperature | 21 | `(°C + 126) * 1000` | `raw / 1000 - 126` °C | -126 to +1972 °C |
| Thermistor | 14 | `(°C + 40) * 100` | `raw / 100 - 40` °C | -40 to +123.83 °C |
| AXL temperature | 14 | `(°C + 40) * 100` | `raw / 100 - 40` °C | -40 to +123.83 °C |
| AXL axis (X/Y/Z) | 15 | `(g + g_range) * 1000` | `raw / 1000 - g_range` g | ±g_range |
| AXL activity | 8 | Raw | `raw` | 0-255 |
| Mortality | 7 | Raw percentage | `raw` % | 0-100 |
| Battery voltage | 7 | `(mV - 2700) / 20` | `raw * 20 + 2700` mV | 2700-5240 mV |
| Battery SOC (RSPB Doppler) | 7 | Raw percentage | `raw` % | 0-100 |
| Activity (RSPB Doppler) | 7 | `activity / 2` | `raw * 2` | 0-254 |

---

## F.16 Woodbuoy Sensor Packet (CLS)

**128 bits / 16 bytes, no CRC, no sensor mask.** Built instead of the
[generic sensor packet](#f5-sensor-packet-gnss--sensors) on `WOODBUOY_SENSOR_MSG` builds
(`scripts/build_woodbuoy.sh`, CLS's KIM2 buoy: buzzer, alkaline cells, sea temperature,
barometer, no saltwater switch). Merged from CLS's `dev/cls_102026` on 2026-10-28.

| Bit Offset | Width | Field | Encoding |
|---|---|---|---|
| 0 | 3 | Header | `0b001` temperature only, `0b101` temperature + barometer |
| 3 | 5 | Day | as in the sensor packet |
| 8 | 5 | Hour | |
| 13 | 6 | Minute | |
| 19 | 21 | Latitude | as in the sensor packet (all ones without a fix) |
| 40 | 22 | Longitude | |
| 62 | 7 | Speed | |
| 69 | 1 | Out-of-zone | |
| 70 | 7 | Battery voltage | |
| 77 | 1 | Low battery | |
| 78 | 21 | Sea temperature | `(°C + 126) × 1000`, decoder `raw/1000 − 126`; `0x1FFFFF` = no reading |
| 99 | 15 | Barometer | `(hPa − 800) × 100`, decoder `raw/100 + 800`. In `0b101` frames only (0 in a `0b001` frame). Clamped since 2026-10-28: 0 = at or below 800 hPa (a dead or unpowered sensor reads there), 32767 = at or above 1127.67 hPa. The PTB110 range is 800–1060 hPa, i.e. 0–26000 |
| 114 | 14 | — | zero |

**⚠️ Header collisions.** The eight 3-bit headers were all taken already:
- `0b001` in 16 B is told apart from the generic sensor packet (`0b001`, 24 B) by its size.
- `0b101` in 16 B has the **same header and the same size as the
  [RSPB Short packet](#f10-rspb-short-packet-bird-tracker-compact)**. Nothing in the frame
  tells them apart: the decoder has to know which product the beacon is.

**Modulation.** The frame is built for LDK. With adaptive modulation off (`ARP54=0`) and a
master RCONF (`IDP14`) of another modulation, the same 16 bytes go out on the master's
modulation (LDA2 rounds 128 bits to 16 B). Before the merge such a TX was dropped every
time. To receive it as an LDK frame, give a woodbuoy an LDK master, or adaptive modulation.

## F.17 Operator decoding guide: turtle profile

For whoever sets up the decoding of the Argos data of LinkIt V4 turtle tags. Everything below is checked against firmware v4.2.1: the decoder at the end reproduces the test vectors of the firmware and frames produced by the real `ArgosPacketBuilder`.

**Profile covered** (templates `turtle_argos_surface.cfg` and `turtle_cloudlocate.cfg`):

| Setting | Value |
|---|---|
| Firmware | v4.2.1 or later, built with `DIVE_INFO_MESSAGE=ON` |
| `ARP01` ARGOS_MODE | 5 = SURFACING_BURST |
| `ARP54` adaptive modulation | 0, master RCONF (`IDP14`) in **LDA2** |
| `ARP16` depth pile | 1 (one fix per GNSS frame) |
| `ARP43` burst length | 6 messages |
| `GNP45` / `GNP46` | 2 = CloudLocate / 1 = MEAS20 |
| `GNP51` CloudLocate always | 1 (a raw snapshot at every surfacing) |
| `UNP01` / `UNP26` | 1 / 1 (DX1 on) |
| `LB_ARGOS_MODE` | SURFACING_BURST |

### What the tag sends at each surfacing

| Moment | Frame | Bytes on air (LDA2 master) |
|---|---|---|
| Ping #1, as soon as the surface is detected | [DX1 Doppler](#f6b-dx1-doppler-turtle-extension), built underwater and sent with no wait | 4 |
| Pings #2 to #6. Ping #n leaves `ARP40` + (n − 2) × `ARP41` s after the previous one, at most `ARP42` s | The first of these that applies: | |
| | 1. [CloudLocate MEAS20](#f8-cloudlocate-packet-raw-gnss-measurements), while the snapshot is less than 1023 s old | 24 |
| | 2. [Fastloc](#f7-fastloc-packet-degraded-gnss) (degraded PVT). Dormant here: the turtle templates turn the hAcc/hDOP filters off, so no degraded fix is ever stored | 24 |
| | 3. [DX1 dive frame](#f6c-dx1-dive-frame), if none went on air for 6 h | 24 |
| | 4. Cached position: [GNSS Short](#f3-short-packet-gnss-single-fix) of the last fix, if less than 6 h old | 12 |
| | 5. [DX1 dive frame](#f6c-dx1-dive-frame), if due (one per surfacing, one per 2 h) | 24 |
| | 6. [DX1 Doppler](#f6b-dx1-doppler-turtle-extension) | 4 |
| A valid GNSS fix lands | [GNSS Short](#f3-short-packet-gnss-single-fix), the first immediately, then at the `ARP05` period | 12 |
| Burst over (6 pings with no fix) until the next dive | Presence heartbeat at the `ARP05` period, same choice as pings #2 to #6 | 4, 12 or 24 |

A dive ends the burst at once. **No GNSS Long** in this profile (`ARP16` = 1), **no Sensor frame** unless a sensor TX mode is turned on (then see [F.5](#f5-sensor-packet-gnss--sensors)), and **no RSPB or woodbuoy frame** ever.

### Identification tree

Apply in this order to the payload as delivered (hex):

1. Shorter than 3 bytes: reject.
2. **Byte 0 = `0x00`**: Doppler family. Look at byte 2 (`VER` = bits 7-6, `EXT` = bit 5):
   - `VER` = `00`: [legacy Doppler](#f6a-legacy-doppler) (4 B on LDA2, the last byte is 0).
   - `VER` = `01`, `EXT` = `0`: [DX1 Doppler](#f6b-dx1-doppler-turtle-extension): 3 B (VLDA4), 4 B (LDA2) or 16 B (LDK). Check byte 3 = CRC8 of bytes 0-2 when present.
   - `VER` = `01`, `EXT` = `1`: [DX1 dive frame](#f6c-dx1-dive-frame), 24 B. Check byte 3 and byte 23.
   - `VER` = `10` or `11`: reject.
3. Otherwise read the 3-bit header `byte0 >> 5`:
   - `000`: 24 B = [GNSS Long](#f4-long-packet-gnss-multi-fix) (check byte 23), 12 or 16 B = [GNSS Short](#f3-short-packet-gnss-single-fix).
   - `010` and 24 B: [Fastloc](#f7-fastloc-packet-degraded-gnss) (check byte 23).
   - `111`: CloudLocate, format = `(byte0 >> 3) & 3`: `01` = MEAS20, 24 B (check byte 23); `00` = MEASC12, 16 B.
   - `001`: Sensor frame, not part of this profile.
   - `100`, `101`, `110`: RSPB or woodbuoy formats, never sent by a turtle tag: reject.

### Integrity

- 24-byte frames: byte 23 = CRC8 of bytes 0-22 ([F.2](#f2-error-correction--crc)). Discard on mismatch.
- DX1 Doppler (4 and 16 B) and dive frame: byte 3 = CRC8 of bytes 0-2. Discard on mismatch.
- GNSS Short on LDA2 (12 B) has **no CRC**: sanity-check the fields (day 1-31, hour 0-23, minute 0-59, latitude within ±90°, longitude within ±180°).

### Dating each frame

| Frame | Time it carries | How to get the full date |
|---|---|---|
| GNSS Short, Long, Fastloc | day, hour, minute (UTC) of the GNSS session | month and year of the reception; take the previous month when the day is later than the reception day |
| CloudLocate MEAS20 | age of the snapshot at TX (s), if the time flag is 1 | capture = reception time − age. Flag 0: undated, follow the [dating rule](#dating-rule-changed-2026-10--read-before-resolving-any-frame) |
| DX1 Doppler | none | reception time. Its behaviour fields describe the previous dive cycle (see [F.6b](#f6b-dx1-doppler-turtle-extension)) |
| DX1 dive frame | `PHASE` (parity of the 2 h bin) | reception time + `PHASE` place the 12 bins in UTC ([F.6c](#f6c-dx1-dive-frame)) |

<a id="mc-message-counter"></a>
### Message counter (MC)

The firmware sets the 9-bit Argos message counter itself before every TX (the module cannot keep it across its power cuts). Rule:

- every Doppler frame (legacy or DX1) of **one surfacing** carries the same MC;
- a frame carrying new information (GNSS position, CloudLocate, dive frame) takes a new MC;
- an identical repeat of such a frame keeps the MC it was first sent with;
- a new surfacing starts afresh.

Consequence: two Doppler frames with the same MC belong to the same surfacing, but their payloads may differ slightly (the battery of ping #1 is read underwater). Deduplicate on (beacon ID, MC, payload), never on the MC alone.

### Variants of the same profile

| Change | Effect on the frames |
|---|---|
| LDK master | DX1 Doppler in 16 B with the behaviour block; GNSS Short in 16 B; **no MEAS20 and no dive frame** (they do not fit): the slot goes to a cached position or a Doppler |
| `ARP54` = 1 (adaptive) | Doppler on VLDA4, 3 B head only; MEAS20 on LDA2; GNSS Short on LDK (16 B); **no dive frame** |
| Low battery, `LB_ARGOS_MODE` = SURFACING_BURST | same frames, `LB` bit = 1 |
| Low battery, `LB_ARGOS_MODE` = DOPPLER | no dive frame from the switch on; from the next dive on, DX1 Doppler only, plus a GNSS Short when a fix less than 60 s old is held (no CloudLocate, no cached position) |
| Build without `DIVE_INFO_MESSAGE`, or `UNP26` = 0, or `UNP01` = 0 | legacy Doppler (`00 xx 00 00` on LDA2) in place of the DX1 Doppler, no dive frame |

### Test vectors

| Payload (hex) | Decoded |
|---|---|
| `00640000` | Legacy Doppler, 3700 mV, battery not low |
| `00644D45` | DX1 Doppler (LDA2), 3700 mV, DRY 3 (4-8 % dry), DEND 1 (normal), CRC good |
| `00644D4541D8107D1C19A95200080000` | DX1 Doppler (LDK): same head, `SURF_SEQ` 59, 7 % dry, 59 surfacings / 24 h, `S_LAST` ≥ 88 s, `D_PREV` ≥ 1152 s, `D_MAX` ≥ 3328 s, SWS delay 1000 µs, contrast ≥ 14.4, level L2 |
| `00646DA51DC385063004620FCD9A203980D040D60E610103` | DX1 dive frame: `SURF_SEQ` 59, dives ≥ 1408 / 1280 / 1152 / 1792 s / unknown, 28.0 °C, bins 6, 0, 100, ?, 50, 2, 0, 84, 0, 100, 2, ? % dry, `PHASE` 1 |
| `1D74B3392321D91C11580590` | GNSS Short: day 29 14:37 UTC, −21.1235°, 55.4567°, 4 km/h, 122.1°, 40 m, 3700 mV |
| `ED050D151D252D353D454D555D656D757D858D959B245FC0` | CloudLocate MEAS20: blob `A0A1…B3`, captured 95 s before TX, 3700 mV, CRC good |
| `5D74B3392321D91C12B00B2720018002E2E220F80000001C` | Fastloc: same position, 3D, 9 SV, hAcc 12 m, vAcc 23 m, pDOP 2.3, hDOP 1.7, GNSS on 31 s |

### Reference decoder (Python)

`decode(hex_payload)` returns a dict whose `type` names the frame. Values that are unknown on the beacon come back as `None`; durations are the floor of their code. The CloudLocate blob is returned as hex for the resolution service.

```python
"""LinkIt V4 Argos payload decoder (turtle profile: SURFACING_BURST + CloudLocate + DX1).

decode(hex_payload) takes the user payload exactly as the Argos processing centre
delivers it (hex string, any length 3..24 bytes) and returns a dict with 'type'.
"""

# ------------------------------------------------------------------ helpers


def crc8(data: bytes) -> int:
    """Argos CRC8 of the firmware (poly 0x07 written 0x1070 << 3, init 0, MSB first)."""
    crc = 0
    for b in data:
        crc ^= b << 8
        for _ in range(8):
            if crc & 0x8000:
                crc ^= 0x8380
            crc = (crc << 1) & 0xFFFF
    return crc >> 8


class Bits:
    def __init__(self, data: bytes):
        self.v = int.from_bytes(data, "big")
        self.n = len(data) * 8

    def get(self, pos: int, width: int) -> int:
        return (self.v >> (self.n - pos - width)) & ((1 << width) - 1)


def em_decode(code: int, m_bits: int) -> int:
    """Quasi-log code (E4M3 / E3M3) back to the FLOOR of the encoded value."""
    base = 1 << m_bits
    e, m = code >> m_bits, code & (base - 1)
    return m if e == 0 else (base + m) << (e - 1)


def em_seconds(code: int):
    """E4M3 duration: None if unknown (code 0), else the lower bound in seconds."""
    return None if code == 0 else em_decode(code, 3)


Q4_FLOOR = [0, 1, 2, 3, 4, 5, 6, 7, 8, 16, 32, 64, 128, 256, 1024, 4096]


def batt_mv(code: int) -> int:
    return 2700 + 20 * code


def lat(raw: int):
    if raw == 0x1FFFFF:
        return None
    return -((raw & 0xFFFFF) / 10000.0) if raw & (1 << 20) else raw / 10000.0


def lon(raw: int):
    if raw == 0x3FFFFF:
        return None
    return -((raw & 0x1FFFFF) / 10000.0) if raw & (1 << 21) else raw / 10000.0


# ------------------------------------------------------------------ frames


def decode_doppler_family(p: bytes) -> dict:
    b = Bits(p)
    out = {"battery_mv": batt_mv(b.get(8, 7)), "low_battery": b.get(15, 1)}
    ver = b.get(16, 2) if len(p) >= 3 else 0
    if ver == 0:
        out["type"] = "DOPPLER_LEGACY"
        return out
    if ver != 1:
        return {"type": "UNKNOWN", "reason": f"Doppler marker with VER={ver}"}
    ext = b.get(18, 1)
    out["dry_class"] = b.get(19, 3)
    out["dive_end"] = b.get(22, 2)
    if len(p) >= 4:
        out["head_crc_ok"] = crc8(p[:3]) == p[3]
    if ext == 1:
        return decode_dive_frame(p, b, out)
    out["type"] = {3: "DX1_DOPPLER_VLDA4", 4: "DX1_DOPPLER_LDA2", 16: "DX1_DOPPLER_LDK"}.get(len(p), "DX1_DOPPLER")
    if len(p) < 16:
        return out
    pct = b.get(48, 7)
    n = b.get(55, 7)
    out.update(
        latch=b.get(32, 2),
        blind=b.get(34, 1),
        partial=b.get(35, 1),
        surf_seq=b.get(36, 9),
        rst=b.get(45, 3),
        pct_dry=None if pct == 0 else pct - 1,
        n_surf_24h=None if n == 0 else em_decode(n, 3) - 1,
        s_last_s=em_seconds(b.get(62, 7)),
        d_prev_s=em_seconds(b.get(69, 7)),
        d_max_24h_s=em_seconds(b.get(76, 7)),
        sws_delay_us=None if b.get(83, 6) == 0 else em_decode(b.get(83, 6), 3) * 50,
        sws_contrast=None if b.get(89, 6) == 0 else em_decode(b.get(89, 6), 3) / 10.0,
        dive_timeouts_min=Q4_FLOOR[b.get(95, 4)],
        forced_surfaces_min=Q4_FLOOR[b.get(99, 4)],
        stuck_recoveries_min=Q4_FLOOR[b.get(103, 4)],
        surf_method=b.get(107, 3),
        delay_at_floor=b.get(110, 1),
        adc_fault=b.get(111, 1),
        reserved=b.get(112, 16),
    )
    return out


def decode_dive_frame(p: bytes, b: Bits, out: dict) -> dict:
    out["type"] = "DX1_DIVE_FRAME"
    if len(p) != 24:
        out["error"] = "dive frame must be 24 bytes"
        return out
    out["frame_crc_ok"] = crc8(p[:23]) == p[23]
    pct = b.get(83, 7)
    n = b.get(90, 7)
    temp = b.get(104, 7)
    out.update(
        surf_seq=b.get(32, 9),
        dives_s=[em_seconds(b.get(41 + 7 * k, 7)) for k in range(5)],  # D_LAST, D_H1..D_H4
        s_last_s=em_seconds(b.get(76, 7)),
        pct_dry=None if pct == 0 else pct - 1,
        n_surf_24h=None if n == 0 else em_decode(n, 3) - 1,
        d_max_24h_s=em_seconds(b.get(97, 7)),
        die_temp_c=None if temp == 0 else (temp - 21) / 2.0,
        bins_dry_pct=[None if c == 0 else (c - 1) * 2 for c in (b.get(111 + 6 * k, 6) for k in range(12))],
        phase=b.get(183, 1),
    )
    return out


def bin_start_utc(rx_utc_s: int, phase: int, k: int) -> int:
    """UTC start (s) of dive-frame bin k (0 = newest). Bins are aligned on 2 h UTC."""
    cur = rx_utc_s // 7200
    if (cur & 1) != phase:
        cur -= 1  # sent in the previous bin, received just after its edge
    return (cur - 1 - k) * 7200


def decode_gnss(p: bytes) -> dict:
    b = Bits(p)
    out = {"day": b.get(3, 5), "hour": b.get(8, 5), "minute": b.get(13, 6)}
    if len(p) == 24:
        out["type"] = "GNSS_LONG"
        out["crc_ok"] = crc8(p[:23]) == p[23]
        out["fixes"] = [{"lat": lat(b.get(19, 21)), "lon": lon(b.get(40, 22)), "speed_kmh": 2 * b.get(62, 7)}]
        out.update(out_of_zone=b.get(69, 1), battery_mv=batt_mv(b.get(70, 7)), low_battery=b.get(77, 1))
        out["delta_time_loc"] = b.get(78, 4)
        for pos in (82, 125):
            la, lo = lat(b.get(pos, 21)), lon(b.get(pos + 21, 22))
            out["fixes"].append(None if la is None and lo is None else {"lat": la, "lon": lo})
        return out
    out["type"] = "GNSS_SHORT"
    la, lo = lat(b.get(19, 21)), lon(b.get(40, 22))
    head, alt = b.get(70, 8), b.get(78, 8)
    out.update(
        lat=la,
        lon=lo,
        speed_kmh=None if la is None else 2 * b.get(62, 7),
        out_of_zone=b.get(69, 1),
        heading_deg=None if la is None else head * 1.42,
        altitude_m=None if alt == 255 else alt * 40,
        battery_mv=batt_mv(b.get(86, 7)),
        low_battery=b.get(93, 1),
    )
    return out


def decode_fastloc(p: bytes) -> dict:
    b = Bits(p)
    alt = b.get(77, 8)
    return {
        "type": "FASTLOC_DEGRADED_PVT",
        "crc_ok": crc8(p[:23]) == p[23],
        "day": b.get(3, 5), "hour": b.get(8, 5), "minute": b.get(13, 6),
        "lat": lat(b.get(19, 21)), "lon": lon(b.get(40, 22)),
        "speed_kmh": 2 * b.get(62, 7), "heading_deg": b.get(69, 8) * 1.42,
        "altitude_m": None if alt == 255 else alt * 40,
        "battery_mv": batt_mv(b.get(85, 7)), "low_battery": b.get(92, 1),
        "fix_type": b.get(93, 2), "num_sv": b.get(95, 4),
        "hacc_m": b.get(99, 16), "vacc_m": b.get(115, 16),
        "pdop": b.get(131, 8) / 10.0, "hdop": b.get(139, 8) / 10.0,
        "gnss_on_s": b.get(147, 10),
    }


def decode_cloudlocate(p: bytes) -> dict:
    b = Bits(p)
    fmt = b.get(3, 2)
    if fmt == 1:  # MEAS20, LDA2 24 B
        out = {"type": "CLOUDLOCATE_MEAS20", "crc_ok": len(p) == 24 and crc8(p[:23]) == p[23]}
        out["blob_hex"] = b.get(5, 160).to_bytes(20, "big").hex().upper()
        out.update(battery_mv=batt_mv(b.get(165, 7)), low_battery=b.get(172, 1))
        out["capture_age_s"] = b.get(174, 10) if b.get(173, 1) else None
        return out
    if fmt == 0:  # MEASC12, LDK 16 B
        out = {"type": "CLOUDLOCATE_MEASC12"}
        out["blob_hex"] = b.get(5, 96).to_bytes(12, "big").hex().upper()
        out.update(battery_mv=batt_mv(b.get(101, 7)), low_battery=b.get(108, 1))
        out["capture_sod_s"] = b.get(110, 17) if b.get(109, 1) else None
        return out
    return {"type": "UNKNOWN", "reason": f"CloudLocate format {fmt}"}


def decode(hex_payload: str) -> dict:
    p = bytes.fromhex(hex_payload.strip())
    if len(p) < 3:
        return {"type": "UNKNOWN", "reason": "shorter than 3 bytes"}
    if p[0] == 0x00:
        return decode_doppler_family(p)
    header = p[0] >> 5
    if header == 0b000:
        return decode_gnss(p)
    if header == 0b010 and len(p) == 24:
        return decode_fastloc(p)
    if header == 0b111:
        return decode_cloudlocate(p)
    if header == 0b001:
        return {"type": "SENSOR", "reason": "GNSS + sensors frame, see page 11 F.5"}
    return {"type": "UNKNOWN", "reason": f"header {header:03b} (RSPB-only or not this profile)"}
```

---

# Part G — Depth pile aggregation

The **depth pile** is a FIFO queue that accumulates GPS fixes between transmissions. Its effective capacity is bounded by `ARGOS_DEPTH_PILE` (same parameter that controls how many fixes are packed per message): every new entry calls `set_max_size(ARGOS_DEPTH_PILE)`, which evicts the oldest entries via FIFO `pop_front()` — **even when their `burst_counter` is still non-zero** (pending retries).

This trades retry guarantees for memory hygiene: short surfacings that cannot finish a full retry burst no longer keep stale fixes in RAM. Fresh data wins. To keep zero-loss retries, choose `ARGOS_DEPTH_PILE ≥ NTRY_PER_MESSAGE × (fix arrival rate / TX rate)`.

The per-segment cap depends on the active radio:

| Radio | Per-segment cap | Constraint |
|---|---|---|
| **Argos LDA2** (long packet) | **3 fixes** | 24-byte LDA2 frame minus CRC8 byte 23 |
| **LoRa DR0-DR2** (51 B) | **5 fixes** | computed by `LoRaPacketBuilder::max_gps_entries(51)` (v2: 66-bit deltas) |
| **LoRa DR3** (115 B) | **13 fixes** | computed by `LoRaPacketBuilder::max_gps_entries(115)` |
| **LoRa DR4-DR5** (222 B) | **15 fixes** | hard-capped by 4-bit count field |

Argos calls `retrieve_gps(depth)` (default cap = 3). LoRa calls `retrieve_gps(depth, max_entries)` with the DR-derived cap.

## G.1 Example — Argos LDA2

With `ARGOS_DEPTH_PILE=16` and 16 accumulated fixes — split into `ceil(16/3)=6` segments:

```
Message 1: fixes [13-15] (3 fixes, LDA2 long)
Message 2: fixes [10-12] (3 fixes, LDA2 long)
Message 3: fixes [7-9]   (3 fixes, LDA2 long)
Message 4: fixes [4-6]   (3 fixes, LDA2 long)
Message 5: fixes [1-3]   (3 fixes, LDA2 long)
Message 6: fix [0]       (1 fix,  LDK short)
```

With `ARGOS_DEPTH_PILE=1` (underwater model): each TX sends the latest fix only (short packet on Argos, GPS Single on LoRa). Maximizes freshness during limited surface time.

## G.2 Sensor depth pile

Sensor data uses separate depth piles per sensor type. At TX time:
- `retrieve_sensor_single()` returns the most recent cached value
- Sensor values are pre-encoded when received (offset + scale applied)
- If a sensor has no data, its field is omitted from the packet

---

# Part H — Decision tree: which mode to use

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

# Part I — Implementation reference

| Purpose | File |
|---|---|
| Argos packet builder | `core/services/argos_tx_service.hpp` / `.cpp` |
| RSPB packet builders | `argos_tx_service.cpp` — `build_rspb_long_packet()`, `build_rspb_short_packet()` |
| Adaptive modulation | `argos_tx_service.cpp` — `ensure_modulation()`, `get_rconf_for_modulation()` |
| Modulation switching (SMD) | `ports/nrf52840/core/hardware/smd_sat/smd_sat.cpp` — `switch_modulation()` |
| Modulation switching (KIM2) | `ports/nrf52840/core/hardware/kim2/kim2.cpp` — `switch_modulation()` |
| SMD SPI cmd layer | `ports/nrf52840/core/hardware/smd_sat/smd_sat_cmd_spi.cpp` |
| SMD UART cmd layer | `ports/nrf52840/core/hardware/smd_sat/smd_sat_cmd_at.hpp` |
| SMD timing constants | `ports/nrf52840/core/hardware/smd_sat/smd_sat_registers.hpp` |
| Bit packing utility | `core/util/bitpack.hpp` |
| Depth pile template | `core/services/depth_pile.hpp` |
| Coordinate/value conversion | `argos_tx_service.cpp:478-506` |
| Sensor pre-encoding | `argos_tx_service.cpp:1146-1193` (DepthPileManager) |
| Type enums | `core/protocol/base_types.hpp` |
| Mortality service | `core/services/mortality_service.hpp` / `.cpp` |

---

## Cross-references

- [09 — Parameters](09-‐-Parameters.md) — all `ARP*`, `SMP*`, `IDP*/IDT*`, `CTP*` parameters
- [05 — Boards](05-‐-Boards.md) — per-board satellite stack
- [06 — DTE commands](06-‐-DTE-commands.md) — SATDP, SATVF, SMDDFU, SMDTST, PARMR/PARMW
- [13 — Underwater & Behavioral Modes](13-‐-Underwater-and-Behavioral-Modes.md) — cooldown, HAULED, surface-cycle gating
- [14 — RSPB Mortality Tracker](14-‐-RSPB-Mortality-Tracker.md) — RSPB-specific TX modes and packet layouts
- [12 — LoRa Communication](12-‐-LoRa-Communication.md) — LoRa packet formats (LoRa is NOT satellite — different physical layer)
- [10 — GPS Guide](10-‐-GPS-Guide.md) — GPS aggressive config, CloudLocate, REUSE_LAST
- [07 — Architecture § Sealed-device hardening](07-‐-Architecture.md#sealed-device-hardening) — boot-fail counter, exception barriers, defense layers summary
- [10 — GPS Guide § Part E](10-‐-GPS-Guide.md#part-e--rtc-strategy) — RTC lifecycle, virtual fallback, K+L hooks
