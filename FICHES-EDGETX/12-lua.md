# `lua/` — Moteur de scripts utilisateur

**Rôle :** permettre à l'utilisateur d'écrire ses propres scripts (widgets d'écran d'accueil,
télémétrie personnalisée, mixages avancés) sans recompiler le firmware.

**Mécanisme clé :**
- Interpréteur **Lua** embarqué (vendorisé dans `thirdparty/Lua`, fiche 14).
- Allocateur mémoire personnalisé (`custom_allocator.cpp`, `ccm_allocator.cpp` — utilise la mémoire
  CCM du STM32, plus rapide mais limitée).
- API C++ exposée aux scripts via `api_general.cpp`/`api_model.cpp`/`api_filesystem.cpp`.
- `api_colorlcd.cpp`/`api_colorlcd_lvgl.cpp` — dessin à l'écran pour les widgets (écran couleur).
- Un **état Lua séparé par catégorie de script** (`lua_states.h`), ex: `lsWidgets` pour les widgets
  d'écran d'accueil.

**Fichiers/fonctions à connaître :**
- `lua/interface.cpp::luaLoadScriptFileToState()` — charge un `.lua` depuis la SD dans l'état dédié.
- `lua_pcall()` (API C Lua standard, "protected call") — un script qui plante ou boucle mal ne fait
  **pas** planter le firmware ; l'erreur est récupérée et affichée.

**À savoir pour travailler dedans :**
- Pour un bug de script Lua qui "ne fait rien", vérifier que l'erreur n'est pas silencieusement
  récupérée par `lua_pcall()` — regarder l'écran d'erreur de script plutôt que de chercher un crash.
- Ordre important au boot : Lua est initialisé **avant** le chargement des modèles (fiche 22, point
  3e), car un modèle peut référencer des widgets à résoudre pendant sa lecture.

**Détail complet :** `edgetx.md` section 1.12.
