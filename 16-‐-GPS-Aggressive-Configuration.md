# GPS Aggressive Configuration — Sea Turtle Trackers

Configuration GPS optimisée pour minimiser le Time-To-First-Fix (TTFF) lors des surfacings courts de tortues marines. **Applicable à toutes les variantes** : Argos SMD, LoRa, KIM.

---

## Pourquoi un GPS agressif pour les tortues ?

- Surfacing typique : **30s à 2 min** (green turtle), jusqu'à 5-10 min (loggerhead)
- TTFF cold start M10Q : **26-35s** (sans assistance)
- TTFF warm/hot start M10Q : **1-5s** (avec éphémérides + position connue)
- **Objectif : obtenir un fix en < 10s à chaque surfacing**

---

## Configuration Firmware (DTE commands)

```bash
# ============================================================
# GPS AGRESSIF — Configuration recommandée pour tortues
# ============================================================

# === Activer le GPS ===
PARMW GNP01 1           # GNSS_EN = true

# === Trigger GPS dès la surface ===
PARMW GNP02 1           # GNSS_TRIGGER_ON_SURFACED = true
#                         GPS démarre immédiatement quand SWS détecte surface

# === NE PAS faire de cold start à chaque surface ===
PARMW GNP03 0           # GNSS_TRIGGER_COLD_START_ON_SURFACED = false
#                         Garder les éphémérides entre les plongées !

# === AXL pre-trigger (optionnel, LoRa recommandé) ===
PARMW GNP04 1           # GNSS_TRIGGER_ON_AXL_WAKEUP = true
#                         BMA400 détecte mouvement → GPS démarre avant SWS
#                         Gain : 5-15s d'avance sur le TTFF

# === Timeouts d'acquisition ===
PARMW GNP10 60          # GNSS_ACQ_TIMEOUT = 60s (warm start)
#                         Réduit de 120s par défaut — si pas de fix en 60s, abort
PARMW GNP11 120         # GNSS_COLD_ACQ_TIMEOUT = 120s (cold start initial)
#                         Premier fix après déploiement uniquement

# === AssistNow (CRITIQUE pour TTFF rapide) ===
PARMW GNP20 1           # ASSIST_NOW_EN = true (AssistNow Autonomous)
#                         Le M10Q prédit les éphémérides pour ~3 jours
PARMW GNP21 1           # ASSIST_NOW_OFFLINE_EN = true
#                         Éphémérides offline stockées en flash (14 jours)

# === Période d'acquisition nominale ===
PARMW ARP11 1           # DLOC_ARG_NOM = index 1 → 600s (10 min, après premier fix)
#                         AQPERIOD encoding (index 1=10min, 2=15min, 3=30min, …)
#                         Pour LoRa agressif : index 11 → 60s (1 min)

# === Filtrage qualité ===
PARMW GNP30 1           # GNSS_HDOP_FILTER_EN = true
PARMW GNP31 4           # GNSS_HDOP_FILTER_THR = 4.0 (relâché pour fix rapide)
#                         Défaut = 2.0, trop strict pour surface courte
PARMW GNP32 1           # GNSS_HACC_FILTER_EN = true
PARMW GNP33 25          # GNSS_HACC_FILTER_THR = 25m (relâché)
#                         Défaut = 5m, difficile à atteindre en < 10s

# === Fix mode ===
PARMW GNP40 0           # GNSS_FIX_MODE = AUTO (2D/3D auto)
#                         Accepter un fix 2D si altitude pas disponible

# === Dynamic model ===
PARMW GNP41 0           # GNSS_DYN_MODEL = PORTABLE (0)
#                         SEA n'existe pas sur M10Q, PORTABLE est le meilleur choix
#                         pour des vitesses < 50 km/h (tortue ~2-5 km/h)

# === Constellations ===
PARMW GNP50 0x1F        # GNSS_CONSTELLATION_MASK = GPS+Galileo+GLONASS+BeiDou+QZSS
#                         Toutes les constellations = plus de satellites visibles
#                         = fix plus rapide

# === Seuils signal ===
PARMW GNP51 6           # GNSS_MIN_CNO = 6 dBHz (relâché pour fix rapide)
#                         Défaut = 10, baisser accepte des signaux faibles
PARMW GNP52 5           # GNSS_MIN_ELEV = 5° (baisser pour plus de satellites)
#                         Défaut = 10°, abaisser augmente la couverture
```

---

## Comment AssistNow accélère le TTFF

```
Sans AssistNow (cold start) :
  M10Q doit télécharger les éphémérides depuis les satellites
  → 26-35s minimum (besoin de décoder 4 sous-trames)
  
Avec AssistNow Autonomous :
  M10Q prédit les éphémérides futures à partir des dernières connues
  → Valide ~3 jours après le dernier fix GPS
  → TTFF : 1-5s (hot/warm start)
  
Avec AssistNow Offline :
  Éphémérides pré-calculées stockées en flash (via BLE/USB)
  → Valide ~14 jours
  → TTFF : 1-5s même après longue période sans fix
```

**Important :** Pour que AssistNow fonctionne, le RTC doit avoir une heure approximativement correcte. Le firmware restaure le `LAST_KNOWN_RTC` depuis le flash au boot, ce qui suffit pour la validation des éphémérides.

---

## V_BCKP coin-cell charge mode — préserver l'éphéméride pendant les plongées longues

Le M10Q a deux mémoires de rétention :
- **BBR (Battery-Backed RAM)** : RTC + éphémérides + almanach, alimentée par le rail `V_BCKP` (supercap ou coin-cell rechargeable)
- **Flash interne** : AssistNow Offline blob, persiste indéfiniment

Si le rail `V_BCKP` se vide (longue plongée + auto-décharge du supercap), la BBR perd son contenu → **prochain cold-start = 30-60 s** au lieu de **1-15 s warm-start** avec BBR préservée.

Sur un tracker tortue, les plongées peuvent durer 10-60 minutes ; sur des déploiements multi-mois la supercap V_BCKP perd ~3-5 %/jour. Pour topper sans déclencher une vraie acquisition GPS (~25 mA, énergie gaspillée), le firmware introduit un **mode "backup-charge"** :

- Rail `V_PWR_GPS` ON pour alimenter le circuit de charge
- M10Q parké en `UBX-RXM-PMREQ` deep sleep (~15 µA) — il ne fait rien, juste le supercap se recharge
- Auto-exit après `GNSS_BCKP_CHARGE_DUR` secondes

### Paramètres dédiés (page Parameters [GNP47-49](09-‐-Parameters#gnss-gps))

| DTE key | Param | Type | Défaut | Rôle |
|---|---|---|---|---|
| GNP47 | `GNSS_BCKP_CHARGE_INT` | UINT (0-86400 s) | **0 = disabled** | Intervalle entre 2 sessions de charge. 0 désactive le scheduler. |
| GNP48 | `GNSS_BCKP_CHARGE_DUR` | UINT (60-3600 s) | 300 (5 min) | Durée d'une session — dépend de la constante RC du circuit de charge V_BCKP |
| GNP49 | `GNSS_BCKP_CHARGE_UW_ONLY` | BOOL | false | Si `true`, charge **seulement** sous l'eau (gated par UWDetector) ; abort immédiat à la surface pour libérer le GPS |

### Recommandation tortue marine

```bash
PARMW GNP47=3600        # 1 h
PARMW GNP48=300         # 5 min (défaut)
PARMW GNP49=1           # UW_ONLY=true (essentiel sous l'eau)
```

Coût énergétique : ~50 µA × 300 s = ~4 mAs/session × 24 sessions/jour = **~0.1 mAh/jour**. Négligeable vs batterie multi-Ah.

⚠️ **Si `UNDERWATER_EN=0`** (pas de SWS / pression sensor actif) et tu mets `UW_ONLY=1` → `m_underwater` reste toujours false → **zéro charge ne partira**. Symptôme dans les logs : `"backup-charge tick skipped — UW_ONLY and surfaced"`. Mets `UW_ONLY=0` en bench, ou active la détection UW pour le field.

### Mutual exclusion avec acquisition

Backup-charge mode et acquisition GPS sont **mutuellement exclusifs** côté driver M10Q (`enter_backup_charge_mode()` refuse si `m_num_power_on != 0 || !STATE_EQUAL(idle)`). Conséquences :
- Si une charge est en cours et le service GPS demande un fix (surface event) → `exit_backup_charge_mode()` est appelé immédiatement, le GPS prend le relais sans délai
- Si une session backup-charge tente de démarrer pendant qu'un fix est en cours → la session est skippée et reschedulée au prochain tick périodique

### Commande DTE manuelle — `GNSSBCKP`

Pour déclencher une charge one-shot (debug / test) sans modifier le scheduler périodique :

```
$GNSSBCKP#003;600\r    → charge pendant 10 minutes
$GNSSBCKP#001;0\r      → stop immédiat
```

Cf. [page DTE-commands `GNSSBCKP`](06-‐-DTE-commands#gnssbckp----gnss-backup-cell-charge-mode) pour la spec complète.

---

## Séquence optimale de fix GPS (avec AXL pre-trigger)

```
[PLONGÉE]
  BMA400 en LOW_POWER mode (~3µA)
  GPS éteint
  SWS échantillonne périodiquement
  
[APPROCHE SURFACE]
  T=-10s  BMA400 détecte turbulence/nage → wakeup interrupt
  T=-10s  GPS power on immédiat (si GNSS_TRIGGER_ON_AXL_WAKEUP=1)
  T=-10s  M10Q commence acquisition (éphémérides AssistNow déjà en RAM)
  
[SURFACE]
  T=0s    SWS confirme surface (dry)
  T=0s    Services reschedulés (Argos/LoRa TX)
  T=1-5s  GPS fix obtenu ✅ (warm start avec ~10s d'avance)
  T=3-5s  Premier TX avec position GPS

[SANS AXL PRE-TRIGGER]
  T=0s    SWS confirme surface
  T=0s    GPS power on
  T=5-15s GPS fix (warm start sans avance)
  T=15-18s Premier TX avec GPS → risque de replongée avant
```

---

## Configuration par variante

### Argos SMD (Satellite)

```bash
# Doppler compense l'absence de GPS fix → moins agressif OK
PARMW GNP31 2           # HDOP_THR = 2.0 (plus strict, Doppler backup)
PARMW GNP33 10          # HACC_THR = 10m
PARMW GNP10 120         # ACQ_TIMEOUT = 120s (Doppler pendant l'attente)
PARMW GNP04 0           # AXL pre-trigger = désactivé (Doppler suffit)
```

### LoRa (RAK3172-SiP)

```bash
# Pas de Doppler → GPS est la SEULE source de position → très agressif
PARMW GNP31 4           # HDOP_THR = 4.0 (relâché, fix rapide)
PARMW GNP33 25          # HACC_THR = 25m (relâché)
PARMW GNP10 60          # ACQ_TIMEOUT = 60s (abort si pas de fix)
PARMW GNP04 1           # AXL pre-trigger = ACTIVÉ (compense absence Doppler)
PARMW ARP05 120         # TR_NOM = 120s (TX plus fréquent car pas de Doppler)
```

### KIM2 (Argos via UART)

```bash
# Similaire à Argos SMD
PARMW GNP31 2           # HDOP_THR = 2.0
PARMW GNP33 10          # HACC_THR = 10m
PARMW GNP10 120         # ACQ_TIMEOUT = 120s
PARMW GNP04 0           # AXL pre-trigger = désactivé
```

---

## Impact batterie du GPS agressif

| Scénario | TTFF moyen | Courant GPS | Énergie/fix |
|----------|-----------|-------------|-------------|
| Cold start (pas d'AssistNow) | 30s | 25mA | 210 µAh |
| Warm start (AssistNow) | 5s | 25mA | 35 µAh |
| Hot start (AXL pre-trigger) | 1-3s | 25mA | 14-21 µAh |

**AssistNow divise l'énergie GPS par 6x.** C'est le paramètre le plus impactant.

---

## Dépannage TTFF

| Symptôme | Cause probable | Solution |
|----------|---------------|----------|
| TTFF > 30s systématiquement | AssistNow désactivé ou éphémérides expirées | Vérifier GNP20=1, GNP21=1 |
| TTFF OK au début, dégrade au fil des jours | AssistNow Offline expiré (14j) | Recharger les MGA-ANO via BLE |
| Fix 2D uniquement | Pas assez de satellites | Vérifier constellation mask, baisser min_elev |
| Pas de fix du tout | Antenne GPS défectueuse ou blindée | Vérifier signal (PARMR GNSS debug) |
| HDOP toujours > seuil | Seuil trop strict | Augmenter GNP31 à 4-6 |