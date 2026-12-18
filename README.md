# Projet FPV

Dépôt regroupant les firmwares et outils open-source de mon stack FPV.

## VTX numérique

Ce dépôt ne fige pas de VTX numérique spécifique (ex: ArtLink, OpenIPC, HDZero, Walksnail) :
chaque pilote peut utiliser le matériel de son choix. Seules deux conventions sont requises
pour l'intégration avec le contrôleur de vol :

- **Broche physique** : la VTX se connecte à un port UART dédié du FC (TX/RX), distinct du port
  utilisé par le récepteur ELRS.
- **Protocole** : communication via **MSP** (MultiWii Serial Protocol) entre le FC et la VTX,
  permettant l'affichage OSD et la configuration à distance, indépendamment du fabricant.

## Dossiers du monorepo

Depuis le 18/12/2026, ce dépôt est un **monorepo** : les 7 projets ci-dessous ne sont plus des
sous-modules Git, mais des dossiers ordinaires de ce dépôt, snapshotés à une version stable précise
(voir `SOURCES-MONOREPO.md` pour le détail, les remotes `upstream-*` et la procédure de mise à
jour).

| Dossier | Dépôt officiel | Rôle | Version (stable, `dev`) |
|---|---|---|---|
| `edgetx` | EdgeTX/edgetx | Firmware radio (Radiomaster GX10) | v2.12.6 |
| `elrs` | ExpressLRS/ExpressLRS | Lien radio 2.4GHz / 868MHz | 4.1.0 |
| `betaflight` | betaflight/betaflight | Firmware contrôleur de vol | 2026.12.2 |
| `bluejay` | bird-sanctuary/bluejay | Firmware ESC (BetaFPV Matrix 1S) | v0.21.0 |
| `am32` | am32-firmware/AM32 | Firmware ESC (matériel futur) | v2.22 |
| `betaflight-configurator` | betaflight/betaflight-configurator | Outil de configuration Betaflight | 2026.12.2 |
| `blackbox-log-viewer` | betaflight/blackbox-log-viewer | Analyse des logs de vol | 2025.12.1 |

Clonage (un simple clone suffit désormais, plus besoin de `--recurse-submodules`) :
```bash
git clone --branch dev https://github.com/neodio86/PIDouPILOU.git
```

**Remarque** : la branche `test` de ce même dépôt suit les mêmes 7 projets, mais en versions
bêta/plus récentes (ex: EdgeTX v3.0.0-rc1, ELRS 4.2.0-RC1) — voir `SOURCES-MONOREPO.md` sur cette
branche pour le détail.
