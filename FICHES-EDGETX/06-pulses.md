# `pulses/` — Protocoles RF, côté émission

**Rôle :** transformer les valeurs de canaux calculées par le mixeur en trame électrique conforme
au protocole attendu par le module RF installé (interne ou externe).

**Mécanisme clé :**
- Un pilote par protocole : `struct etx_proto_driver_t` (champs `protocol`, `init`, `deinit`,
  `sendPulses`, `processData`, `processFrame`, `onConfigChange`, `txCompleted`).
- Sélection dynamique selon la configuration du modèle (`getRequiredProtocol()`).
- **Fait vérifié et notable : aucun pilote nommé "ELRS"/"ExpressLRS"**. Un module ELRS utilise
  `CrossfireDriver` (protocole `PROTOCOL_CHANNELS_CROSSFIRE`) car ELRS implémente lui-même le
  protocole CRSF/TBS-Crossfire côté firmware ELRS. EdgeTX ne distingue pas TBS Crossfire d'ELRS à
  ce niveau.
- Appelé depuis `pulsesSendChannels()` (voir mixeur, fiche 20).

**Fichiers/fonctions à connaître :**
- `pulses/pulses.cpp` — `pulsesSendNextFrame()`, `pulsesSendChannels()`.
- `pulses/crossfire.cpp` — `CrossfireDriver`, `crossfireSendPulses`.

**À savoir pour travailler dedans :**
- Pour tout ce qui touche ELRS côté radio, chercher dans `crossfire.cpp`, jamais un fichier "elrs".
- Détail complet du flux dans la fiche transverse 21 (chaîne vers ELRS + retour télémétrie).

**Détail complet :** `edgetx.md` section 1.6 et section 4.
