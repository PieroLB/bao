# Backlog

Chaque tâche est vérifiée par Pierre avant commit + push sur `main` (= mise en prod).
Détail par user story : [user-stories.md](user-stories.md). Recette : [recette-sprint3.md](recette-sprint3.md).

## Fait

| # | Tâche | US |
|---|---|---|
| 0 | Analyse + documentation | — |
| 1 | Squelette Vite + Vue 3 + TS + PrimeVue + PWA (manifest, icônes, SW), voix naturelle pré-enregistrée | — |
| 2 | Déploiement : Caddy, HTTPS, GitHub Actions → prod à chaque push | — |
| 3 | Réveil par deux tapes, simulé par un double tap écran (« Tape deux fois » + 💤) | US-01 |
| 4 | Choix de l'émotion : 4 boutons visage + couleur pastel, 1/4 d'écran chacun, bouton retour | US-02, 21, 23 |
| 5 | Zone visible réduite pour la coque (`--hauteur-visible`) | — |
| 6 | Colère : serrer (appui maintenu, option A) + secouer ×3 | US-10 |
| 7 | Peur : appui maintenu 3 s · Tristesse : 4 balancements · Joie : « Super ! » à chaque toucher | US-04, 05, 06 |
| 8 | Cohérence cardiaque 3 s / 3 s × 10 cycles après chaque émotion, « Bravo ! » | US-07 |
| 9 | Endormir BAO : le coucher écran contre la table 2 s (jamais pendant la respiration) | US-11 |
| 10 | BAO vivant : yeux expressifs, clignement, regard qui suit l'inclinaison, respiration au repos | — |
| 11 | Dashboard testeur sur `/dashboard` et `?testeur=1` (PR #1) | US-14 |

## À faire

| # | Tâche | US | Priorité |
|---|---|---|---|
| 12 | Test complet sur l'iPhone SE dans la coque : calibration des seuils, sens du regard, hauteur visible | US-15 | haute |
| 13 | Exécuter le cahier de recette et consigner les résultats | US-15 | haute |
| 14 | Faire valider par la PO : geste de sommeil, durée de la respiration, phrases de BAO, réveil double tap vs appui | US-07, 09, 11 | haute |
| 15 | Écran tenu allumé (Wake Lock) pendant que BAO est éveillé | — | moyenne |
| 16 | Sommeil automatique après N minutes sans interaction | US-11 (option) | basse |
| 17 | Spike : détection des deux tapes sur la coque (accéléromètre) | US-01 | basse |
| 18 | Serrage réel : module ESP32 + capteur de force, vu comme clavier Bluetooth (option B) | US-04, 10 | plus tard |
| 19 | Lien parents : « On prévient papa ou maman ? » + second écran couleur | US-12, 13 | v2 |
| 20 | Choix de l'émotion sans écran : pencher BAO (US-25), geste direct (US-24) | US-24, 25 | v2 |

Hors périmètre (autres parcours) : classique avec souffle (US-03), démarrage (US-16 à 20).
