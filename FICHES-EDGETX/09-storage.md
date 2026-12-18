# `storage/` — Modèles et réglages

**Rôle :** lire et écrire sur la carte SD la configuration de la radio (`radio.yml`) et celle de
chaque modèle (un fichier `.yml` par modèle), en YAML lisible et versionnable.

**Mécanisme clé :**
- `storage/yaml/yaml_parser.cpp` — parseur YAML "maison" (pas de dépendance externe).
- `storage/yaml/yaml_tree_walker.cpp` — parcourt la structure.
- **Fait notable** : chaque appareil/famille a son **propre**
  `yaml_datastructs_<cible>.cpp` décrivant le schéma exact de sérialisation (gx10, pa01, pl18, st16,
  x9e...) — une seule version de `get_modeldata_nodes()` existe dans le binaire final (même
  principe de sélection par cible qu'en `targets/`, fiche 02).
- `storageReadRadioSettings()` — chargée dès le démarrage, avant tout le reste (fiche 22).

**Fichiers/fonctions à connaître :**
- `storage/sdcard_yaml.cpp::readModelYaml()` — appelle `get_modeldata_nodes()`, puis un
  `YamlTreeWalker` parcourt l'arbre en lisant le `.yml` et **écrit directement dans le buffer
  mémoire brut** (`g_model` casté en octets) — pas d'étape de désérialisation générique
  intermédiaire : le schéma par cible EST le code qui sait où écrire chaque valeur en mémoire.

**À savoir pour travailler dedans :**
- Pour ajouter/modifier un champ de modèle sauvegardé, il faut modifier le
  `yaml_datastructs_<cible>.cpp` **de la cible concernée** — un changement dans le fichier gx10 ne
  touche aucun autre appareil.
- Le format YAML est écrit directement en mémoire, donc une incohérence de schéma peut corrompre
  `g_model` silencieusement plutôt que lever une erreur de parsing propre.

**Détail complet :** `edgetx.md` section 1.9.
