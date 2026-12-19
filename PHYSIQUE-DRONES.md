# Physique des drones FPV — fiche technique (sans marketing)

Objectif : comprendre les relations physiques qui gouvernent un quadricoptère, pour pouvoir juger
soi-même si un moteur/hélice/cadre/batterie va ensemble, plutôt que de se fier aux formules
commerciales des fabricants (« boost de poussée de X% », « design révolutionnaire », etc.). Les
chiffres d'illustration viennent du matériel déjà recensé dans `INVENTAIRE-MATERIEL.md`.

## 1. Poussée d'une hélice (théorie de la quantité de mouvement)

Une hélice accélère une colonne d'air vers le bas ; la réaction (3ᵉ loi de Newton) pousse le drone
vers le haut. Pour une hélice de diamètre D tournant à N tours/seconde, la théorie classique du
disque actuateur donne, à forme d'hélice et densité d'air fixées :

- **Poussée T ∝ N² × D⁴**
- **Puissance P ∝ N³ × D⁵**
- **Rendement (poussée/puissance, g/W) ∝ D / N** — c'est-à-dire : à poussée égale, une hélice plus
  grande tournant moins vite consomme moins de puissance qu'une hélice plus petite tournant plus
  vite. C'est la raison physique derrière le choix d'un diamètre d'hélice adapté à l'usage (cadre
  plus grand → hélice plus grande → meilleur rendement en vol stationnaire/longue distance ;
  cadre petit/racer → hélice plus petite → moins de rendement mais moins d'inertie, réponse plus
  rapide).

Conséquence directe : doubler la poussée en augmentant seulement la vitesse de rotation (même
hélice) coûte environ 2,8× plus de puissance (facteur 2^1,5, car P ∝ N³ à T ∝ N² fixé ⇒
P ∝ T^1,5) — alors que passer à une hélice plus grande à vitesse de rotation réduite permet
d'atteindre la même poussée pour moins cher en puissance, au prix d'une inertie plus élevée.

## 2. Moteur brushless : KV, tension, vitesse

Le KV d'un moteur brushless est sa constante de vitesse : **vitesse à vide (tr/min) ≈ KV × tension
appliquée (V)**, en l'absence de charge. En charge (hélice montée), la vitesse réelle est réduite
par la chute de tension due à la résistance interne du moteur et au courant tiré :

**RPM réel ≈ KV × (V_alimentation − I × R_interne)**

où I est le courant consommé et R_interne la résistance du bobinage. Plus le courant tiré est
élevé (hélice lourde, poussée demandée importante), plus la chute de tension est grande, donc plus
le RPM réel s'éloigne du RPM théorique à vide.

Un même RPM cible peut être atteint soit par un moteur **haut KV sous basse tension** (ex. moteur
1S à 18000-22000KV sous ~3,7-4,2V), soit par un moteur **bas KV sous haute tension** (ex. moteur
4S à 1500-2700KV sous ~14,8-16,8V). Le choix du couple (tension pack, KV moteur) est donc lié : on
ne change pas la tension du pack sans reconsidérer le KV du moteur pour rester dans une plage de
RPM/charge raisonnable.

## 3. Couple moteur et taille de stator

Le code de taille d'un moteur brushless (ex. « 1003 », « 1102 », « 1104 ») encode le **diamètre du
stator en mm (2 premiers chiffres) × la hauteur du stator en mm (2 derniers chiffres)** :

- 1003 = stator ⌀10mm × 3mm de haut
- 1102 = stator ⌀11mm × 2mm de haut
- 1104 = stator ⌀11mm × 4mm de haut

Le couple maximal qu'un moteur peut fournir sans saturer magnétiquement ni surchauffer augmente
globalement avec le **volume de cuivre/fer du stator** (diamètre × hauteur). Un stator plus gros
peut entraîner une hélice plus grande/plus lourde sans décrochage de couple ni surchauffe — c'est
pourquoi les cadres à grandes hélices utilisent des moteurs à gros stator, indépendamment du KV.
Le KV, lui, ne dit rien du couple disponible : il ne décrit que le rapport vitesse/tension à vide.

## 4. Puissance électrique, courant, et limite de l'ESC/batterie

Puissance électrique fournie au moteur : **P = U × I** (tension × courant). Pour atteindre une
poussée donnée (section 1), le moteur demande une puissance mécanique minimale ; l'électronique
(ESC, câblage, batterie) doit pouvoir fournir le courant correspondant sans dépasser ses limites :

- **ESC** : courant continu/crête maximal annoncé par le fabricant — dépassé, risque de
  destruction du MOSFET ou déclenchement d'une protection thermique.
- **Batterie** : capacité en Ah × taux de décharge en C = courant maximal théorique
  (ex. une batterie 450mAh annoncée à 75C peut fournir jusqu'à 0,45A × 75 ≈ 33,75A en continu,
  en théorie — la réalité est souvent inférieure selon la qualité des cellules).
- **Chute de tension en charge** : toute batterie a une résistance interne ; plus le courant tiré
  est élevé, plus la tension réelle sous charge chute en dessous de la tension nominale, ce qui
  réduit d'autant la puissance et le RPM réellement disponibles (cf. section 2).

## 5. Rapport poussée/poids et stabilité

Pour qu'un quadricoptère tienne un vol stationnaire, la poussée totale des 4 moteurs doit au moins
égaler le poids total de l'appareil (drone + batterie + accessoires). Un ratio poussée/poids de 1:1
est le strict minimum pour décoller ; en pratique, un ratio nettement supérieur (couramment cité
entre 2:1 et 10:1 selon l'usage — vol cinématique stable à l'extrémité basse, freestyle/racing
agressif à l'extrémité haute) laisse de la marge de manœuvre pour accélérer, corriger l'attitude et
résister au vent, car la poussée disponible au-delà du poids nécessaire au maintien en vol est ce
qui permet l'accélération et les manœuvres.

## 6. Inertie et dynamique de vol

Le moment d'inertie d'une hélice (et plus largement du châssis) croît avec sa masse et le carré de
sa distance à l'axe de rotation. Une hélice plus grande/plus lourde a donc une inertie plus élevée :
elle met plus de temps à accélérer/décélérer en réponse à une commande moteur, ce qui ralentit la
réactivité perçue en vol et influence directement le réglage des gains PID du contrôleur de vol
(gains plus bas et filtrage plus agressif nécessaires pour éviter l'oscillation sur un système à
forte inertie). C'est une des raisons techniques, indépendante de toute hélice ou moteur
spécifique, pour laquelle un cadre plus petit/plus léger est perçu comme plus « nerveux ».

## 7. Application aux moteurs déjà recensés dans l'inventaire

| Moteur | Stator | KV | Tension prévue | Remarque physique |
|---|---|---|---|---|
| RCinpower GTS V3 1003 18000KV | ⌀10×3mm | 18000 | 1S (~3,7-4,2V) | Petit stator + haut KV : conçu pour tourner vite sous faible tension, couple disponible limité par le petit volume de stator — cohérent avec de petites hélices (voir `INVENTAIRE-MATERIEL.md` section 4 pour le détail et l'incompatibilité de tension avec les cadres 2S/3S/4S de la commande). |
| LAVA 1102 14000KV (Pavo Femto / Pico II, stock) | ⌀11×2mm | 14000 | 2S (~7,4-8,4V) | KV plus bas que le 1003 mais stator légèrement plus gros : compromis différent pour une tension double. |
| LAVA 1104 7200KV (Pavo20 Pro II, stock) | ⌀11×4mm | 7200 | 3S/4S (~11,1-16,8V) | KV nettement plus bas : nécessaire pour ne pas atteindre un RPM excessif sous une tension plus élevée (section 2) ; stator plus haut (4mm) : plus de couple disponible pour entraîner une hélice plus grande (2218, section 5). |

Ce tableau illustre concrètement la section 2 : plus la tension du pack augmente (1S → 2S → 3S/4S),
plus le KV du moteur choisi par le fabricant diminue, pour viser une plage de RPM similaire sans
dépasser les limites électriques et mécaniques du système.

## 8. Vérification empirique (datasheets constructeur RCinpower, mesures banc d'essai)

Les fiches techniques officielles du fabricant pour deux moteurs donnent des mesures réelles
(tension, courant, poussée, puissance), ce qui permet de confronter la théorie de la section 1 à
des chiffres mesurés plutôt qu'à des formules seules.

### RCinpower GTS V3 1003-18000KV (datasheet constructeur)

Specs confirmées par cette fiche (corrige/précise `INVENTAIRE-MATERIEL.md` section 4) :
configuration 9N12P, stator ⌀10×3mm, axe 1,5mm, dimension moteur ⌀13,5×9,2mm, poids 3,45g (câble
5cm), **résistance interne 68mΩ** (confirme la valeur de pyrodrone.com citée précédemment ;
contredit la valeur de 162mΩ trouvée sur une autre page getfpv.com du même moteur — écart non
résolu entre deux pages du même revendeur, à ne pas trancher par approximation), 1S uniquement,
courant à vide 1,3A @5V. **Incohérence relevée dans la fiche elle-même, non résolue** : les lignes
« Max Continuous Power(W) 3S : 54 » et « Max Current(3S) : 14,6A » mentionnent du 3S alors que la
ligne « No. of Cells (Lipo) » du même tableau indique 1S — possible réemploi d'un gabarit de fiche
commun à plusieurs moteurs de la gamme, non expliqué par le document lui-même.

**Patron de perçage corrigé** : le schéma coté de cette fiche montre **3 trous M1,4 sur un cercle
⌀6,60mm**, et séparément **2 trous M2** (pas 4). Ceci **corrige** la section 4 de
`INVENTAIRE-MATERIEL.md`, qui supposait par erreur une compatibilité avec le patron 4×M2/⌀9mm du
Pavo20 Pro II : avec seulement 2 trous M2 sur le moteur contre 4 attendus par le cadre, la fixation
aux 4 points prévus par le Pavo20 Pro II n'est **pas assurée** — seul le patron 3×M1,4/⌀6,6mm
(Pavo Femto, Pavo Pico II) correspond avec certitude.

Mesures de poussée/puissance à 3,7V (1S), hélices différentes, à 50% et 100% de commande :

| Hélice | 50% : courant/poussée/puissance/rendement | 100% : courant/poussée/puissance/rendement |
|---|---|---|
| GF1608R×3 | 2,5A / 36g / 9,3W / 3,89 g/W | 8,7A / 87g / 32,2W / 2,70 g/W |
| GF1609R×4 (= « Gemfan 40mm-4 1609 » de la commande) | 2,3A / 41g / 8,5W / 4,82 g/W | 9,7A / 94g / 35,9W / 2,62 g/W |
| GF1635R×3 | 2,3A / 37g / 8,5W / 4,35 g/W | 8,7A / 87g / 32,2W / 2,70 g/W |
| GF1635R×4 (proche de « Gemfan 40mm-4 1636 » de la commande, à 1 chiffre près) | 2,6A / 43g / 9,6W / 4,47 g/W | 9,7A / 95g / 35,9W / 2,65 g/W |
| GF45mm×2 | 2,5A / 40g / 9,3W / 4,32 g/W | 8,9A / 95g / 32,9W / 2,89 g/W |
| GF45mm×3 | 2,9A / 47g / 10,7W / 4,38 g/W | 10,8A / 104g / 40,0W / 2,60 g/W |

Point utile : la référence **« GF1609R×4 » testée par le fabricant correspond exactement** à
l'article « Gemfan 40mm-4 1609 » déjà présent dans la commande (section 5 de l'inventaire) — c'est
donc une combinaison moteur/hélice directement validée par le constructeur, indépendamment de la
question de savoir à quel cadre elle est destinée. Sur toutes les lignes, le rendement (g/W) chute
entre 50% et 100% de commande, confirmant qualitativement la section 1 (efficacité qui diminue avec
le régime).

### RCinpower « Freestyle » 1102-21000KV (datasheet constructeur, moteur distinct de la gamme
« LAVA 1102 14000KV » citée en section 7 — marques/modèles différents, même code de taille
« 1102 » par coïncidence de nomenclature, à ne pas confondre)

Specs : stator ⌀11mm (famille 1102), axe 1,5mm, dimension ⌀13,8×13,6mm, patron de perçage 3×M1,4
sur ⌀6,6mm (compatible Pavo Femto / Pavo Pico II, section 5), câble 28AWG, connecteur JST 1,25 3 broches.

Mesures de charge avec hélice GF1811-3, de 30% à 100% de commande (tension sous charge, courant,
régime, poussée, rendement, puissance d'entrée) :

| Commande | Tension | Courant | Régime (RPM) | Poussée | Rendement | Puissance |
|---|---|---|---|---|---|---|
| 30% | 3,92V | 0,80A | 16 081 | 9,6g | 3,05 g/W | 3,1W |
| 50% | 3,90V | 2,52A | 25 443 | 24,8g | 2,53 g/W | 9,8W |
| 70% | 3,87V | 4,73A | 33 111 | 42,4g | 2,31 g/W | 18,3W |
| 100% | 3,81V | 9,18A | 41 913 | 66,6g | 1,91 g/W | 35,0W |

**Vérification des lois de la section 1 sur mesures réelles** (entre 30% et 100%, régime ×2,61) :
- Poussée : ×6,94, soit poussée ∝ RPM^2,02 — **quasiment identique à la loi théorique T ∝ N²**.
- Puissance : ×11,3, soit puissance ∝ RPM^2,53 — **inférieure à la loi théorique P ∝ N³** ; l'écart
  s'explique par des pertes réelles (rendement du moteur qui varie avec la charge, frottements,
  effets d'échelle sur une hélice de cette taille) non modélisées par la théorie simple du disque
  actuateur.
- La tension sous charge chute légèrement avec le courant tiré (3,92V à 30% → 3,81V à 100%),
  confirmation directe de la chute de tension décrite en section 2 et 4.

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Écart non résolu entre deux valeurs de résistance interne du RCinpower 1003 selon la source
  (68mΩ sur la datasheet constructeur et sur pyrodrone.com, 162mΩ sur une autre page getfpv.com).
- Valeur de résistance interne du moteur « Freestyle » 1102-21000KV et des LAVA 1102/1104 (stock
  Pavo) — non trouvée dans les documents consultés ici.
- Si les 2 trous M2 du RCinpower 1003 peuvent mécaniquement s'aligner avec 2 des 4 trous du patron
  Pavo20 Pro II (fixation partielle à 2 points plutôt que 4) — non vérifié, dépend de l'espacement
  angulaire exact des deux patrons, non comparable à partir des seules fiches consultées.
- Courbes poussée/courant réelles (bancs d'essai) des hélices Gemfan associées à chaque moteur —
  cette fiche donne les lois physiques générales (section 1), pas des mesures chiffrées
  spécifiques aux références exactes commandées.
