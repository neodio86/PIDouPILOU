# Physique des drones FPV — précis de physique (sans marketing)

Objectif : comprendre les lois physiques qui gouvernent un quadricoptère FPV — mécanique de
l'hélice, électromagnétisme du moteur, électronique de puissance de l'ESC, propagation
radiofréquence de la liaison de contrôle et du lien vidéo — pour pouvoir juger soi-même si les
pièces vont ensemble, plutôt que de se fier aux formules commerciales des fabricants (« boost de
poussée de X% », « design révolutionnaire », etc.). Les chiffres d'illustration viennent du
matériel déjà recensé dans `INVENTAIRE-MATERIEL.md`, et les protocoles cités (CRSF, ELRS, DShot)
sont ceux déjà documentés dans `edgetx.md` et `FICHES-FORKS/`.

**Convention de calcul** : quand une source donne plusieurs valeurs différentes pour une même
caractéristique (ex. résistance interne), ou qu'une plage de valeurs est possible, tout calcul de
cette fiche utilise systématiquement la **valeur la plus pénalisante pour la marge de sécurité**
(résistance la plus élevée, rendement le plus faible, courant maximal le plus bas, etc.), jamais la
plus favorable — par prudence, pas parce que c'est la valeur jugée la plus probable.

---

# Partie I — Mécanique et aérodynamique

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

## 2. Rapport poussée/poids et stabilité

Pour qu'un quadricoptère tienne un vol stationnaire, la poussée totale des 4 moteurs doit au moins
égaler le poids total de l'appareil (drone + batterie + accessoires). Un ratio poussée/poids de 1:1
est le strict minimum pour décoller ; en pratique, un ratio nettement supérieur (couramment cité
entre 2:1 et 10:1 selon l'usage — vol cinématique stable à l'extrémité basse, freestyle/racing
agressif à l'extrémité haute) laisse de la marge de manœuvre pour accélérer, corriger l'attitude et
résister au vent, car la poussée disponible au-delà du poids nécessaire au maintien en vol est ce
qui permet l'accélération et les manœuvres.

## 3. Inertie et dynamique de vol

Le moment d'inertie d'une hélice (et plus largement du châssis) croît avec sa masse et le carré de
sa distance à l'axe de rotation. Une hélice plus grande/plus lourde a donc une inertie plus élevée :
elle met plus de temps à accélérer/décélérer en réponse à une commande moteur, ce qui ralentit la
réactivité perçue en vol et influence directement le réglage des gains PID du contrôleur de vol
(gains plus bas et filtrage plus agressif nécessaires pour éviter l'oscillation sur un système à
forte inertie). C'est une des raisons techniques, indépendante de toute hélice ou moteur
spécifique, pour laquelle un cadre plus petit/plus léger est perçu comme plus « nerveux ».

---

# Partie II — Moteurs brushless : électromagnétisme

## 4. Principe de fonctionnement

Un moteur brushless FPV est un moteur synchrone à aimants permanents, à rotor externe (« outrunner »)
: le rotor (cloche) porte les aimants permanents et tourne autour d'un stator fixe qui porte les
bobinages de cuivre. Le stator crée un champ magnétique tournant en alimentant ses bobines en
séquence (commutation) ; le rotor, portant des aimants permanents, est entraîné en rotation par ce
champ tournant auquel il reste accroché (fonctionnement synchrone, pas de glissement comme sur un
moteur asynchrone). Le code « 9N12P » (ex. RCinpower GTS V3 1003, cf. section 11) désigne **9
encoches de bobinage (N) et 12 pôles magnétiques (P)** sur le rotor — ce ratio 3:4 (9:12 = 3:4) est
un choix classique pour les moteurs FPV, qui équilibre couple et fluidité de commutation.

La fréquence électrique (fréquence de commutation des bobines) n'est pas la même que la fréquence
de rotation mécanique : **f_électrique = f_mécanique × (nombre de paires de pôles)**. Avec 12 pôles
(6 paires), un rotor qui tourne à 20 000 tr/min (333 Hz mécanique) correspond à une fréquence de
commutation électrique de 333 × 6 ≈ 2000 Hz — une donnée pertinente pour le dimensionnement de
l'ESC qui pilote cette commutation (partie III).

## 5. KV, tension, vitesse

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

## 6. Couple électromagnétique, Kt et back-EMF

Le couple produit par le moteur est proportionnel au courant qui traverse ses bobines :
**T = Kt × I**, où Kt est la constante de couple du moteur. En unités SI (N·m/A et V·s/rad), Kt et
Ke (constante de force contre-électromotrice) sont numériquement égaux : **Kt = Ke = 1/(KV_rad)**,
où KV_rad est le KV exprimé en rad/s/V plutôt qu'en tr/min/V (KV_rad = KV × 2π/60). Un moteur haut
KV a donc un Kt faible : **pour produire un couple donné, il a besoin de plus de courant** qu'un
moteur bas KV — ce qui explique pourquoi les moteurs haut KV (1S, cf. section 11) tirent
proportionnellement plus de courant à poussée égale que des moteurs bas KV (4S), toutes choses
égales par ailleurs.

Le rotor en rotation génère lui-même une tension induite qui s'oppose à la tension d'alimentation
(force contre-électromotrice, « back-EMF ») : **E = Ke × ω** (ω = vitesse angulaire). C'est cette
back-EMF qui limite la vitesse à vide (le moteur accélère jusqu'à ce que E rejoigne la tension
d'alimentation, à vide) et qui permet la **télémétrie de vitesse par mesure du courant/de la
tension aux phases** — principe physique derrière le retour RPM utilisé par DShot bidirectionnel et
la Extended DShot Telemetry (déjà documentés dans `FICHES-FORKS/03-BETAFLIGHT.md`,
`04-AM32.md`, `05-BLUEJAY.md`) : l'ESC mesure les passages à zéro de la back-EMF sur les phases non
alimentées pour déterminer la position/vitesse du rotor (commutation 6-step), et peut en déduire le
RPM réel à renvoyer vers le contrôleur de vol.

## 7. Couple maximal et taille de stator

Le code de taille d'un moteur brushless (ex. « 1003 », « 1102 », « 1104 ») encode le **diamètre du
stator en mm (2 premiers chiffres) × la hauteur du stator en mm (2 derniers chiffres)** :

- 1003 = stator ⌀10mm × 3mm de haut
- 1102 = stator ⌀11mm × 2mm de haut
- 1104 = stator ⌀11mm × 4mm de haut

Le couple maximal qu'un moteur peut fournir sans saturer magnétiquement ni surchauffer augmente
globalement avec le **volume de cuivre/fer du stator** (diamètre × hauteur) : plus de spires
possibles et plus de surface de dissipation thermique. Un stator plus gros peut entraîner une
hélice plus grande/plus lourde sans décrochage de couple ni surchauffe — c'est pourquoi les cadres
à grandes hélices utilisent des moteurs à gros stator, indépendamment du KV. Le KV, lui, ne dit rien
du couple disponible : il ne décrit que le rapport vitesse/tension à vide.

## 8. Pertes dans le moteur

Deux grandes familles de pertes limitent le rendement réel d'un moteur brushless :

- **Pertes cuivre (Joule)** : P_cuivre = I² × R_interne — croissent avec le carré du courant,
  dominantes à fort courant (forte charge/poussée). C'est la perte directement mesurable par la
  résistance interne du moteur (cf. section 22, deux valeurs trouvées pour le RCinpower 1003 —
  68mΩ et 162mΩ selon la source ; **162mΩ retenu pour tout calcul**, par la convention ci-dessus).
- **Pertes fer (hystérésis + courants de Foucault dans le stator)** : croissent avec la fréquence
  électrique (donc avec le RPM, cf. section 4) et sont en partie responsables de l'échauffement du
  stator même à vide ou à faible charge.

Ces pertes se traduisent en chaleur (d'où les relevés de température dans les datasheets
constructeur, section 12) et expliquent pourquoi le rendement (g/W) mesuré chute systématiquement
quand la commande augmente (section 12) : au RPM élevé, les pertes fer et cuivre augmentent plus
vite que la poussée utile.

---

# Partie III — Électronique de puissance : l'ESC

## 9. Commutation et PWM

L'ESC (Electronic Speed Controller) pilote le moteur brushless en alimentant séquentiellement ses
3 phases via un pont de MOSFETs, pour créer le champ tournant décrit en section 4. Deux approches
de commutation existent :

- **Commutation trapézoïdale 6-step** : à chaque instant, 2 phases sont alimentées et la 3ᵉ est
  laissée flottante pour mesurer sa back-EMF (section 6) et détecter le moment de commuter vers
  l'étape suivante — c'est la méthode utilisée par la plupart des firmwares ESC FPV (AM32, Bluejay,
  déjà documentés dans `FICHES-FORKS/`).
- **Commutation sinusoïdale / FOC (Field-Oriented Control)** : alimentation continue des 3 phases
  avec des courants sinusoïdaux déphasés de 120°, pilotée par un capteur de position ou une
  estimation plus fine du rotor — plus silencieuse et plus efficace à bas régime, mais plus
  coûteuse en calcul.

Dans les deux cas, la tension effective appliquée à chaque phase n'est pas continue mais **modulée
en largeur d'impulsion (PWM)** à haute fréquence (típicamente 24-48 kHz pour les ESC FPV) : le
rapport cyclique de la PWM détermine la tension moyenne appliquée au moteur, donc la vitesse visée.

## 10. Pertes de commutation et dissipation thermique

Les MOSFETs de l'ESC dissipent de l'énergie de deux façons :

- **Pertes de conduction** : P = I² × R_DS(on) (résistance du MOSFET à l'état passant) — comme les
  pertes cuivre du moteur, croissent avec le carré du courant.
- **Pertes de commutation** : à chaque bascule ON/OFF du MOSFET, une partie de l'énergie est
  dissipée pendant le court instant de transition (tension et courant non nuls simultanément) ;
  ces pertes sont proportionnelles à la fréquence de commutation PWM — d'où un compromis entre
  fréquence PWM élevée (meilleure résolution de contrôle, moins de bruit audible) et pertes de
  commutation plus importantes.

C'est pourquoi un dissipateur thermique (ex. l'« Aluminium-Kühlkörper 20x20x6 » déjà recensé dans
`INVENTAIRE-MATERIEL.md` section 9) est utile sur un ESC/FC soumis à un courant soutenu élevé : il
augmente la surface d'échange thermique et limite l'élévation de température du MOSFET, qui sinon
voit sa résistance R_DS(on) augmenter avec la température (emballement thermique possible si la
dissipation ne suit pas).

## 11. Limite de courant : ESC et batterie

Puissance électrique fournie au moteur : **P = U × I**. Pour atteindre une poussée donnée (section
1), le moteur demande une puissance mécanique minimale ; l'électronique (ESC, câblage, batterie)
doit pouvoir fournir le courant correspondant sans dépasser ses limites :

- **ESC** : courant continu/crête maximal annoncé par le fabricant — dépassé, risque de
  destruction du MOSFET (claquage ou emballement thermique, section 10) ou déclenchement d'une
  protection logicielle.
- **Batterie** : capacité en Ah × taux de décharge en C annoncé par le fabricant = courant maximal
  théorique le plus optimiste (ex. une batterie 450mAh annoncée à 75C donnerait jusqu'à
  0,45A × 75 ≈ 33,75A en continu). Par la convention de calcul ci-dessus, ce chiffre annoncé ne doit
  **jamais** être pris comme base de dimensionnement : le C réel mesuré est systématiquement
  inférieur au C annoncé (écart non quantifié ici faute de mesure indépendante disponible) — pour
  tout calcul de marge, retenir un courant disponible **inférieur** à ce maximum théorique plutôt
  que de s'en approcher.
- **Chute de tension en charge** : toute batterie a une résistance interne ; plus le courant tiré
  est élevé, plus la tension réelle sous charge chute en dessous de la tension nominale, ce qui
  réduit d'autant la puissance et le RPM réellement disponibles (cf. section 5) — directement
  visible dans les mesures de la section 12 (tension qui chute de 3,92V à 3,81V entre 30% et 100%
  de commande).

---

# Partie IV — Radiofréquence : la liaison de contrôle (ELRS)

## 12. Propagation en espace libre et bilan de liaison

Un signal radio émis isotropiquement perd en puissance avec le carré de la distance parcourue
(étalement géométrique de l'énergie sur une sphère croissante). L'équation de Friis en espace libre
donne la puissance reçue :

**P_reçue (dB) = P_émise (dB) + G_TX (dBi) + G_RX (dBi) − perte de parcours (dB)**

avec **perte de parcours (dB) = 20·log₁₀(d) + 20·log₁₀(f) + 20·log₁₀(4π/c)** (d = distance, f =
fréquence). Deux conséquences directes :

- **À distance égale, une fréquence plus élevée subit plus d'atténuation.** C'est la raison
  physique pour laquelle ELRS propose un mode 900MHz (meilleure portée/pénétration des obstacles,
  débit plus faible) à côté du 2,4GHz (débit plus élevé, latence plus faible, portée en espace
  dégagé un peu moindre à puissance égale) — compromis documenté au niveau protocole dans
  `FICHES-FORKS/02-ELRS.md`, ici justifié par la physique de propagation.
- La liaison fonctionne tant que la puissance reçue reste au-dessus de la **sensibilité du
  récepteur** (seuil en dBm en dessous duquel le bruit thermique noie le signal utile) — la
  **marge de liaison** (différence entre puissance reçue et sensibilité) détermine la portée
  pratique et la robustesse face aux évanouissements (fading) dus aux réflexions/obstacles.

## 13. Modulation à étalement de spectre (LoRa / FSK) et compromis débit/portée

ELRS utilise une modulation à étalement de spectre de type LoRa (et un mode FSK à très haut débit
pour les faibles portées). Le principe physique : plus le signal est étalé sur une bande passante
large pour un débit de symboles donné (facteur d'étalement, « spreading factor »), plus l'énergie
par bit utile est concentrée dans le domaine temporel/fréquentiel, ce qui **abaisse le seuil de
détection (meilleure sensibilité)** au prix d'un débit de données plus faible. C'est un compromis
direct : les modes ELRS à portée maximale (paquets lents, fort étalement) ont un débit de
télémétrie/commande plus faible que les modes « racing » (paquets rapides, faible étalement,
portée réduite) — cohérent avec les différents « packet rates » déjà documentés dans `edgetx.md`
et `FICHES-FORKS/02-ELRS.md`.

## 14. Polarisation et diversité d'antennes

Une antenne émet/reçoit préférentiellement une polarisation donnée (linéaire verticale/horizontale,
ou circulaire). Un désalignement de polarisation entre antenne TX et RX introduit une perte
supplémentaire (jusqu'à une perte quasi totale pour un désalignement de 90° entre deux antennes
linéaires). Les systèmes avec **diversité d'antennes** (plusieurs antennes RX, commutées ou
combinées électroniquement) exploitent le fait que les évanouissements par trajets multiples
affectent différemment deux antennes séparées spatialement : si une antenne est dans un creux de
fading, l'autre a statistiquement de bonnes chances de ne pas l'être, ce qui améliore la robustesse
du lien sans changer la puissance d'émission.

---

# Partie V — Radiofréquence : le lien vidéo (VTX)

## 15. Propagation identique, bande différente

La transmission vidéo (analogique 5,8GHz ou numérique propriétaire, cf. `INVENTAIRE-MATERIEL.md`
section 6 pour la distinction entre l'analogique générique, le DJI O4 et le P1/ArtLynk BETAFPV)
obéit à la même équation de Friis que la liaison de contrôle (section 12). À 5,8GHz, la fréquence
plus élevée qu'en 2,4GHz ELRS implique, à puissance et gain d'antenne égaux, une perte de parcours
plus importante à distance égale — compensée en pratique par une puissance d'émission plus élevée
et/ou des antennes à gain plus élevé côté sol.

## 16. Polarisation circulaire et trajets multiples

Les antennes vidéo FPV sont très majoritairement à **polarisation circulaire** (RHCP ou LHCP, sens
horaire/antihoraire), plutôt que linéaire. Une onde réfléchie sur un obstacle (sol, végétation,
structure) inverse généralement son sens de polarisation circulaire ; en recevant uniquement la
polarisation d'origine (même sens que l'émission), le récepteur **rejette naturellement une partie
des réflexions parasites (trajets multiples)**, ce qui réduit le bruit/fantômes dans l'image en vol
rapproché d'obstacles — c'est une propriété physique de la polarisation circulaire, indépendante de
toute marque ou système (analogique comme numérique).

## 17. Bande passante du signal et latence

- **Analogique (NTSC/PAL)** : le signal vidéo occupe une bande d'environ 6 MHz autour de la
  fréquence porteuse ; la démodulation est quasi instantanée (pas de compression ni de mise en
  mémoire tampon), d'où la latence très faible (de l'ordre de la milliseconde) typique de
  l'analogique.
- **Numérique compressé (DJI O4, P1/ArtLynk, etc.)** : la vidéo est encodée (compression type
  H.264/H.265), transmise en paquets puis décodée côté récepteur. Chaque étape (encodage,
  transmission par paquets avec éventuelle retransmission, décodage, mise en mémoire tampon pour
  lisser les erreurs) ajoute un délai de traitement — c'est la cause physique de la latence plus
  élevée mais non nulle du numérique (de l'ordre de la dizaine de ms, cf. les ~60ms annoncés pour
  le P1/ArtLynk dans `INVENTAIRE-MATERIEL.md` section 6), en échange d'un débit utile plus élevé
  (meilleure résolution/fluidité) pour une largeur de bande RF donnée, grâce à la compression.

## 18. Puissance d'émission et échauffement

Comme pour l'ESC (section 10), un émetteur RF dissipe une partie de sa puissance consommée en
chaleur plutôt qu'en énergie rayonnée utile (rendement d'amplification toujours < 100%) — plus la
puissance d'émission annoncée est élevée (ex. 200mW cité pour le P1 Air Unit), plus la dissipation
thermique du module VTX doit être prise en compte dans l'installation (ventilation, canopy ajourée).

---

# Partie VI — Énergie : la batterie LiPo

## 19. Tension, capacité, taux de décharge

Une cellule LiPo a une tension nominale d'environ 3,7V (pleine charge 4,2V, décharge minimale
sécuritaire autour de 3,0-3,2V selon les constructeurs). Le nombre de cellules en série (1S, 2S,
3S, 4S...) multiplie cette tension (ex. 4S ≈ 14,8V nominal). La capacité (mAh/Ah) multipliée par le
taux de décharge annoncé (C) donne le courant maximal théorique que la batterie peut fournir en
continu (cf. section 11) — un nombre optimiste par rapport à la réalité, car le taux C annoncé par
les fabricants est rarement mesuré de façon strictement normalisée (point déjà signalé comme non
vérifiable sans mesure indépendante).

## 20. Résistance interne et chute de tension

Comme le moteur (section 5) et l'ESC (section 11), la batterie a une résistance interne qui
provoque une chute de tension proportionnelle au courant tiré. Cette résistance interne **augmente
avec le vieillissement de la batterie** (nombre de cycles de charge/décharge, dommages internes),
ce qui explique qu'une batterie usagée, même annoncée à capacité nominale identique, délivre moins
de puissance crête et chauffe davantage à courant égal qu'une batterie neuve.

---

# Partie VII — Application aux composants déjà recensés et vérification empirique

## 21. Moteurs déjà recensés dans l'inventaire

| Moteur | Stator | KV | Tension prévue | Remarque physique |
|---|---|---|---|---|
| RCinpower GTS V3 1003 18000KV | ⌀10×3mm | 18000 | 1S (~3,7-4,2V) | Petit stator + haut KV : Kt faible (section 6), donc plus de courant nécessaire à couple égal ; couple maximal limité par le petit volume de stator — cohérent avec de petites hélices (voir `INVENTAIRE-MATERIEL.md` section 4 pour le détail et l'incompatibilité de tension avec les cadres 2S/3S/4S de la commande). |
| LAVA 1102 14000KV (Pavo Femto / Pico II, stock) | ⌀11×2mm | 14000 | 2S (~7,4-8,4V) | KV plus bas que le 1003 mais stator légèrement plus gros : compromis différent pour une tension double. |
| LAVA 1104 7200KV (Pavo20 Pro II, stock) | ⌀11×4mm | 7200 | 3S/4S (~11,1-16,8V) | KV nettement plus bas : nécessaire pour ne pas atteindre un RPM excessif sous une tension plus élevée (section 5) ; stator plus haut (4mm) : plus de couple disponible pour entraîner une hélice plus grande (2218, `INVENTAIRE-MATERIEL.md` section 5). |

Ce tableau illustre concrètement la section 5 : plus la tension du pack augmente (1S → 2S → 3S/4S),
plus le KV du moteur choisi par le fabricant diminue, pour viser une plage de RPM similaire sans
dépasser les limites électriques et mécaniques du système.

## 22. Vérification empirique (datasheets constructeur RCinpower, mesures banc d'essai)

Les fiches techniques officielles du fabricant pour deux moteurs donnent des mesures réelles
(tension, courant, poussée, puissance), ce qui permet de confronter la théorie des sections 1-8 à
des chiffres mesurés plutôt qu'à des formules seules.

### RCinpower GTS V3 1003-18000KV (datasheet constructeur)

Specs confirmées par cette fiche (corrige/précise `INVENTAIRE-MATERIEL.md` section 4) :
configuration 9N12P (section 4), stator ⌀10×3mm, axe 1,5mm, dimension moteur ⌀13,5×9,2mm, poids
3,45g (câble 5cm), résistance interne **68mΩ sur cette datasheet et sur pyrodrone.com, mais
162mΩ sur une autre page getfpv.com du même moteur** — écart non résolu entre deux sources ; par la
convention de calcul ci-dessus, **162mΩ (la valeur la plus pénalisante) est retenue pour tout calcul
de chute de tension/RPM réel** dans cette fiche. 1S uniquement, courant à vide 1,3A @5V. **Point corrigé** : « Max Continuous Power(W) 3S : 54 » et
« Max Current(3S) : 14,6A » ne désignent pas une batterie 3S — ce « 3S » est une durée, **3
secondes** (abréviation cohérente avec la colonne « Temperature (in full throttle load 3's) » de la
même fiche, qui utilise explicitement cette notation pour une charge de 3 secondes). Ce sont donc
des valeurs de **courant/puissance en régime de charge courte (3s), pas des specs liées à une
tension 3S** — cohérent avec le moteur annoncé 1S uniquement, sans incohérence réelle dans la
fiche.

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
l'article « Gemfan 40mm-4 1609 » déjà présent dans la commande (`INVENTAIRE-MATERIEL.md` section 5)
— c'est donc une combinaison moteur/hélice directement validée par le constructeur, indépendamment
de la question de savoir à quel cadre elle est destinée. Sur toutes les lignes, le rendement (g/W)
chute entre 50% et 100% de commande, confirmant qualitativement la section 8 (pertes croissantes
avec le régime).

### RCinpower « Freestyle » 1102-21000KV (datasheet constructeur, moteur distinct de la gamme
« LAVA 1102 14000KV » citée en section 21 — marques/modèles différents, même code de taille
« 1102 » par coïncidence de nomenclature, à ne pas confondre)

Specs : stator ⌀11mm (famille 1102), axe 1,5mm, dimension ⌀13,8×13,6mm, patron de perçage 3×M1,4
sur ⌀6,6mm (compatible Pavo Femto / Pavo Pico II, `INVENTAIRE-MATERIEL.md` section 5), câble 28AWG,
connecteur JST 1,25 3 broches.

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
  s'explique par des pertes réelles (rendement du moteur qui varie avec la charge, section 8 ;
  frottements ; effets d'échelle sur une hélice de cette taille) non modélisées par la théorie
  simple du disque actuateur.
- La tension sous charge chute légèrement avec le courant tiré (3,92V à 30% → 3,81V à 100%),
  confirmation directe de la chute de tension décrite en section 5 et 11.

---

# Partie VIII — Confirmation dans le code firmware (Betaflight mainline du monorepo)

Les contraintes physiques décrites plus haut (sections 6, 9) ne sont pas que théoriques : le code
du firmware Betaflight (`betaflight/src/main/`, déjà présent dans ce monorepo) encode directement
des limites de timing physiques et des valeurs par défaut qui reflètent des compromis réels.
**Limite honnête avant de commencer** : ce qui suit vient du Betaflight **mainline** actuellement
pinné dans le monorepo, pas du firmware vendeur exact `Betaflight_4.5.1_BETAFPVG473` qui tourne
réellement sur le Matrix 1S 3IN1 acheté (absent de ce dépôt, cf. `INVENTAIRE-MATERIEL.md`
section 3) — seule la contrainte du capteur gyroscopique BMI270 (section 24) est spécifique au
matériel effectivement possédé ; le reste est un défaut Betaflight générique, qui peut différer
dans la version vendeur réelle.

## 23. Limite de timing moteur par protocole (contrainte physique mesurée dans le code)

`betaflight/src/main/config/config.c:688-709` définit, pour chaque protocole moteur, un intervalle
minimal physique entre deux commandes (`motorUpdateRestriction`, en secondes) — c'est-à-dire la
période de commutation la plus rapide que le protocole permet physiquement (section 9) :

| Protocole | Restriction (code) | Fréquence max correspondante |
|---|---|---|
| PWM analogique | `1/BRUSHLESS_MOTORS_PWM_RATE` (`pg/motor.h:37` : 480) | 480 Hz |
| Oneshot125 | 0,0005 s | 2 000 Hz |
| Oneshot42 | 0,0001 s | 10 000 Hz |
| DSHOT150 | 0,000250 s | 4 000 Hz |
| DSHOT300 | 0,0001 s | 10 000 Hz |
| DSHOT600 et autres (valeur par défaut du switch) | 0,00003125 s | 32 000 Hz |

Point physique concret, confirmé par le code (`config.c:721-723`) : quand la télémétrie DSHOT
bidirectionnelle est active, **cette restriction est doublée** (`motorUpdateRestriction *= 2`) — le
temps nécessaire pour que l'ESC mesure et renvoie le retour de back-EMF (section 6) réduit
physiquement de moitié le débit de commande maximal disponible. C'est une confirmation directe,
chiffrée, du compromis qualitatif décrit en section 6 (la télémétrie a un coût en bande passante).

De même, `config.c:670-686` force le protocole DSHOT300 à la place de DSHOT600 sur les MCU F4, F7
et G4 dès que la télémétrie bidirectionnelle est active — contrainte de capacité de décodage propre
à ces familles de microcontrôleurs, confirmant que la décision n'est pas arbitraire mais liée au
temps de traitement physiquement disponible sur ce matériel.

## 24. Fréquence d'échantillonnage du gyroscope BMI270 et boucle PID

Le gyroscope **BMI270** (celui effectivement monté sur le Matrix 1S 3IN1 acheté, confirmé dans
`INVENTAIRE-MATERIEL.md` section 3) est configuré en dur dans son driver à une fréquence
d'échantillonnage fixe de **3200 Hz** : `drivers/accgyro/accgyro_spi_bmi270.c:133`
(`BMI270_VAL_GYRO_CONF_ODR3200`), appliquée à l'initialisation du capteur (`accgyro_spi_bmi270.c:266`).

Par défaut, `flight/pid.c:94` fixe `DEFAULT_PID_PROCESS_DENOM = 1` : la boucle PID tourne à la même
fréquence que l'échantillonnage gyroscopique, soit **3200 Hz, période de boucle 312,5µs**. En
confrontant ce chiffre à la table de la section 23 : à 312,5µs de période de boucle, **tous les
protocoles moteur de la table (même avec la restriction doublée par la télémétrie) restent
compatibles sans avoir besoin d'augmenter `pid_process_denom`** (le plus restrictif, DSHOT150 à
250µs, reste inférieur à 312,5µs) — le code calcule et applique cette vérification automatiquement
(`config.c:711-733`, déjà cité en section 9).

## 25. Fréquences de coupure des filtres par défaut

Les filtres passe-bas par défaut du firmware ne sont pas des choix arbitraires : ils reflètent un
compromis entre laisser passer les fréquences de commande utiles (mouvements du pilote, de l'ordre
de quelques Hz à quelques dizaines de Hz) et couper le bruit mécanique haute fréquence (vibrations
moteur, résonances de cadre) :

- Gyroscope : LPF1 dynamique **250-500 Hz** (`sensors/gyro.h:43-44`,
  `GYRO_LPF1_DYN_MIN_HZ_DEFAULT`/`_MAX_HZ_DEFAULT`), LPF2 statique **500 Hz**
  (`sensors/gyro.h:45`, `GYRO_LPF2_HZ_DEFAULT`).
- D-term : LPF1 dynamique **75-150 Hz** (`flight/pid.h:92-93`), LPF2 statique **150 Hz**
  (`flight/pid.h:94`, `DTERM_LPF2_HZ_DEFAULT`).

Lien direct avec la section 3 (inertie et dynamique de vol) : un cadre plus petit/plus rigide a des
fréquences de résonance mécanique plus élevées, ce qui permet en principe des coupures de filtre
plus hautes (moins de retard de phase introduit par le filtre, donc plus de réactivité) sans
laisser passer le bruit mécanique dans la boucle de contrôle — c'est le compromis physique que ces
valeurs par défaut cherchent à équilibrer pour un cadre « générique ».

## 26. Gains PID par défaut (valeurs internes, non traduites en unités SI ici)

`flight/pid.h` définit les gains par défaut : `PID_ROLL_DEFAULT { 45, 80, 30, 120, 0 }`,
`PID_PITCH_DEFAULT { 47, 84, 34, 125, 0 }`, `PID_YAW_DEFAULT { 45, 80, 0, 120, 0 }`,
`D_MAX_DEFAULT { 40, 46, 0 }`. Ces valeurs sont en unités internes propres à Betaflight (échelles
P/I/D/F du firmware), pas directement des N·m par rad/s d'erreur ou une autre grandeur SI — les
traduire demanderait de connaître le facteur d'échelle exact du mixer entre sortie PID et commande
moteur (PWM/DSHOT), **non recherché ici**. Elles sont données telles quelles, comme référence
numérique du compromis par défaut du firmware, pas comme une grandeur physique interprétée.

---

# Partie IX — Géométrie propre à l'hélice (pas, ratio pas/diamètre, vitesse en bout de pale)

La section 1 traite l'hélice comme un disque actuateur caractérisé uniquement par son diamètre D et
son régime N. Mais à diamètre égal, deux hélices de **pas** différent se comportent très
différemment — c'est une caractéristique propre à l'hélice (sa géométrie de pale), indépendante du
moteur qui l'entraîne.

## 27. Pas géométrique et ratio pas/diamètre (P/D)

Le **pas géométrique** d'une hélice est la distance qu'elle parcourrait en une rotation complète si
elle se vissait dans l'air comme une vis dans du bois, sans glissement (c'est une construction
géométrique de l'angle de calage des pales, pas une mesure de déplacement réel observé en vol — en
vol stationnaire, le déplacement réel par tour est nul malgré un pas non nul, car l'air glisse).
Rapporté au diamètre D, le ratio **P/D** résume le compromis de conception :

- **P/D faible** (pas petit par rapport au diamètre) : l'angle de calage des pales est faible ; à
  régime donné, l'hélice convertit plus de couple en poussée statique et moins en vitesse de
  traction de l'air — profil favorable au vol stationnaire, à la charge lourde à bas régime, et aux
  prises de vue stables (cinewhoop). Contrepartie : accélération et vitesse de pointe plus faibles.
- **P/D élevé** (pas grand par rapport au diamètre, voire > 1) : angle de calage agressif ; plus de
  déplacement d'air par tour, donc accélération et vitesse de pointe supérieures à régime égal.
  Contrepartie : couple de décrochage plus élevé à bas régime (l'hélice « cale » plus facilement
  à l'arrêt ou à très bas régime) et rendement statique (g/W) moindre en vol stationnaire.

**Application aux hélices effectivement commandées** (specs constructeur officielles Gemfan/BETAFPV
— diamètre et pas convertis en pouces, ratio calculé ici) :

| Référence (commande) | Diamètre | Pas | P/D | Pales | Profil physique |
|---|---|---|---|---|---|
| Gemfan 1609-4 (40mm) | 1,6" (40,8mm) | 0,9" | **0,56** | 4 | pas très faible → poussée statique, cinewhoop/charge lourde, peu de vitesse de pointe |
| Gemfan 1636-4 (40mm) | 1,6" (40,8mm) | 3,6" | **2,25** | 4 | pas extrême → accélération/vitesse maximisées, rendement statique sacrifié, décrochage à bas régime plus probable |
| Gemfan 45mm-3 (générique, Pavo Pico II) | 1,8" (45mm) | 1,5" | **0,83** | 3 | profil intermédiaire, polyvalent |
| Gemfan 1811-3 (45mm, Meteor75 Pro) | 1,8" (45mm) | 1,8" | **1,00** | 3 | profil équilibré poussée/vitesse, pas = diamètre |
| Gemfan 1816-3 (45mm) | 1,8" (45mm) | 1,6" | **0,89** | 3 | proche du profil équilibré, légèrement plus statique que le 1811-3 |
| Gemfan 2218 (Pavo20 Pro II) | 2,2" (55,9mm) | 1,8" | **0,82** | 3 | profil intermédiaire, cohérent avec un cadre plus grand (section 1 : diamètre plus grand → meilleur rendement à poussée égale) |
| Gemfan Hurricane 2015-2 | 2" (50,8mm) | 1,5" | **0,75** | 2 | bi-pale : moins de traînée/poids que 3-4 pales à diamètre égal, mais poussée par tour plus faible à régime identique (surface de pale totale réduite) |

**Lecture physique directe de ce tableau, sans marketing** : les deux hélices 40mm achetées pour le
Pavo Femto (1609-4 et 1636-4) ne sont **pas interchangeables sur le plan du comportement en vol**
malgré un diamètre identique — leur ratio P/D diffère d'un facteur 4 (0,56 contre 2,25). La 1609-4
est conçue pour un usage cinewhoop/charge stable, la 1636-4 pour l'accélération/racing agressif ;
le choix entre les deux doit se faire selon l'usage visé, pas seulement selon la compatibilité
mécanique (déjà vérifiée en section 5 de `INVENTAIRE-MATERIEL.md` — aucune des deux n'est la
référence catalogue 3 pales recommandée officiellement pour ce cadre, rappel du point ouvert).

## 28. Vitesse en bout de pale (tip speed)

La vitesse de l'extrémité de la pale est **V_tip = π × D × n** (n en tours/seconde). C'est une
grandeur propre à la géométrie de l'hélice une fois montée sur un moteur donné : elle détermine le
bruit aérodynamique, les pertes de compressibilité (négligeables aux régimes concernés ici, très en
dessous de Mach 1) et la contrainte centrifuge sur le matériau de la pale (∝ V_tip² à masse de pale
fixée) — un facteur de sécurité mécanique propre au polycarbonate des hélices Gemfan utilisées,
**non chiffré par le fabricant dans les fiches consultées ici**.

**Calcul à partir d'une mesure réelle** (pas d'estimation théorique à vide, qui surestimerait
fortement le régime réel en charge) : la mesure banc d'essai de la section 22 pour le moteur
RCinpower « Freestyle » 1102-21000KV avec l'hélice **GF1811-3** (celle du Meteor75 Pro P1, même
référence que celle commandée en section 5 de `INVENTAIRE-MATERIEL.md`) donne, à pleine commande :
41 913 RPM, soit n = 698,6 tr/s. Avec D = 45mm = 0,045m :

**V_tip = π × 0,045 × 698,6 ≈ 98,7 m/s ≈ 355 km/h**

Cette valeur est mesurée pour un moteur 21000KV (RCinpower « Freestyle »), pas pour le moteur
réellement monté en série sur le Meteor75 Pro P1 acheté (1102, 22000KV — KV légèrement supérieur,
donc régime réel probablement un peu plus élevé à tension égale) ; elle n'est donc qu'un ordre de
grandeur réaliste du même couple moteur/hélice, pas une mesure directe du matériel exact possédé.
Aucune limite de vitesse en bout de pale n'est publiée par Gemfan pour cette référence — **non
trouvé**, donc aucune marge de sécurité ne peut être calculée par rapport à une limite constructeur
ici ; seule la comparaison entre références (tableau section 27) est possible sans cette donnée.

---

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Écart non résolu (laquelle des deux est la vraie valeur du moteur) entre deux valeurs de
  résistance interne du RCinpower 1003 selon la source (68mΩ sur la datasheet constructeur et sur
  pyrodrone.com, 162mΩ sur une autre page getfpv.com) — 162mΩ est retenu par prudence pour les
  calculs de cette fiche (convention en tête de document), ce qui n'est pas une résolution de
  l'écart lui-même.
- Valeur de résistance interne du moteur « Freestyle » 1102-21000KV et des LAVA 1102/1104 (stock
  Pavo) — non trouvée dans les documents consultés ici.
- Si les 2 trous M2 du RCinpower 1003 peuvent mécaniquement s'aligner avec 2 des 4 trous du patron
  Pavo20 Pro II (fixation partielle à 2 points plutôt que 4) — non vérifié, dépend de l'espacement
  angulaire exact des deux patrons, non comparable à partir des seules fiches consultées.
- Courbes poussée/courant réelles (bancs d'essai) des hélices Gemfan associées à chaque moteur —
  une mesure existe pour la paire GF1811-3 + RCinpower « Freestyle » 1102-21000KV (section 22/28,
  utile comme ordre de grandeur pour le Meteor75 Pro P1 qui utilise la même référence d'hélice),
  mais rien pour les autres hélices commandées (1609-4, 1636-4, 45mm-3, 2218, 1816-3, Hurricane
  2015-2) ni pour le moteur RCinpower GTS V3 1003 réellement acheté en 5 exemplaires.
- Limite constructeur de vitesse en bout de pale (tip speed) pour les hélices Gemfan en
  polycarbonate utilisées ici — **non trouvée** dans les fiches consultées ; impossible de calculer
  une marge de sécurité mécanique par rapport à une limite publiée (section 28).
- Fréquence PWM exacte, R_DS(on) des MOSFETs et courbes de pertes de commutation des ESC réellement
  utilisés (Matrix 1S 3IN1 / AM32 / Bluejay, cf. `FICHES-FORKS/`) — section 9-10 donne les
  principes physiques généraux, pas des mesures chiffrées sur ce matériel précis.
- Sensibilité RX exacte et budget de liaison chiffré (en dBm) pour les modules ELRS déjà recensés
  (GX10 MAX interne, T8L, Matrix 1S 3IN1) — section 12-13 donne le cadre physique, pas les valeurs
  précises de chaque module.
- Gain et diagramme de rayonnement réels des antennes VTX et RX déjà recensées — non mesurés ici.
- Valeurs par défaut (timing moteur, ODR gyro, filtres, gains PID) réellement présentes dans le
  firmware vendeur `Betaflight_4.5.1_BETAFPVG473` qui tourne sur le Matrix 1S 3IN1 acheté — la
  Partie VIII utilise le Betaflight mainline du monorepo, pas ce firmware vendeur précis (absent du
  dépôt), à l'exception de l'ODR du BMI270 qui est propre au capteur physiquement monté.
- Facteur d'échelle exact du mixer PID→PWM/DSHOT nécessaire pour traduire les gains PID par défaut
  (section 26) en grandeur physique SI (N·m par rad/s d'erreur) — non recherché ici.
