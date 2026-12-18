# PIDouPILOU (branche `dev`) — monorepo (conversion depuis les submodules)

Le 18/12/2026, les 7 submodules Git ont été remplacés par un **monorepo** : le code de chaque
projet est maintenant copié directement en sous-dossier de ce dépôt (snapshot à la version qui
était pinnée en submodule), via `git subtree --squash`. Plus de `.gitmodules`, plus de gitlinks —
chaque dossier est un dossier ordinaire versionné dans l'historique de PIDouPILOU.

**Cette branche (`dev`) suit les versions stables** de chaque projet (contrairement à `test`, qui
suit des versions plus récentes/bêta — voir `SOURCES-MONOREPO.md` sur la branche `test`).

**Pourquoi ce changement :** un seul dépôt à cloner, pas de `git submodule update --init`, pas de
synchronisation séparée par sous-projet.

**Ce qui est conservé :** un remote Git nommé `upstream-<projet>` par projet, pointant vers le
dépôt officiel — pour pouvoir récupérer leurs futures mises à jour sans revenir aux submodules.
Ces remotes sont partagés avec la branche `test` (un remote est une propriété du dépôt local, pas
d'une branche), donc déjà présents si vous avez déjà converti `test`.

## Les 7 projets, version snapshotée et remote associé

| Dossier | Dépôt officiel | Remote local | Version snapshotée (stable) | Commit |
|---|---|---|---|---|
| `am32/` | am32-firmware/AM32 | `upstream-am32` | v2.22 | `3863f9d` |
| `betaflight/` | betaflight/betaflight | `upstream-betaflight` | 2026.12.2 | `f2dcc02` |
| `betaflight-configurator/` | betaflight/betaflight-configurator | `upstream-betaflight-configurator` | 2026.12.2 | `9ed9a74` |
| `blackbox-log-viewer/` | betaflight/blackbox-log-viewer | `upstream-blackbox-log-viewer` | 2025.12.1 | `a054082` |
| `bluejay/` | bird-sanctuary/bluejay | `upstream-bluejay` | v0.21.0 | `93bf3e1` |
| `edgetx/` | EdgeTX/edgetx | `upstream-edgetx` | v2.12.6 | `d218bfe` |
| `elrs/` | ExpressLRS/ExpressLRS | `upstream-elrs` | 4.1.0 | `a9d4a9c` |

(Ce sont exactement les mêmes versions que celles qui étaient pinnées en submodule avant la
conversion — aucune mise à jour de version n'a eu lieu pendant l'opération. Notez que 4 des 7
projets — am32, betaflight, betaflight-configurator, blackbox-log-viewer — sont pinnés sur les
**mêmes commits** que la branche `test` ; seuls edgetx, elrs et bluejay diffèrent entre les deux
branches, `dev` suivant leurs versions stables et `test` leurs versions bêta/plus récentes.)

## Comment récupérer une mise à jour d'un projet plus tard

Exemple pour mettre à jour `edgetx/` vers un nouveau tag stable `vX.Y.Z` :

```sh
git fetch --depth 1 upstream-edgetx vX.Y.Z
git subtree pull --prefix=edgetx upstream-edgetx vX.Y.Z --squash
```

Cela crée un nouveau commit squashé remplaçant le contenu de `edgetx/` par la nouvelle version,
sans toucher au reste du dépôt. Répéter par projet, au besoin. Penser à mettre à jour la ligne
correspondante du tableau ci-dessus après coup.

## Ce qui a changé par rapport aux submodules

- Un `git clone` seul suffit maintenant — plus de `git submodule update --init --recursive`.
- Les 7 projets n'ont **plus leur historique Git propre** dans ce dépôt : chaque ajout/mise à jour
  est un unique commit squashé (snapshot), pas tout l'historique de commits du projet source.
  L'historique complet reste consultable sur le dépôt officiel de chaque projet si besoin.
- Un changement local dans un de ces dossiers (patch, bugfix) est un commit **normal** de
  PIDouPILOU, comme pour n'importe quel autre fichier du dépôt — plus besoin de gérer un dépôt
  submodule séparé pour ça.
- **Point de vigilance** (vécu sur la branche `test`, cf. son `EDGETX-BUGS.md`) : la conversion
  (`git submodule deinit -f` puis `git subtree add`) efface tout changement non commité qui
  existait dans le répertoire de travail d'un submodule. Sur `dev`, les 7 submodules n'étaient
  **pas initialisés** au moment de la conversion (aucun fichier de travail), donc aucun risque de
  perte ici.
