# Fiche fork — Blackbox-log-viewer

> Source : rapport d'investigation détaillé produit par un agent dédié cette session, citations
> file:line systématiques (`flightlog_parser.js`, `flightlog_fielddefs.js`, `graph_config.js`,
> vérification croisée avec `betaflight/src/main/blackbox/blackbox.c` et le code vendorisé dans
> Betaflight-configurator).

## 1. Identité

| Champ | Valeur | Source |
|---|---|---|
| Nom | « Blackbox Explorer » (interne : `betaflight-blackbox-explorer`) | `package.json:1-6` |
| Dépôt officiel | `betaflight/blackbox-log-viewer` | `SOURCES-MONOREPO.md` |
| Version snapshotée | `2025.12.1` | `SOURCES-MONOREPO.md`, `package.json:6` |
| Licence | GPL-3.0 | `package.json:22` |
| Stack | Vite + **jQuery/Bootstrap** (pas de framework moderne React/Vue/Angular), three.js vendorisé en script classique | `package.json`, `index.html:3267` |
| Plateforme | Web app / **PWA** (en ligne et hors ligne), pas d'Electron trouvé | `vite.config.js:17-45`, `README.md` |

## 2. Rôle fonctionnel

Charge et rejoue dans le navigateur les logs Blackbox enregistrés par Betaflight. Visualisations
confirmées : graphiques multi-champs configurables, lecture vidéo de vol synchronisée, carte GPS
(Leaflet), vue 3D du drone (three.js), analyse spectrale/FFT des vibrations gyro, export vidéo WebM/
CSV/GPX, chronomètre de tours.

## 3. Format de log lu — vérifié en détail

Module principal : `src/flightlog_parser.js` (2065 lignes) + `src/datastream.js` + `src/decoders.js`.
- **4 types de firmware reconnus** : Baseflight, Cleanflight, Betaflight, **et INAV** — le parseur
  n'est donc pas strictement limité à Betaflight.
- **Format versionné** : champ d'en-tête `"Data version"` (`dataVersion`), qui change l'algorithme de
  décodage utilisé (`readTag8_4S16_v1` vs `v2` selon que `dataVersion < 2`).
- Encodage par prédicteurs (valeur précédente, ligne droite, minthrottle, coordonnées GPS home, etc.)
  combinés à plusieurs schémas d'encodage (variable-byte signé/non signé, tag8-8svb, tag2-3s32,
  tag8-4s16, null).
- Table de traduction des noms de champs historiques vers les noms modernes (ex.
  `gyroData* → gyroADC*`).
- Masque de champs désactivables qui **diffère selon que le firmware Betaflight est ≥ 2026.12.0 ou
  non** (deux jeux de bits distincts) — preuve d'un suivi fin des versions de format.

**Champs ESC (RPM/température)** : champ natif `eRPM[n]` (par moteur), plus des modes de debug
dédiés `ESC_SENSOR`, `ESC_SENSOR_RPM`, `ESC_SENSOR_TMP`, `DSHOT_RPM_TELEMETRY`, `DSHOT_RPM_ERRORS` —
mais ESC_SENSOR_RPM/TMP transitent par le canal générique `debug[0..7]`, pas par des champs dédiés
nommés nativement (sauf `eRPM[n]`).

**Champs liaison radio (RSSI/LQ/CRSF/ELRS)** — confirmés avec échelles dédiées :
- Tout champ `^rssi.*` reçoit une échelle 0-100 automatique.
- Mode debug `RX_TIMING` → `debug[6]` = LQ.
- Mode debug `GHST` (protocole Ghost) → RSSI et LQ en %.
- Mode debug **`RX_EXPRESSLRS_SPI`** → Uplink LQ, RSSI, SNR explicitement nommés.
- Mode debug `RX_EXPRESSLRS_PHASELOCK` → décalage de phase.
- Modes `CRSF_LINK_STATISTICS_UPLINK/PWR/DOWN` listés parmi les modes de debug reconnus.
- `SERIALRX_PROVIDER` reconnaît explicitement `"CRSF"` et `"GHST"` comme protocoles récepteur.

## 4. Points de croisement avec le reste du monorepo (confirmés)

### → Betaflight — format défini côté firmware, suivi précis des versions
Le champ `eRPM` écrit par le firmware (`betaflight/src/main/blackbox/blackbox.c`, condition
`MOTOR_1_HAS_RPM`) correspond exactement au champ `eRPM[n]` reconnu côté viewer. Le format est
versionné des deux côtés (`"Data version"` lu par le viewer, `"H Data version:2"` écrit par le
firmware — confirmé dans la fiche Betaflight).

### → AM32 / Bluejay — lien indirect, via Betaflight
Le viewer sait afficher le RPM par moteur (`eRPM[n]`) et reconnaît des canaux de debug ESC dédiés —
données typiquement produites par AM32/Bluejay via leur télémétrie DShot bidirectionnelle/EDT
(documentée dans leurs fiches respectives) et relayées dans le blackbox par Betaflight. **Aucune
mention directe d'« AM32 » ou « Bluejay »** dans le code du viewer — le lien passe entièrement par le
protocole de télémétrie ESC générique que Betaflight enregistre.

### → EdgeTX / ELRS — lien confirmé, via les modes de debug CRSF/ELRS
Le viewer peut tracer RSSI/LQ en graphes dédiés dès que le `debug_mode` du firmware Betaflight est
réglé sur `RX_EXPRESSLRS_SPI` ou les variantes CRSF/GHST listées ci-dessus — donc la même télémétrie
de liaison documentée côté EdgeTX (section 4.3 d'`edgetx.md`) peut être **rejouée après coup** dans ce
viewer, à condition que Betaflight ait été configuré pour écrire ces champs de debug dans son log.
Aucune référence au code EdgeTX lui-même — le lien se fait uniquement via le protocole CRSF/ELRS tel
que documenté côté firmware récepteur.

### → Betaflight-configurator — code vendorisé/porté, pas qu'un simple lien
Confirmé dans les deux sens (voir aussi fiche Betaflight-configurator) : Betaflight-configurator
contient une copie **portée** du code de ce viewer (`src/js/blackbox/decoders.ts`,
`datastream.ts`, `fft.ts`, `chirp_bbl_parser.ts`, chaque fichier commentant explicitement « Ported
from betaflight-blackbox-log-viewer »), et un onglet complet « vendorisant » l'app Vue du viewer
(`BlackboxViewerTab.vue`). **Conséquence pour ce monorepo** : le dossier `blackbox-log-viewer/`
autonome et la copie portée dans `betaflight-configurator/` sont potentiellement deux versions
désynchronisées du même code de parsing — un point à surveiller si l'un des deux évolue sans l'autre.

## 5. Particularités notables

- Formats de fichiers acceptés : `.bbl/.bfl` (natif), `.txt`, `.cfl` (Cleanflight), `.log`, vidéos
  (`.avi/.mov/.mp4/.mpeg` pour la synchronisation), `.json` (configurations d'espace de travail),
  `.csv` (import de spectres séparé).
- Support explicite d'**INAV** comme firmware alternatif reconnu par le parseur, en plus de
  Baseflight/Cleanflight/Betaflight — seul endroit du monorepo où INAV apparaît.
- Rendu 3D via three.js vendorisé en script classique (hors npm), séparé du reste du build Vite.
