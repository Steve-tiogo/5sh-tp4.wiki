PocketBase utilise les règles d'API à la fois pour décider si une action est permise et, dans certains cas, pour filtrer les enregistrements retournés. La différence entre une valeur verrouillée, une valeur vide et une expression est donc fondamentale.

## Trois etats de regle

Une règle `null` est verrouillée : seul un superutilisateur peut effectuer l'action. Dans l'essai, une lecture anonyme de `equipment` avec `listRule` verrouillée a reçu HTTP `403`. Le message était `Only superusers can perform this action.`

Une chaîne vide n'ajoute aucune restriction. Lorsque `equipment.listRule` était vide, la même requête anonyme a reçu `200` et le matériel était listé. Ce test démontre qu'une zone vide dans le tableau de bord ne veut pas dire « personne n'a accès ».

Une expression non vide sert de filtre. Avec `@request.auth.id != ""`, une requête anonyme a reçu `200` mais zéro résultat, tandis qu'un compte authentifié voyait l'équipement. Pour une règle `viewRule`, un compte qui ne correspond pas à l'enregistrement reçoit `404`; pour une règle de liste, les lignes qui ne correspondent pas sont généralement filtrées du résultat.

## Pourquoi la règle du prêt compare les identifiants

Le champ `loans.borrower` est une relation vers `lab_users`. La règle `borrower = @request.auth.id` compare le propriétaire du prêt au compte qui porte le jeton de la requête. L'expression commence par `@request.auth.id != ""` afin de réserver l'accès aux comptes authentifiés. Comme les comptes ordinaires n'ont pas de règle de création ouverte, seul le superutilisateur a créé les deux enregistrements de test.

Les essais ont donné `1` résultat à Alex et `1` à Camille. Quand Alex a demandé l'enregistrement de Camille par son identifiant, la réponse était `404`. La page [Vérifier les règles avec deux comptes](Guide-verifier-les-regles-d-acces) contient les étapes de reproduction; la [référence](Reference-regles-acces) conserve les expressions finales.

## Limites du résultat

Un superutilisateur contourne les règles. Un test effectué avec ce compte ne prouve donc pas la séparation entre emprunteurs. De même, protéger un bouton dans une interface ne protège pas l'API. Il faut tester chaque opération pertinente avec des identités différentes et examiner ce qui se passe lorsqu'un champ ou un jeton manque.

La documentation officielle énumère les cinq actions CRUD (`list`, `view`, `create`, `update`, `delete`) et explique les codes de réponse. Les valeurs exactes du TP sont réservées au scénario de démonstration; une application réelle doit choisir ses règles à partir de son propre modèle de menace.
