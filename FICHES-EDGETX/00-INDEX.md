# Classeur EdgeTX — fiches par zone

Référence de travail rapide, synthétique, pour coder dans le firmware EdgeTX (dossier `edgetx/` du
monorepo PIDouPILOU, ex-submodule — voir `SOURCES-MONOREPO.md` — branche `test`, version
`v3.0.0-rc1` "Milky Way"). Chaque fiche condense ce qui est déjà **vérifié
par lecture de code** dans `edgetx.md` (qui reste la version complète, inchangée, avec le détail
ligne par ligne). En cas de doute sur un point, se reporter à la section d'`edgetx.md` indiquée en
bas de chaque fiche.

Format de chaque fiche : **Rôle** → **Mécanisme clé** → **Fichiers/fonctions à connaître** →
**À savoir pour travailler dedans** → **Détail complet**.

## Zones de `radio/src/` (architecture, une par dossier)

| # | Fiche | Zone |
|---|---|---|
| 01 | [boards](01-boards.md) | Définitions matérielles par carte électronique |
| 02 | [targets](02-targets.md) | Sélection et code par appareil commercialisé |
| 03 | [drivers](03-drivers.md) | Pilotes de puces génériques |
| 04 | [hal](04-hal.md) | Couche d'abstraction matérielle |
| 05 | [gui](05-gui.md) | Interface utilisateur (mono/couleur) |
| 06 | [pulses](06-pulses.md) | Protocoles RF, émission |
| 07 | [io](07-io.md) | Reflashage de modules/récepteurs externes |
| 08 | [telemetry](08-telemetry.md) | Décodage télémétrie reçue |
| 09 | [storage](09-storage.md) | Modèles et réglages (YAML) |
| 10 | [tasks](10-tasks.md) | Tâches RTOS |
| 11 | [os](11-os.md) | Abstraction OS temps réel (triple implémentation) |
| 12 | [lua](12-lua.md) | Moteur de scripts utilisateur |
| 13 | [bootloader](13-bootloader.md) | Programme de démarrage, avant le firmware |
| 14 | [thirdparty](14-thirdparty.md) | Bibliothèques externes vendorisées |
| 15 | [tests](15-tests.md) | Tests unitaires (simulateur uniquement) |
| 16 | [fonts](16-fonts.md) | Polices embarquées |
| 17 | [bitmaps](17-bitmaps.md) | Images par résolution d'écran |
| 18 | [translations](18-translations.md) | Traductions |
| 19 | [logique-metier-racine](19-logique-metier-racine.md) | Les 46 fichiers `.cpp` racine |

## Flux transverses (traversent plusieurs zones)

| # | Fiche | Flux |
|---|---|---|
| 20 | [mixeur](20-mixeur.md) | Manches → canaux de sortie |
| 21 | [chaine-elrs-telemetrie](21-chaine-elrs-telemetrie.md) | Canaux → module RF, et retour télémétrie |
| 22 | [sequence-boot](22-sequence-boot.md) | Mise sous tension → opérationnel → extinction |

## Autres documents du dépôt (rôles distincts, ne pas confondre)

- `edgetx.md` — version complète et détaillée, avec le code source cité, l'historique des
  corrections, et toute nuance/exception trouvée en lisant les fichiers en entier.
- `EDGETX-ANALYSE.md` — vue d'ensemble du dépôt (tailles, grandes fonctions).
- `EDGETX-ARBRE.md` — arbre du dépôt dossier par dossier, pertinence pour le setup GX10 + ELRS.
- `FAMILLE-EDGETX.md` — comparatif matériel entre les 62 appareils supportés.
- `EDGETX-BUGS.md` — bugs confirmés dans le code (ex: `HARWARE_TOUCH`).
