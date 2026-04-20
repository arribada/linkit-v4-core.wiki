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

  // Packet type is in the FIRST 3 BITS (bit 7-5 of byte 0, MSB first)
  var pkt_type = (bytes[0] >> 5) & 0x07;

  var TYPES = {
    0: 'gps_single',    // 0b000
    1: 'gps_multi',     // 0b001
    2: 'sensor',        // 0b010
    3: 'status',        // 0b011
    4: 'cloudlocate'    // 0b100
  };
  data.packet_type = TYPES[pkt_type] || 'unknown';
  data.raw_hex = bytes.map(function(b){return b.toString(16).padStart(2,'0');}).join('');

  // TODO: Implement full bit-level decoder — see wiki "Satellite Message Format" § 2
  // Header layout: type(3) + flags(4) + voltage(7) = 14 bits (2 bytes, padded)
  // For CloudLocate: type(3) + format(2) + flags(4) + voltage(7) = 16 bits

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
| DR0-DR2 | 51 bytes | **7 entries** (tronqué auto) |
| DR3 | 115 bytes | **15 entries** (capé par compteur 4-bit) |
| DR4-DR5 | 222 bytes | **15 entries** (capé par compteur 4-bit) |

**Format multi-GPS :**
- 1ère entry : full (86 bits : lat, lon, speed, heading, altitude, numSV)
- Entries suivantes : delta (50 bits : lat, lon, speed seulement)
- Overhead header : 22 bits (type 3 + flags 4 + voltage 7 + count 4 + delta_time 4)

Configurer `DEPTH_PILE >= 4` pour accumuler des positions entre les surfaces.

---

## Gestion des GPS échoués (NO_FIX) dans la pile

Quand le GPS ne parvient pas à se fixer, le firmware génère une entrée `NO_FIX`
(event_type=NO_FIX, valid=false). Ces entrées sont normalement transmises dans
un paquet GPS Multi avec des marqueurs `0xFF` à la place des champs position —
mais c'est **inutile** dans la plupart des cas et consomme de l'airtime.

### Règles appliquées

#### 1. Skip complet des NO_FIX (cache absent) — `depth_pile.cpp:28-50`

Si les deux conditions sont vraies, l'entrée NO_FIX est **jetée directement** :

- `GNSS_FASTLOC_MODE` (GNP45) ≠ OFF (= 1 DEGRADED_PVT ou 2 CLOUDLOCATE)
- `ARGOS_MODE` (UNP04) == `SURFACING_BURST` (5)

Dans ce cas, `process_status_burst()` dispose d'un chemin fastloc/cloudlocate
dédié qui produit un paquet bien plus utile (quality metadata hAcc/numSV
ou blob u-blox brut). Laisser le NO_FIX dans la pile ne ferait que doubler la
TX et gaspiller de l'airtime.

**Log attendu** :
```
[INFO] DepthPileManager::notify_peer_event: skip NO_FIX (fastloc GNP45=1 + SURFACING_BURST)
```

#### 2. Déduplication des NO_FIX consécutifs — `depth_pile.cpp:176-192`

Hors du cas 1 (LEGACY, DUTY_CYCLE, ou fastloc=OFF), le NO_FIX sert encore de
**heartbeat** ("device alive, no sats"). Mais **un seul heartbeat suffit** —
pas besoin d'accumuler 4-10 NO_FIX identiques.

Règle : si le cache est NO_FIX **et** la dernière entrée de la pile est
aussi NO_FIX, on **remplace** l'ancienne au lieu d'ajouter. Le timestamp est
rafraîchi mais la taille de la pile ne croît pas.

Cas concrets :

| Séquence événements GPS | Pile avant | Pile après | Remarque |
|---|---|---|---|
| NO_FIX T1 → pile vide | `[]` | `[NO_FIX(T1)]` | append (cas initial) |
| NO_FIX T2 (encore un) | `[NO_FIX(T1)]` | `[NO_FIX(T2)]` | **replace** (heartbeat refresh) |
| NO_FIX T3 (puis un 3e) | `[NO_FIX(T2)]` | `[NO_FIX(T3)]` | **replace** (pas d'accumulation) |
| FIX T4 (fix enfin OK) | `[NO_FIX(T3)]` | `[NO_FIX(T3), FIX(T4)]` | append (nouveau type) |
| NO_FIX T5 après fix | `[NO_FIX(T3), FIX(T4)]` | `[NO_FIX(T3), FIX(T4), NO_FIX(T5)]` | append (last=FIX) |
| NO_FIX T6 (4e) | `[..., FIX(T4), NO_FIX(T5)]` | `[..., FIX(T4), NO_FIX(T6)]` | **replace** |

**Log attendu** (replace) :
```
[INFO] DepthPileManager: NO_FIX dedup — replaced previous NO_FIX (heartbeat refreshed)
```

### Tableau de synthèse — comportement NO_FIX

| ARGOS_MODE | GNP45 | NO_FIX arrivant | Pile après |
|---|---|---|---|
| SURFACING_BURST | DEGRADED_PVT ou CLOUDLOCATE | **Jeté** (fastloc fait le boulot) | inchangée |
| SURFACING_BURST | OFF | Dédup si dernier = NO_FIX | au plus 1 NO_FIX de suite |
| LEGACY | OFF ou ON | Dédup si dernier = NO_FIX | idem |
| DUTY_CYCLE | OFF ou ON | Dédup si dernier = NO_FIX | idem |

### Ce qu'on évite

Avant ces règles, un device sans fix pendant 4 surfacings consécutifs :
- Accumulait **4 NO_FIX** dans la pile
- Émettait un paquet **GPS Multi 33 B** avec 4 × 50 bits de `0xFF` padding
- Airtime SF9 ≈ 300 ms pour **zéro** info position

Après :
- **Cas fastloc+SURFACING_BURST** : 0 TX GPS Multi inutile, un fastloc packet ~21 B émis à la place
- **Cas dédup seul** : **1 NO_FIX** dans la pile → paquet GPS Single 14 B → airtime ÷ 2.5, preserve le heartbeat backend

### FASTLOC ≠ NO_FIX

Attention, les entrées `FASTLOC` (event_type=FASTLOC, **valid=true**) contiennent
une **vraie position dégradée** (lat/lon utilisables avec hAcc élevé) — elles
ne sont **pas** concernées par la skip ni la dédup. Elles passent normalement
dans le depth pile.

---

## Auto DR Bump at Boot

Certains messages LoRa ne tiennent pas dans tous les DR. À chaque boot, le driver calcule la taille max que la config active peut générer et **force `LORA_DR` au minimum qui fait passer le paquet**.

**Déclencheurs :**

| Config | Taille max | DR minimum forcé |
|---|---|---|
| `GNP45=2` (CloudLocate) + `GNP46=2` (MEAS50) | 52 B | **DR ≥ 3** |
| Sensor packet > 51 B (théorique, tous capteurs + fastloc = 39 B aujourd'hui) | variable | DR ≥ 3 ou 4 |
| MEAS20, MEASC12, sensor ≤ 39 B | ≤ 22 B | pas de bump |

**Log au boot lors d'un bump :**
```
[WARN] LoRaDevice: max packet 52 B requires DR≥3 — bumping LORA_DR 0 → 3
```

Le LORA_DR en flash reste la valeur utilisateur — le bump n'agit que sur la config runtime envoyée au RAK3172. Pour désactiver le bump, il faut réduire la taille du paquet (ex: passer de MEAS50 à MEAS20).

**Garantie :** aucun paquet n'est jamais rejeté silencieusement à cause de la taille. Si MEAS50 est activé et que tu configures LORA_DR=0, le driver te dira dans le log qu'il passe à DR3.

---

## Compile-Time Flags (LoRa-specific)

Ces deux flags sont des options CMake passables à `cmake -D...` ou via le script `build_linkitv4_lora.sh`. Ils ne sont effectifs que quand `LORA_RAK3172=ON`.

### `LORA_DCS_ENABLE` (default: **ON**)

Contrôle l'envoi de `AT+DCS=<n>` au RAK3172 pendant `state_configure`.

| Valeur | Effet | Usage |
|---|---|---|
| `ON` (1) | Module applique les limites ETSI EN 300 220 : **1 % airtime** sur g1/g4, **0.1 %** sur g2, **10 %** sur g3 | **Production obligatoire en EU** — conforme légalement |
| `OFF` (0) | Duty cycle désactivé côté module — permet TX continu | **Test RF en cage de Faraday uniquement** — illégal en déploiement EU |

**Comment le module applique DCS** : quand ON, si tu essaies un TX dont l'airtime dépasse le budget horaire restant sur la sous-bande courante, le RAK3172 retourne `AT_DUTYCYCLE_RESTRICTED` (ou reporte le TX). Notre driver log `[ERROR] AT+SEND command failed` et retry via backoff service 60 s.

**À DR3 (SF9) avec un status 2 B** : airtime ~120 ms → DC 1 % autorise ~300 TX/h/sous-bande. Large. Jamais gênant en usage tracker normal.

**Log au boot** (DCS ON) :
```
[TRACE] LoRaComm::send> AT+DCS=1
[TRACE] LoRaComm::rx< OK
```

### `LORA_POWER_OFF_UNDERWATER` (default: **OFF**)

Action sur chaque événement *dive* (plongée détectée par le SWS) côté `LoRaTxService`.

| Valeur | Comportement dive | Wake suivant |
|---|---|---|
| `OFF` (default) | Module reste dans son LP mode (`LORA_LP_MODE=1` → Stop2 ~1.7 µA) | **~10 ms** — byte UART réveille le module de Stop2 |
| `ON` | `m_device.power_off_immediate()` : `SAT_PWR_EN=0` → **0 µA** | **~2 s** — full boot RAK3172 + re-exécution de `state_configure` (+ join si OTAA) |

**Consommation économisée (ON vs OFF)** sur une tortue qui plonge 95 % du temps :

| | Standby (OFF) | Shutdown (ON) | Économie |
|---|---|---|---|
| 1.7 µA × 8322 h/an | 14.15 mAh/an | 0 mAh/an | **~14 mAh/an** |

Sur une batterie 700 mAh : 14 mAh = **2 % du budget annuel**. Gain marginal.

**Coût (ON)** : si la tortue surface 20 s et que la boot + join prend 10-15 s, tu perds la moitié de la fenêtre pour TX. En ABP la boot + configure = ~3 s, c'est jouable. En OTAA, c'est prohibitif.

**Recommandations** :
- **Tracker tortue courte surface (ABP)** → `OFF` (default). Standby 10 ms + 1.7 µA négligeable.
- **Tracker statique longue plongée** (>1 h, rares surfaces) → `ON` avantageux si ABP.
- **OTAA** → toujours `OFF`. Le rejoin coûte >10 s et n'est pas acceptable sur surface courte.

**Log au boot quand activé** :
```
[INFO] LoRaTxService: dive detected — powering off LoRa module (LORA_POWER_OFF_UNDERWATER=1)
[INFO] LoRaDevice::state_power_off_enter
```

### Exemples de build

```bash
# Default — production EU, standby préservé (recommandé tortue)
./scripts/build_linkitv4_lora.sh

# Tracker longue plongée, batterie limite — cut power underwater
cmake -DLORA_POWER_OFF_UNDERWATER=ON ...

# Test RF en labo — désactiver DCS (NE PAS flasher en opérationnel EU)
cmake -DLORA_DCS_ENABLE=OFF ...
```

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