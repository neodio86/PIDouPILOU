# `tasks/` + `tasks.cpp` (racine) — Tâches RTOS

**Rôle :** découper le travail du firmware en tâches concurrentes à priorités différentes, pour que
l'interface ne bloque jamais le calcul temps-réel critique (le mixage).

**Mécanisme clé :**
- `tasks/mixer_task.cpp` crée la tâche `mixer` (priorité la plus critique).
- `tasks.cpp` (racine, 209 lignes, lu en entier) crée les tâches `menus` et `audio`.
- Toutes passent par `task_create()` — l'abstraction définie dans `os/` (fiche 11).
- `tasksStart()` : mutex audio → files télémétrie (si LUA) → CLI (hors simu) → minuteur logiciel
  10 ms (`per10ms()`, tourne **avant toute tâche**) → création des tâches (pas encore exécutées) →
  `RTOS_START()` (démarre réellement l'ordonnanceur, ne retourne jamais sur le matériel réel).

**Fichiers/fonctions à connaître :**
- `tasks.cpp::menusTask()` — boucle principale (50 ms, `sleep_until`), extinction.
- `tasks.cpp::audioTask()` — boucle indépendante (4 ms), avec délai de stabilisation ampli sur
  certaines cibles (TX16S, X12S, F16, V16).
- `tasks/mixer_task.cpp::mixerTask()` — voir fiche 20.

**À savoir pour travailler dedans :**
- Le mixeur **n'est pas créé** dans `tasksStart()` : il est démarré plus tard, depuis la tâche
  `menus`, après `edgeTxInit()` (fiche 22).
- Toute modification de cadence (50 ms, 4 ms, 10 ms) a un impact croisé : le 10 ms (`per10ms`)
  pilote l'horloge globale `g_tmr10ms` lue partout, y compris par le mixeur.

**Détail complet :** `edgetx.md` section 1.10 et section 5 (fiche 22).
