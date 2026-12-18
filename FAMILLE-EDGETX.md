# Famille EdgeTX

Analyse basée exclusivement sur le code source du dossier `edgetx/` (monorepo depuis le 18/12/2026,
ex-submodule — voir `SOURCES-MONOREPO.md`), version `v3.0.0-rc1`, branche `test`. Sources exactes : `fw.json` (racine), `radio/src/CMakeLists.txt` (routage PCB),
et le `CMakeLists.txt` de chaque dossier cible sous `radio/src/targets/`.

## 1. Combien d'appareils, combien de familles de code

`fw.json` déclare **49 appareils commerciaux** (nom affiché + préfixe de build). Mais ces 49
appareils ne correspondent qu'à **25 valeurs de `PCB`** réellement routées dans
`radio/src/CMakeLists.txt` : plusieurs appareils différents (variable `FLAVOUR`) partagent souvent
un même code `PCB`, donc une même carte et un même CPU, avec seulement des options
(protocole RF par défaut, régulation FCC/EU, etc.) qui changent.

## 2. Table des familles de code (PCB → matériel → appareils)

| PCB (code) | CPU | Carte pilote (`BOARD`) | Résolution réelle (`display.lcd_w/lcd_h`, par appareil) | Appareils `fw.json` associés (via `FLAVOUR`) |
|---|---|---|---|---|
| **GX10** | STM32H750xB (H7) | `rm-h750` (partagée) | 320×240 | RadioMaster GX10 |
| TX15 | STM32H750xB (H7) | `rm-h750` (partagée) | 480×320 | RadioMaster TX15 |
| GX15 | STM32H750xB (H7) | `rm-h750` (partagée) | 480×320 | RadioMaster GX15 |
| TX16SMK3 | STM32H750xB (H7) | `rm-h750` (partagée) | **800×480** | RadioMaster TX16S MK3 |
| T15H7 | STM32H750xB (H7) | `jumper-h750` (partagée) | 480×320 `*` | Jumper T15 H7 |
| T15PRO | STM32H750xB (H7) | `jumper-h750` (partagée) | 480×320 `*` | Jumper T15 Pro |
| T18H7 | STM32H750xB (H7) | `jumper-h750` (partagée) | 480×272 | Jumper T18 H7 |
| T22 | STM32H750xB (H7) | `jumper-h750` (partagée) | 480×320 `*` | Jumper T22 |
| V12 | STM32H750xB (H7) | `helloradio-h750` (partagée) | 320×240 | HelloRadioSky V12 |
| H17 | STM32H750xB (H7) | `senduwing-h750` (dédiée) | 480×272 | Senduwing H17 |
| ST16 | STM32H750xB (H7) | propre au dossier `st16` | 480×320 | Flysky ST16 |
| C14 | STM32H750xB (H7) | propre au dossier `c14` | 480×272 | iFlight Commando 14 |
| PA01 | STM32H750xB (H7) | propre au dossier `pa01` | **320×240** | Flysky PA01 |
| V15 | STM32H750xB (H7) | propre au dossier `hrs/v15` | 480×272 | HelloRadioSky V15 |
| N14 | STM32H562xx (H5) | `generic_h5` | 128×64 monochrome | BETAFPV NexRadio 14 |
| STM32H7S78_DK | STM32H7S7xx (H7RS) | propre (kit ST officiel) | 800×480 | — (kit de développement ST, pas un produit commercial) |
| X12S / X10 | STM32F429xI (F4) | propre au dossier `horus` | 480×272 (X10, X10 Express, X12s, T16, T18, TX16S, F16, V16) **mais 480×320 pour Jumper T15 (ancienne génération)** `**` | FrSky Horus X10, Horus X10 Express, Horus X12s, Jumper T15 *(ancienne génération)*, Jumper T16, Jumper T18 *(ancienne génération)*, RadioMaster TX16S/TX16S MkII, Fatfish F16, HelloRadioSky V16 |
| PL18 | STM32F429xI (F4) | propre au dossier `pl18` | 480×320 (PL18/PL18EV/PL18U) **mais** 320×480 (NV14/NB4+/EL18) `*` | Flysky PL18, PL18EV, PL18U, Flysky NV14, Flysky NB4+, Flysky EL18 |
| X9E/X9D+/X9D/X7/X9LITE/X9LITES/XLITE/XLITES | STM32F407xE (F2) | propre au dossier `taranis` | **monochrome** 212×64 (X9D/X9D+/X9E) ou 128×64 (X7, X9lite, Xlite et tous les autres flavours récents) | FrSky X9E, X9D Plus 2019, Jumper T12 MAX/T14/T20/T20 V2/T-Pro/T-Pro V2/Bumblebee, RadioMaster TX12MK2/MT12/Boxer/**GX12**/Zorro/Pocket, iFlight Commando 8, FrSky QX7 Access, HelloRadioSky V14/V14LCD, et les variantes X7/X9lite/Xlite historiques |

`*` **Découverte de code notable** : le `CMakeLists.txt` de ces cibles déclare un lot de bitmaps
(`BITMAPS_DIR`) de 480×272, alors que leur propre fichier de définition matérielle
(`hw_defs/<cible>.json`) déclare une résolution d'écran réellement différente. Le lot de bitmaps
n'est donc qu'un ensemble d'images par défaut réutilisé par commodité ; la résolution qui compte
réellement pour l'écran physique est celle de `display.lcd_w`/`lcd_h` dans le fichier `hw_defs`
propre à chaque appareil — c'est cette valeur, vérifiée individuellement pour les 62 fichiers
`hw_defs/*.json` du dépôt, qui est utilisée dans ce document et dans le classement ci-dessous.

`**` **Deuxième découverte, dans le même dossier `horus`** : alors que `t16.json` et `t18.json`
déclarent bien 480×272 (comme leurs voisins X10/X12s/TX16S), `t15.json` déclare **480×320** —
une exception au sein même de ce dossier de code, confirmée individuellement par la fiche
constructeur Jumper du T15 original (MCU STM32F429IGT6, écran 3,5" 480×320 `[officiel]`), qui
diffère de celle du T16/T18 (4,3" 480×272).

## 3. Ce que révèle ce regroupement

- **La GX10 est seule dans sa combinaison exacte** carte (`rm-h750`) + résolution (320×240) : ses
  radios sœurs les plus proches (TX15, GX15, TX16S MK3) partagent la carte mais pas la résolution
  d'écran ; seule la **Flysky PA01**, sur une carte totalement différente, partage exactement
  320×240.
- **Surprise notable : la RadioMaster GX12** (16 canaux, double bande) n'est **pas** construite sur
  la carte moderne STM32H7 `rm-h750` comme la GX10/GX15 — le code la range dans la famille
  **`taranis`**, STM32F407 avec écran **monochrome 212×64**. Cela confirme, uniquement par la
  lecture du code, que la GX12 repose sur une base matérielle bien plus ancienne que ce que sa
  fiche commerciale (écran OLED moderne) pourrait laisser penser à première vue.
- **"Jumper T15" et "Jumper T18" existent en deux générations dans le code** : une version
  historique bâtie sur la carte Horus (STM32F429, 480×272) et une version "H7" récente
  (`T15H7`/`T18H7`, STM32H750, carte `jumper-h750`) — les noms commerciaux se recoupent mais les
  bases de code sont strictement différentes.
- **Les cartes partagées (`rm-h750`, `jumper-h750`, `helloradio-h750`) forment de vraies familles
  de maintenance** : un bug ou une amélioration sur un fichier de `boards/rm-h750/` impacte GX10,
  GX15, TX15 et TX16S MK3 simultanément (déjà détaillé en section 7.1 de `GX10-PRESENTATION.md`).
- **`STM32H7S78_DK` n'est pas un produit commercial** : c'est la carte d'évaluation officielle
  ST Microelectronics pour le STM32H7RS, utilisée par l'équipe EdgeTX pour porter le firmware sur
  la future génération de puce — aucun appareil de `fw.json` ne lui correspond en dehors d'elle-même.

## 4. Protocole RF interne par défaut — comparatif

Le module interne par défaut (`DEFAULT_INTERNAL_MODULE`) **varie radicalement selon l'appareil**,
même à l'intérieur d'une même famille de carte :

| Protocole interne par défaut | Appareils concernés (exemples trouvés dans le code) |
|---|---|
| **CROSSFIRE** (base du protocole ELRS) | **GX10** (la vôtre), BETAFPV NexRadio 14, et la majorité des flavours `taranis`/`horus` les plus récents (Zorro, Boxer, T20, T-Pro, Commando8, T18…) |
| XJT_PXX1 | FrSky X9D/X9D+/X9E historiques |
| ISRM_PXX2 | FrSky X9D+ 2019, QX7 Access, certains Jumper historiques |
| MULTIMODULE | Plusieurs flavours `taranis` et `horus` (modules DIY multiprotocole) |
| FLYSKY_AFHDS3 | Flysky PL18, PL18EV |
| FLYSKY_AFHDS2A | Flysky PL18U |

→ **Confirmation directe par le code** : la GX10 est, avec la NexRadio 14, l'un des rares appareils
de toute la liste dont le protocole interne par défaut est nativement **CROSSFIRE** (base d'ELRS) —
cohérent avec son usage réel dans mon stack FPV.

## 5. Classement par type d'écran (taille, résolution, densité de pixels)

> La résolution en pixels (`[code]`, vérifiée individuellement pour les 62 fichiers
> `radio/src/boards/hw_defs/*.json` du dépôt) est exhaustive et fiable à 100 %. **Le code
> source ne stocke en revanche aucune taille physique d'écran** (pas de champ "pouces" ou
> "mm") : la diagonale physique et la densité de pixels qui en découle ne peuvent donc venir
> que d'une source officielle, par appareil représentatif de chaque cluster de résolution —
> elles sont marquées `[officiel]` ci-dessous et absentes quand aucune source fiable n'a été
> trouvée.

> Orientation déterminée uniquement par le code : `lcd_w > lcd_h` = **paysage**,
> `lcd_h > lcd_w` = **portrait** (`display.lcd_w`/`lcd_h` de chaque `hw_defs/<cible>.json`).
> Sur 62 appareils déclarés, **59 sont en paysage et seulement 3 en portrait**.

### 5.1 Appareils en paysage (59 sur 62)

| Résolution | Nb d'appareils | Type | Taille physique (par appareil, `[officiel]` = fiche constructeur vérifiée) | Densité calculée (diagonale px ÷ diagonale pouces) |
|---|---|---|---|---|
| **128×64** | 29 | Monochrome LCD/OLED | NexRadio 14 : **1,3"** OLED `[officiel, betafpv.com]`. Pour les 28 autres appareils du cluster (Zorro, QX7, X9-Lite, X-Lite, T-Pro, T12, T14, T20, Boxer, MT12, Pocket, GX12, Commando 8, V14, etc.) : recherche menée sur les fiches constructeur RadioMaster/FrSky/Jumper/iFlight/HelloRadioSky — **aucune ne publie de diagonale en pouces** (seule la mention marketing "oversized LCD" ou le terme "monochrome" apparaît, sans chiffre) | NexRadio 14 : 143,1 px de diagonale ÷ 1,3" = **110,1 PPI = 4,33 px/mm**. Non calculable pour les 28 autres (aucune diagonale publiée trouvée) |
| **212×64** | 4 (X9D, X9D+, X9D+ 2019, X9E) | Monochrome LCD | Recherche effectuée sur les manuels officiels FrSky (frsky-rc.com, manuels PDF X9D/X9D+) : la résolution 212×64 y est bien confirmée, **mais aucun ne publie de diagonale en pouces ou en mm** | Non calculable (aucune diagonale officielle trouvée malgré recherche) |
| **320×240** | 3 (**GX10**, PA01, V12) | Couleur IPS tactile | **GX10 : 2,8"** `[officiel, radiomasterrc.com]` · **PA01 : 2,4"** `[officiel, fiche FlySky ProArt reprise à l'identique par plusieurs revendeurs : robitronic.com, rcdrone.top]` · **V12 : 2,4"** `[officiel, fiche HelloRadioSky reprise à l'identique par rcdrone.top]` | GX10 : 400 px ÷ 2,8" = **142,9 PPI = 5,63 px/mm**. PA01 et V12 (2,4") : 400 px ÷ 2,4" = **166,7 PPI = 6,56 px/mm** |
| **480×272** | 12 (Horus X10, X10 Express, X12s, TX16S, T16, T18, T18 H7, F16, H17, V15, V16, C14) | Couleur IPS | **4,3"**, confirmé `[officiel, radiomasterrc.com, fiche TX16S Hall]` pour la TX16S, et par la fiche FrSky pour Horus X10/X10S (même panneau d'origine, repris sans changement sur X10 Express/X12s). Non vérifiée individuellement pour T16/T18/T18H7/F16/H17/V15/V16/C14 (même résolution déclarée dans le code, aucune fiche constructeur individuelle consultée pour leur diagonale) | 551,7 px ÷ 4,3" = **128,3 PPI = 5,05 px/mm** |
| **480×320** | 10 (PL18, PL18EV, PL18U, ST16, GX15, TX15, T15, T15 H7, T15 Pro, T22) | Couleur IPS tactile | **TX15 : 3,5"** `[officiel, radiomasterrc.com]` · **GX15 : 3,5"** `[officiel, radiomasterrc.com + manuel GX15 v1.1]` · **T15 Pro : 3,5"** `[officiel, fiche Jumper reprise à l'identique par getfpv.com/racedayquads.com]` · **T15 (original) : 3,5"** `[officiel, fiche Jumper]` · **ST16 : 3,5"** `[officiel, manuel FS-ST16]` · **PL18/PL18EV/PL18U : 3,5"** `[officiel, fiches FlySky reprises par plusieurs revendeurs]`. Non vérifiée individuellement pour T15 H7 et T22 (même carte `jumper-h750` que T15 Pro, diagonale non publiée séparément) | Tous les appareils confirmés à 3,5" : 576,9 px ÷ 3,5" = **164,8 PPI = 6,49 px/mm** |
| **800×480** | 1 (TX16S MK3) | Couleur IPS tactile | **5,0"**, confirmé `[officiel, radiomasterrc.com + fiches revendeurs citant la spécification constructeur]` | 933,0 px ÷ 5,0" = **186,6 PPI = 7,35 px/mm** — la plus dense de toute la gamme |

### 5.2 Appareils en portrait (3 sur 62)

| Résolution | Appareils | Type | Taille physique (vérifiée individuellement) | Densité calculée |
|---|---|---|---|---|
| **320×480** | Flysky NV14 : **3,5"** `[officiel, manuel Nirvana NV14 : "3.5in LCD capacitive color touch screen"]` · Flysky NB4+ : **3,5"** `[officiel, source Flysky flysky-cn.com citée par redrc.net : "3.5-inch 320*480 full-dot matrix colour IPS touchscreen"]` · Flysky EL18 : **3,5"** `[officiel, manuel Elysium EL18 : "a 3.5in IPS color touch-screen"]` | Couleur IPS tactile | Les trois sont confirmés à 3,5" | 576,9 px ÷ 3,5" = **164,8 PPI = 6,49 px/mm** — identique à la densité du cluster 480×320 (même diagonale, image simplement pivotée) |

→ Ces 3 appareils sont les **seuls radios de toute la gamme EdgeTX dont le code déclare un
framebuffer plus haut que large**. Fait notable : ils partagent le même dossier cible (`pl18`) et
la même routine de build que PL18/PL18EV/PL18U — mais ces derniers sont déclarés **en paysage**
(480×320) alors que NV14/NB4+/EL18, bâtis dans le même dossier de code, sont déclarés **en
portrait** (320×480). Une seule base de code gère donc, selon l'appareil, les deux orientations.

### Ce que révèle ce classement

- **La GX10 a l'écran le plus petit et le moins dense parmi les appareils couleur dont la
  diagonale est officiellement confirmée** (2,8", 142,9 PPI) — seuls PA01 et V12 (2,4", 166,7 PPI)
  ont un écran physiquement plus petit mais plus dense, à résolution égale. Cohérent avec le
  format compact gamepad de la GX10, mais à garder en tête pour la lisibilité des polices/widgets
  Lua par rapport aux autres radios de la famille.
- **La densité de pixels augmente avec chaque génération** (parmi les clusters à diagonale
  confirmée) : 480×272/4,3" (128,3 PPI, la plus ancienne, famille Horus/F4) → 320×240/2,8" (142,9
  PPI, GX10) → 320×240/2,4" (166,7 PPI, PA01/V12) → 480×320/3,5" (164,8 PPI, ST16/PL18/TX15/GX15)
  → 800×480/5,0" (186,6 PPI, TX16S MK3, la plus récente et la plus dense).
- **Le portrait est l'exception, pas la règle** : seuls 3 appareils sur 62 (tous Flysky) ont un
  écran plus haut que large dans le code — tout le reste de la gamme EdgeTX, y compris la GX10,
  s'affiche en paysage. Les trois (NV14, NB4+, EL18) partagent exactement la même diagonale (3,5")
  et donc la même densité (164,8 PPI) que le cluster 480×320 en paysage — seule l'orientation
  diffère.
- **Le cluster monochrome 128×64** est de loin le plus peuplé (29 appareils sur 62, soit près de
  la moitié de toute la gamme EdgeTX déclarée), mais c'est aussi celui où la densité reste la
  moins documentée : sur 29 appareils, seul le NexRadio 14 publie une diagonale officielle
  (1,3", 110,1 PPI) ; aucune des 28 autres fiches constructeur consultées (RadioMaster, FrSky,
  Jumper, iFlight, HelloRadioSky) ne chiffre la taille de cet écran.
- **Le cluster 212×64 (Taranis X9D/X9D+/X9E) reste le seul entièrement sans diagonale connue** :
  malgré la consultation des manuels officiels FrSky (hébergés sur frsky-rc.com), aucun ne publie
  cette donnée — seule la résolution en pixels y est documentée.

## 6. Comparatif matériel complet (hors écran) : CPU, interrupteurs, boutons, gyroscope, LED, molette

Au-delà de l'écran, chaque fichier `radio/src/boards/hw_defs/<cible>.json` déclare l'intégralité
des entrées/sorties physiques et des capteurs de l'appareil. Extraction exhaustive, code-only,
sur les 62 fichiers : fréquence CPU réelle (`timers.cpu_freq`, en Hz — pas seulement le nom de la
puce), nombre d'interrupteurs (`switches`), de boutons physiques (`keys`), de manches (`adc_inputs`
de type `STICK`), de sliders/potentiomètres (`adc_inputs` de type `FLEX`), de trims (`trims`),
présence d'un gyroscope (`imu`), d'anneaux LED autour des manches (`leds.bling_groups`), d'une
molette rotative (`rotenc`) et d'un écran tactile (`touch`, déjà vu en section 5).

| Appareil | CPU (MHz) | Interrupteurs | Boutons | Manches | Sliders/pots | Trims | Gyroscope | Anneaux LED | Molette | Tactile |
|---|---|---|---|---|---|---|---|---|---|---|
| Flysky ST16 | 480 | 16 | 3 | 4 | 4 | 4 | Oui | Oui | Oui | Oui |
| HelloRadioSky V15 | 480 | 12 | 7 | 4 | 2 | 4 | Oui | Non | Oui | Oui |
| Jumper T15 H7 | 480 | 12 | 6 | 4 | 2 | 4 | Non | Non | Oui | Oui |
| Jumper T15 Pro | 480 | 12 | 6 | 4 | 2 | 4 | Non | Non | Oui | Oui |
| Jumper T18 H7 | 480 | 14 | 6 | 4 | 4 | 6 | Non | Non | Oui | Oui |
| Jumper T22 | 480 | 18 | 6 | 4 | 6 | 4 | Non | Non | Oui | Oui |
| **RadioMaster GX10** | **480** | **14** | **7** | **4** | **2** | **4** | **Oui** | **Oui** | **Oui** | **Oui** |
| RadioMaster GX15 | 480 | 16 | 7 | 4 | 6 | 6 | Oui | Oui | Oui | Oui |
| RadioMaster TX15 | 480 | 12 | 7 | 4 | 2 | 4 | Oui | Oui | Oui | Oui |
| RadioMaster TX16S MK3 | 480 | 16 | 7 | 4 | 6 | 6 | Oui | Oui | Oui | Oui |
| Senduwing H17 | 480 | 10 | 7 | 4 | 7 | 4 | Non | Non | Oui | Oui |
| Flysky PA01 | 400 | 10 | 5 | 4 | 2 | 4 | Oui | Non | Oui | Oui |
| HelloRadioSky V12 | 400 | 10 | 7 | 4 | 2 | 4 | Non | Non | Oui | Non |
| iFlight Commando 14 | 400 | 6 | 8 | 4 | 4 | 4 | Oui | Non | Oui | Oui |
| BETAFPV NexRadio 14 | 248 | 6 | 6 | 4 | 4 | 4 | Non | Non | Oui | Non |
| Fatfish F16 | 168 | 8 | 7 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| Flysky EL18 | 168 | 8 | 2 | 4 | 2 | 4 | Non | Non | Non | Oui |
| Flysky NB4+ | 168 | 2 | 2 | 2 | 2 | 2 | Non | Non | Oui | Oui |
| Flysky NV14 | 168 | 8 | 2 | 4 | 2 | 4 | Non | Non | Non | Oui |
| Flysky PL18 | 168 | 8 | 0 | 4 | 5 | 8 | Non | Non | Non | Oui |
| Flysky PL18EV | 168 | 8 | 0 | 4 | 9 | 8 | Non | Non | Non | Oui |
| Flysky PL18U | 168 | 8 | 2 | 4 | 5 | 6 | Non | Non | Non | Oui |
| FrSky X10/X10S | 168 | 10 | 6 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| FrSky X10/X10S Express | 168 | 10 | 6 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| FrSky X12S | 168 | 10 | 7 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| FrSky X7/X7S Access | 168 | 7 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| FrSky X9D+ 2019 | 168 | 9 | 4 | 4 | 4 | 4 | Non | Non | Oui | Non |
| FrSky X9E | 168 | 18 | 4 | 4 | 8 | 4 | Non | Non | Oui | Non |
| HelloRadioSky V14 | 168 | 6 | 7 | 4 | 3 | 4 | Non | Non | Oui | Non |
| HelloRadioSky V14LCD | 168 | 6 | 7 | 4 | 3 | 4 | Non | Non | Oui | Non |
| HelloRadioSky V16 | 168 | 10 | 7 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| Jumper Bumblebee | 168 | 14 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| Jumper T-Pro S | 168 | 6 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| Jumper T-Pro V2 | 168 | 14 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| Jumper T12 MAX | 168 | 6 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| Jumper T14 | 168 | 6 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| Jumper T15 | 168 | 12 | 6 | 4 | 2 | 4 | Non | Non | Oui | Oui |
| Jumper T16 | 168 | 10 | 6 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| Jumper T18 | 168 | 10 | 6 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| Jumper T20 | 168 | 16 | 4 | 4 | 6 | 8 | Non | Non | Oui | Non |
| Jumper T20 V2 | 168 | 16 | 4 | 4 | 6 | 8 | Non | Non | Oui | Non |
| RadioMaster Boxer | 168 | 6 | 7 | 4 | 3 | 4 | Non | Non | Oui | Non |
| RadioMaster GX12 | 168 | 14 | 7 | 4 | 4 | 4 | Non | Non | Oui | Non |
| RadioMaster MT12 | 168 | 4 | 7 | 2 | 4 | 5 | Non | Non | Oui | Non |
| RadioMaster Pocket | 168 | 5 | 7 | 4 | 1 | 4 | Non | Non | Oui | Non |
| RadioMaster TX12 Mark II | 168 | 6 | 7 | 4 | 2 | 4 | Non | Non | Oui | Non |
| RadioMaster TX16S | 168 | 10 | 7 | 4 | 9 | 6 | Non | Non | Oui | Oui |
| RadioMaster Zorro | 168 | 8 | 7 | 4 | 2 | 4 | Non | Non | Oui | Non |
| iFlight Commando 8 | 168 | 4 | 8 | 4 | 0 | 4 | Non | Non | Non | Non |
| BETAFPV LR3PRO | 120 | 4 | 6 | 4 | 0 | 4 | Non | Non | Non | Non |
| FrSky X-Lite | 120 | 4 | 7 | 4 | 2 | 4 | Non | Non | Non | Non |
| FrSky X-Lite S/PRO | 120 | 6 | 7 | 4 | 2 | 4 | Non | Non | Non | Non |
| FrSky X7/X7S | 120 | 8 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| FrSky X9-Lite | 120 | 5 | 4 | 4 | 1 | 4 | Non | Non | Oui | Non |
| FrSky X9-Lite S | 120 | 7 | 4 | 4 | 1 | 4 | Non | Non | Oui | Non |
| FrSky X9D | 120 | 8 | 6 | 4 | 4 | 4 | Non | Non | Non | Non |
| FrSky X9D+ | 120 | 8 | 6 | 4 | 5 | 4 | Non | Non | Non | Non |
| Jumper T-Lite | 120 | 4 | 6 | 4 | 0 | 4 | Non | Non | Non | Non |
| Jumper T-Pro | 120 | 12 | 4 | 4 | 2 | 4 | Non | Non | Oui | Non |
| Jumper T12 | 120 | 8 | 6 | 4 | 2 | 4 | Non | Non | Non | Non |
| RadioMaster T8 | 120 | 4 | 8 | 4 | 0 | 4 | Non | Non | Non | Non |
| RadioMaster TX12 | 120 | 8 | 7 | 4 | 2 | 4 | Non | Non | Oui | Non |

*(un `trainer` filaire — `trainer_in`/`trainer_out` — est déclaré dans les 62 fichiers sans
exception : c'est, avec les 4 manches, la seule caractéristique strictement universelle de toute
la gamme EdgeTX.)*

### Ce que révèle ce comparatif

- **La fréquence CPU réelle ne suit pas seulement le nom de la puce** : la GX10, la GX15, la TX15,
  la TX16S MK3, le T15 H7/Pro, le T18 H7, le T22 et le ST16 tournent tous sur le même
  **STM32H750xB à 480 MHz**, mais la **PA01, la V12 et la Commando 14 utilisent la même puce
  STM32H750xB bridée à 400 MHz** dans leur propre `hw_defs` — une différence de 80 MHz (soit -17 %)
  entre appareils strictement identiques au niveau silicium, confirmée uniquement par le champ
  `timers.cpu_freq` du code, invisible si l'on s'arrête au seul nom de la puce.
- **Le gyroscope (`imu`) n'est présent que sur 8 appareils sur 62** : ST16, GX10, GX15, TX15,
  TX16S MK3, V15, PA01 et Commando 14 — et uniquement des appareils H7 à 400 ou 480 MHz. Mais ce
  n'est pas automatique sur tout le segment H7 : le T15 H7, le T15 Pro, le T18 H7, le T22 et la V12
  (tous aussi des STM32H750xB) **n'ont pas de gyroscope déclaré dans leur `hw_defs`**, confirmant
  que la présence de l'IMU est un choix matériel par appareil, pas une conséquence automatique de
  la puce H7.
- **Les anneaux LED "bling" autour des manches sont un signe distinctif très restreint** : seuls
  5 appareils sur 62 les ont — ST16, GX10, GX15, TX15 et TX16S MK3 — soit exactement le haut de
  gamme tactile RadioMaster/Flysky le plus récent. Même la PA01, la V12 ou le T15 Pro, pourtant
  tactiles et sur la même carte H7, n'en ont pas.
- **La molette rotative (`rotenc`) est absente d'exactement deux groupes d'appareils** : (1) les
  radios tactiles où la navigation se fait entièrement au doigt — PL18, PL18EV, PL18U, NV14, EL18
  — et (2) une poignée d'appareils d'entrée de gamme anciens/minimalistes — Commando 8, LR3PRO,
  T-Lite, X-Lite, X-Lite S/PRO, X9D, X9D+, Jumper T12. La GX10, elle, a une molette malgré son
  écran tactile : les deux modes de navigation coexistent chez RadioMaster.
- **Le port trainer filaire est la seule caractéristique vraiment universelle** de toute la gamme
  EdgeTX déclarée dans le code : présent sans exception dans les 62 fichiers `hw_defs`, qu'il
  s'agisse d'une Taranis X9D de 2014 ou d'une TX16S MK3 de 2026.
- **La GX10 se situe nettement au-dessus de la médiane en nombre d'interrupteurs** (14, pour une
  médiane sur les 62 appareils d'environ 8) et **au maximum de boutons physiques pour sa catégorie**
  (7, à égalité avec la plupart du haut de gamme RadioMaster/FrSky, derrière seulement Commando 8
  et Commando 14 qui en ont 8) — mais reste **en bas de l'échelle pour les sliders/potentiomètres**
  (2, contre un maximum de 9 sur F16/PL18EV/T16/T18/TX16S/X10/X12S/V16) : cohérent avec son format
  gamepad compact, qui privilégie les interrupteurs assignables aux sliders.
- **Les extrêmes de la gamme** : minimum absolu d'interrupteurs, la Flysky NB4+ avec 2 (et
  seulement 2 manches, pas 4 — c'est un appareil dédié voiture/bateau, pas avion/drone) ; maximum,
  le Jumper T22 et la FrSky X9E à égalité avec 18. Minimum de boutons physiques, 0, sur PL18 et
  PL18EV (navigation 100 % tactile) ; maximum, 8, sur Commando 8 et Commando 14.

## 7. Topologie et composants réels par axe (puces identifiées dans le code)

Les sections précédentes comparent des *caractéristiques* (résolution, présence d'un gyroscope...).
Ici, on descend d'un niveau : **quelle puce précise** implémente chaque fonction, et **quel fichier
pilote** la carte sélectionne à la compilation — en lisant les `CMakeLists.txt` de chaque cible et
les fichiers sources (`drivers/*.cpp`, `boards/*/tp_*.cpp`, `boards/*/touch_driver.cpp`,
`boards/*/audio_driver.cpp`) qu'ils référencent.

### 7.1 Écran tactile — puce du contrôleur tactile, par carte

| Carte / cible | Puce tactile identifiée (fichier source) | Appareils concernés |
|---|---|---|
| `rm-h750` | **Goodix GT911** (`tp_gt911.cpp`) | GX10, GX15, TX15, TX16S MK3 |
| `jumper-h750` | **Goodix GT911** (`tp_gt911.cpp`) | T15 H7, T15 Pro, T18 H7, T22 |
| `senduwing-h750` | **Goodix GT911** (`tp_gt911.cpp`) | Senduwing H17 |
| `helloradio-h750` | **Hynitron CST836U** (`touch_driver.cpp`, défines `TOUCH_CST836U_*`) | HelloRadioSky V12/V15 (carte partagée ; le tactile n'est actif que là où `hw_defs` le déclare, soit V15) |
| `st16` (carte dédiée) | **Hynitron CST340** (`tp_cst340.cpp`) | Flysky ST16 — seul appareil de toute la gamme sur cette puce précise |
| `c14` (carte dédiée) | **Goodix GT911** (`tp_gt911.cpp`) | iFlight Commando 14 |
| `pl18` (carte dédiée) | **Détection dynamique à 4 puces possibles**, dans cet ordre de sondage I2C (`_detect_touch_controller()`) : Hynitron **CST340** → **CHSC5448** → Hynitron **CST836U** → repli sur FocalTech **FT6236** si aucune des trois précédentes ne répond — donc pas une seule puce fixe, un vrai sondage au démarrage | Flysky PL18, PL18EV, PL18U, NV14, NB4+, EL18 (les 6 appareils partagent exactement le même code de détection et le même câblage I2C/GPIO) |
| `horus` (carte dédiée, F4) | **Hynitron CST8xx** (`cst8xx_driver.cpp`) **uniquement pour `FLAVOUR t15`** — ce fichier, bien que nommé "CST8xx" dans le `CMakeLists.txt`, implémente concrètement le même protocole et la même adresse I2C que le CST836U (voir adressage ci-dessous) ; **Goodix GT911** (`tp_gt911.cpp`) pour tous les autres flavours | CST8xx/CST836U : Jumper T15 (original) seul. GT911 : X10, X10 Express, X12S, T16, T18, TX16S, V16 |
| `stm32h7s78-dk` | **Goodix GT911** (`tp_gt911.cpp`) | Kit de développement ST (non commercial) |
| `pa01` (carte dédiée) | **Aucune puce identifiable** — `set(HARDWARE_TOUCH YES)` et un bus I2C sont bien déclarés (`CMakeLists.txt`, `hw_defs/pa01.json`), et `board.h` déclare les fonctions `touchPanelRead()`/`touchPanelEventOccured()`, **mais aucun fichier pilote tactile (`tp_*.cpp` ou `touch_driver.cpp`) n'existe dans le dossier cible `pa01`, ni n'est référencé dans son `CMakeLists.txt`** ; ces fonctions ne sont implémentées nulle part ailleurs dans ce dépôt pour cette cible | Flysky PA01 |

→ **Le dossier `horus` confirme, à un niveau plus bas, l'anomalie déjà repérée en section 2/5** :
le Jumper T15 original n'est pas seulement le seul appareil 480×320 de ce dossier F4, c'est aussi le
**seul à utiliser une puce tactile différente** (Hynitron CST8xx) de tous ses voisins (Goodix GT911) —
deux indices indépendants et concordants que ce `FLAVOUR` est une exception matérielle réelle, pas
une coïncidence de build.

### 7.2 Gyroscope — puce IMU exacte, par appareil

| Puce(s) IMU (fichiers `drivers/*.cpp` compilés) | Appareils |
|---|---|
| **ICM42607-C (primaire) + SC7U22 (secours)**, détection dynamique à l'exécution (les deux pilotes sont compilés et le firmware sonde l'adresse I2C présente au démarrage) | RadioMaster GX10, GX15, TX15, TX16S MK3 ; HelloRadioSky V15 |
| **ICM42607-C seul**, aucun pilote de secours compilé | iFlight Commando 14 |
| **LSM6DS** (ST Microelectronics) | Flysky ST16, Flysky PA01 |

→ Trois familles de puces IMU strictement différentes cohabitent dans la gamme EdgeTX. Le choix ne
suit ni la marque commerciale à l'identique (ST16 et PA01 sont tous deux Flysky et partagent le
LSM6DS, mais le reste de leurs composants diverge totalement) ni la carte électronique seule (la
Commando 14, sur une carte dédiée `c14` indépendante, utilise la même puce primaire — ICM42607-C —
que la famille `rm-h750`, mais sans le circuit de secours SC7U22).

### 7.3 Audio — puce dédiée vs buzzer générique

| Puce / implémentation | Appareils |
|---|---|
| **TAS2505** (codec audio I2S + ampli casque, Texas Instruments) — `audio_driver.cpp` dédié | RadioMaster GX10, GX15, TX15, TX16S MK3 ; BETAFPV NexRadio 14 ; `STM32H7S78_DK` (kit de dev) |
| **VS1053B** (décodeur MP3 matériel dédié, VLSI Solution) — `vs1053b.cpp`, activé uniquement si `USE_VS1053B ON` | **FrSky Horus X12S uniquement** (`PCB STREQUAL X12S` dans `horus/CMakeLists.txt`) |
| Aucun fichier `audio_driver.cpp` dédié trouvé dans le dossier carte → chemin audio générique (buzzer/PWM piloté par `audio_dac_driver.cpp` commun) | Tous les autres : Jumper T15 H7/T15 Pro/T18 H7/T22 (`jumper-h750`), HelloRadioSky V12/V15 (`helloradio-h750`), Senduwing H17, Flysky ST16/PA01/PL18 (et dérivés), et toute la famille `taranis`/`horus` hors X12S |

→ **La FrSky Horus X12S est, à elle seule, le seul appareil de toute la gamme EdgeTX avec un vrai
décodeur audio matériel dédié** (MP3 hardware), une particularité invisible dans toute analyse par
résolution d'écran ou protocole RF — elle ne ressort qu'en descendant jusqu'au nom de la puce dans
le `CMakeLists.txt`.

### 7.4 Topologie de l'écran — pilote LCD sélectionné par carte

| Carte | Topologie du pilote LCD |
|---|---|
| `rm-h750` | **Un fichier pilote différent par résolution**, choisi à la compilation : `lcd_driver_320.cpp` (GX10, 320×240), `lcd_driver_480.cpp` (GX15/TX15, 480×320), `lcd_driver_800.cpp` (TX16S MK3, 800×480) — la carte "unifiée" ne partage donc pas un seul pilote d'écran, mais un par résolution |
| `jumper-h750` | **Deux fichiers pilotes cohabitent** : `lcd_driver.cpp` générique pour T15 H7/T15 Pro/T22 (tous 480×320), `lcd_driver_480x272.cpp` spécifique pour T18 H7 (480×272) — la ligne de partage suit exactement la résolution, confirmée via `CMakeLists.txt` de chaque cible |
| `helloradio-h750`, `senduwing-h750`, `st16`, `c14`, `pa01`, `pl18` | Un seul `lcd_driver.cpp` générique, paramétré par les champs `display.lcd_w`/`lcd_h` du `hw_defs` propre à chaque appareil |

### 7.5 Adressage bus (I2C) et désignation exacte des puces

Dernier niveau de détail : l'adresse I2C 7 bits exacte de chaque puce (telle qu'écrite dans le code,
`hw_defs/<cible>.json` ou les `#define *_I2C_ADDRESS` des fichiers pilotes) et le bus/les broches
associées.

**Tactile**

| Puce (désignation exacte) | Adresse I2C (7 bits) | Bus / broches (selon `hw_defs`) | Appareils |
|---|---|---|---|
| Goodix **GT911** | `0x14` (`GT911_I2C_ADDR`, `tp_gt911.h`) | GX10/GX15 : `I2C_Bus_2`, INT=`GPIOE.2`, RST=`GPIOJ.13` · TX15/TX16S MK3 : `I2C_Bus_1`, mêmes broches INT/RST · T15H7/T15Pro/T18H7/T22 : `I2C_Bus_2`, INT=`GPIOD.11`, RST=`GPIOJ.1` · ST16 : `I2C_Bus_1`, INT=`GPIOI.11`, RST=`GPIOI.3` (puce différente en réalité, voir CST340 ci-dessous — ST16 n'utilise **pas** GT911) · C14 : `I2C_Bus_1`, INT=`GPIOI.3`, RST=`GPIOI.11`, avec rotation déclarée `gt911_rotation_mode: 180` | GX10, GX15, TX15, TX16S MK3, T15 H7, T15 Pro, T18 H7, T22, Commando 14, kit `stm32h7s78-dk` |
| Hynitron **CST340** | `0x1A` (`TOUCH_CST340_I2C_ADDRESS`) | ST16 : `I2C_Bus_1`, INT=`GPIOI.11`, RST=`GPIOI.3` (pilote dédié `tp_cst340.cpp`) · famille PL18 : même bus/broches que les 3 autres puces candidates ci-dessous (premier essai du sondage) | Flysky ST16 (fixe) ; PL18/PL18EV/PL18U/NV14/NB4+/EL18 (1ᵉʳ candidat sondé) |
| **CHSC5448** | `0x2E` (`TOUCH_CHSC5448_I2C_ADDRESS`) | `I2C_Bus_1`, INT=`GPIOB.9`, RST=`GPIOB.12` (2ᵉ candidat du sondage) | PL18/PL18EV/PL18U/NV14/NB4+/EL18 |
| Hynitron **CST836U** | `0x15` (`TOUCH_CST836U_I2C_ADDRESS`) | HelloRadioSky (`helloradio-h750`) : bus propre à la carte · Jumper T15 original (`horus`, fichier nommé `cst8xx_driver.cpp` mais adresse/protocole CST836U) · famille PL18 (3ᵉ candidat du sondage, mêmes broches que CHSC5448) | HelloRadioSky V15 (V12 n'a pas de tactile) ; Jumper T15 (original) ; PL18/PL18EV/PL18U/NV14/NB4+/EL18 (3ᵉ candidat) |
| FocalTech **FT6236** | `0x38` (`0x70>>1`, `TOUCH_FT6236_I2C_ADDRESS`) | `I2C_Bus_1`, INT=`GPIOB.9`, RST=`GPIOB.12` (repli, si aucune des 3 puces précédentes ne répond) | PL18/PL18EV/PL18U/NV14/NB4+/EL18 (repli uniquement) |
| PA01 | *(aucune adresse ni désignation trouvée — voir section 7.1 : aucun pilote tactile identifié dans le code pour cette cible)* | `touch_i2c_bus: I2C_Bus_1` seul, aucune autre information | Flysky PA01 |

**Gyroscope (IMU)**

| Puce (désignation exacte) | Adresse I2C (7 bits) | Bus / broches (selon `hw_defs`) | Appareils |
|---|---|---|---|
| InvenSense/TDK **ICM42607-C** | Adresse par défaut du pilote : `0x68` (`ICM426xx_I2C_BASE_ADDR`, `icm42607C.h`). **Override explicite à `0x6A` dans `hw_defs`** pour GX10/GX15 (ST16/PA01 déclarent aussi `0x6A` mais compilent un pilote différent, LSM6DS — voir plus bas, nuance non résolue par le code) | GX10/GX15 : `I2C_Bus_1`, INT=`GPIOG.13` · TX15 : `I2C_Bus_1`, même INT, pas d'adresse explicite dans `hw_defs` (donc valeur par défaut du pilote) · TX16S MK3 : `I2C_Bus_2`, même INT · Commando 14 : `I2C_Bus_2`, INT=`GPIOH.4`, pas d'adresse explicite | GX10, GX15, TX15, TX16S MK3 (primaire), Commando 14 (seul, sans secours) |
| **SC7U22** (secours dynamique) | `0x18` (SDO/SA0 à la masse) ou `0x19` (SDO/SA0 flottant/haut) — les deux valeurs sont documentées dans `sc7u22.h`, le code sonde pour déterminer laquelle répond | Même bus/broches que l'ICM42607-C sur le même appareil (bascule logicielle après l'échec de la première adresse) | GX10, GX15, TX15, TX16S MK3, HelloRadioSky V15 (secours uniquement) |
| ST Microelectronics **LSM6DS** | Adresse déclarée dans `hw_defs` : `0x6A` pour ST16 et PA01 (correspond au cas SA0 bas du LSM6DS, cohérent avec le datasheet constructeur `0x6A`/`0x6B`) | ST16 : `I2C_Bus_1` · PA01 : `I2C_Bus_2` ; aucune broche INT déclarée pour ces deux cibles dans `hw_defs` | Flysky ST16, Flysky PA01 |
| ICM42607-C (variante) | `0x69` (override explicite dans `hw_defs`, différent des `0x6A` de GX10/GX15) | `I2C_Bus_1` | HelloRadioSky V15 (primaire) |

→ **L'adresse `0x6A` apparaît dans le `hw_defs` de quatre appareils (GX10, GX15, ST16, PA01), mais
ne désigne pas la même puce physique** : ICM42607-C pour les deux premiers (RadioMaster),
LSM6DS pour les deux derniers (Flysky) — une coïncidence d'adressage entre deux familles de puces
différentes, confirmée en croisant `hw_defs` (bus/adresse) avec `CMakeLists.txt` (quel pilote est
réellement compilé). Le code ne permet pas de dire si une des deux correspondances est documentée
par erreur dans un hw_defs ; elle est rapportée ici telle quelle, sans résolution forcée.

**Audio**

| Puce (désignation exacte) | Adresse I2C (7 bits) | Appareils |
|---|---|---|
| Texas Instruments **TAS2505** | `0x18` (`0x30 >> 1`, code source `rm-h750/audio_driver.cpp`) | GX10, GX15, TX15, TX16S MK3, BETAFPV NexRadio 14, kit `stm32h7s78-dk` |

## 8. Autres éléments révélés par le code (Bluetooth, antenne, mémoire, stockage)

En poursuivant la lecture des `CMakeLists.txt` et des `hal.h` de chaque cible, au-delà des puces
d'interface (section 7), plusieurs faits matériels supplémentaires, purement code-only :

### 8.1 Bluetooth — natif, optionnel, ou en conflit de ressource UART

| Statut Bluetooth | Appareils |
|---|---|
| **Activé en dur** (`set(BLUETOOTH ON)`, pas une option) | FrSky Horus X10 (original), X10 Express, X12S |
| **Option de build à OFF par défaut** (`option(BLUETOOTH ... OFF)`) — le matériel peut le supporter mais ce n'est pas compilé par défaut | Jumper T15 (original), T16, T18, Fatfish F16, HelloRadioSky V16 |
| **Partage le même UART que le port série AUX2** (mutuellement exclusif dans le code : `if(BLUETOOTH) set(AUX2_SERIAL OFF) ...`) | RadioMaster TX16S MK3 (famille `rm-h750`) |
| Aucune mention Bluetooth trouvée dans le `CMakeLists.txt` | Tous les autres appareils, y compris la GX10 |

### 8.2 Sélection d'antenne externe par commutateur matériel

Un seul flag explicite (`EXTERNAL_ANTENNA`), avec un commentaire de code sans ambiguïté sur son
rôle :

- **FrSky Horus X10** (original) : `set(EXTERNAL_ANTENNA ON)`
- **HelloRadioSky V12** : `set(EXTERNAL_ANTENNA ON)` avec le commentaire explicite dans le code :
  *"Handset supports external antenna selection via hardware GPIO switch"*

Aucun autre appareil de toute la gamme (GX10 incluse) ne déclare ce flag — la sélection d'antenne
externe par commutateur matériel (diversité d'antenne gérée côté radio, indépendamment du module RF
lui-même) est donc une particularité rare, limitée à ces deux appareils précis.

### 8.3 Capacité de mémoire flash QSPI — une fracture nette, même entre appareils H7 identiques

Le champ `QSPI_FLASH_SIZE` de `hal.h` (déjà évoqué en section 2 de `GX10-PRESENTATION.md` pour la
GX10 seule) révèle, une fois comparé sur toute la gamme H7, une fracture nette qui ne suit **pas**
la puce CPU :

| Taille QSPI adressable | Appareils (tous STM32H750xB) |
|---|---|
| **16 Mo** (`0x1000000`) | GX10, GX15, TX15, TX16S MK3, T15 H7, T15 Pro, T18 H7, T22, HelloRadioSky V15, Senduwing H17 |
| **8 Mo** (`0x800000`) | Flysky ST16, iFlight Commando 14, Flysky PA01, HelloRadioSky V12 |

→ Deux appareils du même fabricant (HelloRadioSky V12 et V15) utilisent la **même puce STM32H750xB**
mais une fenêtre QSPI deux fois plus petite pour le V12 (8 Mo) que pour le V15 (16 Mo) — confirmé
uniquement par leurs `hal.h` respectifs, invisible dans toute fiche commerciale.

### 8.4 Carte SD double (SDMMC1 + SDMMC2) — réservée à une poignée d'appareils

Le champ `SD2_SDIO`/`SDMMC2` de `hal.h` (déjà détaillé pour la GX10 en section 6.4 de
`GX10-PRESENTATION.md`) n'existe, sur l'ensemble de la gamme, que pour :

**GX10, GX15, TX15, TX16S MK3** (famille `rm-h750`) **et Senduwing H17**.

Tous les autres appareils H7 vérifiés individuellement — T15 H7, T15 Pro, T18 H7, T22 (`jumper-h750`),
ST16, Commando 14, PA01, V12, V15 — n'ont **qu'un seul emplacement SD** (`SDMMC1` seul, aucune trace
de `SDMMC2` dans leur `hal.h`). La carte SD secondaire (avec détection de présence indépendante)
est donc un marqueur matériel du haut de gamme RadioMaster + H17, pas une généralité de la plateforme H7.

### 8.5 Confirmation : aucune puce RF (LR1121, SX128x...) n'apparaît nulle part dans le code EdgeTX

Recherche exhaustive (`grep -r`) de "LR1121", "SX1281", "SX1280" et "GEMINI" dans tout le dépôt
`edgetx` : **aucune occurrence**, y compris pour la GX10, la GX15 ou la GX10 MAX dont les fiches
officielles citent pourtant ces puces. Cela confirme, au niveau du code et non plus seulement de
l'architecture (déjà posé en section 8.3 de `GX10-PRESENTATION.md`), qu'EdgeTX ignore totalement
l'identité de la puce RF embarquée dans le module interne : le firmware ne voit qu'un protocole
(`CROSSFIRE`, `XJT_PXX1`...) via `hal/module_port.cpp`, jamais une référence de composant RF — cette
information (LR1121, SX1281 Gemini, etc.) n'existe que dans le firmware ExpressLRS qui tourne sur
le module lui-même, un projet de code totalement séparé.

## 9. Erreur de code identifiée : le tactile de la PA01 n'est jamais activé à la compilation

En creusant pourquoi la Flysky PA01 est le seul appareil tactile de toute la gamme sans aucun
fichier pilote tactile identifiable (section 7.1), la cause a été trouvée — un vrai bug, pas une
ambiguïté de lecture :

**Le fichier** `radio/src/gui/colorlcd/CMakeLists.txt` **(lignes 5-7)** :

```cmake
if(HARWARE_TOUCH)
  add_definitions(-DHARDWARE_TOUCH)
endif()
```

→ **`HARWARE_TOUCH` est une faute de frappe** (il manque le "D" de "HARDWARE"). CMake ne fait
aucune correspondance approximative : `HARWARE_TOUCH` est une variable qui n'existe nulle part
ailleurs dans le projet (vérifié par recherche exhaustive, une seule occurrence dans tout le
dépôt), donc toujours fausse — cette condition ne s'exécute **jamais**, quel que soit l'appareil.

**Pourquoi ça ne casse rien pour les 10 autres appareils tactiles** : chacun définit la macro
`HARDWARE_TOUCH` **lui-même, directement dans son propre `CMakeLists.txt`**, indépendamment de ce
fichier partagé défaillant — vérifié un par un : GX10, GX15, TX15, TX16S MK3, T15 H7, T15 Pro,
T18 H7, T22, ST16, C14 et PL18 ont chacun leur propre `add_definitions(-DHARDWARE_TOUCH)`.

**La PA01 est le seul appareil tactile qui ne le fait pas** — son `CMakeLists.txt` se contente de
`set(HARDWARE_TOUCH YES)` (une simple variable CMake, pas une macro de compilation) en comptant
implicitement sur le fichier partagé, lequel ne la traduit jamais en `-DHARDWARE_TOUCH` à cause de
la faute de frappe.

**Conséquence directement vérifiable dans le code** : dans `radio/src/gui/colorlcd/LvglWrapper.cpp`,
toute la logique de lecture tactile (`touchDriverRead()`, qui appelle `touchPanelRead()`) est
enfermée dans `#if defined(HARDWARE_TOUCH)`. Pour la PA01, cette macro n'étant jamais définie, **ce
bloc de code est purement et simplement exclu de la compilation** — ce qui explique aussi,
rétroactivement, pourquoi aucun fichier pilote tactile (`tp_*.cpp`) n'est nécessaire ni présent dans
son dossier cible : le code qui l'appellerait n'existe pas dans le binaire final.

→ Dans cette version du dépôt (dossier `edgetx/` du monorepo, ex-submodule, `v3.0.0-rc1`, branche `test`), **le firmware
EdgeTX compilé pour la cible PA01 n'active aucun support tactile**, malgré un écran tactile annoncé
par le fabricant et un bus I2C dédié déclaré dans `hw_defs/pa01.json`. Ce constat est limité à ce
qui est vérifiable dans le code source de ce dépôt à cette version précise ; il ne préjuge pas
d'une éventuelle correction dans une version plus récente d'EdgeTX en amont.

## 10. Sources

- [RadioMaster GX10 Radio Controller](https://radiomasterrc.com/products/gx10-radio-controller) — écran 2,8" IPS 320×240 `[officiel]`
- [RadioMaster TX16S Hall Radio Controller](https://www.radiomasterrc.com/products/tx16s-hall-radio-controller) — écran 4,3" IPS 480×272 `[officiel]`
- [RadioMaster TX16S MK3 — getfpv.com](https://www.getfpv.com/radios/radio-controllers/radiomaster-tx16s-mk3-radio-controller-elrs-dual-band.html) — écran 5" IPS 800×480 `[officiel]`
- [RadioMaster TX15 Radio Controller](https://radiomasterrc.com/products/tx15-radio-controller-elrs-m2) — écran 3,5" IPS 480×320 `[officiel]`
- [RadioMaster GX15 Radio Controller](https://radiomasterrc.com/products/gx15-radio-controller) + [manuel GX15 v1.1](https://www.flyingtech.co.uk/wp-content/uploads/2026/08/GX15_manual_1.1.pdf) — écran 3,5" IPS 480×320 `[officiel]`
- Fiche constructeur Jumper T15 Pro (MCU STM32H750, écran 3,5" 480×320), reprise à l'identique par [racedayquads.com](https://www.racedayquads.com/products/jumper-t15-pro-radio-transmitter-w-hall-gimbals-elrs-2-4ghz) et getfpv.com `[officiel]`
- Fiche constructeur Jumper T15 original (MCU STM32F429IGT6, écran 3,5" 480×320), reprise à l'identique par [getfpv.com](https://www.getfpv.com/jumper-t15-elrs-2-4ghz-radio-transmitter-w-3-5-touchscreen-hall-gimbals.html) `[officiel]`
- [Flysky FS-ST16 — manuals.plus](https://manuals.plus/ae/1005008799379538) — écran 3,5" IPS 320×480 `[officiel]`
- Fiche FlySky ProArt PA01 (écran 2,4" IPS 240×320), reprise à l'identique par [robitronic.com](https://shop.robitronic.com/en/flysky-pa01-proart-fs102) et rcdrone.top `[officiel]`
- Fiche constructeur HelloRadioSky V12 (écran 2,4" TFT couleur), reprise à l'identique par [rcdrone.top](https://rcdrone.top/products/helloradiosky-v12-radio-controller) `[officiel]`
- [Manuel officiel Flysky Nirvana NV14](https://www.waltercedric.com/rchelicopter/nv14/flysky_nirvana_manual.pdf) — "3.5in LCD capacitive color touch screen" `[officiel]`
- [Flysky Noble NB4+ — redrc.net, source flysky-cn.com citée](https://www.redrc.net/?p=218891) — "3.5-inch 320*480 full-dot matrix colour IPS touchscreen" `[officiel]`
- Manuel officiel Flysky Elysium EL18 (cité par [manualshive.com](https://manualshive.com/en/manual/flysky/elysium-el18/2312265?page=7)) — "a 3.5in IPS color touch-screen" `[officiel]`
- [BETAFPV NexRadio 14 — betafpv.com](https://betafpv.com/collections/nexradio/products/nexradio-14-radio-controller) — écran principal 1,3" OLED, écran secondaire 0,77" OLED `[officiel]`
- Manuels officiels FrSky Taranis X9D / X9D Plus (frsky-rc.com, hébergés en PDF) — résolution 212×64 confirmée, **aucune diagonale en pouces publiée**

- `fw.json` (racine du dépôt `edgetx`) — liste des 49 appareils déclarés
- `radio/src/CMakeLists.txt` — routage des 25 codes `PCB` vers leur dossier cible
- `radio/src/targets/gx10/CMakeLists.txt`, `gx15/CMakeLists.txt`, `tx15/CMakeLists.txt`, `tx16smk3/CMakeLists.txt`, `t15pro/CMakeLists.txt`, `t15h7/CMakeLists.txt`, `t18h7/CMakeLists.txt`, `t22/CMakeLists.txt`, `hrs/v12/CMakeLists.txt`, `hrs/v15/CMakeLists.txt`, `h17/CMakeLists.txt`, `st16/CMakeLists.txt`, `c14/CMakeLists.txt`, `pa01/CMakeLists.txt`, `n14/CMakeLists.txt`, `stm32h7s78-dk/CMakeLists.txt`, `horus/CMakeLists.txt`, `taranis/CMakeLists.txt`, `pl18/CMakeLists.txt`
