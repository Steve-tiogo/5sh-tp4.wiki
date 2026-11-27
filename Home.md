Ce wiki accompagne le dépôt [5sh-tp4](https://github.com/Steve-tiogo/5sh-tp4) et documente PocketBase dans un scénario de prêt d'équipement de laboratoire.

Le [glossaire](Glossaire) définit les premiers termes techniques; le [diagramme des collections](Reference-modele-de-donnees#diagramme-des-collections) montre les relations entre matériel, comptes et prêts.

**Version vérifiée :** PocketBase `0.40.6` · **Date :** 2026-11-27 · **Poste :** Windows 11, PowerShell `5.1`.

## Choisir son parcours

- Pour installer PocketBase et créer un premier équipement, suivre le [tutoriel Premiers pas](Tutoriel-premiers-pas).
- Pour accomplir une tâche, consulter les [guides pratiques](Guide-changer-le-port), [règles avec deux comptes](Guide-verifier-les-regles-d-acces), [sauvegarde et restauration](Guide-sauvegarder-et-restaurer) ou [reproductibilité](Guide-rendre-le-projet-reproductible).
- Pour rechercher une valeur précise, consulter la [référence des commandes](Reference-commandes), le [modèle de données](Reference-modele-de-donnees) ou les [règles de chaque collection](Reference-regles-acces).
- Pour comprendre les décisions de conception, lire l'[explication des règles](Explication-regles-acces) et celle de [`pb_data` et `pb_migrations`](Explication-donnees-et-migrations).
- Pour résoudre un incident, ouvrir le [dépannage](Depannage); pour un terme, le [glossaire](Glossaire).

## Ce que couvre l'essai

Le laboratoire fictif possède les collections `equipment`, `lab_users` et `loans`. Deux comptes de démonstration vérifient qu'un emprunteur ne consulte que son propre prêt. Le [blogue](https://Steve-tiogo.github.io/5sh-tp4/) raconte l'essai et la [page du dépôt](https://github.com/Steve-tiogo/5sh-tp4) explique comment démarrer le projet.

Les tests sont limités à une instance locale et à des enregistrements synthétiques. Ils ne constituent ni un audit de sécurité ni une validation de production. Les mots de passe et les données locales ne sont pas publiés.
