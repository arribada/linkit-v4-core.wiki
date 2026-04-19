# Environment Setup

Before building for the first time, run the setup script to install and configure all required tools:

```bash
./scripts/setup_environment.sh          # interactive
./scripts/setup_environment.sh --auto   # auto-install everything
```

This installs:
- **ARM GCC 10.3** (downloaded from ARM, not the apt version which has SDK compatibility issues)
- **Build tools** (make, cmake, ninja, crc32, xxd)
- **nrfutil** + nrf5sdk-tools plugin (for DFU package generation)
- **nRF Command Line Tools** (nrfjprog, mergehex, J-Link)

And generates `build_config.sh` in the project root with detected tool paths. All build scripts (`scripts/build_*.sh`) source this file automatically.

Alternatively, use the Docker image (all tools pre-installed):

```bash
docker build -t linkit-v4-build .
docker run --rm -v $(pwd):/workspace linkit-v4-build ./scripts/build_linkitv4_kim.sh
```

# Build Scripts

For convenience, each board variant has a dedicated build script:

| Script | Board | Comm Module | Build Dir |
|--------|-------|------------|-----------|
| `scripts/build_linkitv4_kim.sh` | LinkIt V4 | KIM | `build/LINKIT/` |
| `scripts/build_linkitv4_smd.sh` | LinkIt V4 | SMD | `build/LINKIT_SMD/` |
| `scripts/build_linkitv4_lora.sh` | LinkIt V4 | LoRa | `build/LINKIT_LORA/` |
| `scripts/build_rspb.sh` | RSPB | SMD | `build/RSPB/` |
| `scripts/build_unit_tests.sh` | - | - | `tests/build/` |
| **`scripts/build_with_bootloader.sh`** | **Any** | **Any** | **build/<target>/** |

## Build with Bootloader (merged hex for deployment)

The `build_with_bootloader.sh` script builds the application, the bootloader, and merges everything (app + bootloader + SoftDevice + nrfutil settings) into a single `.hex` file ready to flash.

```bash
# Build any target with bootloader
./scripts/build_with_bootloader.sh rspb              # RSPB Release
./scripts/build_with_bootloader.sh linkit-smd         # LinkIt V4 SMD Release
./scripts/build_with_bootloader.sh linkit-kim          # LinkIt V4 KIM Release
./scripts/build_with_bootloader.sh linkit-lora         # LinkIt V4 LoRa Release

# Options
./scripts/build_with_bootloader.sh rspb --clean       # Clean build first
./scripts/build_with_bootloader.sh rspb --debug       # Debug mode (DEBUG_LEVEL=4)
./scripts/build_with_bootloader.sh rspb --no-merge    # App only, skip bootloader
```

Output files (tagged with git version):
- `<target>-v4.0.3.hex` — Application only (no settings — do NOT flash directly)
- `<target>_app_settings-v4.0.3.hex` — **App + bootloader settings** (for app-only re-flash)
- `<target>_merged-v4.0.3.hex` — **App + Bootloader + SoftDevice + settings** (full flash)
- `<target>_dfu-v4.0.3.zip` — OTA DFU package

Flash commands:
```bash
# Full flash (first time or after recover):
nrfjprog --program <target>_merged-v4.0.3.hex --chiperase --verify --reset

# App-only re-flash (bootloader + softdevice already on device):
nrfjprog --program <target>_app_settings-v4.0.3.hex --sectorerase --verify --reset
```

> **Important:** Always use `*_app_settings` (not the raw `*_board`) for app-only flash. The bootloader uses ECDSA validation and requires the settings page to match the application. Flashing without settings causes yellow LED (bootloader stuck).

# Directory Structure

```
linkit-v4-core/
├── core/                    # Portable firmware code (no hardware dependencies)
│   ├── configuration/       # ConfigStore, calibration, filesystem
│   ├── hardware/            # Abstract sensor/timer interfaces
│   ├── logging/             # Logger, LogFormatter, messages
│   ├── protocol/            # DTE protocol, encoder/decoder, params
│   └── services/            # All service implementations
├── ports/
│   └── nrf52840/            # nRF52840 hardware implementation
│       ├── bsp/             # Board Support Packages
│       │   ├── linkitv4_v1.0/      # LinkIt V4 board definitions
│       │   └── rspbtracker_v1.0/  # RSPB board definitions
│       ├── core/hardware/   # Hardware drivers (I2C, SPI, GPIO, sensors)
│       └── CMakeLists.txt   # Main firmware build
├── tests/                   # Unit tests (CppUTest)
│   ├── src/                 # Test source files
│   └── CMakeLists.txt       # Test build
└── docs/                    # Configuration files (.cfg)
```

# CMake Configuration

The firmware is built from `ports/nrf52840/`:

```bash
cd ports/nrf52840
mkdir build && cd build
cmake [OPTIONS] ..
make -j$(nproc)
```

## Board Selection (`BOARD`)

| Value | Description | BSP Directory |
|-------|-------------|---------------|
| `LINKIT` (default) | LinkIt V4 v1.0 | `bsp/linkitv4_v1.0/` |
| `RSPB` | RSPB Tracker v1.0 | `bsp/rspbtracker_v1.0/` |

```bash
cmake -DBOARD=RSPB ..
```

## Sensor Enable Flags

These flags control conditional compilation via `#if ENABLE_*` guards throughout the codebase. When disabled, the corresponding ParamIDs, DTE keys, services, and drivers are excluded from the build.

| Flag | Default | Effect |
|------|---------|--------|
| `ENABLE_AXL_SENSOR` | 1 | BMA400 accelerometer (wakeup, activity) |
| `ENABLE_PRESSURE_SENSOR` | 0 | LPS28DFW pressure/temperature/altitude |
| `ENABLE_THERMISTOR_SENSOR` | 0 (LINKIT), 1 (RSPB) | NTC thermistor temperature |
| `ENABLE_PH_SENSOR` | 0 | OEM pH sensor |
| `ENABLE_SEA_TEMP_SENSOR` | 0 | RTD or TSYS01 sea temperature |
| `ENABLE_ALS_SENSOR` | 0 | LTR-303 ambient light sensor |
| `ENABLE_CDT_SENSOR` | 0 | Conductivity-Depth-Temperature |
| `ENABLE_CAM_SENSOR` | 0 | Camera trigger |
| `ENABLE_MORTALITY_SENSOR` | 0 (LINKIT), 1 (RSPB) | Bird mortality detection service |

```bash
cmake -DENABLE_PRESSURE_SENSOR=1 -DENABLE_SEA_TEMP_SENSOR=1 ..
```

## Other Build Options

| Variable | Default | Description |
|----------|---------|-------------|
| `ARGOS_SMD` | OFF | Enable SMD satellite module (A+ protocol) |
| `BATTERY_MONITOR_TYPE` | ANALOG (LINKIT), STC3117 (RSPB) | Battery monitor: ANALOG, FAKE, STC3117 |
| `GPS_FAKE_POSITION` | 0 | Simulate GPS fix at Saint-Paul, Reunion |
| `GNSS_HAS_BACKUP_BATTERY` | 0 | Enable GNSS fast path when V_BCKP coin cell is fitted. When set to 1, the M10Q skips full reconfiguration on power-on if BBR (battery-backed RAM) data is still valid, reducing TTFF by ~2-3s. The driver validates BBR integrity by testing the high baud rate — if the coin cell is dead, it falls back to full configuration automatically. |
| `EXT_GPIO5_DEVICE` | CAM | External GPIO5 device: CAM or BUZZER |
| `DEBUG_LEVEL` | 3 | Debug verbosity (0=off, 3=trace) |
| `CMAKE_BUILD_TYPE` | Debug | Debug or Release |

## RSPB-Specific Options

When `BOARD=RSPB`, these are automatically set:

| Variable | Value | Description |
|----------|-------|-------------|
| `EXTERNAL_WAKEUP` | 1 | TPL5111 periodic wakeup timer |
| `WAKEUP_PERIOD` | 6300 | Wakeup interval in seconds (1h45) |
| `ENABLE_THERMISTOR_SENSOR` | 1 | NTC thermistor enabled |
| `ENABLE_MORTALITY_SENSOR` | 1 | Bird mortality detection |
| `BATTERY_MONITOR_TYPE` | STC3117 | I2C fuel gauge |

## Satellite / Communication Module

| Option | Description |
|--------|-------------|
| `ARGOS_SMD=ON` | Use Arribada SMD satellite module (SPI by default, A+ protocol) |
| `ARGOS_SMD=ON` + `SMD_UART=ON` | Use Arribada SMD satellite module (AT/UART commands) |
| `LORA_RAK3172=ON` | Use RAK3172-SiP LoRa module (UART, LoRaWAN 1.0.3) |
| *(neither)* | Default: KIM2 module (CLS, UART, legacy Argos) |

Only one communication module can be active at a time. `ARGOS_SMD` and `LORA_RAK3172` are mutually exclusive.

### LoRa-Specific Compile Flags (only with `LORA_RAK3172=ON`)

| Option | Default | Description |
|--------|---------|-------------|
| `LORA_DCS_ENABLE=ON/OFF` | **ON** | Enforce LoRaWAN duty-cycle on the RAK3172 (EU868: 1 % / 0.1 % / 10 % per sub-band, per ETSI EN 300 220). When `ON`, the driver sends `AT+DCS=1` during configure; when `OFF`, sends `AT+DCS=0`. ⚠️ **Turning it OFF is legal only for RF bench testing in a shielded environment** — any production EU deployment must keep it ON. |
| `LORA_POWER_OFF_UNDERWATER=ON/OFF` | **OFF** | On every dive event, cut `SAT_PWR_EN` to 0 V → module at 0 µA instead of ~1.7 µA Stop2 standby. Saves ~14 mAh/year on a turtle spending 95 % of life submerged, at the cost of ~2 s full boot (configure + join if OTAA) on the next surfacing. Default OFF keeps the fast 10 ms wake needed for short surfacings (sea turtle, diving bird). Turn ON only when surfacing duration is reliably > 10 s. |

```bash
 Example: LoRa build with DCS ON, standby preserved during dives (default)
cmake -DBOARD=LINKIT -DLORA_RAK3172=ON ...

 Example: LoRa build with aggressive power-off during dives
cmake -DBOARD=LINKIT -DLORA_RAK3172=ON -DLORA_POWER_OFF_UNDERWATER=ON ...

 Example: LoRa build with DCS disabled (RF lab test only!)
cmake -DBOARD=LINKIT -DLORA_RAK3172=ON -DLORA_DCS_ENABLE=OFF ...
```

### SMD Transport: SPI vs AT/UART

The SMD module supports two transport layers, selected at **compile time**:

| | SPI (default) | AT/UART (`SMD_UART=ON`) |
|---|---|---|
| **Protocol** | Binary Protocol A+ (64-byte full-duplex frames) | Text-based AT commands (`AT+CMD=<params>\r\n`) |
| **Interface** | SPI Master (125kHz, Mode 0) | Async UART |
| **CMake flag** | Default (no extra flag needed) | `-DSMD_UART=ON` |
| **Compile define** | `SMD_SPI=1` | `SMD_UART=1` |

Both transports implement the same abstract `SmdSatCmd` interface (`ports/nrf52840/core/hardware/smd_sat/smd_sat_cmd.hpp`), so the rest of the firmware is transport-agnostic.

```bash
 SPI mode (default)
cmake -DBOARD=LINKIT -DARGOS_SMD=ON ...

 AT/UART mode
cmake -DBOARD=LINKIT -DARGOS_SMD=ON -DSMD_UART=ON ...
```

# Build Examples per Board

## LinkIt V4 with KIM (default)

```bash
mkdir -p ports/nrf52840/build/LINKIT && cd ports/nrf52840/build/LINKIT
cmake -DCMAKE_TOOLCHAIN_FILE=../../toolchain_arm_gcc_nrf52.cmake \
  -DBOARD=LINKIT -DENABLE_AXL_SENSOR=ON \
  -DCMAKE_BUILD_TYPE=Debug -DDEBUG_LEVEL=4 ../..
make -j$(nproc)
```

## LinkIt V4 with SMD

```bash
mkdir -p ports/nrf52840/build/LINKIT_SMD && cd ports/nrf52840/build/LINKIT_SMD
cmake -DCMAKE_TOOLCHAIN_FILE=../../toolchain_arm_gcc_nrf52.cmake \
  -DBOARD=LINKIT -DARGOS_SMD=ON -DENABLE_AXL_SENSOR=ON \
  -DCMAKE_BUILD_TYPE=Debug -DDEBUG_LEVEL=4 ../..
make -j$(nproc)
```

## LinkIt V4 with LoRa

```bash
mkdir -p ports/nrf52840/build/LINKIT_LORA && cd ports/nrf52840/build/LINKIT_LORA
cmake -DCMAKE_TOOLCHAIN_FILE=../../toolchain_arm_gcc_nrf52.cmake \
  -DBOARD=LINKIT -DLORA_RAK3172=ON -DENABLE_AXL_SENSOR=ON \
  -DCMAKE_BUILD_TYPE=Debug -DDEBUG_LEVEL=4 ../..
make -j$(nproc)
```

## RSPB with SMD

```bash
mkdir -p ports/nrf52840/build/RSPB && cd ports/nrf52840/build/RSPB
cmake -DCMAKE_TOOLCHAIN_FILE=../../toolchain_arm_gcc_nrf52.cmake \
  -DBOARD=RSPB -DARGOS_SMD=ON \
  -DENABLE_PRESSURE_SENSOR=ON -DENABLE_AXL_SENSOR=ON \
  -DCMAKE_BUILD_TYPE=Debug -DDEBUG_LEVEL=4 ../..
make -j$(nproc)
```

## Additional Examples

```bash
 LinkIt V4 with pressure sensor (KIM)
cmake ... -DENABLE_PRESSURE_SENSOR=1 ..

 LinkIt V4 with all sensors
cmake ... \
  -DENABLE_PRESSURE_SENSOR=1 \
  -DENABLE_SEA_TEMP_SENSOR=1 \
  -DENABLE_PH_SENSOR=1 \
  -DENABLE_ALS_SENSOR=1 \
  -DENABLE_CDT_SENSOR=1 ..

 Release build for production
cmake ... -DCMAKE_BUILD_TYPE=Release ..
```

For detailed board-specific documentation see [Board Variants](https://github.com/arribada/linkit-v4-core/wiki/05-%E2%80%90-Boards).

# Building Unit Tests

Tests are built separately with CppUTest:

```bash
cd tests
mkdir build && cd build
cmake ..
make -j$(nproc)

 Run all tests
ctest --output-on-failure

 Run specific test
./TrackerTests -g PressureSensorTest
```

The test build defines all `ENABLE_*` flags to 1 so all code paths are compiled and tested regardless of the target board configuration.

# Impact of ENABLE_* Flags on Code

The `ENABLE_*` flags have a cascading effect through the codebase:

1. **`core/protocol/base_types.hpp`** - ParamID enum members are `#if` guarded
2. **`core/protocol/dte_params.cpp`** - `param_map[]` entries use the flag as `is_implemented`
3. **`core/configuration/config_store.hpp`** - Default values are always present (slots reserved)
4. **`core/services/`** - Service classes are conditionally included
5. **`ports/nrf52840/`** - Hardware drivers are conditionally compiled

Slots in the ParamID enum and `config_store.hpp` defaults array are **always reserved** even when a sensor is disabled. This ensures stable parameter indexing across builds with different sensor configurations.
