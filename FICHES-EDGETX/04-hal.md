# `hal/` — Couche d'abstraction matérielle

**Rôle :** permettre au reste du firmware (mixeur, GUI, stockage...) d'appeler une fonction
générique (« lis l'IMU », « lis un switch ») sans jamais savoir quelle puce ou quelle carte exécute
réellement l'appel.

**Mécanisme clé :**
- Chaque fichier (`imu.cpp`, `switch_driver.cpp`, `adc_driver.cpp`, `module_port.cpp`) définit une
  interface **stable**, implémentée différemment par chaque carte.
- `hal/eeprom/` est la seule partie qui sert encore une fonction matérielle directe : stockage
  non-volatile des radios sans carte SD (ancien format EEPROM).

**Fichiers/fonctions à connaître :**
- `hal/imu.cpp::imuDetect(candidates[], count)` — essaie chaque candidat dans l'ordre, retourne le
  `read` du premier qui répond à `init(bus, addr)`.

**À savoir pour travailler dedans :**
- C'est la **frontière** à respecter : du code "métier" (mixeur, GUI) ne doit jamais inclure
  directement un header de `drivers/` ou de `boards/` — toujours passer par `hal/`.
- Pour ajouter un nouveau type de capteur générique, créer l'interface ici avant d'écrire le driver
  concret.

**Détail complet :** `edgetx.md` section 1.4.
