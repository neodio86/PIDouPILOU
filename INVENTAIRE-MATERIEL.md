# Inventaire matériel

> Matériel acheté pour PIDouPILOU, fusionné de deux commandes, classé par type de pièce. Pas de
> prix — quantités et rôle seulement. Décrit du matériel, pas du code (croisements signalés quand
> ils existent, comme pour `FICHES-FORKS/`).
>
> **But du projet** : unifier tout le parc (radios, récepteurs, FC/ESC) sur les versions firmware
> suivies dans ce monorepo plutôt que garder le firmware d'origine des fabricants — acté pour
> l'ELRS (tous les modules → 4.2, section 3), visé pour Betaflight/ESC (section 3).
>
> **Convention comparatifs** : niveaux hiérarchiques séparés (bloc/titre par niveau), jamais une
> table plate à colonnes répétées. Modèle de référence : section 5 (hélices).
>
> **Convention de rédaction** : toutes les fiches de ce projet sont synthétiques — faits, specs,
> tableaux ; pas de prose explicative, pas de phrases de liaison narratives. Une information par
> ligne/puce, sourcée, sans blabla.

## 1. Radios (émetteurs, TX)

| Article | Variante | Qté |
|---|---|---|
| Radiomaster GX10 Max ELRS | 868MHz/2,4GHz, Charcoal | 1 |
| Radiomaster T8L ELRS | Bleu | 1 |

Radio principale : GX10 **MAX** (pas Standard) — `GX10-PRESENTATION.md` corrigé (485g, gimbals
AG01 Mini V2 CNC). STM32H750xB + LR1121 identiques sur les deux éditions.

T8L : simu FPV, écolage, pilotage Meteor75 Pro (section 5). Wireless trainer module – Nano
(section 2) relie les deux radios (GX10 MAX = instructeur probable, T8L = élève).

## 2. Récepteurs, liaison ELRS et outils de flashage

| Article | Variante | Qté |
|---|---|---|
| Radiomaster XR2 Nano 2,4GHz ELRS | — | 1 |
| ExpressLRS Recovery Dongle | — | 1 |
| Radiomaster ELRS USB UART Flasher V2 | — | 1 |
| Radiomaster Wireless trainer module – Nano | — | 1 |
| Radiomaster Pocket Stick Extender Set | — | 1 |

Se recoupe avec `FICHES-FORKS/01-EDGETX.md`, `02-ELRS.md`. Flasher V2 : outil pour reflash 3.6.3→4.2
(module interne GX10 MAX). Recovery Dongle : récupération après flash raté.

## 3. Contrôleurs de vol / ESC

> D'autres FC/ESC viendront compléter cette section (sous-section par référence, extensible).

| Article | Variante | Qté |
|---|---|---|
| Matrix 1S Brushless Flight Controller | 3IN1 (BMI270) | 1 |

Se recoupe avec `03-BETAFLIGHT.md`, `04-AM32.md`, `05-BLUEJAY.md`.

### Matrix 1S Brushless Flight Controller (3IN1, BMI270)

**Firmware d'origine** (confirmé, support.betafpv.com) :
- FC `Betaflight_4.5.1_BETAFPVG473` — antérieur au monorepo (`betaflight/` = 2026.12.2).
- ESC **Bluejay** `A_X_5_96KHz_V0.19.2` — antérieur au monorepo (`bluejay/` = v0.21.1-RC1).
- RX ELRS : `V3.5.3` (fiche firmware) vs `V3.4.3` (fiche produit) — écart entre 2 sources
  officielles BETAFPV, non résolu mais **sans objet** : tous les modules ELRS (ce récepteur, GX10
  MAX interne 3.6.3, T8L) seront reflashés en **4.2** (monorepo `elrs/test` = 4.2.0-RC1).

**Specs** : MCU STM32G473CEU6 168MHz, gyro BMI270 (série depuis le 5/01/2026, variante achetée ;
alternative ICM42688P en rupture de stock, recommandée par devs Betaflight sans raison donnée).
ESC 12A continu/18A crête, DSHOT300/600, filtrage RPM, PWM 24/48/96kHz. BEC 5V/3A (>3A jusqu'à
2,85V entrée). Blackbox 16Mo. Fixation PCB 25,5×25,5mm (= Pavo Femto/Pico II, section 5). Poids
3,8g/4,8g (sans/avec connecteur batterie). USB SH1.0-4Pin, VTX HD SH1.0-6Pin (propre au 3IN1 ; le
4IN1 a un OSD analogique AT7456E à la place — port HD = celui utilisé par le P1 Air Unit, section
6). Visserie fournie : 4×M1,2×4, 4×M1,4×5, 4 billes antichoc (distinctes des packs de vis cadre,
section 5).

Firmware réel = Bluejay (pas AM32/propriétaire). Reflash prévu vers les versions monorepo — choix
Bluejay/AM32 encore ouvert (« à vérifier » en fin de document).

## 4. Moteurs

| Article | Qté |
|---|---|
| RCinpower GTS V3 1003 18000Kv | 5 |

**Specs** (datasheet RCinpower, `PHYSIQUE-DRONES.md` section 8) : 9N12P, stator ⌀10×3mm, axe
1,5mm, ⌀13,5×9,2mm, 3,45g, R_interne 68mΩ (datasheet) / 162mΩ (autre source, retenue par
convention). **1S uniquement** (3,7-4,2V). Perçage : 3×M1,4/⌀6,6mm + 2×M2 séparés (pas 4×M2).

**Compatibilité cadres (section 5)** :
- Pavo Femto, Pavo Pico II (3×M1,4/⌀6,6mm) : **compatible**.
- Pavo20 Pro II (4×M2/⌀9mm attendu) : **non confirmé** — moteur n'a que 2 trous M2.
- Meteor75 Pro P1 : perçage **non trouvé**.

**Incompatibilité électrique probable** : moteur 1S, cadres Pavo en 2S (Femto/Pico II) ou 3S/4S
(Pavo20 Pro II). Seul le Meteor75 Pro P1 est 1S (Matrix 1S 3IN1) mais vient déjà monté avec ses
propres moteurs (1102/22000KV, section 5). **Non vérifié** : 5ᵉ build 1S non documenté, ou
remplacement moteur sur un cadre existant (tension à revoir alors).

**Destination probable (estimation, pas une mesure — `PHYSIQUE-DRONES.md` Partie XII, section
34)** : Pavo Pico II (45mm) volerait en 1S avec ces moteurs, mollement (T/W≈2,4 estimé) ; Pavo
Femto (40mm) **non viable en 1S** à cette masse (T/W≈1,6 estimé, insuffisant) ; Pavo20 Pro II hors
sujet (conçu 3S/4S, moteurs 1104 7200KV). Protocole de mesure pour remplacer cette estimation :
peser chaque montage, blackbox stationnaire (courant/tension/RPM DShot bidirectionnel), en déduire
le vrai T/W (`PHYSIQUE-DRONES.md` section 34).

## 5. Cadres, visserie et hélices (regroupés par cadre, vérifié betafpv.com/oscarliang.com)

### Hélices — hiérarchie : diamètre d'arbre → diamètre/compatibilité cadre → pales/pas

Specs officielles Gemfan/BETAFPV, ratio P/D en `PHYSIQUE-DRONES.md` section 27.

**Diamètre d'arbre : 1,5 mm** — toutes les hélices (+ Gemfan 2218, absent) partagent cet axe.

---

**⌀ 55,9 mm (2,2") — Pavo20 Pro II uniquement.** Recommandée officiellement, co-développée
Gemfan/BETAFPV — **absente de la commande**.

| Pales | Pas | P/D | Référence |
|---|---|---|---|
| 3 | 1,8" | ≈0,82 | Gemfan 2218 |

---

**⌀ 50,8 mm (2") — aucun des 4 cadres.** Présente, usage non confirmé.

| Pales | Pas | P/D | Référence |
|---|---|---|---|
| 2 | 1,5" | ≈0,75 | Gemfan Hurricane 2015-2 |

---

**⌀ 45 mm (1,8") — Pavo Pico II et Meteor75 Pro P1.** 3 références, toutes 3 pales :

| Pas | P/D | Référence | Compatibilité confirmée |
|---|---|---|---|
| 1,8" | 1,00 | Gemfan 1811-3 | **Meteor75 Pro P1** — confirmée (fiche BETAFPV), présente |
| 1,6" | ≈0,89 | Gemfan 1816-3 | aucune — pas différent des deux autres |
| 1,5" | ≈0,83 | Gemfan 45mm-3 | **Pavo Pico II** — exact, présente |

---

**⌀ 40,8 mm (1,6") — Pavo Femto.** Taille correcte, mais aucune des 2 références présentes n'est
la réf. 3 pales officielle (non trouvée) — les deux candidates sont à 4 pales :

| Pas | P/D | Référence | Profil |
|---|---|---|---|
| 3,6" | ≈2,25 | Gemfan 1636-4 | accélération/racing |
| 0,9" | ≈0,56 | Gemfan 1609-4 | poussée statique/cinewhoop |

P/D ×4 d'écart → pas interchangeables. À vérifier laquelle correspond à l'usage prévu.

### Pavo Femto Brushless Whoop Frame (Transparent Gray) — 1

| Spec | Valeur |
|---|---|
| Wheelbase | 75 mm |
| Épaisseur plaque carbone | 2 mm |
| Poids cadre / whoop duct | 20,2 g / 8,64 g |
| Trou de fixation FC | 25,5 × 25,5 mm |
| Trou de fixation moteur | 3 × M1,4, ø 6,6 mm |
| Espacement caméra | 14 mm |

Pack de vis : BETAFPV Drone Screw Pack – Pavo Femto (1), correspondance directe. Hélice : voir
tableau 40,8mm ci-dessus. Canopy probable, non confirmé : « Canopy for O4 Air Unit » (Green) —
compatible mécaniquement par l'espacement 14mm, toute marque.

### Pavo Pico II Brushless Whoop Frame (Transparent Gray) — 1

| Spec | Valeur |
|---|---|
| Wheelbase | 80 mm |
| Épaisseur plaque carbone | 1,5 mm |
| Poids cadre | 19 g |
| Trou de fixation FC | 25,5 × 25,5 mm |
| Trou de fixation moteur | 3 × M1,4, ø 6,6 mm |
| Logement batterie | 16 × 12,7 mm |
| Espacement caméra | 14 mm |

Pack de vis **absent de la commande** (cadre s'assemble avec 4 vis selon sa fiche — à combler).
Hélice : Gemfan 45mm-3, exact (tableau 45mm ci-dessus). Canopy probable, non confirmé : un
« Canopy II for O4 Air Unit » (même espacement 14mm que Pavo Femto, non départageable par le nom).

### Pavo20 Pro II Brushless Whoop Frame (Transparent Grey) — 1

| Spec | Valeur |
|---|---|
| Wheelbase | 93,9 mm |
| Épaisseur plaque supérieure | 2 mm |
| Poids cadre (bracket caméra) / whoop duct | 35,7 g / 17,8 g |
| Trou de fixation FC | 26 × 26 mm |
| Espacement caméra | 20 mm |

Pack de vis : BETAFPV Drone Screw Pack – Pavo20/Pavo20 Pro (1) — suffixe « II » non confirmé, à
vérifier. Hélice : Gemfan 2218, **absente de la commande** (tableau 55,9mm ci-dessus). Canopy
probable, non confirmé : un « Canopy II for O4 Air Unit » (espacement 20mm, différent des 14mm
ci-dessus).

### Meteor75 Pro P1 Brushless Whoop Quadcopter — 1 (RTF, P1/ArtLynk, section 6)

Traité comme 4ᵉ cadre pour cohérence vis/hélices (acheté assemblé, FC Matrix 1S 3IN1 intégré).

| Spec | Valeur |
|---|---|
| Wheelbase | 80,8 mm |
| Poids (quad complet) | 37,5 g |
| Moteurs | 1102, 22000 KV |
| Autonomie annoncée | 5 min 30 |

Trou moteur / espacement caméra : **non trouvés** (specs données pour le quad assemblé).

Pack de vis : BETAFPV Drone Screw Pack – Air65/Air75/Meteor65 Pro/Meteor75 Pro/Cetus Pro (1),
correspondance directe. Hélice **confirmée officiellement** (betafpv.com) : Gemfan 1811-3, avec
1102 Freestyle Motors (2026) — article présent (tableau 45mm ci-dessus). Donnée empirique : banc
d'essai RCinpower Freestyle 1102-21000KV (famille proche, pas le moteur exact) + GF1811-3 →
41 913 RPM / 66,6g / 9,18A à 100% (`PHYSIQUE-DRONES.md` sections 22, 28 ; tip speed ≈355 km/h).

### Hélices restantes, non rattachées avec certitude

Gemfan Hurricane 2015-2 et Gemfan 1816-3 (1 lot chacune) — tableaux 50,8mm/45mm ci-dessus. Aucune
ne correspond précisément à un cadre (le 1816-3 partage le ⌀45mm mais pas un pas différent des
deux références confirmées). **Non vérifié** : rechange/test ou destinées à un cadre précis.

### Canopies et accessoires de cadre restants (non départagés avec certitude)

| Article | Variante | Qté |
|---|---|---|
| Air II Canopy | Transparent Orange | 1 |
| Canopy II for O4 Air Unit | Canopy / Blue | 1 |
| Canopy II for O4 Air Unit | Shock-absorbing Balls / Black | 1 |
| Canopy II for O4 Air Unit | DJI O4 Camera Mount / Black | 1 |
| Micro Canopy for HD Camera | White | 1 |
| Shock-absorbing Components for O4 Air Unit | — | 1 |

## 6. Vidéo / FPV — trois écosystèmes distincts

| Article | Variante | Qté |
|---|---|---|
| 5.8G VTX Antenna Packet | — | 1 |
| Meteor75 Pro P1 Brushless Whoop Quadcopter | P1 VTX | 1 |
| P1 Air Unit HD VTX | — | 1 |
| VR04 HD FPV Goggles | VR04 HD Pro | 1 |

**Correction (officiel, betafpv.com/support.betafpv.com)** : « P1 » ≠ DJI O4. Système propriétaire
BETAFPV **ArtLynk** (« P1 Air Unit HD VTX »), 1080p@60fps, ~60ms latence, 200mW FCC/**25mW CE**
(réglementation, `PHYSIQUE-DRONES.md` section 32), ~400m-5km selon modèle, 5V, **5,1-5,9GHz**,
compatible uniquement VR04 HD Pro. Poids **6,5g caméra comprise (+0,44g antenne)**. Citation
BETAFPV : le Meteor75 Pro P1 « n'inclut pas d'Air Unit DJI O4 — le VTX inclus est le BetaFPV P1 HD
VTX ».

- **Analogique générique** : 5.8G VTX Antenna Packet.
- **ArtLynk/P1** (propriétaire, non documenté dans ce monorepo) : P1 Air Unit HD VTX, Meteor75 Pro
  P1 (FC Matrix 1S 3IN1 intégré, specs section 5), VR04 HD Pro. Protocole distinct de CRSF/ELRS et
  du menu VTX générique (`edgetx.md` section 4.4, `FICHES-FORKS/02-ELRS.md` — le « VTX
  Administrator » Lua pilote un VTX analogique CRSF, sans rapport avec ArtLynk). Radiocommande du
  Meteor75 Pro P1 via ELRS 2,4GHz ; vidéo ArtLynk hors de tout code de ce dépôt.
- **Cadres/canopies « O4 Air Unit »** (section 5) : nommage = format mécanique DJI, pas forcément
  le protocole — accueille un vrai DJI O4 ou un P1 BETAFPV (même gabarit). **Non vérifié** : lequel
  est destiné au Pavo Femto / Pavo20 Pro II.

## 7. Alimentation

| Article | Variante | Qté |
|---|---|---|
| HexaCharger 1S Charger | HexaCharger Pro | 1 |
| BetaFPV Lava II 680mAh 1S 95C HV | lot de 4 | 2 lots (8 cellules) |
| Lishen INR18650-30E 3000mAh – 6A | — | 12 |

Lava II 1S : whoops. Specs : LiHV 4,35V max, stockage 3,85V, 2,58Wh, **16,2g, 80×15×6,5mm**, BT2.0.
18650 : probablement pack radio/goggles (GX10, VR04), pas les whoops — GX10 : 2 éléments en série,
7,2V nominal, ≈21,6Wh (seuils EdgeTX par défaut : alerte 7,4V, indicateur 7,0-8,6V,
`radio/edgetx/radio/src/boards/rm-h750/board.h`).

## 8. Capteurs

| Article | Qté |
|---|---|
| FlyfishRC M10 Mini-GPS | 1 |

Pour GPS Rescue + geofence (`03-BETAFLIGHT.md` section 4.6, exige `minSats`/
`allowArmingWithoutFix`). Compatibilité exacte (protocole GPS, port série) **non vérifiée ici**.
M10 Mini **sans boussole** — champ parasite d'un whoop 75-80mm (24-560µT selon régime) dépasse
largement le champ terrestre utile (~21µT horizontaux à Vienne) : boussole peu utile sur ce
gabarit (`PHYSIQUE-DRONES.md` section 30). Bus I2C1 (SCL PA15, SDA PB7) déclaré sur la Matrix 1S
pour magnétomètre/baromètre — accès broches et compilation option boussole **non vérifiés**.
Aucun télémètre ToF/ultrason dans la commande (section 29).

## 9. Accessoires mécaniques, éclairage, connectique

| Article | Variante | Qté |
|---|---|---|
| NightFire RGB LED Strip | LED Strip seule (500mm) | 1 |
| NightFire RGB LED Strip | Controller + LED Strip (500mm) | 1 |
| BetaFPV BT2.0 U Kabel | lot de 6 | 1 lot |
| Aluminium-Kühlkörper 20x20x6 | — | 1 |

Packs de vis BETAFPV déplacés en section 5. LED NightFire = accessoire éclairage anticipé dans
`edgetx.md` section 4.5 (PWM 10kHz, on/off RX, ou AUX Betaflight). Dissipateur alu : probablement
Matrix FC/ESC ou module VTX.

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Sens liaison élève/instructeur trainer Nano (GX10 MAX → T8L probable) + réglages EdgeTX associés.
- Compatibilité exacte M10 Mini-GPS / firmware Betaflight documenté.
- DJI O4 réel ou P1 BETAFPV pour les cadres « O4 Air Unit » (Pavo Femto/Pavo20 Pro II) — format
  mécanique accepte les deux, choix réel non précisé.
- Choix Bluejay vs AM32 pour le Matrix 1S 3IN1 (reflash Betaflight vers monorepo acté) — détermine
  le format de télémétrie ESC (EDT bidirectionnel vs KISS série).
- Hélices « Gemfan 1611 » (Pavo Femto) et « Gemfan 2218 » (Pavo20 Pro II) : specs connues, toujours
  absentes de la commande.
- Pack de vis Pavo Pico II : absent de la commande.
- Attribution exacte des 3 « Canopy II for O4 Air Unit » et de la « Canopy for O4 Air Unit »
  (Green) à un cadre précis — seul le rapprochement I/II fait, pas par cadre individuel.
- Trou moteur / espacement caméra du Meteor75 Pro P1 — non trouvés (hélice, elle, confirmée).
- Laquelle des deux hélices 40mm (1609-4 cinewhoop, 1636-4 racing) est destinée au Pavo Femto.
- Limite tip speed Gemfan — non publiée, pas de marge de sécurité calculable.
- Destination réelle des 5 RCinpower 1003 : perçage compatible Femto/Pico II seulement, pas
  Pavo20 Pro II confirmé ; 1S alors que 3/4 cadres sont 2S/3S/4S — build 1S distinct ou
  reconfiguration d'un cadre existant à clarifier. **Estimation disponible** (non mesurée,
  `PHYSIQUE-DRONES.md` section 34) : Pico II volerait mollement, Femto non viable en 1S.
- Accès broches I2C1 et compilation option boussole sur la Matrix 1S — déclaré dans le code,
  non vérifié en pratique (section 8).
- Pas du Gemfan 1811-3 : 1,8" (fiche officielle BETAFPV/Gemfan) vs 1,1" (convention de nommage
  d'une source tierce, elle-même non confirmée) — écart non résolu, valeur officielle retenue
  (`PHYSIQUE-DRONES.md` reste à vérifier).
