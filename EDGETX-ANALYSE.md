# Analyse du dépôt EdgeTX

Version actuellement intégrée sur la branche `test` : **`v3.0.0-rc1`** ("Milky Way").

## 1. Qu'est-ce que ce dépôt

EdgeTX est le firmware open-source qui tourne sur ma radio **Radiomaster GX10**. C'est la pièce
centrale de mon stack FPV : c'est par elle que je configure les modèles, les courbes, les
fonctions spéciales, et que je pilote la liaison ExpressLRS vers le drone.

## 2. Classement du contenu par grande fonction

| Dossier | Taille | Rôle |
|---|---|---|
| `radio/` | 334 Mo | **Le firmware lui-même** — code C/C++ qui tourne sur le STM32 H7 de la radio |
| `companion/` | 35 Mo | **EdgeTX Companion** — application desktop (Qt) pour sauvegarder, éditer et simuler les modèles sur PC |
| `docs/` | 29 Mo | Documentation technique (build, hardware, mods, contribution) + assets (images) |
| `web/` | 504 Ko | Composants web (probablement liés à EdgeTX Buddy / flashage via navigateur) |
| `tools/` | 444 Ko | Scripts utilitaires de développement |
| `cmake/` | 128 Ko | Modules de build CMake |

**Commentaire :** à elle seule, `radio/` (le firmware embarqué) représente plus de 85 % du poids
du dépôt. C'est cohérent — un firmware radio gère énormément de matériel différent (dizaines de
cibles STM32, écrans, capteurs tactiles, modules RF).

## 3. Détail de `radio/` (le firmware)

| Sous-dossier | Taille | Rôle |
|---|---|---|
| `radio/src/` | 333 Mo | Code source principal du firmware |
| `radio/util/` | 448 Ko | Utilitaires (génération d'images, outils de build spécifiques) |
| `radio/data/` | 56 Ko | Données embarquées (ex: paramètres par défaut) |

Dans `radio/src/`, on trouve une organisation par domaine fonctionnel : gestion des entrées
analogiques (`analogs.cpp`), audio (`audio.cpp`), Bluetooth (`bluetooth.cpp`), interface CLI
(`cli.cpp`), courbes de réglage (`curves.cpp`), structures de données des modèles
(`datastructs_model.cpp`), bootloader, et support de multiples cartes (`boards/`).

## 4. Composition par langage (approximatif)

| Langage | Fichiers trouvés | Usage |
|---|---|---|
| C / C++ (`.cpp`, `.h`, `.c`) | 4 787 | Firmware + Companion — l'essentiel du projet |
| Python (`.py`) | 231 | Scripts de build, génération, tests |
| Lua (`.lua`) | 3 | Scripts embarqués/exemples pour les widgets radio |

**Commentaire :** c'est un projet massivement C/C++, logique pour du firmware embarqué temps réel
sur microcontrôleur — peu de place pour des langages haut niveau à part l'outillage de build
(Python).

## 5. Ce que change la version actuelle (`v3.0.0-rc1`)

- Nouvelle UI pour les radios à écran couleur (nouveau menu rapide à deux niveaux, page Favoris).
- Version majeure : ruptures de compatibilité possibles avec les réglages existants.
- Toujours en phase de release candidate — pas encore recommandée pour un usage en vol sans test
  préalable (c'est justement pourquoi elle est ici, sur `test`, et pas sur `dev`).

## 6. Pertinence pour mon matériel (Radiomaster GX10)

La GX10 est une radio à écran couleur sur STM32 H7 — exactement la catégorie de matériel ciblée
par la refonte d'UI de la 3.0. Le support matériel de la GX10 est déjà présent dans le firmware
(ajouté en 2.12.x), donc aucun blocage matériel attendu, seulement une période d'adaptation à la
nouvelle navigation.

## 7. Point de vigilance

Le dossier `companion/` (35 Mo) n'est probablement pas utile si je ne me sers pas d'EdgeTX
Companion sur PC pour éditer mes modèles — si je configure tout directement depuis la radio, ce
sous-ensemble du dépôt est du poids "mort" dans mon intégration. À garder en tête si je cherche à
alléger davantage le dépôt plus tard.
