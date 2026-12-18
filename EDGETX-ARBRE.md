# Arbre complet du dépôt EdgeTX — analyse détaillée

Version analysée : **`v3.0.0-rc1`** ("Milky Way"), telle qu'intégrée sur la branche `test`.

Ce document complète `EDGETX-ANALYSE.md` (vue d'ensemble) en détaillant **chaque sous-dossier**
du dépôt, son rôle, et ce qu'il représente pour mon usage (Radiomaster GX10).

---

## 1. Racine du dépôt

| Élément | Type | Définition |
|---|---|---|
| `radio/` | Dossier | Le firmware embarqué — ce qui tourne réellement sur la radio |
| `companion/` | Dossier | Application desktop Qt pour éditer/sauvegarder les modèles sur PC |
| `docs/` | Dossier | Documentation du projet (build, matériel, contribution) |
| `web/` | Dossier | Composants web (ex: interface de flashage par navigateur) |
| `tools/` | Dossier | Scripts de build et d'outillage développeur |
| `cmake/` | Dossier | Modules CMake partagés pour la compilation |
| `.devcontainer/` | Dossier | Configuration d'environnement de développement conteneurisé (VS Code) |
| `.github/` | Dossier | Workflows CI/CD, templates d'issues/PR |
| `CMakeLists.txt`, `CMakePresets.json` | Fichier | Configuration du système de build principal |
| `Justfile` | Fichier | Raccourcis de commandes de build (outil "Just", alternative à Make) |
| `fw.json` | Fichier | Métadonnées de version/compatibilité du firmware |
| `cliff.toml` | Fichier | Configuration de génération automatique du changelog (git-cliff) |
| `mkdocs.yml` | Fichier | Configuration du site de documentation |
| `pyproject.toml` | Fichier | Dépendances Python du projet (scripts d'outillage) |
| `LICENSE` | Fichier | Licence du projet (GPLv2) |

**Commentaire :** une racine de projet mature et bien structurée — séparation nette entre le
firmware, l'outillage desktop, la documentation et le CI. Rien de superflu à ce niveau.

---

## 2. `radio/` — le firmware (334 Mo, le cœur du projet)

### 2.1 `radio/src/boards/` — définitions matérielles par carte

| Sous-dossier | Définition |
|---|---|
| `generic_stm32` | Code commun à toutes les cartes STM32 |
| `generic_h5` | Spécifique aux radios sur STM32 H5 |
| `rm-h750` | **Radiomaster, cartes H750** — c'est ici que ma GX10 (STM32 H7) est prise en charge |
| `jumper-h750` | Cartes Jumper équivalentes |
| `helloradio-h750`, `senduwing-h750` | Autres fabricants sur la même famille de puce |
| `hw_defs` | Fichiers de définition matérielle (YAML/JSON) par modèle précis de radio |

**Commentaire :** ma GX10 dépend directement de `rm-h750/` et de sa définition dans `hw_defs`.

### 2.2 `radio/src/gui/` — interfaces utilisateur

| Sous-dossier | Définition |
|---|---|
| `colorlcd/` | **Interface pour écrans couleur** — c'est ce dossier qui contient toute la refonte UI de la v3.0 |
| `128x64`, `212x64` | Interfaces pour écrans monochromes (anciennes radios, non concernées par mon matériel) |
| `navigation/` | Logique de navigation entre les menus (le nouveau menu rapide à deux niveaux) |
| `common/` | Composants d'interface partagés entre tous les types d'écran |

**Commentaire :** `colorlcd/` est le dossier le plus directement impacté par le changement de
version que je teste — c'est littéralement là où vit la nouvelle UI "Milky Way".

### 2.3 `radio/src/thirdparty/` — bibliothèques externes embarquées

| Bibliothèque | Rôle |
|---|---|
| `lvgl` | Moteur graphique (LVGL) utilisé pour l'UI des écrans couleur |
| `FreeRTOS` | Système d'exploitation temps réel sur lequel tourne tout le firmware |
| `FatFs` | Gestion du système de fichiers (carte SD) |
| `STM32H7xx_HAL_Driver`, `STM32H7RS_HAL_Driver` | Pilotes matériels STM32 H7 — **ceux utilisés par ma GX10** |
| `STM32F2xx_HAL_Driver`, `STM32F4xx_HAL_Driver` | Pilotes pour d'anciennes générations de radios (non concernées par mon matériel) |
| `Lua` | Interpréteur Lua embarqué, pour les scripts/widgets personnalisés |
| `lz4` | Compression (probablement pour les logs ou la sauvegarde de modèles) |
| `uf2` | Format de mise à jour firmware par clé USB |
| `Segger`, `CMSIS` | Outils bas niveau ARM (debug, abstraction matérielle) |

**Commentaire :** la présence de `lvgl` confirme que la nouvelle UI couleur de la v3.0 repose sur
un moteur graphique moderne, plutôt qu'un rendu "maison" comme sur les anciennes versions.

### 2.4 Autres dossiers de `radio/src/`

| Dossier | Définition |
|---|---|
| `drivers/` | Pilotes matériels (capteurs, périphériques) |
| `hal/` | Couche d'abstraction matérielle |
| `io/` | Gestion des entrées/sorties (ports, câblage) |
| `pulses/` | Génération des protocoles radio (y compris la logique bas niveau pour ELRS) |
| `storage/` | Lecture/écriture des modèles et réglages |
| `tasks/` | Tâches RTOS (découpage du travail en threads temps réel) |
| `telemetry/` | Réception et traitement des données de télémétrie (essentiel avec ELRS) |
| `targets/` | Fichiers de build par cible précise |
| `tests/` | Tests unitaires du firmware |
| `translations/` | Traductions de l'interface (12 fichiers/dossiers, dont `i18n/`) |
| `bootloader/` | Code du bootloader (démarrage et flashage) |
| `fonts/`, `bitmaps/` | Ressources graphiques embarquées |
| `os/` | Abstraction du système d'exploitation temps réel |

**Point notable pour mon setup :** `pulses/` et `telemetry/` sont les dossiers qui gèrent
directement l'interaction avec ExpressLRS — c'est la jonction entre EdgeTX et ELRS dans mon stack.

---

## 3. `companion/` — application desktop (35 Mo)

| Sous-dossier | Définition |
|---|---|
| `datamodels/` | Modèles de données (structures de modèles radio) |
| `modeledit/` | Interface d'édition des modèles |
| `generaledit/` | Interface d'édition des réglages généraux de la radio |
| `simulation/` | Simulateur de radio sur PC |
| `flash/` | Logique de flashage du firmware depuis le PC |
| `firmwares/` | Gestion des différentes versions/cibles de firmware |
| `storage/` | Lecture/écriture des fichiers de sauvegarde |
| `wizard/` | Assistants de configuration guidée |
| `themes/` | Thèmes visuels de l'application |
| `print/` | Impression des réglages de modèle |
| `prefsedit/` | Édition des préférences |
| `dialogs/`, `images/`, `sounds/` | Ressources et fenêtres annexes |
| `translations/` | Traductions de l'application |
| `tests/` | Tests unitaires |
| `thirdparty/` | Dépendances externes de Companion |
| `shared/` | Code partagé entre les modules de Companion |
| `updates/` | Vérification/gestion des mises à jour |

**Commentaire (rappel du point de vigilance déjà noté) :** je n'utilise pas EdgeTX Companion —
tout ce dossier (35 Mo) est donc du poids que je conserve dans mon dépôt sans l'utiliser
activement. À garder en tête si je cherche à optimiser davantage.

---

## 4. `docs/` — documentation (29 Mo)

| Sous-dossier | Définition |
|---|---|
| `assets/` | Images et feuilles de style du site de documentation (29 Mo à elles seules — l'essentiel du poids de `docs/`) |
| `building/` | Instructions de compilation du firmware |
| `hardware/` | Documentation des radios supportées |
| `mods/` | Documentation des modifications matérielles communautaires |
| `development/` | Guide pour contribuer au code |
| `contributing/` | Règles de contribution au projet |
| `troubleshooting/` | Dépannage courant |

---

## 5. `tools/` — scripts de build et d'outillage (444 Ko)

Principalement des scripts Python/Shell : un script de build dédié par fabricant
(`build-radiomaster.py`, `build-frsky.py`, `build-jumper.py`, etc.), des outils de vérification de
code (`check_includes.py`, `check_translations.py`), de formatage (`clang-format.sh`,
`codeformat.sh`), et de génération de ressources (`encode-font.py`, `convert-gfx.py`).

**Commentaire :** `tools/build-radiomaster.py` est le script pertinent pour compiler un firmware
spécifiquement destiné à ma GX10.

---

## 6. Synthèse — ce qui me concerne directement

| Dossier | Pertinence pour mon stack (GX10 + ELRS) |
|---|---|
| `radio/src/boards/rm-h750/` | ✅ Directement utilisé (carte de ma radio) |
| `radio/src/gui/colorlcd/` | ✅ Directement utilisé (écran couleur, nouvelle UI testée) |
| `radio/src/thirdparty/STM32H7xx_HAL_Driver` | ✅ Pilote de mon MCU |
| `radio/src/pulses/`, `radio/src/telemetry/` | ✅ Jonction avec ExpressLRS |
| `tools/build-radiomaster.py` | ✅ Script de build pour ma radio |
| `companion/` (ensemble) | ⚠️ Non utilisé dans mon flux actuel |
| `radio/src/gui/128x64`, `212x64` | ❌ Écrans monochromes, non concernés |
| `radio/src/thirdparty/STM32F2xx_HAL_Driver`, `STM32F4xx_HAL_Driver` | ❌ Anciennes générations de radios |
