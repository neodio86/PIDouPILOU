# `drivers/` — Pilotes de puces génériques

**Rôle :** fournir, une seule fois, le code qui sait parler à une puce précise (IMU, etc.),
indépendamment de la carte sur laquelle elle est montée.

**Mécanisme clé :**
- Chaque fichier (`icm42607C.h/.cpp`, `sc7u22.h/.cpp`, `lsm6ds.h`...) expose des fonctions bas
  niveau (lecture de registre, init) pour **une** puce.
- `boards/`/`targets/` décide **quelle** puce est présente et sur **quel** bus/adresse (via
  `hw_defs` → code généré).
- `hal/` (fiche 04) appelle la bonne fonction de `drivers/` au runtime — c'est la couche
  d'arbitrage, pas `drivers/` lui-même.

**Fichiers/fonctions à connaître :**
- `drivers/icm42607C.cpp`, `drivers/sc7u22.cpp` — chacun fournit un `init()`/`read()`.

**Exemple concret vérifié :** pour `rm-h750`, `boards/rm-h750/board.cpp` décide des 4 combinaisons
bus/adresse à essayer (`_imu_candidates[]`), et `hal/imu.cpp::imuDetect()` fait l'arbitrage runtime
en appelant `init()` de chaque driver dans l'ordre.

**À savoir pour travailler dedans :**
- Ajouter le support d'une nouvelle puce = ajouter un fichier ici + l'enregistrer comme candidat
  dans `boards/<carte>/board.cpp` — ne jamais coder un choix de puce directement dans `hal/`.

**Détail complet :** `edgetx.md` section 1.3.
