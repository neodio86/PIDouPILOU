# Fiche fork — Betaflight-configurator

> Source : rapport d'investigation détaillé produit par un agent dédié cette session, avec citations
> file:line systématiques (package.json, src/js/msp.ts, src/js/msp/MSPCodes.ts,
> scripts/check-msp-codes.mjs, src/components/tabs/BlackboxViewerTab.vue, ReceiverTab.vue, etc.).

## 1. Identité

| Champ | Valeur | Source |
|---|---|---|
| Dépôt officiel | `betaflight/betaflight-configurator` | `SOURCES-MONOREPO.md` |
| Version snapshotée | `2026.12.2` | `package.json:6`, `src-tauri/tauri.conf.json:4` |
| Nom interne / affiché | `betaflight-app` / « Betaflight - Configuration and management application » | `package.json:2-4` |
| Licence | GPL-3.0 | `package.json:47`, `LICENSE` |
| Stack UI | Vue 3 + Pinia + Vue Router, `@nuxt/ui` v4 + Tailwind v4 (sans SSR, pas une appli Nuxt), Vite 8 | `package.json`, `AGENTS.md` |
| Plateformes | Desktop (Tauri 2 : Windows/macOS/Linux), Web/PWA (`app.betaflight.com`), Android (Capacitor 8) — pas d'iOS trouvé | `package.json`, `src-tauri/`, `android/`, `capacitor.config.base.json` |
| Langage | TypeScript strict (seules exceptions documentées : outils de debug MSP et le renderer three.js vendorisé) | `AGENTS.md` |

## 2. Rôle fonctionnel

Application de configuration et gestion du contrôleur de vol Betaflight. Onglets confirmés dans
`src/components/tabs/` : setup (3D), ports, configuration, pid_tuning (+ bode plot), receiver,
auxiliary (modes AUX), adjustments, servos, gps, motors, osd, led-strip, failsafe, power, logging/
onboard_logging, **blackbox_viewer**, cli, presets, firmware_flasher, autotune, sensors, vtx,
flight_plan (carte + waypoints), backups, preflight, user_profile.

## 3. Protocole de communication

**MSP (MultiWii Serial Protocol)**, v1 et v2, implémenté dans `src/js/msp.ts` (898 lignes :
décodeur à états, encodage CRC8 DVB-S2 pour v2, gestion des « jumbo frames », canal CLI encapsulé)
et `src/js/msp/` (`MSPCodes.ts`, `MSPHelper.ts` — 3338 lignes d'encodage/décodage des payloads par
commande, `MSPConnector.ts`). Plage d'API supportée : **API 1.44 à 1.49**
(`src/js/data_storage.ts:22-35`).

**Transports** (`src/js/protocols/`) : WebSerial, WebUSB (dédié DFU), Web Bluetooth, et leurs
équivalents natifs Tauri (`TauriSerial/Ble/Tcp`) et Capacitor (`CapacitorSerial/Ble/Tcp`), plus
WebSocket/TCP (y compris pour un récepteur ELRS en Wi-Fi), et un mode virtuel de simulation.

## 4. Points de croisement avec le reste du monorepo (confirmés)

### → Betaflight (MSP) — couplage fort et outillé
`src/js/msp/MSPCodes.ts` est explicitement documenté comme devant « mirrorer » les en-têtes firmware
(`msp_protocol.h`, `msp_protocol_v2_common.h`, `msp_protocol_v2_betaflight.h`). Un script CI dédié,
`scripts/check-msp-codes.mjs`, **compare automatiquement ce fichier au dépôt `betaflight/betaflight`
lui-même** pour détecter toute désynchronisation — le couplage le plus étroit et le plus formalisé de
tout le monorepo entre deux forks.

### → AM32 / Bluejay — **aucun lien trouvé**
Recherche exhaustive négative : aucune occurrence de « AM32 », « Bluejay » ou « 4way » dans
`src/`/`test/`. Le code `MSP_SET_PASSTHROUGH` existe mais est marqué `// Not used`
(`MSPCodes.ts:201`). Les seules mentions BLHeli concernent des commandes DShot envoyées en vol pour
piloter des LED d'ESC BLHeli32 (`DshotCommand.ts:43-50`), sans rapport avec le flashage firmware. Le
« firmware flasher » de cette appli cible exclusivement le contrôleur de vol (DFU/STM32/ESP32), pas
les ESC. **Contrairement à l'intuition initiale, cette application ne sert donc à rien pour flasher
ou configurer AM32/Bluejay.**

### → Blackbox-log-viewer — **vendorisé, pas juste lié**
Le code du viewer est **copié directement** dans `src/blackbox-viewer/` (`flightlog.ts`,
`flightlog_parser.ts`, `grapher.ts`, `craft_2d.ts`/`craft_3d.ts`, etc.) et monté comme onglet natif
(`BlackboxViewerTab.vue`, commentaire : « Vendored blackbox-log-viewer scaffold »). Aucune mention du
dépôt externe dans le README — c'est une fusion de code, pas un lien de menu vers le projet frère.
**Conséquence pour ce monorepo** : le dossier `blackbox-log-viewer/` autonome et cette copie vendorisée
sont potentiellement deux versions désynchronisées du même outil (à confirmer dans la fiche
croisements une fois la fiche Blackbox-log-viewer disponible).

### → EdgeTX / ELRS — support du protocole récepteur seulement, pas de code partagé
Références réelles mais limitées : capacité firmware `USE_SERIALRX_CRSF` (`fc.ts:712`), un bloc dédié
au binding ELRS avec gestion de la « binding phrase » et de l'UID dans `ReceiverTab.vue`
(lignes ~137-139, 1020) et `fc.types.ts:587-589`, une cible de connexion « ELRS Wi-Fi » possible
(`connectionBookmarks.ts:69`), et une détection `isCrsfReceiver()` pour l'OSD (`osd.ts:199,279-281`).
**Aucune mention d'« EdgeTX »** nulle part dans `src/`. Le lien est donc réel (réglage de liaison
radio CRSF/ELRS dans l'UI) mais ne partage aucun code avec les dépôts EdgeTX ou ExpressLRS eux-mêmes.

## 5. Autres particularités notables

- Authentification WebAuthn (clé de sécurité) pour un système de compte utilisateur.
- Planification de mission GPS complète (Leaflet/OpenLayers + onglet `flight_plan`).
- Rendu 3D partagé (three.js) entre la visualisation d'attitude et le blackbox-viewer vendorisé.
- Génération automatique de build-options et modes debug depuis le firmware (`package.json:19-20`),
  encore un signe de synchronisation étroite et outillée avec `betaflight/betaflight`.
- Règle d'architecture imposée (`AGENTS.md` + ESLint `boundaries/dependencies`) : les composants ne
  parlent jamais directement au contrôleur de vol, seuls les stores/composables appellent MSP.
