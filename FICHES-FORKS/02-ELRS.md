# Fiche fork — ExpressLRS (ELRS)

> Source : synthèse des vérifications faites cette session (`edgetx.md` sections 4.1, 4.4, 4.5) plus
> lecture complète de `elrs/src/lib/Backpack/devBackpack.cpp` (520 lignes) et
> `elrs/src/lib/ServoOutput/devServoOutput.cpp`.

## 1. Identité

| Champ | Valeur | Source |
|---|---|---|
| Dépôt officiel | `ExpressLRS/ExpressLRS` | `SOURCES-MONOREPO.md` |
| Version snapshotée (`test`) | `4.2.0-RC1` | `SOURCES-MONOREPO.md` |
| Version snapshotée (`dev`) | `4.1.0` | `SOURCES-MONOREPO.md` |
| Firmware réellement sur le matériel GX10 (module RF interne) | ExpressLRS 3.6.3 (usine) | `GX10-PRESENTATION.md` |
| Dossier dans le monorepo | `elrs/` | — |

## 2. Rôle fonctionnel

Protocole et firmware de liaison radio longue portée. Dans ce stack, ELRS joue sur deux rôles
physiquement différents qui cohabitent dans le même dépôt :
- **Côté émetteur (TX)** : tourne sur le module RF interne de la GX10 (`tx_main.cpp`), reçoit les
  canaux depuis EdgeTX en interne et les transmet en RF.
- **Côté récepteur (RX)** : tourne sur le récepteur embarqué dans l'aéronef (`rx_main.cpp`), reçoit
  la RF et restitue soit des canaux CRSF vers un contrôleur de vol (Betaflight), soit directement des
  sorties PWM/servo si le récepteur est utilisé seul (`devServoOutput.cpp`, voir section 3 ci-dessous).

## 3. Avec quels autres forks ELRS croise-t-il, et comment (vérifié)

### → EdgeTX (le plus étroit)
- Transport du protocole CRSF dans les deux sens (canaux montants, télémétrie descendante) —
  entièrement documenté `edgetx.md` sections 4.1-4.3.
- Le menu de configuration ELRS (`elrs/src/lua/elrs.lua`, 967 lignes) est un fichier **du dépôt ELRS**
  mais qui tourne **dans l'interpréteur Lua d'EdgeTX** — un script générique de rendu de menu basé sur
  6 commandes CRSF (`0x28`/`0x29`/`0x2B`/`0x2C`/`0x2D`/`0x2E`), sans aucun nom de champ hardcodé (tout
  est négocié dynamiquement avec le module RF). C'est le point de couplage le plus fort entre les
  deux dépôts : retirer EdgeTX rend ce fichier inutilisable, retirer ELRS le vide de tout contenu
  (aucun champ à afficher).
- **VTX** : pas de capteur CRSF dédié ; apparaît côté ELRS comme un sous-menu générique
  (« VTX Administrator », vu dans `elrs/src/lua/mockup/elrsmock.lua`) piloté par les mêmes 6
  commandes — jamais une valeur de capteur remontée.
- **Backpack** : fonctionnalité 100 % interne à ELRS (`devBackpack.cpp`), invisible depuis EdgeTX sauf
  sous forme de (a) télémétrie CRSF relayée passivement en MSP vers le module Backpack
  (`sendCRSFTelemetryToBackpack()`), et (b) canaux RC ordinaires en head-tracking
  (`headtrackPublishChannelsToEdgeTX()`, qui envoie une trame `RC_CHANNELS_PACKED` standard — EdgeTX
  ne sait pas qu'elle vient d'un Backpack).

### → Betaflight (le plus important pour le vol)
- Transport des mêmes trames CRSF, mais ELRS ici est un simple tuyau : les 38 capteurs de
  `crossfireSensors[]` sont décodés côté EdgeTX, pas produits par ELRS lui-même — c'est Betaflight qui
  les construit et les envoie en aval sur la liaison série vers le module ELRS RX, qui les transmet
  tels quels en RF.
- **Récepteur ELRS autonome sans contrôleur de vol** (`devServoOutput.cpp`, 504 lignes, enum
  `eServoOutputMode` complet) : chaque broche du récepteur peut directement produire une sortie PWM
  servo (50-400 Hz), un signal 10 kHz dimmable, un on/off numérique, ou du DShot — **sans passer par
  Betaflight du tout**. C'est un chemin alternatif : soit le récepteur alimente un contrôleur de vol
  Betaflight qui gère lui-même les sorties moteur/servo, soit le récepteur pilote directement des
  accessoires (gimbal, LED, etc.) sans contrôleur de vol intermédiaire. Voir `edgetx.md` section 4.5.
- **GPS Rescue / Autopilot / geofence** (`BOXAUTOPILOT`, `BOXGPSRESCUE`) : entièrement du code
  Betaflight — ELRS ne fait que transporter l'état du switch comme n'importe quel canal AUX, aucune
  logique de geofence ou de retour côté ELRS. Voir `edgetx.md` section 4.6.

### → AM32 / Bluejay
- Si le récepteur ELRS pilote directement un moteur en DShot via `devServoOutput.cpp`
  (`somDShot`/`somDShot3D`), c'est AM32 ou Bluejay qui reçoit ce signal côté ESC — **chemin RX
  autonome sans Betaflight**. Si un contrôleur de vol Betaflight est utilisé à la place (cas le plus
  courant), c'est Betaflight qui génère le DShot vers l'ESC, et ELRS RX ne fait alors que remonter des
  canaux CRSF au contrôleur de vol, sans toucher aux ESC. **Lequel des deux chemins est utilisé dans
  ce stack précis (PIDouPILOU) n'a pas été confirmé** — dépend du câblage réel du build.

### → Betaflight-configurator / Blackbox-log-viewer
- Aucun lien direct trouvé. Ces outils ne parlent qu'à Betaflight (MSP) ou qu'à des fichiers de log,
  jamais directement à ELRS.

## 4. Particularités à retenir pour comprendre les croisements

- ELRS est le seul fork qui a une présence physique **des deux côtés de la liaison radio** (TX dans
  la radio, RX dans l'aéronef) — c'est le pont obligé entre tout ce qui est « dans la main » (EdgeTX)
  et tout ce qui est « dans les airs » (Betaflight, AM32/Bluejay).
- Deux chemins de configuration coexistent pour les accessoires : via Betaflight (si un contrôleur de
  vol est présent) ou directement sur les broches du récepteur ELRS (`devServoOutput.cpp`, si le
  récepteur est utilisé seul). Le choix du bon chemin pour chaque accessoire (gimbal/LED/module) doit
  se décider au niveau du câblage physique, pas seulement du logiciel.

## 5. Checklist pratique GX10 + Matrix 1S 3IN1 (document fourni, 19/12/2026)

| Point | Détail | Vérifié dans ce monorepo ? |
|---|---|---|
| Version ELRS module ↔ récepteur | Doit être la même version majeure (3.x ↔ 3.x ou 4.x ↔ 4.x) ; le récepteur de la Matrix est livré en 3.4.3 (mise à jour par Wi-Fi ou passerelle Betaflight) | Version livrée (3.4.3) = donnée du document fourni, non vérifiable dans ce monorepo (firmware de récepteur, pas de dépôt) |
| Bande RF | Module bi-bande du GX10 réglé sur 2,4 GHz ; le récepteur de la Matrix ne fonctionne qu'en 2,4 GHz | Cohérent avec `GX10-PRESENTATION.md` section 11.3 (bi-bande, une seule bande active à la fois) |
| Armement par interrupteur dédié | Exige ELRS **4.x** sur le module — sinon EdgeTX force l'armement sur CH5 | **Vérifié** (`telemetry/crossfire.cpp:404-418`, voir `edgetx.md` section 4.1) : avec le module interne du GX10 en ELRS 3.x, l'armement bascule automatiquement sur CH5 |
| Ratio de télémétrie | Réglable dans le script Lua ExpressLRS (`elrs.lua`, menu dynamique, voir section 1 ci-dessus) | Mécanisme de réglage confirmé (menu Lua générique) ; valeur à choisir selon le besoin, non prescrite par le code |
