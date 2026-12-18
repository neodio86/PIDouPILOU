# `gui/` — Interface utilisateur

**Rôle :** afficher les menus, permettre leur navigation, refléter l'état du modèle — avec deux
implémentations radicalement différentes selon l'écran.

**Mécanisme clé :**
- Choix par la macro de compilation `COLORLCD` (une cible la définit, soit non — jamais les deux).
- **`128x64`/`212x64`** (mono) : rendu "maison", navigation clavier gérée par `gui/navigation/`
  (deux variantes : `navigation_9x.cpp`, `navigation_x7.cpp`, selon le modèle de radio).
- **`gui/colorlcd/`** : construit sur **LVGL** (moteur graphique tiers). `libui/` = widgets maison
  (boutons, dialogues, sélecteur de fichiers) ; `model/` = un écran d'édition par aspect du modèle
  (courbes, mixages, interrupteurs de fonction...). Pas de `navigation/` équivalent, LVGL gère le
  focus nativement.

**Fichiers/fonctions à connaître :**
- `gui/colorlcd/LvglWrapper.cpp` — initialise LVGL.
- `gui/colorlcd/libui/mainwindow.cpp` — `MainWindow::instance()->run()`.
- `gui/colorlcd/CMakeLists.txt` — contient le bug confirmé `HARWARE_TOUCH` (voir `EDGETX-BUGS.md`).

**Exemple concret vérifié (chaîne de rendu, écran couleur) :**
`perMain()` (appelé ~toutes les 50 ms par `menusTask()`) → `MainWindow::instance()->run()` →
`LvglWrapper::instance()->run()` → `lv_timer_handler()` (fonction standard LVGL : animations,
entrées tactile/encodeur, rafraîchissement écran). **EdgeTX n'a pas sa propre boucle de rendu en
couleur** : il délègue entièrement à LVGL.

**À savoir pour travailler dedans :**
- Pour un bug d'affichage en couleur, le point d'entrée à tracer est toujours `perMain()` →
  `lv_timer_handler()`, pas une boucle EdgeTX "maison".
- Un écran mono n'a **aucun** rapport avec LVGL — ne pas chercher de widget LVGL côté `128x64`.

**Détail complet :** `edgetx.md` section 1.5.
