# LoRa Tracker Configuration — Aggressive TX for Sea Turtles

This guide covers the optimal LoRa configuration for sea turtle trackers where **surfacing time is short** (30s–2min) and **every second counts**.

---

## Why ABP over OTAA for Turtles?

| | OTAA | ABP |
|---|---|---|
| **Time to first TX** | 13–93s (join procedure) | **~3–4s** (no join needed) |
| **After standby wake** | ~10ms (if already joined) | ~10ms |
| **Security** | Session key rotation | Fixed session keys |
| **Roaming** | Yes | No |
| **Counter sync** | Automatic | Manual (needs flash persistence) |

**Verdict: Use ABP for turtle trackers.** The 10–80s saved at each surfacing is critical when the animal surfaces briefly.

> **Note:** ABP requires manual key provisioning on both the device and the network server (TTN/ChirpStack). Session keys are fixed for the device lifetime. Frame counter persistence is handled by the firmware via flash storage.

---

## Aggressive LoRa Configuration

### Firmware Parameters (DTE commands)

```bash
# === Join Mode: ABP (no join latency) ===
PARMW LRP07 0           # LORA_NJM = 0 (ABP)

# === ABP Credentials ===
PARMW LRP04 <DEVADDR>   # 8 hex chars from TTN
PARMW LRP05 <APPSKEY>   # 32 hex chars from TTN
PARMW LRP06 <NWKSKEY>   # 32 hex chars from TTN

# === Data Rate: DR5 (SF7) — fastest TX ===
# SF7 = ~5s TX for 51 bytes, ~100ms for small packets
# Range: ~2-3 km LOS (sufficient for coastal deployments with nearby gateways)
PARMW LRP10 5           # LORA_DR = 5 (SF7/125kHz)

# === ADR: OFF (mobile device) ===
# ADR assumes static device — network would lower DR over time
PARMW LRP11 0           # LORA_ADR = false

# === TX Power: Maximum ===
PARMW LRP12 0           # LORA_TXP = 0 (+16 dBm EIRP, EU868 max)

# === Unconfirmed TX (no ACK needed) ===
# Saves RX window time and avoids downlink dependency
PARMW LRP13 0           # LORA_CFM = false

# === Band: EU868 ===
PARMW LRP08 4           # LORA_BAND = 4 (EU868)

# === Low Power Mode: Standby (fast wake) ===
# Standby = 1.7µA, wake ~10ms vs Shutdown = 0µA, wake 2.5s
PARMW LRP15 1           # LORA_LP_MODE = 1 (standby)

# === FPort ===
PARMW LRP14 2           # LORA_FPORT = 2 (application port)

# === Class A (default, lowest power) ===
PARMW LRP09 0           # LORA_CLASS = 0 (Class A)
```

### TX Mode Configuration

```bash
# === Surfacing Burst Mode (optimal for turtles) ===
PARMW ARP01 5           # ARGOS_MODE = SURFACING_BURST

# === Burst timing ===
PARMW ARP41 5           # SURFACING_BURST_INIT_S = 5s (first status after 5s)
PARMW ARP42 10          # SURFACING_BURST_STEP_S = 10s (progressive interval)
PARMW ARP43 60          # SURFACING_BURST_MAX_S = 60s (cap)
PARMW ARP44 0           # SURFACING_BURST_MAX_MSG = 0 (unlimited status bursts)

# === Include sensors in TX ===
PARMW ARP46 1           # SENSOR_TX_ENABLE = true (GPS + AXL + sensors in one packet)

# === Nominal TX interval (after GNSS fix acquired) ===
PARMW ARP03 120         # TR_NOM = 120s (TX every 2 min when surfaced with GPS)

# === Dry time before TX ===
PARMW UNP02 3           # DRY_TIME_BEFORE_TX = 3s (minimal delay)

# === Depth pile (multi-GPS) ===
PARMW ARP05 4           # DEPTH_PILE = 4 (accumulate 4 GPS entries)
```

### Timing Breakdown — Fastest Path (ABP + DR5 + Standby)

```
T=0.0s  Tortue fait surface → SWS détecte dry
T=0.0s  BMA400 wakeup → GPS power on (si AXL pre-trigger activé)
T=3.0s  DRY_TIME_BEFORE_TX expire → LoRaTxService reschedule
T=3.0s  RAK3172 wake from standby (~10ms)
T=3.1s  AT+SEND status heartbeat (battery) → TX ~100ms at SF7
T=3.2s  ✅ PREMIER MESSAGE ENVOYÉ (3.2s après surface)
T=5-15s GPS fix (warm start + AssistNow)
T=15.1s AT+SEND GPS position → TX ~200ms at SF7
T=15.3s ✅ POSITION GPS ENVOYÉE
```

**Comparaison avec OTAA :**
```
T=0.0s  Surface → SWS
T=3.0s  RAK3172 wake → AT+JOIN
T=13-83s Join procedure (8 attempts × 10s worst case)
T=83.1s AT+SEND status → ❌ trop tard, tortue a replongé
```

---

## LoRa Credential Parameters

| Key | Param | Mode | Format | Length | Description |
|-----|-------|------|--------|--------|-------------|
| LRP01 | LORA_DEVEUI | ABP+OTAA | Hex | 16 chars | Device EUI (auto-generated from nRF52840 FICR if empty) |
| LRP02 | LORA_APPEUI | **OTAA only** | Hex | 16 chars | Application EUI (from TTN/ChirpStack) |
| LRP03 | LORA_APPKEY | **OTAA only** | Hex | 32 chars | Application Key (from TTN/ChirpStack) |
| LRP04 | LORA_DEVADDR | **ABP only** | Hex | 8 chars | Device Address |
| LRP05 | LORA_APPSKEY | **ABP only** | Hex | 32 chars | Application Session Key |
| LRP06 | LORA_NWKSKEY | **ABP only** | Hex | 32 chars | Network Session Key |
| LRP07 | LORA_NJM | Both | UINT | 0-1 | 0=ABP, 1=OTAA |

### Credential Validation

**Important:** The firmware validates credential length only at module configuration time (boot), not during PARMW. Invalid credentials (wrong length or non-hex characters) will cause a configuration error at the next boot.

Use `$SATVF#000;\r` to verify that module credentials match config store values. See [SATVF](06-‐-DTE-commands#satvf----communications-credentials-verify).

### ABP Credential Provisioning

```bash
# 1. Set join mode to ABP
PARMW LRP07=0

# 2. Write credentials (from TTN/ChirpStack device registration)
PARMW LRP04=<8_hex_chars>     # DEVADDR
PARMW LRP05=<32_hex_chars>    # APPSKEY
PARMW LRP06=<32_hex_chars>    # NWKSKEY

# 3. Reboot to apply
RSTBW

# 4. Verify credentials
SATVF
# Response: match=1 if DEVADDR matches module
```

### OTAA Credential Provisioning

```bash
# 1. Set join mode to OTAA
PARMW LRP07=1

# 2. Write credentials (from TTN/ChirpStack application)
PARMW LRP02=<16_hex_chars>    # APPEUI
PARMW LRP03=<32_hex_chars>    # APPKEY

# 3. Reboot to apply
RSTBW

# 4. Verify credentials
SATVF
# Response: match=1 if DEVEUI + APPEUI + APPKEY match module
```

> **GUI recommendation:** Show LRP02/LRP03 fields only when LRP07=1 (OTAA). Show LRP04/LRP05/LRP06 fields only when LRP07=0 (ABP). Validate hex format and length client-side before PARMW.

---

## DR Trade-offs for Turtle Deployments

| DR | SF | Air Time (51B) | Range (LOS) | Max Payload | Best For |
|----|-----|---------------|-------------|-------------|----------|
| **DR5** | SF7 | **~100ms** | ~2-3 km | 222 bytes | **Gateway proche** (<3km) |
| **DR4** | SF8 | ~200ms | ~4-5 km | 222 bytes | Gateway à portée moyenne |
| **DR3** | SF9 | ~400ms | ~6-8 km | 115 bytes | **Compromis recommandé** |
| DR2 | SF10 | ~800ms | ~8-10 km | 51 bytes | Gateway lointaine |
| DR1 | SF11 | ~1.5s | ~10-12 km | 51 bytes | Couverture étendue |
| DR0 | SF12 | ~2.5s | ~12-15 km | 51 bytes | Portée maximale |

**Recommandation :**
- **Gateway à < 5km** (port, côte) → **DR5** (SF7) — TX en ~100ms
- **Gateway à 5-10km** → **DR3** (SF9) — bon compromis
- **Gateway éloignée** (> 10km) → **DR0-DR1** — mais temps TX long, risque de dépasser le surfacing

---

## TTN (The Things Network) Device Configuration

### 1. Create Application

1. Go to [TTN Console](https://eu1.cloud.thethings.network/console/)
2. **Applications** → **+ Create application**
3. Application ID: `turtle-tracker-lora` (ou similaire)

### 2. Register Device (ABP)

1. Dans l'application → **End devices** → **+ Register end device**
2. **Manually** → remplir :
   - **Frequency plan**: `Europe 863-870 MHz (SF9 for RX2 - recommended)`
   - **LoRaWAN version**: `LoRaWAN Specification 1.0.3`
   - **Regional Parameters version**: `RP001 Regional Parameters 1.0.3 revision A`
3. **Provisioning** :
   - **Activation mode**: `Activation by personalization (ABP)`
   - **DevEUI**: Lire depuis le device (`PARMR LRP01`) ou laisser auto-générer
   - **Device address**: Generate → copier pour `PARMW LRP04`
   - **AppSKey**: Generate → copier pour `PARMW LRP05`
   - **NwkSKey**: Generate → copier pour `PARMW LRP06`

### 3. Device Settings (important pour ABP)

Dans **General settings** → **Network layer** :

- **Frame counter width**: `32 bit` (par défaut)
- **Resets frame counters**: `ON` — **CRITIQUE pour les devices avec power cycles**
  - Sans ça, le TTN rejette les messages après un reboot (compteur reset à 0)
- **RX1 delay**: `1 second` (par défaut)
- **RX1 data rate offset**: `0`
- **RX2 data rate index**: `3` (SF9 — match avec la config par défaut RAK3172)
- **RX2 frequency**: `869.525 MHz` (EU868 default)

Dans **General settings** → **Application layer** :

- **Skip payload crypto**: Laisser `OFF` (payload chiffré normalement)

### 4. Payload Decoder (uplink formatter)

Dans **Payload formatters** → **Uplink** → **Custom Javascript formatter** :

```javascript
function decodeUplink(input) {
  var data = {};
  var bytes = input.bytes;
  
  // Packet type is in first 2 bits
  var pkt_type = (bytes[0] >> 6) & 0x03;
  
  data.packet_type = ['gps_single', 'gps_multi', 'sensor', 'status'][pkt_type];
  data.raw_hex = bytes.map(b => b.toString(16).padStart(2, '0')).join('');
  
  // TODO: Implement full bit-level decoder based on LoRaPacketBuilder format
  // See wiki page "Satellite Message Format" for field definitions
  
  return { data: data };
}
```

> **Note :** Un décodeur complet est à implémenter en suivant le format défini dans `LoRaPacketBuilder` (voir [Satellite Message Format](10-‐-Satellite-Message-Format)).

### 5. Gateway Deployment

Pour un déploiement côtier tortue :

- **Gateway recommandé** : RAK7268V2 (Wisgate Edge Lite 2) ou Kerlink iStation
- **Placement** : En hauteur (>5m), vue dégagée sur la mer
- **Antenne** : Omnidirectionnelle 868 MHz, gain 5-8 dBi
- **Alimentation** : PoE ou solaire + batterie
- **Portée attendue** : 5-15 km sur eau (propagation favorable)

---

## Multi-GPS Entries per Packet

Le firmware supporte l'envoi de **plusieurs positions GPS** dans un seul paquet LoRa, via le depth pile :

| DR | Max Payload | GPS entries par paquet |
|----|-------------|----------------------|
| DR0-DR2 | 51 bytes | 7 entries |
| DR3 | 115 bytes | 15 entries (max) |
| DR4-DR5 | 222 bytes | 15 entries (max, limité par 4-bit count) |

**Format multi-GPS :**
- 1ère entry : full (86 bits : lat, lon, speed, heading, altitude, numSV)
- Entries suivantes : delta (50 bits : lat, lon, speed seulement)

Configurer `DEPTH_PILE >= 4` pour accumuler des positions entre les surfaces.

---

## Power Budget Estimate (ABP + DR5 + Standby)

| Phase | Duration | Current | Energy |
|-------|----------|---------|--------|
| Sleep (underwater) | ~95% du temps | ~3µA (nRF52840 + SWS) | minimal |
| RAK3172 standby | entre TX | 1.7µA | minimal |
| Wake from standby | 10ms | ~10mA | 0.03 mAh |
| TX at SF7/+16dBm | ~100ms | ~120mA | 3.3 mAh |
| GPS acquisition | 5-30s | ~25mA | 35-210 mAh |
| **Total per cycle** | | | **~40-215 mAh** |

Avec une batterie 700mAh et 4 surfacings/jour : **~180 jours** d'autonomie estimée (hors courant de fuite et température).