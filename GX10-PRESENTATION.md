# Radiomaster GX10 — Présentation matérielle et logicielle complète

Radio de poche utilisée dans mon stack FPV, pilotant EdgeTX et le récepteur ELRS embarqué.

---

## 1. Fiche d'identité

| Caractéristique | Valeur |
|---|---|
| Fabricant / modèle | RadioMaster GX10 |
| Format | Gamepad (manette), écran tactile en partie haute |
| Dimensions | 180 × 165 × 83 mm |
| Poids (sans batteries) | 456 g (version Standard) |
| Finitions disponibles | Grey / Transparent Charcoal (version Standard) |

Il existe aussi une version **GX10 MAX** (gimbals CNC haut de gamme, finition carbone, 485 g) —
non concernée ici, je possède la version Standard.

---

## 2. Matériel — cœur de calcul et connectivité

| Composant | Détail |
|---|---|
| Processeur | STM32 H7, précisément STM32H750 |
| Stockage interne | 512 Mo |
| Stockage externe | microSD jusqu'à 32 Go (insérer une carte désactive la mémoire interne) |
| Écran | 2,8" IPS tactile, 320 × 240 |
| Puce RF interne | Semtech LR1121 (2,4 GHz / 900 MHz) |
| Firmware RF embarqué (constructeur, d'usine) | ExpressLRS 3.6.3 |
| Gimbals | X4 V2 à effet Hall, sticks M3 (sans contact, grande durabilité) |
| Canaux | jusqu'à 16 canaux (selon le récepteur) |
| Baie de module | format Nano |
| Antennes | une antenne rotative basse-profil 2,4 GHz, plus une antenne dual-band séparée selon la configuration RF choisie |
| Boutons additionnels | six boutons RGB entièrement programmables, assignables aux modes de vol, fonctions EdgeTX, annonces télémétrie, etc. |
| Alimentation | deux batteries Li-ion 18650 standard (plus grande capacité et autonomie qu'un format 18350) |
| Puissance d'émission max | 1000 mW (réglable dans le menu ELRS) |

**Commentaire :** le choix du format 18650 (plutôt que 18350 sur une Zorro classique) est un vrai
argument autonomie — cohérent avec un usage FPV régulier où la batterie de la radio ne doit pas
être le facteur limitant de la session.

---

## 3. Logiciel embarqué

| Logiciel | Version requise / installée |
|---|---|
| Firmware radio | EdgeTX 2.12.0 ou plus récent (version minimale constructeur) |
| Version EdgeTX actuelle sur `dev` | `v2.12.6` (stable) |
| Version EdgeTX actuelle sur `test` | `v3.0.0-rc1` (bêta — nouvelle UI couleur) |
| Cible de build EdgeTX | `rm-h750` (famille Radiomaster, STM32 H750) |
| Firmware ELRS d'usine (sur la puce LR1121) | ELRS 3.6.3 |
| Support Lua | scripts Lua pris en charge pour widgets et automatisations personnalisées |

**Point de vigilance repéré :** le firmware ELRS **d'usine** sur la puce LR1121 est en version
3.6.3, alors que mon dépôt `dev` pointe ELRS en version stable `4.1.0` (et `4.2.0-RC1` sur
`test`). Avant de flasher une version plus récente du récepteur ELRS embarqué, il faudra
vérifier la compatibilité LR1121 et la procédure de mise à jour spécifique à ce composant interne
(différente d'un simple module externe branché en baie Nano).

---

## 4. Place dans mon stack FPV

```
GX10 (EdgeTX + ELRS interne)
   │  liaison radio ELRS (2.4GHz ou 900MHz)
   ▼
Récepteur ELRS → BetaFPV Matrix 1S (Betaflight + Bluejay ESC)
   │  protocole MSP (UART dédié)
   ▼
VTX numérique (matériel indépendant)
```

La GX10 est le point d'entrée de toute la chaîne : c'est elle qui exécute EdgeTX, gère les
modèles, et émet la liaison ELRS reçue ensuite par la Matrix 1S.

---

## 5. Sources

- [Review complète RadioMaster GX10 — Oscar Liang](https://oscarliang.com/radiomaster-gx10/)
- [Fiche produit n-factory.de (version EU LBT)](https://n-factory.de/RadioMaster-GX10-ELRS-Radio-Controller-EU-LBT-Grey)
- [Présentation we are fpv (FR)](https://www.wearefpv.fr/radiomaster-gx10-gx10-max-20261111/)
- [Fiche hobbyrc.co.uk](https://www.hobbyrc.co.uk/radiomaster-gx10-transmitter)
- [Fiche drone-fpv-racer.com](https://www.drone-fpv-racer.com/en/radiomaster-gx10-elrs-radio-controller-16578-84978.html)
- [Comparatif GX10 vs GX10 MAX vs Zorro — studioSPORT](https://blog.studiosport.fr/comparatif-radiomaster-gx10-vs-gx10-max-vs-zorro/amp/)
