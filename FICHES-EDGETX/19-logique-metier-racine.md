# Logique "métier" à la racine de `radio/src/` (46 fichiers `.cpp`)

**Rôle :** le cœur fonctionnel du firmware, qui ne dépend d'aucun appareil précis — c'est ici que
vivent les fonctionnalités "modèle" indépendantes du matériel.

**Table de référence rapide :**

| Fichier(s) | Rôle |
|---|---|
| `mixer.cpp`, `mixes.cpp`, `mixer_scheduler.cpp` | Mixage des voies — voir fiche 20 |
| `curves.cpp` | Courbes de réponse (expo, custom curves) |
| `switches.cpp` | Interrupteurs logiques |
| `functions.cpp`, `cfn_sort.cpp` | Fonctions spéciales ("custom functions") |
| `gvars.cpp` | Variables globales de modèle |
| `timers.cpp` | Minuteries de modèle |
| `gps.cpp`, `gps_nmea.cpp`, `gps_ubx.cpp` | GPS (deux protocoles de trame supportés) |
| `vario.cpp` | Variomètre audio |
| `haptic.cpp` | Retour haptique (vibreur) |
| `bluetooth.cpp` | Bluetooth (cf. `FAMILLE-EDGETX.md` §8.1 pour qui l'a) |
| `trainer.cpp` | Port trainer (élève/instructeur) |
| `spacemouse.cpp`, `usb_joystick.cpp` | Périphériques USB additionnels |
| `edgetx.cpp`, `main.cpp` | Point d'entrée du firmware — voir fiche 22 (séquence de boot) |

**À savoir pour travailler dedans :**
- Ces fichiers sont les plus transversaux du dépôt : une modification ici a de fortes chances
  d'impacter plusieurs appareils/écrans simultanément — vérifier les macros de compilation
  (`COLORLCD`, `LUA`, etc.) avant de modifier une fonction partagée.

**Détail complet :** `edgetx.md` section 2.
