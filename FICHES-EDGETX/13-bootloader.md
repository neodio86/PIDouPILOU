# `bootloader/` — Programme de démarrage, binaire séparé du firmware

**Rôle :** être le **tout premier code exécuté à la mise sous tension**, avant même le firmware
principal — décider s'il faut démarrer normalement ou rester en mode maintenance (reflashage).

**Mécanisme clé :**
- `bootloaderInitApp()` (`bootloader/boot.cpp`) : initialise alimentation/touches
  (`pwrInit()`, `keysInit()`), teste si une **touche est maintenue** (`boardBLStartCondition()`) ou
  si un DFU est explicitement demandé (`abnormalRebootGetCmd() == REBOOT_CMD_DFU`).
- Si ni l'un ni l'autre : saute directement vers le firmware (`jumpTo(APP_START_ADDRESS)`) — **le
  `main()` du firmware n'est donc jamais le vrai premier code exécuté sur le matériel réel**
  (seulement en simulateur, qui n'a pas de bootloader séparé).
- Sinon : reste en bootloader, active `boot_dfu.cpp` (USB DFU) ou `boot_uf2.cpp` (lecture `.uf2`
  depuis la SD).

**Le bootloader délègue à des hooks implémentés par la carte elle-même** — vérifié en entier pour
`rm-h750` (GX10) :
- `boardBLEarlyInit()` / `boardBLPreJump()` gèrent une contrainte matérielle réelle du codec audio
  **TAS2505** (commentaire du code citant la doc constructeur, section 4.2) : broche de reset
  maintenue **basse** pendant toute l'init précoce, repassée **haute** seulement juste avant le saut
  vers le firmware.
- `boardBLInit()` (si on reste en bootloader) enregistre les pilotes flash pour DFU/UF2 — **avec une
  taille QSPI fixe de 8 Mo**, alors que le firmware principal utilise `QSPI_FLASH_SIZE` (16 ou 8 Mo
  selon l'appareil, cf. `FAMILLE-EDGETX.md` §8.3). Le bootloader partagé reste conservateur, quel
  que soit l'appareil réel.

**Fichiers/fonctions à connaître :**
- `bootloader/boot.cpp::bootloaderInitApp()`.
- `boards/<carte>/board.cpp::boardBLEarlyInit()/boardBLPreJump()/boardBLInit()`.

**À savoir pour travailler dedans :**
- Un bug "qui se voit seulement au tout premier démarrage après flash" se trace ici, pas dans
  `edgetx.cpp`.
- Distinct de `io/` (fiche 07) : le bootloader reflashe **la radio elle-même**, `io/` reflashe un
  *autre* appareil (module/récepteur) depuis la radio déjà démarrée.

**Détail complet :** `edgetx.md` section 1.13 et section 5 point 0 (fiche 22).
