This guide covers common development tasks for extending the LinKit v4 firmware.

# Code Conventions

- C++20 standard
- Tabs for indentation, spaces for continuation alignment, 120-column limit —
  all enforced by `.clang-format` at the repo root, which was derived from the
  existing code rather than chosen. `.editorconfig` sets the same values for
  your editor while you type (VSCode needs the *EditorConfig for VS Code*
  extension).
- **Pin your clang-format version**: two majors do not agree, and CI uses the
  one named in `.github/workflows/tests.yml`:
  `pip3 install --user clang-format==23.1.0`. CI checks only the files a pull
  request touches, so a file nobody edits never turns the build red.
- Data tables — `param_map[]`, `default_params`, the `ParamID` and
  `OTAFileIdentifier` enums, the packed structs in `messages.hpp` — are wrapped
  in `// clang-format off` / `// clang-format on`, because in them the hand
  alignment *is* the documentation. The marker must be exactly
  `// clang-format off`, alone on its line; trailing text silently disables it.
- Vendor code is never formatted: see `.gitattributes` for where the boundary
  sits. `.ignore` keeps the same vendor out of `rg` / `fd` / the VSCode search
  box (`rg --files` returns ~440 files instead of ~12 700).
- `#pragma once` for header guards
- Enum classes for type safety
- `DEBUG_TRACE()`, `DEBUG_INFO()`, `DEBUG_WARN()`, `DEBUG_ERROR()` for debug output
- Packed structs (`__attribute__((packed))`) for log entries and wire formats
- `ErrorCode` exceptions for error handling (not std::exception)
- Static registries (SensorManager, ServiceManager, LoggerManager, CalibratableManager) for component lookup

# Key Source Files

| File | Purpose |
|------|---------|
| `core/protocol/base_types.hpp` | ParamID enum, BaseEncoding, BaseType variant, enums |
| `core/protocol/dte_params.cpp` | Parameter map (name, key, type, range, flags) |
| `core/protocol/dte_protocol.hpp` | Encoder/decoder for DTE protocol |
| `core/configuration/config_store.hpp` | Default values, config version, read/write API |
| `core/configuration/config_store_fs.hpp` | Flash serializer/deserializer |
| `core/services/service.hpp` | Service base class |
| `core/services/sensor_service.hpp` | SensorService base class |
| `core/hardware/sensor.hpp` | Sensor abstract interface |
| `core/logging/messages.hpp` | Log entry structures |
| `tests/src/dte_handler_test.cpp` | DTE protocol tests |

---

# Adding Parameters

Adding a parameter touches 5-6 files in a specific order:

```
1. base_types.hpp     → ParamID enum (explicit index) + bump __PARAM_SIZE
2. dte_params.cpp     → Parameter map entry
3. dte_protocol.hpp   → Encode/decode (only if new enum type)
4. config_store.hpp   → Default value           (NO version bump for an append)
5. config_store_fs.hpp → Serializer/deserializer (only if new variant type)
6. tests              → Update PARML/PARMR test strings
```

Steps 1, 2 and 4 are three parallel tables **aligned by index**. Two guards
enforce that, and both must stay green:

- a `static_assert` in `config_store.hpp` — the compiler counts the entries of
  `default_params` and fails the build if one is missing. Before it existed, a
  forgotten default compiled without a word, became `std::string("")`, and got
  factory-reset on every boot of a sealed beacon.
- `scripts/check_param_tables.py`, run by the `consistency` CI job — it compares
  the three lengths and, between `ParamID` and `default_params`, the names, which
  catches an entry inserted at the *wrong* index.

## Step 1: Add ParamID (`core/protocol/base_types.hpp`)

```cpp
enum class ParamID {
    // ... existing params ...
if ENABLE_PRESSURE_SENSOR
    PRESSURE_SENSOR_FULL_SCALE = 177,
endif
    __PARAM_SIZE = 206,  // Increment this!
    __NULL_PARAM = 0xFFFF
};
```

**Rules:**
- Slots are always reserved even when `#if` guard is false (stable indexing)
- Use `#if ENABLE_*` guard if parameter is sensor-specific
- Increment `__PARAM_SIZE` by 1

If you need a new enum type, add the enum class, add it to `BaseEncoding`, and add it to the `BaseType` variant (at the end).

## Step 2: Add Parameter Map Entry (`core/protocol/dte_params.cpp`)

```cpp
// [177] Pressure sensor full scale
{ "PRESSURE_SENSOR_FULL_SCALE", "PRP07", BaseEncoding::PRESSURESENSORFULLSCALE,
  0, 0, {}, ENABLE_PRESSURE_SENSOR, true },
```

Fields: name, key (5-char: 3-letter prefix + 2-digit number), encoding, min/max (0,0 = no range check), permitted_values (empty = use range), is_implemented (ENABLE_* macro), is_writable.

## Step 3: Add Encode/Decode (`core/protocol/dte_protocol.hpp`)

Only needed for new enum types. Standard types (UINT, FLOAT, BOOLEAN, TEXT) are already handled. Add encoder (`encode()`) and decoder function, then wire them into the main encode/decode switch.

## Step 4: Add Default Value (`core/configuration/config_store.hpp`)

Add the default to `default_params[]` at the position matching its `ParamID`.
The compiler now counts the entries, so a missing one fails the build.

### Do NOT bump the config version for an append

`m_config_version_code` is not a changelog counter. The rule:

| Change | Bump? |
|---|---|
| **Appending** at the end of the table | **No.** No existing slot moves. Reading an old `config.dat` simply runs out of entries; the loop applies the default and continues. |
| **Removing or moving** a slot | **Yes, always.** Otherwise sequential deserialization misaligns every following slot and silently factory-resets it (this is what ARP36/ARP37 caused in 2026-06). |

A bump keeps **only** `ARGOS_DECID` / `ARGOS_HEXID` and factory-resets everything
else. On LoRa builds that destroys `LORA_DEVEUI` / `APPKEY` / `DEVADDR` /
`APPSKEY` / `NWKSKEY` on every provisioned unit, which then cannot rejoin its
network, with nothing in the logs to say why. Devices must be **re-provisioned
over BLE after flashing** across a bump — never OTA a deployed fleet across one.

The full policy and the version history live in the comment above the constant in
`config_store.hpp`, and in `core/configuration/README.md`.

## Step 5: Add Serializer/Deserializer (`core/configuration/config_store_fs.hpp`)

Only needed if you added a new type to the `BaseType` variant. Add `operator()` overload in serializer and switch case in deserializer.

## Step 6: Update Tests (`tests/src/dte_handler_test.cpp`)

Update the PARML expected response string (add new key) and PARMR expected response string (add key=default). Recalculate `#LEN` hex values.

## Step 7: Use the Parameter

```cpp
void sensor_init() override {
    unsigned int fs = (unsigned int)service_read_param<BasePressureSensorFullScale>(
        ParamID::PRESSURE_SENSOR_FULL_SCALE);
    m_sensor.set_full_scale(fs);
}
```

## Checklist

- [ ] ParamID added with correct slot, `__PARAM_SIZE` incremented
- [ ] New enum type added to BaseEncoding + BaseType variant (if needed)
- [ ] `param_map[]` entry added at correct position
- [ ] Encode/decode added (if new enum type)
- [ ] Default value in `default_params[]` at the matching index
- [ ] Config version bumped **only** if a slot was removed or moved, never for an append
- [ ] `python3 scripts/check_param_tables.py` passes
- [ ] Host tool (PyLinkit `dte_params.py`) mirrors the new entry
- [ ] Serializer/deserializer updated (if new variant type)
- [ ] PARML and PARMR test strings updated, all tests pass

---

# Adding Sensors

## Sensor Hierarchy

```
Sensor (core/hardware/sensor.hpp)          ← Abstract interface
  └── MyDeviceDriver (ports/nrf52840/...)  ← Hardware-specific driver

MySensorWrapper (ports/nrf52840/...)       ← Wraps device, implements Sensor
  └── Registers with SensorManager("NAME")
```

## Step 1: Create the Device Driver

In `ports/nrf52840/core/hardware/my_sensor/my_device.cpp`:

```cpp
void MyDevice::read(double& value1, double& value2) {
    SensorsPowerGuard power_guard;  // VSENSORS ON

    // IMPORTANT: Re-apply configuration after power cycle!
    // Sensor registers are volatile and lost when VSENSORS is off.
    NrfI2C::write(m_bus, m_addr, &reg, 1, true);
    NrfI2C::read(m_bus, m_addr, buf, len);

    value1 = /* ... */;
    value2 = /* ... */;
}  // VSENSORS OFF (guard destroyed)
```

**Key pattern**: Always use `SensorsPowerGuard` for I2C access and re-apply sensor configuration in `read()`.

## Step 2: Create the Sensor Wrapper

```cpp
class MySensor : public Sensor {
public:
    MySensor(MyDevice& device)
        : Sensor("MY_SENSOR"), m_device(device) {}

    double read(unsigned int port = 0) override {
        double v1, v2;
        m_device.read(v1, v2);
        switch (port) {
            case 0: return v1;
            case 1: return v2;
            default: return 0.0;
        }
    }
private:
    MyDevice& m_device;
};
```

The Sensor constructor registers with SensorManager using the provided name.

## Step 3: Add Calibration Support (Optional)

Override `calibration_write/read/save` from `Calibratable`. Add SCALW/SCALR mapping in DTEHandler for the new sensor type.

## Step 4: Instantiate in Board Application

```cpp
MyDevice my_device(ONBOARD_I2C_BUS, MY_DEVICE_I2C_ADDR);
MySensor my_sensor(my_device);
MySensorService my_service(my_sensor, &my_logger);
```

## Step 5: BSP & Build

Add I2C address and pin definitions in the board's `bsp.hpp`. Add `ENABLE_MY_SENSOR` flag in CMakeLists.txt.

## Checklist

- [ ] Device driver with SensorsPowerGuard and config re-apply in read()
- [ ] Sensor wrapper implementing `Sensor::read(port)`, registered with SensorManager
- [ ] BSP definitions (I2C address, bus, pins)
- [ ] CMake `ENABLE_*` flag
- [ ] Service, parameters, and calibration support (if needed)

---

# Adding Services

## Service Types

| Base Class | Use Case |
|-----------|----------|
| `Service` | Non-sensor services (Argos TX, dive mode, memory monitor) |
| `SensorService` | Sensor-based services with periodic sampling and logging |
| `UWDetectorService` | Underwater detection services |

## Creating a SensorService

**Step 1 — Define log entry structure:**

```cpp
struct __attribute__((packed)) MySensorLogEntry {
    LogHeader header;
    union {
        struct {
            double value1;
            double value2;
        };
        uint8_t data[MAX_LOG_PAYLOAD];
    };
};
```

**Step 2 — Define log formatter:**

```cpp
class MySensorLogFormatter : public LogFormatter {
public:
    const std::string header() override {
        return "log_datetime,value1,value2\r\n";
    }
    const std::string log_entry(const LogEntry& e) override {
        const MySensorLogEntry *log = (const MySensorLogEntry *)&e;
        // Format timestamp + values as CSV
    }
};
```

**Step 3 — Implement the service:**

```cpp
class MySensorService : public SensorService {
public:
    MySensorService(Sensor& sensor, Logger *logger = nullptr)
        : SensorService(sensor, ServiceIdentifier::MY_SENSOR, "MY_SENSOR", logger) {}

private:
    void sensor_populate_log_entry(LogEntry *e, ServiceSensorData& data) override {
        MySensorLogEntry *log = (MySensorLogEntry *)e;
        log->value1 = data.port[0];
        log->value2 = data.port[1];
        service_set_log_header_time(log->header, service_current_time());
    }
    unsigned int sensor_max_samples() override { /* from config */ }
    unsigned int sensor_num_channels() override { return 2U; }
    bool sensor_is_enabled() override { /* from config */ }
    unsigned int sensor_periodic() override { /* from config, *1000 */ }
    unsigned int sensor_tx_periodic() override { /* from config */ }
    BaseSensorEnableTxMode sensor_enable_tx_mode() override { /* from config */ }
};
```

**Step 4 — Register:** The service auto-registers with ServiceManager in its constructor.

**Step 5 — Add parameters:** MY_SENSOR_ENABLE, MY_SENSOR_PERIODIC, MY_SENSOR_ENABLE_TX_MODE, etc. (see Adding Parameters).

**Step 6 — Add ServiceIdentifier** to the enum.

**Step 7 — Add log type mapping** in DTEHandler for DUMPD/ERASE commands.

## Creating a Non-Sensor Service

```cpp
class MyService : public Service {
public:
    MyService() : Service(ServiceIdentifier::MY_SERVICE, "MY_SERVICE") {}
private:
    void service_init() override { /* setup */ }
    void service_term() override { /* cleanup */ }
    bool service_is_enabled() override { return true; }
    unsigned int service_next_schedule_in_ms() override { return 60000; }
    void service_initiate() override {
        // Do work
        service_complete();
    }
};
```

---

# Bench test mode (`BENCH_TEST`)

A `%`-prefixed command console over USB-CDC that drives the device with **no
antenna, no sky view and no magnet**. Compiled only with `-DBENCH_TEST=ON`; the
whole file (`ports/nrf52840/core/interface/bench_console.cpp`) is absent from
production firmware.

It exists because the interesting paths are hard to reach otherwise: indoors the
M10Q never produces a fix, so the TX pipeline is never handed a position and the
uplink stays untested; entering ConfigurationState needs a magnet gesture; and
`SURFACING_BURST` needs a saltwater switch you may not have wet.

## Enabling it

```bash
./scripts/build_linkitv4_lora.sh        --bench      # LoRa
./scripts/build_linkitv4_lora_cyprus.sh --bench      # LoRa, Cyprus boat pinning
./scripts/build_linkitv4_kim.sh         --bench      # Argos KIM
./scripts/build_rspb.sh                 --bench      # RSPB (see the RSPB note below)
./scripts/build_linkitv4_kim.sh         --bench-storage   # + a REAL powerdown()
```

`--bench` implies `--debug`: the console shares the USB-CDC link that a release
build never brings up. Verify it landed with:

```bash
grep BENCH_TEST ports/nrf52840/build/<DIR>/CMakeCache.txt   # expect BOOL=ON
```

## `BENCH_TEST` suppresses `powerdown()` — and what to do about it

`BENCH_TEST` is not neutral. `PMU::powerdown()` **returns immediately** under it
(logging `powerdown SUPPRESSED`), deliberately: every power-off path cuts VDD and
the host loses USB, UART and SWD, and on RSPB the TPL5111 latch drops power the
moment the MCU stops holding it, so even a "simulated wake" soft reset loses the
board. Keeping the MCU alive keeps the board reachable for a long validation run.

The cost is that **any storage or power-off measurement taken on a plain `--bench`
build measures a board that never slept**, and nothing in the output says so. The
figure looks like a result.

`--bench-storage` (`BENCH_ALLOW_POWERDOWN=ON`) keeps the `%` console but lets
`powerdown()` run for real. The USB link dropping is the behaviour under test, not
a failure. Use `%STORE` to trigger an entry with no magnet.

Two traps that invalidate a run on either build:

- **POR after every SWD flash.** The DIF (debug interface) bit stays latched until
  a power-on or pin reset; the soft reset inside `powerdown()` does not clear it,
  and `SYSTEMOFF` can be refused while it is set. Disconnect the battery for 5 s
  after `nrfjprog --program`, then start the sequence.
- **No watchdog.** `--bench-storage` implies `--debug`, so `DEBUG_NO_WATCHDOG` is
  set. If `SYSTEMOFF` is refused, the `for(;;) __WFI()` failsafe is infinite — only
  a probe reset or a power cut gets out. A release build's 15-minute watchdog would
  break that loop.

`PROTOCOLE_TESTS_STOCKAGE.md` in the firmware repo carries the full PPK2 sequence
and the expected current signatures (storage 8-20 µA, System ON idle in the
hundreds of µA, GNSS session 25-35 mA).

## Commands

Connect to the CDC port with any serial terminal and send one command per line.

| Command | Effect |
|---|---|
| `%PING` | Handshake — replies `%BENCH OK state=<S>` |
| `%STATE` | Replies `%STATE <S>` (`BOOT`, `PREOP`, `OPERATIONAL`, `CONFIG`, `OFF`, `BATT_CRIT`, `ERROR`) |
| `%CFG` | Enter `ConfigurationState` — synthesises the reed gesture, no magnet needed |
| `%OP` | Leave `ConfigurationState` back to Operational |
| `%GPS <lat> <lon> [hAcc_mm] [numSV]` | Inject a synthetic valid **3D fix** straight into the post-fix pipeline (log → config store → prepass → TX scheduling). Defaults: `hAcc_mm` 2500, `numSV` 8 |
| `%GPSFL <lat> <lon> [hAcc_mm] [numSV]` | Same, as a **Fastloc** fix |
| `%GPSCL` | Inject a **CloudLocate** measurement |
| `%NOFIX` | Simulate a failed acquisition (drives the retry/heartbeat logic) |
| `%DIVE` | Emit the `UW_SENSOR` event the SWS service sends when wet — underwater |
| `%SURFACE` | Same, dry — drives the `SURFACING_BURST` cascade and underwater gating |
| `%SCHED` | Scheduling state of **every** registered service, read at the decision point |
| `%BLE` | `wanted=<0/1> mode=<n> state=<S>` — is advertising wanted, and the SDK's view |
| `%BLE DISC` | Replay a BLE disconnect **without a phone** (the sequence that used to leave advertising on) |
| `%BLE PROBE` | Ask the SoftDevice directly: `rc=0` it *was* advertising, `rc=8` it was not. **Side effect: stops advertising** |
| `%FLASH` | `init=<0/1> status=<hex> qe=<0/1> wip=<0/1>` — IS25 bring-up state and status register |
| `%FLASH SWRST` | Exercise the JEDEC software reset (`RSTEN`+`RST`) on real silicon, then re-read the JEDEC ID. **Non-destructive**: quad mode is re-asserted if the reset cleared it |
| `%LB` | `coherent=<0/1> lb=<n> crit=<n>` — verdict of `check_battery_thresholds()` |
| `%OTA` | `incomplete=<0/1> sent=<n>/<n>` — transfer state |
| `%OTA START <size>` | Begin a `GPS_CONFIG` transfer of `<size>` bytes (multiple of 4). The firmware generates the payload and its CRC32 itself, so `%OTA END` can actually verify |
| `%OTA DATA <n>` | Write the next `<n>` bytes of that payload |
| `%OTA END` | `complete_file_transfer()` — real CRC32 check |
| `%OTA ABORT` | `abort_file_transfer()` |
| `%SCHEDQ` | `imm=<n>/<cap>(hw=<n>) deferred=<n>/<cap>(hw=<n>)` — scheduler queue occupancy and peaks |
| `%I2C` / `%I2C EXT` | Scan the onboard (or external) I2C bus, `found=<n> addrs=<hex list>`. Takes ~30 s |
| `%ARGOSCFG` | The **effective** Argos config after the LB / out-of-zone / HAULED cascade: `mode`, `sensor_tx` mask, `depth`, `ntry`, `tr_nom`, `duty`, `lb`, `prepass` |
| `%RST` | `cause=<S> RESETREAS=<hex> GPREGRET=<hex>` — the decoded reset cause **and** the two raw registers behind it, captured at boot before `initialise()` clears them |
| `%REED` | `pin=<0/1> engaged=<0/1>` — live reed state, to separate "the magnet is not seen" from "the magnet is seen but the gate does not arm" |
| `%SENSE` | Lists **every** pin left with a SENSE field armed, i.e. every System OFF wake source. Only the reed should appear; anything else is a spurious-wake vector |
| `%STORE` | Drive a real storage entry with no magnet. Needs `--bench-storage`; replies `ERR rebuild with -DBENCH_ALLOW_POWERDOWN=ON` otherwise |

### `%FLASH` and `%LB` — why they exist

Both expose a verdict that a test **cannot** observe on the console.

`%FLASH SWRST` validates the one assumption in the IS25 recovery path that no
amount of code reading can settle: that this part decodes `RSTEN`/`RST` over
nrfx `cinstr`, and that the die comes back healthy afterwards. A good run reads
`SWRST OK jedec=9D6018 status=40 qe=1 wip=0` — note `qe=1`, which also confirms
the QE bit is genuinely non-volatile and survives a reset (the runtime
`power_up` path never rewrites it, so quad reads depend on that).

`%LB` exists because `DebugLogger::console_log` is deliberately set to `nullptr`
for the duration of a DTE exchange (`gentracker.cpp`, so debug output does not
pollute the DTE response stream). The `LB_THRESHOLD`/`LB_CRITICAL_THRESH`
coherence warning fired by `PARMW` therefore reaches `system.log` but **never the
console** — a test watching the console concludes, wrongly, that nothing fired.
`%LB` returns the verdict from the same branch that emits the warning.

### `%OTA` — driving the updater without a phone

The interesting OTA behaviour is not the transport, it is what
`ConfigurationState::exit()` does to a transfer that is still open. Two outcomes
must be distinguished, and getting it wrong is expensive in opposite directions:

| Transfer state | Required behaviour on config exit | Cost of getting it wrong |
|---|---|---|
| Started, not fully received | **Abort it** | The `LFSFile` handle leaks and `start_file_transfer()` throws `OTA_TRANSFER_ALREADY_IN_PROGRESS` for every later transfer, until a reboot |
| Fully received, awaiting apply | **Leave it alone** | `abort_file_transfer()` erases the staged firmware header — a good update is silently destroyed before `apply_file_update()` runs |

They look identical from outside the updater: a successful
`complete_file_transfer()` deliberately does **not** clear the transfer state,
because `apply_file_update()` still needs it — and for `MCU_FIRMWARE` that call
is *posted on the scheduler*, so it has not run yet. `m_file_size != 0` therefore
matches both. `OTAFileUpdater::is_transfer_incomplete()` exists to separate them,
and `exit()` gates the abort on it.

`%OTA` drives the updater directly with `OTAFileIdentifier::GPS_CONFIG`, which is
a plain LittleFS file: it never touches the firmware region and never reboots the
board. A run that proves both rules:

```
%CFG
%OTA START 2048      -> %OTA OK start size=2048 crc=9F5EDD58
%OTA DATA 1024       -> %OTA OK data sent=1024/2048
%OTA                 -> %OTA incomplete=1 sent=1024/2048
%OP                                  # leaving config must abort it
%CFG
%OTA                 -> %OTA incomplete=0 ...
%OTA START 512       -> %OTA OK ...   # proves the transfer really was released
%OTA DATA 512 ; %OTA END -> %OTA OK end
%OTA                 -> %OTA incomplete=0
%OP                                  # this one must NOT be aborted
```

The second `%OTA START` is the functional half of the proof: without the abort it
would fail with `OTA_TRANSFER_ALREADY_IN_PROGRESS`.

### `%ARGOSCFG` — the config the service actually got

`PARMR` returns what is *stored*; `%ARGOSCFG` returns what
`get_argos_configuration()` *produced*, after the low-battery, out-of-zone and
HAULED cascade have had their say. The two differ whenever a regime is engaged,
and several fields have no other observable at all.

`sensor_tx_enable` is the one that matters most. It is the gate that selects
`process_sensor_burst()` over `process_gnss_burst()`, and it is built from
per-sensor `#if ENABLE_*` branches — so a sensor missing from that list is not
merely disabled, it is **unreachable**, and no parameter read will show it. That
is how the accelerometer came to be untransmittable on a build where it is the
only compiled sensor: `AXL_SENSOR_ENABLE_TX_MODE` (AXP05) was operator-visible
and inert, while `ArgosPacketBuilder` had complete AXL encoding sitting behind
a gate that could never open. Case `AXL-01` asserts bit 12
(`ServiceIdentifier::AXL_SENSOR`) appears when, and only when, AXP01 and AXP05
are both set.

### `%SCHEDQ` — catching a task that clones itself

A self-rescheduling task with no stored handle cannot be cancelled, and that is
easy to write by accident: the brake ends up being a flag tested when the task
*fires*, which does nothing about the copy already pending. `periodic_config_flush()`
was exactly that. Entering configuration cleared `m_config_flush_active` but left
the task queued; leaving configuration set the flag and started a second chain;
when the first finally fired it saw the flag true and re-posted itself. Each
config visit inside the 30-minute window added a permanent chain — an extra
`save_params()` flash write per period, and a deferred-timer slot out of 128.

`%SCHEDQ` makes it measurable. Five configuration round-trips:

| | deferred queue | high-water |
|---|---|---|
| before the fix | 17 → 18 → 19 → 20 → 21 → 22 | 19 → 23 |
| after | flat at 7 | 8 |

Bench case `SCH-01` asserts the queue is stable across five round-trips. The
signature to look for in any similar code is *monotone growth proportional to
the number of cycles* — a one-off jump is just the board reaching steady state.

### `%I2C` — what is actually fitted

Answers a question no amount of code reading can settle. On the LinkIt V4 KIM
bench board it reports `found=2 addrs=14 48` on the onboard bus and nothing on
the external one: `0x14` is the BMA400, and `0x48` is an **ADS1115 that is
populated but which no driver in this tree ever addresses** — `ADS1115_DEVICE`
and `ADS1115_ADDRESS` are declared in `bsp/linkitv4_v1.0/bsp.hpp` and have no
consumer. Battery and SWS both go through the nRF SAADC instead
(`BATTERY_ADC = ADC_CHANNEL_0` on AIN1, `SWS_ADC = ADC_CHANNEL_1` on AIN0).

The scan mutes the console and feeds the watchdog while it runs, because
`read_safe()` retries three times per address and logs an error each time: left
unmuted it buries the answer under 112 error lines. It still takes ~30 s.

### `%SCHED` — why it exists

The only log line that proves a service scheduled a transmission is

```
Service::reschedule: service %s scheduled in %u msecs
```

and it is a `DEBUG_TRACE`, so it is **compiled out at `DEBUG_LEVEL=3`** — the bench
build. No test watching the console can ever see it, and widening the pattern just
matches unrelated services (`GPSService: first_schedule`, `scheduler re-opens`) and
passes without verifying anything. `%SCHED` reads the decision itself:

```
%SCHED SWSAnalog=10000ms(scheduled) ARGOSTX=59000ms(scheduled) GNSS=0ms(scheduled)
       AXL=none(not-enabled) CAM=none(not-enabled) MEMORY=43200000ms(scheduled)
```

Reasons: `scheduled`, `already-initiated`, `no-schedule`, `not-enabled`, `stopped`,
`underwater`, `descheduled`, `never`.

**`descheduled` matters.** Gating a service that was merely *scheduled* (not
mid-cycle) cancels its task without going through `reschedule()`, so no new decision
is taken. Both `underwater` and `descheduled` mean the same thing operationally —
**no deadline left** — and a test must accept either. Requiring `underwater` alone
reports "the beacon transmits underwater" on a device that is correctly silent.

### `%BLE` — reading it correctly

`mode` comes from the SDK's `adv_mode_current`, which **`sd_ble_gap_adv_stop()` never
resets**: it stays `3` (FAST) after a stop. It therefore proves nothing on its own —
only `%BLE PROBE` is authoritative.

`%GPS*`, `%NOFIX`, `%DIVE` and `%SURFACE` require `OPERATIONAL`; they reply
`ERR not-operational (use %OP first)` otherwise. `%GPS*` also needs a GPS service
(`ERR no-gps-service` on a board with no M10Q detected).

## Typical indoor LoRa session

```
%PING                 → %BENCH OK state=OPERATIONAL
%GPS 34.7 33.0        → %GPS OK lat=34.700000 lon=33.000000
```

The fix lands in `LoRaTxService`, which builds the packet and dispatches the
uplink — so the whole chain (fix → packet → `AT+SEND` → gateway) is exercised on
the first try, without waiting for sky.

## Coexistence with DTE

The `%` framing is **disjoint** from the DTE `$...#` framing, so bench and DTE
commands share one CDC stream without interfering — you can interleave
`%GPS 34.7 33.0` and `$PARMR#...`. Debug logs share the stream too; a host driver
demuxes on the leading `%` of reply lines.

One exception, by design: while in `ConfigurationState` the config USB poller owns
the RX and routes `%` lines back into the bench handler, so the bench poller stands
down to avoid stealing DTE bytes.

## RSPB has no console

RSPB has no USB and its debug UART is TX-only, so there is nothing to type into.
`BENCH_TEST` there instead **auto-injects one synthetic fix per boot** once the FSM
reaches Operational, so each (reset-simulated) TPL5111 duty cycle drives the
satellite TX pipeline with no antenna. Observe over the 921600 debug UART;
configuration is uploaded out of band.

## Versus `GPS_FAKE_POSITION`

Both fake a position; they are not interchangeable.

| | `GPS_FAKE_POSITION` | `BENCH_TEST` + `%GPS` |
|---|---|---|
| Level | M10Q driver | post-fix pipeline |
| Position | compile-fixed (Saint-Paul, Réunion) | any lat/lon, at runtime |
| Timing | auto-fires every GNSS session | on demand |
| Use it for | "pretend the GNSS always works" | driving a specific scenario |

## Host drivers

`tests/bench/` holds the Python drivers that automate this console
(`kim_bench.py`, `rspb_bench.py`, `argos_deep.py`, `argos_modes.py`,
`argos_validate.py`) plus `flash.sh` and `wsl_usb.sh` for the WSL/usbip path.

# Board Porting

## Architecture

```
core/                           # Portable: no hardware dependencies
├── hardware/sensor.hpp         # Abstract Sensor interface
├── services/                   # All service logic
├── protocol/                   # DTE protocol
├── configuration/              # Config store interface
└── logging/                    # Logger interface

ports/nrf52840/                 # Hardware-specific
├── bsp/                        # Board Support Packages
│   ├── linkitv4_v1.0/bsp.hpp
│   └── rspbtracker_v1.0/bsp.hpp
├── core/hardware/              # Sensor/peripheral drivers
└── CMakeLists.txt
```

## Step 1: Create BSP

Create `ports/<mcu>/bsp/<board_name>/bsp.hpp` with all hardware mappings:

```cpp
pragma once

// Peripherals
define RTC_DATE_TIME    RTC_1
define SPI_SATELLITE    SPI_2
define UART_GPS         UART_0

// I2C
define ONBOARD_I2C_BUS  I2C_0
define BMA400_I2C_ADDR  0x14
define LPS28DFW_I2C_ADDR 0x5C

// GPIO
define GPS_POWER        GPIO_GPS_PWR_EN
define SAT_PWR_EN       GPIO_SAT_EN
define SWS_ENABLE_PIN   GPIO_SWS_SEND

// Feature flags
define POWER_ON_RESET_REQUIRES_REED_SWITCH  1
```

## Step 2: Implement Hardware Abstractions

Required interfaces from `core/`:

| Interface | Methods |
|-----------|---------|
| Sensor | `read(port)` |
| Logger | `create()`, `write()`, `read()`, `num_entries()`, `truncate()` |
| ConfigurationStore | `init()`, `factory_reset()`, `serialize_config()`, etc. |
| Timer | Scheduling and RTC |
| PMU | `delay_ms()`, `hardware_version()`, `device_identifier()` |

Plus platform-specific I2C, SPI, GPIO implementations.

## Step 3: Implement SensorsPowerGuard

Critical RAII pattern:

```cpp
class SensorsPowerGuard {
public:
    SensorsPowerGuard() { GPIOPins::acquire_sensors_pwr(); }
    ~SensorsPowerGuard() { GPIOPins::release_sensors_pwr(); }
};
```

All sensor drivers must use this guard and re-apply configuration after power-on.

## Existing Board References

| Board | BSP | Key Differences |
|-------|-----|-----------------|
| LinkIt V4 v1.0 | `bsp/linkitv4_v1.0/bsp.hpp` | Analog battery, 2 I2C buses, reed switch boot, SMD INT |
| RSPB v1.0 | `bsp/rspbtracker_v1.0/bsp.hpp` | STC3117 fuel gauge, TPL5111, SMD satellite, thermistor ADC |

---

# Testing

> Host unit tests only. To exercise the **real firmware on real hardware** without
> antenna, sky or magnet, see [Bench test mode](#bench-test-mode-bench_test).

## Framework

The project uses **CppUTest** for unit testing. Tests mock hardware dependencies so they run on the host machine (x86/x64).

## Building and Running

```bash
cd tests && mkdir build && cd build
cmake .. && make -j$(nproc)

ctest --output-on-failure         # Run all tests
./TrackerTests -g PressureSensorTest  # Specific test group
./TrackerTests -v                     # Verbose output
```

## Test Build Configuration

The test CMake defines all `ENABLE_*` flags to 1, ensuring all code paths are compiled and tested regardless of the target board.

## Mocks and Fakes

| Mock/Fake | Purpose |
|-----------|---------|
| mock_config_store | In-memory ConfigurationStore |
| fake_timer | Controllable timer for scheduling tests |
| fake_sensor | Programmable sensor returning preset values |
| fake_logger | In-memory logger capturing log entries |
| fake_battery_monitor | Configurable battery level/voltage |

## Writing Tests

```cpp
include "CppUTest/TestHarness.h"

TEST_GROUP(MySensorTest) {
    FakeSensor sensor;
    FakeLogger logger;
    MySensorService *service;

    void setup() { service = new MySensorService(sensor, &logger); }
    void teardown() { delete service; SensorManager::clear(); }
};

TEST(MySensorTest, BasicReading) {
    sensor.set_value(0, 1.013);
    // Exercise the service...
    DOUBLES_EQUAL(1.013, result, 0.001);
}
```

## DTE Handler Tests

When adding a parameter, update PARML and PARMR expected strings in `dte_handler_test.cpp`. Recalculate `#LEN` (hex byte count of payload between `;` and `\r`).

## Common Assertions

```cpp
CHECK(condition);
CHECK_EQUAL(expected, actual);
STRCMP_EQUAL(expected, actual);
DOUBLES_EQUAL(expected, actual, tolerance);
LONGS_EQUAL(expected, actual);
CHECK_THROWS(ExceptionType, expression);
```
