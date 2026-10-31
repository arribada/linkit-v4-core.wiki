This page covers how to program the two programmable targets on the LinkIt V4 board:

| Target | Connector | Probe | Methods |
|--------|-----------|-------|---------|
| **LinkIt Core** (nRF52840) | **J1** | TC2030 pogo-pin | J-Link (SWD) or DFU (BLE) |
| **SMD Module** (Argos/Kineis) | **J12** | TC2030 pogo-pin | J-Link (SWD) or DFU (SPI/UART) |

The SMD module is only present on boards built with `ARGOS_SMD=ON` (LinkIt V4 SMD, RSPB).

---

# 1 - Programming the LinkIt Core (nRF52840)

## 1.1 - Via J-Link Probe (J1)

Connect a J-Link debug probe to the **J1** TC2030 pogo-pin connector on the board.

### Merged Hex (Recommended for First Flash)

The merged hex contains **bootloader + SoftDevice + application** in a single file:

```bash
nrfjprog --recover
nrfjprog -f nrf52 --program <merged_hex_file> --sectorerase
nrfjprog -f nrf52 --reset
```

| Board | Build Dir | Merged Hex File |
|-------|-----------|-----------------|
| KIM | `build/LINKIT/` | `LinkIt_board_merged-*.hex` |
| SMD | `build/LINKIT_SMD/` | `LinkIt_board_merged-*.hex` |
| LoRa | `build/LINKIT_LORA/` | `LinkIt_board_merged-*.hex` |
| RSPB | `build/RSPB/` | `LinkIt_RSPB_board_merged-*.hex` |

All paths are relative to `ports/nrf52840/`.

> **Note:** The merged hex is only generated if the bootloader has been built first. See [Developer Quick Start - Build the Bootloader](02-‐-Developer-quick-start.md#4-build-the-bootloader-first-time-only).

### App-Only Flash (Development)

When the bootloader and SoftDevice are already on the device, flash only the application + settings for faster iteration. Use the `*_app_settings-*.hex` file (not the raw app hex), because the bootloader requires an updated settings page to validate the new application (ECDSA signature).

```bash
nrfjprog -f nrf52 --program <app_settings_hex_file> --sectorerase --verify --reset
```

> **Warning:** Flashing the raw `*_board-*.hex` (without settings) will cause the bootloader to reject the application — the device will stay in bootloader mode (yellow LED).

### Flash Without Bootloader (Debug)

For debugging without the bootloader (SoftDevice + application only):

```bash
nrfjprog --recover
nrfjprog -f nrf52 --program ports/nrf52840/drivers/nRF5_SDK_17.0.2/components/softdevice/s140/hex/s140_nrf52_7.2.0_softdevice.hex --sectorerase
nrfjprog -f nrf52 --program <app_hex_file> --sectorerase
nrfjprog -f nrf52 --reset
```

## 1.2 - Via DFU over BLE (No J-Link Required)

The firmware can be updated over Bluetooth using **pylinkit** (CLI) or the **LinkIt GUI tool**. The bootloader must already be on the device.

### Prerequisites

The device must be powered on and advertising via BLE. Scan for available devices first:

```bash
pylinkit --scan
```

This will list all nearby LinkIt devices with their BLE addresses (e.g., `xx:xx:xx:xx:xx:xx`).

### Using pylinkit (CLI)

```bash
pylinkit --device xx:xx:xx:xx:xx:xx --fw firmware.zip
```

The `.zip` DFU package is generated automatically by the build scripts:

| Board | DFU Package |
|-------|-------------|
| KIM | `build/LINKIT/LinkIt_board_dfu-*.zip` |
| SMD | `build/LINKIT_SMD/LinkIt_board_dfu-*.zip` |
| LoRa | `build/LINKIT_LORA/LinkIt_board_dfu-*.zip` |
| RSPB | `build/RSPB/LinkIt_RSPB_board_dfu-*.zip` |

> **Warning:** The firmware update takes several minutes. Do not reset the device or disconnect during the transfer. Ensure the battery is not critically low.

### Using the LinkIt GUI Tool

The graphical interface provides the same firmware update functionality with a visual progress indicator. Select the DFU package (`.zip`) and the target device from the GUI.

---

# 2 - Programming the SMD Module (Argos/Kineis)

The SMD satellite module has its own MCU and firmware. It can be updated independently from the LinkIt Core, either via the **J12** debug connector or via DFU over SPI/UART.

## 2.1 - Via J-Link Probe (J12)

Connect a J-Link debug probe to the **J12** TC2030 pogo-pin connector (dedicated to the SMD module).

**Important:** The SMD module must be powered on before flashing. The nRF52840 controls power to the satellite module, so the LinkIt Core must be running and the satellite power rail must be enabled.

Power on the satellite module first:

```bash
 Via pylinkit (BLE)
pylinkit --device xx:xx:xx:xx:xx:xx --pwron satellite

 Via DTE command (serial terminal)
$PWRON#001;3
```

Once the satellite power rail is active, flash the SMD firmware with the J-Link probe connected to J12:

```bash
 Flash SMD firmware via J12
# nrfjprog only supports Nordic chips: use an STM32 capable tool
# J-Link (device STM32WL55JC, SWD):
JLinkExe -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1 -CommanderScript flash_smd.jlink
#   flash_smd.jlink contains: r / loadfile <smd_firmware.hex> / r / g / exit
# or STM32CubeProgrammer (ST-LINK):
STM32_Programmer_CLI -c port=SWD -w <smd_firmware.hex> -v -rst
```

> **Note:** The J12 probe targets the SMD module's MCU, not the nRF52840. Make sure the correct J-Link target is selected.

> **Tip:** for bench flashing, build the nRF firmware with `SMD_FLASH_HOLD=ON` (test only, never ship): it powers the SMD, keeps the PA off on RSPB, releases SAT_RESET to high-Z, and parks the nRF so the board does not reset during SWD flashing.

## 2.2 - Via DFU (No J-Link Required)

The SMD firmware can also be updated through the LinkIt Core, which forwards the firmware to the SMD module over SPI or UART. This does not require a J-Link probe.

> ⚠️ **Do not cut the power during an SMD update.** The update erases the module's application before it writes the new one. With the SMD bootloader of every module flashed so far, a power cut, a reset or a battery swap between that erase and the end of the update leaves the STM32WL with nothing to boot: it starts on its ST ROM and answers on SPI neither as an application nor as a bootloader. Only an SWD flash (§2.1) brings it back (bench, 2026-10-30). Keep the device powered and within BLE range until the result arrives. SMD bootloader v3.0.0 (SMD firmware release `v3.11.0` of argos-smd-at-kineis-firmware, 2026-10-31, trampoline in page 0) removes this risk: after such a cut it starts in its bootloader, and sending the image again recovers the module, over SPI or UART (bench, 2026-10-31). It also follows the SPI update at 2 MHz. Earlier bootloaders report 1.0.0; v3.0.0 answers `BL_V3.0.0`, which the LinkIt logs at each update (`dfu_enter: Bootloader ready … BL_V3.0.0` on UART, `dfu_ping_bl` on SPI). A host reads that version only from inside the bootloader, so tools treat every module as an old one. Modules shipped before keep their bootloader until an SWD flash (§2.1).

**Which LinkIt firmware.** Use a firmware built after 2026-10-31. Among released ones, only v4.0.6 to v4.0.9 update the module (over SPI).
- UART: released firmwares speak a protocol the SMD bootloader does not; the update fails at entry (error 9), nothing erased.
- SPI: v4.1.0 to v4.2.0 run the update at 2 MHz, too fast for an SMD bootloader before v3.0.0 (a software-polled SPI slave); it fails in the middle of the writes, **after the erase** (3 attempts out of 3 on the bench). v4.0.6 to v4.0.9 ran the whole SMD link at 125 kHz, and their update worked; `37f5d397` (v4.1.0) moved the link to 2 MHz. Fixed firmwares run the whole SPI update at 125 kHz (3 out of 3) and keep 2 MHz for the application. On a LinkIt at 2 MHz, update the LinkIt first (its own BLE update works on every version), then the module.

**Which transport.** Two settings must agree: how the LinkIt firmware is built (`SMD_UART=ON` → UART, otherwise SPI) and the variant of the module's application, written in its build string (`…_Pa_Uart,…` or `…_Pa_Spi,…`). The application answers its own transport only: a SPI LinkIt never reaches a UART application (error 9, nothing erased). From v4.1.0 the LinkIt refuses the file id of the other transport (`3` UART, `4` SPI) before any byte is sent; v4.0.x takes both, over SPI. Sending an image of the other variant switches the module to that transport: then flash a LinkIt firmware built for it (bench, 2026-10-31, both ways).

**How long.** About 3 min 20 s over UART (9 600 baud) and 1 min over SPI (125 kHz) for a 75 KB image, after the BLE transfer (about 45 s).

**Which file.** Send the application image, `*_dfu.bin` (204 800 bytes at most, it starts at `0x08000000`). `*_full.bin` and `*.hex` also contain the bootloader: they are for SWD only.

**Image header.** pylinkit-v4 and the Device Config Tool send `[size:4B BE][CRC:4B BE][image]`, the CRC being **CRC-32/MPEG-2** (polynomial `0x04C11DB7`, initial value `0xFFFFFFFF`, no reflection, no final XOR; `0x0376E6E7` for `123456789`). The LinkIt does not check it: every firmware since v4.0.0 hands it to the SMD bootloader, which compares it at the end of the update. A zlib CRC (`binascii.crc32`) fails every update, after the erase. Do not pad the image: the bootloader pads the last double-word itself and computes its CRC over the bytes it received.

**After the update.** The LinkIt reports success once the bootloader has verified the image. Every firmware to date also reports success when the module's application then fails to answer: the version in the result is empty (expected after a variant switch). Check with `$SMDDFU#001;5`. Its version (`v1.0.0` on every SMD build to date) does not tell builds apart: the build string does, in the `FW` line of `$SMDTST` on UART (read-only there; on SPI, `SMDTST` transmits).

**If the update fails.** Keep the device powered and connected, and send the same image again right away: from v4.1.0, the LinkIt recognises a module left in its bootloader and starts over from the erase, without touching its supply. Until then, run no other SMD command (version, SPI test, credentials, test transmission): on the current firmware they power the module down when they finish, and that cut loses it. Do not disconnect either: back in operation, the LinkIt power-cycles the module at its next Argos session. Do not try to recover with `ENTER`/`EXIT` (see [SMDDFU](06-%E2%80%90-DTE-commands#smddfu----smd-satellite-dfu)).

**If no result arrives.** A 204 800-byte image takes about two and a half minutes to apply after the transfer. Wait without cutting the power or sending anything: a new transfer started while the LinkIt is still applying the previous one can break it.

### Using pylinkit (CLI)

The device must be powered on and discoverable via BLE (see `pylinkit --scan`).

```bash
# Transport taken from the image variant (_Uart / _Spi)
pylinkit --device xx:xx:xx:xx:xx:xx --smdfw <smd_firmware_dfu.bin>

# Switch the module to the other transport (then flash the matching LinkIt firmware)
pylinkit --device xx:xx:xx:xx:xx:xx --smdfw <other_variant_dfu.bin> --smdfw_mode spi --smdfw_switch_variant
```

pylinkit (from 2026-10-31) checks the image before sending it (size, stack and reset vector, as the bootloader does), refuses an image of the other variant unless `--smdfw_switch_variant` is given, shows the warnings and asks for confirmation (`--yes` to skip it), then waits for the result on both transports. If the LinkIt refuses the file, nothing reached the module.

### Using the Device Config Tool

The Device Config Tool (<https://devices.arribada.org>) updates the SMD firmware from its Firmware panel, over BLE only, with a progress indicator. Its UART support (`fileId=3`) is being added; until then it sends SPI (`fileId=4`), which a UART LinkIt refuses without touching the module.

### Using DTE Commands (Manual)

For manual control of the SMD DFU process via a serial terminal:

| Command | Description |
|---------|-------------|
| `$SMDDFU#001;5` | Check SMD firmware version |
| `$SMDDFU#001;0` | Enter DFU mode |
| `$SMDDFU#001;2` | Check DFU status |
| `$SMDDFU#001;4` | Get bootloader info |
| `$SMDDFU#001;1` | Exit DFU mode |

---

# 3 - Debug Output (Log)

The debug output is a **read-only log stream** (trace, warnings, errors). It is separate from the DTE command interface.

## Output Modes

The log output interface is configured via `DEBUG_OUTPUT_MODE` (DTE key: `DBP01`):

| Value | Mode | Interface | Default For |
|-------|------|-----------|-------------|
| 0 | UART | **J3** connector (UART 460800 baud, requires USB-to-UART adapter) | RSPB |
| 1 | USB_CDC | USB connector (virtual serial port) | LinkIt V4 (KIM, SMD, LoRa) |
| 2 | BLE_NUS | Bluetooth Low Energy Nordic UART Service | - |
| 3 | NONE | No debug output (**recommended for field deployment**) | **Release builds** (`CMAKE_BUILD_TYPE=Release` / `NDEBUG` defined) — every board |

> **Build-time default**: Release builds **force NONE** at startup regardless of board — USB CDC is not enumerated, UART debug TX stays idle, BLE NUS debug stream is empty (DTE responses still work). Debug builds keep their board-default (USB_CDC on LinkIt, UART on RSPB). See [Building § Release build behaviour](03-‐-Building.md#release-build-behaviour--debug-output-is-off-by-default).
>
> **Power note:** Mode NONE reduces idle power from ~1.9mA to ~10µA by not initializing any debug peripheral. The internal `system.log` (filesystem) continues recording all INFO/WARN/ERROR messages, retrievable via BLE in configuration mode.
>
> **Runtime override**: `PARMW,DBP01,<mode>` switches at runtime on a Release device too — useful for short diagnostic windows on a deployed unit (it persists in flash, so remember to revert before sealing).

## Connecting to Debug Log

**LinkIt V4** (KIM, SMD, LoRa) — USB CDC (default):

Connect the USB cable and open a serial terminal at **115200 baud, 8N1**:
```bash
minicom -D /dev/ttyACM0 -b 115200
 or
screen /dev/ttyACM0 115200
```

**RSPB** — UART via J3 connector:

The RSPB has no USB interface for debug. Connect a **USB-to-UART adapter** to the **J3** header, then use the same serial terminal commands on the adapter's port (e.g., `/dev/ttyUSB0`).

**BLE NUS** (all boards):

Set `DBP01=2` first, then use the nRF Connect app (iOS/Android) or any BLE terminal supporting the Nordic UART Service.

**pylinkit log viewer** (BLE):
```bash
pylinkit --device xx:xx:xx:xx:xx:xx --log
```

## Debug Levels

Set at **compile time** via `DEBUG_LEVEL` in CMake:

| Level | Output |
|-------|--------|
| 0 | Off |
| 1 | Errors only |
| 2 | Errors + Warnings |
| 3 | Errors + Warnings + Info |
| 4 | Errors + Warnings + Info + Trace |

```bash
cmake ... -DDEBUG_LEVEL=4 ...
```

---

# 4 - DTE Communication (Commands)

The DTE (Data Terminal Equipment) protocol is used for **device configuration and control** (read/write parameters, trigger actions, firmware updates). DTE commands are sent over **BLE** using pylinkit or the LinkIt GUI tool.

## Using pylinkit (CLI)

The device must be powered on and discoverable via BLE:

```bash
 Scan for devices
pylinkit --scan

 Read all parameters to a file
pylinkit --device xx:xx:xx:xx:xx:xx --parmr params.cfg

 Write parameters from a file
pylinkit --device xx:xx:xx:xx:xx:xx --parmw params.cfg

 Factory reset
pylinkit --device xx:xx:xx:xx:xx:xx --factw

 Software reset
pylinkit --device xx:xx:xx:xx:xx:xx --rstbw
```

## Using the LinkIt GUI Tool

The graphical interface provides the same DTE functionality: parameter read/write, device control, log viewing, and firmware updates.

## DTE Protocol Reference

DTE commands follow this format:

```
$COMMAND#LEN;ARGS\r
```

Example commands:

```
$PARML#000;            # List all parameter keys
$PARMR#000;            # Read all parameters
$PARMR#00B;GNP01,ARP01 # Read specific parameters
$PARMW#007;GNP01=1    # Write a parameter
$PWRON#001;3           # Power on satellite module
```

See [DTE Commands Reference](https://github.com/arribada/linkit-v4-core/wiki/06-%E2%80%90-DTE-commands) for the full protocol specification and command set.

---

# 5 - LED Modes

| Parameter | DTE Key | Description |
|-----------|---------|-------------|
| `LED_MODE` | `LDP01` | Internal RGB LED behavior |

> **Note:** `EXT_LED_MODE` (LDP02) is **deprecated** (slot reserved, hidden from DTE). The external LED was an Icoteq Horizon / Artic-R2 era feature not wired on LinkIt V4 or RSPB. See [Parameters § LED](09-‐-Parameters.md).

| Value | Mode | Behavior |
|-------|------|----------|
| 0 | OFF | LED disabled |
| 1 | HRS_24 | LED active for the first 24 hours after boot |
| 3 | ALWAYS | LED always active |

---

# 6 - Power Management

## LinkIt V4 (KIM, SMD, LoRa)

Boot by holding a magnet against the reed switch for ~3 seconds. The device enters deep sleep when idle and wakes on accelerometer activity or scheduled events.

## RSPB

The RSPB uses a **TPL5111 external timer** for ultra-low-power duty cycling (0 current draw between cycles).

| Parameter | DTE Key | Description |
|-----------|---------|-------------|
| `SHUTDOWN_TIMER` | `PWP01` | Max awake time per cycle in seconds (0 = no limit) |
| `BOOT_COUNTER` | `PWP02` | Current boot count (read-only) |
| `BOOT_COUNTER_MODULO` | `PWP03` | Run every Nth boot (min: 2) |
| `WAKEUP_PERIOD` | `PWP04` | TPL5111 wakeup interval in seconds (read-only, hardware) |

**Effective duty cycle** = `WAKEUP_PERIOD` x `BOOT_COUNTER_MODULO`. Default: 3600s x 2 = **2 hours**.

The device runs when `BOOT_COUNTER % BOOT_COUNTER_MODULO == 0`, and powers down immediately on other boots. Applying a magnet during a modulo-skip overrides the skip (useful for configuration access).

---

# 7 - Troubleshooting

## Device Not Responding

1. **Check power**: Reed switch engaged (LinkIt V4) or TPL5111 cycling (RSPB)?
2. **Check BLE**: `pylinkit --scan` — if the device does not appear, it may be in deep sleep or not powered
3. **Recover via J-Link**: `nrfjprog --recover` erases and unlocks the chip

## Flash Verification Fails

```bash
nrfjprog --recover
nrfjprog -f nrf52 --program <merged_hex_file> --sectorerase
nrfjprog -f nrf52 --reset
```

`--recover` erases the nRF internal flash, including UICR and the protection bits. It does not
touch the external IS25 flash: the configuration store (`config.dat`) and the logs survive it.

## DFU Not Working

- Ensure the bootloader is on the device (flash a merged hex first via J-Link)
- Check that the DFU package (`.zip`) matches the board variant
- Verify the device is discoverable: `pylinkit --scan`

## SMD Module Not Responding

- Ensure satellite power is on: `pylinkit --device xx:xx:xx:xx:xx:xx --pwron satellite` or `$PWRON#001;3`
- Run SMD SPI test: `pylinkit --device xx:xx:xx:xx:xx:xx --smdtst` or `$SMDTST#000;`
- Check SMD firmware version: `pylinkit --device xx:xx:xx:xx:xx:xx --smddfu version` or `$SMDDFU#001;5`

## No Debug Output

- Verify `DEBUG_LEVEL` > 0 at compile time
- Check `DBP01` matches your interface (1 = USB CDC for LinkIt V4, 0 = UART/J3 for RSPB)
- For RSPB: debug log is on the **J3** UART connector, not USB — requires a USB-to-UART adapter

---

# Next Steps

- [Board Variants](https://github.com/arribada/linkit-v4-core/wiki/05-%E2%80%90-Boards) — Hardware specs, parameters, and configuration per board
- [DTE Commands Reference](https://github.com/arribada/linkit-v4-core/wiki/06-%E2%80%90-DTE-commands) — Full protocol and command documentation
- [Architecture Overview](https://github.com/arribada/linkit-v4-core/wiki/07-%E2%80%90-Architecture) — Firmware design and service model
- [Underwater & Behavioral Modes](13-‐-Underwater-and-Behavioral-Modes.md) — UW detection, SWS algorithm, cooldown, HAULED