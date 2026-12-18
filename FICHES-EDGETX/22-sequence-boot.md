# Séquence de démarrage (boot) et extinction

**Rôle :** amener la radio d'une mise sous tension (aucun état logiciel) à un firmware pleinement
opérationnel dans un ordre qui garantit qu'aucun sous-système n'est utilisé avant d'être prêt, puis
l'éteindre proprement sans perdre de données.

**Mécanisme clé, étape par étape (tracé en entier dans `bootloader/boot.cpp`, `edgetx.cpp`,
`tasks.cpp`, `boards/rm-h750/board.cpp`) :**

**0. Bootloader** (fiche 13) — le vrai premier code sur matériel réel, avant `main()`. Saute vers le
firmware sauf touche maintenue ou DFU demandé.

**1. `main()`** (`edgetx.cpp`) : `boardInit()` → `modulePortInit()` + `pulsesInit()` (ports RF avant
l'écran) → `initLvgl()` (couleur) → `checkValidMCU()` → `IS_FIRMWARE_COMPATIBLE_WITH_BOARD()`
(n'existe que pour `horus`/`stm32h7s78-dk` — **pas universel**).
- `boardInit()` pour `rm-h750` : IRQ → rétroéclairage bas niveau → LED → ports modules RF →
  alimentation/délais/minuteries → chargeur USB → flash externe (QSPI, pilotes DFU/UF2) → USB →
  LED RGB → touches/interrupteurs/molette/tactile/audio/ADC/haptique → **`rtcInit()`** (commentaire
  du code : *"RTC must be initialized before rambackupRestore()"*) → **`gyroInit()` en tout
  dernier** (déclenche `_imu_candidates[]`, fiche 01/03).
- `checkValidMCU()` : compare `DBGMCU->IDCODE` (silicium STM32) à l'attendu — niveau silicium, pas
  carte.

**2. `tasksStart()`** (`tasks.cpp`) : mutex audio + files télémétrie (LUA) + CLI → minuteur logiciel
**10 ms** (`per10ms()`, tourne **avant toute tâche** — incrémente `g_tmr10ms`, sonde les touches) →
création des tâches `menus`/`audio` (pas encore exécutées) → **`RTOS_START()`**
(`vTaskStartScheduler()` réel, ne retourne jamais ; no-op en simulateur).

**3. Tâche `menus` → `edgeTxInit()`** (`edgetx.cpp`), dans l'ordre :
   a. Erreur fatale si pas de SD (couleur).
   b. Splash → charge `radio.yml` (`storageReadRadioSettings()`).
   c. Rétroéclairage. Si redémarrage watchdog/logiciel : `pwrOn()` direct. **Sinon**
      `runStartupAnimation()` — **geste réel d'allumage par maintien du bouton** : animation tant que
      maintenu ; annulé (`boardOff()`) si relâché trop tôt ou maintenu > 5 s ; `pwrOn()` appelé en
      cours de maintien (pas au début) entre les deux seuils.
   d. Si démarrage normal : monte SD, **AUTOUPDATE** (flashage auto du firmware Bluetooth trouvé sur
      SD, puis suppression du fichier).
   e. `luaInitMainState()` puis (couleur) `luaInitThemesAndWidgets()` — **avant** le chargement des
      modèles (un modèle peut référencer des widgets Lua).
   f. Chargement : normal → `storageReadAll()` (tous les modèles) ; crash
      (`UNEXPECTED_SHUTDOWN()`) → **`rambackupRestore()`** (restaure depuis RAM backup RTC, **sans
      toucher la SD** — mode urgence anti-perte-en-vol).
   g. Audio/thème/rétroéclairage.
   h. Si démarrage normal : checksum réglages changé → `startCalibration()` ; sinon son de
      bienvenue, écrans perso, `checkAlarm()`/`checkAll()`, annonce vocale du modèle.
   i. **`pulsesStart()`** — l'émission RF démarre réellement **ici, à la toute fin**.
   j. **`WDG_ENABLE()`** — le watchdog matériel n'est activé qu'à la toute fin (les étapes
      précédentes peuvent prendre du temps sans risque de reset).

**4. Après `edgeTxInit()`** : `mixerTaskInit()` (fiche 20) — le mixeur démarre **après** réglages +
modèles chargés + RF déjà démarré, jamais avant.

**5. Boucle principale `menusTask()`**, tant que `pwrCheck() != e_power_off` : `perMain()` à chaque
tick + `sleep_until(&next_tick, 50)` (rythme 50 ms compensé, pas de dérive).
- **`pwrCheck()` en détail** : auto-extinction par inactivité réinitialisée par télémétrie
  active/USB branché/trainer connecté ; bouton géré matériellement (simple appui, confirmation
  requise si télémétrie/USB/trainer actifs) ; bouton à maintenir (animation de compte à rebours,
  confirmation par boîte de dialogue si encore connecté, annulation si relâché trop tôt — état
  `PWR_CHECK_PAUSED`).

**6. Extinction** : bitmap de veille → **`edgeTxClose()`** : suspend watchdog (20 s) + pause tâches
I2C → si vrai arrêt : `pulsesStop()` + son d'au revoir + haptique off → ferme logs, **sauvegarde le
modèle courant**, cumule le chrono de session, vérifie le stockage → attend la fin du son "bye"
(garde-fou 5 s) → couleur : ferme fenêtre, décharge Lua/widgets, ferme Lua, démonte SD, LED off →
`customShutdownActions()` (hook, vide par défaut) → **`boardOff()`**.
- **`boardOff()`** : écran off → attend relâchement bouton (watchdog armé en continu pendant
  l'attente) → coupe SysTick → haptique off → RTC backup off → **`pwrOff()`** (coupure réelle).
  **Filet de sécurité** : si l'alim ne coupe pas (débogage matériel externe), force le mode STOP
  profond du STM32H7 et boucle à l'infini.
- **`edgeTxResume()`** (distincte) : appelée après sortie du mode USB stockage de masse — remonte
  SD, réinit Lua/widgets, relit **tout** le stockage, recharge thème/écrans. C'est une
  pause/reprise légère, pas une extinction.

**7. En parallèle, tâche `audio`** : attend la file audio, +1 s sur certaines cibles (TX16S, X12S,
F16, V16 — stabilisation ampli), puis boucle 4 ms (`audioQueue.wakeup()`, micro PDM si présent).

**À savoir pour travailler dedans :**
- Un bug "au tout premier démarrage" → bootloader (fiche 13) ou début de `boardInit()`.
- Un bug "modèle non restauré après crash" → `rambackupRestore()` (point 3f), pas `storageReadAll()`.
- Un bug "la radio ne s'éteint jamais" → vérifier télémétrie/USB/trainer actifs, qui bloquent
  `pwrCheck()` par conception (point 5).
- Un bug "perte de réglages à l'extinction" → `edgeTxClose()` (point 6), vérifier le garde-fou audio
  et `storageFlushCurrentModel()`.
- USB stockage de masse ≠ extinction : passe par `edgeTxResume()`, pas par un nouveau `edgeTxInit()`.

**Détail complet (avec citations de code) :** `edgetx.md` section 5, et section 7 (historique des
corrections successives sur cette séquence).
