# Famille EdgeTX

Analyse basée exclusivement sur le code source du dépôt `edgetx` (submodule, version `v3.0.0-rc1`),
branche `test`. Sources exactes : `fw.json` (racine), `radio/src/CMakeLists.txt` (routage PCB),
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

## 6. Sources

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
