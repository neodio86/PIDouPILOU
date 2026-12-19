# Fiche fork — Betaflight

> Source : synthèse des vérifications faites cette session (`edgetx.md` sections 4.2, 4.6) plus
> lecture de `betaflight/src/main/telemetry/crsf.c` (flight mode), `pg/autopilot.h`,
> `flight/flight_plan_nav.c`, `pg/gps_rescue_multirotor.h`, `fc/core.c`, `fc/runtime_config.h`.
> Les liens DShot vers AM32/Bluejay et MSP vers Betaflight-configurator/Blackbox-log-viewer restent
> à confirmer précisément côté code Betaflight lui-même (voir fiche croisements, section « points
> ouverts »).

## 1. Identité

| Champ | Valeur | Source |
|---|---|---|
| Dépôt officiel | `betaflight/betaflight` | `SOURCES-MONOREPO.md` |
| Version snapshotée (identique `test`/`dev`) | `2026.12.2` | `SOURCES-MONOREPO.md` |
| Dossier dans le monorepo | `betaflight/` | — |

## 2. Rôle fonctionnel

Firmware du contrôleur de vol (flight controller), embarqué sur l'aéronef. C'est la pièce centrale
qui reçoit les commandes RC (via le récepteur ELRS en CRSF), pilote les moteurs (via DShot vers les
ESC AM32/Bluejay), et gère l'intelligence de vol (stabilisation, modes de vol, GPS Rescue, autopilot,
geofence). C'est aussi la seule pièce du stack qui peut écrire des logs de vol (blackbox) et qui
expose un protocole de configuration (MSP) à un ordinateur externe.

## 3. Avec quels autres forks Betaflight croise-t-il, et comment (vérifié)

### → ELRS (liaison radio)
- Reçoit les canaux RC en CRSF depuis le récepteur ELRS, envoie sa propre télémétrie CRSF standard
  (table de 14 types de trames communes avec EdgeTX, voir `edgetx.md` section 4.2).
- Seul endroit où du texte Betaflight passe tel quel jusqu'à la radio : `crsfFrameFlightMode()`
  (`telemetry/crsf.c`, lignes 605-664) — chaîne par défaut `"ACRO"`, remplacée en cascade par `!FS!`
  (failsafe), `RTH` (GPS rescue), `PASS`, `POSH`/`PHFL`, `ALTH`, `ANGL`, `HOR`, `CHIR`, ou
  implicitement `AIR`, suivi d'un suffixe d'état de désarmement (`*`/`!`/`?`).
- Les modes `BOXAUTOPILOT` et `BOXGPSRESCUE` sont des box modes standards activés par un canal AUX
  transporté par ELRS — aucune particularité CRSF propre à ces modes.
- **Cadencement de la télémétrie** (vérifié `telemetry/crsf.c:82`) : `CRSF_CYCLETIME_US = 100000` —
  toutes les trames de télémétrie programmées (batterie, attitude, mode de vol, GPS/baro si
  présents) sont réparties dans un cycle de **100 ms (10 Hz)**, pas envoyées à chaque trame reçue.
- **Document fourni (CRSF/télémétrie GX10↔ELRS↔Betaflight, 19/12/2026) — point non vérifiable dans ce
  monorepo** : le document indique la cible `BETAFPVG473` pour la Matrix 1S 3IN1 avec gyro BMI270
  géré. Le pilote BMI270 existe bien ici (`drivers/accgyro/accgyro_spi_bmi270.c`), mais **ce dépôt
  Betaflight utilise le système de cibles unifiées** (`src/main/target/` ne contient que des en-têtes
  communs, aucun dossier de cible nommée) : la définition `BETAFPVG473` elle-même (fichier
  `.config`/ressources) vit dans un dépôt séparé (`betaflight/unified-targets`), absent de ce
  monorepo — **non trouvé ici**, à vérifier indépendamment si besoin.

### → AM32 / Bluejay (ESC — **deux mécanismes de télémétrie distincts, confirmés côté Betaflight**)
Betaflight pilote les moteurs en DShot et peut recevoir en retour de la télémétrie ESC par **deux
voies matériellement différentes**, qui coexistent dans le code :

1. **KISS ESC Telemetry Protocol** (`sensors/esc_sensor.c`, commentaire en tête de fichier, lignes
   ~56-70) : un lien **série UART séparé**, dédié, à 115200 bauds, 3,6 V — trame fixe de 10 octets
   (température, tension haut/bas, courant haut/bas, consommation haut/bas, RPM haut/bas, CRC 8 bits).
   Protocole historique KISS, indépendant du signal DShot lui-même.
2. **DShot bidirectionnel (Extended DShot Telemetry / EDT)** (`drivers/dshot.c`, fonction
   `dshot_decode_eRPM_telemetry_value()` ligne 206, type `DSHOT_TELEMETRY_TYPE_eRPM` ligne 166) : la
   télémétrie remonte **sur le même fil** que la commande DShot, sans UART séparé — eRPM toujours
   disponible, et des types de télémétrie étendue (température, tension, courant...) si l'EDT est
   actif côté ESC (`isEdtEnabled`, ligne 231).

**Confirmé par les fiches AM32 et Bluejay** : les deux implémentent effectivement l'EDT (Extended
DShot Telemetry), avec une table d'encodage GCR identique entre les trois (AM32, Bluejay, et le
décodeur Betaflight lui-même, qui référence **littéralement** l'URL
`https://github.com/bird-sanctuary/extended-dshot-telemetry` dans `drivers/dshot.c:228` — le même
organisme GitHub qui héberge le fork Bluejay de ce monorepo). Betaflight décode 8 types de trames
étendues (`DSHOT_TELEMETRY_TYPE_eRPM/TEMPERATURE/VOLTAGE/CURRENT/DEBUG1/DEBUG2/DEBUG3/STATE_EVENTS`)
— famille strictement identique à ce qu'AM32 et Bluejay produisent. **Seul AM32 a en plus** le canal
KISS série séparé (que `esc_sensor.c` décode aussi) ; Bluejay n'envoie jamais tension/courant, AM32
envoie les deux.
- **Relais vers CRSF/EdgeTX** : toujours **non localisé** dans ce document — les capteurs
  `CF_RPM_ID`/`TEMP_ID` d'EdgeTX (section 4.3) pourraient recevoir ces valeurs via la télémétrie CRSF
  générique de Betaflight, mais le code précis qui ferait ce pont n'a pas été trouvé ; seul le chemin
  **blackbox** (enregistrement local) est confirmé pour cette télémétrie ESC (voir fiche
  Blackbox-log-viewer, champ natif `eRPM[n]` + modes de debug `ESC_SENSOR_RPM`/`ESC_SENSOR_TMP`).

### → Geofence et retour automatique (entièrement interne à Betaflight)
- `maxDistanceFromHomeM` + `geofenceAction` (`pg/autopilot.h`) : limite de **distance horizontale**
  depuis le point de décollage (pas une altitude max — aucune limite d'altitude de sécurité trouvée
  dans le code). Enforcement dans `checkGeofence()` (`flight/flight_plan_nav.c`), actif uniquement
  quand `autopilotRequested` est vrai (`BOXAUTOPILOT` engagé, ou retour `BOXGPSRESCUE` en cours, ou
  failsafe en phase `FAILSAFE_AUTOPILOT` — `fc/core.c` lignes ~1193-1198). **Pas actif en vol manuel
  simple.**
- `BOXGPSRESCUE` : retour automatique déclenché par switch dédié, indépendant du geofence. Deux
  chemins de code coexistent (`gps_rescue_multirotor.c`, contrôleur dédié avec `returnAltitudeM`,
  `minSats`, etc. ; et un second chemin plus récent via `flight_plan_nav.c` /
  `flightPlanNavStageRescuePlan()`) — lequel prime en pratique sur cette version n'a pas été élucidé.

### → Betaflight-configurator (MSP — confirmé des deux côtés)
- Betaflight expose MSP via `msp/msp.c`, `msp/msp_protocol.h`, `msp_protocol_v2_common.h`,
  `msp_protocol_v2_betaflight.h`, `msp/msp_box.c` (table des box modes, dont `BOXAUTOPILOT` et
  `BOXGPSRESCUE` documentés en 4.6). Betaflight-configurator vérifie par CI
  (`scripts/check-msp-codes.mjs`) que sa propre table `MSPCodes.ts` reste synchronisée avec ces
  mêmes en-têtes firmware — couplage fort et explicitement outillé entre les deux dépôts.

### → Blackbox-log-viewer (format de log — confirmé côté Betaflight)
- Betaflight écrit le format blackbox dans `blackbox/blackbox.c` (avec `blackbox_encoding.c`,
  `blackbox_io.c`, `blackbox_fielddefs.h`). **Version de format confirmée : `"H Data version:2"`**
  (`blackbox.c`, ligne 137, écrite en en-tête de chaque fichier de log). Fait notable : le projet
  Blackbox-log-viewer n'est **pas seulement un lien externe** — son code est vendorisé directement
  **dans** Betaflight-configurator (`src/blackbox-viewer/` de ce dernier), donc le dépôt
  `blackbox-log-viewer/` autonome de ce monorepo et la copie intégrée à
  Betaflight-configurator sont potentiellement deux copies désynchronisées du même viewer — à
  vérifier dans la fiche croisements.

## 4. Particularités à retenir pour comprendre les croisements

- Betaflight est le **nœud central** du monorepo : c'est le seul projet qui parle, directement ou
  indirectement, aux 6 autres (ELRS en amont, AM32/Bluejay en aval, Betaflight-configurator et
  Blackbox-log-viewer en périphérie via USB).
- Deux systèmes de « protection »/retour existent et sont **indépendants l'un de l'autre** :
  un mur de distance horizontale (geofence Autopilot) et un retour par switch dédié (GPS Rescue) —
  à ne pas confondre, ils ont chacun leur propre condition d'activation.
- Les liens vers AM32/Bluejay (DShot/télémétrie ESC) et vers Betaflight-configurator/
  Blackbox-log-viewer (MSP, format blackbox) restent les points les **moins vérifiés** de cette fiche
  — ce sont les priorités pour une prochaine passe de lecture ciblée côté code Betaflight
  (`src/main/drivers/dshot*`, `src/main/sensors/esc_sensor.c`, `src/main/blackbox/`, `src/main/msp/`).
