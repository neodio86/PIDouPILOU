# EdgeTX — explications et simplifications du code

Ce fichier est la destination unique, à partir de maintenant, de toute explication ou
simplification du code source du firmware EdgeTX (dossier `edgetx/`, monorepo depuis le
18/12/2026 — ex-submodule, voir `SOURCES-MONOREPO.md` — branche `test`,
version intégrée **`v3.0.0-rc1`** "Milky Way"). Les autres documents EdgeTX gardent leur rôle propre :

- `EDGETX-ANALYSE.md` — vue d'ensemble du dépôt (tailles, grandes fonctions).
- `EDGETX-ARBRE.md` — arbre du dépôt dossier par dossier, avec pertinence pour le setup GX10 + ELRS.
- `FAMILLE-EDGETX.md` — comparatif matériel entre les 62 appareils supportés (écrans, puces, bugs).
- **`edgetx.md` (ce fichier)** — explication et simplification du **fonctionnement du code**
  lui-même : architecture interne, rôle de chaque partie, comment les parties s'articulent.
- `FICHES-EDGETX/` — classeur de fiches synthétiques, une par zone/flux, pour travailler
  rapidement dans le code (voir `FICHES-EDGETX/00-INDEX.md`). Ce fichier-ci reste la version
  complète et détaillée ; les fiches en sont un résumé condensé, sans contenu nouveau.

---

## 1. Architecture de `radio/src/` — les 18 grandes parties, une par une

Pour chacune des 18 zones : **à quelle fin** elle existe, et **comment** elle fonctionne
concrètement — vérifié par lecture directe du code (fichiers lus, fonctions tracées), pas par
déduction sur un nom de dossier.

### 1.1 `boards/` — définitions matérielles par carte
**À quelle fin :** décrire, une seule fois par carte électronique partagée (pas par appareil
commercial), tout ce qui est propre au matériel : brochage, bus, puces présentes.

**Comment :** les 62 fichiers `hw_defs/*.json` ne sont **pas lus au runtime** — fait vérifié dans
`cmake/Macros.cmake` (`AddHWGenTarget`) : à la compilation, le script Python
`util/hw_defs/generate_hw_def.py` charge le JSON, le valide avec un modèle **Pydantic**
(`HardwareDefinition`), puis le combine à un template **Jinja2** (`util/hw_defs/*.jinja` — il y en
a 16 : `stm32_adc_inputs`, `stm32_switches`, `hal_keys`, `lua_mixsrc`, `yaml_inputs`, etc.) pour
**générer du code C/C++** (tables de GPIO, d'entrées ADC, de touches, de sources Lua...). Chaque
template produit une tranche différente du firmware à partir du même JSON. Résultat : une seule
définition matérielle par carte alimente simultanément le bas niveau STM32, l'API Lua, le menu de
réglages et la sérialisation YAML, sans dupliquer l'information.

**Exemple concret tracé (IMU de la famille `rm-h750`, donc la GX10) :** `boards/rm-h750/board.cpp`
déclare un tableau `_imu_candidates[]` avec **4 entrées** : driver ICM42607 à l'adresse I2C de
base, driver ICM42607 à base+1, driver SC7U22 à base, driver SC7U22 à base+1 (code source
ci-dessous, vérifié ligne par ligne) :
```cpp
static const etx_imu_t _imu_candidates[] = {
#if defined(IMU_ICM4207C)
  { &imu_icm42607_driver, IMU_I2C_BUS, ICM426xx_I2C_BASE_ADDR },
  { &imu_icm42607_driver, IMU_I2C_BUS, ICM426xx_I2C_BASE_ADDR + 1 },
#endif
#if defined(IMU_SC7U22)
  { &imu_sc7u22_driver, IMU_I2C_BUS, SC7U22_I2C_BASE_ADDR },
  { &imu_sc7u22_driver, IMU_I2C_BUS, SC7U22_I2C_BASE_ADDR + 1 },
#endif
};
```
Au démarrage, `imuDetect(_imu_candidates, DIM(_imu_candidates))` (dans `hal/imu.cpp`, la couche
HAL générique) essaie chaque entrée dans l'ordre et retourne la fonction de lecture du **premier
driver dont `init(bus, addr)` réussit** (= la puce répond sur ce bus/cette adresse) — c'est le
mécanisme exact derrière la "détection dynamique" déjà documentée dans `FAMILLE-EDGETX.md`. Les
deux adresses par puce couvrent les variantes de câblage de la broche SDO/SA0 d'une carte à
l'autre, sans qu'il soit besoin de coder ça séparément par appareil.

### 1.2 `targets/` — sélection et code spécifique par appareil commercialisé
**À quelle fin :** compiler un firmware pour un appareil précis, avec son nom, son icône, sa liste
de fichiers source et sa configuration matérielle propre (quand elle diffère du reste de la carte).

**Comment :** la variable CMake `TARGET_DIR` (passée via `-DPCB=...` au moment du build, résolue
par la configuration de la carte) sélectionne le dossier — fait vérifié dans
`radio/src/CMakeLists.txt` : `include_directories(targets/${TARGET_DIR} ...)` et
`set(SRC targets/${TARGET_DIR}/${FILE} ${SRC})`. Un seul dossier de cible est jamais compilé à la
fois (pas de sélection dynamique) : chaque firmware `.bin`/`.uf2` est propre à un appareil. Le
dossier `simu/` suit la même logique mais cible un exécutable PC plutôt qu'un microcontrôleur.

### 1.3 `drivers/` — pilotes de puces génériques
**À quelle fin :** fournir, une seule fois, le code qui sait parler à une puce précise (IMU, par
exemple), indépendamment de la carte sur laquelle elle est montée.

**Comment :** chaque fichier (`icm42607C.h`, `sc7u22.h`, `lsm6ds.h`) expose des fonctions de bas
niveau (lecture de registre, initialisation) pour une puce. C'est `boards/`/`targets/` qui décide
**quelle** puce est présente et sur **quel** bus I2C/GPIO (via `hw_defs` → code généré), puis
`hal/imu.cpp` qui appelle la bonne fonction de `drivers/` au runtime. Exemple concret tracé :
voir le tableau `_imu_candidates[]` en section 1.1 ci-dessus — `drivers/icm42607C.cpp` et
`drivers/sc7u22.cpp` fournissent chacun un `init()`/`read()`, `boards/rm-h750/board.cpp` décide des
4 combinaisons bus/adresse à essayer, et `hal/imu.cpp::imuDetect()` fait l'arbitrage au runtime.

### 1.4 `hal/` — couche d'abstraction matérielle (HAL)
**À quelle fin :** permettre au reste du firmware (mixeur, GUI, stockage...) d'appeler une fonction
générique (« lis l'IMU », « lis un switch ») sans jamais savoir quelle puce ou quelle carte exécute
réellement l'appel.

**Comment :** chaque fichier (`imu.cpp`, `switch_driver.cpp`, `adc_driver.cpp`, `module_port.cpp`)
définit une interface stable, implémentée différemment par chaque carte. `hal/eeprom/` est la seule
partie qui sert encore une fonction matérielle directe : le stockage non-volatile des radios sans
carte SD (ancien format EEPROM).

### 1.5 `gui/` — interface utilisateur
**À quelle fin :** afficher les menus, permettre leur navigation, et refléter l'état du modèle —
avec deux implémentations radicalement différentes selon l'écran.

**Comment :** le choix entre les deux familles se fait par la macro de compilation `COLORLCD` (une
cible soit la définit, soit non — jamais les deux). Famille `128x64`/`212x64` : rendu "maison" géré
manuellement par les menus, navigation au clavier gérée par `gui/navigation/` (avec deux variantes
de layout de touches, `navigation_9x.cpp` et `navigation_x7.cpp`, selon le modèle de radio).
Famille `gui/colorlcd/` : construite sur le moteur graphique **LVGL** (`LvglWrapper.cpp`
l'initialise), avec une couche de widgets maison par-dessus (`libui/` : boutons, dialogues,
sélecteur de fichiers) ; `model/` contient un écran d'édition par aspect du modèle (courbes,
mixages, interrupteurs de fonction...) ; pas de dossier `navigation/` équivalent car LVGL gère
nativement le focus entre widgets. C'est dans `gui/colorlcd/CMakeLists.txt` que vit le bug
`HARWARE_TOUCH` documenté dans `EDGETX-BUGS.md`.

**Exemple concret tracé (chaîne d'affichage, écran couleur) :** `perMain()` (`main.cpp`, appelé
toutes les ~50 ms par `menusTask()`, section 5) appelle `MainWindow::instance()->run()`
(`gui/colorlcd/libui/mainwindow.cpp`), qui délègue à `LvglWrapper::instance()->run()`
(`gui/colorlcd/LvglWrapper.cpp`), lequel appelle `lv_timer_handler()` — la fonction standard de la
bibliothèque LVGL qui traite les animations, les entrées (tactile/encodeur) et déclenche le
rafraîchissement de l'écran. EdgeTX n'a donc pas sa propre boucle de rendu sur écran couleur : il
délègue entièrement à LVGL, et se contente d'appeler cette fonction au bon rythme depuis sa propre
boucle de tâche.

### 1.6 `pulses/` — protocoles RF, côté émission
**À quelle fin :** transformer les valeurs de canaux calculées par le mixeur en trame électrique
conforme au protocole attendu par le module RF installé (interne ou externe).

**Comment :** détaillé en profondeur section 4 — un pilote par protocole (`struct
etx_proto_driver_t`), sélectionné dynamiquement selon la configuration du modèle, appelé depuis
`pulsesSendChannels()`. Pour ELRS : `CrossfireDriver`, car ELRS implémente le protocole CRSF/TBS
Crossfire — EdgeTX ne distingue pas les deux à ce niveau.

### 1.7 `io/` — mise à jour firmware des modules externes et récepteurs
**À quelle fin :** permettre à la radio de reflasher un module RF externe ou un récepteur, **sans
passer par un ordinateur** — ex: mettre à jour un récepteur ELRS directement depuis la radio.

**Comment :** vérifié dans `io/uf2_flash.cpp` : une classe `UF2FirmwareUpdate` avec une méthode
`flashFirmware(filename, ...)` — elle lit un fichier `.uf2` depuis la carte SD et le transmet au
périphérique cible par le port série du module. **Distinct du bootloader de la radio elle-même**
(section 1.13) : ici, c'est la radio (déjà démarrée, en fonctionnement normal) qui reflashe un
*autre* appareil, pas elle-même.

### 1.8 `telemetry/` — décodage de la télémétrie reçue
**À quelle fin :** faire remonter, jusqu'à l'affichage et aux alarmes de la radio, les données
envoyées en retour par le récepteur/drone (RSSI, tension batterie, GPS, etc.).

**Comment :** détaillé section 4 — une interruption UART déclenche `telemetryFrameTrigger_ISR()`,
qui réveille `_poll_frame()` (`telemetry/telemetry.cpp`), lequel appelle `drv->processFrame` du
pilote de protocole actif pour décoder la trame brute en valeurs de capteurs.

### 1.9 `storage/` — modèles et réglages
**À quelle fin :** lire et écrire sur la carte SD la configuration de la radio (`radio.yml`) et
celle de chaque modèle (un fichier `.yml` par modèle), dans un format YAML lisible et versionnable.

**Comment :** vérifié dans `storage/sdcard_yaml.cpp` et `storage/yaml/` : `yaml_parser.cpp`
implémente un parseur YAML "maison" (pas de dépendance externe), `yaml_tree_walker.cpp` parcourt
la structure, et surtout — fait notable confirmé — chaque appareil ou famille a son **propre**
fichier `yaml_datastructs_<cible>.cpp` décrivant le schéma exact de sérialisation de son modèle de
données (gx10, pa01, pl18, st16, x9e...). `storageReadRadioSettings()` est la fonction appelée dès
le démarrage (section 5) pour charger `radio.yml` avant que quoi que ce soit d'autre ne démarre.

**Exemple concret tracé (chargement d'un modèle) :** `readModelYaml()` (`storage/sdcard_yaml.cpp`)
appelle `get_modeldata_nodes()` pour obtenir l'arbre `YamlNode` **du fichier `yaml_datastructs_
<cible>.cpp` compilé pour cet appareil** (une seule version de cette fonction existe dans le
binaire final — exactement le même principe de sélection par cible qu'en section 1.2). Un
`YamlTreeWalker` parcourt ensuite cet arbre en lisant le texte YAML du fichier `.yml`, et écrit
directement les valeurs dans le buffer mémoire brut (`buffer`, en réalité la structure `g_model`
castée en octets) — il n'y a pas d'étape intermédiaire de désérialisation générique : le schéma
par cible EST le code qui sait où écrire chaque valeur en mémoire.

### 1.10 `tasks/` + `tasks.cpp` (racine) — tâches RTOS
**À quelle fin :** découper le travail du firmware en tâches concurrentes avec des priorités
différentes, pour que l'interface ne bloque jamais le calcul temps-réel critique (le mixage).

**Comment :** détaillé section 3 et 5 — `tasks/mixer_task.cpp` crée la tâche `mixer` (priorité la
plus critique), `tasks.cpp` (racine) crée les tâches `menus` et `audio`. Toutes passent par
`task_create()`, la fonction d'abstraction définie dans `os/`.

### 1.11 `os/` — abstraction du système d'exploitation temps réel
**À quelle fin :** permettre au même code firmware de tourner sur trois environnements d'exécution
très différents sans `#ifdef` dispersés dans toute la base de code.

**Comment :** chaque primitive système (`task_*`, `timer_*`, `time_*`, `sleep_*`, `async_*`) existe
en trois fichiers séparés — `_freertos` (radio réelle, sur **FreeRTOS**), `_native` (simulateur PC,
sur les threads natifs de l'OS hôte), `_nortos` (bootloader, sans RTOS, boucle d'attente simple) —
et seul le fichier correspondant à la cible de compilation est effectivement compilé.

### 1.12 `lua/` — moteur de scripts utilisateur
**À quelle fin :** permettre à l'utilisateur d'écrire ses propres scripts (widgets d'écran
d'accueil, télémétrie personnalisée, mixages avancés) sans recompiler le firmware.

**Comment :** vérifié dans `lua/interface.cpp` : un interpréteur **Lua** embarqué (bibliothèque
vendorisée dans `thirdparty/Lua`), avec un allocateur mémoire personnalisé (`custom_allocator.cpp`,
`ccm_allocator.cpp` — pour utiliser la mémoire CCM du STM32, plus rapide mais limitée) et une API
C++ exposée aux scripts via `api_general.cpp`/`api_model.cpp`/`api_filesystem.cpp`
(`luaL_checktype` etc., API Lua C standard). `api_colorlcd.cpp`/`api_colorlcd_lvgl.cpp` exposent en
plus le dessin à l'écran pour les widgets.

**Exemple concret tracé (exécution d'un script) :** `luaLoadScriptFileToState()` (`lua/
interface.cpp`) charge le fichier `.lua` depuis la carte SD dans un état Lua dédié (`lsWidgets`
pour les widgets d'écran d'accueil — un état Lua séparé par catégorie de script, confirmé dans
`lua_states.h`). L'exécution se fait ensuite via `lua_pcall()` (API C de Lua, « protected call ») —
vérifié à plusieurs endroits dans `lua_widget.cpp` : un script qui plante ou boucle mal ne fait pas
planter le firmware, l'erreur est récupérée et affichée (c'est la même API standard qui protège
aussi `api_colorlcd_lvgl.cpp`).

### 1.13 `bootloader/` — programme de démarrage, binaire séparé du firmware principal
**À quelle fin :** être le **tout premier code exécuté à la mise sous tension**, avant même le
firmware principal — décider s'il faut démarrer normalement ou rester en mode maintenance
(reflashage).

**Comment :** vérifié dans `bootloader/boot.cpp`, fonction `bootloaderInitApp()` — exécutée avant
le `main()` du firmware documenté section 5 : initialise l'alimentation et les touches
(`pwrInit()`, `keysInit()`), puis teste si une **touche est maintenue au démarrage**
(`boardBLStartCondition()`) ou si un redémarrage en DFU a été explicitement demandé
(`abnormalRebootGetCmd() == REBOOT_CMD_DFU`). Si aucun des deux : saute directement vers le
firmware principal (`jumpTo(APP_START_ADDRESS)`) — le `main()` de la section 5 n'est donc **jamais
le vrai premier code exécuté sur le matériel réel**, seulement en simulateur. Sinon : reste en
bootloader et active `boot_dfu.cpp` (USB DFU) ou `boot_uf2.cpp` (lecture d'un `.uf2` depuis la
carte SD) pour reflasher le firmware lui-même.

**Le bootloader délègue à des points d'entrée implémentés par la carte elle-même** (vérifié par
lecture complète de `boards/rm-h750/board.cpp`, lignes 112-160) : `bootloaderInitApp()` appelle
`boardBLEarlyInit()`, et avant de sauter vers le firmware, `boardBLPreJump()`. Pour `rm-h750` (donc
la GX10), ces hooks ne sont **pas** de simples no-ops — ils gèrent une contrainte matérielle réelle
du codec audio **TAS2505** : son commentaire cite directement la documentation constructeur
(datasheet TI, section 4.2) — la broche de reset du codec doit être maintenue **basse** pendant
toute l'init précoce (`boardBLEarlyInit()`) et n'est repassée **haute** qu'au tout dernier moment,
juste avant le saut vers le firmware (`boardBLPreJump()`). Si ce bootloader décide de **rester**
en mode maintenance (`boardBLInit()`), il enregistre alors les pilotes de flash interne et externe
pour le DFU/UF2 — et **fait notable** : le bootloader enregistre toujours la flash QSPI externe
avec une taille **fixe de 8 Mo** (`boardBLInit()`, ligne 159), alors que le firmware principal
(`boardInit()`, section 1 point 1) utilise la macro `QSPI_FLASH_SIZE`, qui vaut 16 Mo ou 8 Mo selon
l'appareil exact (section 8.3 de `FAMILLE-EDGETX.md`) — le bootloader partagé par toute la famille
`rm-h750` reste donc volontairement conservateur sur la taille de flash qu'il expose, quel que soit
l'appareil réel.

### 1.14 `thirdparty/` — bibliothèques externes vendorisées
**À quelle fin :** réutiliser des briques logicielles matures (RTOS, moteur graphique, système de
fichiers) plutôt que les réécrire, tout en gardant leur code dans le dépôt (vendoring) pour ne
dépendre d'aucun gestionnaire de paquets externe au moment du build.

**Comment :** chaque bibliothèque est intégrée au système CMake soit par `add_subdirectory()`
(ex: `thirdparty/printf`, `thirdparty/AccessDenied`, vérifié dans `radio/src/CMakeLists.txt`), soit
simplement compilée comme source additionnelle dans la cible `firmware`. FreeRTOS fournit
l'ordonnanceur RTOS (section 1.11), LVGL le moteur graphique (section 1.5), FatFs l'accès à la
carte SD (section 1.9), Lua l'interpréteur de scripts (section 1.12).

### 1.15 `tests/` — tests unitaires
**À quelle fin :** protéger les protocoles et sous-systèmes critiques (décodage trame, stockage)
contre les régressions, sans matériel physique.

**Comment :** vérifié dans `tests/CMakeLists.txt` — une cible `gtests-radio` (exécutable
**Google Test**, `EXCLUDE_FROM_ALL` : **pas construite par défaut**, seulement sur demande
explicite) liée à `gtests-radio-lib`. Cette cible n'existe que dans un **build simulateur** (sous la
condition qui inclut aussi `targets/simu`) : les tests tournent sur PC, jamais sur le
microcontrôleur cible.

### 1.16 `fonts/` — polices embarquées
**À quelle fin :** afficher du texte à l'écran sans dépendre d'un moteur de rendu de police au
runtime (trop lourd pour un microcontrôleur).

**Comment :** vérifié dans `fonts/CMakeLists.txt` — les polices sont pré-converties en bitmaps
LVGL (`lv_font_*.c`), et surtout, la **taille de police suit la résolution d'écran** : la variable
`BITMAPS_DIR` (ex: `320x240`, `800x480`) sélectionne automatiquement un sous-dossier `sml`/`std`/
`lrg` — une cible à petit écran comme la PA01/GX10 reçoit des polices plus compactes qu'une
TX16S MK3 à écran 800×480, sans configuration manuelle par appareil.

### 1.17 `bitmaps/` — images organisées par résolution d'écran
**À quelle fin :** fournir les icônes et images d'interface à la bonne résolution native pour
chaque taille d'écran, sans mise à l'échelle au runtime (coûteuse en CPU et en qualité).

**Comment :** vérifié dans `bitmaps/CMakeLists.txt` — une seule ligne,
`add_subdirectory(${BITMAPS_DIR})` : seul le sous-dossier correspondant à l'écran de la cible
compilée est inclus, les quatre autres résolutions ne sont même pas vues par le compilateur.

### 1.18 `translations/` — traductions
**À quelle fin :** afficher l'interface dans la langue du pilote, en limitant la taille du firmware
sur le matériel réel (mémoire flash restreinte).

**Comment :** vérifié dans `radio/src/CMakeLists.txt` — sur un firmware réel, **une seule langue
est compilée**, choisie à la configuration du build par la variable `TRANSLATIONS` (ex:
`-DTRANSLATIONS=FR`), qui déclenche `add_definitions(-DTRANSLATIONS_FR ...)` : changer de langue
nécessite de reflasher avec une autre valeur. Le **simulateur**, lui, compile `translations/sim/
lang_*.cpp` pour **toutes** les langues à la fois, pour permettre un changement de langue à la
volée dans EdgeTX Companion. L'option CMake `ALL_LANGUAGES` permet, quand activée, le même
changement de langue à la volée sur le firmware réel (au prix d'un firmware plus gros). `i18n/`
porte les traductions d'interface, `tts/` celles de la synthèse vocale — deux mécanismes séparés
dans le code.

---

## 2. Logique "métier" à la racine de `radio/src/` (46 fichiers `.cpp`)

Le cœur fonctionnel du firmware, qui ne dépend d'aucun appareil précis :

| Fichier(s) | Rôle |
|---|---|
| `mixer.cpp`, `mixes.cpp`, `mixer_scheduler.cpp` | Mixage des voies (cœur du calcul radio) |
| `curves.cpp` | Courbes de réponse (expo, custom curves) |
| `switches.cpp` | Interrupteurs logiques |
| `functions.cpp`, `cfn_sort.cpp` | Fonctions spéciales ("custom functions") |
| `gvars.cpp` | Variables globales de modèle |
| `timers.cpp` | Minuteries de modèle |
| `gps.cpp`, `gps_nmea.cpp`, `gps_ubx.cpp` | GPS (deux protocoles de trame supportés) |
| `vario.cpp` | Variomètre audio |
| `haptic.cpp` | Retour haptique (vibreur) |
| `bluetooth.cpp` | Bluetooth (cf. section 8.1 de `FAMILLE-EDGETX.md` pour qui l'a) |
| `trainer.cpp` | Port trainer (élève/instructeur) |
| `spacemouse.cpp`, `usb_joystick.cpp` | Périphériques USB additionnels |
| `edgetx.cpp`, `main.cpp` | Point d'entrée du firmware |

---

## 3. Le mixeur — à quelle fin, et comment

**À quelle fin :** transformer, en continu, les positions des manches/potentiomètres/interrupteurs
en valeurs de canaux de sortie (1 à 32), en appliquant courbes, mixages, limites et fonctions
spéciales du modèle — c'est le calcul central qui tourne entre "l'entrée pilote" et "la trame RF
envoyée au module".

**Comment (tracé dans `tasks/mixer_task.cpp`, `mixer_scheduler.cpp`, `mixer.cpp`) :**
1. Le mixeur vit dans sa **propre tâche RTOS** (`mixerTask()`, créée par `mixerTaskInit()`), pas
   dans la boucle d'interface.
2. Cette tâche ne tourne pas sur un minuteur fixe : elle attend une **notification RTOS**
   (`mixerSchedulerWaitForTrigger`) envoyée par `mixerSchedulerISRTrigger()`, elle-même déclenchée
   par le pilote du module RF **quand celui-ci a fini d'émettre sa trame précédente**. Conséquence
   vérifiée : c'est le **protocole RF qui dicte la cadence du mixeur** (`mixerSchedulerSetPeriod`
   reçoit la période depuis le pilote de module), pas l'inverse — pour une ELRS en paquet rapide,
   le mixeur recalcule plus souvent que pour un protocole plus lent.
3. À chaque réveil, `doMixerCalculations()` exécute dans l'ordre : lecture ADC (`getADC()`, manches/
   potards), lecture des interrupteurs (`getSwitchesPosition()`), puis `evalMixes(tick10ms)`.
4. `evalMixes()` (dans `mixer.cpp`) : gère d'abord la transition de **flight mode** (fondu/fade si
   configuré), applique les lignes de mixage du modèle (`evalFlightModeMixes`), **puis** évalue les
   fonctions spéciales (`evalFunctions`) — explicitement après le mixage mais avant les limites,
   car certaines fonctions (ex: interrupteur de sécurité) doivent voir les canaux déjà mixés avant
   que `applyLimits()` ne les écrête pour remplir `channelOutputs[]`.
5. De retour dans `mixerTask()`, `pulsesSendChannels()` est appelé immédiatement après — c'est la
   jonction vers la section 4 ci-dessous.

---

## 4. La chaîne vers ELRS (et retour télémétrie) — à quelle fin, et comment

**À quelle fin :** acheminer les valeurs de canaux calculées par le mixeur jusqu'au module RF
interne (ELRS), sous la forme du protocole que celui-ci attend, et ramener en sens inverse les
trames de télémétrie reçues du drone.

**Comment (tracé dans `pulses/pulses.cpp`, `pulses/crossfire.cpp`, `telemetry/telemetry.cpp`) :**
1. **Fait vérifié et notable** : EdgeTX n'a **aucun pilote nommé "ELRS" ou "ExpressLRS"**. Le
   protocole sélectionné pour un module ELRS est `PROTOCOL_CHANNELS_CROSSFIRE`, qui instancie
   `CrossfireDriver` (`pulses/crossfire.cpp`). ELRS est pris en charge **parce qu'il implémente
   lui-même le protocole CRSF (Crossfire)** côté firmware ELRS — EdgeTX ne distingue pas TBS
   Crossfire d'ELRS à ce niveau, il parle juste "CRSF" à l'UART du module interne.
2. `pulsesSendChannels()` (appelé depuis `mixerTask()`) boucle sur les modules et appelle
   `pulsesSendNextFrame()`, qui : (a) vérifie/instancie le bon pilote de protocole selon la
   configuration du modèle, (b) vérifie que la trame précédente est bien partie
   (`drv->txCompleted`), (c) construit la trame via `drv->sendPulses(ctx, buffer, channelOutputs +
   offset, 16 canaux)` — `CrossfireDriver.sendPulses = crossfireSendPulses`.
3. **Retour télémétrie** : une interruption UART déclenche `telemetryFrameTrigger_ISR()` →
   `_poll_frame()` (`telemetry/telemetry.cpp`) → copie le buffer UART brut reçu du module → appelle
   `drv->processFrame` (= `crossfireProcessFrame`), qui alimente un buffer de trame par module
   (`rxBuffer`/`rxBufferCount`). C'est ce chemin qui fait remonter RSSI, tension batterie, GPS,
   etc. renvoyés par le drone/récepteur ELRS vers l'affichage télémétrie de la radio.

### 4.1 Les « commandes » ELRS — ce qu'EdgeTX envoie réellement

**À quelle fin :** répondre à la question « quelles commandes EdgeTX peut-il envoyer à un module/
récepteur ELRS ? » — vérifié dans `pulses/crossfire.cpp`, `lua/api_general.cpp` et, côté ELRS, dans
le dossier `elrs/` du monorepo (`elrs/src/lua/elrs.lua`).

**Comment :** il y a en réalité **deux couches complètement différentes**, et seule la deuxième
constitue le menu de réglages ELRS que le pilote voit sur l'écran de la radio.

1. **3 commandes codées en dur dans le C++ d'EdgeTX** (`pulses/crossfire.cpp`), toutes construites
   comme des trames CRSF classiques (`COMMAND_ID` = `0x32`) :
   - `createCrossfireBindFrame()` — lance le bind (`SUBCOMMAND_CRSF` `0x10` +
     `SUBCOMMAND_CRSF_BIND` `0x01`), envoyée dès que `moduleState[module].mode ==
     MODULE_MODE_BIND`.
   - `createCrossfireModelIDFrame()` — envoie l'ID de modèle au module
     (`COMMAND_MODEL_SELECT_ID` `0x05`), à chaque démarrage de la liaison et à chaque fois que le
     module redémarre de façon inattendue (logique de "modelID resend" documentée en commentaire
     dans `setupPulsesCrossfire()` : un module ELRS stocke ses paramètres RF par `modelID`, donc un
     module qui a réinitialisé sans recevoir ce rappel retomberait sur les paramètres du modèle 0).
   - `createCrossfirePingFrame()` — découverte de périphérique (`PING_DEVICES_ID` `0x28`), envoyée
     tant que `crossfireModuleStatus[module].queryCompleted == false`.
2. **Un canal générique vers Lua** : `crossfireTelemetryPush(command, {octets...})` /
   `crossfireTelemetryPop()` (`lua/api_general.cpp`) permettent à un script Lua de construire/lire
   **n'importe quelle** trame CRSF brute, via le même buffer de sortie que les 3 commandes
   ci-dessus (`outputTelemetryBuffer`). EdgeTX ne connaît pas le contenu : il relaie juste des
   octets.
3. **Le vrai menu ELRS (Packet Rate, Power, Telem Ratio, Model Match, VTX, WiFi, Backpack...) n'est
   pas dans EdgeTX** : c'est un script Lua fourni par le projet ELRS lui-même
   (`elrs/src/lua/elrs.lua`, 967 lignes, lu en entier), qui utilise exclusivement ce canal générique
   avec 6 octets de commande CRSF (aucun n'est nommé en constante côté EdgeTX, ce sont des
   littéraux hexadécimaux dans le script Lua) :
   - `0x28` — ping/découverte des appareils du bus (le même `PING_DEVICES_ID` que ci-dessus).
   - `0x29` — réponse "device info" (nom + version du module interrogé). **Effet de bord vérifié**
     (`telemetry/crossfire.cpp:404-418`) : si le nom contient "ELRS" et que la version déclarée est
     **antérieure à 4.0** (`CRSF_ELRS_MIN_VER(module, 4, 0)` faux), EdgeTX **force**
     `md->crsf.crsfArmingMode = ARMING_MODE_CH5` — l'armement par interrupteur dédié exige donc un
     firmware ELRS **4.x** sur le module ; avec un module en 3.x, l'armement repasse automatiquement
     sur le canal 5 même si un autre mode avait été choisi.
   - `0x2B` — "parameter settings entry" : le module/récepteur décrit un champ de son menu (nom,
     type, min/max, unité...) — c'est ce qui permet au menu Lua d'être **entièrement dynamique** :
     aucune entrée (Packet Rate, Power...) n'est écrite en dur dans le script, tout est découvert au
     runtime en interrogeant l'appareil connecté.
   - `0x2C` — "parameter read" : demande la valeur/un chunk d'un champ par son id.
   - `0x2D` — "parameter write" : écrit une nouvelle valeur dans un champ (`fieldIntSave()`), et sert
     aussi aux boîtes de confirmation internes au script (`lcsConfirmed`/`lcsCancel`/`lcsQuery`).
   - `0x2E` — extension de statut spécifique ELRS (liée aux "elrsFlags"/infos de lien affichées en
     haut du menu).

   **Conséquence vérifiée** : il n'existe donc **aucune liste statique** des commandes ELRS
   (« Bind », « WiFi », « Model Match »...) dans le code source d'EdgeTX ou d'ELRS — ce sont des
   champs dont le nom, la plage de valeurs et la présence sont décidés **par le firmware ELRS
   connecté au moment de l'exécution**, et transmis dynamiquement via les 6 commandes ci-dessus. Le
   script Lua n'est qu'un moteur d'affichage générique pour ce protocole de paramètres CRSF.

### 4.2 « Télémétrie Betaflight » dans EdgeTX — ce qui est vraiment reçu

**À quelle fin :** répondre à la question « qu'est-ce qu'EdgeTX affiche comme télémétrie quand le
contrôleur de vol est un Betaflight ? » — vérifié dans `telemetry/crossfire.cpp` côté EdgeTX et
`betaflight/src/main/telemetry/crsf.c` (dossier `betaflight/` du monorepo) côté Betaflight.

**Comment :** **il n'existe pas de protocole de télémétrie spécifique à Betaflight dans EdgeTX.**
Betaflight, quand il est relié à la radio via un récepteur ELRS/Crossfire, envoie sa télémétrie en
CRSF standard — exactement le même protocole, et donc exactement la même table de capteurs
(`crossfireSensors[]`, `telemetry/crossfire.cpp`, lue en entier) que n'importe quel autre
contrôleur de vol compatible CRSF (iNAV, ArduPilot...). EdgeTX ne sait pas, et n'a pas besoin de
savoir, quel firmware tourne sur le FC. La table complète des capteurs décodés :

| Trame CRSF | Capteur(s) EdgeTX | Unité |
|---|---|---|
| `LINK_ID` (`0x14`) | RSSI RX1/RX2, qualité RX, SNR RX, antenne, mode RF, puissance TX, RSSI TX, qualité TX, SNR TX | dBm / % / dB |
| `LINK_RX_ID` (`0x1C`) | RSSI RX (%), puissance RF RX | % / dBm |
| `LINK_TX_ID` (`0x1D`) | RSSI TX (%), puissance TX, FPS TX | % / dBm / Hz |
| `BATTERY_ID` (`0x08`) | tension, courant, capacité consommée, % restant | V / A / mAh / % |
| `GPS_ID` (`0x02`) | latitude/longitude, vitesse sol, cap, altitude GPS, satellites | — / km/h / ° / m |
| `GPS_TIME_ID` (`0x03`) | date + heure GPS | — |
| `ATTITUDE_ID` (`0x1E`) | tangage, roulis, lacet | radians |
| `FLIGHT_MODE_ID` (`0x21`) | mode de vol, **texte libre envoyé par le FC** | texte |
| `CF_VARIO_ID` (`0x07`) | vitesse verticale | m/s |
| `BARO_ALT_ID` (`0x09`) | altitude barométrique (+ vario TBS/ELRS selon la longueur de trame) | m |
| `AIRSPEED_ID` (`0x0A`) | vitesse air | km/h |
| `CF_RPM_ID` (`0x0C`) | RPM (jusqu'à plusieurs capteurs par trame) | tr/min |
| `TEMP_ID` (`0x0D`) | température (jusqu'à plusieurs capteurs par trame) | °C |
| `CELLS_ID` (`0x0E`) | tension par cellule (≤ 8) ou tableau de tensions selon l'octet `sensorID` | V |

  Le cas `FLIGHT_MODE_ID` est le seul endroit où le texte vient **mot pour mot** du firmware du FC
  — EdgeTX ne fait qu'afficher la chaîne reçue (`setTelemetryText()`, 16 caractères max). **Vérifié
  dans `betaflight/src/main/telemetry/crsf.c::crsfFrameFlightMode()`** (lu en entier) : Betaflight
  envoie un des mots suivants, par ordre de priorité décroissante — `!FS!` (failsafe), `RTH` (GPS
  rescue), `PASS` (passthrough), `POSH`/`PHFL` (position hold, échec de maintien de position),
  `ALTH` (altitude hold), `ANGL` (angle), `HOR` (horizon), `CHIR` (chirp), `AIR` (airmode actif),
  ou `ACRO` par défaut — suivi, **si désarmé**, d'un suffixe `*` (prêt à armer), `!` (armement
  désactivé) ou `?` (GPS rescue indisponible). C'est ce texte précis (ex: `ACRO*`, `ANGL`, `!FS!`)
  qui s'affiche tel quel dans le capteur "Flight mode" d'EdgeTX — EdgeTX ne traduit ni n'interprète
  ces codes, il les relaie.

### 4.3 Inventaire complet des 38 capteurs CRSF décodés par EdgeTX, classés par rôle

**À quelle fin :** lister **exhaustivement** tous les capteurs que la table `crossfireSensors[]`
(`telemetry/crossfire.cpp`, lue en entier) peut produire — pas un sous-ensemble choisi, la totalité
des 38 entrées de l'énumération `CrossfireSensorIndexes` (`telemetry/crossfire.h`), chacune
vérifiée contre le `case` qui la remplit dans `processCrossfireTelemetryFrame()`.

**Comment — 6 rôles fonctionnels, vérifiés par la trame CRSF d'origine de chaque capteur :**

**A. Qualité de la liaison RF (15 capteurs, tous issus de `LINK_ID`/`LINK_RX_ID`/`LINK_TX_ID`)**

| Capteur | Unité | Détail vérifié |
|---|---|---|
| RSSI RX antenne 1 / antenne 2 | dBm | 2 capteurs séparés (diversité d'antenne) |
| Qualité RX (LQ) | % | taux de paquets reçus avec succès |
| SNR RX | dB | rapport signal/bruit côté récepteur |
| Antenne active | brut (0/1) | **+1 si module ELRS** (`crossfireModuleStatus[].isELRS`), sinon valeur brute — ELRS affiche "Antenne 1/2", les autres juste 0/1 |
| Mode RF | brut | code numérique du mode RF (ex: paquet rate), non traduit en texte par EdgeTX lui-même |
| Puissance TX (mW) | mW | **valeur codée, pas brute** : un octet 0-8 est relu via la table `power_values[] = {0,10,25,100,500,1000,2000,250,50}` — ce sont les 9 paliers de puissance qu'ELRS connaît |
| RSSI TX | dBm | côté émetteur (retour du récepteur vers la radio) |
| Qualité TX (LQ) | % | |
| SNR TX | dB | |
| RSSI RX (%) | % | forme alternative en pourcentage (trame `LINK_RX_ID`) |
| Puissance RF RX | dBm | idem, trame `LINK_RX_ID` |
| RSSI TX (%) | % | forme alternative, trame `LINK_TX_ID` |
| Puissance RF TX | dBm | trame `LINK_TX_ID` (différent du "Puissance TX (mW)" ci-dessus, qui vient de `LINK_ID`) |
| FPS TX | Hz | fréquence de trames effective, `LINK_TX_ID`, valeur ×10 |

**B. Alimentation / batterie (6 capteurs, `BATTERY_ID` + `CELLS_ID`)**

| Capteur | Unité | Détail vérifié |
|---|---|---|
| Tension batterie | V (1 décimale) | |
| Courant | A (1 décimale) | |
| Capacité consommée | mAh | |
| Batterie restante | % | |
| Cellules (tension par cellule) | V (2 décimales) | `CELLS_ID`, jusqu'à 8 cellules, un `sensorID` < 128 sélectionne ce mode |
| Tableau de tensions (Volt array) | V (2 décimales) | **même trame `CELLS_ID`** que les cellules, mais `sensorID` ≥ 128 bascule le code vers ce mode alternatif — un seul frame CRSF, deux interprétations possibles selon un seuil sur l'octet `sensorID` |

**C. Navigation / position (7 capteurs, `GPS_ID` + `GPS_TIME_ID`)**

| Capteur | Unité | Détail vérifié |
|---|---|---|
| Latitude / Longitude | coordonnées GPS | 2 capteurs séparés, unité convertie en `UNIT_GPS` à l'affichage (`crossfireSetDefault()`) |
| Vitesse sol | km/h (1 décimale) | |
| Cap | ° (2 décimales) | |
| Altitude GPS | m | valeur brute **- 1000** (offset de la trame CRSF) |
| Satellites | brut (nombre) | |
| Date + heure GPS | date/heure | `GPS_TIME_ID`, trame séparée — produit **deux** `setTelemetryValue()` (date et heure) à partir d'un seul frame, distingués par un octet discriminant (`0xFF` en poids faible pour la date) |

**D. Attitude / état de vol (4 capteurs, `ATTITUDE_ID` + `FLIGHT_MODE_ID`)**

| Capteur | Unité | Détail vérifié |
|---|---|---|
| Tangage (pitch) | radians | déclaré précision 3 dans la table, mais **plafonné à 2** décimales à la création automatique du capteur (`crossfireSetDefault()` : `min<uint8_t>(2, sensor.precision)`) |
| Roulis (roll) | radians | idem |
| Lacet (yaw) | radians | idem |
| Mode de vol | texte libre (16 car. max) | relayé tel quel, voir section 4.2 pour le détail Betaflight |

**E. Environnement / performance de vol (5 capteurs)**

| Capteur | Unité | Détail vérifié |
|---|---|---|
| Vitesse verticale (vario) | m/s | peut venir de 3 sources différentes selon la longueur de trame : `CF_VARIO_ID` direct, ou dérivée d'un `BARO_ALT_ID` étendu à 5 octets (formule exponentielle TBS, constantes `Kl=100`/`Kr=.026`) ou 6+ octets (format ELRS direct) |
| Altitude barométrique | m | `BARO_ALT_ID` — deux unités possibles selon le bit de poids fort de la valeur reçue (mètres directs, ou dixièmes de mètre avec offset -10000) |
| Vitesse air | km/h | `AIRSPEED_ID`, valeur brute en dixièmes convertie par la précision d'affichage |
| RPM | tr/min | `CF_RPM_ID` — **jusqu'à plusieurs capteurs RPM dans une seule trame**, un `sensorID` + une boucle sur des groupes de 3 octets |
| Température | °C | `TEMP_ID` — même mécanisme multi-capteurs qu'RPM, groupes de 2 octets |

**F. Pseudo-capteur de secours (1 entrée)**

| Capteur | Unité | Détail vérifié |
|---|---|---|
| Unknown | brut | `getCrossfireSensor()` retourne cette entrée (id=0, subId=0) pour tout id/subId CRSF non reconnu par `getCrossfireSensor()` — un capteur générique "ne sais pas interpréter", jamais produit par un `case` de `processCrossfireTelemetryFrame()` lui-même |

**Total vérifié : 15 + 6 + 7 + 4 + 5 + 1 = 38**, exactement le nombre d'entrées de l'énumération
`CrossfireSensorIndexes` et de la table `crossfireSensors[]` — aucune entrée de l'une n'est restée
sans correspondance dans l'autre.

**Point de vigilance relevé en vérifiant ligne à ligne** : dans la table source, les deux premières
entrées GPS (latitude et longitude) partagent le même `subId` déclaré (`0`) — ce qui semble être une
incohérence si on lit la macro `CS()` isolément. En réalité ce n'est pas un bug : `getCrossfireSensor()`
n'utilise ce `subId` que pour les capteurs retrouvés par calcul d'offset (`LINK_ID`, `BATTERY_ID`,
etc.) ; pour `GPS_ID`, c'est `GPS_LATITUDE_INDEX`/`GPS_LONGITUDE_INDEX` qui sont utilisés directement
comme index dans `processCrossfireTelemetryFrame()`, sans recalcul depuis un `subId` lu dans la
trame — le `subId` à `0` affiché dans la déclaration de la table n'est donc jamais lu pour ces deux
entrées précises.

**Absence confirmée de capteur VTX en CRSF/ELRS.** Recherche exhaustive (zéro occurrence du mot
« vtx », insensible à la casse) dans `telemetry/crossfire.h`, `telemetry/crossfire.cpp`,
`pulses/crossfire.cpp`, `elrs/src/lua/elrs.lua` et `betaflight/src/main/telemetry/crsf.c` : **aucun
des 38 capteurs ci-dessus ne concerne le VTX**, et aucun n'en existe nulle part ailleurs dans la
chaîne CRSF de ce monorepo. Deux constats qui expliquent pourquoi :

- EdgeTX possède bel et bien des capteurs VTX, mais dans un **protocole totalement différent, Ghost**
  (`telemetry/ghost.h`/`ghost.cpp`, protocole FrSky Ghost, sans rapport avec Crossfire/ELRS) :
  4 capteurs décodés d'une seule trame `GHST_DL_VTX_STAT` (0x22) — `VFrq` (fréquence VTX, MHz, brut,
  `GHOST_ID_VTX_FREQ` 0x0008), `VPwr` (puissance VTX, mW, brut, `GHOST_ID_VTX_POWER` 0x0009), `VChn`
  (canal VTX, brut, plafonné à 8 via `min<uint8_t>(frame[7], 8)`, `GHOST_ID_VTX_CHAN` 0x000A), `VBan`
  (bande VTX, texte, converti depuis un enum `GhstVtxBand` via la table `ghstVtxBandName[]` =
  `{"- - -", "IRC", "Race", "BandE", "BandB", "BandA"}`, `GHOST_ID_VTX_BAND` 0x000B).
- Pour ELRS (notre chaîne CRSF), le VTX n'est **jamais remonté en télémétrie** — il apparaît côté
  **configuration** uniquement, comme un nœud du menu Lua générique déjà documenté en 4.1 (même
  mécanisme à 6 commandes `0x2X`) : le fichier de mock de test du menu ELRS (`elrsmock.lua`) contient
  une entrée `{name='VTX Administrator', id=8, type=11}` avec un enfant `{name='Send VTx', id=13,
  type=13, parent=8}` — un sous-menu de réglage (bande/canal/puissance à **envoyer** vers le module),
  pas une valeur de capteur renvoyée vers la radio. Betaflight, de son côté, ne transmet pas non plus
  d'information VTX via sa télémétrie CRSF (`crsf.c`, zéro occurrence).

### 4.4 Le « Backpack » ELRS — une fonctionnalité entièrement hors du code EdgeTX

**À quelle fin :** vérifier si le Backpack ELRS (module ESP32 compagnon, utilisé pour le DVR, la
tête orientable/head-tracking, le relais WiFi vers OSD/VRX) apparaît dans le code EdgeTX, par
cohérence avec la méthode déjà appliquée au VTX.

**Constat vérifié :** recherche exhaustive (`grep -rli "backpack"`) sur tout `edgetx/radio/src/` →
**zéro résultat**. Le mot « backpack » n'existe nulle part dans le code source d'EdgeTX, ni dans
`elrs.lua` (le script Lua qui tourne sur la radio). Le Backpack est une fonctionnalité **entièrement
interne au firmware ELRS**, implémentée dans `elrs/src/lib/Backpack/devBackpack.h`/`devBackpack.cpp`
(520 lignes, lues en entier) et câblée dans `tx_main.cpp`/`rx_main.cpp` — EdgeTX n'en a connaissance
sous aucune forme, ni capteur, ni commande, ni menu.

**Mécanisme réel, pour mémoire (côté ELRS uniquement) :**
- Le Backpack est un second microcontrôleur (ESP32/ESP8285) relié au module TX ou au récepteur VRX
  par un UART dédié (`BackpackOrLogStrm`), qui communique avec le firmware ELRS **en MSP**, pas en
  CRSF ni en Lua EdgeTX.
- `sendCRSFTelemetryToBackpack()` : chaque trame de télémétrie CRSF reçue par le module ELRS est
  **encapsulée telle quelle** dans un paquet MSP de type `MSP_ELRS_BACKPACK_CRSF_TLM` (0x11) et
  relayée au Backpack — c'est un simple relais passif, aucune réinterprétation.
- `processPanTiltRollPacket()` / `headtrackOverrideChannels()` : le head-tracking fonctionne en sens
  inverse — le Backpack envoie au module ELRS des valeurs d'orientation (pan/tilt/roll) codées sur
  16 bits par canal (opcode `MSP_ELRS_BACKPACK_SET_PTR`, 0x0383), qui sont ensuite **injectées comme
  canaux RC** soit directement sur les canaux CRSF existants (`headtrackOverrideChannels`), soit
  publiées vers EdgeTX comme une trame RC_CHANNELS_PACKED distincte envoyée à l'adresse
  `CRSF_ADDRESS_RADIO_TRANSMITTER` (`headtrackPublishChannelsToEdgeTX`) si le réglage choisi est
  « EdgeTX » — dans ce second cas, EdgeTX reçoit bien quelque chose du Backpack, mais sous la forme
  de **canaux RC standards**, indiscernables de n'importe quel autre canal radio : aucune API ou
  capteur spécifique « Backpack » n'existe côté EdgeTX pour cela.
- Gestion DVR (déclenchement d'enregistrement vidéo) : `BackpackDvrRecordingStateMSPOut()`, piloté
  par un canal AUX configuré côté ELRS (`config.GetDvrAux()`), avec des délais paramétrables
  (0/5/15/30/45/60/120 s avant/après le démarrage) — entièrement interne à ELRS, EdgeTX ne fait que
  fournir la valeur brute du canal AUX utilisé comme déclencheur, sans savoir que ce canal sert au
  DVR.
- Opcodes MSP du protocole Backpack recensés dans `msptypes.h` : `0x0C`/`0x0D` (activer le WiFi du
  backpack TX/VRX), `0x10` (demande de version), `0x11` (relais télémétrie CRSF), `0x30`/`0x31`
  (config, mode télémétrie), et une plage dédiée `0x0300`-`0x030D` + `0x0383` pour le protocole
  "backpack" complet (canal VRX, fréquence, état d'enregistrement, mode VRX, RSSI, tension batterie,
  firmware, buzzer, élément OSD, activation head-tracking, données PTR).
- Il existe deux variantes distinctes désignées dans le code : le **TX Backpack** (sur le module
  radio, celui documenté ci-dessus dans `devBackpack.cpp`) et le **VRx Backpack** (côté
  récepteur vidéo/lunettes, piloté par les mêmes opcodes MSP mais annoncé séparément via
  `MSP_ELRS_SET_VRX_BACKPACK_WIFI_MODE`) — aucun fichier séparé `devBackpack` n'existe pour le VRx
  dans cette arborescence ELRS ; sa configuration passe par les mêmes opcodes génériques listés
  ci-dessus, négociés depuis le module TX.

**Conclusion :** comme pour le VTX, le Backpack est une couche **entièrement propre à ELRS**, qui ne
traverse jamais vers EdgeTX autrement que comme télémétrie CRSF relayée passivement (sans qu'EdgeTX
sache qu'un Backpack existe) ou, en head-tracking, comme des canaux RC ordinaires.

### 4.5 Utiliser la GX10/EdgeTX comme télécommande d'accessoires (gimbal, caméra, largage, éclairage)

**À quelle fin :** vérifier, avec le même niveau de preuve que le reste de cette section, comment
piloter du matériel annexe sur le même aéronef (gimbal, déclenchement caméra, largage de charge,
éclairage) en plus des 4 commandes de vol, en s'appuyant uniquement sur le matériel réel de la GX10
(`gx10.json`) et le code ELRS/EdgeTX déjà lu dans ce document.

**Budget d'entrées disponible sur la GX10 (vérifié dans `boards/hw_defs/gx10.json`), au-delà des
4 manches de vol (`LH`, `LV`, `RV`, `RH`) :**

| Entrée | Type (code) | Détail |
|---|---|---|
| `SL1`, `SL2` | `FLEX`, `default: "SLIDER"` | 2 curseurs analogiques — rééditables en switch/pot selon le firmware, mais câblés par défaut en sliders |
| `SA`, `SD`, `SG`, `SH` | `2POS` | 4 interrupteurs à bascule 2 positions |
| `SB`, `SC`, `SE`, `SF` | `3POS` | 4 interrupteurs à bascule 3 positions |
| `SW1`–`SW6` | `2POS`, `is_cfs: true` | 6 boutons rétro-éclairés RGB programmables ("function switches", déjà comptés dans `GX10-PRESENTATION.md` via `NUM_FUNCTIONS_SWITCHES 6`) |
| encodeur rotatif | GPIO dédié (`rotenc` dans `gx10.json`, timer `TIM17`) | présent physiquement, mais je ne l'ai **pas retrouvé** comme source de mixage dans le code (apparaît seulement dans `keys.cpp`/`edgetx.cpp`) — à ce stade, **non confirmé** comme utilisable pour piloter un canal, probablement réservé à la navigation dans les menus |

Soit **14 switches + 2 sliders = 16 entrées discrètes/analogiques confirmées**, disponibles pour être
affectées à des canaux de sortie via la page Mixer d'EdgeTX, en plus des 4 manches.

**Limite de canaux réellement transmis — vérifiée :** EdgeTX gère en interne jusqu'à
`MAX_OUTPUT_CHANNELS = 32` canaux de mixage (CH1-CH32, `dataconstants.h`), mais le lien ELRS/CRSF qui
part vers l'aéronef est plafonné à **`CRSF_NUM_CHANNELS = 16`** (`elrs/src/include/common.h`, ligne
280) — c'est la limite réelle, pas 32. En retirant les 4 canaux de vol (roll/pitch/throttle/yaw), il
reste **12 canaux** utilisables pour des accessoires, ce qui correspond très exactement au nombre
d'entrées physiques disponibles ci-dessus (hors encodeur).

**Côté radio (EdgeTX) — comment affecter une entrée à un canal d'accessoire :**
- Page **Mixer** du modèle : ajouter une ligne sur le canal voulu (CH5 à CH16), source = le
  switch/slider désiré, avec poids/offset/courbe comme pour n'importe quel canal.
- Les **interrupteurs 3POS** (`SB/SC/SE/SF`) permettent un réglage à 3 états sur un seul canal (utile
  pour un largage avec position de sécurité centrale, par exemple : position basse = verrouillé,
  haute = largage, centrale = neutre).
- Les **boutons `SW1`-`SW6`** sont rétro-éclairés RGB et adressables indépendamment du canal lui-même
  — intéressant pour donner un retour visuel direct sur l'état d'un accessoire (ex. LED verte quand
  l'éclairage est actif) sans dépendre d'un écran.
- Les **interrupteurs/switchs logiques** (« Logical Switches ») et les **fonctions spéciales**
  (« Special Functions ») d'EdgeTX permettent d'ajouter des verrous (ex. interdire le largage si le
  modèle n'est pas armé) ou de déclencher plusieurs effets à partir d'une seule action — non détaillé
  ici au niveau du code (hors du périmètre de cette question), mais ce sont les mécanismes natifs à
  utiliser plutôt que de réinventer une logique côté ELRS.

**Côté réception — deux façons concrètes de faire agir un canal d'accessoire sur le matériel, vérifiées dans le code ELRS :**

1. **Récepteur ELRS autonome, sans passer par le contrôleur de vol** : chaque broche GPIO du
   récepteur ELRS peut être configurée indépendamment pour relayer l'un des 16 canaux CRSF, avec un
   mode de sortie au choix (`devServoOutput.cpp`, 504 lignes, enum `eServoOutputMode` complet relu
   dans `common.h`) :
   - `som50Hz`/`som60Hz`/`som100Hz`/`som160Hz`/`som333Hz`/`som400Hz` — PWM "Servo" classique
     (988-2012 µs) à la fréquence de rafraîchissement choisie → **gimbal** ou tout servo standard.
   - `som10KHzDuty` — rapport cyclique PWM à 10 kHz → idéal pour un **variateur d'éclairage** LED
     dimmable plutôt qu'un simple tout-ou-rien.
   - `somOnOff` — sortie numérique 0/1 pure → **largage** (pilotage d'un relais/MOSFET) ou
     **éclairage** simple on/off, ou déclenchement d'obturateur caméra par contact sec.
   - `somDShot`/`somDShot3D` — protocole DShot300, pensé pour moteurs, pas pour ces accessoires.
   - `somSerial`/`somSCL`/`somSDA`/`somSerial1RX`/`somSerial1TX`/`somSerial2RX`/`somSerial2TX` —
     réaffectation de la broche en UART ou I2C secondaire, pertinent si l'accessoire (ex. un module
     caméra) se pilote par un lien série/I2C plutôt que par un niveau PWM.
   - Chaque sortie a en plus un réglage de polarité indépendant (`eOutputDrive` : `odDirect`,
     `odLowSide`, `odInverted`) — utile pour piloter correctement un MOSFET côté bas qui inverse le
     signal, typiquement pour une charge d'éclairage ou un relais de largage.
2. **Via le contrôleur de vol (Betaflight)** plutôt qu'un récepteur autonome : les canaux AUX
   excédentaires remontent dans Betaflight où ils peuvent être assignés à une sortie servo dédiée ou
   à un mode ("box") — **ce point précis n'a pas été vérifié dans le code Betaflight de ce monorepo
   pour cette question** (le fichier `telemetry/crsf.c` déjà lu ne couvre que la télémétrie
   descendante, pas la configuration des servos/modes) ; si ce chemin t'intéresse, il faudrait lire
   spécifiquement `src/main/fc/rc_modes.c` et la configuration des sorties servo de Betaflight avant
   de l'affirmer avec le même niveau de certitude que le reste de cette section.

**Non trouvé / à vérifier si besoin :** l'encodeur rotatif comme source de canal. La question du
geofence/retour auto côté Betaflight, laissée ouverte ci-dessus, a été vérifiée dans la section 4.6
qui suit.

### 4.6 Périmètre (geofence) et retour automatique séparé — vérifiés côté Betaflight

**À quelle fin :** élucider ce qui était laissé en suspens en 4.5 — Betaflight a-t-il un vrai
« mur virtuel » qui empêche de dépasser une limite, et un retour automatique déclenché par un
simple switch, indépendant de ce mur ? Les deux existent, mais ce sont **deux mécanismes distincts**
dans le code, avec chacun ses propres conditions d'activation.

**1. Le « mur virtuel » = geofence Autopilot, une limite de distance horizontale, pas une altitude max**

Config vérifiée dans `pg/autopilot.h` : `maxDistanceFromHomeM` (mètres, 0 = désactivé, défaut 0) et
`geofenceAction` (`AP_GEOFENCE_LAND` = atterrir sur place, défaut le plus sûr ; `AP_GEOFENCE_RTH` =
retour au point de départ puis atterrissage). Enforcement vérifié dans `checkGeofence()`
(`flight/flight_plan_nav.c`) : à chaque cycle, si `GPS_distanceToHome` dépasse `maxDistanceFromHomeM`,
l'action configurée est déclenchée immédiatement. **Important, point non approximé :** c'est une
limite de **distance horizontale** depuis le point de décollage (un cylindre, pas un plafond) —
**aucune limite d'altitude maximale n'a été trouvée** dans tout le code consulté (seul
`launch_max_altitude` existe, mais c'est un paramètre d'assistance au lancement d'une aile, sans
rapport avec une limite de sécurité en vol).

**Condition d'activation du mur, vérifiée et non évidente** : `checkGeofence()` n'est appelé que si
`fp.state == FP_NAV_TARGETING || fp.state == FP_NAV_HOLDING` (`flight_plan_nav.c`, ligne ~2493), et
cette machine à états n'avance que si `flightPlanNavUpdate()` est appelé depuis `fc/core.c`, lui-même
conditionné à `autopilotRequested == true`. Cette variable est vraie dans 3 cas précis
(`fc/core.c` ~ligne 1193-1198) :
- le switch **`BOXAUTOPILOT`** est actif (mode Autopilote/Position-Hold engagé), ou
- un retour via `BOXGPSRESCUE` est en cours (voir point 2 ci-dessous, `rescueSwitchRequest`), ou
- un failsafe est en phase `FAILSAFE_AUTOPILOT`.

**Donc le mur virtuel ne protège pas en permanence en vol manuel (Acro/Angle/Horizon) sans navigation
active** — il faut que le mode Autopilote soit engagé (par switch, ou automatiquement via GPS Rescue
ou un failsafe) pour que la limite de distance soit effectivement surveillée et appliquée.

**2. Le retour automatique séparé = `BOXGPSRESCUE`, déclenché par un switch dédié**

Confirmé : `BOXGPSRESCUE` est un mode boîte (box mode) comme n'importe quel autre, assignable à un
switch EdgeTX via un canal AUX exactement comme documenté en 4.5 — aucune mécanique Lua ou EdgeTX
spécifique, c'est la chaîne standard switch→canal→mode Betaflight. Deux implémentations coexistent
dans le code de cette version, vérifiées toutes les deux :
- **Pour un multirotor** (notre cas) : un contrôleur dédié `gpsRescueUpdate()`
  (`flight/gps_rescue_multirotor.c`, tâche planifiée à fréquence fixe `TASK_GPS_RESCUE_RATE_HZ`) gère
  lui-même la montée initiale (`initialClimbM`, `ascendRate`), l'altitude de retour
  (`returnAltitudeM`), la vitesse de croisière du retour (`groundSpeedCmS`), la phase de descente
  (`descentDistanceM`, `descendRate`), des vérifications de cohérence (`sanityChecks`), un nombre
  minimum de satellites GPS (`minSats`) et une option pour autoriser l'armement sans fix GPS
  (`allowArmingWithoutFix`) — tous ces champs confirmés dans `pg/gps_rescue_multirotor.h`.
- **Un second chemin, plus récent, coexiste** dans `fc/core.c` (~lignes 1167-1188) : tenir
  `BOXGPSRESCUE` déclenche aussi `flightPlanNavStageRescuePlan()`, qui tente de faire voler un plan de
  retour via le même moteur de navigation générique que l'Autopilote (`flight_plan_nav.c`), avec
  dégradation automatique vers une simple descente contrôlée en altitude si aucun point de départ ou
  fix GPS n'est disponible pour planifier un vrai retour. **Je n'ai pas élucidé lequel des deux
  chemins est réellement actif en pratique sur cette version précise** (les deux existent dans le
  code lu, possible coexistence ancien/nouveau système en cours de transition) — à creuser plus avant
  si tu as besoin d'une certitude totale sur ce point précis.
- Dans les deux cas, **`BOXGPSRESCUE` est bien indépendant du mur de geofence** décrit au point 1 : tu
  peux l'assigner à son propre switch sans toucher à `BOXAUTOPILOT`, exactement comme demandé.

**Pour mémoire, gimbal/LED/modules** : mécanisme déjà entièrement vérifié en 4.5 (sorties PWM/on-off
du récepteur ELRS autonome, ou canaux AUX vers Betaflight) — rien de nouveau à ajouter ici, ces
deux sujets (geofence/RTH d'un côté, accessoires de l'autre) sont des mécanismes séparés qui peuvent
coexister sans conflit sur les mêmes 12 canaux disponibles.

---

## 5. Séquence de démarrage (boot) — à quelle fin, et comment

**À quelle fin :** amener la radio d'une mise sous tension (aucun état logiciel) à un firmware
pleinement opérationnel (écran, mixeur, SD, modules RF) dans un ordre qui garantit qu'aucun sous-
système n'est utilisé avant d'être prêt, et qui peut détecter très tôt une incompatibilité matériel/
firmware avant d'aller plus loin.

**Comment (tracé dans `bootloader/boot.cpp`, `edgetx.cpp` et `tasks.cpp`) :**
0. **Sur le matériel réel, le premier code exécuté n'est pas le `main()` du firmware mais celui du
   bootloader** (`bootloader/boot.cpp`, détaillé section 1.13) : il teste une touche maintenue ou
   une demande explicite de DFU, et s'il n'y en a pas, saute directement vers le firmware
   (`jumpTo(APP_START_ADDRESS)`) — les étapes suivantes ne concernent donc que ce qui se passe
   *après* ce saut (ou directement en simulateur, qui n'a pas de bootloader séparé).
1. `main()` (`edgetx.cpp`) : `boardInit()` → `modulePortInit()` + `pulsesInit()` (ports RF avant
   tout le reste, y compris l'écran) → `initLvgl()` (couleur) → `checkValidMCU()` →
   `IS_FIRMWARE_COMPATIBLE_WITH_BOARD()`.

   **`boardInit()` en détail** (vérifié pour la famille `rm-h750`, donc la GX10, dans
   `boards/rm-h750/board.cpp`) — ordre exact du code, avec une dépendance explicitement commentée
   par les auteurs : activation des interruptions → rétroéclairage (bas niveau) → LED → **ports des
   modules RF** (`boardInitModulePorts()`) → alimentation, délais, minuteries → chargeur USB → LED
   de boot → **flash externe** (`ExtFLASH_InitRuntime()` + enregistrement des pilotes flash interne
   et QSPI externe — ce découpage flash interne/QSPI est la base du support `.uf2`, et explique la
   différence 16 Mo/8 Mo de QSPI documentée dans `FAMILLE-EDGETX.md`) → USB → bandeau LED RGB →
   touches, interrupteurs, molette, écran tactile, audio, ADC, retour haptique → **`rtcInit()`**,
   avec un commentaire du code source lui-même : *"RTC must be initialized before
   rambackupRestore() is called"* (ça confirme et explique la dépendance déjà notée en section 3.f :
   la restauration RAM après crash a besoin de l'horloge RTC déjà prête) → et **en tout dernier**,
   `gyroInit()` — c'est exactement l'appel qui déclenche le tableau `_imu_candidates[]` détaillé en
   section 1.1.

   **`checkValidMCU()` en détail** : lit le registre matériel **`DBGMCU->IDCODE`** du STM32 — un
   identifiant gravé dans le silicium par ST — et le compare à l'identifiant attendu pour la
   famille de puce ciblée par la compilation (ex: `0x450` pour STM32H750/H747/H743). Si ça ne
   correspond pas, écran fatal "Wrong MCU" : c'est une vérification **au niveau du silicium**, donc
   différente de la suivante.

   **`IS_FIRMWARE_COMPATIBLE_WITH_BOARD()` — précision importante** : cette macro n'existe **que**
   pour la famille `horus` (X10/X10 Express/X12S — plusieurs révisions de carte vendues sous le
   même nom commercial au fil des ans) et pour la carte de dev `stm32h7s78-dk` (toujours vraie) —
   fait vérifié par recherche exhaustive, aucun autre des 62 appareils ne définit cette macro. Ce
   n'est donc **pas** une vérification universelle à tous les appareils, contrairement à ce que ma
   formulation précédente laissait penser : elle compare un octet d'option matériel détecté au
   runtime (`hardwareOptions.pcbrev`) à la révision de PCB attendue, spécifiquement parce que la
   gamme Horus a connu plusieurs révisions de carte sous un même nom.
2. `tasksStart()` (`tasks.cpp`) — **plus d'étapes ici que ce qui avait été dit précédemment** :
   a. Crée le mutex audio, initialise les files de télémétrie (si `LUA`), démarre le CLI (hors
      simulateur).
   b. Démarre un **minuteur logiciel de 10 ms** (`timer10msStart()`) qui appelle `per10ms()` en
      boucle — ce minuteur tourne **avant même qu'aucune tâche ne soit créée**. `per10ms()` est le
      tic d'horloge global du firmware : il incrémente `g_tmr10ms` (le compteur lu par
      `get_tmr10ms()`, utilisé partout — y compris par le mixeur, section 3), décrémente les
      compteurs de minuterie (rétroéclairage, trims), fait avancer l'horloge RTC et **sonde les
      touches** (`keysPollingCycle()`). En simulateur avec écran couleur, un second minuteur de
      1 ms fait aussi avancer le tic d'animation LVGL (`lv_tick_inc(1)`).
   c. Crée les tâches RTOS `menus` et `audio` (si `AUDIO`) — mais elles ne tournent pas encore : une
      tâche FreeRTOS créée n'est exécutée qu'une fois l'ordonnanceur démarré.
   d. **`RTOS_START()`** — vérifié dans `rtos.h` : sur le matériel réel (`FREE_RTOS`), c'est
      littéralement `vTaskStartScheduler()`, l'appel standard FreeRTOS qui démarre l'ordonnanceur et
      **ne retourne jamais** en fonctionnement normal. En simulateur, c'est une fonction **vide**
      (`{}`) — logique, puisque le simulateur utilise déjà les threads natifs de l'OS hôte
      (`os/task_native.cpp`, section 1.11) plutôt qu'un vrai ordonnanceur à démarrer. Avant cet
      appel, le firmware tourne sur la pile d'exécution initiale à une seule tâche ; après, c'est le
      planificateur RTOS qui décide quelle tâche s'exécute. Dans la boucle `menusTask` (point 5),
      le rythme de 50 ms est tenu par `sleep_until()`, qui n'est lui-même qu'un habillage direct de
      `vTaskDelayUntil()` (FreeRTOS) — le mécanisme standard de délai "à heure absolue" qui
      compense la durée déjà écoulée, pour éviter la dérive d'un simple `sleep(50)` répété.
   Le mixeur n'est **pas** créé ici directement — il l'est plus tard, depuis la tâche `menus`
   (point 4 ci-dessous).
3. La tâche `menus` (`menusTask()`) exécute d'abord **`edgeTxInit()`** (`edgetx.cpp`), en détail
   complet (version précédente de ce document simplifiait cette étape — corrigé ici) :
   a. Écran d'erreur fatale si pas de carte SD (écrans couleur uniquement à ce stade).
   b. Splash screen, puis **charge `radio.yml`** via `storageReadRadioSettings()`.
   c. Règle le rétroéclairage. Si c'est un redémarrage par watchdog/logiciel
      (`WAS_RESET_BY_WATCHDOG_OR_SOFTWARE()`) : `pwrOn()` direct, sans animation (logique : après un
      crash il n'y a pas eu de vrai appui bouton à animer). **Sinon**, `runStartupAnimation()` — le
      **geste réel d'allumage** (vérifié en entier dans `edgetx.cpp`) : tant que le bouton reste
      maintenu, une animation de progression s'affiche ; si relâché **avant** la durée minimale
      configurée ou maintenu **au-delà** de 5 s, l'allumage est annulé (`boardOff()` — la radio se
      rallume pour se réteindre aussitôt) ; entre les deux, `pwrOn()` est appelé **en cours de
      maintien** (pas au tout début de l'appui) avec un retour haptique.
   d. **Seulement si démarrage normal** (`!UNEXPECTED_SHUTDOWN()`, c'est-à-dire pas un redémarrage
      après crash/watchdog) : monte la carte SD (`sdInit()`), puis **AUTOUPDATE** — vérifie la
      présence d'un fichier de mise à jour sur la SD et, s'il s'agit d'un firmware pour la puce
      Bluetooth, le flashe automatiquement (`bluetooth.flashFirmware()`) et le supprime ensuite.
   e. `luaInitMainState()` puis, écran couleur, `luaInitThemesAndWidgets()` — **avant** le
      chargement des modèles, car un modèle peut référencer des widgets Lua qu'il faut pouvoir
      résoudre pendant sa lecture.
   f. **Chargement des données** : si démarrage normal, `storageReadAll()` (lecture complète de
      tous les modèles depuis la SD, pas seulement `radio.yml`) ; si redémarrage après crash
      (`UNEXPECTED_SHUTDOWN()`), **`rambackupRestore()`** à la place — restaure le dernier modèle
      actif depuis une sauvegarde en RAM (RTC backup RAM), **sans toucher à la carte SD** — c'est le
      "mode urgence" qui permet de ne pas perdre le modèle en vol après un crash du firmware.
   g. Configuration audio (volume), thème (écran couleur), rétroéclairage.
   h. **Seulement si démarrage normal** : vérifie le checksum des réglages — s'il a changé,
      déclenche l'**étalonnage des manches** (`startCalibration()`) au lieu du splash normal ; sinon
      joue le son de bienvenue, attend la fin du splash, charge les écrans personnalisés, vérifie
      les alarmes et l'intégrité du modèle (`checkAlarm()`, `checkAll()`), annonce le nom du modèle
      vocalement.
   i. **`pulsesStart()`** — c'est ici, à la toute fin de `edgeTxInit()`, que l'émission RF démarre
      réellement (différent de `pulsesInit()` dans `main()`, qui ne fait qu'initialiser les ports).
   j. **`WDG_ENABLE(WDG_DURATION)`** — le chien de garde matériel n'est activé qu'à la toute fin de
      `edgeTxInit()` : toutes les étapes précédentes (splash, étalonnage, lecture SD...) peuvent
      prendre du temps sans risquer un reset intempestif.
4. **Seulement après `edgeTxInit()` terminé**, `menusTask()` appelle **`mixerTaskInit()`** — le
   mixeur (section 3) démarre donc après que les réglages radio et les modèles sont chargés et que
   l'émission RF a déjà commencé, jamais avant. En simulateur, un drapeau `simuInitDone` est levé
   juste après. Si écran couleur + redémarrage après crash (`UNEXPECTED_SHUTDOWN()`), un écran
   "mode urgence" (`STR_EMERGENCY_MODE`) est affiché **à ce stade**, après que le modèle a déjà été
   restauré depuis la RAM (point 3.f).
5. **Boucle principale de `menusTask()`**, tant que `pwrCheck() != e_power_off` : appelle
   `perMain()` à **chaque tick**, puis `sleep_until(&next_tick, 50)` — un sommeil qui compense la
   durée déjà écoulée pour garder un vrai rythme de 50 ms, pas un simple `sleep(50)` qui dériverait.
   `perMain()` lui-même gère USB, batterie, rafraîchissement d'interface (`guiMain()`), verrouillage
   des touches, etc.

   **`pwrCheck()` en détail** (`edgetx.cpp`) — ce n'est pas un simple "bouton pressé = éteint" :
   - **Auto-extinction par inactivité** (`pwrOffDueToInactivity()`) : un délai configurable
     (`g_eeGeneral.pwrOffIfInactive`), mais l'horloge d'inactivité se **réinitialise** tant que la
     télémétrie reçoit des trames, qu'un câble USB actif est branché, ou qu'un élève/trainer est
     connecté — la radio ne s'éteint jamais toute seule pendant qu'elle est réellement en train de
     piloter quelque chose, même sans qu'on touche à une commande.
   - **Bouton géré matériellement** (`PWR_BUTTON_MANAGED`, simple appui, pas de maintien) : un
     appui déclenche l'extinction immédiate, **sauf** si la télémétrie est active, l'USB est
     branché, ou un trainer est connecté — auquel cas une confirmation est exigée avant de couper.
   - **Bouton à maintenir** (le cas courant) : pendant le maintien, une animation de compte à
     rebours s'affiche ; une fois le délai configuré dépassé, si télémétrie/USB/trainer sont encore
     actifs, une **boîte de dialogue de confirmation** nommée (ex: *"Modèle encore sous tension"*,
     *"USB encore connecté"*) doit être validée avant de réellement couper — sinon le relâchement
     prématuré annule l'extinction (état `PWR_CHECK_PAUSED`) et la radio reste allumée.
   - **En simulateur** : logique simplifiée — si la télémétrie est active, affiche une alerte et
     attend soit la touche Entrée (confirme l'arrêt), soit un nouvel appui sur "power" (annule).
6. **Extinction** : dès que `pwrCheck()` retourne "éteint", la boucle se termine, un bitmap de mise
   en veille est dessiné, puis **`edgeTxClose()`** (`edgetx.cpp`, lue en entier) :
   - Suspend le watchdog pour 20 s et met en pause les tâches I2C (`suspendI2CTasks`).
   - Si c'est un vrai arrêt (pas une pause USB, voir `edgeTxResume()` ci-dessous) : arrête
     l'émission RF (`pulsesStop()` — symétrique du `pulsesStart()` de fin d'`edgeTxInit()`), joue le
     son d'au revoir, coupe le retour haptique.
   - Ferme les logs, **sauvegarde le modèle courant** (`storageFlushCurrentModel()`), ajoute le
     temps de la session au chronomètre global, vérifie l'intégrité du stockage.
   - **Attend que le son "bye" ait fini de jouer**, avec un garde-fou de 5 s (pour ne jamais rester
     bloqué si l'audio part en vrille).
   - Écran couleur : ferme la fenêtre principale, décharge les outils et widgets Lua ; ferme
     l'interpréteur Lua ; **démonte la carte SD** (`sdDone()`) ; éteint les LED RGB.
   - Puis le hook `customShutdownActions()` (vide par défaut, surchargeable par carte), et enfin
     **`boardOff()`** coupe réellement l'alimentation.

   **`boardOff()` en détail** (vérifié pour `rm-h750`, lu en entier) : éteint l'écran (`lcdOff()`) →
   **attend que le bouton d'alimentation soit relâché** dans une boucle active qui continue
   d'armer le watchdog (`WDG_RESET()`) pendant l'attente, pour ne pas se faire reset pendant qu'on
   tient le bouton → coupe le SysTick → arrête le retour haptique → désactive le registre de
   sauvegarde RTC → **`pwrOff()`**, la coupure matérielle réelle. C'est pour ça qu'il faut maintenir
   le bouton un instant pour éteindre la radio : le firmware attend explicitement le relâchement
   avant de couper, pour distinguer un appui volontaire d'un rebond électrique du bouton.
   **Fait notable découvert en lisant jusqu'à la fin de la fonction** : si l'alimentation ne
   coupe malgré tout pas (ex: radio alimentée en externe pour du débogage matériel), le code ne
   s'arrête pas pour autant — il programme manuellement les registres d'alimentation du STM32H7
   pour forcer le mode **STOP** (veille profonde, `SLEEPDEEP` du Cortex-M) puis boucle indéfiniment
   sur une instruction vide, pour ne jamais retomber sur du code déjà exécuté. C'est un filet de
   sécurité pour un scénario de développement, pas pour l'usage normal.

   **`edgeTxResume()`** (`edgetx.cpp`) — fonction liée mais distincte : appelée depuis `main.cpp`
   (`handleUsbConnection()`) à la sortie du mode USB stockage de masse, **sans redémarrage complet**
   : remonte la SD si besoin, réinitialise Lua et ses widgets, relit **tout** le stockage
   (`storageReadAll()`), recharge le thème et les écrans personnalisés. Le mode stockage de masse
   USB est donc traité comme une mise en pause/reprise légère du firmware, pas comme une extinction.
7. **En parallèle, la tâche `audio`** (si `AUDIO`) tourne sa propre boucle indépendante : attend que
   la file audio soit démarrée, patiente 1 s de plus sur certaines cibles (TX16S, X12S, F16, V16 —
   le temps que l'ampli audio physique se stabilise), puis boucle toutes les **4 ms** (un rythme
   bien plus rapide que les 50 ms de `menusTask()`, nécessaire pour l'audio) en appelant
   `audioQueue.wakeup()` et, si un micro PDM est présent, en cadençant son enregistrement.

---

## 6. Nouvelle passe de recherche de bugs — méthode et résultat

**À quelle fin :** vérifier si le bug `HARWARE_TOUCH` (section `EDGETX-BUGS.md`) est un cas isolé ou
le symptôme d'une classe d'erreur plus large dans le système de build CMake.

**Méthode appliquée :** extraction de **toutes** les variables CMake définies par `set(...)` dans
tout le dépôt (186 variables) et de **toutes** les variables testées par une condition `if(VAR)`
simple (146 variables), puis recherche algorithmique (distance de Levenshtein) de paires
"variable testée / variable définie" orthographiquement très proches (distance ≤ 2) mais non
identiques — exactement la signature du bug `HARWARE_TOUCH` vs `HARDWARE_TOUCH`.

**Résultat : non trouvé.** Deux candidats proches en distance d'édition sont ressortis
(`ALL_LANGUAGES`/`AP_LANGUAGES` et `INTERNAL_MODULE_AFHDS2A`/`INTERNAL_MODULE_AFHDS3`) ; vérification
manuelle des deux confirme que ce sont des variables **distinctes et correctement définies**
chacune de leur côté (`option()` pour la première, `add_definitions` cohérent pour la seconde) —
aucune des deux n'est un bug, seulement un faux positif de la méthode. Aucune autre paire
suspecte n'a été trouvée dans tout le dépôt avec cette méthode. Je ne force pas de conclusion au-delà
de ce que la méthode permet d'affirmer : elle couvre spécifiquement les conditions CMake simples
(`if(VAR)`), pas les conditions composées (`if(A AND B)`) ni les macros C/C++ (`#if defined(...)`)
testées sans contrepartie CMake — un autre type de bug échapperait à cette méthode précise.

---

## 7. Historique des entrées

- 2026-12-18 — Création du fichier ; première entrée : cartographie complète des 18 parties de
  `radio/src/` et de la logique racine, à la demande explicite de présentation "partie par partie".
- 2026-12-18 — Ajout de 4 analyses "à quelle fin / comment" : mixeur, chaîne ELRS + retour
  télémétrie, séquence de démarrage, et une nouvelle passe de recherche de bugs (méthode
  systématique sur les variables CMake, résultat négatif documenté).
- 2026-12-18 — Remplacement de la section 1 (simple liste de fichiers) par un traitement
  "à quelle fin / comment" vérifié pour chacune des 18 zones (pas seulement celles déjà couvertes
  en détail) ; correction de la section 5 pour intégrer le bootloader, dont la lecture a révélé
  qu'il s'exécute réellement avant `main()` sur le matériel, ce qui manquait à la première version.
- 2026-12-18 — Ajout d'un exemple concret tracé dans le code pour chacune des 18 zones (pas
  seulement celles déjà creusées en profondeur) : détection dynamique de l'IMU sur `rm-h750`
  (boards/drivers/hal, tableau `_imu_candidates[]` à 4 combinaisons bus/adresse), chaîne de rendu
  `perMain → MainWindow::run → LvglWrapper::run → lv_timer_handler` (gui/colorlcd), chargement d'un
  modèle via `get_modeldata_nodes()` + `YamlTreeWalker` (storage/yaml), exécution sandboxée d'un
  script via `lua_pcall()` (lua/) — les zones targets/, io/, tasks/, os/, bootloader/, thirdparty/,
  tests/, fonts/, bitmaps/, translations/ avaient déjà un mécanisme concret vérifié dès la version
  précédente de la section 1.
- 2026-12-18 — Correction : la section 5 (boot) résumait `edgeTxInit()` de façon incomplète (à ma
  question "c'est tout ?"). Ajout des étapes manquantes, vérifiées par relecture complète de la
  fonction : AUTOUPDATE (flashage automatique du firmware Bluetooth depuis un fichier sur la SD),
  l'ordre `luaInitThemesAndWidgets()` avant `storageReadAll()`, le mode "redémarrage après crash"
  (`rambackupRestore()` au lieu de relire la SD), l'étalonnage déclenché par un checksum invalide,
  et le fait que `pulsesStart()` (début réel de l'émission RF) et l'activation du watchdog
  (`WDG_ENABLE`) n'arrivent qu'à la toute fin de `edgeTxInit()`, pas avant.
- 2026-12-18 — Complément final (à ma question "en entier ?") : lecture complète de `tasks.cpp`.
  Ajout du contenu réel de `tasksStart()` (minuteur logiciel de 10 ms démarré avant toute tâche,
  qui fait tourner `per10ms()` — l'horloge globale `g_tmr10ms` et le sondage des touches —, puis
  `RTOS_START()` qui démarre réellement l'ordonnanceur et ne retourne jamais sur le matériel réel),
  de la boucle complète de `menusTask()` (rythme de 50 ms compensé par `sleep_until`, séquence
  d'extinction `edgeTxClose`/`customShutdownActions`/`boardOff`), et de la tâche `audio` en
  parallèle (délai de stabilisation ampli sur certaines cibles, cadence de 4 ms). Avec ceci, la
  chaîne de démarrage est couverte du tout premier cycle d'horloge jusqu'à l'extinction.
- 2026-12-18 — Passe "en profondeur" sur les fonctions qui restaient des boîtes noires : contenu
  réel de `boardInit()` pour `rm-h750` (ordre exact, avec la dépendance RTC-avant-rambackup
  commentée dans le code source lui-même, et `gyroInit()` en tout dernier), de `checkValidMCU()`
  (comparaison de l'ID silicium STM32 `DBGMCU->IDCODE`, distincte de la vérification de révision de
  carte), de `IS_FIRMWARE_COMPATIBLE_WITH_BOARD()` (**correction** : n'existe que pour la famille
  Horus et la carte de dev, pas universelle à tous les appareils), de `RTOS_START()`/`sleep_until()`
  (habillages directs de `vTaskStartScheduler()`/`vTaskDelayUntil()` de FreeRTOS), et de
  `boardOff()` (attente du relâchement du bouton d'alimentation avec armement continu du watchdog).
- 2026-12-18 — Lecture **intégrale** de `edgetx.cpp` (2328 lignes) et de `boards/rm-h750/board.cpp`
  (256 lignes), d'un bout à l'autre et non plus par extraits ciblés, à la demande explicite de ne
  pas fonder l'analyse sur des fragments. Compléments substantiels qui en ressortent :
  - `pwrCheck()` : la télémétrie active, l'USB branché ou un trainer connecté réinitialisent
    l'horloge d'auto-extinction par inactivité, et bloquent/retardent l'extinction par bouton tant
    qu'une confirmation explicite n'est pas donnée.
  - `edgeTxClose()` traité en entier (sauvegarde du modèle, attente du son "bye" avec garde-fou de
    5 s, démontage SD, etc.) et ajout d'`edgeTxResume()`, jusque-là non documentée : le mode USB
    stockage de masse est une pause/reprise légère, pas une extinction complète.
  - `runStartupAnimation()` précisée : c'est un vrai geste d'allumage par maintien du bouton, avec
    une fenêtre de durée (annulé si trop court ou trop long).
  - `boardOff()` : découverte d'un filet de sécurité non documenté jusqu'ici — si l'alimentation ne
    coupe pas (débogage matériel), le code force manuellement le mode STOP du STM32H7 et boucle à
    l'infini, plutôt que de continuer à exécuter du code sur un MCU qui ne devrait plus être
    alimenté.
  - Les hooks de démarrage du bootloader (`boardBLEarlyInit`/`boardBLPreJump`/`boardBLInit`) sont
    en réalité implémentés par la carte elle-même (`rm-h750`), pas vides : ils gèrent la séquence de
    reset du codec audio TAS2505 (contrainte citée depuis la documentation constructeur dans le
    commentaire du code) et révèlent une asymétrie de taille de flash QSPI (8 Mo fixe dans le
    bootloader, taille réelle variable dans le firmware).
- 2026-12-18 — Ajout des sections 4.1 et 4.2, suite à la question « quelles sont les commandes ELRS
  et la télémétrie Betaflight dans EdgeTX ». Profite pour la première fois du monorepo pour
  vérifier **les deux côtés du protocole** dans un seul document : côté EdgeTX (`pulses/
  crossfire.cpp`, `lua/api_general.cpp`) et côté ELRS/Betaflight (`elrs/src/lua/elrs.lua` lu en
  entier, `betaflight/src/main/telemetry/crsf.c`). Découverte notable : le menu ELRS visible sur la
  radio (Packet Rate, Power, Model Match...) n'est codé nulle part dans EdgeTX — c'est un script
  Lua du projet ELRS qui découvre dynamiquement les champs via 6 commandes génériques du protocole
  de paramètres CRSF. Côté télémétrie, confirmation qu'il n'existe pas de protocole « Betaflight »
  distinct : Betaflight envoie de la télémétrie CRSF standard, et le texte du capteur « Flight
  mode » est relayé tel quel depuis `crsfFrameFlightMode()` de Betaflight, sans traduction côté
  EdgeTX.
- 2026-12-18 — Ajout de la section 4.3 : inventaire exhaustif des 38 capteurs de `crossfireSensors[]`
  (toute l'énumération `CrossfireSensorIndexes`, pas un sous-ensemble), classés en 6 rôles
  fonctionnels (liaison RF, alimentation, navigation, attitude/état de vol, environnement/
  performance, pseudo-capteur de secours). Détails vérifiés en relisant chaque `case` de
  `processCrossfireTelemetryFrame()` un par un : la table de puissance TX à 9 paliers
  (`power_values[]`), le partage d'une même trame `CELLS_ID` entre cellules et tableau de tensions
  selon un seuil sur l'octet `sensorID`, le plafonnement de précision des angles d'attitude à 2
  décimales malgré une déclaration à 3, les 3 sources possibles du vario selon la longueur de
  trame, et le cas particulier des index GPS latitude/longitude qui n'utilisent jamais le `subId`
  déclaré à 0 dans la table source.
- 2026-12-18 — Complément à la section 4.3 : confirmation par recherche exhaustive qu'aucun des 38
  capteurs CRSF/ELRS n'est un capteur VTX (zéro occurrence vérifiée dans tout le code CRSF). EdgeTX
  a bien 4 capteurs VTX, mais dans le protocole Ghost (distinct de Crossfire) : VFrq, VPwr, VChn,
  VBan, décodés d'une trame `GHST_DL_VTX_STAT`. Pour ELRS, le VTX n'est pas de la télémétrie mais un
  sous-menu de configuration générique ("VTX Administrator") dans le menu Lua dynamique. Betaflight
  ne transmet pas non plus de VTX via sa télémétrie CRSF.
- 2026-12-18 — Ajout de la section 4.4 : vérification exhaustive (zéro occurrence) que le Backpack
  ELRS n'existe nulle part dans le code EdgeTX. Documentation du mécanisme réel côté ELRS seul
  (`devBackpack.cpp`, 520 lignes lues en entier) : relais passif de la télémétrie CRSF vers le
  Backpack en MSP (`MSP_ELRS_BACKPACK_CRSF_TLM`), head-tracking injecté soit sur les canaux CRSF
  existants soit publié vers EdgeTX comme une trame RC_CHANNELS_PACKED ordinaire, gestion DVR par
  canal AUX, opcodes MSP complets listés depuis `msptypes.h`, et distinction TX Backpack / VRx
  Backpack.
- 2026-12-18 — Ajout de la section 4.5 : usage de la GX10/EdgeTX comme télécommande d'accessoires
  (gimbal, caméra, largage, éclairage) en plus du vol. Budget d'entrées vérifié depuis `gx10.json`
  (14 switches + 2 sliders), limite réelle de canaux transmis confirmée à `CRSF_NUM_CHANNELS = 16`
  (`elrs/src/include/common.h`), et mécanisme de sortie matérielle côté récepteur ELRS autonome
  entièrement vérifié dans `devServoOutput.cpp` (enum `eServoOutputMode` complet : PWM servo à 6
  fréquences, PWM 10 kHz pour dimming, on/off numérique, DShot, réaffectation série/I2C, polarité de
  sortie configurable). Chemin Betaflight explicitement marqué non vérifié faute de lecture du code
  correspondant, ainsi que l'encodeur rotatif comme source de canal potentielle.
- 2026-12-18 — Ajout de la section 4.6 : vérification côté Betaflight du geofence Autopilot
  (`maxDistanceFromHomeM`/`geofenceAction`, `checkGeofence()` dans `flight_plan_nav.c`) — confirmé
  comme une limite de **distance horizontale** depuis le point de départ, pas une altitude max
  (aucune trouvée), et active seulement quand `BOXAUTOPILOT` est engagé (ou pendant un retour
  GPS Rescue ou un failsafe autopilote), pas en permanence en vol manuel. Et du retour automatique
  séparé `BOXGPSRESCUE` (`gps_rescue_multirotor.c` pour le contrôleur dédié multirotor, plus un
  second chemin via `flight_plan_nav.c` dont la coexistence exacte avec le premier reste à
  élucider). Les deux sont bien indépendants l'un de l'autre.
