# Comparatif des appareils EdgeTX déclarés dans le code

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

| PCB (code) | CPU | Carte pilote (`BOARD`) | Écran (`GUI_DIR` / `BITMAPS_DIR`) | Appareils `fw.json` associés (via `FLAVOUR`) |
|---|---|---|---|---|
| **GX10** | STM32H750xB (H7) | `rm-h750` (partagée) | colorlcd / 320×240 | RadioMaster GX10 |
| TX15 | STM32H750xB (H7) | `rm-h750` (partagée) | colorlcd / 480×272 | RadioMaster TX15 |
| GX15 | STM32H750xB (H7) | `rm-h750` (partagée) | colorlcd / 480×272 | RadioMaster GX15 |
| TX16SMK3 | STM32H750xB (H7) | `rm-h750` (partagée) | colorlcd / **800×480** | RadioMaster TX16S MK3 |
| T15H7 | STM32H750xB (H7) | `jumper-h750` (partagée) | colorlcd / 480×272 | Jumper T15 H7 |
| T15PRO | STM32H750xB (H7) | `jumper-h750` (partagée) | colorlcd / 480×272 | Jumper T15 Pro |
| T18H7 | STM32H750xB (H7) | `jumper-h750` (partagée) | colorlcd / 480×272 | Jumper T18 H7 |
| T22 | STM32H750xB (H7) | `jumper-h750` (partagée) | colorlcd / 480×272 | Jumper T22 |
| V12 | STM32H750xB (H7) | `helloradio-h750` (partagée) | colorlcd / 320×240 | HelloRadioSky V12 |
| H17 | STM32H750xB (H7) | `senduwing-h750` (dédiée) | colorlcd / 480×272 | Senduwing H17 |
| ST16 | STM32H750xB (H7) | propre au dossier `st16` | colorlcd / 480×272 | Flysky ST16 |
| C14 | STM32H750xB (H7) | propre au dossier `c14` | colorlcd / 480×272 | iFlight Commando 14 |
| PA01 | STM32H750xB (H7) | propre au dossier `pa01` | colorlcd / **320×240** | Flysky PA01 |
| V15 | STM32H750xB (H7) | propre au dossier `hrs/v15` | colorlcd / 480×272 | HelloRadioSky V15 |
| N14 | STM32H562xx (H5) | `generic_h5` | 128×64 monochrome | BETAFPV NexRadio 14 |
| STM32H7S78_DK | STM32H7S7xx (H7RS) | propre (kit ST officiel) | colorlcd / 800×480 | — (kit de développement ST, pas un produit commercial) |
| X12S / X10 | STM32F429xI (F4) | propre au dossier `horus` | colorlcd / 480×272 | FrSky Horus X10, Horus X10 Express, Horus X12s, Jumper T15 *(ancienne génération)*, Jumper T16, Jumper T18 *(ancienne génération)*, RadioMaster TX16S/TX16S MkII, Fatfish F16, HelloRadioSky V16 |
| PL18 | STM32F429xI (F4) | propre au dossier `pl18` | colorlcd / 480×272 | Flysky PL18, PL18EV, PL18U, Flysky NV14, Flysky NB4+, Flysky EL18 |
| X9E/X9D+/X9D/X7/X9LITE/X9LITES/XLITE/XLITES | STM32F407xE (F2) | propre au dossier `taranis` | **monochrome** 212×64 | FrSky X9E, X9D Plus 2019, Jumper T12 MAX/T14/T20/T20 V2/T-Pro/T-Pro V2/Bumblebee, RadioMaster TX12MK2/MT12/Boxer/**GX12**/Zorro/Pocket, iFlight Commando 8, FrSky QX7 Access, HelloRadioSky V14/V14LCD, et les variantes X7/X9lite/Xlite historiques |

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

## 5. Sources

- `fw.json` (racine du dépôt `edgetx`) — liste des 49 appareils déclarés
- `radio/src/CMakeLists.txt` — routage des 25 codes `PCB` vers leur dossier cible
- `radio/src/targets/gx10/CMakeLists.txt`, `gx15/CMakeLists.txt`, `tx15/CMakeLists.txt`, `tx16smk3/CMakeLists.txt`, `t15pro/CMakeLists.txt`, `t15h7/CMakeLists.txt`, `t18h7/CMakeLists.txt`, `t22/CMakeLists.txt`, `hrs/v12/CMakeLists.txt`, `hrs/v15/CMakeLists.txt`, `h17/CMakeLists.txt`, `st16/CMakeLists.txt`, `c14/CMakeLists.txt`, `pa01/CMakeLists.txt`, `n14/CMakeLists.txt`, `stm32h7s78-dk/CMakeLists.txt`, `horus/CMakeLists.txt`, `taranis/CMakeLists.txt`, `pl18/CMakeLists.txt`
