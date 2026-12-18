# Le mixeur — manches → canaux de sortie

**Rôle :** transformer, en continu, les positions des manches/potentiomètres/interrupteurs en
valeurs de canaux de sortie (1 à 32), en appliquant courbes, mixages, limites et fonctions
spéciales du modèle — le calcul central entre "l'entrée pilote" et "la trame RF envoyée au module".

**Mécanisme clé (tracé dans `tasks/mixer_task.cpp`, `mixer_scheduler.cpp`, `mixer.cpp`) :**

1. Le mixeur vit dans sa **propre tâche RTOS** (`mixerTask()`, créée par `mixerTaskInit()`), **pas**
   dans la boucle d'interface.
2. **Pas de minuteur fixe** : la tâche attend une **notification RTOS**
   (`mixerSchedulerWaitForTrigger`), envoyée par `mixerSchedulerISRTrigger()`, elle-même déclenchée
   par le pilote du module RF **quand celui-ci a fini d'émettre sa trame précédente**
   (`mixerSchedulerSetPeriod` reçoit la période depuis le pilote de module). **C'est le protocole RF
   qui dicte la cadence du mixeur**, pas l'inverse — pour une ELRS en paquet rapide, le mixeur
   recalcule plus souvent que pour un protocole plus lent.
3. À chaque réveil, `doMixerCalculations()` : lecture ADC (`getADC()`) → lecture interrupteurs
   (`getSwitchesPosition()`) → `evalMixes(tick10ms)`.
4. `evalMixes()` (`mixer.cpp`) : transition de **flight mode** (fondu si configuré) → lignes de
   mixage du modèle (`evalFlightModeMixes`) → **puis** fonctions spéciales (`evalFunctions`,
   explicitement **après** le mixage mais **avant** les limites — certaines fonctions comme un
   interrupteur de sécurité doivent voir les canaux déjà mixés) → `applyLimits()` → remplit
   `channelOutputs[]`.
5. Retour dans `mixerTask()` : `pulsesSendChannels()` est appelé immédiatement — jonction vers la
   fiche 21 (chaîne ELRS).

**Fichiers/fonctions à connaître :**
- `tasks/mixer_task.cpp` — création et boucle de la tâche.
- `mixer_scheduler.cpp` — déclenchement par le module RF.
- `mixer.cpp::evalMixes()` — le calcul lui-même.

**À savoir pour travailler dedans :**
- Un retard/décalage de mixage à investiguer en premier lieu côté **module RF** (il dicte le
  timing), pas côté tâche mixeur elle-même.
- Ordre fonctions-spéciales vs limites = piège classique si on ajoute une fonction qui dépend des
  valeurs déjà écrêtées : elle verra les valeurs **avant** écrêtage, pas après.

**Détail complet :** `edgetx.md` section 3.
