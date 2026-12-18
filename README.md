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
sous-modules Git, mais des dossiers ordinaires de ce dépôt, snapshotés à une version précise (voir
`SOURCES-MONOREPO.md` pour le détail, les remotes `upstream-*` et la procédure de mise à jour).

| Dossier | Dépôt officiel | Rôle |
|---|---|---|
| `edgetx` | EdgeTX/edgetx | Firmware radio (Radiomaster GX10) |
| `elrs` | ExpressLRS/ExpressLRS | Lien radio 2.4GHz / 868MHz |
| `betaflight` | betaflight/betaflight | Firmware contrôleur de vol |
| `bluejay` | bird-sanctuary/bluejay | Firmware ESC (BetaFPV Matrix 1S) |
| `am32` | am32-firmware/AM32 | Firmware ESC (matériel futur) |
| `betaflight-configurator` | betaflight/betaflight-configurator | Outil de configuration Betaflight |
| `blackbox-log-viewer` | betaflight/blackbox-log-viewer | Analyse des logs de vol |

Clonage (un simple clone suffit désormais, plus besoin de `--recurse-submodules`) :
```bash
git clone --branch test https://github.com/neodio86/PIDouPILOU.git
```
