# MyTasks

Application web de gestion de tâches, au style inspiré d'une messagerie d'équipe : canaux, statuts, tableau Kanban et suivi de performance.

## Fonctionnalités

- **Page d'accueil** avec un résumé de l'activité (tâches actives, en retard, validées sur 7 jours) et un aperçu du dashboard.
- **Dashboard** en trois vues :
  - **Tableau** : Kanban avec une colonne par statut, cartes colorées selon l'état, glisser-déposer pour changer de statut.
  - **Liste** : tableau triable par colonne, changement de statut en ligne, sélection multiple et actions groupées.
  - **Fil** : les tâches présentées comme des messages, regroupées par jour.
- **Statuts** : À faire, En cours, En attente, Bloquée, Terminée, Abandonnée, chacun avec son icône animée.
- **Canaux** pour ranger les tâches par projet ou par thème.
- **Stats de performance** : graphe des tâches validées et créées par jour (7, 14 ou 30 jours), taux de complétion, délai moyen, série de jours, répartition par statut et avancement par canal.
- **Import .txt** avec mise en forme automatique et aperçu avant import.
- Barre latérale repliable (Ctrl+B), annulation après chaque action, recherche, affichage mobile.

## Format d'import .txt

```
# travail
- [ ] Préparer la revue de sprint !haute @15/12
- [en cours] Migrer la base vers PostgreSQL 16 | tester sur la préprod d'abord
- [bloquée] Déployer la nouvelle CI  #devops
    En attente des accès au serveur
- [x] Mettre à jour la doc API

# perso
- Prendre rendez-vous au garage @demain
```

- Une ligne = une tâche.
- `# nom` ou `Nom :` seul sur une ligne : canal des tâches suivantes. `#canal` dans la ligne : canal de cette tâche.
- Statut : `[ ]`, `[x]`, `[en cours]`, `[attente]`, `[bloquée]`, `[abandonnée]`.
- Priorité : `!haute`, `!basse`, `(urgent)`. Échéance : `@15/12`, `@2026-12-15`, `@demain`, `@lundi`.
- Description : après `|` ou sur les lignes en retrait.

## Lancer l'appli

Aucune installation : ouvre `index.html` dans un navigateur, ou sers le dossier avec n'importe quel serveur statique :

```bash
python3 -m http.server 8000
```

Hors de Claude, les tâches sont enregistrées dans le navigateur (localStorage).

## Stack

HTML, CSS et JavaScript sans framework ni dépendance. Polices Inter et Space Grotesk (Google Fonts).

## Auteur

Conçu et développé par Silv.

- GitHub : [silvere23](https://github.com/silvere23)
- Email : silvereurtel@gmail.com
- Téléphone : +33 7 50 00 19 16

© 2026 MyTasks. Tous droits réservés.
