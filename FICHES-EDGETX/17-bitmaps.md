# `bitmaps/` — Images organisées par résolution d'écran

**Rôle :** fournir les icônes et images d'interface à la bonne résolution native pour chaque taille
d'écran, sans mise à l'échelle au runtime (coûteuse en CPU et en qualité).

**Mécanisme clé :** une seule ligne dans `bitmaps/CMakeLists.txt` :
`add_subdirectory(${BITMAPS_DIR})` — seul le sous-dossier correspondant à l'écran de la cible
compilée est inclus ; les quatre autres résolutions ne sont même pas vues par le compilateur.

**À savoir pour travailler dedans :**
- Ajouter une icône = l'ajouter dans **chaque** sous-dossier de résolution concerné par les cibles
  visées, pas un seul endroit central.

**Détail complet :** `edgetx.md` section 1.17.
