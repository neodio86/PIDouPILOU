# `targets/` — Sélection et code par appareil commercialisé

**Rôle :** compiler un firmware pour un appareil précis, avec son nom, son icône, sa liste de
fichiers source et sa configuration matérielle propre (quand elle diffère du reste de la carte).

**Mécanisme clé :**
- La variable CMake `TARGET_DIR` (passée via `-DPCB=...` au build) sélectionne le dossier :
  `include_directories(targets/${TARGET_DIR} ...)` et `set(SRC targets/${TARGET_DIR}/${FILE} ${SRC})`
  (`radio/src/CMakeLists.txt`).
- **Un seul dossier de cible compilé à la fois** — pas de sélection dynamique au runtime. Chaque
  `.bin`/`.uf2` est propre à un appareil.
- `simu/` suit la même logique mais cible un exécutable PC plutôt qu'un microcontrôleur.

**Fichiers/fonctions à connaître :**
- `targets/<appareil>/` — un dossier par appareil commercial (ex: `gx10`, `horus`, `stm32h7s78-dk`).
- `targets/horus/board.h` — un des deux seuls endroits définissant `IS_FIRMWARE_COMPATIBLE_WITH_BOARD()`
  (voir fiche 22, séquence de boot).

**À savoir pour travailler dedans :**
- Pour savoir si un comportement est "par carte" ou "par appareil", vérifier d'abord s'il est dans
  `boards/<carte>/` (partagé) ou `targets/<appareil>/` (spécifique à ce modèle vendu).
- Une macro/condition définie dans `targets/` ne s'applique **qu'à cet appareil** — ne pas supposer
  qu'elle est universelle (cas vécu avec `IS_FIRMWARE_COMPATIBLE_WITH_BOARD()`, qui n'existe que
  pour `horus` et `stm32h7s78-dk`).

**Détail complet :** `edgetx.md` section 1.2.
