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

**Commutation 6 états sans capteur** (`Modules/Commutation.asm`, 186 lignes, lu en entier) : chaque
transition (`comm1_comm2` à `comm6_comm1`) a une variante `_rev` pour le mode bidirectionnel (sens
inversé). Chaque transition coupe un FET de commutation, en active un autre, réapplique le PWM sur la
nouvelle phase, puis bascule le comparateur sur la phase à surveiller — tout sous interruptions
désactivées (`clr IE_EA` / `setb IE_EA`) pour éviter une commutation parasite.

**Nuance vérifiée sur le PWM « amorti »** (`Layouts/Base.inc:224-316`, macros de FET) : la PWM n'est
réellement **complémentaire avec insertion de temps mort** que si `DEADTIME != 0` (le FET de
commutation — « com » — et le FET de puissance — « pwm » — sont alors pilotés séparément,
`A_Pwm_Fet_On`/`A_Com_Fet_On` distincts) ; avec `DEADTIME == 0`, un seul FET est piloté par
transition (le FET « com » suit simplement l'inverse du FET « pwm », pas de vrai amorti). Le build
réel de la Matrix 1S (`A_X_5_96`, `DEADTIME=5`) est donc bien dans le cas **complémentaire amorti**,
mais ce n'est pas vrai pour tous les builds possibles de ce firmware (ex. `DEADTIME=0`).

**Séquence de démarrage** (`Bluejay.asm:594-1097`, lu en entier) : armement (consigne nulle pendant
~300 ticks de `Rcp_Stop_Cnt`, soit **~300 ms vérifié** dans `arming_wait`), puis `motor_start` avec
limite de puissance initiale = `Pgm_Startup_Power_Max`, boost de puissance minimal
(`Pgm_Startup_Power_Min`) appliqué dans l'ISR Timer1 tant que le moteur n'a pas démarré, boost
supplémentaire proportionnel au compteur de calages (`Startup_Stall_Cnt × 40`). Après 3 calages
consécutifs, retour à l'état armé (`exit_run_mode_is_stall` → `arming_begin`) plutôt que nouvelle
tentative immédiate.

## 3. Télémétrie ESC — uniquement DShot bidirectionnel, pas de canal série séparé

Pas d'UART exploité pour la télémétrie (MCU EFM8 8051) — **un seul mécanisme**, bit-bang sur le même
fil RC/DShot (`RTX_PIN`, défini par layout) :
- Fin de décodage DShot (routine Timer1) : si signal inversé (bidirectionnel) et télémétrie en
  attente, le pin bascule en sortie push-pull (`Isrs.asm:475-490`), Timer0 génère le signal bit par
  bit (`t0_int`, `Isrs.asm:41-82`) puis remet le pin en entrée open-drain.
- Construction du paquet (`dshot_tlm_create_packet`, `DShot.asm:231-348`, lu en entier) : calcul de
  l'e-period à partir du compteur de commutation, encodage 12 bits « eeem mmmmmmmm », checksum XOR
  inversé 4 bits, encodage GCR du mot 16 bits. **Détail d'implémentation vérifié** : la routine est
  découpée en 6 étapes avec retour anticipé possible à chaque étape
  (`Early_Return_Packet_Stage 0` à `5`) — pensé pour limiter le temps passé d'un coup dans cette
  routine et réduire l'interférence avec la commutation, plutôt qu'exécutée d'un seul bloc.
- **eRPM** par défaut, **Extended DShot Telemetry (EDT)** en alternance cyclique. **Cadencement
  mesuré sur le code réel** (`Modules/Scheduler.asm`, lu en entier) : le Timer2 positionne
  `Flag_16ms_Elapsed` toutes les 16 ms une fois armé à 48 MHz (32 ms avant armement/à 24 MHz,
  commentaire `t2_int`, `Isrs.asm:504-510`) ; un pas de l'ordonnanceur ne s'exécute que tous les 8
  passages (`SCHEDULER_COUNTER_DIVIDER_POW2 EQU 3`), soit **128 ms par pas, cycle complet de 8 pas =
  1024 ms** — et non 32/256 ms comme une version antérieure du firmware le faisait (voir section 6).
  Contenu précis des trames EDT (identifiants bas-niveau vérifiés dans le code) :
  - pas pairs (0/2/4/6) : trame « demag metric » (ID `0x0C`) si EDT active ;
  - pas 1 : trame « status » (ID `0x0E`) — démagnétisation max sur 0-15 (`(max-120)/9` plafonné) +
    drapeaux demag/desync/stall, remis à zéro après lecture ;
  - pas 3 : trame « debug1 » (ID `0x08`, valeur fixe `0x88`) — **stub non fonctionnel, confirmé** ;
  - pas 5 : trame « debug2 » (ID `0x0A`, valeur fixe `0xAA`) — **stub non fonctionnel, confirmé** ;
  - pas 7 : trame « température » (ID `0x02`), lue sur l'ADC interne, formule différente selon 1S ou
    2S+ (`Pgm_Power_Rating`, obligatoirement 1S sur BB51).
  - **Correction vérifiée** : chaque pas impair relance une conversion ADC (`Restart_Adc`), pas
    seulement le pas 7.
- **Confirmé absent, et expliqué au niveau registre** : `Initialize_Adc` (`Layouts/Base.inc:326-356`)
  câble `ADC0MX` en dur sur l'entrée capteur de température interne (`#10h`) — **il n'existe aucun
  canal ADC pour la tension** dans ce firmware, pas seulement « jamais lu en pratique ». La broche
  « Vn » visible dans le tableau de brochage (`Layouts/BB51/A.inc:30`, `V_Mux`) n'est câblée que comme
  référence du **comparateur** BEMF (point neutre virtuel du moteur, `Set_Comparator_Phase_A/B/C`,
  `Base.inc:132-156`, uniquement sur BB2 — absent du multiplexage BB51), jamais comme entrée ADC. Donc
  **tension et courant ne sont jamais transmis** par Bluejay — contrairement à AM32 qui envoie les
  deux — pour une raison matérielle/structurelle, pas un simple choix logiciel non implémenté.
- Particularité de sécurité : un « safety arm » peut bloquer le démarrage moteur tant que la
  télémétrie étendue n'est pas confirmée active (`Pgm_Safety_Arm`, `Bluejay.asm:693-702`,
  `Settings/BluejaySettings.asm:50` — **désactivé par défaut**, bit 0 = exiger l'EDT pour armer) —
  absent de BLHeli_S d'origine.
- **Persistance de l'EDT en mode turtle (vérifié)** : `exit_run_mode` désactive l'EDT
  (`clr Flag_Ext_Tele`) à chaque arrêt du moteur, **sauf** si `Flag_User_Reverse_Requested` est actif
  (posé par les commandes DShot 20/21) — c'est ce qui permet au retournement (« turtle mode ») de
  garder la télémétrie étendue active pendant le flip, au lieu de la couper comme un arrêt normal.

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

## 6. Mise à jour par rapport à la version réelle du dépôt (v0.21.1-RC1)

> Un document utilisateur (« Bluejay v0.19.2 – synthèse de Bluejay.asm ») avait été fourni pour ce
> firmware, décrivant une version antérieure (v0.19.2, commit `b803b8d`, 26/02/2023) et une
> structure de fichier différente (1 seul fichier `Bluejay.asm` de 4 676 lignes). **Tout le code
> réellement présent sur `test` a maintenant été lu en entier** (`src/Bluejay.asm`, 1 120 lignes, et
> les 14 fichiers `src/Modules/*.asm` + `Settings/BluejaySettings.asm`, 5 540 lignes au total,
> v0.21.1-RC1, commit `d47149e5`/`1b0802d`) et cette section remplace la confrontation précédente par
> une synthèse vérifiée directement sur ce code, pas sur le document externe.

### 6.1 Carte du dépôt réel (modulaire, pas monolithique)

| Fichier | Lignes | Contenu (lu en entier) |
|---|---|---|
| `Bluejay.asm` | 1120 | Table de brochage par layout (A-Z, BB1/BB2/BB51), programme principal : init MCU, détection DShot300/600, armement, démarrage, boucle `run1`-`run6`, sortie, reset |
| `Modules/Isrs.asm` | 635 | Les 7 routines d'interruption : Timer0 (télémétrie bit-bang), Timer1 (décodage DShot + PWM), Timer2 (timeout 16/32 ms), Timer3 (timing de commutation), Int0 (capture DShot), Int1 (sync trame), PCA (vide, `reti` seul) |
| `Modules/Timing.asm` | 859 | Calcul de la période de commutation (moyenne glissante), avance de commutation (15°/22,5°/30° selon réglage), lecture du comparateur BEMF avec intégrité, timeout de recherche du passage par zéro |
| `Modules/DShot.asm` | 585 | Détection du niveau DShot, traitement des commandes, construction + encodage GCR du paquet de télémétrie |
| `Modules/Commutation.asm` | 185 | Les 6 transitions de commutation + leurs variantes inversées (bidirectionnel) |
| `Modules/Scheduler.asm` | 370 | Ordonnanceur 8 pas × 128 ms (1024 ms/cycle) : température, trames EDT |
| `Modules/Eeprom.asm` | 293 | Lecture/écriture de l'« EEPROM » (segment de flash), tag de layout (48 octets), mélodie (140 octets réservés) |
| `Modules/Fx.asm` | 347 | Attentes millisecondes, bips, mélodie de démarrage, LED |
| `Modules/Settings.asm` | 207 | Valeurs par défaut, décodage des réglages en variables de travail |
| `Modules/Macros.asm` | 343 | Macros matérielles (FET, PWM, comparateur…), par layout |
| `Modules/Common.asm` | 261 | Sélection du layout/MCU, table d'interruptions, macros d'horloge/flash |
| `Modules/Power.asm` | 134 | Limite de PWM par régime (bas et haut) |
| `Modules/Enums.asm` | 68 | Constantes (types MCU, fréquences PWM, codes de commande DShot) |
| `Modules/Codespace.asm`, `Modules/McuOffsets.asm` | 49 + 34 | Segments mémoire et décalages MCU |
| `Settings/BluejaySettings.asm` | 50 | Valeurs par défaut des réglages programmables |

### 6.2 Écarts vérifiés avec le document fourni (v0.19.2)

| Élément | Document (v0.19.2) | Dépôt réel (v0.21.1-RC1) | Vérifié |
|---|---|---|---|
| Cadencement de l'ordonnanceur | 32 ms/pas, cycle 256 ms | **128 ms/pas, cycle 1024 ms** | `Scheduler.asm:30-64` (constante `SCHEDULER_COUNTER_DIVIDER_POW2 EQU 3`) |
| `Startup power min/max` | 51 / 25 | **21 / 5** | `BluejaySettings.asm:43,46` |
| Réglage `Safety arm` | Absent | Présent, **désactivé par défaut** | `BluejaySettings.asm:50` |
| Taille de la mélodie | 128 octets | **140 octets réservés en flash** (`MELODY_SIZE`), dont 4 d'en-tête + 124 utiles (62 paires) | `Eeprom.asm:36`, `Fx.asm:258-307` |
| Restart ADC en fin de pas d'ordonnanceur | Implicite pas 7 seulement | **Chaque pas impair** relance l'ADC (`Restart_Adc`), pas seulement le pas 7 | `Scheduler.asm:251,267,283,365-370` |
| Codes de commande DShot (1-5, 7-14, 20-21) | Identiques | **Identiques**, plus `CMD_ESC_INFO EQU 6` (non traité par `dshot_cmd_check` dans le code lu — aucune action associée trouvée) | `Enums.asm:54-68`, `DShot.asm:79-216` |
| `Direction`/`Comm timing`/`Demag comp`/`Braking strength`/`Beacon delay` par défaut | 1 / 4 / 2 / 255 / 10 min | **Identiques** | `BluejaySettings.asm:34-37,49` |
| `Temperature protection` par défaut | 140 °C (nuancé par le document lui-même) | **0 = désactivée** | `BluejaySettings.asm:38` |

### 6.3 Confirmé exact malgré l'écart de version

- Nommage des builds (`A_X_5_96` = layout A, MCU X=BB51, temps mort 5, PWM 96 kHz) — `Makefile:12-18,106`.
- Absence de tension/courant en télémétrie, principe BEMF 6 états, PWM toujours amortie.
- Armement par consigne nulle ~300 ticks (`arming_wait`, confirmé ~300 ms par le pas de boucle).

**Non trouvé / à vérifier** : la version exacte flashée sur les ESC physiques de la Matrix 1S n'est
confirmée par aucune lecture d'EEPROM réelle (`ESC Configurator`) — le dépôt donne la version
*source*, pas la version *flashée à l'usine* (BetaFPV peut avoir programmé d'autres valeurs). Les
points suivants, propres à Betaflight, n'ont pas été re-vérifiés dans ce monorepo cette session :
`dshot_bidir`/`motor_poles` corrects pour lire le régime, et le moment exact où Betaflight envoie la
commande EDT (13) à l'armement (`fc/core.c`).

### 6.4 Lecture complémentaire — fichiers restants (`Macros.asm`, `Codespace.asm`, `McuOffsets.asm`,
`Layouts/BB51/A.inc`, `Layouts/Base.inc`), couverture 100 % du code Bluejay de ce dépôt

Avec ces 5 fichiers, **l'intégralité du code source Bluejay présent dans ce monorepo a été lue**
(programme principal + 14 modules + réglages + le fichier de layout `A` pour BB51, utilisé par le
build `A_X_5_96` de la Matrix 1S, + sa base commune `Base.inc`).

- **Horloge de la télémétrie bit-bang, indépendante du débit DShot** (`Macros.asm:30-49`, lu en
  entier) : les délais GCR sont calculés à partir de l'horloge MCU réelle (24,5 MHz avant armement /
  49 MHz après), pas d'une constante fixe — ce qui explique pourquoi la télémétrie reste fiable aussi
  bien en DShot300 qu'en DShot600.
- **Pourquoi la construction du paquet de télémétrie est découpée en 6 étapes** (confirmé
  structurellement, pas seulement par commentaire) : la macro `Early_Return_Packet_Stage`
  (`Macros.asm:79-94`) fait sortir la routine dès que `Flag_Timer3_Pending` passe à 1, pour rendre la
  main à la commutation — mécanisme explicite de coopératif, pas un simple découpage arbitraire.
- **Brochage réel du build Matrix 1S** (`Layouts/BB51/A.inc`, lu en entier) : `RTX_PIN` sur `P0.5`,
  comparateur sur le port 0, polarité PWM non inversée, polarité FET de commutation non inversée, PWM
  côté bas (`low`) — cohérent avec le nommage de build `A_X_5_96`.
- **Table des décalages mémoire par MCU** (`Codespace.asm`, `McuOffsets.asm`, lus en entier) :
  emplacements fixes en flash pour le vecteur de reset, le segment « EEPROM » émulé, le tag de layout,
  le tag MCU, le nom et la mélodie — différents entre BB51 (`CSEG_EEPROM=3000h`,
  `CSEG_BOOT_START=0F000h`) et BB1/BB21 (`CSEG_EEPROM=1A00h`, `CSEG_BOOT_START=1C00h`) ; confirme que
  le bootloader et l'EEPROM sont à des adresses fixes et différentes selon la puce, information utile
  si un flashage bas niveau (hors DShot) devait être envisagé.
