# Inventaire matériel

> Fiche de suivi des achats matériel liés au projet PIDouPILOU. Deux commandes distinctes, listées
> telles que reçues, puis classées par fonction. Les prix et totaux ci-dessous sont un simple calcul
> arithmétique sur les montants fournis — pas une vérification de source officielle (contrairement
> au reste de ce dépôt, cette fiche décrit du matériel acheté, pas du code).

## Commande 1 — boutique BETAFPV-style (USD), 22 lignes, total 481,32 $

| Article | Variante | Prix |
|---|---|---|
| 5.8G VTX Antenna Packet | — | 1,00 $ |
| Meteor75 Pro P1 Brushless Whoop Quadcopter | P1 VTX | 129,99 $ |
| ExpressLRS Recovery Dongle | — | 7,99 $ |
| Matrix 1S Brushless Flight Controller (3IN1/4IN1) | 3IN1 (BMI270) | 39,99 $ |
| Shock-absorbing Components for O4 Air Unit | — | 3,99 $ |
| Air II Canopy | Transparent Orange | 2,99 $ |
| Canopy for O4 Air Unit | Green | 5,99 $ |
| Pavo Femto Brushless Whoop Frame | O4 Air Unit Frame / Transparent Gray | 11,99 $ |
| Pavo20 Pro II Brushless Whoop Frame | O4 Air Unit Pro Frame / Transparent Grey | 11,99 $ |
| Pavo Pico II Brushless Whoop Frame | Frame / Transparent Gray | 11,99 $ |
| BETAFPV Drone Screw Pack | Air65/Air75/Meteor65 Pro/Meteor75 Pro/Cetus Pro | 2,50 $ |
| BETAFPV Drone Screw Pack | Pavo Femto | 2,50 $ |
| BETAFPV Drone Screw Pack | Pavo20/Pavo20 Pro | 2,50 $ |
| NightFire RGB LED Strip | LED Strip (500mm) | 2,99 $ |
| NightFire RGB LED Strip | Controller+LED Strip (500mm) | 6,99 $ |
| Micro Canopy for HD Camera | White | 4,99 $ |
| Canopy II for O4 Air Unit | Canopy / Blue | 4,99 $ |
| Canopy II for O4 Air Unit | Shock-absorbing Balls / Black | 1,99 $ |
| P1 Air Unit HD VTX | bundle (37,99 $ − 0,97 $) | 37,02 $ |
| VR04 HD FPV Goggles | VR04 HD Pro, bundle (158,99 $ − 4,03 $) | 154,96 $ |
| Canopy II for O4 Air Unit | DJI O4 Camera Mount / Black | 1,99 $ |
| HexaCharger 1S Charger | HexaCharger Pro | 29,99 $ |

**Total calculé : 481,32 $** (hors frais de port/douane éventuels, non listés dans la commande).

## Commande 2 — boutique de pièces détachées (EUR probable), quantité + statut stock, sans prix fournis

| Article | Variante | Qté | Stock |
|---|---|---|---|
| RCinpower GTS V3 1003 18000Kv | — | 5 | En stock |
| Gemfan Hurricane 2015-2 (1,5 mm, 8 pcs) | Bleu | 1 | En stock |
| Gemfan 45mm-3 (1/1,5mm, 8 pcs) | Gris — 1,5mm | 1 | En stock |
| Gemfan 1816-3 (1,5mm, 8 pcs) | — | 1 | En stock |
| Gemfan 1811 45mm-3 (1,5mm, 12 pcs) | — | 1 | **Rupture de stock** |
| Gemfan 40mm-4 1636 (1,5mm, 8 pcs) | Bleu | 1 | En stock |
| Gemfan 40mm-4 1609 (1/1,5mm, 8 pcs) | Noir — 1,5mm | 1 | En stock |
| BetaFPV Lava II 680mAh 1S 95C HV (4 pcs) | — | 2 | En stock |
| Lishen INR18650-30E 3000mAh – 6A | — | 12 | En stock |
| Radiomaster GX10 Max ELRS 868MHz/2.4GHz | Charcoal | 1 | **Rupture de stock** |
| Radiomaster T8L ELRS | Bleu | 1 | En stock |
| Radiomaster Pocket Stick Extender Set | — | 1 | En stock |
| Radiomaster ELRS USB UART Flasher V2 | — | 1 | En stock |
| Radiomaster Wireless trainer module – Nano | — | 1 | En stock |
| Radiomaster XR2 Nano 2,4GHz ELRS | — | 1 | En stock |
| BetaFPV BT2.0 U Kabel (6 pcs) | — | 1 | En stock |
| Aluminium-Kühlkörper 20x20x6 | — | 1 | En stock |
| FlyfishRC M10 Mini-GPS | — | 1 | En stock |

**Point de vigilance commande 2** : la **GX10 Max** listée ici (868MHz/2,4GHz, double bande) est en
**rupture de stock** — à ne pas confondre avec la GX10 déjà documentée dans `GX10-PRESENTATION.md`
(celle avec le module RF interne ExpressLRS 3.6.3 d'usine). S'il s'agit d'une radio de secours/
complémentaire plutôt que d'un remplacement, il faudra clarifier laquelle sert de radio principale.

## Classement par fonction, avec renvoi vers les fiches déjà vérifiées de ce dépôt

### Radio / liaison ELRS — se recoupe directement avec `FICHES-FORKS/01-EDGETX.md` et `02-ELRS.md`
- Radiomaster GX10 Max ELRS (rupture de stock) et T8L ELRS — radios candidates.
- Radiomaster XR2 Nano 2,4GHz ELRS — récepteur.
- ExpressLRS Recovery Dongle — outil de récupération/reflash d'un module ELRS planté.
- Radiomaster ELRS USB UART Flasher V2 — flasheur externe pour mettre à jour le firmware ELRS (c'est
  l'outil pertinent pour résoudre l'écart de version 3.6.3 → 4.2.0-RC1 déjà identifié dans
  `FICHES-FORKS/02-ELRS.md`, section 1).
- Radiomaster Wireless trainer module – Nano — mode « trainer », hors du périmètre analysé jusqu'ici.
- Radiomaster Pocket Stick Extender Set — accessoire ergonomique pour les sticks de la radio.

### Contrôleur de vol / ESC — se recoupe avec `03-BETAFLIGHT.md`, `04-AM32.md`, `05-BLUEJAY.md`
- Matrix 1S Brushless Flight Controller 3IN1 (BMI270) — contrôleur de vol + ESC intégré 1S. **À
  vérifier séparément** (non fait dans ce document) : quel firmware ESC tourne dessus (AM32 ou
  Bluejay) et lequel des deux formats de télémétrie (EDT ou KISS, voir fiches respectives)
  s'applique à ce matériel précis.
- RCinpower GTS V3 1003 18000Kv — moteurs brushless (×5, dont un de rechange probable).
- Gemfan (Hurricane 2015-2, 45mm-3, 1816-3, 1811 45mm-3, 40mm-4 1636, 40mm-4 1609) — hélices de tailles
  différentes, correspondant chacune à un châssis différent de la commande 1 (Pavo Femto/Pavo20 Pro
  II/Pavo Pico II).
- FlyfishRC M10 Mini-GPS — pertinent pour le **retour automatique (GPS Rescue)** et le **geofence**
  documentés dans `03-BETAFLIGHT.md` section 4.6 : ces deux fonctionnalités exigent un fix GPS
  (`minSats`, `allowArmingWithoutFix`) — ce module est la pièce manquante pour les activer.

### Vidéo / FPV — **deux écosystèmes distincts à ne pas confondre**
- **Système analogique générique** : 5.8G VTX Antenna Packet, Air II Canopy, Micro Canopy for HD
  Camera — matériel 5.8GHz analogique classique.
- **Écosystème DJI O4 (propriétaire, non documenté dans ce monorepo)** : P1 Air Unit HD VTX, VR04 HD
  FPV Goggles, et tous les éléments explicitement nommés « O4 Air Unit » (cadres Pavo Femto/Pavo20 Pro
  II en variante « O4 Air Unit Frame », Canopy/Canopy II for O4 Air Unit, Shock-absorbing Components
  for O4 Air Unit, mont caméra « DJI O4 Camera Mount »). **Point important** : la vidéo numérique DJI
  O4 est un protocole propriétaire DJI, entièrement séparé du protocole CRSF/ELRS et du menu VTX
  générique documenté dans `edgetx.md` section 4.4 et `FICHES-FORKS/02-ELRS.md` (le « VTX
  Administrator » du menu Lua ELRS concerne un VTX analogique piloté en CRSF, pas le lien vidéo
  O4 lui-même). La radiocommande (canaux/switches) peut toujours passer par ELRS comme documenté,
  mais le flux vidéo O4 ne transite par aucun code de ce dépôt.
- Meteor75 Pro P1 Brushless Whoop Quadcopter (P1 VTX) — un quadricoptère RTF/BNF complet, VTX « P1 »
  (marque BETAFPV, non vérifié ici s'il s'agit d'analogique ou d'un système propriétaire
  supplémentaire — à vérifier sur la doc officielle BETAFPV si besoin, car ce dépôt n'a pas cette
  information).

### Alimentation
- HexaCharger 1S Charger (Pro) — chargeur 1S multi-éléments.
- BetaFPV Lava II 680mAh 1S 95C HV (×2 lots de 4 = 8 cellules) — batteries des whoops 1S.
- Lishen INR18650-30E 3000mAh (×12) — cellules 18650, probablement destinées au pack radio/goggles
  (GX10, VR04) plutôt qu'aux whoops eux-mêmes.
- Aluminium-Kühlkörper 20x20x6 — dissipateur thermique (probablement pour le Matrix FC/ESC ou un
  module VTX).

### Mécanique / accessoires
- Pavo Femto / Pavo20 Pro II / Pavo Pico II — 3 cadres de tailles différentes, chacun pour un usage
  distinct (whoop très léger, whoop « Pro » plus gros, format intermédiaire).
- 3 packs de vis BETAFPV, chacun spécifique à un cadre/modèle.
- NightFire RGB LED Strip (×2 : bande seule, et bande+contrôleur) — correspond directement à
  l'accessoire « éclairage » déjà anticipé dans `edgetx.md` section 4.5 (sortie PWM 10kHz ou on/off
  du récepteur ELRS, ou AUX channel via Betaflight).
- BetaFPV BT2.0 U Kabel (×6) — câbles de connectique batterie BT2.0.

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Quel firmware tourne réellement sur le Matrix 1S 3IN1 (AM32, Bluejay, ou un firmware propriétaire
  BETAFPV) — nécessaire pour savoir laquelle des fiches `04-AM32.md`/`05-BLUEJAY.md` s'applique.
- Si le « P1 VTX » du Meteor75 Pro est un système propriétaire distinct du DJI O4 ou de l'analogique
  générique.
- Si la GX10 Max (double bande 868MHz/2,4GHz) remplace la GX10 déjà présentée dans
  `GX10-PRESENTATION.md` ou s'ajoute comme radio secondaire.
- Compatibilité exacte du M10 Mini-GPS avec le firmware Betaflight déjà documenté (protocole GPS
  supporté, port série requis) — non vérifiée ici.
