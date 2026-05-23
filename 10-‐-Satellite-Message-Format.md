This page describes every message type transmitted by the tracker over Argos satellite and LoRaWAN, including the bit-level encoding and how to decode received payloads.

All packets are packed **MSB-first** (big endian) using variable-length bit fields. The firmware uses `PACK_BITS()` from `core/util/bitpack.hpp` to build packets sequentially.

---

# 1 - Argos Message Types

All packets use a **3-bit type header** as the first field (MSB). The receiver uses this header + packet size to identify the message type.

### Message Type IDs (3-bit header)

| Type ID | Binary | Name | Modulation | Max Bits | When Used |
|---------|--------|------|------------|----------|-----------|
| 0 | `000` | [GNSS Short](#11---short-packet-gnss-single-fix) | LDK | 96 | Single GPS fix + heading + altitude |
| 0 | `000` | [GNSS Long](#12---long-packet-gnss-multi-fix) | LDA2 | 192 | Multi-fix GPS pile (header `000` shared with Short, disambiguated by 24B vs 12B size) |
| 1 | `001` | [Sensor](#13---sensor-packet-gnss--sensors) | LDA2 | 192 | GPS + environmental sensors (LinkIt generic) |
| 2 | `010` | [Fastloc](#18---fastloc-packet-degraded-gnss) | LDA2 | 192 | Degraded GPS fix + quality metadata (`GNP45=1`) |
| 3 | `011` | [Doppler](#14---doppler-packet-no-gnss) | VLDA4 | 24 | No GPS, battery only |
| 4 | `100` | [RSPB Long](#15---rspb-long-packet) | LDA2 | 192 | RSPB: GPS + all sensors + AXL XYZ + mortality |
| 5 | `101` | [RSPB Short](#16---rspb-short-packet) | LDK | 122 | RSPB: GPS + compact sensors + mortality |
| 6 | `110` | [RSPB Doppler](#17---rspb-doppler-packet) | VLDA4 | 24 | RSPB: battery SOC + activity + mortality |
| 7 | `111` | [CloudLocate](#19---cloudlocate-packet-raw-gnss-measurements) | LDK/LDA2 | 128/192 | Raw GNSS measurement blob for cloud positioning (`GNP45=2`) |

**Modulation sizes:** VLDA4 = 24 bits (3 bytes), LDK = 128 bits (16 bytes), LDA2 = 192 bits (24 bytes).

When **adaptive modulation** (`ARP54=true`) is enabled, the firmware auto-selects the modulation based on packet type. Otherwise, LDA2 is used for all packets.

### Error correction & CRC

- **LDK and VLDA4** modulations: CRC8 and BCH FEC are added by the satellite module
  (SMD or KIM2). The firmware payload is the raw user data only.
- **LDA2** modulation: the satellite module does **not** add CRC on air. To detect
  corruption, the firmware embeds a **CRC8 in byte 23** (the last byte of every
  192-bit LDA2 frame). The CRC is computed by `CRC8::checksum` over bits 0..183
  (bytes 0..22) — the Argos-specific CRC8 with polynomial equivalent
  `0x1070 << 3` (= `0x8380`), init `0`, calculated bit-by-bit MSB-first.
  All five LDA2 message types below carry this byte-23 CRC: Long, Sensor, Fastloc,
  RSPB Long, and CloudLocate MEAS20. Receivers MUST verify CRC8 and discard
  invalid frames.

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

---

## 1.1 - Short Packet (GNSS Single Fix)

**Type ID: 0 (`000`). 96 bits / 12 bytes (LDK modulation).** Used when `ARGOS_DEPTH_PILE=1` or only one fix is available. Header `000` is shared with the Long Packet — receivers disambiguate by frame size (12 B LDK = Short, 24 B LDA2 = Long).

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|------------|-------|-------|----------|
| 0 | 3 | Header | `0b000` |
| 3 | 5 | Day | Day of month (1-31) |
| 8 | 5 | Hour | Hour (0-23) |
| 13 | 6 | Minute | Minute (0-59) |
| 19 | 21 | Latitude | See [GPS Encoding](#16---gps-coordinate-encoding) |
| 40 | 22 | Longitude | See [GPS Encoding](#16---gps-coordinate-encoding) |
| 62 | 7 | Speed | `(ground_speed_m_s * 3600) / 2000000` |
| 69 | 1 | Out-of-zone | 1 = device is outside geofence zone |
| 70 | 8 | Heading | `heading_degrees / 1.42` |
| 78 | 8 | Altitude | `altitude_mm / (1000 * 40)`. 255 = no 3D fix |
| 86 | 7 | Battery | `(voltage_mV - 2700) / 20` (0-127) |
| 93 | 1 | Low battery | 1 = battery below threshold |
| 94 | 2 | *(padding)* | Unused (zeros) |

**No valid GPS fix:** Latitude, longitude, and speed fields are filled with all 1s (`0x1FFFFF`, `0x3FFFFF`, `0x7F`).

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

---

## 1.2 - Long Packet (GNSS Multi-Fix)

**192 bits / 24 bytes (LDA2).** Used when `ARGOS_DEPTH_PILE > 1` and multiple fixes are available. Packs up to **3 GPS entries** per message.

> **Breaking change (firmware vNext):** previously 224 bits / 28 bytes with 4 GPS entries.
> The 4th entry was already silently truncated by the SMD module to fit the 24-byte LDA2
> frame, and the new firmware adds an 8-bit CRC at byte 23 + a 3-bit type header at bit 0
> — so GPS[3] is dropped outright and the packet is now exactly 24 bytes.

### Bit Layout

| Bit Offset | Width | Field | Notes |
|------------|-------|-------|-------|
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
| 184 | 8 | CRC8 | Argos LDA2 CRC8 over bits 0..183 (see top of page) |

**Header `000` is shared with Short Packet** — receivers disambiguate by frame size: 12B LDK = Short, 24B LDA2 = Long. The two never coexist on the same modulation.

GPS entries are stored **most recent first**. The time of GPS[N] = timestamp - (N * delta_time_loc).

### Decoding Example (Python)

```python
def decode_gnss_long_packet(data: bytes):
    """Decode a 24-byte GNSS Long packet (LDA2, 192 bits with CRC8 byte 23).
    Header 000 is shared with Short Packet — call only when frame size = 24B.
    """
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

    result = {
        'day': extract(5),
        'hour': extract(5),
        'minute': extract(6),
        'gps': [],
    }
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
            result['gps'].append(None)  # No fix in this slot
        else:
            result['gps'].append({'lat': decode_latitude(lat), 'lon': decode_longitude(lon)})
    return result
```

### Depth pile drainage

With the 3-fix limit, deeper piles need more transmissions to drain. With
`ARGOS_DEPTH_PILE = N`, the pile is split into `ceil(N/3)` slots; slots that
contain only one fix are emitted as **short packets (LDK 12 bytes)** instead
of long packets.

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
|------|----------|------|----------|
| 1 | 10 min | 9 | 12 hours |
| 2 | 15 min | 10 | 24 hours |
| 3 | 30 min | 11 | **1 min** |
| 4 | 1 hour | 12 | **2 min** |
| 5 | 2 hours | 13 | **5 min** |
| 6 | 3 hours | 14 | **20 min** |
| 7 | 4 hours | 15 | **45 min** |
| 8 | 6 hours | | |

Controlled by parameter `ARP11` (DLOC_ARG_NOM).

**Breaking change v4.0.5:** Codes 6-10 were re-mapped. Old: 6=6h, 7=12h, 8=24h. New: 6=3h, 7=4h, 8=6h, 9=12h, 10=24h. Codes 11-15 are new (short intervals for fast-fix scenarios). Devices with stored config using old codes 6-8 will have different intervals after firmware update.

---

## 1.3 - Sensor Packet (GNSS + Sensors)

**192 bits / 24 bytes (LDA2).** Combines one GPS fix with environmental sensor data. Used when any sensor has `ENABLE_TX_MODE != OFF`.

The frame is always emitted at full LDA2 size so that **CRC8 lands at byte 23**.
Useful sensor data fits in **184 bits** (`LDA2_DATA_BITS`), bytes 23 carries the
CRC. The adaptive LDK fallback for tiny sensor packets is therefore disabled —
sensor packets always go on LDA2.

### Base Fields (always present)

| Bit Offset | Width | Field | Encoding |
|------------|-------|-------|----------|
| 0 | 3 | Header | `0b001` (Type 1) — disambiguates Sensor from Long Packet |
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

**= 83 bits base + mask** (3-bit header + 75 bits payload + 5-bit sensor mask). Sensor fields below are appended starting at bit 83 in the order **ALS → PH → Pressure → SeaTemp → AXL**, only for the bits set in the mask.

The mask makes the packet **self-describing** — receivers no longer need an external sensor-config DB to decode sensor packets correctly.

### Sensor Fields (appended in order, only if sensor is enabled with TX mode)

| Sensor | Width | Pre-encoding | Decode Formula |
|--------|-------|-------------|----------------|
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
| Mortality confidence | 7 bits | Raw (0-100%) | `value` (%) |

**g_range** depends on `AXP08` (AXL_SENSOR_MEASUREMENT_RANGE): 0=2.0g, 1=4.0g, 2=8.0g, 3=16.0g.

### Board-Specific Variants

**RSPB (bird tracker):**
- Thermistor uses 14 bits (offset +40, scale x100) instead of sea temp's 21 bits
- Accelerometer: **activity only** (8 bits) — X/Y/Z axes and temp are dropped
- Mortality confidence appended (7 bits) if `ENABLE_MORTALITY_SENSOR`

**LinkIt V4 (marine):**
- Sea temperature uses 21 bits (offset +126, scale x1000) — wider range for ocean
- Accelerometer: full format = temp(14) + X(15) + Y(15) + Z(15) + activity(8) = **67 bits**
- No mortality field

### Size Examples

Sizes below include the **3-bit Type 1 header + 5-bit sensor mask** (83-bit base).
AXL temperature is included only when no other temperature source is in the packet
(see redundancy rule above).

| Configuration | Bits |
|---------------|------|
| GPS only | 83 |
| GPS + Pressure (Pressure carries its own temp) | 83 + 29 = 112 |
| GPS + Pressure + AXL (AXL temp dropped, redundant with Pressure) | 83 + 29 + 53 = 165 |
| GPS + AXL only (AXL temp kept, no other temp source) | 83 + 67 = 150 |
| GPS + ALS + pH + Pressure + Sea Temp | 83 + 17 + 14 + 29 + 21 = 164 |
| GPS + Pressure + Sea Temp + AXL (worst realistic combo, AXL activity truncated 8→6 bits) | 83 + 29 + 21 + 53 = 186 → activity truncated to fit 184 |
| GPS + ALS + pH + Pressure + Sea Temp + AXL (extreme combo, severe truncation) | 83 + 17 + 14 + 29 + 21 + 53 = 217 | **truncated to 184 — avoid this combo in deployments** |

### AXL temperature redundancy rule

When AXL is included in the packet, its die temperature (14 bits) is included only
if **no other temperature source is in the packet**:

- **Pressure present** → Pressure already carries its own temperature (14 bits at offset
  Pressure+15). AXL temp is dropped.
- **SeaTemp/Thermistor present** → temperature is provided by that 21-bit field.
  AXL temp is dropped.
- **Neither Pressure nor SeaTemp** → AXL temperature is the only temp source, kept.

This rule is encoded by the firmware *and* re-derived by the decoder from the sensor mask
— no extra bit needed in the mask. AXL field layout:

- AXL_full (67 bits): temp(14) + X(15) + Y(15) + Z(15) + activity(8)
- AXL_no_temp (53 bits): X(15) + Y(15) + Z(15) + activity(8)

If the total still exceeds **184 data bits**, the firmware truncates from AXL activity
LSBs (preserving XYZ as the primary AXL signal). The only realistic combo where this
happens is `Pressure + SeaTemp + AXL`, which truncates AXL activity from 8 to 6 bits
(range 0-63 instead of 0-255 — still usable).

CRC8 is then appended at byte 23. The receiver decodes data from bit 0 up to
the highest sensor offset enabled; bytes between the last data bit and byte 23
are zero-padded.

### RSPB Sensor Packet (Fixed Layout)

The RSPB bird tracker uses a **fixed sensor combination**: Pressure + Thermistor + AXL (compact) + Mortality. This produces a predictable 133-bit packet on every transmission.

#### Bit Layout

| Bit Offset | Width | Field | Encoding | Decode |
|------------|-------|-------|----------|--------|
| 0 | 3 | Header | `0b001` (Type 1) | |
| 3 | 5 | Day | Day of month (1-31) | |
| 8 | 5 | Hour | Hour (0-23) | |
| 13 | 6 | Minute | Minute (0-59) | |
| 19 | 21 | Latitude | See [GPS Encoding](#16---gps-coordinate-encoding) | |
| 40 | 22 | Longitude | See [GPS Encoding](#16---gps-coordinate-encoding) | |
| 62 | 7 | Speed | `(gSpeed_mm_s * 3600) / 2000000` | `raw * 2000000 / 3600` mm/s |
| 69 | 1 | Out-of-zone | 1 = outside geofence | |
| 70 | 7 | Battery voltage | `(mV - 2700) / 20` | `raw * 20 + 2700` mV |
| 77 | 1 | Low battery | 1 = below LB threshold | |
| **78** | **15** | **Pressure (hPa)** | `pressure_hPa * 1000` | `raw / 1000.0` hPa |
| **93** | **14** | **Pressure temp** | `(temp_C + 40) * 100` | `raw / 100.0 - 40.0` °C |
| **107** | **14** | **Body temperature** | `(temp_C + 40) * 100` | `raw / 100.0 - 40.0` °C |
| **121** | **8** | **AXL activity** | Raw (0-255) | `raw` |
| **129** | **7** | **Mortality confidence** | Raw (0-100) | `raw` % |

**Total: 136 bits / 17 bytes** — 48 bits free before the byte-23 CRC8.

#### Field Details

**Body temperature (thermistor):** NTC sensor measuring skin/body temperature. Live bird: ~38-42°C. Dead bird converges to ambient (~10-25°C). This is the primary mortality indicator — a reading below `MORTALITY_TEMP_THRESH` (default 25°C) scores 30 points toward mortality.

**AXL activity (compact):** BMA400 activity score (0-255). On RSPB, X/Y/Z axes and AXL die temperature are dropped (useless for bird tracking — only movement detection matters). At rest: ~0-5, walking: ~20-50, flying: ~100+. Below `MORTALITY_ACTIVITY_THRESH` (default 10) scores 40 points toward mortality.

**Mortality confidence:** EMA-smoothed confidence percentage (0-100%). Combines activity (40pts), temperature (30pts), and GPS stationarity (30pts). Values:
- 0-49%: ALIVE
- 50-79%: SUSPECTED
- 80-100% sustained over `MORTALITY_CONFIRM_DAYS` (default 3): CONFIRMED

**Pressure:** Barometric pressure from LPS28DFW. Used for altitude estimation and dive depth on marine models. On RSPB, primarily useful for altitude context.

#### Decoding Example (Python)

```python
def decode_rspb_sensor_packet(data: bytes):
    """Decode a 24-byte RSPB sensor packet (LDA2, 192 bits with CRC8 byte 23)."""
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

    # Type 1 header (3 bits = 0b001)
    result['header'] = extract(3)

    # Time
    result['day']    = extract(5)
    result['hour']   = extract(5)
    result['minute'] = extract(6)

    # GPS
    lat_raw = extract(21)
    lon_raw = extract(22)
    result['latitude']  = decode_latitude(lat_raw)
    result['longitude'] = decode_longitude(lon_raw)
    speed_raw = extract(7)
    result['speed_m_s'] = speed_raw * 2000000 / 3600 / 1000

    # Flags
    result['out_of_zone'] = bool(extract(1))

    # Battery
    result['battery_mV']  = extract(7) * 20 + 2700
    result['low_battery']  = bool(extract(1))

    # Pressure sensor
    result['pressure_hPa']    = extract(15) / 1000.0
    result['pressure_temp_C'] = extract(14) / 100.0 - 40.0

    # Body temperature (thermistor)
    result['body_temp_C'] = extract(14) / 100.0 - 40.0

    # Accelerometer (compact: activity only)
    result['activity'] = extract(8)

    # Mortality confidence
    result['mortality_pct'] = extract(7)

    # GPS validity check
    valid = not (lat_raw == 0x1FFFFF and lon_raw == 0x3FFFFF)
    result['gps_valid'] = valid
    if not valid:
        result['latitude'] = None
        result['longitude'] = None
        result['speed_m_s'] = None

    return result
```

#### Example Decoded Output

```
Input (hex):  0A 8C 3B 2E 91 A4 00 1C 0F 83 E8 1A 08 32 19 80 00
Output:
  day=5, hour=6, minute=12
  latitude=-48.8752, longitude=-123.3925
  speed_m_s=0.0
  battery_mV=3260, low_battery=False
  pressure_hPa=1013.250, pressure_temp_C=21.5
  body_temp_C=12.3        ← below 25°C threshold → hypothermic
  activity=2              ← below 10 threshold → immobile
  mortality_pct=87        ← SUSPECTED/CONFIRMED range
  gps_valid=True
```

---

### Decoding Example (Python) — Generic Sensor Packet

```python
def decode_sensor_packet(data: bytes, g_range: float = 2.0):
    """
    Decode a self-describing Argos sensor packet (LDA2, 24 bytes).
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
    # Type 1 header (3 bits = 0b001)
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
        # AXL temperature is included only if no other temperature source is present
        # (Pressure and SeaTemp both carry temp data, so AXL temp would be redundant).
        if not has_pressure and not has_seatemp:
            result['axl_temp_C'] = extract(14) / 100.0 - 40.0
        # XYZ + activity, with activity LSBs possibly truncated if budget exhausted.
        result['axl_x_g'] = extract(15) / 1000.0 - g_range
        result['axl_y_g'] = extract(15) / 1000.0 - g_range
        result['axl_z_g'] = extract(15) / 1000.0 - g_range
        # Read remaining bits up to bit 184 as activity (8 bits nominal, fewer if truncated).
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

---

## 1.4 - Doppler Packet (No GNSS)

**Type ID: 3 (`011`). 24 bits / 3 bytes (VLDA4).** Minimal packet with battery info only. The Argos satellite estimates position from the Doppler frequency shift of the received signal (~5-10 km accuracy).

Used in:
- **SURFACING_BURST** mode before GPS fix is acquired
- **DOPPLER** mode (`ARP01=4`)
- **Low battery** mode with `LB_GNSS_EN=0`

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|------------|-------|-------|----------|
| 0 | 8 | Last position index | Usually 0 |
| 8 | 7 | Battery voltage | `(voltage_mV - 2700) / 20` |
| 15 | 1 | Low battery | 1 = low battery |
| 16 | 8 | *(reserved)* | Zero-padded |

CRC8 is added by the SMD/KIM2 module on the air (VLDA4 framing) and stripped before the user payload reaches the decoder — the firmware payload itself has no CRC field.

---

## 1.8 - Fastloc Packet (Degraded GNSS)

**Type ID: 2 (`010`). 192 bits / 24 bytes (LDA2).** Sent when `GNP45=1` (GNSS_FASTLOC_MODE=DEGRADED_PVT) and the GPS obtained a 2D/3D fix that failed quality filters (hAcc or hDOP too high). Contains the same position data as a normal GPS packet plus quality metadata so the receiver can assess fix reliability.

### When is it sent?

- GNSS acquisition timeout expires (`GNP05` or `GNP09`)
- GPS obtained at least one 2D or 3D fix during the session
- That fix failed the hAcc filter (`GNP21`) or hDOP filter (`GNP03`)
- `GNP45 >= 1` (GNSS_FASTLOC_MODE = DEGRADED_PVT or CLOUDLOCATE)

If multiple degraded fixes were obtained, the one with the **lowest hAcc** (best accuracy) is selected.

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|------------|-------|-------|----------|
| 0 | 3 | Header | `0b010` (type 2) |
| 3 | 5 | Day | Day of month (1-31) |
| 8 | 5 | Hour | Hour (0-23) |
| 13 | 6 | Minute | Minute (0-59) |
| 19 | 21 | Latitude | See GPS Encoding |
| 40 | 22 | Longitude | See GPS Encoding |
| 62 | 7 | Speed | `(ground_speed_m_s * 3600) / 2000000` |
| 69 | 8 | Heading | `heading_degrees / 1.42` |
| 77 | 8 | Altitude | `altitude_mm / (1000 * 40)`. 255 = no 3D fix |
| 85 | 7 | Battery | `(voltage_mV - 2700) / 20` |
| 92 | 1 | Low battery | 1 = battery below threshold |
| **93** | **2** | **Fix type** | 0=none, 1=dead reckoning, 2=2D, 3=3D |
| **95** | **4** | **Num satellites** | 0-15 (capped) |
| **99** | **16** | **hAcc (m)** | Horizontal accuracy in meters (0-65535) |
| **115** | **16** | **vAcc (m)** | Vertical accuracy in meters (0-65535) |
| **131** | **8** | **pDOP x10** | Position DOP × 10 (0-25.5) |
| **139** | **8** | **hDOP x10** | Horizontal DOP × 10 (0-25.5) |
| **147** | **10** | **GPS on time (s)** | Seconds GPS was powered (0-1023) |
| 157 | 27 | *(reserved)* | Zero-filled for future use |
| **184** | **8** | **CRC8** | Argos LDA2 CRC8 over bits 0..183 (see top of page) |

**Total: 192 bits / 24 bytes** (157 useful + 27 reserved + 8 CRC)

### Decoding Example (Python)

```python
def decode_fastloc_packet(data: bytes):
    """Decode a 24-byte Argos fastloc packet (192 bits, LDA2 + CRC8 byte 23)."""
    if len(data) != 24 or not verify_lda2(data):
        return {'error': 'invalid LDA2 frame (size or CRC8)'}

    bits = int.from_bytes(data, 'big')
    total = 192

    def extract(offset, width):
        return (bits >> (total - offset - width)) & ((1 << width) - 1)

    header    = extract(0, 3)      # Should be 0b010
    day       = extract(3, 5)
    hour      = extract(8, 5)
    minute    = extract(13, 6)
    lat_raw   = extract(19, 21)
    lon_raw   = extract(40, 22)
    speed_r   = extract(62, 7)
    heading_r = extract(69, 8)
    alt_raw   = extract(77, 8)
    batt_raw  = extract(85, 7)
    low_batt  = extract(92, 1)
    fix_type  = extract(93, 2)
    num_sv    = extract(95, 4)
    hAcc_m    = extract(99, 16)
    vAcc_m    = extract(115, 16)
    pdop_x10  = extract(131, 8)
    hdop_x10  = extract(139, 8)
    ontime_s  = extract(147, 10)

    # Decode GPS coordinates
    if lat_raw & (1 << 20):
        lat = -((lat_raw & 0xFFFFF) / 10000.0)
    else:
        lat = lat_raw / 10000.0

    if lon_raw & (1 << 21):
        lon = -((lon_raw & 0x1FFFFF) / 10000.0)
    else:
        lon = lon_raw / 10000.0

    valid = not (lat_raw == 0x1FFFFF and lon_raw == 0x3FFFFF)

    return {
        'type': 'fastloc',
        'day': day, 'hour': hour, 'minute': minute,
        'latitude': lat if valid else None,
        'longitude': lon if valid else None,
        'speed_m_s': speed_r * 2000000 / 3600 / 1000,
        'heading_deg': heading_r * 1.42,
        'altitude_m': alt_raw * 40 if alt_raw != 255 else None,
        'battery_mV': batt_raw * 20 + 2700,
        'low_battery': bool(low_batt),
        'fix_type': fix_type,           # 2=2D, 3=3D
        'num_satellites': num_sv,
        'hAcc_m': hAcc_m,              # Horizontal accuracy (meters)
        'vAcc_m': vAcc_m,              # Vertical accuracy (meters)
        'pDOP': pdop_x10 / 10.0,
        'hDOP': hdop_x10 / 10.0,
        'gps_on_time_s': ontime_s,
        'valid': valid,
        'degraded': True,              # Always true for fastloc
    }
```

### Distinguishing from other packets

The receiver identifies a Fastloc packet by:
1. **Header = `010`** (3-bit type field)
2. **Packet size = 192 bits** (LDA2 modulation)

This is different from the Sensor packet (header `001`) and Short packet (header `000`).

---

## 1.5 - RSPB Long Packet (Bird Tracker)

**Type ID: 4 (`100`). 192 bits / 24 bytes (LDA2).** 181 useful data bits, 3 reserved bits, then CRC8 at byte 23. RSPB-dedicated format with GPS, full pressure (value + temp), body temperature, accelerometer X/Y/Z + activity, and mortality confidence. Used when `RSP01 = 0` (RSPB_LONG).

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|------------|-------|-------|----------|
| 0 | 3 | Header | `0b100` (type 4) |
| 3 | 5 | Day | Day of month (1-31) |
| 8 | 5 | Hour | Hour (0-23) |
| 13 | 6 | Minute | Minute (0-59) |
| 19 | 21 | Latitude | See [GPS Encoding](#18---gps-coordinate-encoding) |
| 40 | 22 | Longitude | See [GPS Encoding](#18---gps-coordinate-encoding) |
| 62 | 7 | Speed | `(ground_speed_m_s * 3600) / 2000000` |
| 69 | 1 | Out-of-zone | 1 = device is outside geofence zone |
| 70 | 7 | Battery voltage | `(voltage_mV - 2700) / 20` |
| 77 | 1 | Low battery | 1 = battery below threshold |
| 78 | 15 | Pressure | `pressure_hPa * 1000` → `value / 1000.0` hPa |
| 93 | 14 | Pressure temp | `(temp_C + 40) * 100` → `value / 100.0 - 40.0` °C |
| 107 | 14 | Body temp (thermistor) | `(temp_C + 40) * 100` → `value / 100.0 - 40.0` °C |
| 121 | 15 | AXL X | `(accel_g + g_range) * 1000` → `value / 1000.0 - g_range` g |
| 136 | 15 | AXL Y | `(accel_g + g_range) * 1000` → `value / 1000.0 - g_range` g |
| 151 | 15 | AXL Z | `(accel_g + g_range) * 1000` → `value / 1000.0 - g_range` g |
| 166 | 8 | AXL activity | Raw 0-255 |
| 174 | 7 | Mortality confidence | Raw 0-100 (%) |
| 181 | 3 | *(reserved)* | Zero-padded |
| **184** | **8** | **CRC8** | Argos LDA2 CRC8 over bits 0..183 (see top of page) |

**Total: 192 bits / 24 bytes** (181 useful + 3 reserved + 8 CRC)

---

## 1.6 - RSPB Short Packet (Bird Tracker, Compact)

**Type ID: 5 (`101`). 122 bits / 16 bytes (LDK).** Same as RSPB Long but **without pressure temperature** (14 bits saved). Used when `RSP01 = 1` (RSPB_SHORT).

### Bit Layout

| Bit Offset | Width | Field | Encoding |
|------------|-------|-------|----------|
| 0 | 3 | Header | `0b101` (type 5) |
| 3 | 5 | Day | Day of month (1-31) |
| 8 | 5 | Hour | Hour (0-23) |
| 13 | 6 | Minute | Minute (0-59) |
| 19 | 21 | Latitude | See [GPS Encoding](#18---gps-coordinate-encoding) |
| 40 | 22 | Longitude | See [GPS Encoding](#18---gps-coordinate-encoding) |
| 62 | 7 | Speed | `(ground_speed_m_s * 3600) / 2000000` |
| 69 | 1 | Out-of-zone | 1 = device is outside geofence |
| 70 | 7 | Battery voltage | `(voltage_mV - 2700) / 20` |
| 77 | 1 | Low battery | 1 = battery below threshold |
| 78 | 15 | Pressure | `pressure_hPa * 1000` → `value / 1000.0` hPa (**no temperature**) |
| 93 | 14 | Body temp (thermistor) | `(temp_C + 40) * 100` → `value / 100.0 - 40.0` °C |
| 107 | 8 | AXL activity | Raw 0-255 |
| 115 | 7 | Mortality confidence | Raw 0-100 (%) |

**Total: 122 bits.** Fits in LDK (128 bits max) with 6 bits spare.

### Decoding Example (Python)

```python
def decode_rspb_packet(data: bytes, is_short: bool = False):
    """Decode an RSPB Long (type 4, LDA2 24B + CRC) or Short (type 5, LDK 16B) packet."""
    if not is_short:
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
    header = extract(3)  # 0b100 (long) or 0b101 (short)
    result['type'] = 'RSPB_SHORT' if (header == 0b101) else 'RSPB_LONG'
    result['day']       = extract(5)
    result['hour']      = extract(5)
    result['minute']    = extract(6)

    lat_raw = extract(21)
    lon_raw = extract(22)
    result['latitude']  = -(lat_raw & 0xFFFFF) / 10000.0 if (lat_raw & (1 << 20)) else lat_raw / 10000.0
    result['longitude'] = -(lon_raw & 0x1FFFFF) / 10000.0 if (lon_raw & (1 << 21)) else lon_raw / 10000.0
    result['speed_m_s'] = extract(7) * 2000000 / 3600 / 1000
    result['out_of_zone'] = bool(extract(1))
    result['battery_mV'] = extract(7) * 20 + 2700
    result['low_battery'] = bool(extract(1))
    result['pressure_hPa'] = extract(15) / 1000.0

    if not is_short:
        result['pressure_temp_C'] = extract(14) / 100.0 - 40.0

    result['body_temp_C']  = extract(14) / 100.0 - 40.0

    if not is_short:
        # RSPB Long includes X/Y/Z axes (15 bits each, g_range default = 16g)
        g_range = 16.0
        result['axl_x_g'] = extract(15) / 1000.0 - g_range
        result['axl_y_g'] = extract(15) / 1000.0 - g_range
        result['axl_z_g'] = extract(15) / 1000.0 - g_range

    result['axl_activity']  = extract(8)
    result['mortality_pct'] = extract(7)

    return result
```

---

## 1.7 - RSPB Doppler Packet

**Type ID: 6 (`110`). 24 bits / 3 bytes (VLDA4).** RSPB-specific Doppler packet with bird status data. Used when mortality detection is enabled and no GPS fix is available (low battery mode, Doppler-only mode).

Contains enough information to know: is the battery OK, is the bird moving, is it likely dead — even without GPS position.

### Bit Layout

| Bit Offset | Width | Field | Encoding | Decode |
|------------|-------|-------|----------|--------|
| 0 | 3 | Header | `0b110` (type 6) | RSPB Doppler |
| 3 | 7 | Battery SOC | Raw percentage (0-100) | `raw` % |
| 10 | 7 | Activity | `activity_score / 2` (0-127) | `raw * 2` (0-254) |
| 17 | 7 | Mortality confidence | Raw percentage (0-100) | `raw` % |

**Total: 24 bits.** Fills VLDA4 exactly.

**vs Standard Doppler (Type 3):** Standard sends battery voltage (7b) + low battery flag (1b) + 8 bits unused. RSPB Doppler replaces this with SOC% + activity + mortality — complete bird status in 3 bytes.

**When used:**
- RSPB Low Battery mode (`LB_GNSS_EN=0`)
- RSPB Doppler-only mode (`ARGOS_MODE=DOPPLER`)
- RSPB Surfacing Burst before GPS fix (if applicable)

**Mortality without GPS:** In low battery mode, the mortality algorithm runs with activity + temperature only (no GPS stationarity). Confidence can reach ~70% max without GPS data. See [Mortality Detection](12-RSPB-Mortality-Tracker.md#mortality-detection) for scoring details.

### Decoding Example (Python)

```python
def decode_rspb_doppler(data: bytes):
    bits = int.from_bytes(data, 'big')
    header     = (bits >> 21) & 0x07   # Should be 0b110 (6)
    battery    = (bits >> 14) & 0x7F   # SOC 0-100%
    activity   = (bits >> 7)  & 0x7F   # 0-127, multiply by 2 for 0-254
    mortality  = bits & 0x7F           # 0-100%
    return {
        'type': header,
        'battery_soc_pct': battery,
        'activity': activity * 2,
        'mortality_pct': mortality,
    }
```

---

## 1.8 - Certification Packet

Custom payload for Argos TX power and frequency certification. Not used in production. Controlled by `CTP01-CTP04` parameters.

---

---

## 1.9 - GPS Coordinate Encoding

Both Argos and LoRa use the same coordinate encoding:

**Latitude (21 bits):**
- Positive (North): `encoded = latitude * 10000`
- Negative (South): `encoded = (|latitude| * 10000) | (1 << 20)`
- Resolution: 0.0001° (~11.1 meters)

**Longitude (22 bits):**
- Positive (East): `encoded = longitude * 10000`
- Negative (West): `encoded = (|longitude| * 10000) | (1 << 21)`
- Resolution: 0.0001° (~11.1 meters at equator)

**Decode:**
```
if (bit 20 set for lat / bit 21 set for lon):
    value = -(raw & mask) / 10000.0
else:
    value = raw / 10000.0
```

---

## 1.10 - Common Field Encodings

| Field | Bits | Encode | Decode | Unit | Range |
|-------|------|--------|--------|------|-------|
| Battery voltage | 7 | `(mV - 2700) / 20` | `raw * 20 + 2700` | mV | 2700-5240 |
| Speed | 7 | `(m/s * 3600) / 2000000` | `raw * 2000000 / 3600` | mm/s | 0-127 units |
| Heading | 8 | `degrees / 1.42` | `raw * 1.42` | degrees | 0-360 |
| Altitude | 8 | `mm / (1000 * 40)` | `raw * 40` | meters | 0-10160m, 255=invalid |
| Latitude | 21 | See above | See above | degrees | ±90 |
| Longitude | 22 | See above | See above | degrees | ±180 |

---

## 1.9 - CloudLocate Packet (Raw GNSS Measurements)

**Type ID: 7 (`111`). Variable size (128 or 192 bits).** Sent when `GNP45=2` (GNSS_FASTLOC_MODE=CLOUDLOCATE). Instead of computing a position on-device, the tracker captures a raw GNSS measurement snapshot from the u-blox M10 and transmits it as an opaque blob. The u-blox CloudLocate cloud service resolves the position server-side.

### Parameters

| DTE Code | Name | Values | Description |
|----------|------|--------|-------------|
| GNP45 | GNSS_FASTLOC_MODE | 0=OFF, 1=DEGRADED_PVT, **2=CLOUDLOCATE** | Fastloc strategy |
| GNP46 | GNSS_CLOUDLOCATE_FORMAT | **0=MEASC12**, 1=MEAS20, 2=MEAS50 | Raw measurement format |
| GNP31 | GNSS_TOKEN | string | u-blox CloudLocate API authentication token |

### Format Constraints

| Format | Size | Argos VLDA4 | Argos LDK | Argos LDA2 | LoRa |
|--------|------|-------------|-----------|------------|------|
| MEASC12 | 12B | No | **Yes** | **Yes** | **Yes** |
| MEAS20 | 20B | No | No | **Yes** | **Yes** |
| MEAS50 | 50B | No | No | No | **Yes** (LoRa only) |

- **MEASC12** (12 bytes): Most compact. Requires a position hint (last known location) for the CloudLocate API. Compatible with sensor messages on Argos (93 bits remaining).
- **MEAS20** (20 bytes): Autonomous (no position hint needed). Dedicated packet, no sensor data on Argos.
- **MEAS50** (50 bytes): LoRa only. Highest accuracy. Automatically falls back to MEAS20 on Argos.

### Bit Layout — MEASC12 Format (LDK, 128 bits)

| Bit Offset | Width | Field | Notes |
|------------|-------|-------|-------|
| 0 | 3 | Header | `0b111` (type 7 = CloudLocate) |
| 3 | 2 | Format | `00` = MEASC12 |
| 5 | 96 | MEASC12 blob | 12 bytes opaque u-blox data |
| 101 | 7 | Battery | `(voltage_mV - 2700) / 20` |
| 108 | 1 | Low battery | 1 = below threshold |
| 109 | 19 | *(reserved)* | Zero-filled |

**Total: 128 bits / 16 bytes (LDK modulation)**

### Bit Layout — MEAS20 Format (LDA2, 192 bits)

| Bit Offset | Width | Field | Notes |
|------------|-------|-------|-------|
| 0 | 3 | Header | `0b111` (type 7 = CloudLocate) |
| 3 | 2 | Format | `01` = MEAS20 |
| 5 | 160 | MEAS20 blob | 20 bytes opaque u-blox data |
| 165 | 7 | Battery | `(voltage_mV - 2700) / 20` |
| 172 | 1 | Low battery | 1 = below threshold |
| 173 | 11 | *(reserved)* | Zero-filled |
| **184** | **8** | **CRC8** | Argos LDA2 CRC8 over bits 0..183 (see top of page) |

**Total: 192 bits / 24 bytes (LDA2 modulation)**

The MEASC12 variant (LDK, 128 bits) does **not** carry a firmware CRC — the SMD/KIM2 module adds its own.

### Decoding Example (Python)

```python
import base64

def decode_cloudlocate_packet(data: bytes):
    """Decode an Argos CloudLocate packet.
    MEASC12 (LDK) = 16 bytes, no firmware CRC.
    MEAS20  (LDA2) = 24 bytes, CRC8 at byte 23.
    """
    bits = int.from_bytes(data, 'big')
    total = len(data) * 8

    def extract(offset, width):
        return (bits >> (total - offset - width)) & ((1 << width) - 1)

    header    = extract(0, 3)   # Should be 0b111
    format_id = extract(3, 2)   # 0=MEASC12, 1=MEAS20

    if format_id == 0:
        blob_bytes = 12
    elif format_id == 1:
        blob_bytes = 20
        if len(data) != 24 or not verify_lda2(data):
            return {'error': 'invalid LDA2 frame (size or CRC8)'}
    else:
        raise ValueError(f"Unknown CloudLocate format: {format_id}")

    # Extract blob as bytes
    blob_start_bit = 5
    blob = bytearray()
    for i in range(blob_bytes):
        blob.append(extract(blob_start_bit + i * 8, 8))

    batt_offset = blob_start_bit + blob_bytes * 8
    batt_raw  = extract(batt_offset, 7)
    low_batt  = extract(batt_offset + 7, 1)

    return {
        'type': 'cloudlocate',
        'format': ['MEASC12', 'MEAS20', 'MEAS50'][format_id],
        'blob_base64': base64.b64encode(bytes(blob)).decode(),
        'blob_hex': blob.hex(),
        'battery_mV': batt_raw * 20 + 2700,
        'low_battery': bool(low_batt),
    }
```

### Cloud Resolution

The raw blob must be sent to the u-blox CloudLocate API for position resolution:

```
POST https://locationapi.services.u-blox.com/v1/unipos/s2s/location/get
Authorization: Bearer <GNP31 token>
Content-Type: application/json

{
    "GNSSMeasurements": "<base64-encoded blob>",
    "DateTime": "<ISO8601 timestamp of satellite reception>"
}
```

For MEASC12 format, also provide the approximate position (last known location):
```json
{
    "GNSSMeasurements": "<base64>",
    "DateTime": "<ISO8601>",
    "ApproximateLocation": { "Lat": 48.12, "Lon": -1.45 }
}
```

The API returns: `{"Location": {"Lat": 48.123, "Lon": -1.456, "Unc68": 50.0}}`

### Sensor Data Compatibility

| Format | Sensor data in Argos packet? | Sensor data in LoRa packet? |
|--------|-----------------------------|-----------------------------|
| MEASC12 | **Yes** (93 bits available) | **Yes** |
| MEAS20 | No (29 bits — battery only) | **Yes** |
| MEAS50 | N/A (Argos incompatible) | **Yes** |

When sensor data is not available in the packet, a `DEBUG_WARN` is emitted at boot.

---

# 2 - LoRa Message Types

LoRa packets are sent via LoRaWAN AT+SEND on a **single configurable FPort** (`LORA_FPORT`, default=2). The backend decoder routes by the packet-type field inside the payload.

All LoRa packets (except CloudLocate) share a **14-bit common header**:

| Bit Offset | Width | Field | Values |
|------------|-------|-------|--------|
| 0 | 3 | Packet type | `000`=GPS Single, `001`=GPS Multi, `010`=Sensor, `011`=Status, `100`=CloudLocate |
| 3 | 4 | Flags | bit3=out_of_zone, bit2=low_battery, bit1=valid, bit0=fastloc |
| 7 | 7 | Battery voltage | `(mV - 2700) / 20` (0-127 → 2700-5240 mV) |

## 2.1 - GPS Single (`0b000`)

Single GPS fix with full metadata.

| Bit Offset | Width | Field |
|------------|-------|-------|
| 0 | 14 | Header (type=000 + flags + voltage) |
| 14 | 4 | GPS count (=1) |
| 18 | 4 | Delta-time-loc code |
| 22 | 5 | Day |
| 27 | 5 | Hour |
| 32 | 6 | Minute |
| 38 | 21 | Latitude |
| 59 | 22 | Longitude |
| 81 | 7 | Speed |
| 88 | 8 | Heading |
| 96 | 8 | Altitude (255=invalid) |
| 104 | 4 | Num satellites (0-15) |

**Total: 108 bits (14 bytes)**

## 2.2 - GPS Multi v2 (`0b001`)

> **⚠️ Breaking change vs v1** : the previous layout used a single 4-bit
> `delta_time_loc` field derived from the GPS acquisition period (`DLOC_ARG_NOM`)
> and ordered entries oldest-first. v2 emits **newest-first** with a per-entry
> 16-bit minutes-back delta, which fixes timestamp reconstruction for irregular
> surfacing patterns (turtles). Server decoders must be updated before flashing
> firmware that emits this format.

Multiple GPS entries, **most recent first**. The first entry is a full record
(86 bits with absolute timestamp). Each subsequent entry adds 66 bits: lat + lon
+ speed + a 16-bit `DELTA_T_MIN` field giving how many minutes earlier that fix
occurred relative to the previous entry.

| Bit Offset | Width | Field |
|------------|-------|-------|
| 0 | 14 | Header (type=001 + flags + voltage) |
| 14 | 4 | GPS count (N, 1-15) |
| 18 | 86 | GPS[0] — newest, full entry (day/hour/min/lat/lon/speed/heading/alt/numSV) |
| 104 | 66 | GPS[1] — older delta (lat/lon/speed/**DELTA_T_MIN**) |
| 170 | 66 | GPS[2] — older delta |
| ... | 66 | GPS[N-1] — oldest delta |

**Size: 104 + (N-1) × 66 bits.** N is hard-capped to 15 (4-bit counter).
Entries are auto-trimmed to fit the current DR max payload — see § 2.6.

### Reconstructing timestamps (decoder)

```
t(0) = absolute timestamp from full entry (day/hour/min, current month/year inferred)
t(i) = t(i-1) − DELTA_T_MIN(i) × 60      for i = 1..N-1
```

### Edge cases

- `DELTA_T_MIN = 0` — two fixes within the same minute (rounded down).
- `DELTA_T_MIN = 0xFFFF` — sentinel meaning "≥ ~45 days" (clamp). Improbable in
  nominal turtle missions; flag as a data-quality warning if seen.
- Invalid (no-fix) entry — `LAT = 0x1FFFFF`, `LON = 0x3FFFFF`, `SPEED = 0x7F`.
  The 16-bit `DELTA_T_MIN` remains valid.
- `count = 1` — packet is just header + count + full entry (104 bits = 13 bytes).

## 2.3 - Sensor (`0b010`)

GPS + environmental sensors with a **presence bitmask** indicating which sensors are included. When the `fastloc` flag (bit 0 of the header flags) is set, a 60-bit fastloc-quality block is appended right after the GPS entry.

| Bit Offset | Width | Field |
|------------|-------|-------|
| 0 | 14 | Header (type=010 + flags + voltage) |
| 14 | 6 | Sensor mask (6 bits, see below) |
| 20 | 86 | GPS entry (mandatory when sensor packet is sent) |
| 106 | 60 | Fastloc quality block (only if flags.fastloc == 1) |
| ... | var | Sensor fields (in mask order) |

**Sensor mask bits:**

| Bit | Sensor | Field Width |
|-----|--------|-------------|
| 5 | GPS | 86 bits (always present → mask bit 5 is always set in practice) |
| 4 | ALS | 17 bits |
| 3 | pH | 14 bits |
| 2 | Pressure | 29 bits (15 pressure + 14 temp) |
| 1 | Sea temp / Thermistor | 14 bits (slot is shared — the two sensors are mutually exclusive at build) |
| 0 | Accelerometer | 67 bits (temp 14 + X/Y/Z 3×15 + activity 8) |

> **Difference vs Argos sensor packet (§ 1.3)** : LoRa always emits AXL with its
> die temperature (67 bits) because the EU868 payload budget is large enough.
> Argos drops AXL temp when another temperature source is present (Pressure or
> SeaTemp) to save 14 bits in the 184-bit LDA2 budget. The two protocols
> therefore expose AXL slightly differently — decoders MUST follow the rule
> appropriate to the radio they're decoding.

**Fastloc quality block (60 bits):**

| Bit Offset (local) | Width | Field |
|-----|-----|-------|
| 0 | 2 | fixType |
| 2 | 16 | hAcc (m, capped 65535) |
| 18 | 16 | vAcc (m, capped 65535) |
| 34 | 8 | pDOP × 10 (capped 255) |
| 42 | 8 | hDOP × 10 (capped 255) |
| 50 | 10 | onTime (seconds, capped 1023) |

**Size examples:**
- Minimum (GPS only): 14 + 6 + 86 = 106 bits ≈ **14 B**
- GPS + AXL: + 67 = 173 bits ≈ **22 B**
- GPS + fastloc: + 60 = 166 bits ≈ **21 B**
- All sensors + fastloc: 14 + 6 + 86 + 60 + 17 + 14 + 29 + 14 + 67 = 307 bits ≈ **39 B**

## 2.4 - Status (`0b011`)

Minimal heartbeat packet — header only (14 bits / 2 bytes). Sent at the start of a surfacing burst before GPS fix or when no other data is available.

| Bit Offset | Width | Field |
|------------|-------|-------|
| 0 | 3 | Type = `0b011` |
| 3 | 4 | Flags |
| 7 | 7 | Battery voltage |

**Total: 14 bits (2 bytes).**

## 2.5 - CloudLocate (`0b100`)

Raw GNSS measurement snapshot for cloud-based positioning. Sent when `GNP45=CLOUDLOCATE`. Uses a dedicated header (format field replaces part of the flags field).

| Bit Offset | Width | Field | Notes |
|------------|-------|-------|-------|
| 0 | 3 | Packet type | `0b100` = CloudLocate |
| 3 | 2 | Format | `00`=MEASC12, `01`=MEAS20, `10`=MEAS50 |
| 5 | 4 | Flags | bit2=low_battery (others reserved) |
| 9 | 7 | Battery voltage | `(mV - 2700) / 20` |
| 16 | N×8 | Blob | 12, 20 or 50 bytes of opaque u-blox data |

**Sizes:**

| Format | Blob | Total bits | Total bytes |
|---|---|---|---|
| MEASC12 | 12 B | 16 + 96 = 112 | **14 B** |
| MEAS20 | 20 B | 16 + 160 = 176 | **22 B** |
| MEAS50 | 50 B | 16 + 400 = 416 | **52 B** |

MEAS50 (52 B) **exceeds the EU868 DR0-2 max payload (51 B)**. The driver auto-bumps `LORA_DR` to ≥ 3 at boot when CloudLocate format is MEAS50, so the packet is always emitted. See § 2.6.

The blob is opaque and must be forwarded to the u-blox CloudLocate API for position resolution (same as Argos, see [section 1.9](#19---cloudlocate-packet-raw-gnss-measurements)).

## 2.6 - LoRa Data Rate vs Packet Size, Range & Time-on-Air

### Tableau complet EU868 — radio + capacité packet

| DR | SF / BW | Sensibilité RX | Max payload PHY | Payload app *(après MAC -13 B)* | **Portée LoS marine** | ToA status (2 B) | ToA max payload | Off-time 1 % DC après TX max |
|----|---------|---------------|-----------------|-------------------------------|----------------------|------------------|-----------------|------------------------------|
| **DR0** | SF12 / 125 kHz | **−137 dBm** | 51 B | ~38 B | **15-30 km** *(jusqu'à 50 km gateway élevée)* | ~990 ms | ~2.5 s | **~250 s** (~4 min) |
| **DR1** | SF11 / 125 kHz | −134.5 dBm | 51 B | ~38 B | 12-20 km | ~660 ms | ~1.5 s | ~150 s (~2.5 min) |
| **DR2** | SF10 / 125 kHz | −132 dBm | 51 B | ~38 B | 8-15 km | ~370 ms | ~700 ms | ~70 s |
| **DR3** | SF9 / 125 kHz  | −129 dBm | **115 B** | ~102 B | **6-10 km** | ~165 ms | ~640 ms (112 B) | ~64 s |
| **DR4** | SF8 / 125 kHz  | −126 dBm | 222 B | ~209 B | 3-6 km | ~100 ms | ~330 ms (129 B) | ~33 s |
| **DR5** | SF7 / 125 kHz  | −123 dBm | 222 B | ~209 B | 2-4 km | ~50 ms | ~180 ms (129 B) | ~18 s |
| DR6 | SF7 / 250 kHz | −120 dBm | 222 B | — | 1-2 km | ~25 ms | ~100 ms | ~10 s |
| DR7 | FSK 50 kbps   | −121 dBm | 222 B | — | < 1 km | ~10 ms | ~50 ms | ~5 s |

> **Portée LoS marine** : valeurs réalistes pour gateway côtière 5-20 m de hauteur, antenne omni 5-8 dBi, antenne tag PCB 2 dBi, fade margin 6-8 dB. En LoS pur sans obstacle (gateway sur mât élevé, mer calme) on dépasse ces chiffres ; en LoS avec houle/pluie battante on retombe en bas du range.

> **MAC overhead** = 13 B (MHDR 1 + DevAddr 4 + FCtrl 1 + FCnt 2 + FPort 1 + MIC 4). Le firmware encode son packet applicatif sur ~38 B utiles à DR0-DR2.

### Capacité par type de packet selon DR

| DR | Status (2 B) | GPS Single (13 B) | GPS Multi v2 entries | Sensor max (39 B) | CloudLocate max |
|----|--------------|--------------------|----------------------|-------------------|-----------------|
| DR0 | ✅ | ✅ | **5** (46 B) | ✅ | MEASC12 ou MEAS20 (22 B) — **MEAS50 NON** |
| DR1 | ✅ | ✅ | **5** (46 B) | ✅ | MEAS20 max |
| DR2 | ✅ | ✅ | **5** (46 B) | ✅ | MEAS20 max |
| DR3 | ✅ | ✅ | **13** (112 B) | ✅ | **MEAS50 ✅** |
| DR4 | ✅ | ✅ | 15 *(cap 4-bit count, 129 B)* | ✅ | MEAS50 |
| DR5 | ✅ | ✅ | 15 *(cap 4-bit count, 129 B)* | ✅ | MEAS50 |

> Entry counts dropped by 2 on DR0-3 vs v1 because each delta entry is now 66 bits (was 50). DR4-5 are unaffected — they still hit the 4-bit count cap.

### Lecture pratique pour une tortue qui surface ~30 s

| Profil cible | DR | Payload | Pendant 30 s de surface |
|---|---|---|---|
| **Max portée** + GNSS Multi seul (sans MEAS50) | DR0 | 5 fixes (46 B), ToA 2.3 s | 1 packet émis (puis cooldown 4 min) |
| **Max portée + MEAS50** *(plancher firmware)* | **DR3** | 13 fixes (112 B) ou MEAS50 (52 B) | 1 packet émis (puis cooldown 64 s) |
| **Compromis général** | DR3 | 4-8 fixes (38-72 B) | 1 packet émis, cooldown 30-50 s |
| **Réseau dense côtier** | DR5 | 15 fixes (129 B) | **2 packets** émis (= 30 fixes), cooldown 18 s entre |

### Auto DR bump at boot

At boot, `LoRaDevice::load_config_from_store()` computes the worst-case packet size given the current config (enabled sensors, fastloc mode, CloudLocate format) and **bumps `LORA_DR` to the minimum rate that guarantees every packet fits**. A `[WARN]` log is emitted when a bump occurs:

```
LoRaDevice: max packet 52 B requires DR≥3 — bumping LORA_DR 0 → 3
```

Triggers:
- `GNSS_FASTLOC_MODE == CLOUDLOCATE` **and** `GNSS_CLOUDLOCATE_FORMAT == MEAS50` → force DR ≥ 3
- Sensor packet > 51 B (currently max 39 B → never triggers with the existing sensor set, but the code is defensive and will bump if a future sensor enlarges the packet)

Triggers that do **not** bump:
- MEASC12 or MEAS20 selected → fit everywhere, DR preserved
- GPS Multi — entries auto-trimmed to fit current DR, no bump needed

### No silent drop

Every packet the service emits is transmittable at the active DR. There is no fallback to a smaller packet type, no silent skip.

---

# 3 - Depth Pile: Multi-Fix Aggregation

The **depth pile** is a FIFO queue that accumulates GPS fixes between transmissions. Its effective capacity is bounded by `ARGOS_DEPTH_PILE` (the same parameter that controls how many fixes are packed per message): every time the depth pile manager stores a new entry it first calls `set_max_size(ARGOS_DEPTH_PILE)`, which evicts the oldest entries via FIFO `pop_front()` — **even when their `burst_counter` is still non-zero** (pending retries).

This trades retry guarantees for memory hygiene: short surfacings that cannot finish a full retry burst no longer keep stale fixes in RAM. Fresh data wins. To keep zero-loss retries, choose `ARGOS_DEPTH_PILE ≥ NTRY_PER_MESSAGE × (fix arrival rate / TX rate)`.

The per-segment cap depends on the active radio:

| Radio | Per-segment cap | Constraint |
|---|---|---|
| **Argos LDA2** (long packet) | **3 fixes** | 24-byte LDA2 frame minus CRC8 byte 23 |
| **LoRa DR0-DR2** (51 B) | **5 fixes** | computed by `LoRaPacketBuilder::max_gps_entries(51)` (v2: 66-bit deltas) |
| **LoRa DR3** (115 B) | **13 fixes** | computed by `LoRaPacketBuilder::max_gps_entries(115)` |
| **LoRa DR4-DR5** (222 B) | **15 fixes** | hard-capped by 4-bit count field |

Argos calls `retrieve_gps(depth)` (default cap = 3). LoRa calls `retrieve_gps(depth, max_entries)` with the DR-derived cap.

## How It Works

1. Each GPS fix is pushed into the depth pile with a **burst counter** (number of times to retransmit)
2. At TX time, the depth pile is split into segments sized to the radio's per-segment cap (3 for Argos, 7-15 for LoRa).
3. Each segment becomes one TX packet. On Argos, segments holding a single fix are emitted as short packets (LDK) instead of long (LDA2).
4. The retrieval cycles through segments round-robin

## Example — Argos LDA2

With `ARGOS_DEPTH_PILE=16` and 16 accumulated fixes — split into `ceil(16/3)=6` segments:
- Message 1: fixes [13-15] (3 fixes, LDA2 long)
- Message 2: fixes [10-12] (3 fixes, LDA2 long)
- Message 3: fixes [7-9]   (3 fixes, LDA2 long)
- Message 4: fixes [4-6]   (3 fixes, LDA2 long)
- Message 5: fixes [1-3]   (3 fixes, LDA2 long)
- Message 6: fix [0]       (1 fix,  LDK short)

## Example — LoRa DR0 (51 B)

Same `ARGOS_DEPTH_PILE=16` over LoRa DR0 — split into `ceil(16/7)=3` segments:
- Message 1: fixes [9-15] (7 fixes, GPS Multi)
- Message 2: fixes [2-8]  (7 fixes, GPS Multi)
- Message 3: fixes [0-1]  (2 fixes, GPS Multi)

LoRa drains the same pile in fewer TX cycles thanks to the larger payload budget.

With `ARGOS_DEPTH_PILE=1` (underwater model):
- Each TX sends the latest fix only (short packet on Argos, GPS Single on LoRa)
- Maximizes freshness during limited surface time

## Sensor Depth Pile

Sensor data uses separate depth piles per sensor type. At TX time:
- `retrieve_sensor_single()` returns the most recent cached value
- Sensor values are pre-encoded when received (offset + scale applied)
- If a sensor has no data, its field is omitted from the packet

---

# 4 - Surfacing Burst Mode (ARP01=5)

This mode combines Doppler and GNSS packets automatically during surface windows:

```
Surface detected
  ├── Phase 1: Doppler packets (3 bytes each)
  │   ├── TX at t=0s
  │   ├── TX at t=5s    (SURFACING_BURST_INIT_S)
  │   ├── TX at t=15s   (+10s step)
  │   ├── TX at t=25s   (+10s step)
  │   └── TX at t=35s... (capped at SURFACING_BURST_MAX_S)
  │
  ├── GPS fix acquired → switch to Phase 2
  │
  └── Phase 2: GNSS packets (short or sensor)
      ├── TX at TR_NOM interval (e.g., every 60s)
      └── Until dive detected → all TX stops
```

The receiver sees a mix of 3-byte Doppler packets and 12+ byte GNSS packets from the same device during a single surfacing event.

---

# 5 - Quick Reference: Decode All Sensor Values

| Sensor | Bits | Encoded As | Decode to Physical | Range |
|--------|------|------------|-------------------|-------|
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

# 6 - Implementation Reference

| Purpose | File |
|---------|------|
| Argos packet builder | `core/services/argos_tx_service.hpp` / `.cpp` |
| RSPB packet builders | `argos_tx_service.cpp` — `build_rspb_long_packet()`, `build_rspb_short_packet()` |
| Adaptive modulation | `argos_tx_service.cpp` — `ensure_modulation()`, `get_rconf_for_modulation()` |
| Modulation switching (SMD) | `ports/nrf52840/core/hardware/smd_sat/smd_sat.cpp` — `switch_modulation()` |
| Modulation switching (KIM2) | `ports/nrf52840/core/hardware/kim2/kim2.cpp` — `switch_modulation()` |
| LoRa packet builder | `core/services/lora_packet_builder.hpp` / `.cpp` |
| LoRa TX service | `core/services/lora_tx_service.hpp` / `.cpp` |
| LoRa DR/payload limits | `core/services/lora_packet_builder.hpp` (`LoRaPayloadLimits`) |
| LoRa auto-DR bump | `ports/nrf52840/core/hardware/lora_rak3172/lora_rak3172.cpp` (`load_config_from_store()`) |
| LoRa RAK3172 driver | `ports/nrf52840/core/hardware/lora_rak3172/` |
| Bit packing utility | `core/util/bitpack.hpp` |
| Depth pile template | `core/services/depth_pile.hpp` |
| Coordinate/value conversion | `argos_tx_service.cpp:478-506` |
| Sensor pre-encoding | `argos_tx_service.cpp:1146-1193` (DepthPileManager) |
| Type enums | `core/protocol/base_types.hpp` |
| Mortality service | `core/services/mortality_service.hpp` / `.cpp` |
