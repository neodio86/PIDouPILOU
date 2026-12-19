# Radiomaster GX10 — Présentation matérielle et logicielle complète

Radio de poche utilisée dans mon stack FPV, pilotant EdgeTX et le récepteur ELRS embarqué.

---

## 1. Fiche d'identité

> **Provenance de chaque donnée** : `[code]` = confirmé en lisant le code source EdgeTX ;
> `[officiel]` = fiche produit constructeur, `radiomasterrc.com/products/gx10-radio-controller`.
> Aucune autre source (blog, comparatif tiers) n'est utilisée dans ce document.

| Caractéristique | Valeur | Source |
|---|---|---|
| Fabricant / modèle | RadioMaster GX10 | `[officiel]` |
| Dimensions | 180 × 165 × 83 mm | `[officiel]` |
| Poids (sans batteries) | 485 g | `[officiel]` |
| Couleur | Gold / Red / Transparent Charcoal | `[officiel]` |
| Édition | **MAX** (c'est la version que je possède, pas la Standard) | — |

Correction : je possède la version **GX10 MAX**, pas la Standard — poids et coloris ci-dessus
corrigés en conséquence. D'après la fiche constructeur et un comparatif tiers (`oscarliang.com`),
les deux éditions partagent **le même processeur, le même écran et le même module ExpressLRS
interne** ; les différences portent uniquement sur les gimbals (X4-V2 Hall standard vs AG01 Mini V2
CNC Hall sur la MAX), la molette (standard vs CNC aluminium), la finition (standard vs « carbon-look
»), et le poids (456 g vs 485 g). Tous les éléments `[code]` de cette fiche (STM32H750xB, LR1121,
écran, 6 boutons RGB, etc.) restent donc valables pour la MAX.

---

## 2. Matériel — cœur de calcul et connectivité

| Composant | Détail | Source |
|---|---|---|
| Processeur | STM32H7, précisément **STM32H750xB** | `[code]` (`CPU_TYPE_FULL STM32H750xB`, `gx10.json`) |
| Stockage intégré (flash) | 512 Mo annoncés par le constructeur | `[officiel]` — **à nuancer** : le code ne définit qu'une fenêtre QSPI adressée de **16 Mo** (`QSPI_FLASH_SIZE 0x1000000`, `hal.h`) pour le firmware/stockage EdgeTX ; la puce physique peut avoir une capacité totale supérieure non entièrement adressée par ce build |
| Stockage externe | microSD 32 Go, FAT32 | `[officiel]` |
| Écran | 2,8" IPS tactile, 320 × 240 | `[code]` (`display.lcd_w/lcd_h`, `gx10.json`) **et** `[officiel]` |
| Puce RF interne | Semtech LR1121 | `[officiel]` — **non trouvé littéralement dans le code** consulté (le code ne nomme que les broches/bus USART6 du module interne, pas le nom de la puce) |
| Firmware RF d'usine (puce RF interne) | ExpressLRS 3.6.3 | `[officiel]` |
| Fréquences | 2,4 GHz ISM ou Sub-G 900 MHz (selon configuration) | `[officiel]` |
| Gimbals | **AG01 Mini V2 à effet Hall, CNC**, sticks M3 (édition MAX ; la Standard a des X4-V2) | `[officiel]` |
| Canaux | jusqu'à 16 (selon récepteur) | `[officiel]` |
| Antennes | antenne 2,4 GHz basse-profil rotative (gain 2 dB) + antenne dual-band incluse | `[officiel]` |
| Boutons RGB programmables | 6 | `[officiel]` **et** `[code]` (`NUM_FUNCTIONS_SWITCHES 6`, `board.h`) |
| Alimentation | 2× piles Li-ion 18650 (non incluses) | `[officiel]` |
| Courant max mesuré | 850 mA @ 8,4 V à puissance d'émission maximale | `[officiel]` — aucune valeur en mW n'est publiée par le constructeur |
| Baie de module externe | présente (`has_ext_module_support: true`, `gx10.json`) | `[code]` — le format physique exact ("Nano") n'est confirmé ni par le code ni par la fiche officielle consultée, donc non repris ici |

---

## 3. Logiciel embarqué

| Logiciel | Version requise / installée | Source |
|---|---|---|
| Firmware radio minimal | EdgeTX 2.12.0 ou plus récent | `[officiel]` |
| Version EdgeTX actuelle sur `dev` | `v2.12.6` (stable) | `[code]` (submodule `edgetx` du dépôt) |
| Version EdgeTX actuelle sur `test` | `v3.0.0-rc1` (bêta — nouvelle UI couleur) | `[code]` |
| Cible de build EdgeTX | `gx10`, carte `rm-h750` | `[code]` (`radio/src/targets/gx10/CMakeLists.txt`) |
| Firmware RF d'usine (puce RF interne) | ExpressLRS 3.6.3 | `[officiel]` |
| Support Lua | pris en charge | `[code]` (option `LUA` activée dans le build) |

**Point de vigilance (recoupement officiel + code) :** le firmware ExpressLRS **d'usine** sur la
puce RF interne est en version 3.6.3 (source officielle constructeur), alors que mon dépôt `dev`
pointe ExpressLRS en version stable `4.1.0` (via le submodule `elrs` de cette branche) et
`4.2.0-RC1` sur `test` (dossier `elrs/` du monorepo depuis le 18/12/2026, voir
`SOURCES-MONOREPO.md` — ex-submodule sur cette branche).
Avant de mettre à jour le récepteur ELRS embarqué, il faudra vérifier la procédure de mise à jour
spécifique à ce composant interne — la fiche constructeur ne détaille pas cette procédure, il
faudra se référer à la documentation ExpressLRS elle-même le moment venu.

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
| `imu.imu_i2c_bus` | I2C_Bus_1 |
| `imu.imu_invert_x` / `imu_invert_y` | Axes X et Y inversés en logiciel |
| `haptic.haptic_pwm` | `true` — retour haptique piloté en PWM (TIM3) |

**Correction (vérifiée dans le code, section 11.1) :** `0x6A` indiqué par `gx10.json` n'est **pas**
une adresse de bus I2C — c'est la valeur du registre `WHO_AM_I` attendue par le pilote SC7U22
(`sc7u22.cpp:109`, `if (who_am_i != 0x6A)`). Les adresses I2C réellement essayées par
`board.cpp:71-80` sont `0x68`/`0x69` (ICM42607-C) puis `0x18`/`0x19` (SC7U22) — détail en 11.1.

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

## 6. Inventaire technique exhaustif (composants, bus, broches)

Source exhaustive : `board.h` (255 lignes, lu intégralement), `hal.h` (définitions bas niveau,
lu intégralement), `gx10.json` (définition matérielle, lu intégralement).

### 6.1 Cœur de calcul et mémoire

| Élément | Détail |
|---|---|
| MCU | STM32H750xB (type STM32H7), cadencé à 480 MHz |
| Flash programme totale | 16 Mo (`FLASHSIZE 0x1000000`) |
| Bootloader | 64 Ko, à l'adresse `0x08000000` |
| Firmware applicatif | adressé en XIP à `0x90000000` (exécuté depuis la flash QSPI externe) |
| RAM Lua | 2 Mo max pour les bitmaps Lua, 6 Mo max au total pour les scripts Lua |
| UID CPU | lu via `getCPUUniqueID()`, 26 caractères |

### 6.2 Horloge, DMA et minuteries (timers) — vue d'ensemble

| Timer | Fonction |
|---|---|
| TIM1 | Rétroéclairage écran (PWM) |
| TIM2 | Bandeau LED (anneaux de gimbals) |
| TIM3 | Moteur haptique (PWM) |
| TIM5 | Module externe (génération d'impulsions, 32 bits) |
| TIM7 | LED de statut (PWM) |
| TIM8 | Port trainer |
| TIM12 | Ordonnanceur du mixeur (tâche temps réel interne) |
| TIM14 | Timer milliseconde système |
| TIM17 | Molette rotative (encodeur) |

| Canal DMA | Fonction |
|---|---|
| DMA1 Stream0 | Bandeau LED |
| DMA1 Stream1 | Module interne (TX) |
| DMA1 Stream2 | Microphone PDM (DFSDM1) |
| DMA1 Stream3 | Télémétrie (RX) |
| DMA1 Stream4 | Audio I2S |
| DMA1 Stream5 | Module interne (RX) |
| DMA1 Stream6 | Port série AUX (RX) |
| DMA1 Stream7 | Télémétrie (TX) |
| DMA2 Stream0 | ADC externe (batterie) |
| DMA2 Stream1 | Écran LCD (TX SPI) |
| DMA2 Stream2 | Écran LCD (RX SPI) |
| DMA2 Stream4 | ADC principal (sticks/pots) |
| DMA2 Stream5 | Module externe (RX USART) |
| DMA2 Stream6 | Module externe (TX USART / timer) |
| DMA2 Stream7 | Port série AUX (TX) |
| SDMMC1/2 | DMA propre, géré séparément (carte SD) |

### 6.3 Affichage et tactile

| Élément | Bus / broches |
|---|---|
| Écran LCD IPS 320×240, 16 bits | SPI1, cadencé à 100 MHz |
| Reset écran | PJ.12 |
| Signal "Tearing Effect" (FMARK) | PI.04 |
| Sélection registre/data (RS) | PB.03 |
| Chip Select SPI | PA.04 |
| Horloge SPI | PA.05 |
| MOSI SPI | PA.07 |
| Contrôleur tactile | Goodix GT911, bus **I2C_B2 = I2C1** (SDA PB.09, SCL PB.08, 400 kHz), interruption EXTI dédiée |

### 6.4 Stockage

| Élément | Détail |
|---|---|
| Flash QSPI interne | 16 Mo, broches CLK(PF.10), CS(PG.06), MISO(PF.09), MOSI(PF.08), WP(PF.07), HOLD(PF.06) |
| Carte microSD principale | contrôleur **SDMMC1** |
| Second lecteur SD | contrôleur **SDMMC2** avec détection de présence dédiée (PH.08) ; bus 4 bits : D0(PB.14) D1(PB.15) D2(PG.11) D3(PB.04), CLK(PD.06), CMD(PD.07) |

### 6.5 Audio

| Élément | Détail |
|---|---|
| Codec audio | TAS2505, sur **I2S2** (flux audio) + **SPI2** (contrôle), reset(PH.10), détection casque(PH.14) — partagé matériellement avec la radio TX15 selon le code |
| Microphone | PDM (modèle LMD4737T261-04C02), horloge 1,6 MHz sur PD.03, données sur PE.04, capturé par **DFSDM1** (canal 3, filtre 0), suréchantillonnage ×100 → 16 kHz PCM |

### 6.6 Bus I2C (2 bus distincts)

| Bus logique | Contrôleur physique | Usage | Vitesse |
|---|---|---|---|
| I2C_B1 | I2C4 (SDA PD.13, SCL PD.12) | IMU (gyroscope/accéléromètre), adresse `0x6A` | 400 kHz |
| I2C_B2 | I2C1 (SDA PB.09, SCL PB.08) | Contrôleur tactile Goodix GT911 | 400 kHz |

### 6.7 Baies de modules RF (détail complet)

| | Module interne (baie Nano) | Module externe (baie externe) |
|---|---|---|
| Rôle réel sur ma config | LR1121 / ExpressLRS (RX intégré) | Libre — dispo pour un second module RF |
| Alimentation | PB.13 | PD.04 |
| Liaison série | **USART6** (TX PG.14, RX PG.09, AF7) | **USART2** |
| Liaison impulsions | — | **TIM5** (32 bits, canal 3, broches PA.02/PA.03) |
| DMA | DMA1 Stream1 (TX) / Stream5 (RX) | DMA2 Stream6 (TX/timer) / Stream5 (RX) |
| Commande marche/arrêt | `INTERNAL_MODULE_ON/OFF()` | `EXTERNAL_MODULE_ON/OFF()` |
| Lecture d'état | toujours `false` (non lisible en hardware) | `IS_EXTERNAL_MODULE_ON()` lit réellement la broche PD.04 |
| Débit CRSF interne par défaut | 1,87 Mbit/s (index 3) | — |
| Taille FIFO | 512 octets | — |

Module **Bluetooth** : commande séparée, `BLUETOOTH_MODULE_ON/OFF()` pilote une broche GPIO dédiée indépendante des deux baies ci-dessus (présent sur certaines variantes de la plateforme rm-h750, non confirmé utilisé sur GX10).

### 6.8 Ports série additionnels

| Port | Contrôleur | Broches | DMA |
|---|---|---|---|
| Télémétrie (interne) | USART1 | TX = PA.09, RX = non câblé (`GPIO_UNDEF`) | DMA1 Stream7 (TX) / Stream3 (RX) |
| AUX série | USART3 | TX = PB.10, RX = PB.11, alim = PE.06 | DMA2 Stream7 (TX) / DMA1 Stream6 (RX) |
| Port Trainer | TIM8 (câblage détaillé non exposé dans hal.h au-delà du timer) | — | — |
| Connecteur S.Port update | **absent** (`HAS_SPORT_UPDATE_CONNECTOR() == false`) | — | — |

### 6.9 Entrées physiques (exhaustif)

| Catégorie | Détail |
|---|---|
| Sticks (gimbals Hall X4 V2) | RH=PA.06(ADC1 CH3), RV=PC.03(CH13), LV=PC.04(CH4), LH=PC.05(CH8) |
| Sliders | POT1=PC.01(CH11), POT2=PB.01(CH5) |
| Interrupteurs classiques SA-SH (8) | A(2POS,PJ.04), B(3POS,PJ.03/PJ.02), C(3POS,PK.04/PK.05), D(2POS,PK.03), E(3POS,PJ.01/PJ.00), F(3POS,PJ.14/PJ.15), G(2POS,PJ.05), H(2POS,PK.06) |
| Boutons programmables RGB SW1-SW6 (CFS) | SW1=PI.15, SW2=PI.12, SW3=PI.13, SW4=PI.14, SW5=PI.09, SW6=PK.07 |
| Touches physiques (7) | EXIT(PG.03), ENTER(PG.12), PAGEUP(PG.07), PAGEDN(PA.08), MDL(PE.03), TELE(PG.02), SYS(PB.02) |
| Trims (4, détection inc/dec = 8 broches) | LHL(PJ.06)/LHR(PJ.07), LVD(PJ.09)/LVU(PJ.10), RHL(PK.00)/RHR(PJ.11), RVD(PK.01)/RVU(PK.02) |
| Molette rotative | pilotée par TIM17 |
| Combinaison de verrouillage clavier | SYS + MDL |
| IMU | I2C_B1 (I2C4), adresse 0x6A |

### 6.10 Sorties et retours utilisateur

| Élément | Détail |
|---|---|
| Rétroéclairage écran | PWM via TIM1, 100 niveaux (1 à 100), option "forcé allumé" |
| LED bandeau gimbals | 2×10 LED adressables, piloté par TIM2 |
| LED des 6 boutons CFS | 1 LED par bouton |
| LED de statut RVB | pilotée par TIM7 |
| Moteur haptique | PWM via TIM3 |

### 6.11 Alimentation et énergie

| Élément | Détail |
|---|---|
| Batteries | 2×18650 Li-ion |
| Seuils batterie (logiciel) | Alerte 7,4 V · Minimum 6,8 V · Maximum 8,6 V |
| Pont diviseur de tension VBAT | R1 = 100 kΩ / R2 = 32 kΩ, chute MOSFET = 0 mV |
| Mesure VBAT | ADC3 (ADC_EXT), canal dédié |
| Mesure pile RTC | ADC3, canal `VBAT` séparé |
| Interrupteur d'alimentation (soft power) | PA.01 (détection appui), PH.12 (maintien de l'alim.) |
| Chargeur USB | broche PD.11, activation charge PB.12 (logique inversée) |
| USB | natif, D+/D- sur GPIOA, détection VBUS sur GPIOH |
| Délai d'allumage | 1 seconde (anti-rebond au démarrage) |

### 6.12 Ce que révèle ce niveau de détail par rapport aux fiches produit

- Les fiches commerciales ne mentionnent ni le **second lecteur microSD (SDMMC2)**, ni le fait que
  l'audio partage son câblage avec la **TX15**, ni les **deux chemins de données distincts** du
  module externe (USART2 **et** TIM5).
  Ces trois points ne sont visibles que dans le code source.
- Le **module interne ne peut pas remonter son état d'alimentation** côté logiciel
  (`IS_INTERNAL_MODULE_ON()` renvoie toujours `false`) — contrairement au module externe, dont
  l'état réel est lisible sur sa broche GPIO.
- La **GX10 n'a pas de connecteur S.Port update**, confirmé noir sur blanc par le firmware.

---

## 7. Dépendances et voisinage (code source et matériel)

Sources complémentaires : `radio/src/targets/gx10/CMakeLists.txt`, `radio/src/CMakeLists.txt`,
contenu du dossier `radio/src/boards/rm-h750/`, `radio/src/boards/rm-h750/board.cpp` (IMU).

### 7.1 Famille matérielle directe — même carte (`BOARD rm-h750`)

Ces radios partagent **exactement les mêmes pilotes bas niveau** (fichier pour fichier :
`board.cpp`, `lcd_driver_320.cpp`, `backlight_driver.cpp`, `haptic_driver.cpp`,
`extflash_driver.cpp`, `usb_charger_driver.cpp`, pilotes IMU) :

| Radio | Cible EdgeTX |
|---|---|
| **Radiomaster GX10** | `gx10` |
| Radiomaster GX15 | `gx15` |
| Radiomaster TX15 | `tx15` |
| Radiomaster TX16S Mk3 | `tx16smk3` |

→ Conséquence directe : une mise à jour ou un bug dans ces fichiers partagés affecte les 4 radios
en même temps. Les informations trouvées sur la TX15 (partage du câblage audio TAS2505,
notamment) s'appliquent donc aussi techniquement à la GX10.

### 7.2 Famille d'interface — même GUI (`GUI_DIR colorlcd`)

Un cercle plus large de radios qui partagent **le code d'interface graphique** (`gui/colorlcd/`)
sans forcément partager la carte matérielle : c14, gx10, gx15, h17, horus (X10/X12), pa01, pl18,
st16, stm32h7s78-dk, t15h7, t15pro, t18h7, t22, tx15, tx16smk3.

### 7.3 Voisinage le plus proche — même résolution d'écran exacte (320×240, bitmaps dédiés)

Seule la **Jumper PA01** partage exactement les mêmes assets graphiques 320×240 que la GX10
(`BITMAPS_DIR 320x240`) — un voisinage plus étroit que le simple partage d'interface colorlcd.

### 7.4 Héritage de code historique

Le build définit à la fois `-DPCBGX10` **et** `-DPCBHORUS` : la GX10, bien que matériellement
une plateforme entièrement différente (STM32H750, nouvel écran), hérite du code de la lignée
**Horus (X10/X12)** côté logique applicative — une dépendance historique invisible dans le
matériel mais réelle dans le code.

### 7.5 Dépendances logicielles bas niveau communes à (presque) toutes les cibles STM32

Les fichiers suivants (`targets/common/arm/stm32/`) ne sont pas spécifiques à la GX10 : ils sont
mutualisés entre un grand nombre de radios STM32 d'EdgeTX — `abnormal_reboot.cpp`,
`delays_driver.cpp`, `dma2d.cpp`, `flash_driver.cpp`, `pwr_driver.cpp`,
`rotary_encoder_driver.cpp`, `rtc_driver.cpp`, `watchdog_driver.cpp`, `heartbeat_driver.cpp`,
`mixer_scheduler_driver.cpp`, `module_timer_driver.cpp`, `stm32_pulse_driver.cpp`,
`stm32_softserial_driver.cpp`, `stm32_qspi.cpp`, `stm32_i2s.cpp`, `stm32_switch_driver.cpp`,
`stm32_rgbleds.cpp`, `trainer_driver.cpp`.

### 7.6 Dépendance matérielle réelle : détection dynamique de l'IMU

Le code ne suppose pas une seule puce IMU : au démarrage, il **teste successivement deux adresses
I2C sur le même bus I2C_B1**, dans cet ordre de priorité :

1. `ICM42607-C` (TDK InvenSense, 2 adresses possibles testées)
2. `SC7U22` (puce de secours, 2 adresses possibles testées)

→ Autrement dit, **le composant IMU physiquement présent dans votre GX10 peut varier selon le lot
de fabrication** : le firmware s'adapte automatiquement à celui qui répond réellement sur le bus,
sans que cela change l'adresse `0x6A` documentée dans `gx10.json`.

### 7.7 Dépendances au niveau protocole RF (module interne)

La configuration CMake active, en plus de CRSF/ELRS (votre usage réel), le support d'autres
protocoles pour le module interne : `PXX1` et `PXX2` (FrSky), `AFHDS3` (FlySky), `GHOST`, et
`MULTIMODULE` (firmware DIY Multiprotocole). `DEFAULT_INTERNAL_MODULE` est bien réglé sur
`CROSSFIRE` (base du protocole ELRS), mais ce n'est qu'une option parmi d'autres déjà compilées
dans le firmware — utile si vous changez un jour de module RF interne.

### 7.8 Voisinage au niveau bus/DMA (ressources partagées)

| Ressource physique | Partagée entre | Implication |
|---|---|---|
| **DMA2 Stream 6** | `EXTMODULE_USART_TX_DMA_STREAM` **et** `EXTMODULE_TIMER_DMA_STREAM` | Le module externe ne peut utiliser qu'**un seul mode à la fois** (série USART *ou* impulsions par timer), jamais les deux simultanément — cohérent avec le fonctionnement réel d'un module RF (un seul protocole actif à la fois) |
| **Broche PA.02** | Alternate functions `TIM2_CH3` / `TIM5_CH3` (utilisé) / `TIM15_CH1` | Cette broche physique est mutualisée entre 3 périphériques timer différents au niveau silicium ; seule `TIM5_CH3` est sélectionnée pour le module externe sur la GX10 |

### 7.9 Ce que ce voisinage signifie concrètement pour votre projet

- Toute analyse ou bug trouvé sur le **câblage audio ou les pilotes bas niveau de la TX15**
  s'applique directement à votre GX10 (même fichier source).
- Si un futur module interne alternatif (PXX2, Ghost…) vous intéresse, le support est **déjà
  compilé** dans le firmware — pas besoin de recompiler avec de nouvelles options.
- Le bus I2C de l'IMU est robuste aux variations de production (deux puces possibles détectées
  automatiquement), ce qui est une donnée utile si vous deviez un jour diagnostiquer un problème
  d'IMU qui semble "différent" d'un exemplaire GX10 à l'autre.

---

## 8. Correspondance composant → pilote → bibliothèque

Chaque élément matériel décrit aux sections 4 et 6 est implémenté par un **fichier pilote précis**,
lui-même reposant parfois sur une **bibliothèque tierce** (`radio/src/thirdparty/`). Voici la
correspondance exhaustive, trouvée en listant ce dossier et les fichiers réellement compilés pour
la cible `gx10` (`radio/src/targets/gx10/CMakeLists.txt`).

### 8.1 Composants matériels → fichier pilote

| Composant (section 4/6) | Fichier pilote | Portée |
|---|---|---|
| Écran LCD (SPI1) | `boards/rm-h750/lcd_driver_320.cpp` | Spécifique carte rm-h750 |
| Tactile Goodix GT911 (I2C1) | `boards/rm-h750/tp_gt911.cpp` | Spécifique carte |
| IMU — puce ICM42607-C | `drivers/icm42607C.cpp` | Générique (plusieurs cibles) |
| IMU — puce SC7U22 (secours) | `drivers/sc7u22.cpp` | Générique |
| Codec audio TAS2505 | `drivers/tas2505.cpp` + `boards/rm-h750/audio_driver.cpp` | Pilote générique + intégration carte |
| Microphone PDM (DFSDM1) | `boards/rm-h750/pdm_dfsdm_driver.cpp` | Spécifique carte |
| Flash QSPI externe | `boards/rm-h750/extflash_driver.cpp` | Spécifique carte |
| Rétroéclairage écran | `boards/rm-h750/backlight_driver.cpp` | Spécifique carte |
| Moteur haptique | `boards/rm-h750/haptic_driver.cpp` | Spécifique carte |
| Chargeur USB | `boards/rm-h750/usb_charger_driver.cpp` | Spécifique carte |
| SDRAM (bootloader) | `boards/rm-h750/sdram_driver.cpp` | Spécifique carte |
| Horloge système (480 MHz) | `boards/rm-h750/system_clock.c` | Spécifique carte |
| ADC (sticks, pots, batterie) | `hal/adc_driver.cpp` + `targets/common/arm/stm32/stm32_adc.cpp` | Commun à toutes les cibles STM32 |
| Carte SD (SDMMC1/2) | `targets/common/arm/stm32/diskio_sdio.cpp` | Commun |
| USB (bas niveau CDC) | `targets/common/arm/stm32/usb_driver.cpp`, `usbd_cdc.cpp`, `usbd_conf.c`, `usbd_desc.c` | Commun |
| Interrupteurs SA-SH et CFS | `targets/common/arm/stm32/stm32_switch_driver.cpp` | Commun |
| LED (bandeau, CFS, statut) | `targets/common/arm/stm32/stm32_rgbleds.cpp` | Commun |
| Molette rotative | `targets/common/arm/stm32/rotary_encoder_driver.cpp` | Commun |
| Horloge RTC | `targets/common/arm/stm32/rtc_driver.cpp` | Commun |
| Chien de garde (watchdog) | `targets/common/arm/stm32/watchdog_driver.cpp` | Commun |
| Gestion marche/arrêt (power) | `targets/common/arm/stm32/pwr_driver.cpp` | Commun |
| Port trainer | `targets/common/arm/stm32/trainer_driver.cpp` | Commun |
| Module interne/externe RF (impulsions) | `targets/common/arm/stm32/stm32_pulse_driver.cpp` | Commun |
| Module interne/externe RF (série) | `targets/common/arm/stm32/stm32_softserial_driver.cpp`, `module_timer_driver.cpp` | Commun |
| Bus I2C (IMU + tactile) | `targets/common/arm/stm32/stm32_i2c_driver.cpp` | Commun |
| Bus I2S (audio) | `targets/common/arm/stm32/stm32_i2s.cpp` | Commun |
| Bus SPI générique | `targets/common/arm/stm32/stm32_spi.cpp`, `stm32_spi_h7.cpp` | Commun |

### 8.2 Bibliothèques tierces (`radio/src/thirdparty/`) utilisées par la GX10

| Bibliothèque | Rôle | Détail |
|---|---|---|
| **LVGL** (v8.4) | Moteur de rendu graphique de toute l'interface colorlcd | Intégré via `gui/colorlcd/LvglWrapper.cpp` ; gère widgets, canvas, polices, bitmaps |
| **STM32H7xx_HAL_Driver** | Couche d'abstraction matérielle officielle ST pour le STM32H750 | Sert de socle sous les pilotes "communs" (ADC, SPI, I2C, DMA…) |
| **CMSIS** | Couche standard ARM Cortex-M7 (registres cœur, interruptions) | Base de tout le firmware, en dessous même du HAL ST |
| **FreeRTOS** | Système d'exploitation temps réel (ordonnancement des tâches) | Intégré via `os/task_freertos.cpp`, `os/time_freertos.cpp`, `os/timer_freertos.cpp`, `os/sleep_freertos.cpp`, `os/async_freertos.cpp` |
| **FatFs** | Système de fichiers FAT pour la carte SD | Combiné à `diskio_sdio.cpp` pour l'accès bas niveau au SDMMC |
| **Lua** | Interpréteur de scripts embarqué (mixeurs/scripts modèle Lua) | Utilisé par `gui/colorlcd` et le système de scripts modèle |
| **STM32_USB_Device_Library** | Pile USB device (CDC série, stockage de masse) | Sous-jacente à `usb_driver.cpp`/`usbd_*.cpp` |
| **lz4** | Compression des polices embarquées | Vu dans `gui/colorlcd/lz4_fonts.h` |
| **stb** | Utilitaires de décodage d'images (bitmaps) | Utilisé par le moteur de bitmaps |
| **Segger (SystemView)** | Traçage/diagnostic temps réel de FreeRTOS (optionnel, debug) | Activé seulement si l'option de trace est choisie à la compilation |
| **uf2** | Format de mise à jour firmware par clé USB (drag-and-drop) | `FIRMWARE_FORMAT_UF2 YES` dans le CMakeLists de la cible gx10 |

### 8.3 Modules radio (protocoles RF internes/externes) → pilotes et bibliothèques

Les baies de modules (section 6.7) ne sont que le **transport physique** (USART6 / USART2+TIM5).
Au-dessus, chaque protocole RF a son propre fichier d'implémentation dans `radio/src/pulses/`,
avec son pendant télémétrie dans `radio/src/telemetry/` :

| Protocole | Fichier protocole | Fichier télémétrie | Taille | Utilisé par |
|---|---|---|---|---|
| **Crossfire (CRSF)** | `pulses/crossfire.cpp` | `telemetry/crossfire.cpp` | 486 + 452 lignes | **ELRS** (ExpressLRS parle CRSF) |
| PXX1 | `pulses/pxx1.cpp` | `telemetry/` (via `pxx.cpp`) | 424 lignes | Modules FrSky D16/D8 |
| PXX2 | `pulses/pxx2.cpp` (+ `pxx2_ota.cpp`) | idem | 646 lignes | Modules FrSky Access |
| Ghost | `pulses/ghost.cpp` | — | 264 lignes | Modules ImmersionRC Ghost |
| AFHDS3 | `pulses/afhds3.cpp` (+ `afhds3_transport.cpp`) | — | 1332 lignes | Modules FlySky |
| Multiprotocole (Multi) | `pulses/multi.cpp` | `telemetry/multi.cpp` | 506 lignes | Module DIY Multiprotocol-TX |

Tous s'appuient sur une **couche d'abstraction commune** :
- `hal/module_port.cpp` / `module_port.h` — représente une "prise" logique (interne/externe/trainer) indépendamment du protocole branché dessus
- `hal/module_driver.h` — interface générique que chaque protocole implémente
- `mixer_scheduler.cpp` (commun) — cadence l'envoi des trames au rythme du mixeur
- `targets/common/arm/stm32/stm32_pulse_driver.cpp` et `stm32_softserial_driver.cpp` — génération bas niveau des signaux (impulsions ou série) sur les broches des baies

**Point d'architecture clé pour votre projet** : EdgeTX n'implémente que le **côté radio (TX)** du
protocole CRSF — l'envoi des canaux et la réception de la télémétrie. Le véritable firmware RF
(modulation LoRa, gestion du lien 2,4/868 MHz) tourne **sur le module lui-même** (la puce LR1121),
dans un projet totalement séparé : c'est exactement pourquoi **ExpressLRS/ExpressLRS** est un
sous-module distinct dans votre dépôt, et non une partie du code EdgeTX. Le constat est identique
pour `multi.cpp`, qui dialogue avec le firmware **DIY-Multiprotocol-TX-Module**
(`github.com/pascallanger/DIY-Multiprotocol-TX-Module`, cité en commentaire dans le code), un
projet tiers également indépendant.

### 8.4 Lecture d'ensemble : les 3 couches du firmware GX10

```
┌─────────────────────────────────────────────┐
│ Couche applicative EdgeTX (radio/src/*)      │  ← logique métier : modèles, mixeurs, menus
│  - gui/colorlcd (LVGL) · lua · télémétrie    │
├─────────────────────────────────────────────┤
│ Pilotes carte (boards/rm-h750/*)             │  ← spécifiques à la GX10/GX15/TX15/TX16Smk3
│  Pilotes communs (targets/common/arm/stm32)  │  ← partagés avec d'autres cibles STM32
├─────────────────────────────────────────────┤
│ Bibliothèques tierces (thirdparty/*)         │  ← LVGL, FreeRTOS, FatFs, Lua, HAL ST, CMSIS
└─────────────────────────────────────────────┘
```

Chaque élément matériel de la GX10 traverse donc ces trois couches : par exemple, l'écran passe
par `lcd_driver_320.cpp` (carte) → `stm32_spi_h7.cpp` (commun) → `STM32H7xx_HAL_Driver` + `CMSIS`
(tiers) pour finalement afficher via **LVGL** côté applicatif.

---

## 9. Place dans mon stack FPV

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

## 10. Sources

### Source officielle constructeur

- [RadioMaster GX10 Radio Controller](https://radiomasterrc.com/products/gx10-radio-controller) — fiche produit officielle (dimensions, poids, puce RF, firmware d'usine, canaux, antennes, stockage, gimbals, batterie)

### Fichiers du code source du dépôt EdgeTX (dossier `edgetx/` du monorepo sur `test`, ex-submodule, version `v3.0.0-rc1` — voir `SOURCES-MONOREPO.md`)

- `radio/src/boards/hw_defs/gx10.json`
- `radio/src/boards/rm-h750/board.h`
- `radio/src/boards/rm-h750/board.cpp`
- `radio/src/targets/gx10/hal.h`
- `radio/src/targets/gx10/bsp_io.h`
- `radio/src/targets/gx10/CMakeLists.txt`
- `radio/src/CMakeLists.txt`
- `radio/src/boards/rm-h750/` (listing complet du dossier pilotes de carte)
- `radio/src/targets/common/arm/stm32/` (listing complet des pilotes communs STM32)
- `radio/src/thirdparty/` (listing des bibliothèques tierces : LVGL, FreeRTOS, FatFs, STM32H7xx_HAL_Driver, CMSIS, Lua, STM32_USB_Device_Library, lz4, stb, Segger, uf2)
- `radio/src/pulses/crossfire.cpp`, `pxx1.cpp`, `pxx2.cpp`, `ghost.cpp`, `afhds3.cpp`, `multi.cpp`, `modules_helpers.cpp`
- `radio/src/telemetry/crossfire.cpp`
- `radio/src/hal/module_port.cpp`, `module_port.h`, `module_driver.h`
- `radio/fw.json`
- `radio/src/targets/gx15/CMakeLists.txt`, `radio/src/targets/tx15/CMakeLists.txt`, `radio/src/targets/tx16smk3/CMakeLists.txt` (comparaison des cibles partageant la carte `rm-h750`)

---

## 11. Compléments (document fourni le 19/12/2026 — adresses I2C exactes, module ELRS interne, backpack)

> Document utilisateur « RadioMaster GX10 — Inventaire matériel et E/S (firmware EdgeTX) »,
> daté du 12 déc. 2026, basé sur le commit `aeed03f` du dépôt EdgeTX officiel (11 déc. 2026) et sur
> les dépôts `ExpressLRS/ExpressLRS-targets`, `ExpressLRS/ExpressLRS` et `ExpressLRS/Backpack`
> (ces trois derniers hors de ce monorepo — ELRS n'y est présent qu'en tant que firmware, pas comme
> dépôt de configuration des modules). Les tableaux ci-dessous ne reprennent que ce qui est
> **nouveau ou plus précis** par rapport aux sections 4 à 10 ; le reste du document recoupe
> exactement ce qui était déjà vérifié ci-dessus (broches ADC1, interrupteurs SA-SH, SW1-SW6, touches,
> trims, DMA, bus I2C/SPI/USART — aucun écart constaté).

### 11.1 Correction — adresses I2C réelles de l'IMU

Vérifié directement dans `board.cpp:71-80`, `drivers/icm42607C.h:32`, `drivers/sc7u22.h:40` :

| Puce | Adresses I2C essayées (dans l'ordre) | Particularité |
|---|---|---|
| TDK InvenSense ICM-42607-C | `0x68`, puis `0x69` | Gyroscope + accéléromètre seulement |
| Silan SC7U22 | `0x18`, puis `0x19` | Registre `WHO_AM_I` attendu = `0x6A` ; **seule puce qui fournit la force G** (`imuHasGForce()`, `hal/imu.cpp:44`) |

`gx10.json` indique `imu_i2c_address: 0x6A`, qui ne correspond à **aucune** des quatre adresses
réellement essayées — c'est la détection dynamique (section 7.6) qui fait foi, pas ce champ JSON.
Conséquence pratique : si le SC7U22 est monté, la fonction gyro de la radio dispose de la force G ;
si c'est l'ICM42607-C, non — information absente des fiches produit et de la section 7.6 d'origine.

### 11.2 Compléments de détail broches/bus (vérifiés par le document, non contredits)

| Élément | Détail nouveau |
|---|---|
| Molette rotative | Voie A = PI7, voie B = PJ8 (interruptions EXTI7 et EXTI8, priorité 5), timer TIM17 |
| Tactile GT911 | Interruption PE2 (EXTI2, **priorité 9**), reset PJ13, clavier virtuel activé (`SOFTWARE_KEYBOARD`) |
| Rétroéclairage | PWM sur **PA10**, TIM1 canal 3 ; luminosité = `g_eeGeneral.backlightBright` / `blOffBright` |
| Bande LED RGB (34 LED) | PA0, TIM2 canal 1 + DMA1 flux 0, rafraîchissement toutes les 50 ms. Détail du découpage : LED 0-5 = 6 boutons CFS (une chacun) ; LED 6-33 = zone « bling » de 28 LED, dont anneau gauche (`gimbal_left`, LED 0-9 de la zone, départ 100°, sens +1), anneau droit (`gimbal_right`, LED 10-19 de la zone, départ 80°, sens −1), et **8 LED restantes de la zone bling hors anneaux** (non décrites précédemment) |
| Pilotage LED | Couleurs des inters de fonction (`cfsOnColor`/`cfsOffColor`), fonction spéciale « RGB leds », scripts Lua (`/SCRIPTS/RGBLED`, `lua_leds.inc`) |
| LED d'état | PI8 (`led_red_gpio`), PWM (`STATUS_LED_PWM`, TIM7) ; états `statusLedReady`/`statusLedError`/`statusLedEmit`/`statusLedDim` |
| Vibreur | PC7, TIM3 canal 2 ; réglages `hapticMode`, `hapticLength`, `hapticStrength` |
| Audio | Données I2S sur SPI2, DMA1 flux 4 ; config codec sur I2C1 (I2C4 : SDA PD13, SCL PD12, 400 kHz) ; coupure ampli par fonction spéciale (« Désact. Ampli Audio », `audioMuteEnable`) |
| Micro PDM | Horloge PD3 (CKOUT), 1,6 MHz (= PCLK2 / 75) ; données PE4 (DATIN3), front montant ; sortie 16 kHz PCM ; outil « Enregistreur micro » (`radio_mic_recorder.cpp`) |
| Alimentation | Pile RTC mesurée par ADC3 (canal VBAT interne), alerte désactivable (`disableRtcWarning`) ; écran de reprise après coupure inattendue (`UNEXPECTED_SHUTDOWN`) |
| Timers libres | TIM4, TIM6, TIM15, TIM16 — confirmés libres (aucun usage trouvé) |
| Priorités d'interruption | Tactile 9 ; IMU (EXTI15_10) 6 ; molette et réception télémétrie (interruption logicielle EXTI 86, `ETH_WKUP_IRQ`) 5 ; écran (LTDC/DMA) 4 et 6 |

### 11.3 Module ELRS interne — intérieur (dépôts ExpressLRS, hors monorepo)

EdgeTX ne voit le module interne qu'à travers sa liaison série CRSF (USART6) — la section 6.7
le notait déjà (« puce RF interne non trouvée littéralement dans le code »). Ce qui suit vient des
dépôts `ExpressLRS-targets` (entrée `radiomaster/tx_dual/gx10`) et `ExpressLRS`, pas du dépôt EdgeTX :

| Élément | Valeur |
|---|---|
| Nom module | « RadioMaster GX10 2.4/900 TX » (« RM GX10 DB » dans le script Lua) |
| Processeur du module | ESP32, firmware `Unified_ESP32_LR1121_TX`, ExpressLRS ≥ 3.5.0 |
| Puce radio | Semtech LR1121, reliée à l'ESP32 en SPI (MISO 33, MOSI 32, SCK 25, NSS 27, BUSY 36, DIO1 37, RST 15), avec convertisseur DC-DC et commutateur RF |
| Liaison avec le STM32 | UART de l'ESP32 (RX 3, TX 1) = l'autre bout de l'USART6 du GX10 |
| Puissance | 7 niveaux, 10 mW (index 0) à 1000 mW (index 6), 100 mW par défaut (index 3) ; calibration propre au GX10 |
| Ventilateur | Commandé par l'ESP32 (broche 4 sur le GX10), seuil réglable dans le script Lua |
| LED d'état du module | RGB, broche 22, ordre GRB |
| Mise à jour | Par la radio (passerelle EdgeTX) ou par Wi-Fi |
| Bande | Bi-bande mais **une seule bande active à la fois** — pas un module Gemini-X ; le choix se fait dans le script Lua ExpressLRS, pas dans le firmware EdgeTX |

**Non trouvé dans ce monorepo** : ces fichiers (dépôts `ExpressLRS-targets`/`ExpressLRS`) ne font pas
partie des 7 projets fusionnés ici — à vérifier indépendamment si une modification du module interne
est un jour envisagée.

### 11.4 Backpack du module (ESP-NOW, hors monorepo)

Second processeur du module interne, communiquant sans fil en ESP-NOW avec le matériel FPV au sol
(lunettes, récepteurs vidéo, traceurs d'antenne, chronomètres). Ne participe pas au pilotage et
n'est pas vu par EdgeTX.

| Élément | Détail |
|---|---|
| Puce | Famille ESP (ESP8285 ou ESP32-C3 selon le dépôt Backpack) — puce exacte du GX10 non précisée |
| Commande | Par l'ESP32 du module : activation (broche 19), mode programmation (broche 23), liaison série de débogage (RX 18, TX 5, 460 800 bauds) |
| Protocole | Messages MSP entre l'ESP32 et le backpack, puis ESP-NOW vers les appareils |
| Fonctions | Changement de bande/canal vidéo, déclenchement DVR, suivi de tête, relais de télémétrie CRSF/MAVLink, appairage, Wi-Fi de maintenance |
| Appareils pris en charge | HDZero, Skyzone, ImmersionRC RapidFire, SteadyView, Orqa, TBS Fusion, modules RX5808, traceur MFD Crossbow |
| **Non compatible** | Lunettes ArtLynk de BetaFPV (VR04 HD, VR04 HD Pro) — absentes du Backpack officiel et des forks publics de BetaFPV |
| Lien avec EdgeTX | Uniquement pour le suivi de tête : angles reçus en trame de voies CRSF, lus comme entrées d'écolage si le mode écolage du modèle est CRSF (`telemetry/crossfire.cpp`, `TRAINER_MODE_CRSF`) — **seul point où le backpack touche réellement EdgeTX** |

### 11.5 Baie de module externe (Nano) — matrice de compatibilité

Complète la section 7.7 (liste des protocoles compilés) avec la compatibilité **spécifique au
format Nano** de la baie externe du GX10 (`isExternalModuleAvailable()`, `gui/gui_common.cpp`) :

| Type de module | Disponible en baie Nano du GX10 ? |
|---|---|
| CRSF (ExpressLRS, TBS Crossfire/Tracer) | Oui |
| Multiprotocole (MPM) | Oui |
| ImmersionRC Ghost | Oui |
| FlySky AFHDS3 | Oui |
| PPM, SBUS, Lemon DSMP | Oui |
| FrSky R9M Lite (PXX1) | Oui |
| FrSky R9M Lite ACCESS / R9M Lite Pro / XJT Lite ACCESS (PXX2) | Oui, si l'USART2 full-duplex est détecté |
| FrSky XJT, R9M (standard), DSM2 | **Non** — modules au format JR standard, pas Nano |
| FrSky ISRM (PXX2) | **Non** — n'existe pas en module externe |
| FlySky AFHDS2A | **Non** — protocole réservé au module interne de la NV14 |

### 11.6 Module interne ELRS — réglages et alimentation (complète la section 6.7)

| Élément | Détail |
|---|---|
| Réglage enregistré | Type `g_eeGeneral.internalModule`, débit `g_eeGeneral.internalModuleBaudrate` |
| Débits proposés | 115 200 / 400 000 / 921 600 / 1 870 000 / 3 750 000 / 5 250 000 bauds ; défaut 1,87 Mbaud (index 3) |
| Mode programmation | PH9 (`INTMODULE_BOOTCMD_GPIO`), à 0 par défaut ; activé par `_internal_module_set_bootcmd()` pour flasher le module |
| Mise à jour | Passerelle série USB → module (`ENABLE_SERIAL_PASSTHROUGH`), ou flashage depuis la carte SD |

---

## 12. Sources du document complémentaire (section 11)

- Dépôt EdgeTX officiel, branche `main`, commit `aeed03f` (11 déc. 2026) — recoupé avec le code déjà
  cité aux sections 4 à 10 (même dépôt, version intégrée dans ce monorepo)
- `radio/src/boards/rm-h750/board.cpp`, `radio/src/drivers/icm42607C.h`, `radio/src/drivers/sc7u22.h`,
  `radio/src/drivers/sc7u22.cpp`, `radio/src/hal/imu.cpp` — vérifiés directement dans ce monorepo
  pour la correction de la section 11.1
- Dépôt `ExpressLRS/ExpressLRS-targets` (entrée `radiomaster/tx_dual/gx10`, câblage
  `TX/Radiomaster TX15.json`) — hors monorepo
- Dépôts `ExpressLRS/ExpressLRS` et `ExpressLRS/Backpack` — hors monorepo
- [Fiche produit RadioMaster](https://radiomasterrc.com/products/gx10-radio-controller) (puissance LR1121, non trouvée dans le code)
