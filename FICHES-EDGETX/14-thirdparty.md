# `thirdparty/` — Bibliothèques externes vendorisées

**Rôle :** réutiliser des briques logicielles matures (RTOS, moteur graphique, système de fichiers)
plutôt que les réécrire, en gardant leur code dans le dépôt (vendoring) pour ne dépendre d'aucun
gestionnaire de paquets externe au moment du build.

**Mécanisme clé :** chaque bibliothèque est intégrée au CMake soit par `add_subdirectory()` (ex:
`thirdparty/printf`, `thirdparty/AccessDenied`), soit compilée comme source additionnelle de la
cible `firmware`.

**Qui vient d'ici :**
- **FreeRTOS** → ordonnanceur RTOS (fiche 11, `os/`).
- **LVGL** → moteur graphique écran couleur (fiche 05, `gui/`).
- **FatFs** → accès carte SD (fiche 09, `storage/`).
- **Lua** → interpréteur de scripts (fiche 12, `lua/`).

**À savoir pour travailler dedans :**
- Ne jamais patcher une lib vendorisée directement sans noter le changement quelque part (diff par
  rapport à l'upstream) — une future mise à jour via `git subtree pull` (voir
  `SOURCES-MONOREPO.md`) réimporterait la version officielle et écraserait le patch silencieusement
  (vécu avec le bug `HARWARE_TOUCH` de `EDGETX-BUGS.md`, dont le correctif non commité a été perdu
  puis retrouvé via un fichier `.patch` conservé séparément lors de la conversion en monorepo).

**Détail complet :** `edgetx.md` section 1.14.
