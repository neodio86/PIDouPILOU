# Inventaire matériel

> Fiche de suivi du matériel acheté pour le projet PIDouPILOU, fusionné depuis deux commandes
> distinctes et classé par type de pièce plutôt que par commande d'origine. Pas de prix ici —
> uniquement quantités et rôle. Comme pour `FICHES-FORKS/`, cette fiche décrit du matériel, pas du
> code : les croisements avec le code déjà vérifié dans ce dépôt sont signalés quand ils existent.
>
> **But du projet** : unifier tout le matériel du parc (radios, récepteurs, FC/ESC) sur les
> versions de firmware suivies dans ce monorepo, plutôt que de garder les firmwares d'origine des
> fabricants — déjà acté pour l'ELRS (tous les modules reflashés en 4.2, section 3) et visé de la
> même façon pour Betaflight/ESC (section 3).
>
> **Convention de présentation des comparatifs** : tout tableau comparatif de cette fiche (et des
> autres fiches du projet) classe par niveaux hiérarchiques **clairement séparés** — un bloc/titre
> par niveau (ex. diamètre d'arbre → diamètre/taille avec compatibilité → sous-tableau pales/pas à
> taille égale), jamais une table plate à colonnes répétées. Voir section 5 ci-dessous (hélices)
> pour le modèle de référence.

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

> D'autres FC et ESC viendront compléter cette section au fil des prochaines commandes — organisée
> par sous-section, un bloc par référence, pour rester extensible sans réécrire l'existant.

| Article | Variante | Qté |
|---|---|---|
| Matrix 1S Brushless Flight Controller | 3IN1 (BMI270) | 1 |

Se recoupe avec `03-BETAFLIGHT.md`, `04-AM32.md`, `05-BLUEJAY.md`.

### Matrix 1S Brushless Flight Controller (3IN1, BMI270)

**Firmware d'origine (confirmé, support.betafpv.com, fiche "Firmware for Matrix 1S Brushless
Flight Controller 3IN1 HD")** :
- FC : `Betaflight_4.5.1_BETAFPVG473` (build Betaflight 4.5.1 personnalisé BETAFPV pour le MCU
  STM32G473) — **version très antérieure** à celle pinnée dans le monorepo (`betaflight/` =
  2026.12.2, cf. `03-BETAFLIGHT.md`).
- ESC : **Bluejay** `A_X_5_96KHz_V0.19.2` — confirme que c'est bien Bluejay (pas AM32, pas un
  firmware propriétaire), mais une version plus ancienne que celle pinnée dans le monorepo
  (`bluejay/` = v0.21.1-RC1, cf. `05-BLUEJAY.md`).
- RX (module ELRS embarqué) : **version d'origine non départagée entre deux pages officielles
  BETAFPV** — `ELRS 2.4G V3.5.3` sur la fiche firmware (support.betafpv.com), `V3.4.3` sur la
  fiche produit officielle (betafpv.com/products/matrix-1s-brushless-flight-controller-hd).
  **Décision prise : tous les modules ELRS de l'écosystème (ce récepteur, le module TX interne de
  la GX10 MAX actuellement en 3.6.3, et celui du T8L) seront reflashés en ELRS 4.2** (version
  pinnée dans le monorepo, `elrs/` branche `test` = 4.2.0-RC1) — donc aucune des versions d'origine
  recensées (3.4.3/3.5.3 sur le Matrix 1S 3IN1, 3.6.3 sur la GX10 MAX) ne sera celle utilisée en
  vol ; l'ensemble de la liaison (TX et RX) sera homogène en 4.2, ce qui règle la question du
  binding inter-versions.
- MCU STM32G473CEU6 (168MHz), gyro BMI270 (confirmé : le modèle 3IN1 est passé au BMI270 en
  série à partir du 5 janvier 2026, ce qui correspond à la variante achetée — fiche produit
  officielle note aussi une variante ICM42688P, désormais en rupture de stock, recommandée par les
  développeurs Betaflight d'après la même fiche, sans donner de raison technique).
- ESC 12A continu / 18A crête, supporte DSHOT300 et DSHOT600, filtrage RPM, PWM 24/48/96kHz.
- BEC : 5V/3A (annoncé tenir au-dessus de 3A jusqu'à 2,85V en entrée).
- Mémoire blackbox embarquée : 16 Mo.
- Trou de fixation du PCB FC : 25,5 × 25,5mm (cohérent avec le « Trou de fixation FC » des cadres
  Pavo Femto/Pico II, section 5, qui utilisent la même cote).
- Poids : 3,8g sans connecteur batterie, 4,8g avec.
- Connecteurs : USB SH1.0-4Pin, port VTX HD numérique SH1.0-6Pin (**propre à la version 3IN1** —
  absent du 4IN1, qui a à la place un OSD analogique AT7456E et des pastilles pour VTX analogique
  externe). Confirme que le port HD de ce FC est bien celui utilisé pour le P1 Air Unit (section 6).
- Visserie fournie : 4 vis autotaraudeuses M1,2×4, 4 vis autotaraudeuses M1,4×5, 4 billes
  antichoc — distinctes des packs de vis achetés séparément en section 5 (pour les cadres, pas
  pour ce FC).

Point résolu : la question "quel firmware tourne réellement dessus" a sa réponse officielle
ci-dessus (Bluejay, pas AM32 ni propriétaire). Ce FC sera reflashé avec les versions du monorepo,
conformément au but du projet (voir l'en-tête de ce document) — détail du choix Bluejay/AM32
restant ouvert dans la liste « à vérifier » en fin de document.

## 4. Moteurs

| Article | Qté |
|---|---|
| RCinpower GTS V3 1003 18000Kv | 5 |

**Specs confirmées (datasheet constructeur RCinpower, cf. `PHYSIQUE-DRONES.md` section 8)** :
configuration 9N12P, stator ⌀10×3mm, axe 1,5mm, dimension moteur ⌀13,5×9,2mm, poids 3,45g,
résistance interne 68mΩ, alimentation **1S uniquement** (3,7-4,2V, 18000KV). Patron de perçage :
**3 trous M1,4 sur un cercle ⌀6,6mm**, et séparément **2 trous M2** (pas 4 — correction par rapport
à une estimation précédente faite sans la datasheet constructeur).

**Compatibilité mécanique avec les cadres (section 5)** :
- Pavo Femto (trou moteur 3×M1,4, ø6,6mm) et Pavo Pico II (idem) : **patron de perçage compatible**
  (3×M1,4/6,6mm correspond exactement).
- Pavo20 Pro II (trou moteur 4×M2, ø9mm) : **non confirmé** — le moteur n'a que 2 trous M2, pas 4 ;
  une fixation aux 4 points prévus par ce cadre n'est pas assurée (détail dans
  `PHYSIQUE-DRONES.md` section 8).
- Meteor75 Pro P1 : trou de fixation moteur **non trouvé** pour ce modèle précis — non vérifiable.

**Mais incompatibilité électrique probable** : ce moteur est annoncé **1S uniquement** par son
propre manuel, alors que les 3 cadres Pavo achetés sont conçus pour des tensions plus élevées —
Pavo Femto et Pavo Pico II sont vendus en version **2S**, et le Pavo20 Pro II en **3S/4S**. Seul
le Meteor75 Pro P1 utilise un FC explicitement **« 1S »** (Matrix 1S 3IN1, section 3), ce qui en
ferait la cible électrique la plus cohérente pour ce moteur — mais ce quad est acheté déjà monté
avec ses propres moteurs (1102, 22000KV, section 5), donc ces 1003 ne remplaceraient ces moteurs
d'origine que si un remontage est prévu. **Non vérifié** : si ces moteurs sont destinés à un
5ᵉ build 1S non documenté dans cette commande, ou à remplacer les moteurs d'un des 4 cadres
existants (auquel cas la tension d'alimentation réelle de ce cadre devrait être revue en
conséquence).

## 5. Cadres, visserie et hélices (regroupés par cadre, vérifié betafpv.com/oscarliang.com)

Specs mécaniques des 3 cadres (dimensions/poids chiffrés, source betafpv.com — pages produit des
cadres eux-mêmes, pas des fiches marketing des quads complets). Les packs de vis et hélices de la
commande sont regroupés ci-dessous par cadre plutôt que par catégorie, avec le niveau de certitude
de chaque rapprochement.

### Classement des hélices — du plus gros au plus petit, hiérarchie à 3 niveaux

Hiérarchie de classement, chaque niveau clairement séparé : **diamètre d'arbre** → **diamètre
d'hélice** (avec compatibilité cadre) → **nombre de pales puis pas, à taille égale**. Specs
officielles Gemfan/BETAFPV ; ratio P/D détaillé en `PHYSIQUE-DRONES.md` section 27.

---

#### ⚙ Diamètre d'arbre : 1,5 mm

Toutes les hélices de la commande, et la seule référence officiellement recommandée mais absente
(Gemfan 2218), partagent cet axe — **un seul groupe de diamètre d'arbre**, aucune rupture de
compatibilité à ce niveau pour l'ensemble de la commande.

---

##### ⌀ 55,9 mm (2,2") — compatible **Pavo20 Pro II** uniquement

> Recommandée officiellement par BETAFPV pour ce cadre, co-développée Gemfan/BETAFPV — **absente
> de la commande**, à acheter séparément avant le premier vol de ce cadre.

| Pales | Pas | P/D | Référence |
|---|---|---|---|
| 3 | 1,8" | ≈0,82 | Gemfan 2218 |

---

##### ⌀ 50,8 mm (2") — compatible **aucun des 4 cadres** de l'inventaire

> Diamètre non attendu par le Pavo Femto (40mm), le Pavo Pico II/Meteor75 Pro P1 (45mm) ni le
> Pavo20 Pro II (55,9mm). Présente dans la commande, usage réel **non confirmé**.

| Pales | Pas | P/D | Référence |
|---|---|---|---|
| 2 | 1,5" | ≈0,75 | Gemfan Hurricane 2015-2 |

---

##### ⌀ 45 mm (1,8") — compatible **Pavo Pico II** et **Meteor75 Pro P1**

> Diamètre partagé par deux cadres différents. Trois références de la commande ont exactement
> cette taille, **toutes à 3 pales** — seul le pas les différencie (sous-classement ci-dessous).

**Sous-classement par pas décroissant (nombre de pales identique : 3) :**

| Pas | P/D | Référence | Compatibilité confirmée |
|---|---|---|---|
| 1,8" | 1,00 | Gemfan 1811-3 | **Meteor75 Pro P1** — confirmée officiellement (fiche BETAFPV), présente |
| 1,6" | ≈0,89 | Gemfan 1816-3 | aucune — diamètre partagé mais pas différent des deux références confirmées |
| 1,5" | ≈0,83 | Gemfan 45mm-3 | **Pavo Pico II** — correspond exactement, présente |

---

##### ⌀ 40,8 mm (1,6") — compatible **Pavo Femto**

> Taille correcte pour ce cadre, mais **aucune des deux références présentes n'est la hélice
> 3 pales recommandée officiellement** (référence catalogue exacte non trouvée) — les deux
> candidates ont **4 pales**.

**Sous-classement par pas décroissant (nombre de pales identique : 4) :**

| Pas | P/D | Référence | Profil |
|---|---|---|---|
| 3,6" | ≈2,25 | Gemfan 1636-4 | pas très agressif → accélération/racing, rendement statique sacrifié |
| 0,9" | ≈0,56 | Gemfan 1609-4 | pas très faible → poussée statique/cinewhoop, peu de vitesse de pointe |

> Même diamètre, P/D qui diffère d'un facteur 4 : ces deux hélices ne sont **pas interchangeables**
> physiquement — profils opposés (racing vs cinewhoop). À vérifier lequel correspond à l'usage
> prévu du Pavo Femto avant montage.

### Pavo Femto Brushless Whoop Frame (Transparent Gray) — 1

| Spec | Valeur |
|---|---|
| Wheelbase | 75 mm |
| Épaisseur plaque carbone | 2 mm |
| Poids cadre | 20,2 g |
| Poids whoop duct | 8,64 g |
| Trou de fixation FC | 25,5 × 25,5 mm |
| Trou de fixation moteur | 3 × M1,4, ø 6,6 mm |
| Espacement de fixation caméra | 14 mm |

- **Pack de vis** : BETAFPV Drone Screw Pack – Pavo Femto (1) — correspondance directe au nom.
- **Hélice officiellement recommandée** : diamètre 40 mm, 3 pales, d'après la fiche produit du
  cadre — référence catalogue exacte **non trouvée** (code produit non donné par la fiche cadre).
  **Deux hélices 40 mm sont dans la commande (Gemfan 1609-4 et 1636-4), mais aucune des deux n'est
  la référence 3 pales recommandée** — ce sont des 4 pales, et leur géométrie propre (pas) diverge
  d'un facteur 4 l'une de l'autre, donc elles ne sont pas interchangeables physiquement malgré le
  même diamètre (profils détaillés dans le tableau récapitulatif ci-dessus et
  `PHYSIQUE-DRONES.md` section 27). À vérifier avant montage laquelle correspond à l'usage prévu.
- **Canopy probable, non confirmé** : « Canopy for O4 Air Unit » (Green) — espacement de fixation
  caméra de ce cadre = 14 mm ; toute caméra (quelle que soit sa marque) dont l'espacement de
  fixation correspond à 14 mm s'y loge mécaniquement. L'intitulé exact de l'article commandé n'est
  pas garanti identique à celui du catalogue.

### Pavo Pico II Brushless Whoop Frame (Transparent Gray) — 1

| Spec | Valeur |
|---|---|
| Wheelbase | 80 mm |
| Épaisseur plaque carbone | 1,5 mm |
| Poids cadre | 19 g |
| Trou de fixation FC | 25,5 × 25,5 mm |
| Trou de fixation moteur | 3 × M1,4, ø 6,6 mm |
| Taille logement batterie | 16 × 12,7 mm |
| Espacement de fixation caméra | 14 mm |

- **Pack de vis : absent de la commande.** Aucun des 3 packs de vis achetés ne nomme le Pico (II) —
  le cadre s'assemble avec seulement 4 vis d'après sa fiche produit, mais ça reste un point ouvert
  à combler avant montage.
- **Hélice** : 45 mm, 3 pales, d'après les pièces recommandées du cadre — **correspond exactement**
  à l'article « Gemfan 45mm-3 » (gris, 1 lot) de la commande (specs et P/D dans le tableau
  récapitulatif ci-dessus) — profil intermédiaire cohérent avec un whoop polyvalent plutôt qu'un
  racer pur.
- **Canopy probable, non confirmé** : espacement de fixation caméra identique (14 mm) à celui du
  Pavo Femto ci-dessus — l'un des « Canopy II for O4 Air Unit » de la commande peut convenir, mais
  impossible de départager lequel des deux cadres à partir du seul nom de l'article.

### Pavo20 Pro II Brushless Whoop Frame (Transparent Grey) — 1

| Spec | Valeur |
|---|---|
| Wheelbase | 93,9 mm |
| Épaisseur plaque supérieure | 2 mm |
| Poids cadre (avec bracket caméra) | 35,7 g |
| Poids whoop duct | 17,8 g |
| Trou de fixation FC | 26 × 26 mm |
| Espacement de fixation caméra | 20 mm |

- **Pack de vis** : BETAFPV Drone Screw Pack – Pavo20/Pavo20 Pro (1) — **non confirmé** que ce pack
  (sans suffixe « II ») couvre bien la révision « Pro II » réellement achetée ; à vérifier.
- **Hélice** : référence constructeur « 2218 », 3 pales, 1,5 mm d'axe, d'après le tableau de
  spécifications du cadre (specs et P/D dans le tableau récapitulatif ci-dessus, co-développée
  Gemfan/BETAFPV pour ce cadre). **Absente de la commande** : aucune des 6 références d'hélices
  achetées ne correspond à ce code. Point à combler avant le premier vol de ce cadre précis.
- **Canopy probable, non confirmé** : espacement de fixation caméra de 20 mm (différent des deux
  cadres ci-dessus, qui sont à 14 mm) — l'un des « Canopy II for O4 Air Unit » restants peut
  convenir, mais là encore sans certitude à partir du seul nom de l'article.

### Meteor75 Pro P1 Brushless Whoop Quadcopter — 1 (quad complet RTF, configuré en P1/ArtLynk, cf. section 6)

Traité ici comme un 4ᵉ cadre pour la cohérence du regroupement vis/hélices, même s'il est acheté
assemblé (FC Matrix 1S 3IN1 déjà intégré, cf. section 3) plutôt que comme pièce détachée.

| Spec | Valeur |
|---|---|
| Wheelbase | 80,8 mm |
| Poids (quad complet) | 37,5 g |
| Moteurs | 1102, 22000 KV |
| Autonomie annoncée | 5 min 30 |

Trou de fixation moteur et espacement de fixation caméra : **non trouvés** dans les fiches
consultées (specs données pour le quad assemblé, pas pour le cadre nu séparément).

- **Pack de vis** : BETAFPV Drone Screw Pack – Air65/Air75/Meteor65 Pro/Meteor75 Pro/Cetus Pro (1) —
  correspondance directe au nom (le Meteor75 Pro y figure explicitement).
- **Hélice confirmée officiellement (betafpv.com)** : « Gemfan 1811 3-Blade Propellers » — la fiche
  produit officielle BETAFPV recommande explicitement cette référence pour le Meteor75 Pro II avec
  les « 1102 Freestyle Motors (2026) » (specs et P/D dans le tableau récapitulatif ci-dessus).
  Correspond à l'article « Gemfan 1811 45mm-3 » (1,5mm, 12 pcs/lot) de la commande. **Donnée
  empirique disponible** : un banc d'essai constructeur mesure cette hélice sur un moteur
  RCinpower « Freestyle » 1102-21000KV (même famille 1102, KV proche du 22000KV du Meteor75 Pro P1,
  mais pas le moteur exact) — régime 41 913 RPM à pleine commande, poussée 66,6g, courant 9,18A
  (cf. `PHYSIQUE-DRONES.md` sections 22 et 28, vitesse en bout de pale ≈ 355 km/h calculée à partir
  de cette mesure).

### Hélices restantes, non rattachées avec certitude à l'un des 4 cadres ci-dessus

**Gemfan Hurricane 2015-2** (1 lot) et **Gemfan 1816-3** (1 lot) — specs et P/D dans le tableau
récapitulatif ci-dessus. Aucune des deux ne correspond au diamètre précisément attendu par l'un des
4 cadres déjà traités, à l'exception du 1816-3 qui partage le diamètre 45mm du Pavo Pico II et du
Meteor75 Pro P1, mais avec un pas différent des deux (géométrie distincte, pas une alternative
équivalente). **Non vérifié** à quel usage précis elles correspondent dans cette commande —
hypothèse non confirmée : hélices de rechange/test plutôt que destinées à un cadre précis.

### Canopies et accessoires de cadre restants (non départagés avec certitude)

| Article | Variante | Qté |
|---|---|---|
| Air II Canopy | Transparent Orange | 1 |
| Canopy II for O4 Air Unit | Canopy / Blue | 1 |
| Canopy II for O4 Air Unit | Shock-absorbing Balls / Black | 1 |
| Canopy II for O4 Air Unit | DJI O4 Camera Mount / Black | 1 |
| Micro Canopy for HD Camera | White | 1 |
| Shock-absorbing Components for O4 Air Unit | — | 1 |

## 6. Vidéo / FPV — trois écosystèmes distincts à ne pas confondre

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
  HD VTX, Meteor75 Pro P1 (FC Matrix 1S 3IN1 intégré, specs mécaniques regroupées en section 5 avec
  les 3 cadres Pavo), VR04 HD Pro FPV Goggles. Protocole vidéo propriétaire distinct de CRSF/ELRS et
  du menu VTX générique documenté dans `edgetx.md` section 4.4 et `FICHES-FORKS/02-ELRS.md` (le
  « VTX Administrator » du menu Lua ELRS pilote un VTX analogique en CRSF, sans rapport avec
  ArtLynk). La radiocommande (canaux/switches) du Meteor75 Pro P1 passe par ELRS 2.4GHz, mais le
  flux vidéo ArtLynk ne transite par aucun code de ce dépôt.
- **Cadres/canopies « O4 Air Unit » (section 5)** : ce nommage désigne un **format mécanique**
  (dimensions/fixation standardisées par DJI pour son Air Unit O4), pas nécessairement le protocole
  DJI O4 lui-même — ces mêmes supports accueillent aussi bien un véritable DJI O4 Air Unit qu'un P1
  Air Unit BETAFPV (même gabarit). **Non vérifié ici** : lequel des deux modules (DJI O4 réel ou P1
  BETAFPV séparé ci-dessus) est destiné à être monté dans le Pavo Femto / Pavo20 Pro II.

## 7. Alimentation

| Article | Variante | Qté |
|---|---|---|
| HexaCharger 1S Charger | HexaCharger Pro | 1 |
| BetaFPV Lava II 680mAh 1S 95C HV | lot de 4 | 2 lots (8 cellules) |
| Lishen INR18650-30E 3000mAh – 6A | — | 12 |

Les Lava II 1S sont pour les whoops. Les 18650 sont probablement destinées au pack radio/goggles
(GX10, VR04) plutôt qu'aux whoops eux-mêmes.

## 8. Capteurs

| Article | Qté |
|---|---|
| FlyfishRC M10 Mini-GPS | 1 |

Pertinent pour le **retour automatique (GPS Rescue)** et le **geofence** documentés dans
`03-BETAFLIGHT.md` section 4.6 : ces deux fonctionnalités exigent un fix GPS (`minSats`,
`allowArmingWithoutFix`) — ce module est la pièce manquante pour les activer. Compatibilité exacte
avec le firmware Betaflight déjà documenté (protocole GPS, port série requis) **non vérifiée ici**.

## 9. Accessoires mécaniques, éclairage, connectique

| Article | Variante | Qté |
|---|---|---|
| NightFire RGB LED Strip | LED Strip seule (500mm) | 1 |
| NightFire RGB LED Strip | Controller + LED Strip (500mm) | 1 |
| BetaFPV BT2.0 U Kabel | lot de 6 | 1 lot |
| Aluminium-Kühlkörper 20x20x6 | — | 1 |

Les 3 packs de vis BETAFPV ont été déplacés et regroupés avec leur cadre respectif en section 5. La
bande LED NightFire correspond directement à l'accessoire « éclairage » déjà anticipé dans
`edgetx.md` section 4.5 (sortie PWM 10kHz ou on/off du récepteur ELRS, ou AUX channel via
Betaflight). Le dissipateur alu est probablement destiné au Matrix FC/ESC ou à un module VTX.

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Sens de la liaison élève/instructeur du module trainer Nano (GX10 MAX → T8L le plus probable, à
  confirmer) et réglages EdgeTX associés (canal de coupure, mixage trainer) — non détaillé ici.
- Compatibilité exacte du M10 Mini-GPS avec le firmware Betaflight déjà documenté — non vérifiée ici.
- Lequel des deux Air Units (DJI O4 réel, ou P1 BETAFPV/ArtLynk acheté séparément en section 6) est
  destiné aux cadres « O4 Air Unit » (Pavo Femto / Pavo20 Pro II) — le format mécanique accepte les
  deux, mais le choix réel n'est pas précisé dans la commande.
- **Confirmé : le but du projet est d'unifier tout le matériel sur les versions suivies dans ce
  monorepo** (comme pour l'ELRS 4.2 ci-dessus), pas de garder les firmwares d'origine des
  fabricants — le Matrix 1S 3IN1 sera donc reflashé en Betaflight (monorepo `betaflight/` =
  2026.12.2) plutôt que de garder `Betaflight_4.5.1_BETAFPVG473`. Reste ouvert : lequel des deux
  firmwares ESC suivis dans le monorepo (Bluejay ou AM32, cf. recommandation en section
  "conseils" — AM32 préféré pour la télémétrie KISS tension/courant) sera effectivement utilisé, ce
  qui détermine le format de télémétrie ESC disponible (EDT bidirectionnel pour Bluejay, série KISS
  pour AM32).
- Hélice exacte « Gemfan 1611 » (Pavo Femto) et « Gemfan 2218 » (Pavo20 Pro II) : officiellement
  recommandées par BETAFPV, specs désormais connues (section 5, `PHYSIQUE-DRONES.md` section 27),
  mais toujours **absentes de la commande** — à acheter séparément avant le premier vol de ces deux
  cadres.
- Pack de vis dédié au Pavo Pico II : absent de la commande (section 5).
- Attribution exacte des 3 canopies « Canopy II for O4 Air Unit » et de la « Canopy for O4 Air
  Unit » (Green) à un cadre précis — seul le rapprochement par génération de bracket (I vs II) a pu
  être fait, pas une correspondance certaine par cadre individuel.
- Trou de fixation moteur / espacement de fixation caméra du Meteor75 Pro P1 — non trouvés dans les
  fiches consultées pour ce modèle précis (section 5) ; **l'hélice, elle, est désormais confirmée
  officiellement** (Gemfan 1811-3, cf. ci-dessus).
- Laquelle des deux hélices 40 mm commandées (Gemfan 1609-4, pas faible/cinewhoop, ou Gemfan
  1636-4, pas agressif/racing — P/D du simple au quadruple, `PHYSIQUE-DRONES.md` section 27) est
  destinée au Pavo Femto, aucune des deux n'étant la référence 3 pales recommandée officiellement.
- Limite constructeur de vitesse en bout de pale (tip speed) pour les hélices Gemfan en
  polycarbonate — non publiée, donc aucune marge de sécurité mécanique calculable
  (`PHYSIQUE-DRONES.md` section 28).
- Destination réelle des 5 moteurs RCinpower GTS V3 1003 18000KV (section 4) : patron de perçage
  confirmé compatible avec Pavo Femto et Pavo Pico II uniquement (3×M1,4/⌀6,6mm), pas confirmé
  avec le Pavo20 Pro II (2 trous M2 sur le moteur contre 4 attendus par le cadre) ; et moteur
  annoncé **1S uniquement** alors que 3 des 4 cadres achetés sont en 2S/3S/4S — à clarifier si un
  5ᵉ build 1S est prévu ou si un des cadres existants sera reconfiguré en 1S.
