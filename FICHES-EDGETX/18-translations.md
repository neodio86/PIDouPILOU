# `translations/` — Traductions

**Rôle :** afficher l'interface dans la langue du pilote, en limitant la taille du firmware sur le
matériel réel (mémoire flash restreinte).

**Mécanisme clé :**
- Firmware réel : **une seule langue compilée**, choisie à la configuration via la variable
  `TRANSLATIONS` (ex: `-DTRANSLATIONS=FR`) → `add_definitions(-DTRANSLATIONS_FR ...)`. Changer de
  langue nécessite de **reflasher**.
- Simulateur : compile `translations/sim/lang_*.cpp` pour **toutes** les langues, pour permettre un
  changement à la volée dans EdgeTX Companion.
- Option CMake `ALL_LANGUAGES` : permet le même changement à la volée sur firmware réel, au prix
  d'un firmware plus gros.
- `i18n/` = traductions d'interface ; `tts/` = synthèse vocale — **deux mécanismes séparés**.

**À savoir pour travailler dedans :**
- Un bug de traduction qui n'apparaît qu'en simulateur peut venir de `translations/sim/`
  spécifiquement, pas du fichier de langue utilisé sur le matériel réel.
- Ajouter une chaîne de texte à traduire implique de la reporter à la fois dans `i18n/` (texte
  écran) et, si elle est annoncée vocalement, dans `tts/`.

**Détail complet :** `edgetx.md` section 1.18.
