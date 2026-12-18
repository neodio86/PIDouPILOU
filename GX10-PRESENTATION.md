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

## 5. Place dans mon stack FPV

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

## 6. Sources

- Fichier de définition matérielle du code source : `edgetx/radio/src/boards/hw_defs/gx10.json` (submodule `edgetx`, version `v3.0.0-rc1`)
- [Review complète RadioMaster GX10 — Oscar Liang](https://oscarliang.com/radiomaster-gx10/)
- [Fiche produit n-factory.de (version EU LBT)](https://n-factory.de/RadioMaster-GX10-ELRS-Radio-Controller-EU-LBT-Grey)
- [Présentation we are fpv (FR)](https://www.wearefpv.fr/radiomaster-gx10-gx10-max-20261111/)
- [Fiche hobbyrc.co.uk](https://www.hobbyrc.co.uk/radiomaster-gx10-transmitter)
- [Fiche drone-fpv-racer.com](https://www.drone-fpv-racer.com/en/radiomaster-gx10-elrs-radio-controller-16578-84978.html)
- [Comparatif GX10 vs GX10 MAX vs Zorro — studioSPORT](https://blog.studiosport.fr/comparatif-radiomaster-gx10-vs-gx10-max-vs-zorro/amp/)
