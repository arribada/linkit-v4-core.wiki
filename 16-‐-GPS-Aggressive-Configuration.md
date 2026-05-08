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