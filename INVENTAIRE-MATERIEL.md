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

**Rôle du T8L confirmé** : radio dédiée à trois usages — simulateur FPV, écolage (vol accompagné), et
pilotage du Meteor75 Pro (section 7). L'écolage explique la présence du **Radiomaster Wireless
trainer module – Nano** (section 2) : c'est le module qui relie les deux radios en liaison
élève/instructeur, probablement GX10 MAX = instructeur (coupure de contrôle possible à tout moment)
et T8L = élève.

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

Se recoupe avec `03-BETAFLIGHT.md`, `04-AM32.md`, `05-BLUEJAY.md`.

**Firmware d'origine (confirmé, support.betafpv.com, fiche "Firmware for Matrix 1S Brushless
Flight Controller 3IN1 HD")** :
- FC : `Betaflight_4.5.1_BETAFPVG473` (build Betaflight 4.5.1 personnalisé BETAFPV pour le MCU
  STM32G473) — **version très antérieure** à celle pinnée dans le monorepo (`betaflight/` =
  2026.12.2, cf. `03-BETAFLIGHT.md`).
- ESC : **Bluejay** `A_X_5_96KHz_V0.19.2` — confirme que c'est bien Bluejay (pas AM32, pas un
  firmware propriétaire), mais une version plus ancienne que celle pinnée dans le monorepo
  (`bluejay/` = v0.21.1-RC1, cf. `05-BLUEJAY.md`).
- RX (module ELRS embarqué) : `ELRS 2.4G V3.5.3` — une **troisième version ELRS** distincte de
  celle du module interne GX10 MAX (3.6.3, cf. section 2) et de celles pinnées dans le monorepo
  (`elrs/` = 4.2.0-RC1 sur `test`, 4.1.0 sur `dev`). Trois versions ELRS différentes coexistent
  donc dans l'écosystème matériel/logiciel réel.
- MCU STM32G473CEU6 (168MHz), gyro BMI270 (confirmé : le modèle 3IN1 est passé au BMI270 en
  série à partir du 5 janvier 2026, ce qui correspond à la variante achetée), ESC 12A continu /
  18A crête.

Point résolu : la question "quel firmware tourne réellement dessus" a sa réponse officielle
ci-dessus (Bluejay, pas AM32 ni propriétaire). Reste ouvert : si on reflashe avec les versions
du monorepo (plus récentes) ou si on garde le firmware d'origine BETAFPV, et donc lequel des deux
formats de télémétrie ESC (EDT bidirectionnel via Bluejay, ou KISS série via AM32) serait disponible
en cas de passage à AM32.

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

## 7. Vidéo / FPV — trois écosystèmes distincts à ne pas confondre

| Article | Variante | Qté |
|---|---|---|
| 5.8G VTX Antenna Packet | — | 1 |
| Meteor75 Pro P1 Brushless Whoop Quadcopter | P1 VTX | 1 |
| P1 Air Unit HD VTX | — | 1 |
| VR04 HD FPV Goggles | VR04 HD Pro | 1 |

**Correction (confirmé officiellement, betafpv.com/support.betafpv.com)** : le « P1 » n'est **pas**
du DJI O4. C'est le système vidéo numérique propriétaire de BETAFPV lui-même, nommé **ArtLynk**
(« P1 Air Unit HD VTX »), 1080p@60fps, ~60ms de latence, 200mW, jusqu'à ~400m-5km selon le modèle,
compatible uniquement avec les goggles **VR04 HD Pro** de BETAFPV. Une fiche produit BETAFPV le précise
explicitement : le Meteor75 Pro P1 « n'inclut pas d'Air Unit DJI O4 — le VTX inclus est le BetaFPV
P1 HD VTX ».

- **Système analogique générique** : 5.8G VTX Antenna Packet — matériel 5.8GHz analogique classique.
- **Écosystème ArtLynk / P1 (propriétaire BETAFPV, non documenté dans ce monorepo)** : P1 Air Unit
  HD VTX, Meteor75 Pro P1 (FC Matrix 1S 3IN1 intégré), VR04 HD Pro FPV Goggles. Protocole vidéo
  propriétaire distinct de CRSF/ELRS et du menu VTX générique documenté dans `edgetx.md` section 4.4
  et `FICHES-FORKS/02-ELRS.md` (le « VTX Administrator » du menu Lua ELRS pilote un VTX analogique
  en CRSF, sans rapport avec ArtLynk). La radiocommande (canaux/switches) du Meteor75 Pro P1 passe
  par ELRS 2.4GHz, mais le flux vidéo ArtLynk ne transite par aucun code de ce dépôt.
- **Cadres/canopies « O4 Air Unit » (section 6)** : ce nommage désigne un **format mécanique**
  (dimensions/fixation standardisées par DJI pour son Air Unit O4), pas nécessairement le protocole
  DJI O4 lui-même — ces mêmes supports accueillent aussi bien un véritable DJI O4 Air Unit qu'un P1
  Air Unit BETAFPV (même gabarit). **Non vérifié ici** : lequel des deux modules (DJI O4 réel ou P1
  BETAFPV séparé en section 7) est destiné à être monté dans le Pavo Femto / Pavo20 Pro II.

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

- Sens de la liaison élève/instructeur du module trainer Nano (GX10 MAX → T8L le plus probable, à
  confirmer) et réglages EdgeTX associés (canal de coupure, mixage trainer) — non détaillé ici.
- Compatibilité exacte du M10 Mini-GPS avec le firmware Betaflight déjà documenté — non vérifiée ici.
- Lequel des deux Air Units (DJI O4 réel, ou P1 BETAFPV/ArtLynk acheté séparément en section 7) est
  destiné aux cadres « O4 Air Unit » (Pavo Femto / Pavo20 Pro II) — le format mécanique accepte les
  deux, mais le choix réel n'est pas précisé dans la commande.
- Si on reflashe le Matrix 1S 3IN1 avec les versions Betaflight/Bluejay du monorepo (plus récentes)
  ou si on conserve le firmware d'origine BETAFPV (section 3) — et donc quel format de télémétrie ESC
  (EDT bidirectionnel Bluejay, ou KISS série en cas de passage à AM32) sera réellement disponible.
