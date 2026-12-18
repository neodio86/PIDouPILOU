# `tests/` — Tests unitaires

**Rôle :** protéger les protocoles et sous-systèmes critiques (décodage trame, stockage) contre les
régressions, sans matériel physique.

**Mécanisme clé :**
- Cible `gtests-radio` (exécutable **Google Test**), `EXCLUDE_FROM_ALL` — **pas construite par
  défaut**, seulement sur demande explicite.
- N'existe que dans un **build simulateur** (condition incluant `targets/simu`) : les tests tournent
  sur PC, jamais sur le microcontrôleur cible.

**Fichiers/fonctions à connaître :**
- `tests/CMakeLists.txt`.

**À savoir pour travailler dedans :**
- Ne pas s'attendre à ce que `make`/`ninja` par défaut lance les tests — il faut cibler
  explicitement `gtests-radio`, et configurer le build en simulateur au préalable.

**Détail complet :** `edgetx.md` section 1.15.
