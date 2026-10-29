# 15 — Cyprus Boat Tracker

The Rewild Cyprus boat tracker is a LinkIt V4 with a RAK3172 (EU868), built by `scripts/build_linkitv4_lora_cyprus.sh` on branch `cyprus-dev`. Everything on this page is specific to that image. The LoRa turtle trackers are built by `build_linkitv4_lora.sh` and are unchanged: none of the features below exist there.

Related pages:
- [12 — LoRa Communication](12-‐-LoRa-Communication.md): RAK3172, frame formats, the LoRa half of moored mode, the MOTION block format.
- [09 — Parameters → Configuring moored mode](09-‐-Parameters.md#configuring-moored-mode): radius, cadence, accelerometer threshold.

## At a glance

| | |
|---|---|
| Network | Private ChirpStack v4, EU868, OTAA, DR3 (SF9, 115 B payload), unconfirmed uplinks (`LRP13`=0), ADR off (`LRP11`=0) |
| TX mode | LEGACY (`ARP01`): every fix is sent at once; `ARP05` = 1200 s heartbeat as a safety net |
| Cadence | A fix every 5 min under way (`ARP11` = 300 s), hourly when moored (`MRP05` / `MRP06`) |
| Frames | GPS_SINGLE / GPS_MULTI (up to 12 positions at DR3), including GPS frames whose index 0 is a NO_FIX marker (`valid`=0), a dated proof of life; SENSOR heartbeat when moored (repeats the last fix with a current battery reading, at most 30 min old); STATUS (first frame after boot, idle heartbeat). All but CloudLocate end with the 4-byte MOTION block |
| Store-and-forward | LinkCheck: a position is spent only once a gateway heard a frame carrying it. Up to 24 positions kept in RAM |
| Power | Solar + 1S LiPo, no GNSS backup cell (`GNP52` = 0) |

## Build options

The script pins six options that differ from the shared LoRa build. Its header explains each one.

| Option | Cyprus | Shared default | Why |
|---|---|---|---|
| `BATTERY_CHEMISTRY` | `BATT_CHEM_NCR18650_3100_3400` | `BATT_CHEM_LS17500_2P` | LiPo discharge curve (3200-4200 mV), not the Li-SOCl2 turtle LUT |
| `LORA_DCS_ENABLE` | ON | OFF | ETSI EN 300 220 duty cycle, mandatory in the EU |
| `GNSS_HAS_BACKUP_BATTERY` | OFF | ON | No V_BCKP cell on these boards |
| `ENABLE_AXL_SENSOR` | ON | OFF | BMA400 wake-on-motion sentinel for moored mode |
| `LORA_MOTION_EXT` | ON | OFF | 4-byte MOTION block on every frame but CloudLocate |
| `LORA_LINKCHECK` | ON | OFF | Store-and-forward: positions spent only once heard |

Both Cyprus flags default to OFF in `ports/nrf52840/CMakeLists.txt`, so every other LoRa build stays byte-identical:
- `LORA_MOTION_EXT` compiles `core/services/lora_packet_builder_motion.cpp` in and appends the MOTION block. CMake stops with a fatal error without `LORA_RAK3172=ON` and `ENABLE_AXL_SENSOR=ON`. The script always sets it: an image without the block needs a script change.
- `LORA_LINKCHECK` enables the LinkCheck accounting. CMake stops with a fatal error without `LORA_RAK3172=ON`. The script takes it from the environment and defaults to ON.
- The host target `TrackerTestsCyprus` defines both.

Image without store-and-forward, same options otherwise:

```
LORA_LINKCHECK=OFF ./scripts/build_linkitv4_lora_cyprus.sh --clean
```

The build directory is `ports/nrf52840/build/LINKIT_CYPRUS/`. Check the image name before flashing: `LinkIt_board_merged-<tag>.hex` for SWD, `LinkIt_board_dfu-<tag>.zip` for BLE DFU, and read the running version back with `PARMR IDT03`.

## Store-and-forward with LinkCheck

### Why

Uplinks are unconfirmed. The RAK3172 reports `+EVT:TX_DONE` whether or not a gateway heard the frame, so every frame used to spend one NTRY credit on each position it carried. Out of coverage the depth pile emptied into the void: after a 2 h 30 outage only the two positions before the new fix came back. The full track survived only in the flash GNSS log (DUMPD).

Confirmed uplinks are not the answer. A failed confirmed uplink is a device error raised after the frame went on air: no refund, a rejoin, and a one-hour TX suspension.

### How it works

1. Before each uplink, the driver sends `AT+LINKCHECK=1`. A one-shot LinkCheckReq then rides in the FOpts of the frame (1 byte). It is skipped when the payload already sits at the DR limit.
2. The network server answers with LinkCheckAns in RX1 or RX2. ChirpStack does this without configuration.
3. RUI3 prints `+EVT:LINKCHECK:<status>:<margin>:<gateways>:<rssi>:<snr>` right after `+EVT:TX_DONE`. The fields are colon-separated on the bench module; commas are accepted too. The driver waits at most 3 s after TX_DONE for this line.
4. The verdict reaches `LoRaTxService` in `KineisEventTxComplete::link_check`. `LoRaTxService::apply_link_check` settles the credits:

| Verdict | Positions carried by the frame | Positions retrieved but left out of the frame | MOTION wake-ups |
|---|---|---|---|
| Heard (status 0) | Spent (0 credits) | Keep their credits | Consumed |
| No answer (status ≠ 0) | Keep their credits | Keep their credits | Reported again |
| Unknown (no line, malformed line, request not sent) | One credit, as before | One credit, as before | Consumed |

The old one-credit-per-frame accounting also applies in these cases:
- The frame never reached TxStarted (a late TX_DONE after a cancel).
- The pile stored or evicted an entry while the frame was on air.
- `NTRY_PER_MESSAGE` is 0, which already means "replay until evicted".
- Sensor TX is enabled; the sensor piles are not refunded.

A frame cancelled before it reached the air (a device error during a join, the 360 s safety timeout) gives back the credits `retrieve()` took. Under LinkCheck it does so only if no GNSS log reached the pile meanwhile: a NO_FIX marker replaced in place keeps the old marker's address and would otherwise receive the credit (`4fa8c5bf`).

### NO_FIX markers during an outage

With the sky blocked, every acquisition stores a NO_FIX marker. In LEGACY each marker used to take its own slot (the Argos v3 grid), so a run of markers pushed positions still waiting for coverage out of the 24 slots, and the next valid fix then deleted the markers. On the bench, the pile went from 1 to 11 markers in 15 minutes without sky.

Under `LORA_LINKCHECK`, consecutive markers now share one slot, as they already did in SURFACING_BURST (`e79ebb30`). Other builds keep the original line token for token.

The replaced marker takes the date of the latest failed session and fresh NTRY credits. A valid fix purges every marker, delivered or not. On the wire a GPS frame therefore carries at most one marker, always at index 0 (`valid`=0; indexes 1-11 may be valid).

A NO_FIX never triggers a TX, and a TX's frame type is chosen when it is scheduled:
- In coverage with the sky blocked, the 20-min heartbeats alternate STATUS (6 B) and a GPS_SINGLE carrying only the marker (17 B).
- Out of coverage, heartbeats carry the marker at index 0, ahead of the pending positions.

Only the first marker of a run is appended. A sky-blocked run therefore no longer evicts pending positions, and nothing bounds how long they wait.

### What the IHM sees

- **In coverage**, a position normally arrives once, at index 0. Two exceptions:
  - During or just after a backlog drain, the pile alternates two slots, so a fresh fix can miss its own frame and arrive one frame later at index ≥ 1.
  - A heard frame during which the pile stored or evicted an entry spends one credit only, so its positions come again.
- **A lost LinkCheck answer** (gateway heard, answer never reached the boat) counts as no answer. The positions come again in the following frames that read their slot, until one of them is answered or they are evicted.
- **Unknown verdict** (no `+EVT:LINKCHECK` within 3 s, malformed line, request not sent): one credit per frame, up to NTRY (3) copies.
- **Out of coverage**, frames go out unheard. They grow up to 12 positions while at most 12 are pending; beyond that they alternate between the newest 12 and the older remainder (e.g. 108, 17, 108, 34, 108, 50 B). A 108 B frame at DR3 is about 0.66 s of SF9 airtime.
- **When coverage returns**, 2 to 4 heard frames drain the backlog in any order: the first heard frame may carry the older half. The IHM must insert positions by date.
- **The pile keeps 24 entries**, and only an appended entry evicts: a valid fix, or the first marker of a sky-blocked run. While fixes keep coming, that is 2 h under way at 5 min and a day moored. While the GNSS fails, pending positions are not evicted and can arrive a day or more later. Evicted positions are never sent over LoRa; they remain in the flash log.
- **Replay**, with the real encoder and the real pile, of a 2 h 30 outage starting at 10:00: 89 of 96 positions reached the IHM. The 7 missing ones are 10:00 to 10:30, evicted by the 24-position cap.

### Costs

- One FOpts byte per uplink.
- One LinkCheckAns downlink per uplink: about 0.17 s of gateway RX1 airtime, about 2 s/h per boat under way, taken from a 1 % budget shared by the fleet. With more than about 15 boats active at once, have ChirpStack answer in RX2 (869.525 MHz, 10 %).
- Up to 3 s more awake time per frame, but only when no answer comes; when an answer comes, it arrives with TX_DONE.
- During an outage, frames of up to 108 B instead of 34 B.

### Limits

- **RAM only.** A reset or brown-out loses the pile, the cached last fix and the MOTION wake-up count. The first frame after boot is a STATUS, because the pile is empty. Until the first fix, the RTC runs from `LAST_KNOWN_RTC` (behind by the time spent off) or from the virtual epoch 1, which decodes as day 1, HH:MM = time since boot. NO_FIX markers logged before that fix carry this date, and MOTION ages are measured against this clock. Valid fixes are dated from GNSS time and are not affected.
- **"No answer" is not "not heard".** If a gateway hears the boat but its answer never reaches the boat (edge of coverage, gateway out of duty cycle), the tracker behaves as in an outage: full frames, positions sent again. The IHM merges the duplicates, and nothing is lost.
- **A module that refuses `AT+LINKCHECK`.** After 3 failures in a row the driver stops asking for 24 frames, then asks again. Frames sent in the meantime use the old accounting. A single glitch costs one frame.
- **DR4 / DR5.** The 4-bit count field carries 15 positions per frame. The positions left out keep their credits.
- **A full pile.** With 24 positions waiting, the first marker of a sky-blocked run still evicts the oldest one, and so does a fix stored just before the markers are purged. At most one position per run, and only if coverage returns before later fixes would have evicted it anyway.

## Changing the image wipes the LoRa keys

`config.dat` is read record by record, by table index. Which rows exist depends on build flags: `ENABLE_AXL_SENSOR` adds the AXP rows to the Cyprus image only, and two late-August commits added rows without changing the config version. Flashing a different image family (standard LoRa to Cyprus or back, or an image built between 2026-07-03 and 2026-08-29 to a later one) shifts every later record. `LRP01`-`LRP15`, the MRP and AXP keys come back empty or at their defaults, and the file is rewritten at once, so going back to the old image does not repair it. The tag then fails to join and nothing shows on the network side.

A host test reproduces it; it is not fixed. After any image-family change:
1. Reprovision the full configuration.
2. Read back `LRP02`, `LRP03`, `MRP00`, `AXP01` and `AXP03` with PARMR before sealing.

**Factory reset.** Since `119f2fa9` (shared code, every firmware), the automatic factory reset (5 boots without reaching operation) and `FACTR` keep the identifiers, the RADIOCONF strings and the LoRa keys. `LRP07` (join mode), `LRP08` (band) and every mission setting return to their defaults. The radio defaults (OTAA, EU868, DR3) match this deployment, so the tag keeps transmitting after such a reset, on mission defaults that change what the IHM receives:
- TR_NOM 60 s, LEGACY;
- `NTRY_PER_MESSAGE` 0: the LinkCheck accounting does nothing, and positions replay until evicted;
- depth pile 16, DLOC 600 s, TX jitter on;
- moored detection off (MOTION `moored` = 0).

Expect up to one uplink a minute repeating the same positions; ETSI duty-cycle enforcement may space them further. Reprovision the tag (see [Device-side configuration](#device-side-configuration)).

## Device-side configuration

These values are provisioned over DTE / PyLinkit, never in `template_conf`.

| Key | Name | Value | Why |
|---|---|---|---|
| `ARP16` | ARGOS_DEPTH_PILE | `12` (= 24 positions) | Pile capacity through an outage |
| `ARP19` | NTRY_PER_MESSAGE | `3` | Safety net when LinkCheck gives no verdict |
| `LBP08` | LB_ARGOS_DEPTH_PILE | `12` (= 24 positions) | The default (1) shrinks the pile to one position on low battery and drops the backlog |
| `LBP11` | LB_NTRY_PER_MESSAGE | `3` | Same as `ARP19` (default 4) |
| `LBP04` | LB_ARGOS_MODE | Same value as `ARP01` (LEGACY) | The low-battery regime must stay periodic |
| `AXP02` | AXL_SENSOR_PERIODIC | `3600` (s) | Hourly accelerometer read: re-arms the wake engine if a BMA400 recovery failed |
| `LRP13` | LORA_CFM | `0` | LinkCheck replaces confirmations |
| `LRP11` | LORA_ADR | `0` | A moored boat must not ratchet the DR down |

> **Over a USB cable, reboot after writing any `LRP*` key** (magnet, or `$RSTBW#000;`). The USB DTE loop in `ConfigurationState::process_usb_data` does not handle `CONFIG_UPDATED`, so `LoRaDevice::reload_config_if_changed()` never runs and the driver keeps its old LoRa settings until the next boot. Over BLE the reload happens at once. This predates the Cyprus build: on the bench, a board switched to ABP over USB kept trying to join in OTAA until it was rebooted.

> **Depth-pile values are DTE codes, not depths.** Codes 1, 2, 3, 4 and 8 are the depth itself; then 9 = 12, 10 = 16, 11 = 20 and 12 = 24 positions. `PARMW ARP16=24` is refused. A PARMW that contains a refused key still writes the other keys of the same message.

## Tuning the wake-up engine

In low power — the deployed mode (`AXL_SENSOR_POWER_MODE`=0) — the BMA400 wake-up engine refreshes its reference at **every** sample, at a fixed 25 Hz. It therefore detects a *change*, not a tilt: a slow movement, or holding the tag at a new angle, never wakes it. What wakes it is vibration.

Two knobs, and they filter different things on a boat:

| Key | Name | What it does |
|---|---|---|
| `AXP03` | AXL_SENSOR_WAKEUP_THRESH | Threshold, register step 15.625 mg at the 2 g range (0.094 g = register 6). Rejects **roll**, which is slow. |
| `AXP04` | AXL_SENSOR_WAKEUP_SAMPLES | How long the motion must hold above the threshold: 1 to 8 samples, 40 ms each, so 40 to 320 ms. Rejects the **jolts** of wave slap. |

`AXP04` only reached the low-power engine from `2fd9efb3`; before that the count was hardcoded to 4 (160 ms) and the parameter was inert on every deployed tag. A tag configured with 5 therefore goes from 160 to 200 ms the day it runs an image with that commit — set 4 to keep the previous behaviour, or 2 (80 ms) for an easier wake.

Consequence to keep in mind for moored mode: a boat leaving **under engine** vibrates and trips the accelerometer exit within seconds. A **silent departure** (sail, tow, dragging mooring) may never trip it, and is caught by the GNSS exit at the next moored fix — up to `MOORED_DLOC` later. That is why `MOORED_GNSS_EN` stays on, and why `MOORED_DLOC` is the setting that bounds the blind window.

## MOTION debug block

Every frame but CloudLocate ends with 4 bytes of moored-mode telemetry. The format and decoder detection rule are on [12 — LoRa Communication § MOTION debug block](12-‐-LoRa-Communication.md#motion-debug-block-cyprus-build-lora_motion_ext).

With LinkCheck, wake-ups reported by a frame that got no answer are carried again by the next frame.

## BMA400 wake-latch recovery

**Bug.** An I2C failure during a wake-triggered read threw before `read(5)` cleared `m_irq_pending`. Every later wake interrupt was ignored until reboot, so MOORED could only be left on GNSS displacement.

**Fix** (under `LORA_MOTION_EXT`, so it is also in the LinkCheck-off image):
- A guard object in `BMA400LL::read_xyz` clears the latch and puts the chip back in its wake mode when a read throws.
- It recovers at most 3 consecutive failures. After that, a bus that stays dead is left latched, as before the fix, rather than paying an I2C timeout on every wake edge.
- Any successful read restores the budget, and the hourly read (`AXP02`) provides one.

## Bench validation without a network (2026-09-15)

**Method:**
- The OTAA board was switched to ABP with a dummy session: `LRP07`=0, DevAddr `01FFFFFE` (experimental NetID), dummy keys, `LRP12`=7 for low power. Frames go out, and no network ever answers.
- Fixes were injected with `%GPS`, and the pile was read with `%PILE`.
- The original configuration was restored afterwards.

| Check | Result |
|---|---|
| `AT+LINKCHECK=1` accepted by RUI3 (RAK3272-SiP, `RUI_4.0.6`) | OK before every `AT+SEND` |
| Event format and order | `+EVT:LINKCHECK:1:0:0:0:0`, right after `+EVT:TX_DONE`, same second: no time is spent in the 3 s wait |
| Parser | The first image expected commas and read every verdict as unknown. Fixed, and a host test covers the real line |
| Credits on no answer | 4 fixes, 4 unanswered frames: `%PILE` went `0:3` → `0:3 0:3` → `0:3 0:3 0:3` → `0:3 0:3 0:3 0:3`. Every position kept its 3 credits; before the fix they fell to `0:0` |
| MOTION wake-ups on no answer | Carried again: 1, 13, 26 in successive frames |
| Device errors, TX suspension | None |
| BMA400 recovery (`%AXLFAIL`, `AXP03` = 0.02 g at rest) | 12 wake reads in the 45 s before the injected failure, 19 in the 60 s after; with the 3-try bound, the next wake read succeeded 7 s after the failure |
| Other firmwares unchanged | KIM, SMD SPI, SMD UART, LoRa turtle and RSPB release images rebuilt at the commit: same sizes, same symbols, same `.bin` once the version tag is masked, same compile flags. The Cyprus image only gains `-DLORA_LINKCHECK=1` (+2184 B text, +48 B bss). Same check for `e79ebb30` and `4fa8c5bf`: only the Cyprus image changes (`update_depth_pile` −4 B, `service_cancel` +12 B) |
| NO_FIX markers without `e79ebb30` (sky blocked, no network) | The pile went from 1 to 11 markers in 15 min; the first fix purged them all |
| Fixes during a network outage | 3 fixes kept their 3 credits after 10 min without a network; no reset |

**Resets at full power.** At `LRP12`=0 the bench board rebooted once in 16 frames (`Power On Reset`, 0.1 s after `AT+SEND`) and 3 times in 5 minutes of OTAA joins; at `LRP12`=7 it did not reboot in 14 frames. No crash record or watchdog cause was logged. But this board's battery reading scatters between 3.69 and 4.31 V at rest, with no transmission nearby, which points to the bench supply. Measure the voltage dip at TX with the GNSS on, on a real tag, before choosing `LRP12`.

**Still needs the network:**
- A heard verdict from ChirpStack (margin, gateway count).
- Downlink airtime with the whole fleet.
- The sea trial.

## Bench commands

| Command | What it does |
|---|---|
| `%PILE` | GPS pile, oldest first, as `type:credits` (type 0 fix, 1 no-fix, 2 fastloc, 3 CloudLocate) |
| `%GPS <lat> <lon>` | Injects a fix; LEGACY sends a frame at once |
| `%AXLFAIL` | Makes the next BMA400 read fail like an I2C error |
| `%BOOT` | Reset cause, crash record, uptime |
| `$LORABR#001;1` | RUI3 AT bridge, configuration state only (the module is powered off there), exit with `+++` |

## Host tests

`TrackerTestsCyprus` (in `tests/CMakeLists.txt`) is TrackerTests rebuilt with `LORA_MOTION_EXT=1` and `LORA_LINKCHECK=1`. TrackerTests itself keeps the configuration the other firmwares ship.

| Group | Covers |
|---|---|
| `LoRaLinkCheck` | Accounting for unknown / heard / no-answer verdicts, a 2 h 30 outage, the DR5 count field, NTRY 0 and NTRY 1, a late TxComplete, the pile changing in flight, MOTION wake-ups, NO_FIX markers during an outage, a frame cancelled after its marker was replaced (NTRY 3 and 0) |
| `LoRaLinkCheckParser` | The RUI3 colon-separated line, commas, malformed lines |

Each guard was mutation-checked: removing it fails its test.

CI does not build this target yet: `tests.yml` and the pre-commit hook build TrackerTests only.

```
cd tests/build && ninja TrackerTestsCyprus && cd .. && ./build/TrackerTestsCyprus -g LoRaLinkCheck -g LoRaLinkCheckParser
```
