# Matrice des croisements entre les 7 forks

> Vue d'ensemble construite à partir des 7 fiches individuelles de ce dossier. Chaque lien cite les
> fichiers/fonctions exacts vérifiés de part et d'autre ; les détails complets sont dans la fiche de
> chaque fork. Ce fichier ne remplace pas les fiches, il les relie.

## Les 7 forks, en une phrase chacun

| Fork | Rôle en une phrase |
|---|---|
| **EdgeTX** | Firmware de la radio tenue en main (GX10) — mixeur, écran, switches |
| **ELRS** | Protocole/firmware de liaison radio, des deux côtés (TX dans la radio, RX dans l'aéronef) |
| **Betaflight** | Firmware du contrôleur de vol — nœud central, parle à tous les autres |
| **AM32** | Firmware ESC (ARM/RISC-V), pilote un moteur brushless |
| **Bluejay** | Firmware ESC (8051/EFM8), fork de BLHeli_S, alternatif à AM32 |
| **Betaflight-configurator** | App de configuration PC/mobile du contrôleur de vol, parle MSP |
| **Blackbox-log-viewer** | App web de lecture des logs de vol enregistrés par Betaflight |

## Carte des liens (qui parle à qui, et par quel protocole)

```
EdgeTX  <--CRSF-->  ELRS (TX)  ===RF===  ELRS (RX)  <--CRSF-->  Betaflight  <--DShot/EDT-->  AM32/Bluejay
                                              |                     |
                                       (PWM/servo direct,           |
                                        si RX autonome               |
                                        sans FC, voir 4.5)          |
                                                                MSP |                    blackbox (fichier)
                                                                     v                         |
                                                       Betaflight-configurator          Blackbox-log-viewer
                                                       (vendorise le code du viewer <-------+
                                                        comme onglet interne)
```

## 1. EdgeTX ↔ ELRS — le lien le plus étroit

- **Protocole** : CRSF, dans les deux sens (canaux montants, télémétrie descendante — 38 capteurs
  vérifiés, `edgetx.md` section 4.3).
- **Couplage de code le plus fort du monorepo** : `elrs/src/lua/elrs.lua` est un fichier **du dépôt
  ELRS** qui ne peut tourner que dans l'interpréteur Lua **d'EdgeTX**, via l'API
  `luaCrossfireTelemetryPush/Pop()` (`edgetx/radio/src/lua/api_general.cpp`). Aucun nom de champ
  hardcodé — tout est négocié dynamiquement par 6 commandes CRSF génériques (`0x28`/`0x29`/`0x2B`/
  `0x2C`/`0x2D`/`0x2E`).
- **Fonctionnalités invisibles de l'autre côté** : VTX (menu générique côté ELRS, aucun capteur CRSF
  dédié côté EdgeTX) et Backpack (100 % interne à ELRS, sauf relais passif de télémétrie CRSF en MSP
  et canaux RC ordinaires en head-tracking) — vérifiés par recherche exhaustive à zéro résultat.
- **Désynchronisation de versions réelle** : le firmware RF physiquement présent sur le module interne
  de la GX10 est ExpressLRS 3.6.3 (usine), alors que le dossier `elrs/` du monorepo pointe 4.2.0-RC1 —
  tant qu'une mise à jour du module n'est pas faite, le code lu dans ce dépôt et le firmware qui tourne
  réellement ne sont pas la même version.

## 2. ELRS ↔ Betaflight — toujours via CRSF, plus un chemin direct alternatif

- Betaflight construit et envoie sa propre télémétrie CRSF (table commune avec EdgeTX) ; ELRS n'est
  qu'un tuyau RF entre les deux.
- **Chemin alternatif confirmé** : si le récepteur ELRS est utilisé **seul, sans contrôleur de vol**,
  chaque broche peut être configurée directement en sortie PWM/on-off/10kHz/DShot
  (`devServoOutput.cpp`, `edgetx.md` section 4.5) — Betaflight est alors complètement absent de la
  chaîne pour ces accessoires.
- Geofence (`maxDistanceFromHomeM`/`geofenceAction`) et retour auto (`BOXGPSRESCUE`) sont **entièrement
  internes à Betaflight** — ELRS ne fait que transporter l'état du switch comme n'importe quel canal
  AUX, aucune logique de vol côté ELRS.

## 3. Betaflight ↔ AM32/Bluejay — DShot + EDT, standard partagé et vérifié des 3 côtés

- **Deux canaux de télémétrie ESC possibles côté Betaflight**, confirmés dans son propre code :
  1. KISS ESC Telemetry Protocol (`sensors/esc_sensor.c`) — UART séparé, 115200 bauds, trame fixe 10
     octets (température, tension, courant, consommation, RPM, CRC).
  2. DShot bidirectionnel / Extended DShot Telemetry (`drivers/dshot.c`) — sur le même fil que la
     commande DShot, `dshot_decode_eRPM_telemetry_value()` + 8 types de trames étendues.
- **Betaflight référence littéralement le dépôt `bird-sanctuary/extended-dshot-telemetry`** dans son
  propre code (`drivers/dshot.c:228`) — le même organisme GitHub qui héberge le fork Bluejay de ce
  monorepo.
- **AM32** implémente les deux canaux (KISS **et** EDT, avec tension+courant en EDT) ; **Bluejay**
  n'implémente que l'EDT, sans tension ni courant (MCU EFM8 sans shunt courant exploité ici).
- Table d'encodage GCR **identique bit-à-bit** vérifiée entre AM32 et Bluejay — même standard, deux
  implémentations indépendantes (C/ARM vs assembleur 8051).
- **Point resté ouvert** : aucun pont explicite trouvé entre cette télémétrie ESC et la télémétrie
  CRSF envoyée à la radio — seul le chemin vers le **blackbox local** est confirmé (voir point 5).

## 4. Betaflight ↔ Betaflight-configurator — MSP, couplage le plus formalisé du monorepo

- Protocole MSP (v1/v2), API supportée 1.44 à 1.49 côté configurator.
- **Synchronisation vérifiée par un script CI dédié** côté configurator
  (`scripts/check-msp-codes.mjs`) qui compare directement `MSPCodes.ts` aux en-têtes du firmware
  (`msp_protocol.h`, `msp_protocol_v2_common.h`, `msp_protocol_v2_betaflight.h`) — le seul lien du
  monorepo qui soit *outillé* pour détecter une désynchronisation entre deux forks.
- **Absence confirmée** : aucune fonctionnalité de flashing/passthrough ESC (AM32/Bluejay) dans
  Betaflight-configurator — `MSP_SET_PASSTHROUGH` existe mais est marqué « Not used ». Le flashing de
  ces ESC passe par des outils externes au monorepo (ESC Configurator, Bluejay Configurator).
- Lien CRSF/ELRS limité à l'UI de réglage de liaison radio (binding phrase, UID ELRS) — aucun code
  partagé avec les dépôts EdgeTX/ELRS eux-mêmes.

## 5. Betaflight ↔ Blackbox-log-viewer — format versionné des deux côtés

- Format écrit par Betaflight (`blackbox/blackbox.c`, version d'en-tête `"H Data version:2"`), lu par
  le viewer (`flightlog_parser.js`, champ `dataVersion` qui change l'algorithme de décodage).
- Champ `eRPM[n]` : écrit par Betaflight sous condition `MOTOR_1_HAS_RPM`, reconnu nativement côté
  viewer — c'est le lien concret entre la télémétrie ESC (AM32/Bluejay, point 3) et sa visualisation
  après coup.
- Télémétrie de liaison radio (RSSI/LQ) rejouable via les modes de debug `RX_EXPRESSLRS_SPI`/
  `CRSF_LINK_STATISTICS_*`/`GHST` — même famille de données que celle décrite côté EdgeTX en 4.3,
  mais ici relue depuis un fichier plutôt qu'affichée en direct sur la radio.
- INAV également reconnu comme firmware alternatif par le parseur — le viewer n'est pas
  strictement lié à Betaflight seul.

## 6. Betaflight-configurator ↔ Blackbox-log-viewer — code vendorisé, pas qu'un lien

- **Fusion de code confirmée**, pas un simple lien de menu : Betaflight-configurator contient une
  copie **portée** du code de parsing du viewer (`decoders.ts`, `datastream.ts`, `fft.ts`,
  `chirp_bbl_parser.ts`, chacun commentant explicitement « Ported from
  betaflight-blackbox-log-viewer »), montée comme onglet interne (`BlackboxViewerTab.vue`).
- **Conséquence pour ce monorepo** : le dossier `blackbox-log-viewer/` autonome et cette copie portée
  dans `betaflight-configurator/` sont potentiellement **deux versions désynchronisées** du même
  code — à surveiller si l'un évolue sans que l'autre suive (aucun mécanisme de synchronisation
  automatique trouvé, contrairement au couplage MSP du point 4).

## Récapitulatif des points laissés ouverts (honnêtes, non comblés par approximation)

| Point ouvert | Où il apparaît |
|---|---|
| Lequel des deux chemins de code GPS Rescue (`gps_rescue_multirotor.c` vs `flight_plan_nav.c`) prime réellement sur cette version | fiche Betaflight, section 3 |
| Pont exact entre télémétrie ESC (DShot/KISS) et CRSF envoyé à la radio | fiches Betaflight, AM32 |
| L'encodeur rotatif de la GX10 comme source de canal mixeur | fiche EdgeTX (renvoi à `edgetx.md` 4.5) |
| Lequel des deux récepteurs ELRS (autonome vs via Betaflight) est effectivement câblé dans ce stack précis | fiche ELRS, section 3 |
