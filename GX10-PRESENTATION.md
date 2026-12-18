# Radiomaster GX10 — Présentation matérielle et logicielle complète

Radio de poche utilisée dans mon stack FPV, pilotant EdgeTX et le récepteur ELRS embarqué.

---

## 1. Fiche d'identité

| Caractéristique | Valeur |
|---|---|
| Fabricant / modèle | RadioMaster GX10 |
| Format | Gamepad (manette), écran tactile en partie haute |
| Dimensions | 180 × 165 × 83 mm |
| Poids (sans batteries) | 456 g (version Standard) |
| Finitions disponibles | Grey / Transparent Charcoal (version Standard) |

Il existe aussi une version **GX10 MAX** (gimbals CNC haut de gamme, finition carbone, 485 g) —
non concernée ici, je possède la version Standard.

---

## 2. Matériel — cœur de calcul et connectivité

| Composant | Détail |
|---|---|
| Processeur | STM32 H7, précisément STM32H750 |
| Stockage interne | 512 Mo |
| Stockage externe | microSD jusqu'à 32 Go (insérer une carte désactive la mémoire interne) |
| Écran | 2,8" IPS tactile, 320 × 240 |
| Puce RF interne | Semtech LR1121 (2,4 GHz / 900 MHz) |
| Firmware RF embarqué (constructeur, d'usine) | ExpressLRS 3.6.3 |
| Gimbals | X4 V2 à effet Hall, sticks M3 (sans contact, grande durabilité) |
| Canaux | jusqu'à 16 canaux (selon le récepteur) |
| Baie de module | format Nano |
| Antennes | une antenne rotative basse-profil 2,4 GHz, plus une antenne dual-band séparée selon la configuration RF choisie |
| Boutons additionnels | six boutons RGB entièrement programmables, assignables aux modes de vol, fonctions EdgeTX, annonces télémétrie, etc. |
| Alimentation | deux batteries Li-ion 18650 standard (plus grande capacité et autonomie qu'un format 18350) |
| Puissance d'émission max | 1000 mW (réglable dans le menu ELRS) |

**Commentaire :** le choix du format 18650 (plutôt que 18350 sur une Zorro classique) est un vrai
argument autonomie — cohérent avec un usage FPV régulier où la batterie de la radio ne doit pas
être le facteur limitant de la session.

---

## 3. Logiciel embarqué

| Logiciel | Version requise / installée |
|---|---|
| Firmware radio | EdgeTX 2.12.0 ou plus récent (version minimale constructeur) |
| Version EdgeTX actuelle sur `dev` | `v2.12.6` (stable) |
| Version EdgeTX actuelle sur `test` | `v3.0.0-rc1` (bêta — nouvelle UI couleur) |
| Cible de build EdgeTX | `rm-h750` (famille Radiomaster, STM32 H750) |
| Firmware ELRS d'usine (sur la puce LR1121) | ELRS 3.6.3 |
| Support Lua | scripts Lua pris en charge pour widgets et automatisations personnalisées |

**Point de vigilance repéré :** le firmware ELRS **d'usine** sur la puce LR1121 est en version
3.6.3, alors que mon dépôt `dev` pointe ELRS en version stable `4.1.0` (et `4.2.0-RC1` sur
`test`). Avant de flasher une version plus récente du récepteur ELRS embarqué, il faudra
vérifier la compatibilité LR1121 et la procédure de mise à jour spécifique à ce composant interne
(différente d'un simple module externe branché en baie Nano).

---

## 4. Description d'après le code source EdgeTX

Cette section n'est plus basée sur des fiches produit, mais directement sur le fichier de
définition matérielle utilisé par le firmware pour compiler la cible GX10 :
`radio/src/boards/hw_defs/gx10.json` (vérifié sur la version `v3.0.0-rc1` intégrée).

### 4.1 Identité et puce

| Champ (code) | Valeur |
|---|---|
| `identity.manufacturer` / `model` | RadioMaster / GX10 |
| `hardware.cpu` | `STM32H750xB` |
| `timers.cpu_freq` | 480 000 000 Hz — le STM32H750 tourne à **480 MHz** |
| `hardware.has_ext_module_support` | `true` — baie de module externe supportée |
| `hardware.has_int_module_support` | `true` — module RF interne (le LR1121/ELRS) supporté |

### 4.2 Écran et tactile

| Champ (code) | Valeur |
|---|---|
| `display.lcd_w` / `lcd_h` | 320 × 240 px |
| `display.lcd_depth` | 16 bits (65 536 couleurs) |
| `touch.touch_i2c_bus` | I2C_Bus_2 |
| Contrôleur tactile (déduit du driver associé, `tp_gt911.cpp`) | **Goodix GT911** |

### 4.3 Entrées physiques (sticks, interrupteurs, trims)

| Élément | Détail tiré du code |
|---|---|
| Sticks (gimbals) | 4 entrées analogiques `LH`, `LV`, `RV`, `RH` sur ADC dédié, dont 2 inversées en logiciel (`LV`, `RV`) |
| Potentiomètres/sliders | 2 entrées `FLEX` (`SL1`, `SL2`), affichées comme sliders par défaut |
| Interrupteurs nommés (SA à SH) | 8 interrupteurs : 4 à 2 positions (SA, SD, SG, SH) et 4 à 3 positions (SB, SC, SE, SF) |
| Interrupteurs "CFS" (SW1 à SW6) | 6 interrupteurs supplémentaires marqués `is_cfs: true` — ce sont très probablement les **6 boutons RGB programmables** évoqués dans les fiches produit |
| Touches de navigation | 7 touches physiques : EXIT, ENTER, PAGEUP, PAGEDN, MDL (modèle), TELE (télémétrie), SYS |
| Molette rotative | encodeur rotatif dédié (`rotenc`), sur timer TIM17 |
| Trims | 4 trims (T1 à T4), chacun avec un contact incrément/décrément séparé |
| Combo de verrouillage clavier | `KEY_SYS` + `KEY_MODEL` (confirme la fonction "lock" évoquée dans le changelog EdgeTX) |

### 4.4 Capteur de mouvement (IMU) et retour haptique

| Champ (code) | Valeur |
|---|---|
| `imu.imu_i2c_bus` | I2C_Bus_1, adresse `0x6A` |
| `imu.imu_invert_x` / `imu_invert_y` | Axes X et Y inversés en logiciel |
| `haptic.haptic_pwm` | `true` — retour haptique piloté en PWM (TIM3) |

**Commentaire :** la présence d'un IMU (gyroscope/accéléromètre) confirme que la GX10 supporte le
pilotage par inclinaison de la radio (fonction gyro EdgeTX), en plus des sticks classiques.

### 4.5 Éclairage LED

| Champ (code) | Valeur |
|---|---|
| `leds.led_strip_length` | 34 LED adressables au total |
| `leds.bling_groups` | 2 groupes de 10 LED chacun, nommés `gimbal_left` et `gimbal_right` — **les anneaux lumineux autour des gimbals** |
| `leds.cfs_led_strip_length` | 6 LED, une par bouton CFS (les 6 boutons RGB programmables) |
| `leds.status_leds` | LED de statut RVB séparée (rouge/vert/bleu sur GPIOI) |

### 4.6 Connectique et alimentation

| Champ (code) | Valeur |
|---|---|
| `usb.*` | USB géré en natif sur GPIOA (D+/D-) et GPIOH (VBUS) |
| `trainer.*` | Port trainer (entrée ET sortie), avec détection de branchement dédiée (`trainer_detect_gpio`) |
| `adc_inputs` → `VBAT` | Mesure de tension batterie sur ADC externe dédié |
| `adc_inputs` → `RTC_BAT` | Supervision séparée de la pile de sauvegarde RTC (horloge interne) |

**Synthèse :** le fichier de définition matérielle confirme et affine toutes les informations des
fiches produit — avec en plus des détails absents de la documentation commerciale, comme la
présence d'un IMU (gyro), le contrôleur tactile exact (Goodix GT911), la fréquence réelle du CPU
(480 MHz) et le détail précis de l'éclairage RGB (34 LED pilotées individuellement).

---

## 5. Diagramme matériel complet (d'après le code source)

Sources : `radio/src/boards/rm-h750/board.h`, `radio/src/targets/gx10/hal.h`,
`radio/src/boards/hw_defs/gx10.json`.

```mermaid
flowchart TB
    MCU["STM32H750xB — 480 MHz\n(cœur EdgeTX)"]

    subgraph DISPLAY["Affichage"]
        LCD["Écran IPS 320x240, 16 bits\nSPI1 @ 100 MHz\nNRST, FMARK(TE)"]
        TOUCH["Tactile Goodix GT911\nI2C_B2 (I2C1), EXTI2"]
    end

    subgraph STORAGE["Stockage"]
        QSPI["Flash QSPI interne\n16 Mo (0x1000000)"]
        SD1["microSD principale\nSDMMC1"]
        SD2["Slot SD secondaire\nSDMMC2 + détection présence (PH.08)"]
    end

    subgraph AUDIO["Audio"]
        CODEC["Codec audio TAS2505\nI2S2 + SPI2, détection casque (PH.14)"]
        MIC["Micro PDM (LMD4737T261)\nDFSDM1, horloge 1.6 MHz"]
    end

    subgraph RF["Baies RF — modules"]
        INT["Module INTERNE (baie Nano)\nLR1121 / ExpressLRS\nUSART6, DMA1 Stream1/5\nAlim: PB.13"]
        EXT["Module EXTERNE (baie externe)\nUSART2 + TIM5 (PPM/série)\nAlim: PD.04"]
        BT["Module Bluetooth\n(GPIO ON/OFF dédié)"]
    end

    subgraph SERIAL["Ports série additionnels"]
        TELE["Port télémétrie CRSF\nUSART1, TX=PA.09"]
        AUX["Port AUX série\nUSART3, alim PE.06"]
        TRAINER["Port Trainer (in/out)\nTIM8, détection branchement PH.04"]
        SPORT["Connecteur S.Port update\n(non présent sur GX10)"]
    end

    subgraph INPUTS["Entrées physiques"]
        STICKS["4 sticks (gimbals Hall)\nADC1, GPIOA/C"]
        SLIDERS["2 sliders SL1/SL2\nADC1, GPIOB/C"]
        SW8["8 interrupteurs SA-SH\n(2POS/3POS), GPIOJ/K"]
        SW6["6 interrupteurs CFS SW1-SW6\n(boutons RGB), GPIOI/K"]
        KEYS["7 touches: EXIT/ENTER/\nPAGEUP/PAGEDN/MDL/TELE/SYS"]
        TRIMS["4 trims T1-T4\n(inc/dec), GPIOJ/K"]
        ROTENC["Molette rotative\nTIM17, GPIOI/J"]
        IMU["IMU (gyro/accéléromètre)\nI2C_B1 (I2C4), adresse 0x6A"]
    end

    subgraph OUTPUTS["Retours / sorties"]
        BACKLIGHT["Rétroéclairage écran\nTIM1"]
        LEDGIMBAL["Anneaux LED gimbals\n2x10 LED, TIM2 (bling)"]
        LEDCFS["LED boutons CFS\n6 LED"]
        LEDSTATUS["LED de statut RVB\nTIM7, GPIOI"]
        HAPTIC["Moteur haptique (PWM)\nTIM3, GPIOC.07"]
    end

    subgraph POWER["Alimentation"]
        BATT["2x Li-ion 18650\nmesure VBAT sur ADC3"]
        RTCBAT["Pile RTC (horloge)\nmesure séparée ADC3"]
        USB["USB (charge + data)\nGPIOA (D+/D-), GPIOH (VBUS)"]
        PWRSW["Interrupteur d'alimentation\nGPIOA.01"]
    end

    MCU --- DISPLAY
    MCU --- STORAGE
    MCU --- AUDIO
    MCU --- RF
    MCU --- SERIAL
    MCU --- INPUTS
    MCU --- OUTPUTS
    MCU --- POWER
```

### Points clés révélés par ce diagramme

- **Le module interne (baie Nano, LR1121/ELRS) communique en USART6** — DMA dédié à l'émission
  (Stream1) et à la réception (Stream5) sur DMA1, séparé de tout le reste.
- **Le module externe** utilise à la fois un **timer (TIM5)** pour la génération d'impulsions
  (PPM/protocoles classiques) et un **USART2** pour les protocoles série (CRSF, etc.) — donc deux
  chemins de données selon le type de module externe branché.
- **Le port télémétrie dédié (USART1)** est séparé des deux baies de module — c'est le chemin
  utilisé par défaut en interne.
- **Il n'y a pas de connecteur S.Port update** sur la GX10 (`HAS_SPORT_UPDATE_CONNECTOR()` vaut
  `false` dans le code) — confirmé directement par le firmware.
- **Deux lecteurs de carte existent réellement** : le slot microSD principal (SDMMC1) et un
  second slot (SDMMC2) avec broche de détection de présence dédiée — une information absente des
  fiches produit consultées précédemment.
- **Le câblage audio (I2S2/SPI2, codec TAS2505) est partagé avec la TX15** d'après un commentaire
  du code — confirme une plateforme matérielle commune entre plusieurs radios Radiomaster.

---

## 6. Place dans mon stack FPV

```
GX10 (EdgeTX + ELRS interne)
   │  liaison radio ELRS (2.4GHz ou 900MHz)
   ▼
Récepteur ELRS → BetaFPV Matrix 1S (Betaflight + Bluejay ESC)
   │  protocole MSP (UART dédié)
   ▼
VTX numérique (matériel indépendant)
```

La GX10 est le point d'entrée de toute la chaîne : c'est elle qui exécute EdgeTX, gère les
modèles, et émet la liaison ELRS reçue ensuite par la Matrix 1S.

---

## 7. Sources

- Fichiers du code source EdgeTX (submodule `edgetx`, version `v3.0.0-rc1`) : `radio/src/boards/hw_defs/gx10.json`, `radio/src/boards/rm-h750/board.h`, `radio/src/targets/gx10/hal.h`
- [Review complète RadioMaster GX10 — Oscar Liang](https://oscarliang.com/radiomaster-gx10/)
- [Fiche produit n-factory.de (version EU LBT)](https://n-factory.de/RadioMaster-GX10-ELRS-Radio-Controller-EU-LBT-Grey)
- [Présentation we are fpv (FR)](https://www.wearefpv.fr/radiomaster-gx10-gx10-max-20261111/)
- [Fiche hobbyrc.co.uk](https://www.hobbyrc.co.uk/radiomaster-gx10-transmitter)
- [Fiche drone-fpv-racer.com](https://www.drone-fpv-racer.com/en/radiomaster-gx10-elrs-radio-controller-16578-84978.html)
- [Comparatif GX10 vs GX10 MAX vs Zorro — studioSPORT](https://blog.studiosport.fr/comparatif-radiomaster-gx10-vs-gx10-max-vs-zorro/amp/)
