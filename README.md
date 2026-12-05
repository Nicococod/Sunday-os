# SUNDAY OS

SUNDAY OS est une application pour organiser sa journée, suivre ses objectifs et retrouver ses informations au même endroit. L’espace synchronisé s’ouvre sur iPhone et dans l’application Windows. Windows propose aussi un espace local avec sa propre base de données.

## Ce qui fonctionne aujourd’hui

| Espace | Fonctions disponibles |
| --- | --- |
| Aujourd’hui et Planning | Briefing quotidien, frise des activités, événements récurrents et accès rapide aux tâches. |
| Tâches et objectifs | Priorités, échéances, sous-tâches, temps de concentration et objectifs hebdomadaires. |
| Études et carrière | Suivi des projets, des rendus, des compétences, des absences et des candidatures. |
| Musculation | Programmes modifiables, sauvegarde pendant l’entraînement, chronos, historique, records et bilan mensuel. |
| Agent et mémoire | Conversations avec un fournisseur d’IA configuré, propositions d’actions à valider et mémoire personnelle consultable. |

## Comment l’application est construite

- **iPhone et Windows synchronisés** — une interface web commune et un espace hébergé avec authentification et stockage privé.
- **Windows local** — un lanceur C# avec Edge WebView2 et un service Python avec SQLite.

## Où contribuer

Les prochains chantiers comprennent les intégrations Apple Santé et Gmail, les services météo et trafic, et les automatisations externes. Pour prendre en main le projet, choisis un parcours à vérifier sur iPhone et Windows, puis ouvre une issue avec les étapes, le résultat attendu et le résultat observé. Utilise des données fictives dans les exemples et les captures.

Ce dépôt public présente le projet. L’accès aux sources de travail et à l’espace synchronisé se gère séparément. Les données personnelles, les sauvegardes et les clés d’accès restent privées.
