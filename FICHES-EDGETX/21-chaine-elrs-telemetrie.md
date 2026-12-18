# La chaîne vers ELRS (et retour télémétrie)

**Rôle :** acheminer les valeurs de canaux calculées par le mixeur jusqu'au module RF interne
(ELRS), sous la forme du protocole attendu, et ramener en sens inverse les trames de télémétrie
reçues du drone.

**Mécanisme clé (tracé dans `pulses/pulses.cpp`, `pulses/crossfire.cpp`, `telemetry/telemetry.cpp`) :**

1. **Fait vérifié et notable : EdgeTX n'a aucun pilote nommé "ELRS"/"ExpressLRS"**. Le protocole
   sélectionné pour un module ELRS est `PROTOCOL_CHANNELS_CROSSFIRE`, qui instancie `CrossfireDriver`
   (`pulses/crossfire.cpp`). ELRS est pris en charge **parce qu'il implémente lui-même le protocole
   CRSF (Crossfire)** côté firmware ELRS — EdgeTX ne distingue pas TBS Crossfire d'ELRS à ce niveau,
   il parle juste "CRSF" à l'UART du module interne.
2. **Émission** : `pulsesSendChannels()` (appelé depuis `mixerTask()`, fiche 20) boucle sur les
   modules et appelle `pulsesSendNextFrame()`, qui : (a) vérifie/instancie le bon pilote de
   protocole selon la config modèle, (b) vérifie que la trame précédente est bien partie
   (`drv->txCompleted`), (c) construit la trame via `drv->sendPulses(ctx, buffer, channelOutputs +
   offset, 16 canaux)` — `CrossfireDriver.sendPulses = crossfireSendPulses`.
3. **Retour télémétrie** : interruption UART → `telemetryFrameTrigger_ISR()` → `_poll_frame()`
   (`telemetry/telemetry.cpp`) → copie le buffer UART brut reçu du module → appelle
   `drv->processFrame` (= `crossfireProcessFrame`), qui alimente un buffer de trame par module
   (`rxBuffer`/`rxBufferCount`). C'est ce chemin qui fait remonter RSSI, tension batterie, GPS, etc.
   vers l'affichage télémétrie de la radio.

**Fichiers/fonctions à connaître :**
- `pulses/pulses.cpp::pulsesSendNextFrame()/pulsesSendChannels()`.
- `pulses/crossfire.cpp::CrossfireDriver`.
- `telemetry/telemetry.cpp::_poll_frame()/telemetryFrameTrigger_ISR()`.

**À savoir pour travailler dedans :**
- Pour tout problème ELRS (lien RF, télémétrie manquante), chercher "crossfire"/"CRSF" dans le
  code, jamais "elrs" — un `grep -i elrs` ne trouvera rien d'utile côté EdgeTX.
- Émission/réception sont deux chemins symétriques mais **séparés** (`sendPulses` vs
  `processFrame`) — un bug d'un côté n'implique pas forcément l'autre.
- `pulsesStart()` (début réel de l'émission) n'intervient qu'à la toute fin de la séquence de boot
  (fiche 22, point 3i) — pas au tout début.

**Détail complet :** `edgetx.md` section 4.
