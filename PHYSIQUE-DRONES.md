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

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Valeurs exactes de résistance interne (R_interne) des moteurs RCinpower 1003 et LAVA 1102/1104 —
  non recherchées ici, nécessaires pour un calcul précis du RPM réel en charge (section 2).
- Courbes poussée/courant réelles (bancs d'essai) des hélices Gemfan associées à chaque moteur —
  cette fiche donne les lois physiques générales (section 1), pas des mesures chiffrées
  spécifiques aux références exactes commandées.
