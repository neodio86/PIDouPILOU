# Fiche fork — EdgeTX

> Source de cette fiche : synthèse des vérifications déjà faites dans `edgetx.md` (sections 1 à 4.6)
> et `FICHES-EDGETX/`, plus `GX10-PRESENTATION.md` pour le matériel réel utilisé (RadioMaster GX10).
> Rien n'est réécrit depuis zéro ici — c'est un repositionnement du contenu déjà vérifié, vu du point
> de vue « croisement avec les autres forks ».

## 1. Identité

| Champ | Valeur | Source |
|---|---|---|
| Dépôt officiel | `EdgeTX/edgetx` | `SOURCES-MONOREPO.md` |
| Version snapshotée (branche `test`) | `v3.0.0-rc1` | `SOURCES-MONOREPO.md` |
| Version snapshotée (branche `dev`) | `v2.12.6` (stable) | `SOURCES-MONOREPO.md` |
| Dossier dans le monorepo | `edgetx/` | — |
| Matériel réel utilisé | RadioMaster GX10, STM32H750xB, 480 MHz | `GX10-PRESENTATION.md` |
| Build target | `gx10`, carte `rm-h750` | `GX10-PRESENTATION.md` |

## 2. Rôle fonctionnel

Firmware de la radio de commande (l'émetteur tenu en main). C'est la seule pièce du stack qui a une
interface humaine directe (écran tactile, sticks, switches, boutons RGB) — tout le reste du monorepo
tourne soit sur l'aéronef (ELRS RX, Betaflight, AM32/Bluejay), soit sur un ordinateur externe
(Betaflight-configurator, Blackbox-log-viewer).

Sa fonction centrale : lire les entrées physiques (sticks, switches, sliders, boutons), les faire
passer par un **mixeur** configurable (section 3 d'`edgetx.md`) pour produire jusqu'à
`MAX_OUTPUT_CHANNELS = 32` canaux internes, puis en extraire les 16 premiers pour les transmettre au
module RF (ELRS interne sur la GX10) au format CRSF.

## 3. Avec quels autres forks EdgeTX croise-t-il, et comment (vérifié)

### → ELRS (le plus direct, la totalité du lien RF passe par là)
- **Sens radio → aéronef** : EdgeTX envoie les canaux (`createCrossfireChannelsFrame()`,
  `pulses/crossfire.cpp`) et 3 commandes hardcodées (Bind, Ping, Model-ID-select) au format CRSF.
  Voir `edgetx.md` section 4.1.
- **Sens aéronef → radio (télémétrie)** : EdgeTX décode 38 capteurs CRSF (`crossfireSensors[]`),
  détaillés exhaustivement en section 4.3 d'`edgetx.md`.
- **Menu de configuration ELRS** : ne vit PAS dans le code EdgeTX — c'est `elrs.lua`, un script Lua
  **livré par le dépôt ELRS lui-même** mais exécuté par l'interpréteur Lua d'EdgeTX sur la radio.
  C'est le point de croisement le plus étroit entre les deux dépôts : un fichier qui appartient au
  dépôt ELRS mais qui ne peut fonctionner que grâce au moteur Lua + l'API
  `luaCrossfireTelemetryPush/Pop()` fournis par EdgeTX (`lua/api_general.cpp`). Voir section 4.1.
- **Firmware RF interne réellement présent sur le matériel** : ExpressLRS 3.6.3 (version d'usine,
  source officielle constructeur) — alors que le dossier `elrs/` du monorepo pointe la version
  4.2.0-RC1 sur `test`. Les deux ne sont donc **pas synchronisés** sur le matériel réel de
  l'utilisateur tant qu'une mise à jour du module RF interne n'est pas faite. Voir
  `GX10-PRESENTATION.md` section 3.

### → Betaflight (indirect, toujours via le protocole CRSF relayé par ELRS)
- EdgeTX ne parle jamais directement à Betaflight — tout transite par la liaison RF ELRS. Betaflight
  envoie de la télémétrie CRSF standard (même table `crossfireSensors[]`), avec un seul point où son
  propre texte apparaît tel quel côté EdgeTX : le capteur **Flight Mode**
  (`crsfFrameFlightMode()` côté Betaflight → affiché brut côté EdgeTX, sans traduction). Voir section
  4.2 d'`edgetx.md`.
- Les modes `BOXAUTOPILOT` et `BOXGPSRESCUE` de Betaflight (geofence, retour auto, section 4.6) sont
  pilotés depuis EdgeTX exactement comme n'importe quel canal AUX — aucune mécanique Lua ou
  EdgeTX spécifique à ces modes, c'est la chaîne switch→mixeur→canal→CRSF générique.
- Aucune télémétrie VTX ni Backpack ne transite par Betaflight vers EdgeTX (vérifié sections 4.2,
  4.4 — zéro occurrence du mot « vtx » ou « backpack » dans le code Betaflight CRSF).

### → AM32 / Bluejay (indirect, non vérifié dans le détail à ce stade de l'investigation)
- Si Betaflight relaie un jour de la télémétrie ESC (RPM/température renvoyés par AM32 ou Bluejay en
  DShot bidirectionnel) vers CRSF, EdgeTX l'afficherait via les capteurs déjà listés en section 4.3
  (`CF_RPM_ID`, `TEMP_ID` — capables de recevoir plusieurs sous-capteurs par trame, ce qui correspond
  bien à « un capteur par moteur »). **Non confirmé dans ce document** si Betaflight fait
  effectivement ce pont CRSF↔DShot-telemetry — à vérifier dans la fiche croisements.

### → Betaflight-configurator et Blackbox-log-viewer
- **Aucun lien direct trouvé.** Ce sont des outils PC qui parlent à Betaflight par USB/MSP ou qui
  lisent des fichiers de log — EdgeTX n'intervient à aucun moment dans ces deux chaînes.

## 4. Particularités à retenir pour comprendre les croisements

- EdgeTX ne connaît **que ce que le protocole CRSF transporte**. Tout ce qui n'est pas encodé dans
  une des 38 entrées de `crossfireSensors[]` (ou dans les 3 commandes hardcodées, ou relayé par le
  Lua générique) est **invisible** pour la radio, quel que soit le fork qui le produit en amont.
- C'est pour ça que VTX et Backpack (fonctionnalités bien réelles côté ELRS) n'existent nulle part
  dans le code EdgeTX : elles ne passent jamais par une trame CRSF que la radio sait interpréter.
- Point de vigilance pour la suite des recherches : tout nouveau capteur ou fonctionnalité ajouté
  côté Betaflight/AM32/Bluejay ne sera visible sur la radio EdgeTX que s'il est relayé explicitement
  en CRSF standard — jamais par un canal de communication parallèle propre à ces firmwares.
