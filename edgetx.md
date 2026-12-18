# EdgeTX — explications et simplifications du code

Ce fichier est la destination unique, à partir de maintenant, de toute explication ou
simplification du code source du firmware EdgeTX (submodule `edgetx`, branche `test`,
version intégrée **`v3.0.0-rc1`** "Milky Way"). Les autres documents EdgeTX gardent leur rôle propre :

- `EDGETX-ANALYSE.md` — vue d'ensemble du dépôt (tailles, grandes fonctions).
- `EDGETX-ARBRE.md` — arbre du dépôt dossier par dossier, avec pertinence pour le setup GX10 + ELRS.
- `FAMILLE-EDGETX.md` — comparatif matériel entre les 62 appareils supportés (écrans, puces, bugs).
- **`edgetx.md` (ce fichier)** — explication et simplification du **fonctionnement du code**
  lui-même : architecture interne, rôle de chaque partie, comment les parties s'articulent.

---

## 1. Architecture de `radio/src/` — les 18 grandes parties

Le firmware (`radio/src/`) se répartit en 18 zones fonctionnelles, vérifiées par lecture directe
du code (pas de supposition sur un nom de dossier).

### 1.1 `boards/` — code partagé par carte électronique
Dossiers par carte : `rm-h750`, `jumper-h750`, `helloradio-h750`, `senduwing-h750`, `generic_h5`,
`generic_stm32`, plus `hw_defs/` (62 fichiers JSON de définition matérielle par appareil, déjà
exploités en détail dans `FAMILLE-EDGETX.md`).

### 1.2 `targets/` — code spécifique à chaque appareil commercialisé
17 dossiers par appareil/famille (`gx10`, `gx15`, `pa01`, `pl18`, `st16`, `horus`, `tx16smk3`...),
plus `common/` (code partagé par toutes les cibles) et `simu/` (simulateur PC — permet de compiler
EdgeTX en exécutable Windows/Linux/Mac sans radio physique, utilisé par EdgeTX Companion).

### 1.3 `drivers/` — pilotes de puces génériques
24 fichiers, indépendants de la carte : pilotes IMU (`icm42607C.h`, `sc7u22.h`, `lsm6ds.h`),
réutilisés tels quels par plusieurs cibles. Différent de `boards/` et `targets/` qui eux
contiennent le câblage (quelle puce, sur quel bus) propre à chaque appareil.

### 1.4 `hal/` — couche d'abstraction matérielle (HAL)
33 fichiers : interfaces génériques que chaque carte implémente concrètement — `gpio.h`,
`i2c_driver.h`, `adc_driver.cpp`, `switch_driver.cpp`, `imu.cpp`, `module_port.cpp`,
`rotary_encoder.h`, `usb_driver.cpp`. `hal/eeprom/` gère le stockage non-volatile des anciennes
radios sans carte SD.

**Différence `drivers/` vs `hal/`** : `hal/` définit le contrat ("comment lire un capteur IMU"),
`drivers/` fournit l'implémentation pour une puce précise, `boards/`/`targets/` branchent cette
implémentation au bon bus I2C et à la bonne adresse pour l'appareil concerné.

### 1.5 `gui/` — interface utilisateur, deux familles
- `gui/128x64`, `gui/212x64` : interface monochrome (anciennes radios à faible résolution).
- `gui/colorlcd/` : interface couleur moderne, basée sur le moteur graphique **LVGL**
  (`LvglWrapper.cpp`, `lv_conf.h`), avec ses propres sous-dossiers `model/`, `setup_menus/`,
  `mainview/`, `libui/`, `controls/`, `layouts/`. C'est le dossier où vit la refonte UI "Milky Way",
  et celui où se trouve le bug PA01 documenté dans `BUG-PA01-TACTILE.md`.
- `gui/common/`, `gui/navigation/` : partagés entre les deux familles (dont le nouveau menu rapide
  à deux niveaux).

### 1.6 `pulses/` — protocoles RF, côté émission
40 fichiers, un par protocole : `crossfire.cpp`, `ghost.cpp`, `multi.cpp`, `afhds2.cpp`/
`afhds3.cpp` (Flysky), `dsm2.cpp`/`dsmp.cpp` (Spektrum), `pxx1.cpp`/`pxx2.cpp` (FrSky),
`sbus.cpp`, `ppm.cpp`. Uniquement la génération de trames protocolaires — confirme la conclusion
déjà établie (section 8.5 de `FAMILLE-EDGETX.md`) : aucune puce RF n'est nommée ici, c'est la
jonction logique vers ExpressLRS (via `crossfire.cpp`, protocole CRSF) mais pas le silicium RF
lui-même (qui vit dans le firmware ExpressLRS séparé).

### 1.7 `io/` — mise à jour firmware des modules externes et récepteurs
14 fichiers : `frsky_firmware_update.cpp`, `multi_firmware_update.cpp`, `uf2.cpp`, `stk500.h` —
flashage d'un module RF externe ou d'un récepteur, distinct du bootloader de la radio elle-même.

### 1.8 `telemetry/` — décodage de la télémétrie reçue
36 fichiers, symétrique de `pulses/` côté réception (un fichier par protocole).

### 1.9 `storage/` — modèles et réglages
Gère la lecture/écriture des modèles. Fait notable : `storage/yaml/` contient un fichier
`yaml_datastructs_<cible>.cpp` **par appareil ou famille** (gx10, pa01, pl18, pl18u, st16,
tx16smk3, x9d, x9e, xlite...) — chaque radio a son propre schéma de sérialisation YAML pour ses
modèles, ce n'est pas un format unique partagé par tous les appareils.

### 1.10 `tasks/` + `tasks.cpp` (racine) — tâches RTOS
Les tâches réelles sont réparties à deux endroits :
- `tasks/mixer_task.cpp` : la tâche de calcul du mixage, la plus critique en temps réel.
- `tasks.cpp` (racine de `radio/src/`) : crée en plus la tâche `menus` (interface) et la tâche
  `audio`, via l'appel `task_create()` (fonction d'abstraction définie dans `os/`).

### 1.11 `os/` — abstraction du système d'exploitation temps réel
Chaque fonction système existe en trois implémentations parallèles, sélectionnées à la
compilation : `_freertos` (radio réelle), `_native` (simulateur PC), `_nortos` (bootloader, sans
RTOS) — pour `task_*`, `timer_*`, `time_*`, `sleep_*`, `async_*`.

### 1.12 `lua/` — moteur de scripts utilisateur
26 fichiers : `interface.cpp` (interpréteur Lua embarqué), `api_general.cpp`/`api_model.cpp`/
`api_filesystem.cpp` (API exposée aux scripts), `api_colorlcd.cpp`/`api_colorlcd_lvgl.cpp` (API
graphique), `lua_widget*.cpp` (widgets d'écran d'accueil scriptables).

### 1.13 `bootloader/` — programme de démarrage, séparé du firmware principal
9 fichiers, flashé indépendamment du firmware : `boot_dfu.cpp` (mode USB DFU), `boot_uf2.cpp`
(copie d'un fichier `.uf2` depuis la carte SD), `boot_menu.cpp` (sélection du firmware à démarrer
s'il y en a plusieurs).

### 1.14 `thirdparty/` — bibliothèques externes vendorisées
17 bibliothèques : FreeRTOS (RTOS), LVGL (moteur graphique UI couleur), Lua (scripts), FatFs
(système de fichiers carte SD), lz4 (compression), les HAL STM32 officielles par famille de puce
(F2/F4/H5/H7/H7RS — seules H7/H7RS concernent la GX10), USB Device Library, uf2, CMSIS/Segger
(outils bas niveau ARM).

### 1.15 `tests/` — tests unitaires
60 fichiers (format Google Test, piloté par `gtests.cpp`), un par protocole/sous-système :
`crossfire.cpp`, `ghost.cpp`, `frsky.cpp`, `eeprom.cpp`, `keyboard.cpp`, `lcd_480x272.cpp`...

### 1.16 `fonts/` — polices embarquées
Polices vectorielles (Arimo, Kanit, Nanum, Noto, Roboto, Ubuntu) converties en bitmaps embarqués,
plus des PNG `extra_*px` pour des glyphes additionnels.

### 1.17 `bitmaps/` — images organisées par résolution d'écran
Sous-dossiers `128x64`, `212x64`, `320x240`, `480x272`, `800x480` — cohérent avec le classement
multi-résolution déjà établi dans `FAMILLE-EDGETX.md` section 5.

### 1.18 `translations/` — traductions
`i18n/` (traduction de l'interface) et `tts/` (synthèse vocale) séparées ; script `translation.py`
pour la génération automatique.

---

## 2. Logique "métier" à la racine de `radio/src/` (46 fichiers `.cpp`)

Le cœur fonctionnel du firmware, qui ne dépend d'aucun appareil précis :

| Fichier(s) | Rôle |
|---|---|
| `mixer.cpp`, `mixes.cpp`, `mixer_scheduler.cpp` | Mixage des voies (cœur du calcul radio) |
| `curves.cpp` | Courbes de réponse (expo, custom curves) |
| `switches.cpp` | Interrupteurs logiques |
| `functions.cpp`, `cfn_sort.cpp` | Fonctions spéciales ("custom functions") |
| `gvars.cpp` | Variables globales de modèle |
| `timers.cpp` | Minuteries de modèle |
| `gps.cpp`, `gps_nmea.cpp`, `gps_ubx.cpp` | GPS (deux protocoles de trame supportés) |
| `vario.cpp` | Variomètre audio |
| `haptic.cpp` | Retour haptique (vibreur) |
| `bluetooth.cpp` | Bluetooth (cf. section 8.1 de `FAMILLE-EDGETX.md` pour qui l'a) |
| `trainer.cpp` | Port trainer (élève/instructeur) |
| `spacemouse.cpp`, `usb_joystick.cpp` | Périphériques USB additionnels |
| `edgetx.cpp`, `main.cpp` | Point d'entrée du firmware |

---

## 3. Historique des entrées

- 2026-12-18 — Création du fichier ; première entrée : cartographie complète des 18 parties de
  `radio/src/` et de la logique racine, à la demande explicite de présentation "partie par partie".
