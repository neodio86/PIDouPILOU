# Branche `test` — PIDouPILOU

## Rôle de cette branche

Cette branche sert de **veille active** : elle rassemble la **toute dernière version disponible**
(stable ou bêta/RC) de chacun des 7 dépôts qui composent mon stack FPV. Elle permet de suivre et
d'évaluer les nouveautés avant qu'elles ne soient éventuellement intégrées à la branche `dev`
(qui, elle, ne contient que des versions stables validées).

## Contenu actuel

| Dépôt | Rôle | Version sur `test` |
|---|---|---|
| [EdgeTX](https://github.com/EdgeTX/edgetx) | Firmware radio (Radiomaster GX10) | `v3.0.0-rc1` ⚠️ bêta |
| [ExpressLRS](https://github.com/ExpressLRS/ExpressLRS) | Lien radio 2.4GHz / 868MHz | `4.2.0-RC1` ⚠️ bêta |
| [Betaflight](https://github.com/betaflight/betaflight) | Firmware contrôleur de vol (BetaFPV Matrix 1S) | `2026.12.2` ✅ stable |
| [Bluejay](https://github.com/bird-sanctuary/bluejay) | Firmware ESC (Matrix 1S actuel) | `v0.21.1-RC1` ⚠️ bêta |
| [AM32](https://github.com/am32-firmware/AM32) | Firmware ESC (matériel futur) | `v2.22` ✅ stable |
| [Betaflight-configurator](https://github.com/betaflight/betaflight-configurator) | Outil de configuration Betaflight | `2026.12.2` ✅ stable |
| [Blackbox-log-viewer](https://github.com/betaflight/blackbox-log-viewer) | Analyse des logs de vol | `2025.12.1` ✅ stable |

## Points de vigilance sur les bêtas en cours

- **EdgeTX v3.0.0-rc1** : changement majeur de version. Nouvelle UI pour les radios à écran couleur
  (nouveau menu rapide à deux niveaux, page Favoris). Compatible avec la Radiomaster GX10, mais des
  ruptures de compatibilité et changements de comportement sont à prévoir — c'est la première RC
  d'une version majeure.
- **ExpressLRS 4.2.0-RC1** : évolution mineure par rapport à la 4.1.0 stable.
- **Bluejay v0.21.1-RC1** : correctif par rapport à la v0.21.0 stable, pertinent pour la Matrix 1S.

## Brochage VTX (générique, indépendant du matériel)

- **Broche physique** : port UART dédié du contrôleur de vol, distinct du port utilisé par le
  récepteur ELRS.
- **Protocole** : MSP (MultiWii Serial Protocol), pour l'affichage OSD et la configuration à
  distance, quel que soit le fabricant de la VTX.

## Clonage

Depuis le 18/12/2026, ce dépôt est un monorepo (voir `SOURCES-MONOREPO.md`) : les 7 projets
(edgetx, elrs, betaflight, bluejay, am32, betaflight-configurator, blackbox-log-viewer) sont des
dossiers ordinaires, plus des submodules Git. Un simple clone suffit :

```bash
git clone --branch test https://github.com/neodio86/PIDouPILOU.git
```

## Relation avec les autres branches

- **`dev`** : même structure, mais uniquement des versions stables officielles — c'est la branche
  de développement du projet.
- **`heritage`** : branche de veille brute, regroupant toutes les versions disponibles des dépôts
  externes avant tri entre `dev` (stable) et `test` (bêta).
