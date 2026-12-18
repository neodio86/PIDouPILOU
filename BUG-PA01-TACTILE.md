# Bug confirmé — le tactile de la Flysky PA01 n'est jamais activé à la compilation

Analyse code-only, dépôt `edgetx` (submodule), version pinée `v3.0.0-rc1`, branche `test` de
`PIDouPILOU`. Trouvé en poursuivant l'analyse comparative de `FAMILLE-EDGETX.md`, section 7.1
(aucun pilote tactile identifiable pour la cible `pa01`).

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

Patch appliqué localement dans le submodule `edgetx` de cet environnement, et sauvegardé dans ce
dépôt sous [`patches/0001-fix-pa01-touch-typo-HARWARE_TOUCH.patch`](patches/0001-fix-pa01-touch-typo-HARWARE_TOUCH.patch).

## Statut : correction différée, pas encore intégrée au submodule

**Décision du 18/12/2026 : le rattachement du correctif au submodule (fork + repointage) est
reporté à plus tard, à la demande explicite.** Ce qui suit documente l'état technique à date, pour
reprise ultérieure.

Le submodule `edgetx` de ce projet pointe sur le dépôt officiel `https://github.com/EdgeTX/edgetx.git`
(checkout détaché sur un commit précis), auquel ce compte n'a pas de droit d'écriture. Deux tentatives
de créer un fork GitHub (`EdgeTX/edgetx` → `neodio86/edgetx`) pour y pousser ce correctif ont été
bloquées, pour deux raisons différentes :
1. Un contrôle de sécurité automatique côté assistant (action classée comme création de ressource
   externe potentiellement non désirée) — celui-ci se relève sur demande explicite renouvelée.
2. Une politique du proxy réseau de cette session, qui refuse toute écriture générique sur l'API
   GitHub en dehors des dépôts déjà explicitement attachés — celle-ci ne se relève pas en retentant.

En conséquence, à ce stade :
- Le correctif existe **localement**, appliqué dans le fichier de travail du submodule dans cet
  environnement (non commité dans l'historique du submodule, puisque ce commit ne pourrait de toute
  façon pas être poussé vers `EdgeTX/edgetx`, ni être résolu par un clone frais de ce projet).
- Il est **documenté et conservé durablement** dans ce dépôt (`PIDouPILOU`, branche `test`) sous
  forme de patch autonome, applicable manuellement sur n'importe quel clone du submodule.
- **Prochaine étape, quand on y reviendra** : créer le fork `neodio86/edgetx` via l'interface web
  GitHub (un clic sur "Fork" depuis `github.com/EdgeTX/edgetx`), puis demander la suite — le
  correctif sera poussé dans ce fork et le submodule de `PIDouPILOU` sera repointé dessus, sans
  aucune proposition vers le dépôt amont `EdgeTX/edgetx`.

## Pour appliquer le correctif sur un autre clone

```bash
cd edgetx   # le submodule
git apply ../patches/0001-fix-pa01-touch-typo-HARWARE_TOUCH.patch
```
