# Inventaire matériel

> Fiche de suivi du matériel acheté pour le projet PIDouPILOU, fusionné depuis deux commandes
> distinctes et classé par type de pièce plutôt que par commande d'origine. Pas de prix ici —
> uniquement quantités et rôle. Comme pour `FICHES-FORKS/`, cette fiche décrit du matériel, pas du
> code : les croisements avec le code déjà vérifié dans ce dépôt sont signalés quand ils existent.

## 1. Radios (émetteurs, TX)

| Article | Variante | Qté |
|---|---|---|
| Radiomaster GX10 Max ELRS | 868MHz/2,4GHz, Charcoal | 1 |
| Radiomaster T8L ELRS | Bleu | 1 |

**Radio principale confirmée** : GX10 **MAX** (pas la Standard) — `GX10-PRESENTATION.md` a été corrigé
en conséquence (poids 485 g, gimbals AG01 Mini V2 CNC, coloris Gold/Red/Transparent Charcoal). Les
deux éditions partagent le même processeur STM32H750xB, le même écran et le même module ExpressLRS
interne (LR1121) — tout ce qui est `[code]` dans cette fiche reste donc valable.

**Rôle du T8L confirmé** : radio dédiée à mon fils (7 ans), pour trois usages — simulateur FPV,
écolage (vol accompagné), et pilotage du Meteor75 Pro (section 7). L'écolage explique la présence du
**Radiomaster Wireless trainer module – Nano** (section 2) : c'est le module qui relie les deux
radios en liaison élève/instructeur, probablement GX10 MAX = instructeur (coupure de contrôle
possible à tout moment) et T8L = élève.

## 2. Récepteurs, liaison ELRS et outils de flashage

| Article | Variante | Qté |
|---|---|---|
| Radiomaster XR2 Nano 2,4GHz ELRS | — | 1 |
| ExpressLRS Recovery Dongle | — | 1 |
| Radiomaster ELRS USB UART Flasher V2 | — | 1 |
| Radiomaster Wireless trainer module – Nano | — | 1 |
| Radiomaster Pocket Stick Extender Set | — | 1 |

Se recoupe avec `FICHES-FORKS/01-EDGETX.md` et `02-ELRS.md`. Le **Flasher V2** est l'outil pertinent
pour résoudre l'écart de version déjà identifié (module interne en 3.6.3, dépôt `elrs/` en
4.2.0-RC1). Le **Recovery Dongle** sert à récupérer un module ELRS planté après un flash raté.

## 3. Contrôleurs de vol / ESC

| Article | Variante | Qté |
|---|---|---|
| Matrix 1S Brushless Flight Controller | 3IN1 (BMI270) | 1 |

Se recoupe avec `03-BETAFLIGHT.md`, `04-AM32.md`, `05-BLUEJAY.md`. **À vérifier séparément** : quel
firmware ESC tourne réellement dessus (AM32, Bluejay, ou propriétaire BETAFPV) — détermine laquelle
des deux fiches ESC s'applique, et donc lequel des deux formats de télémétrie (EDT bidirectionnel ou
KISS série) est disponible sur ce matériel.

## 4. Moteurs

| Article | Qté |
|---|---|
| RCinpower GTS V3 1003 18000Kv | 5 |

## 5. Hélices

| Article | Variante | Qté |
|---|---|---|
| Gemfan Hurricane 2015-2 | Bleu, 1,5mm, 8 pcs/lot | 1 lot |
| Gemfan 45mm-3 | Gris, 1,5mm, 8 pcs/lot | 1 lot |
| Gemfan 1816-3 | 1,5mm, 8 pcs/lot | 1 lot |
| Gemfan 1811 45mm-3 | 1,5mm, 12 pcs/lot | 1 lot |
| Gemfan 40mm-4 1636 | Bleu, 1,5mm, 8 pcs/lot | 1 lot |
| Gemfan 40mm-4 1609 | Noir, 1,5mm, 8 pcs/lot | 1 lot |

Tailles différentes correspondant chacune à un cadre différent (section 6).

## 6. Cadres / châssis et canopies

| Article | Variante | Qté |
|---|---|---|
| Pavo Femto Brushless Whoop Frame | O4 Air Unit Frame, Transparent Gray | 1 |
| Pavo20 Pro II Brushless Whoop Frame | O4 Air Unit Pro Frame, Transparent Grey | 1 |
| Pavo Pico II Brushless Whoop Frame | Frame, Transparent Gray | 1 |
| Air II Canopy | Transparent Orange | 1 |
| Canopy for O4 Air Unit | Green | 1 |
| Canopy II for O4 Air Unit | Canopy / Blue | 1 |
| Canopy II for O4 Air Unit | Shock-absorbing Balls / Black | 1 |
| Canopy II for O4 Air Unit | DJI O4 Camera Mount / Black | 1 |
| Micro Canopy for HD Camera | White | 1 |
| Shock-absorbing Components for O4 Air Unit | — | 1 |

3 cadres de tailles différentes, pour 3 usages distincts (whoop très léger, whoop « Pro » plus gros,
format intermédiaire) — chacun avec sa propre hélice assortie (section 5) et son propre pack de vis
(section 9).

## 7. Vidéo / FPV — deux écosystèmes distincts à ne pas confondre

| Article | Variante | Qté |
|---|---|---|
| 5.8G VTX Antenna Packet | — | 1 |
| Meteor75 Pro P1 Brushless Whoop Quadcopter | P1 VTX | 1 |
| P1 Air Unit HD VTX | — | 1 |
| VR04 HD FPV Goggles | VR04 HD Pro | 1 |

- **Système analogique générique** : 5.8G VTX Antenna Packet — matériel 5.8GHz analogique classique.
- **Écosystème DJI O4 (propriétaire, non documenté dans ce monorepo)** : P1 Air Unit HD VTX, VR04 HD
  FPV Goggles, et tous les cadres/canopies nommés « O4 Air Unit » en section 6. La vidéo numérique
  DJI O4 est un protocole propriétaire DJI, entièrement séparé du protocole CRSF/ELRS et du menu VTX
  générique documenté dans `edgetx.md` section 4.4 et `FICHES-FORKS/02-ELRS.md` (le « VTX
  Administrator » du menu Lua ELRS pilote un VTX analogique en CRSF, pas le lien vidéo O4 lui-même).
  La radiocommande (canaux/switches) peut toujours passer par ELRS, mais le flux vidéo O4 ne transite
  par aucun code de ce dépôt.
- **Meteor75 Pro P1** : quadricoptère RTF/BNF complet, VTX « P1 » (marque BETAFPV) — non vérifié ici
  s'il s'agit d'analogique ou d'un système propriétaire supplémentaire distinct du DJI O4.

## 8. Alimentation

| Article | Variante | Qté |
|---|---|---|
| HexaCharger 1S Charger | HexaCharger Pro | 1 |
| BetaFPV Lava II 680mAh 1S 95C HV | lot de 4 | 2 lots (8 cellules) |
| Lishen INR18650-30E 3000mAh – 6A | — | 12 |

Les Lava II 1S sont pour les whoops. Les 18650 sont probablement destinées au pack radio/goggles
(GX10, VR04) plutôt qu'aux whoops eux-mêmes.

## 9. Capteurs

| Article | Qté |
|---|---|
| FlyfishRC M10 Mini-GPS | 1 |

Pertinent pour le **retour automatique (GPS Rescue)** et le **geofence** documentés dans
`03-BETAFLIGHT.md` section 4.6 : ces deux fonctionnalités exigent un fix GPS (`minSats`,
`allowArmingWithoutFix`) — ce module est la pièce manquante pour les activer. Compatibilité exacte
avec le firmware Betaflight déjà documenté (protocole GPS, port série requis) **non vérifiée ici**.

## 10. Accessoires mécaniques, éclairage, connectique

| Article | Variante | Qté |
|---|---|---|
| BETAFPV Drone Screw Pack | Air65/Air75/Meteor65 Pro/Meteor75 Pro/Cetus Pro | 1 |
| BETAFPV Drone Screw Pack | Pavo Femto | 1 |
| BETAFPV Drone Screw Pack | Pavo20/Pavo20 Pro | 1 |
| NightFire RGB LED Strip | LED Strip seule (500mm) | 1 |
| NightFire RGB LED Strip | Controller + LED Strip (500mm) | 1 |
| BetaFPV BT2.0 U Kabel | lot de 6 | 1 lot |
| Aluminium-Kühlkörper 20x20x6 | — | 1 |

Les 3 packs de vis correspondent chacun à un cadre distinct de la section 6. La bande LED NightFire
correspond directement à l'accessoire « éclairage » déjà anticipé dans `edgetx.md` section 4.5
(sortie PWM 10kHz ou on/off du récepteur ELRS, ou AUX channel via Betaflight). Le dissipateur
alu est probablement destiné au Matrix FC/ESC ou à un module VTX.

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Quel firmware tourne réellement sur le Matrix 1S 3IN1 (AM32, Bluejay, ou un firmware propriétaire
  BETAFPV) — nécessaire pour savoir laquelle des fiches `04-AM32.md`/`05-BLUEJAY.md` s'applique.
- Si le « P1 VTX » du Meteor75 Pro est un système propriétaire distinct du DJI O4 ou de l'analogique
  générique.
- Sens de la liaison élève/instructeur du module trainer Nano (GX10 MAX → T8L le plus probable, à
  confirmer) et réglages EdgeTX associés (canal de coupure, mixage trainer) — non détaillé ici.
- Compatibilité exacte du M10 Mini-GPS avec le firmware Betaflight déjà documenté — non vérifiée ici.
