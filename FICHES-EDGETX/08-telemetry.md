# `telemetry/` — Décodage de la télémétrie reçue

**Rôle :** faire remonter jusqu'à l'affichage et aux alarmes de la radio les données envoyées en
retour par le récepteur/drone (RSSI, tension batterie, GPS, etc.).

**Mécanisme clé :**
- Interruption UART → `telemetryFrameTrigger_ISR()` → réveille `_poll_frame()`
  (`telemetry/telemetry.cpp`) → appelle `drv->processFrame` du pilote de protocole actif (ex:
  `crossfireProcessFrame`) → décode la trame brute en valeurs de capteurs, remplit
  `rxBuffer`/`rxBufferCount` par module.

**Fichiers/fonctions à connaître :**
- `telemetry/telemetry.cpp` — `_poll_frame()`, `telemetryFrameTrigger_ISR()`.

**À savoir pour travailler dedans :**
- Symétrique côté réception de `pulses/` (émission, fiche 06). Un problème de RSSI/tension qui ne
  remonte pas se trace ici, côté `processFrame`, pas côté mixeur.
- Détail complet du flux dans la fiche transverse 21.

**Détail complet :** `edgetx.md` section 1.8 et section 4.
