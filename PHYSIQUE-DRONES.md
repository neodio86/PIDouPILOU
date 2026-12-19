# Physique des drones FPV — précis de physique (sans marketing)

Formules + exemples de calcul chiffrés, à partir du matériel réellement recensé dans
`INVENTAIRE-MATERIEL.md`. Pas de prose explicative superflue : une formule, puis une application
numérique avec les valeurs du projet.

**Convention de calcul** : valeur la plus pénalisante retenue quand une source hésite (résistance
la plus élevée, rendement le plus faible, courant maximal le plus bas).

**Sources Parties X-XII** (document utilisateur « Physique du vol appliquée au matériel du
projet », 12/12/2026, lui-même basé sur) : GetFPV, Pyrodrone, rcdrone.top (RCinpower 1003, Meteor75
Pro P1), betafpv.com (Pavo Femto/Pico II/Pro II, LAVA II, P1 Air Unit, Matrix 1S), manuel FlyfishRC
(M10 Mini GPS), code `fc/betaflight` (commit 558b0a8 : `drivers/accgyro/accgyro_spi_bmi270.c`,
`drivers/accgyro/gyro_sync.c`, `pg/gyro.c`, `sensors/gyro.h`, `flight/pid.c`, `pg/dyn_notch.c`,
`pg/rpm_filter.c`, `drivers/compass/`, `sensors/compass.c`, `flight/position.c`) et
`radio/edgetx/radio/src/boards/rm-h750/board.h` (seuils batterie GX10).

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

## 24. ODR gyroscope BMI270, Nyquist, filtre matériel

`accgyro_spi_bmi270.c:133,266` : ODR fixe **3200 Hz**. `pid.c:94` :
`DEFAULT_PID_PROCESS_DENOM = 1` ⇒ boucle PID à 3200 Hz, période **312,5 µs**.

**Formule (repliement/aliasing) :** `f_repliée = |f_bruit − ODR|` quand f_bruit > ODR/2 (Nyquist).

| Paramètre | BMI270 (Matrix 1S 3IN1) | ICM42688P (ancienne variante) |
|---|---|---|
| ODR | **3200 Hz** | 8000 Hz |
| Nyquist (ODR/2) | **1600 Hz** | 4000 Hz |
| Période boucle PID | 0,31 ms | 0,125 ms |

**Filtre matériel interne** (`gyro_hardware_lpf`, avant échantillonnage) :

| Mode | BMI270 | Effet |
|---|---|---|
| `NORMAL` (défaut) | OSR4 | filtrage le plus fort, le plus de retard |
| `OPTION_1` | OSR2 | intermédiaire |
| `OPTION_2` | NORM | filtrage le plus léger |
| `EXPERIMENTAL` | NORM + 6,4kHz en FIFO | pas de filtrage matériel |

**Vérification** : 312,5µs > 250µs (DSHOT150, le protocole le plus restrictif de la table section 23,
même doublé par la télémétrie) ⇒ tous les protocoles restent compatibles sans ajuster
`pid_process_denom`.

## 25. Chaîne de filtres logiciels et fréquences moteur

**Chaîne par défaut** :
```
gyro brut (3200 Hz)
 → LPF1 gyro dynamique PT1 : 250→500 Hz selon throttle (`sensors/gyro.h:43-44`)
 → LPF2 gyro PT1 : 500 Hz (`sensors/gyro.h:45`)
 → filtre RPM : 3 harmoniques, Q500, dès 100 Hz, fondu 50 Hz (si DShot bidirectionnel)
 → notch dynamique : 3 notches, 100-600 Hz, Q300 (`pg/dyn_notch.c`)
 → PID, D-term : LPF1 dynamique PT1 75→150 Hz (`flight/pid.h:92-93`), puis LPF2 150 Hz (`:94`)
```

**Formule (retard d'un filtre PT1) :** `retard ≈ 1 / (2π × fc)`

| Filtre | fc | Retard |
|---|---|---|
| LPF1 gyro (min) | 250 Hz | 0,64 ms |
| LPF2 gyro | 500 Hz | 0,32 ms |
| LPF1 D-term (min) | 75 Hz | 2,1 ms |
| LPF2 D-term | 150 Hz | 1,1 ms |

**Exemple (fréquence de passage de pales vs Nyquist, 3200 Hz)** — formule :
`fondamentale = régime(tr/min)/60` ; `passage pales = fondamentale × nb pales` ; repliement si
> 1600 Hz :

| Montage | Régime | Fondamentale | Passage pales | Repliement (si >1600Hz) |
|---|---|---|---|---|
| Meteor75 Pro (22000KV), stationnaire | ≈28 000 tr/min | ≈470 Hz | ≈1 400 Hz | sous Nyquist |
| Meteor75 Pro, plein gaz | ≈61 600 tr/min | ≈1 030 Hz | ≈3 080 Hz | → **≈120 Hz** |
| Pico II 1S (1003, 18000KV), stationnaire | ≈32 000 tr/min | ≈535 Hz | ≈1 600 Hz | à la limite |
| Pico II 1S, plein gaz | ≈50 400 tr/min | ≈840 Hz | ≈2 520 Hz | → **≈680 Hz** |
| Femto 1S (4 pales, 40mm), stationnaire | ≈40 000 tr/min | ≈665 Hz | ≈2 660 Hz | → **≈540 Hz** |

(régimes = estimations du document fourni par l'utilisateur, section 34 — pas une mesure directe.)
Conséquence : sans filtre RPM actif, le repliement retombe dans la bande utile (quelques centaines
de Hz) sur tous ces montages à plein gaz — `gyro_hardware_lpf = NORMAL` (défaut) reste justifié.

**Filtre RPM** : nécessite DShot bidirectionnel + firmware ESC compatible (Bluejay ou équivalent,
section 3 de `INVENTAIRE-MATERIEL.md`). **Notch dynamique** : plage par défaut 100-600 Hz — avec le
1003 18000KV (fondamentale 535-840Hz, tableau ci-dessus), `dyn_notch_max_hz` à remonter vers
900-1000Hz si le filtre RPM n'est pas actif.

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

---

# Partie X — Capteurs annexes : télémètre ToF, boussole

Ni l'un ni l'autre n'équipe le matériel actuel (`INVENTAIRE-MATERIEL.md` section 8 : seul le M10
Mini-GPS, sans boussole, est recensé).

## 29. Télémètre à temps de vol (ToF)

**Formule :** `d = c × t / 2` (c ≈ 3×10⁸ m/s)

**Exemple** : pour d = 1m, aller-retour = 6,7 ns ; résolution 1cm ⇒ ~67 ps à mesurer (les capteurs
réels mesurent un déphasage de signal modulé, pas un temps brut).

**Limites physiques :**
- Cône de mesure : tache au sol ⌀ ≈ 2×h×tan(demi-angle), h = hauteur.
- Inclinaison θ : mesure = h/cos θ (+15% à 30°) — nécessite correction par l'attitude.
- Surface sombre/mate, eau, verre, miroirs : mesure faussée ou absente.
- Soleil : réduit fortement la portée en extérieur (bruit de fond IR).
- Portée minimale : quelques cm. Ultrason (HC-SR04) : 343 m/s (1m aller-retour = 5,8ms), perturbé
  par le souffle des hélices — moins adapté qu'un ToF optique sur un multirotor.

| Capteur (géré par Betaflight) | Liaison | Portée annoncée |
|---|---|---|
| HC-SR04 (ultrason) | GPIO | jusqu'à 4m |
| Benewake TFmini/TF02/TF-Nova (lidar ToF) | UART | 0,4-12m / 0,4-22m / 0,1-14m |
| MicoAir MTF01/MTF02/MTF01P/MTF02P (ToF+flux optique) | UART 115200 bauds | 8m/2,5m/12m/6m |

Intègre l'estimateur d'altitude (`flight/position.c`, avec baromètre+GPS). Limite par défaut :
`rangefinder_max_range_cm = 400`. Flux optique : maintien de position en intérieur sans GPS.

**Sur la Matrix 1S 3IN1** : 4 UART, dont UART3 pour le récepteur et un pour la liaison MSP du P1 —
GPS et télémètre se disputeraient le dernier UART libre ; pilote à cocher en compilation (absent
par défaut de `BETAFPVG473`).

## 30. Boussole (magnétomètre) et champ parasite

**Formule (champ créé par un fil parcouru par un courant I, à distance r) :**
```
B = μ₀ × I / (2π × r)        μ₀ = 4π×10⁻⁷ T·m/A
```

**Exemple (vol moyen Meteor75 Pro, 6A, vs T/W≈4, 28A)** :

| Courant | à 1 cm | à 2 cm | à 5 cm |
|---|---|---|---|
| 6A (vol moyen) | 120 µT | 60 µT | 24 µT |
| 28A (T/W≈4) | 560 µT | 280 µT | 112 µT |

**Champ terrestre à Vienne (approximatif, à vérifier pour la date)** : ≈48 µT, inclinaison ≈64°,
déclinaison ≈+5° est — composante horizontale utile au cap ≈21 µT.

**Conclusion** : sur un whoop 75-80mm, le champ parasite (24-560 µT selon régime) **dépasse
largement** le champ utile (21 µT) et varie avec les gaz — la calibration ne corrige que le fer dur
(décalage constant), pas le fer doux (déformation dépendant du courant). Boussole peu utile sur ce
gabarit ; sans elle, le cap vient de la trajectoire GPS (fiable seulement en mouvement).

Betaflight (`drivers/compass/`, `sensors/compass.c`) : QMC5883, HMC5883L, IST8310, LIS2MDL,
LIS3MDL, MMC560x, BMM350, AK8963/8975/9916. **Sur la Matrix 1S** : bus I2C1 (SCL PA15, SDA PB7)
déclaré pour magnétomètre et baromètre — accès aux broches et compilation avec option boussole
**non vérifiés**. Modules GPS+boussole existants (M10+IST8310 chez FlyfishRC), plus lourds que le
M10 Mini déjà recensé.

---

# Partie XI — Bilan radiofréquence multi-bandes et réglementation

## 31. Longueur d'onde, pertes et zone de Fresnel

**Formules :**
```
λ = c / f                          FSPL(dB) = 20·log₁₀(d_km) + 20·log₁₀(f_MHz) + 32,44
rayon de Fresnel à mi-trajet (m) ≈ 17,3 × √(d_km / (4×f_GHz))
```

**Exemple (d = 1km)** :

| Fréquence | λ | Perte espace libre à 1km | Rayon Fresnel à 300m | à 1km |
|---|---|---|---|---|
| 868 MHz (GX10, bande basse) | 34,6 cm | 91 dB | 5,1 m | 9,3 m |
| 2,4 GHz (GX10, Matrix, XR2, T8L) | 12,5 cm | 100 dB | 3,1 m | 5,6 m |
| 5,8 GHz (P1/VR04 HD Pro) | 5,2 cm | 108 dB | 2,0 m | 3,6 m |

À puissance égale, 868MHz a **~9dB d'avance** sur 2,4GHz (portée ×2,8 en espace libre) et contourne
mieux les obstacles — mais tous les récepteurs du parc (Matrix, XR2, T8L) sont en **2,4GHz
uniquement** (section 1-2 `INVENTAIRE-MATERIEL.md`). Zone de Fresnel à dégager à ~60% : à 300m en
2,4GHz, ~2m de dégagement nécessaire au milieu du trajet.

## 32. Puissance d'émission : VTX et radiocommande

**Formule (portée ∝ √P à distance/gain fixés) :**

**P1 Air Unit** : jusqu'à 200mW en FCC, mais **25mW en CE** (réglementation) — à puissance réduite,
portée ≈ √(25/200) ≈ **35%** de la portée à 200mW. La vidéo 5,8GHz (section 31, perte la plus
élevée) est la bande limitante en distance.

**Module GX10 MAX (radiocommande)** : 10mW à 1W — chaque ×4 de puissance double la portée en
espace libre (+6dB). Limite réglementaire 2,4GHz en Europe : 100mW PIRE (valeur de mémoire, à
vérifier). Pour un whoop à courte distance, 25-100mW suffisent et économisent la batterie radio.

---

# Partie XII — Calibration empirique et extrapolation (méthode Froude)

## 33. Puissance idéale (théorie de Froude) et facteur de calibration

**Formules :**
```
P_idéale = T^1,5 / √(2×ρ×A)        A = π×D²/4        ρ = 1,225 kg/m³ (mer), 1,20 à Vienne
P_électrique réelle = P_idéale / (FM × η_moteur × η_ESC)
```
FM (facteur de mérite) ≈ 0,4-0,6 sur des hélices 40-45mm (faible nombre de Reynolds).

**Calibration sur le Meteor75 Pro P1** (seul appareil complet aux données publiées) :
masse en vol 37,5g + LAVA II 680 (16,2g) = **53,7g**, hélices 45mm, ~5,5min de vol annoncé.

| Grandeur | Valeur |
|---|---|
| Poussée par moteur en stationnaire | 13,4g (0,132N) |
| Charge discale | 83 N/m² |
| Puissance idéale de sustentation (4 rotors) | 3,1 W |
| Puissance moyenne réelle déduite (2,14Wh / 5,5min) | ≈23 W (≈6,3A moyens) |
| **Facteur de calibration (réel/idéal)** | **≈7,6** |

Ce facteur regroupe rendement aérodynamique faible, rendement moteur/ESC, vol dynamique
(accélérations/montées, pas que stationnaire), et consommation électronique (VTX P1, caméra,
contrôleur, récepteur) — suppose un style de vol comparable d'un montage à l'autre. **Estimation du
document fourni par l'utilisateur, pas une mesure indépendante par cette fiche.**

## 34. Extrapolation aux montages 1S avec les RCinpower 1003 18000KV (estimation, non mesurée)

**Hypothèses de masse** (à peser, section 4 `INVENTAIRE-MATERIEL.md`) : 4 moteurs 1003
(4×3,45g=13,8g) + Matrix 3,8g + P1 Air Unit 6,9g + visserie/câbles ~2g + LAVA II 680 16,2g + cadre.

| Montage | Masse estimée | Hélices | Charge discale | Puissance estimée | Autonomie estimée |
|---|---|---|---|---|---|
| Meteor75 Pro P1 (référence) | 53,7g | 45mm | 83 N/m² | 23W | 5,5 min |
| Pavo Pico II + 1003 + P1 + LAVA II 680 | ≈71g | 45mm | 109 N/m² | ≈35W | **≈3,5 min** |
| Pavo Femto + 1003 + P1 + LAVA II 680 | ≈67g | 40mm | 131 N/m² | ≈37W | **≈3,5 min** |

**T/W estimé (hypothèses C_T≈0,12, régime en charge = 80% de KV×3,5V) :**

| Montage | Régime stationnaire estimé | T/W à 18000KV |
|---|---|---|
| Pavo Pico II 1S, 45mm | ≈32 000 tr/min | **≈2,4** (vole mais mollement) |
| Pavo Femto 1S, 40mm | ≈40 000 tr/min | **≈1,6** (insuffisant — pas viable en l'état) |

**Conclusion (estimation)** : le 1003 18000KV est dimensionné pour des hélices plus grandes
(fabricant : 1,6-2"). Le Pavo Pico II (45mm) volerait, mollement ; le Pavo Femto (40mm) **n'est pas
viable en 1S** avec ce moteur à cette masse. Les hélices 1816-3 ou 1811 45mm-3 (pas plus élevé que
le 45mm-3 stock) compenseraient en partie sur le Pico II, au prix d'un courant plus fort. Les cadres
Pavo, conçus pour porter un DJI O4 et ses supports, sont **lourds pour du 1S** (~+17g par rapport au
Meteor75 Pro, ~+50% de puissance nécessaire). **Le Pavo20 Pro II reste hors du domaine 1S** (conçu
pour 3S/4S avec moteurs 1104 7200KV, hélices 2,2" — le 1003 18000KV y est hors sujet).

**Protocole de mesure pour remplacer ces estimations** (non fait ici) :
1. Peser chaque montage complet (balance 0,1g).
2. Blackbox Betaflight en stationnaire : courant, tension, régime moteur (DShot bidirectionnel),
   throttle.
3. En déduire le vrai T/W : `T/W ≈ 1/(throttle_stationnaire)^(1,5 à 2)` selon la courbe de poussée.
4. Blackbox avec `debug_mode = GYRO_SCALED` : spectre gyro réel pour caler les filtres (section 25)
   sur les fréquences moteur réelles plutôt que sur l'estimation.
5. Remplacer C_T, FM et le facteur 7,6 ci-dessus par les valeurs mesurées.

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
- **Écart non résolu** : pas du Gemfan 1811-3 — 1,8" d'après la fiche officielle BETAFPV/Gemfan
  (section 27), 1,1" d'après la convention de nommage « DDPP » du document utilisateur (Partie X-XII,
  lui-même noté « à confirmer sur les fiches » par son auteur) — la valeur officielle (1,8") est
  retenue partout dans cette fiche, l'écart lui-même n'est pas résolu.
- Accès aux broches I2C1 (SCL PA15, SDA PB7) et compilation avec option boussole sur la Matrix 1S
  3IN1 — déclaré dans le code mais non vérifié en pratique (section 30).
- Valeurs C_T, FM (facteur de mérite) et facteur de calibration 7,6 (Partie XII) : estimations du
  document utilisateur, pas des mesures indépendantes — protocole de remplacement par mesure
  détaillé en section 34, non exécuté ici.
- Limite réglementaire exacte 2,4GHz en Europe (100mW PIRE cité en section 32) — valeur de mémoire
  du document utilisateur, non vérifiée auprès d'une source réglementaire officielle.
