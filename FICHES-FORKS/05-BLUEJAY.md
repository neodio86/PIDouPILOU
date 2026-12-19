# Fiche fork — Bluejay (firmware ESC)

> Source : rapport d'investigation détaillé produit par un agent dédié cette session, citations
> file:line systématiques (`Bluejay.asm`, `Modules/DShot.asm`, `Modules/Scheduler.asm`,
> `Modules/Isrs.asm`, comparaison croisée avec AM32 et Betaflight).

## 1. Identité

| Champ | Valeur | Source |
|---|---|---|
| Nom | Bluejay | `Bluejay.asm:382` (tag EEPROM `"Bluejay (.1 RC1)"`) |
| Dépôt officiel | `bird-sanctuary/bluejay` | `SOURCES-MONOREPO.md` |
| Version snapshotée | `v0.21.1-RC1` | `SOURCES-MONOREPO.md` |
| Révision firmware (code) | 0.21 (`EEPROM_FW_SUB_REVISION EQU 21`) | `Bluejay.asm:330-331` |
| Révision layout EEPROM | 208 | `Bluejay.asm:332` |
| Licence | GPL-3.0 | `COPYING` |
| Langage | **Assembleur 8051 pur** (Keil A51/AX51) — aucun fichier `.c`/`.h` | `Makefile:16-20` |
| Cibles MCU | SiLabs EFM8 BB21, BB51 (BB10/« L layout » déprécié) | `README.md` |

**Origine du fork** : Bluejay est un fork de **BLHeli_S** (Steffen Skaug), lui-même d'abord re-nommé
« Bluejay » par Mathias Rasmussen, puis **détaché une seconde fois** par l'organisation
`bird-sanctuary` (ce dépôt) pour disposer de ses propres outils GitHub — trois strates d'auteurs
visibles dans chaque en-tête de fichier (Mosquera / Rasmussen / Skaug). Changement de fond : BLHeli_S
supportait aussi des protocoles analogiques (PPM/Oneshot/Multishot) ; Bluejay les a retirés pour
devenir **exclusivement DShot** (`CHANGELOG.md`, « Remove legacy (non-DShot) protocols »).

**Point de vigilance documenté par l'agent** : le `CHANGELOG.md` s'arrête à la version 0.16.2 et
annonce explicitement son propre abandon (« This Changelog will thus not be continuted anymore »).
Il ne reflète donc pas la version réelle actuelle (0.21) — les notes de version GitHub font foi, non
consultables depuis ce dépôt local.

## 2. Rôle fonctionnel

Firmware ESC brushless, protocole d'entrée **exclusivement DShot**. Le commentaire d'en-tête mentionne
DShot150/300/600, mais **vérifié en code** : seuls DShot300 et DShot600 sont réellement testés et
armés (`setup_dshot`, `Bluejay.asm:563-592`) — DShot150 a été retiré depuis son ajout en version 0.8,
aucune trace dans le code actuel. Mode bidirectionnel (« 3D ») avec commandes dédiées
(`CMD_BIDIR_ON`/`CMD_BIDIR_OFF`). PWM de commutation sélectionnable 24/48/96 kHz. Mode « turtle »
(retournement) et réglage de force de freinage.

## 3. Télémétrie ESC — uniquement DShot bidirectionnel, pas de canal série séparé

Pas d'UART exploité pour la télémétrie (MCU EFM8 8051) — **un seul mécanisme**, bit-bang sur le même
fil RC/DShot (`RTX_PIN`, défini par layout) :
- Fin de décodage DShot (routine Timer1) : si signal inversé (bidirectionnel) et télémétrie en
  attente, le pin bascule en sortie push-pull (`Isrs.asm` ~472-488), Timer0 génère le signal bit par
  bit puis remet le pin en entrée open-drain.
- Construction du paquet (`dshot_tlm_create_packet`, `DShot.asm:231-348`) : calcul de l'e-period à
  partir du compteur de commutation, encodage 12 bits « eeem mmmmmmmm », checksum XOR inversé 4 bits,
  encodage GCR du mot 16 bits.
- **eRPM** par défaut, **Extended DShot Telemetry (EDT)** en alternance cyclique (ordonnanceur à 8
  étapes de 128 ms) : trame « demag metric », trame « status » (flags démag/désync/stall), trames
  debug1/debug2 (**stubs figés, non fonctionnels, valeurs codées en dur**), trame **température**
  (lue sur l'ADC interne), trame enable/disable EDT.
- **Confirmé absent** (recherche exhaustive, aucune occurrence) : **tension et courant ne sont jamais
  transmis** par Bluejay — contrairement à AM32 qui envoie les deux.
- Particularité de sécurité : un « safety arm » peut bloquer le démarrage moteur tant que la
  télémétrie étendue n'est pas confirmée active (`Pgm_Safety_Arm`, `Bluejay.asm:693-702`) — absent de
  BLHeli_S d'origine.

## 4. Points de croisement avec le reste du monorepo (confirmés)

### → AM32 — même standard EDT, deux implémentations indépendantes
Voir fiche AM32 section 4. Confirmé des deux côtés : table GCR identique, même schéma de
signalisation enable/disable EDT. Différence : AM32 a un canal KISS série en plus (absent chez
Bluejay) et envoie tension/courant en EDT (Bluejay non).

### → Betaflight — format EDT directement référencé dans le code Betaflight
`betaflight/src/main/drivers/dshot.c:228` cite **littéralement** l'URL
`https://github.com/bird-sanctuary/extended-dshot-telemetry` — le même organisme GitHub qui héberge
ce fork de Bluejay. Le décodeur Betaflight reconnaît 8 types de trames étendues
(`DSHOT_TELEMETRY_TYPE_eRPM/TEMPERATURE/VOLTAGE/CURRENT/DEBUG1/DEBUG2/DEBUG3/STATE_EVENTS`) — famille
identique à celle produite par Bluejay (et AM32). Le décodage GCR 16 bits côté Betaflight correspond
exactement à l'encodage de `dshot_12bit_encode` (`DShot.asm:360-440`). Bluejay n'utilise jamais le
canal KISS série que Betaflight décode par ailleurs pour AM32.

### → Betaflight-configurator — aucun lien de flashing trouvé
Recherche confirmée négative côté Betaflight-configurator (`MSP_SET_PASSTHROUGH` marqué « Not used »).
Le flashing/configuration de Bluejay passe par des outils **externes à ce monorepo** : ESC
Configurator (PWA) et Bluejay Configurator (standalone), cités dans le README mais absents de ce
dépôt. Flash série alternatif via script `tools/efm8load.py` + cible Makefile `efm8load`.

## 5. Particularités notables

- Build dépendant d'un outillage propriétaire Keil C51 (AX51/LX51/Ohx51 sous Wine) — contrainte de
  build absente des autres firmwares C modernes du monorepo (AM32, Betaflight, EdgeTX).
- Deux dépôts historiques du nom « Bluejay » à ne pas confondre (`mathiasvr/bluejay` original vs
  `bird-sanctuary/bluejay`, ce dépôt) — le CHANGELOG garde la trace de l'ancien, pas du nouveau.
- Changelog généré via `npx mathiasvr/generate-changelog`, autre trace de l'héritage historique.

## 6. Document fourni (synthèse de « Bluejay.asm » v0.19.2) — écart de version avec ce dépôt

> Un document utilisateur (« Bluejay v0.19.2 – synthèse de Bluejay.asm ») a été fourni pour ce
> firmware. **Écart constaté et vérifié par lecture directe du code** (`bluejay/src/`, commit
> `d47149e5` / tag `v0.21.1-RC1`, confirmé section 1 ci-dessus) : le document décrit **une version
> antérieure et une structure de fichier différente** de celle réellement présente sur `test`.

| Point | Document fourni | Dépôt réel (`test`, v0.21.1-RC1) |
|---|---|---|
| Version | v0.19.2, commit `b803b8d`, 26/02/2023 | v0.21.1-RC1 (voir section 1) |
| Structure du fichier | 1 seul fichier `Bluejay.asm`, **4 676 lignes**, tout le firmware dedans | `src/Bluejay.asm` = **1 120 lignes** (programme principal) + 14 fichiers `src/Modules/*.asm` (ex. `DShot.asm`, `Commutation.asm`, `Isrs.asm`, `Scheduler.asm`, `Timing.asm`, `Eeprom.asm`, `Settings.asm`…), **5 490 lignes** au total dans `Modules/` |
| Conséquence | Tous les numéros de ligne du document (ex. « commutation lignes 1987-2968 ») | **ne correspondent à aucun emplacement du code actuel** — le code a été réorganisé en modules entre ces deux versions |

**Donc :** les numéros de ligne cités par le document ne sont pas réutilisables ici. Seul le contenu
conceptuel a été confronté au code actuel (`Modules/Enums.asm`, `Settings/BluejaySettings.asm`,
`Modules/DShot.asm`, lus directement) :

| Élément du document | Toujours vrai en v0.21.1-RC1 ? | Vérification |
|---|---|---|
| Commutation 6 états, sans capteur (BEMF), séquence 15°/15°/7,5°/22,5° | Non revérifié ligne à ligne (module `Commutation.asm` non lu en entier cette session) — **non contredit** par ce qui a été lu | — |
| Codes des commandes DShot (1-5 bips, 6 info ESC, 7/8 sens, 9/10 bidir, 12 sauvegarde, 13/14 EDT, 20/21 sens temporaire) | **Oui, identique** | `Modules/Enums.asm:54-68` — correspondance exacte, y compris `CMD_ESC_INFO EQU 6` (absent du tableau du document) |
| `Direction` défaut = 1 (normal) | Oui | `BluejaySettings.asm:34` |
| `Comm timing` défaut = 4 | Oui | `BluejaySettings.asm:35` |
| `Demag comp` défaut = 2 | Oui | `BluejaySettings.asm:36` |
| `Braking strength` défaut = 255 (100 %) | Oui | `BluejaySettings.asm:49` |
| `Beacon delay` défaut = 10 min | Oui (valeur 4 = 10 m) | `BluejaySettings.asm:37` |
| `Temperature protection` défaut = 140 °C | **Non** — défaut réel = **0 = désactivée** (le document le notait déjà lui-même comme nuance : « désactivée par défaut dans le code actuel ») | `BluejaySettings.asm:38`, `DEFAULT_PGM_ENABLE_TEMP_PROT EQU 0` |
| `Startup power min/max` défaut = 51 / 25 | **Non — changé** : défaut réel = **21 / 5** | `BluejaySettings.asm:43,46` |
| Réglage `Safety arm` (bloque le démarrage tant que l'EDT n'est pas confirmée active) | **Absent du document** (ajout postérieur à v0.19.2) | `BluejaySettings.asm:50`, déjà documenté section 3 de cette fiche (`Pgm_Safety_Arm`) |

**Conclusions du document à prendre avec cette réserve de version**, reprises telles quelles mais
non re-vérifiées ligne à ligne sur le code actuel : principe de commutation BEMF/PWM amortie,
mécanisme de télémétrie DShot bidirectionnel (régime + EDT température/statut/debug toutes les
256 ms), absence de tension/courant en EDT (cohérent avec la section 3 ci-dessus, vérifiée
indépendamment), et les points projet suivants :

| Sujet | Conséquence pour le projet | Statut |
|---|---|---|
| `dshot_bidir` et `motor_poles` doivent être corrects côté Betaflight pour lire le régime | Prérequis des tests 1.4/2.1 du protocole de diagnostic | Non re-vérifié sur ce dépôt cette session |
| Betaflight n'envoie la commande EDT (13) qu'à l'armement (`fc/core.c`) → température ESC indisponible moteurs désarmés | Confirme qu'elle reste en annexe du bilan de vol | Cohérent avec la logique EDT vue section 3 ; fichier `fc/core.c` non relu cette session |
| Sens de rotation corrigible sans PC via les commandes DShot 7/8 puis 12 (onglet Moteurs/CLI Betaflight) | Piste de correction depuis la radio | Confirmé par les codes de commande (tableau ci-dessus) |
| Armement de l'ESC : consigne nulle ~300 ms avant de pouvoir tourner | Le diagnostic doit envoyer une consigne nulle ≥ 300 ms avant le premier test | Non re-vérifié (valeur du document, module `Isrs.asm`/état `arming_wait` non relu) |

**Non trouvé / à vérifier** : la version exacte flashée sur les ESC physiques de la Matrix 1S n'est
confirmée par aucune lecture d'EEPROM réelle (`ESC Configurator`) — le dépôt donne la version
*source*, pas la version *flashée à l'usine* (BetaFPV peut avoir programmé d'autres valeurs, le
document fourni le signalait déjà).
