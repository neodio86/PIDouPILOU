# Bug confirmé — le tactile de la Flysky PA01 n'est jamais activé à la compilation

Analyse code-only, dossier `edgetx/` (monorepo, ex-submodule — voir `SOURCES-MONOREPO.md`), version
snapshotée `v3.0.0-rc1`, branche `test` de `PIDouPILOU`. Trouvé en poursuivant l'analyse comparative
de `FAMILLE-EDGETX.md`, section 7.1 (aucun pilote tactile identifiable pour la cible `pa01`).

## Localisation

**Fichier** : `radio/src/gui/colorlcd/CMakeLists.txt`, lignes 5-7

```cmake
if(HARWARE_TOUCH)              # <- faute de frappe : il manque le "D" de HARDWARE
  add_definitions(-DHARDWARE_TOUCH)
endif()
```

## Nature du bug

`HARWARE_TOUCH` (sans le "D") est une variable CMake qui n'existe nulle part ailleurs dans tout le
dépôt (vérifié par recherche exhaustive — une seule occurrence au total, celle-ci). CMake ne fait
aucune correspondance approximative sur les noms de variables : cette condition est donc **toujours
fausse**, pour n'importe quelle cible.

## Pourquoi ça ne casse rien pour les 10 autres appareils tactiles

Chacun de ces appareils définit la macro `HARDWARE_TOUCH` **lui-même**, directement dans son propre
`CMakeLists.txt`, indépendamment de ce fichier partagé défaillant (`add_definitions(-DHARDWARE_TOUCH)`
présent et correctement orthographié dans chacun des fichiers suivants, vérifiés un par un) :

GX10, GX15, TX15, TX16S MK3, T15 H7, T15 Pro, T18 H7, T22, ST16, C14, PL18.

## Pourquoi ça casse le tactile de la PA01

`radio/src/targets/pa01/CMakeLists.txt` se contente de `set(HARDWARE_TOUCH YES)` — une simple
variable CMake interne, **pas** une macro de compilation (`-D...`) — en comptant implicitement sur
le fichier partagé `gui/colorlcd/CMakeLists.txt` pour la traduire en `-DHARDWARE_TOUCH`. C'est le
seul appareil tactile de toute la gamme à ne pas dupliquer ce `add_definitions` localement.

Conséquence directement vérifiable dans `radio/src/gui/colorlcd/LvglWrapper.cpp` : toute la
logique de lecture tactile (`touchDriverRead()`, qui appelle `touchPanelRead()`) est enfermée dans
`#if defined(HARDWARE_TOUCH)`. Cette macro n'étant jamais définie pour la cible `pa01`, **ce bloc
de code est exclu de la compilation** — ce qui explique aussi, rétroactivement, l'absence de tout
fichier pilote tactile (`tp_*.cpp`) dans le dossier cible `pa01` : le code qui l'appellerait
n'existe pas dans le binaire final.

**Dans cette version du dépôt, le firmware EdgeTX compilé pour la PA01 n'active donc aucun support
tactile**, malgré l'écran tactile annoncé par le fabricant et le bus I2C dédié déclaré dans
`radio/src/boards/hw_defs/pa01.json`. Ce constat est limité à ce qui est vérifiable dans le code
source de ce dépôt à cette version précise ; il ne préjuge pas d'une éventuelle correction dans une
version plus récente d'EdgeTX en amont.

## Correction

Une seule ligne, dans `radio/src/gui/colorlcd/CMakeLists.txt` :

```diff
-if(HARWARE_TOUCH)
+if(HARDWARE_TOUCH)
```

Patch initialement appliqué localement dans le submodule `edgetx` de cet environnement (non
commité), et sauvegardé par précaution dans ce dépôt sous
[`patches/0001-fix-pa01-touch-typo-HARWARE_TOUCH.patch`](patches/0001-fix-pa01-touch-typo-HARWARE_TOUCH.patch).

## Statut : correctif intégré directement dans le monorepo (18/12/2026)

**Mise à jour du 18/12/2026, suite à la conversion de PIDouPILOU en monorepo** (voir
`SOURCES-MONOREPO.md`) : `edgetx/` n'est plus un submodule Git pointant sur un dépôt externe, c'est
un dossier ordinaire de ce dépôt. Le correctif a donc été **réappliqué et commité directement**
dans `edgetx/radio/src/gui/colorlcd/CMakeLists.txt` — plus besoin de fork ni de patch séparé pour le
faire vivre : c'est un fichier normal de `PIDouPILOU`, modifiable comme n'importe quel autre.

**Point de vigilance identifié pendant l'opération** : la conversion en monorepo (`git submodule
deinit -f`, qui vide le répertoire de travail du submodule, suivi d'un `git subtree add` qui
re-télécharge la version pinnée depuis le dépôt officiel) a **effacé** la version du fichier déjà
corrigée dans l'environnement de travail — puisque ce correctif n'avait jamais été commité nulle
part ailleurs que sous forme de patch autonome. Sans ce fichier `.patch` conservé séparément, le
correctif aurait été perdu silencieusement. Il a été retrouvé et réappliqué à partir de ce fichier
avant le commit final de la conversion.

Le fichier `.patch` est conservé dans `patches/` à titre d'archive/traçabilité, mais n'est plus la
source de vérité : celle-ci est maintenant directement le fichier dans `edgetx/`.

## Pour appliquer le correctif sur un autre clone (si jamais edgetx/ était re-synchronisé depuis l'amont)

Une future mise à jour d'`edgetx/` via `git subtree pull` (voir `SOURCES-MONOREPO.md`) réimporterait
la version officielle du fichier, donc sans ce correctif (le bug n'est pas corrigé en amont). Après
une telle mise à jour, réappliquer :

```bash
git apply patches/0001-fix-pa01-touch-typo-HARWARE_TOUCH.patch
```
