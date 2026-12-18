# `boards/` — Définitions matérielles par carte

**Rôle :** décrire, une seule fois par carte électronique partagée (pas par appareil commercial),
tout ce qui est propre au matériel : brochage, bus, puces présentes.

**Mécanisme clé :**
- 62 fichiers `hw_defs/*.json`, **jamais lus au runtime**. À la compilation :
  `util/hw_defs/generate_hw_def.py` charge le JSON → le valide avec un modèle **Pydantic**
  (`HardwareDefinition`) → le combine à un des 16 templates **Jinja2** (`util/hw_defs/*.jinja`) →
  génère du code C/C++ (tables GPIO, ADC, touches, sources Lua, YAML, USB...).
- Invoqué via la macro CMake `AddHWGenTarget` (`cmake/Macros.cmake`).
- Une seule définition matérielle alimente simultanément le bas niveau STM32, l'API Lua, le menu de
  réglages et la sérialisation YAML — pas de duplication.

**Fichiers/fonctions à connaître :**
- `boards/<carte>/board.cpp` / `board.h` — code C++ spécifique à la carte (ex: `rm-h750` pour GX10).
- `boards/hw_defs/<carte>.json` — la définition matérielle source.
- `util/hw_defs/generate_hw_def.py` + `util/hw_defs/*.jinja` — le générateur.

**Exemple concret vérifié (IMU, `rm-h750`/GX10) :** `_imu_candidates[]` dans `board.cpp` liste
4 combinaisons (ICM42607 et SC7U22, chacun à 2 adresses I2C possibles). `imuDetect()`
(`hal/imu.cpp`) essaie chaque entrée dans l'ordre et garde le premier driver qui répond — couvre
les variantes de câblage SDO/SA0 sans code par appareil.

**À savoir pour travailler dedans :**
- Modifier le JSON ne prend effet qu'après reconfiguration CMake (le code généré est un artefact de
  build, pas un fichier à éditer à la main).
- Une carte peut porter plusieurs appareils commerciaux (`targets/`, fiche 02) — ne pas confondre
  "carte" et "modèle de radio vendu".

**Détail complet :** `edgetx.md` section 1.1.
