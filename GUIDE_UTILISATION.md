# Manuel d'utilisation — NeuroReadiness 90s

## 1. Rôle de l'application
**NeuroReadiness 90s** est une PWA de métrologie neuro-cognitive matinale combinant en 90 secondes un test de vigilance psychomotrice (**NASA PVT-B**) et un test exécutif d'inhibition (**Stroop Dynamique Incongruent**), avec calcul de **Readiness Z-Score** sur 28 jours et synchronisation vers **Intervals.icu**.

## 2. Démarrage rapide
1. Ouvrez `⚙️ API & Macro` en haut à droite pour configurer votre **Athlete ID**, votre **Clé API** Intervals.icu et vos champs Wellness personnalisés.
2. Vérifiez le badge en haut à gauche : l'écran doit être verrouillé à haute fréquence (`⚡ 90 Hz VERROUILLÉ` ou `120 Hz`).
   - Si le badge indique `⚠️ 60 Hz (BRIDÉ ÉCO)`, désactivez l'économiseur d'énergie Android, cliquez sur **⚡ Forcer 90/120Hz via MacroDroid**, ou utilisez **Ignorer (60Hz)** en secours.
3. Placez le pouce à **5 mm de l'écran** dans votre posture matinale habituelle (après HRV & Handgrip) et appuyez sur **DÉMARRER LE PROTOCOLE (90s)**.

## 3. Fonctionnalités & Protocole "Combo 90s"
- **Sonde de rafraîchissement (Hz)** : mesure en continu via `requestAnimationFrame` le temps par trame (`ms/trame`) afin de garantir une horloge stimulus fiable.
- **Phase 1 — NASA PVT-B (60 s par défaut)** :
  - Des stimuli apparaissent après un intervalle inter-stimulus (ISI) aléatoire de **1,5 à 3,5 s**.
  - Tapez dès l'apparition du compteur ; tout temps de réaction **> 355 ms** est compté comme un **Lapse**, et tout appui anticipé comme un **Faux départ**.
- **Phase 2 — Stroop Dynamique Incongruent (30 s par défaut)** :
  - Un mot de couleur est affiché dans une encre incongruente ; sélectionnez la **couleur de l'encre** sur le pavé 2×2 (les 4 boutons sont mélangés à chaque essai pour bloquer l'automatisme spatial).
- **Bilan Cortical du Jour** :
  - **Readiness Z-Score** : score composite `0.6 × Z(1/RT PVT) + 0.4 × Z(-Stroop IES)` calculé dès que l'historique contient au moins 3 séances (fenêtre glissante 28 jours).
  - **Métriques affichées** : `PVT-B Médian (ms)`, `Vitesse 1/RT (s⁻¹)`, `Lapses (>355ms) / Faux`, `Stroop IES (ms)` (Inverse Efficiency Score) et `Précision Stroop (%)`.

## 4. Réglages, Automatisation & Exports
- **Connexion Intervals.icu (`neuro_cfg`)** :
  - **Custom Wellness Fields** par défaut : `PvtMedian,PvtLapses,StroopIES,CognitiveZ`.
  - Option **Comments** (`oui`/`non`) pour publier un résumé détaillé `[Neuro XXHz]` dans les commentaires du jour.
  - Bouton **🔄 Renvoyer vers Intervals.icu** sur l'écran des résultats en cas de perte réseau.
- **Automatisation MacroDroid** :
  - Webhook ouverture (`http://127.0.0.1:8765/perf_on`) déclenché au lancement pour couper le mode éco, et webhook fin de test (`perf_off`) déclenché après l'envoi.
  - Durées configurables (`60,30` par défaut).
- **Export CSV** : cliquez sur **📥 Exporter Historique Local (CSV)** depuis l'écran résultats pour télécharger l'historique (`neuro_history`).

## 5. Astuces
- Évitez de lancer le test en mode économie d'énergie ou en charge lente si cela bride la dalle à 60 Hz (ajoute ~8 ms de variance).
- Utilisez le panneau **✨ Gemini** pour interpréter un Z-Score négatif (`< -0.5` ou `< -1.2`) en croisant PVT-B et Stroop IES.
