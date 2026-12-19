# Physique des drones FPV — précis de physique (sans marketing)

Formules + exemples de calcul chiffrés, à partir du matériel réellement recensé dans
`INVENTAIRE-MATERIEL.md`. Pas de prose explicative superflue : une formule, puis une application
numérique avec les valeurs du projet.

**Convention de calcul** : valeur la plus pénalisante retenue quand une source hésite (résistance
la plus élevée, rendement le plus faible, courant maximal le plus bas).

---

# Partie I — Mécanique et aérodynamique

## 1. Poussée d'une hélice (disque actuateur)

**Formules :**
```
T ∝ N² × D⁴        (poussée)
P ∝ N³ × D⁵        (puissance)
rendement (g/W) ∝ D / N
```

**Exemple (mesure réelle, section 22, GF1811-3 + RCinpower Freestyle 1102-21000KV, 30%→100%)** :
régime ×2,61 (16 081 → 41 913 RPM).
- Poussée mesurée : ×6,94 (9,6g → 66,6g) ⇒ exposant réel = ln(6,94)/ln(2,61) = **2,02** (théorie : 2).
- Puissance mesurée : ×11,3 (3,1W → 35,0W) ⇒ exposant réel = ln(11,3)/ln(2,61) = **2,53** (théorie : 3).

**Conséquence** : à hélice fixe, doubler la poussée par le seul régime coûte 2^1,5 ≈ **2,83×** plus
de puissance (P ∝ T^1,5 quand T ∝ N²).

## 2. Rapport poussée/poids

**Formule :** `ratio = Σ T_moteurs / (m × g)`

**Exemple (Meteor75 Pro P1, inventaire section 5)** : poussée mesurée à 100% pour 1 moteur
1102-class ≈ 66,6g (section 22) → 4 moteurs ≈ 266,4g. Poids du quad complet : 37,5g.
```
ratio ≈ 266,4 / 37,5 ≈ 7,1 : 1
```
(moteur de mesure proche mais pas identique au 1102/22000KV réellement monté — ordre de grandeur,
pas une mesure directe du matériel exact.)

## 3. Inertie

**Formule :** `I = m × r²` (moment d'inertie d'une masse ponctuelle à distance r de l'axe)

**Exemple** : masses de cadre connues (section 5) — Pavo Femto 20,2g vs Pavo20 Pro II 35,7g (×1,77).
Rayon de giration de chaque cadre **non trouvé** ici ⇒ pas de calcul de I en kg·m² possible, seule
la comparaison qualitative (masse ×1,77 ⇒ I plus élevé à rayon égal, donc réponse PID plus lente)
est disponible sans cette donnée.

---

# Partie II — Moteurs brushless : électromagnétisme

## 4. Fréquence électrique vs mécanique

**Formule :** `f_élec = f_méc × (nombre de paires de pôles)`

**Exemple (RCinpower 1003, 9N12P ⇒ 12 pôles = 6 paires)** : à 18 000 KV sous 4,2V à vide,
f_méc = 18000×4,2/60 = **1260 Hz** ⇒ f_élec = 1260 × 6 = **7560 Hz**.

## 5. KV, tension, régime en charge

**Formule :** `RPM_réel ≈ KV × (V − I × R_interne)`

**Exemple (RCinpower 1003, 18000KV, R = 162mΩ retenue, mesure GF1609R×4 à 100% : I = 9,7A, V = 3,7V)** :
```
RPM_réel ≈ 18000 × (3,7 − 9,7 × 0,162) = 18000 × (3,7 − 1,571) = 18000 × 2,129 ≈ 38 300 RPM
```
(estimation à partir d'un courant mesuré réel, pas un RPM directement mesuré sur ce moteur précis.)

## 6. Couple, Kt, back-EMF

**Formules :**
```
T = Kt × I                    Kt = Ke = 1 / KV_rad          KV_rad = KV × 2π/60
```

**Exemple (RCinpower 1003, 18000KV, I = 9,7A)** :
```
KV_rad = 18000 × 2π/60 ≈ 1885 rad/s/V
Kt = 1/1885 ≈ 5,30×10⁻⁴ N·m/A
T = 5,30×10⁻⁴ × 9,7 ≈ 5,1 mN·m
```

## 7. Taille de stator (code moteur)

**Convention de codage :** `XXYY = diamètre stator XX mm × hauteur stator YY mm`

| Code | ⌀ × hauteur |
|---|---|
| 1003 | 10 × 3 mm |
| 1102 | 11 × 2 mm |
| 1104 | 11 × 4 mm |

## 8. Pertes dans le moteur

**Formule :** `P_cuivre = I² × R_interne` (pertes Joule, dominantes à fort courant)

**Exemple (RCinpower 1003, R = 162mΩ, mesure GF1609R×4 à 100% : I = 9,7A, puissance d'entrée mesurée 35,9W)** :
```
P_cuivre = 9,7² × 0,162 = 94,09 × 0,162 ≈ 15,2 W
part des pertes cuivre seules : 15,2 / 35,9 ≈ 42 % de la puissance d'entrée
```

---

# Partie III — Électronique de puissance : l'ESC

## 9. Commutation et PWM

**Fréquence PWM typique ESC FPV :** 24-48 kHz. Commutation trapézoïdale 6-step (AM32, Bluejay) ou
FOC (continue, 3 phases déphasées 120°). Pas de formule numérique supplémentaire ici.

## 10. Pertes de commutation/conduction

**Formule :** `P_conduction = I² × R_DS(on)`

**Exemple** : R_DS(on) des MOSFETs du Matrix 1S 3IN1 — **non trouvé**, aucun calcul chiffré possible
ici au-delà de la formule.

## 11. Limite de courant : ESC et batterie

**Formules :**
```
P = U × I                         I_max_annoncé = capacité(Ah) × taux C
```

**Exemple (BetaFPV Lava II 680mAh 1S 95C, inventaire section 7)** :
```
I_max_annoncé = 0,68Ah × 95 = 64,6 A
```
Par convention de calcul, ce chiffre **n'est jamais** la base de dimensionnement (C réel mesuré
systématiquement inférieur, écart non quantifié faute de mesure indépendante) : à utiliser comme
plafond théorique optimiste, pas comme courant disponible réel.

---

# Partie IV — Radiofréquence : la liaison de contrôle (ELRS)

## 12. Bilan de liaison (équation de Friis)

**Formule (FSPL en espace libre, d en km, f en MHz) :**
```
FSPL(dB) = 20·log₁₀(d) + 20·log₁₀(f) + 32,44
```

**Exemple (d = 1 km, ELRS 2,4GHz vs 900MHz)** :
```
FSPL(2400MHz) = 20·log₁₀(1) + 20·log₁₀(2400) + 32,44 = 0 + 67,60 + 32,44 ≈ 100,0 dB
FSPL(900MHz)  = 20·log₁₀(1) + 20·log₁₀(900)  + 32,44 = 0 + 59,08 + 32,44 ≈ 91,5 dB
écart ≈ 8,5 dB en faveur du 900MHz à distance égale
```

## 13. Étalement de spectre (LoRa) — débit/portée

**Formule (gain de traitement approximatif) :** `PG(dB) ≈ 10·log₁₀(BW / débit_symbole)`

Paramètres exacts (bande passante, facteur d'étalement) des profils ELRS utilisés sur le matériel
recensé — **non trouvés** ici, pas de calcul chiffré possible au-delà de la formule.

## 14. Désalignement de polarisation

**Formule (loi de Malus, perte de puissance) :** `Perte(dB) = 20·log₁₀(cos θ)`

**Exemple** :
```
θ = 45° : Perte = 20·log₁₀(cos 45°) = 20·log₁₀(0,707) ≈ −3 dB
θ = 90° : Perte → −∞ (extinction totale, antennes linéaires parfaitement croisées)
```

---

# Partie V — Radiofréquence : le lien vidéo (VTX)

## 15. Friis à 5,8GHz

Même formule que section 12. **Exemple (d = 1km, 5,8GHz)** :
```
FSPL(5800MHz) = 20·log₁₀(1) + 20·log₁₀(5800) + 32,44 ≈ 75,3 + 32,44 ≈ 107,7 dB
```
soit **≈7,7 dB de perte en plus** qu'en 2,4GHz (section 12) à distance égale.

## 16. Polarisation circulaire

Pas de formule chiffrable ici sans mesure de taux de réjection trajets multiples du matériel
recensé — **non trouvé**.

## 17. Bande passante / latence

| Type | Bande | Latence typique |
|---|---|---|
| Analogique NTSC/PAL | ≈6 MHz | ~1 ms |
| Numérique compressé (P1/ArtLynk) | — | ~60 ms (annoncé, `INVENTAIRE-MATERIEL.md` section 6) |

## 18. Puissance d'émission et échauffement

**Exemple (P1 Air Unit, 200mW annoncé)** : dissipation thermique proportionnelle à la puissance
consommée non rayonnée — rendement d'amplification réel du module **non trouvé**, pas de calcul
chiffré de la part dissipée possible ici.

---

# Partie VI — Énergie : la batterie LiPo

## 19. Tension, capacité, énergie

**Formule :** `E(Wh) = V_nominal × capacité(Ah)`

**Exemple (BetaFPV Lava II 680mAh 1S, V_nominal = 3,7V)** :
```
E = 3,7 × 0,68 = 2,52 Wh par cellule
```

## 20. Résistance interne / chute de tension

**Formule :** `R_interne ≈ ΔV / ΔI`

**Exemple (mesure GF1811-3 + RCinpower Freestyle 1102-21000KV, 30%→100%, section 22)** :
```
ΔV = 3,92 − 3,81 = 0,11 V          ΔI = 9,18 − 0,80 = 8,38 A
R_circuit ≈ 0,11 / 8,38 ≈ 13,1 mΩ
```
(résistance du circuit complet mesuré — moteur + batterie + câblage — pas la résistance de la
batterie seule.)

---

# Partie VII — Application aux composants recensés

## 21. Moteurs déjà recensés

| Moteur | Stator | KV | Tension | KV_rad | Kt |
|---|---|---|---|---|---|
| RCinpower GTS V3 1003 18000KV | ⌀10×3mm | 18000 | 1S | 1885 rad/s/V | 5,30×10⁻⁴ N·m/A |
| LAVA 1102 14000KV (stock Pavo) | ⌀11×2mm | 14000 | 2S | 1466 rad/s/V | 6,82×10⁻⁴ N·m/A |
| LAVA 1104 7200KV (stock Pavo20 Pro II) | ⌀11×4mm | 7200 | 3S/4S | 754 rad/s/V | 1,33×10⁻³ N·m/A |

## 22. Vérification empirique (datasheets constructeur RCinpower)

### RCinpower GTS V3 1003-18000KV

R_interne : 68mΩ (datasheet, pyrodrone.com) vs 162mΩ (getfpv.com) — écart non résolu, **162mΩ
retenue** (convention). 1S uniquement, courant à vide 1,3A@5V. Patron de perçage : 3×M1,4/⌀6,6mm +
2×M2 séparés (pas 4×M2 — corrige `INVENTAIRE-MATERIEL.md` section 4, incompatible Pavo20 Pro II).

« 3S » des colonnes puissance/courant = **3 secondes** (durée de charge), pas une tension batterie
(confirmé par la colonne « Temperature (in full throttle load 3's) » de la même fiche).

Mesures à 3,7V (1S), 50%/100% de commande :

| Hélice | 50% : I/T/P/rendement | 100% : I/T/P/rendement |
|---|---|---|
| GF1608R×3 | 2,5A / 36g / 9,3W / 3,89 g/W | 8,7A / 87g / 32,2W / 2,70 g/W |
| GF1609R×4 (= Gemfan 40mm-4 1609 commandé) | 2,3A / 41g / 8,5W / 4,82 g/W | 9,7A / 94g / 35,9W / 2,62 g/W |
| GF1635R×3 | 2,3A / 37g / 8,5W / 4,35 g/W | 8,7A / 87g / 32,2W / 2,70 g/W |
| GF1635R×4 (≈ Gemfan 40mm-4 1636 commandé) | 2,6A / 43g / 9,6W / 4,47 g/W | 9,7A / 95g / 35,9W / 2,65 g/W |
| GF45mm×2 | 2,5A / 40g / 9,3W / 4,32 g/W | 8,9A / 95g / 32,9W / 2,89 g/W |
| GF45mm×3 | 2,9A / 47g / 10,7W / 4,38 g/W | 10,8A / 104g / 40,0W / 2,60 g/W |

GF1609R×4 = combinaison directement validée par le fabricant pour l'hélice déjà commandée.

### RCinpower « Freestyle » 1102-21000KV

Stator ⌀11mm, axe 1,5mm, patron 3×M1,4/⌀6,6mm (compatible Pavo Femto/Pico II). Mesures avec
GF1811-3, 30%→100% :

| Commande | Tension | Courant | RPM | Poussée | Rendement | Puissance |
|---|---|---|---|---|---|---|
| 30% | 3,92V | 0,80A | 16 081 | 9,6g | 3,05 g/W | 3,1W |
| 50% | 3,90V | 2,52A | 25 443 | 24,8g | 2,53 g/W | 9,8W |
| 70% | 3,87V | 4,73A | 33 111 | 42,4g | 2,31 g/W | 18,3W |
| 100% | 3,81V | 9,18A | 41 913 | 66,6g | 1,91 g/W | 35,0W |

Exposants réels mesurés (section 1) : poussée ∝ RPM^2,02, puissance ∝ RPM^2,53.

---

# Partie VIII — Confirmation dans le code firmware (Betaflight mainline du monorepo)

**Limite** : Betaflight mainline du monorepo, pas le firmware vendeur exact
`Betaflight_4.5.1_BETAFPVG473` (absent du dépôt) — seule l'ODR du BMI270 (section 24) est propre au
matériel réellement monté.

## 23. Limite de timing moteur par protocole

`config.c:688-709` — intervalle minimal entre deux commandes (`motorUpdateRestriction`) :

| Protocole | Restriction | Fréquence max |
|---|---|---|
| PWM (`pg/motor.h:37`) | 1/480 | 480 Hz |
| Oneshot125 | 0,0005 s | 2 000 Hz |
| Oneshot42 | 0,0001 s | 10 000 Hz |
| DSHOT150 | 0,000250 s | 4 000 Hz |
| DSHOT300 | 0,0001 s | 10 000 Hz |
| DSHOT600 (défaut) | 0,00003125 s | 32 000 Hz |

`config.c:721-723` : télémétrie bidirectionnelle active ⇒ `motorUpdateRestriction ×= 2`.
`config.c:670-686` : MCU F4/F7/G4 forcés en DSHOT300 si télémétrie bidirectionnelle active.

## 24. ODR gyroscope BMI270 et boucle PID

`accgyro_spi_bmi270.c:133,266` : ODR fixe **3200 Hz**. `pid.c:94` :
`DEFAULT_PID_PROCESS_DENOM = 1` ⇒ boucle PID à 3200 Hz, période **312,5 µs**.

**Vérification** : 312,5µs > 250µs (DSHOT150, le protocole le plus restrictif de la table section 23,
même doublé par la télémétrie) ⇒ tous les protocoles restent compatibles sans ajuster
`pid_process_denom`.

## 25. Fréquences de coupure des filtres par défaut

| Filtre | LPF1 dynamique | LPF2 statique |
|---|---|---|
| Gyroscope (`sensors/gyro.h:43-45`) | 250-500 Hz | 500 Hz |
| D-term (`flight/pid.h:92-94`) | 75-150 Hz | 150 Hz |

## 26. Gains PID par défaut

`flight/pid.h` :
```
PID_ROLL_DEFAULT  { 45, 80, 30, 120, 0 }
PID_PITCH_DEFAULT { 47, 84, 34, 125, 0 }
PID_YAW_DEFAULT   { 45, 80,  0, 120, 0 }
D_MAX_DEFAULT     { 40, 46,  0 }
```
Unités internes Betaflight, pas N·m/(rad/s) — facteur d'échelle du mixer PID→PWM/DSHOT **non
recherché ici**.

---

# Partie IX — Géométrie propre à l'hélice

## 27. Pas géométrique et ratio P/D

**Formule :** `P/D = pas / diamètre` — P/D faible → poussée statique (cinewhoop) ; P/D élevé →
accélération/vitesse de pointe, décrochage à bas régime plus probable.

| Référence | ⌀ | Pas | **P/D** | Pales |
|---|---|---|---|---|
| Gemfan 1609-4 | 1,6" | 0,9" | **0,56** | 4 |
| Gemfan 1636-4 | 1,6" | 3,6" | **2,25** | 4 |
| Gemfan 45mm-3 | 1,8" | 1,5" | **0,83** | 3 |
| Gemfan 1811-3 | 1,8" | 1,8" | **1,00** | 3 |
| Gemfan 1816-3 | 1,8" | 1,6" | **0,89** | 3 |
| Gemfan 2218 | 2,2" | 1,8" | **0,82** | 3 |
| Gemfan Hurricane 2015-2 | 2" | 1,5" | **0,75** | 2 |

**Exemple** : 1609-4 vs 1636-4, même ⌀ (1,6"), P/D ×4 d'écart (0,56 → 2,25) : profils opposés, pas
interchangeables malgré diamètre identique.

## 28. Vitesse en bout de pale (tip speed)

**Formule :** `V_tip = π × D × n` (n en tr/s)

**Exemple (mesure réelle, section 22, GF1811-3 à 100% : 41 913 RPM, D = 45mm)** :
```
n = 41913/60 = 698,6 tr/s
V_tip = π × 0,045 × 698,6 ≈ 98,7 m/s ≈ 355 km/h
```
(mesuré sur un moteur 21000KV, pas le 22000KV exact du Meteor75 Pro P1 — ordre de grandeur réaliste,
pas une mesure directe.) Limite constructeur de tip speed Gemfan : **non trouvée**, pas de marge de
sécurité calculable.

---

## Ce qui reste à vérifier (honnête, non comblé par approximation)

- Écart non résolu R_interne RCinpower 1003 : 68mΩ vs 162mΩ (162mΩ retenue par convention).
- R_interne du moteur « Freestyle » 1102-21000KV et des LAVA 1102/1104 — non trouvée.
- Alignement mécanique des 2 trous M2 du RCinpower 1003 avec le patron 4×M2 du Pavo20 Pro II — non
  vérifié (espacement angulaire non comparable à partir des fiches consultées).
- Courbes poussée/courant pour les autres hélices commandées (45mm-3, 2218, 1816-3, Hurricane
  2015-2) et pour le RCinpower 1003 réellement acheté (5 exemplaires) — non trouvées.
- Limite constructeur de tip speed des hélices Gemfan polycarbonate — non trouvée.
- R_DS(on) MOSFETs et fréquence PWM exacte des ESC réellement utilisés — non trouvées.
- Sensibilité RX exacte (dBm) des modules ELRS recensés (GX10 MAX, T8L, Matrix 1S 3IN1) et
  paramètres exacts des profils LoRa (bande passante, spreading factor) — non trouvés.
- Gain/diagramme de rayonnement réels des antennes VTX et RX recensées — non mesurés.
- Valeurs par défaut du firmware vendeur exact `Betaflight_4.5.1_BETAFPVG473` (vs mainline du
  monorepo utilisé en Partie VIII) — non trouvées, sauf ODR BMI270.
- Facteur d'échelle du mixer PID→PWM/DSHOT pour traduire les gains PID en unités SI — non recherché.
