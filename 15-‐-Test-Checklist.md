# Test Checklist — LinkIt V4 Core

Pre-deployment test checklist for each board variant. Every test must pass before deploying on an animal.

---

## 1. Common Tests (All Boards)

### 1.1 Boot & State Machine

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.1.1 | Power on (fresh battery) | White LED flash 125ms → Green/Yellow LED (PreOp) → LED off (Operational) in <10s | linkit-v4-smd:OK |
| 1.1.2 | Magnet engage 3s → release → re-engage within 2s | Blue LED flash → BLE advertising → "ConfigurationState" in logs | linkit-v4-smd:OK|
| 1.1.3 | BLE connect with PyLinkit | Blue LED solid → `$PARMR` returns valid config | linkit-v4-smd:OK|
| 1.1.4 | BLE inactivity timeout (20 min) | Device powers down after 20 min without BLE activity | |
| 1.1.5 | Magnet engage 6s (long hold) → release → re-engage | Red LED flash → power down confirmed |linkit-v4-kim + linkit-v4-smd: OK |
| 1.1.6 | Watchdog check | After 24h operation, verify log never shows "reset cause: WDT Reset" | |
| 1.1.7 | Factory reset via DTE | `$FACTR` → device resets → config returns to defaults | |

### 1.2 SWS (Salt Water Switch)

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.2.1 | Air baseline calibration | Boot in air → "air=XXXX" in logs (typical 100-3000) | |
| 1.2.2 | Water detection | Dip electrodes in salt water → "SURF -> UW" in logs within 5s | |
| 1.2.3 | Surface detection | Remove from water → "UW -> SURF" in logs within UW_MIN_SURFACE_TIME | |
| 1.2.4 | Guided calibration (LED) | DTE `$SWSCAL` → follow LED sequence → "Calibration saved" | |
| 1.2.5 | Calibration persistence | Reboot → "Calibration restored from SWS.CAL" in logs | |
| 1.2.6 | Peak spike recovery | If "Peak spike rejected" appears 10+ times → "resetting peak" in logs | |
| 1.2.7 | Max dive timeout | Stay underwater >2h → forced surface + recalibration | |
| 1.2.8 | Rapid oscillation (waves) | Splash electrodes rapidly → no false surface/dive cycles | |

### 1.3 GPS / GNSS

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.3.1 | Cold start fix (outdoor) | First fix within GNSS_COLD_ACQ_TIMEOUT (default 530s) | |
| 1.3.2 | Warm start fix (after first fix) | Fix within GNSS_ACQ_TIMEOUT (default 120s) | |
| 1.3.3 | Fix quality (hAcc) | hAcc < GNSS_HACCFILT_THR (default 5m) in logs | |
| 1.3.4 | No fix timeout | Indoor/no sky → "invalid_log_entry" after timeout | |
| 1.3.5 | Fastloc (GNP45=1) | Partial sky → "degraded PVT stored" → "FASTLOC" in TX | |
| 1.3.6 | AssistNow offline (ANO) | Upload ANO via PyLinkit → faster TTFF on next fix | |
| 1.3.7 | GPS triggered on surface | Dive then surface → GPS powers on immediately | |
| 1.3.8 | GPS power off after fix | Fix obtained → "M10QAsyncReceiver::power_off" in logs | |
| 1.3.9 | Early abort (no signal) | Indoor → "no signal acquired after 10 sat reports" within 20s | |
| 1.3.10 | Consecutive fixes | Set GNP22=3 → GPS needs 3 consecutive valid fixes before accepting | |
| 1.3.11 | DBD backup/restore | GPS fix → power off → reboot → "dbd loaded" in logs → warm start faster | |
| 1.3.12 | ANO staleness (GNP44) | Set GNP44=1 (1 day) → wait 2 days → GPS falls back to cold start timeout | |
| 1.3.13 | Fastloc disabled (GNP45=0) | Partial sky → timeout → "no fix" (not fastloc) | |
| 1.3.14 | Fastloc degraded PVT improving | GNP45=1, partial sky → "degraded PVT stored (hAcc=Xmm)" → hAcc decreases over time | |
| 1.3.15 | GPS bridge mode | `$GNSSBR#001;1` → USB ↔ GPS UART passthrough → u-center can connect → `+++` exits cleanly | |
| 1.3.15b | GPS bridge log suppression | Bridge active → no `[INFO]/[TRACE]` lines pollute USB stream → logs resume after `+++` | |
| 1.3.15c | GPS bridge auto-stop | Bridge active → reed switch exit config → bridge stops silently → normal GPS scheduling resumes | |
| 1.3.15d | KIM2 bridge mode (KIM build only) | `$KIMBR#001;1` → `AT+ID=?\r\n` → `+ID=<id>\r\n+OK\r\n` → `+++\r\n` exits | |
| 1.3.15e | LoRa bridge mode (LoRa build only) | `$LORABR#001;1` → `AT+VER=?\r\n` → RAK3172 version → `+++\r\n` exits | |
| 1.3.16 | Single fix mode (GNP30=1) | First fix → GPS disabled → no reschedule until next surfacing | |
| 1.3.17 | Dynamic model (GNP11) | Set GNP11=6 (airborne) → verify in GPS config at boot | |
| 1.3.18 | Constellation mask (GNP40) | Set GNP40=3 (GPS+Galileo only) → verify fewer SVs in sat reports | |

### 1.7 Argos TX Modes (All Argos Boards)

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.7.1 | Mode OFF (ARP01=0) | No satellite TX at all, GPS still runs if enabled | |
| 1.7.2 | Mode Pass Prediction (ARP01=1) | TX only during predicted satellite passes → "pass_predict" scheduling in logs | |
| 1.7.3 | Mode Legacy (ARP01=2) | TX at fixed TR_NOM interval regardless of satellite position | |
| 1.7.4 | Mode Duty Cycle (ARP01=3) | TX only during hours set in ARP18 bitmask (24-bit, 1 bit/hour) | |
| 1.7.5 | Mode Doppler (ARP01=4) | Doppler-only packets (3 bytes, battery), no GPS data in packet | |
| 1.7.6 | Mode Surfacing Burst (ARP01=5) | Surface → Doppler burst → GNSS phase → sensor phase | |
| 1.7.7 | Surfacing Burst: Doppler count | Verify Doppler #1 immediate, #2 at init_s, #3 at init+step, capped at max_s | |
| 1.7.8 | Surfacing Burst: max messages (ARP42) | Set ARP42=3 → only 3 Doppler messages per surfacing, then stop | |
| 1.7.9 | Surfacing Burst: Doppler → GNSS transition | GPS fix during Doppler phase → "switching to GNSS phase" → position packets | |
| 1.7.10 | Surfacing Burst: Fastloc progressive | GNP45=1, tick #1=Doppler, tick #2+=Fastloc with improving position | |
| 1.7.11 | Surfacing Burst: dive during burst | Dive mid-burst → SMD killed immediately, cooldown starts | |
| 1.7.12 | Surfacing Burst: cooldown between bursts | Surface → burst → dive → surface again within UNP20 → no new burst | |
| 1.7.13 | Jitter (ARP31=1) | In Legacy/Duty/PP mode: TX times vary slightly (±5s) between cycles | |
| 1.7.14 | Depth pile (ARP16) | Set ARP16=4 → drains as 1 long (3 fixes) + 1 short (1 fix); long carries valid CRC8 byte 23 | |
| 1.7.15 | Time sync burst (ARP30=1) | First TX after boot is time-sync burst (LDA2) | |
| 1.7.16 | TX repetition (ARP19) | Set ARP19=3 → each message sent 3 times | |
| 1.7.17 | Dry time before TX (ARP18) | Set dry time 30s → first TX only after 30s at surface | |
| 1.7.18 | Shutdown after N TX (PWP05) | Set SHUTDOWN_NTIME_SAT=5 → device powers down after 5th TX | |

### 1.8 Argos Packet Types

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.8.1 | Short packet (header 000) | Single GPS fix, 96 bits, LDK modulation | |
| 1.8.2 | Long packet (header 000) | Multi-fix depth pile, **192 bits / 24 bytes**, **3 fixes max**, LDA2, byte 23 = CRC8. Header 000 shared with Short Packet, disambiguated by frame size (12B LDK = Short, 24B LDA2 = Long) | |
| 1.8.3 | Sensor packet (header 001) | GPS + enabled sensors, **always 24 bytes**, LDA2, byte 23 = CRC8 | |
| 1.8.4 | Fastloc packet (header 010) | Degraded GPS + quality metadata, 192 bits, LDA2, byte 23 = CRC8 | |
| 1.8.5 | Doppler packet (header 011) | Battery only, 24 bits, VLDA4 | |
| 1.8.6 | Packet decode | Decode raw hex from log with Python decoder → values match GPS log; LDA2 decoder verifies CRC8 byte 23 and rejects mismatched frames | |
| 1.8.7 | LDA2 CRC integrity | Capture LDA2 frame, recompute CRC8 over bytes 0..22, must equal byte 23 | |
| 1.8.8 | RSPB Long packet | LDA2, 24 bytes, header 100, byte 23 = CRC8 | |
| 1.8.9 | CloudLocate MEAS20 | LDA2, 24 bytes, header 111, format 01, byte 23 = CRC8 | |

### 1.4 Configuration & DTE

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.4.1 | Read all params | `$PARMR` → full parameter dump, no errors | |
| 1.4.2 | Write param | `$PARMW;ARP05=60` → read back confirms 60 | |
| 1.4.3 | Invalid param write | `$PARMW;ARP05=999999` → error response | |
| 1.4.4 | Sensor log dump | `$DUMPD;sensor.log` → CSV data returned | |
| 1.4.5 | GPS log dump | `$DUMPD;gps.log` → CSV data returned | |
| 1.4.6 | Config persistence | Write param → reboot → read back → value persisted | |

### 1.5 Battery & Power

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.5.1 | Battery reading | `$PARMR;ART06` → voltage matches multimeter ±100mV | |
| 1.5.2 | Low battery threshold | Set LBP02 < current SOC → "battery low" mode activates | |
| 1.5.3 | Critical battery shutdown | Set LBP12 > current SOC → device powers down | |
| 1.5.4 | Deep idle current | Measure current in Operational (no TX) → <20µA average | |

### 1.6 Cooldown & Duty Cycle

| # | Test | Expected | Pass |
|---|------|----------|------|
| 1.6.1 | Cooldown timer | After TX cycle → "cooldown started" → no TX for UNP20 seconds | |
| 1.6.2 | Multiple surfacings during cooldown | Surface again during cooldown → no TX triggered | |
| 1.6.3 | Cooldown expiry | Wait UNP20 → surface → TX triggered normally | |

---

## 2. LinkIt V4 SMD (Argos Satellite, SPI)

### 2.1 SMD SPI Communication

| # | Test | Expected | Pass |
|---|------|----------|------|
| 2.1.1 | SMD ping at boot | "SmdSatCmdSpi::ping: ACK from SMD received" in logs | |
| 2.1.2 | RCONF write + save | "save_radio_conf: Radio conf saved" — no errors | |
| 2.1.3 | Credential write (first boot) | "credentials written successfully" — no 2-phase errors | |
| 2.1.4 | KMAC profile load | "KMAC load" succeeds → MAC_OK status | |
| 2.1.5 | SMD power cycle recovery | Reboot nRF → SMD re-initializes cleanly (no INVALID_CMD) | |
| 2.1.6 | SPI after GPS concurrent | TX while GPS active → no SPI corruption | |

### 2.2 Argos TX — Surfacing Burst

| # | Test | Expected | Pass |
|---|------|----------|------|
| 2.2.1 | First Doppler (immediate) | Surface → Doppler #1 within 3s, VLDA4, TCXO=0 | |
| 2.2.2 | Doppler #2 (5s) | "Doppler #2 in 5 s" → TX completed successfully | |
| 2.2.3 | Doppler #3+ (progressive) | Intervals: 5s, 10s, 15s, 20s... capped at max | |
| 2.2.4 | GNSS fix → phase switch | GPS fix → "switching to GNSS phase" → GNSS packets sent | |
| 2.2.5 | Fastloc progressive (GNP45=1) | Doppler #1 → Fastloc #2 (LDA2) → Fastloc #3 (improving hAcc) | |
| 2.2.6 | SMD stays alive during burst | No "idle timeout elapsed" during burst | |
| 2.2.7 | Dive kills SMD | Dive detected → "power_off_immediate" → SMD power cut | |
| 2.2.8 | TCXO restored after first TX | Doppler #1 (TCXO=0) → TxComplete → TCXO restored to config | |

### 2.3 Argos TX — Adaptive Modulation

| # | Test | Expected | Pass |
|---|------|----------|------|
| 2.3.1 | VLDA4 Doppler | Doppler packet → mode=VLDA4, 24 bits | |
| 2.3.2 | LDK short packet | Single GPS fix → mode=LDK, 96 bits | |
| 2.3.3 | LDA2 long/sensor packet | Multi-fix or sensor → mode=LDA2, 192 bits | |
| 2.3.4 | Pre-switch VLDA4 after TX | TxComplete → "pre-switch to VLDA4" if not already | |
| 2.3.5 | RCONF restore after credential write | "restoring RCONF for active modulation" after dirty credentials | |

### 2.4 Argos TX — Error Recovery

| # | Test | Expected | Pass |
|---|------|----------|------|
| 2.4.1 | TX error → backoff | "KineisEventDeviceError" → "backoff 60000 ms" | |
| 2.4.2 | 3 consecutive errors → suspend | "suspending TX for this session" | |
| 2.4.3 | Next session recovery | New surfacing after suspend → TX retried from scratch | |

### 2.5 Argos RX

| # | Test | Expected | Pass |
|---|------|----------|------|
| 2.5.1 | RX window after TX | "ArgosRxService" active after TX complete | |
| 2.5.2 | AOP update received | "update_pass_predict" → AOP data saved | |

### 2.6 VPA Pin Management

| # | Test | Expected | Pass |
|---|------|----------|------|
| 2.6.1 | VPA LOW at boot | Measure VPA pin → LOW during SMD boot | |
| 2.6.2 | VPA HIGH before TX | "VPA released for TX" → measure pin HIGH | |
| 2.6.3 | VPA LOW after TX | "VPA driven LOW after TX" → measure pin LOW | |
| 2.6.4 | VPA LOW at shutdown | SMD shutdown → VPA pin LOW | |

---

## 3. LinkIt V4 KIM (Argos Satellite, UART)

### 3.1 KIM2 Communication

| # | Test | Expected | Pass |
|---|------|----------|------|
| 3.1.1 | KIM2 ping | AT command → "+OK" response | |
| 3.1.2 | KIM2 ID read | Read back matches configured ARGOS_DECID | |
| 3.1.3 | KIM2 TX | Doppler or GNSS packet transmitted | |
| 3.1.4 | KIM2 error recovery | Simulate UART disconnect → recovery on reconnect | |

### 3.2 Argos TX (same as SMD section 2.2-2.4 but via UART)

| # | Test | Expected | Pass |
|---|------|----------|------|
| 3.2.1 | Surfacing burst (Doppler) | Same flow as SMD 2.2.1-2.2.8 | |
| 3.2.2 | GNSS phase | Same flow as SMD 2.2.4 | |
| 3.2.3 | Error recovery | Same flow as SMD 2.4.1-2.4.3 | |

---

## 4. LinkIt V4 LoRa (RAK3172-SiP)

### 4.1 LoRa Communication

| # | Test | Expected | Pass |
|---|------|----------|------|
| 4.1.1 | Module init | "LoRaDevice: state=configure" → AT commands OK | |
| 4.1.2 | OTAA join | "EVT:JOINED" within 30s (gateway in range) | |
| 4.1.3 | ABP join | If ABP configured → immediate "idle" state | |
| 4.1.4 | Join failure recovery | No gateway → "JOIN_FAILED" → retry after timeout | |
| 4.1.5 | RX buffer guard | No overflow warning in logs after extended operation | |

### 4.2 LoRa TX — Surfacing Burst

| # | Test | Expected | Pass |
|---|------|----------|------|
| 4.2.1 | First status burst (immediate) | Surface → status packet within 2s | |
| 4.2.2 | Status #2+ (progressive) | Intervals match surfacing_burst_init/step/max | |
| 4.2.3 | Fastloc progressive (GNP45=1) | Status #1 → Fastloc sensor #2 (with GPS data) | |
| 4.2.4 | GNSS fix → GPS phase | "GNSS fix — TX immediate" → GPS packets | |

### 4.3 LoRa TX — Modes

| # | Test | Expected | Pass |
|---|------|----------|------|
| 4.3.1 | Legacy mode | Fixed interval TX → packets received by network server | |
| 4.3.2 | Duty cycle mode | TX only during configured hours | |
| 4.3.3 | Sensor packet | GPS + enabled sensors packed in payload | |
| 4.3.4 | Downlink received | Server sends downlink → device processes it | |

---

## 5. RSPB Tracker (Argos SMD, TPL5111)

### 5.1 TPL5111 Duty Cycle

| # | Test | Expected | Pass |
|---|------|----------|------|
| 5.1.1 | External wakeup boot | TPL5111 wakes device → boot → TX → powerdown → MCU_DONE | |
| 5.1.2 | Boot counter modulo | BOOT_COUNTER_MODULO=2 → TX every 2nd boot | |
| 5.1.3 | Wakeup period | WAKEUP_PERIOD matches TPL5111 timer (~1.75h default) | |
| 5.1.4 | Reed switch override | Magnet during sleep → device stays on for BLE config | |

### 5.2 RSPB Sensors

| # | Test | Expected | Pass |
|---|------|----------|------|
| 5.2.1 | Pressure (LPS28DFW) | Pressure reading ~1013 hPa at sea level | |
| 5.2.2 | Body temperature (thermistor) | Reading matches ambient (~20-25°C indoor) | |
| 5.2.3 | Accelerometer (BMA400) | Activity score >0 when moving device | |
| 5.2.4 | Accelerometer wakeup | Device on table → activity ~0 → shake → activity spikes | |

### 5.3 Mortality Detection

| # | Test | Expected | Pass |
|---|------|----------|------|
| 5.3.1 | Alive status | Normal operation → mortality confidence <50% → "ALIVE" | |
| 5.3.2 | Suspected status | Low activity + low temp for days → confidence 50-79% | |
| 5.3.3 | Confirmed status | Sustained >80% for CONFIRM_DAYS → "CONFIRMED" | |
| 5.3.4 | Recovery | After confirmed, movement detected → confidence drops → "ALIVE" | |
| 5.3.5 | Duty cycle change | CONFIRMED → BOOT_COUNTER_MODULO reduced | |

### 5.4 RSPB Packet Formats

| # | Test | Expected | Pass |
|---|------|----------|------|
| 5.4.1 | RSPB Long (LDA2) | Header 100 → GPS + pressure + temp + activity + mortality | |
| 5.4.2 | RSPB Short (LDK) | Header 101 → compact format | |
| 5.4.3 | RSPB Doppler (VLDA4) | Header 110 → battery + activity + mortality | |

---

## 6. Endurance Tests (All Boards)

These tests should run for extended periods to validate long-term reliability.

| # | Test | Duration | Expected | Pass |
|---|------|----------|----------|------|
| 6.1 | Continuous operation | 24h | No watchdog resets, no crashes in logs | |
| 6.2 | Surface/dive cycling | 8h (simulate) | Consistent TX on each surfacing, no SPI failures | |
| 6.3 | Flash wear | 1 week | Config store saves < 50/day (periodic flush working) | |
| 6.4 | SWS calibration stability | 48h | No "Peak spike rejected" cascades, no false UW lockup | |
| 6.5 | Battery drain (sleep) | 72h standby | Current < 20µA average (measure with power profiler) | |
| 6.6 | Memory stability | 1 week | No heap exhaustion, no RX buffer overflow warnings | |
| 6.7 | GPS reliability | 50+ fixes | >90% fix rate outdoor, hAcc < 10m average | |
| 6.8 | Satellite message decode | 10+ passes | Ground station decodes >80% of transmitted messages | |

---

## 7. Pre-Deployment Final Checklist

Before attaching the tracker to an animal:

| # | Check | Status |
|---|-------|--------|
| 7.1 | Firmware version matches release tag (not `-dirty`) | |
| 7.2 | Config profile loaded (PARMR matches deployment template) | |
| 7.3 | Argos credentials set (DECID, HEXID, SECKEY valid) | |
| 7.4 | RCONF values set for target modulation (ARP51/52/53) | |
| 7.5 | ANO data uploaded (< 5 days old) | |
| 7.6 | SWS calibrated in deployment medium (salt water) | |
| 7.7 | Battery SOC > 90% | |
| 7.8 | GPS cold start fix verified (outdoor) | |
| 7.9 | At least 1 successful satellite TX verified (via ground station or Argos web) | |
| 7.10 | Enclosure sealed, no water ingress | |
| 7.11 | Magnet removed → device enters Operational within 5s | |
| 7.12 | System log clean (no ERROR entries from last test cycle) | |
