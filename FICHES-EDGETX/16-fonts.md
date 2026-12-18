# `fonts/` — Polices embarquées

**Rôle :** afficher du texte à l'écran sans dépendre d'un moteur de rendu de police au runtime (trop
lourd pour un microcontrôleur).

**Mécanisme clé :**
- Polices pré-converties en bitmaps LVGL (`lv_font_*.c`).
- **La taille de police suit la résolution d'écran** : la variable `BITMAPS_DIR` (ex: `320x240`,
  `800x480`) sélectionne automatiquement un sous-dossier `sml`/`std`/`lrg`.
- Une cible à petit écran (PA01/GX10) reçoit des polices plus compactes qu'une TX16S MK3
  (800×480), sans configuration manuelle par appareil.

**À savoir pour travailler dedans :**
- Un problème de lisibilité de texte sur un écran donné se règle via le mapping `BITMAPS_DIR` →
  sous-dossier de police, pas en éditant un fichier de police directement.

**Détail complet :** `edgetx.md` section 1.16.
