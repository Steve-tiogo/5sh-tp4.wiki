PocketBase sépare l'état d'une instance et la description du schéma. Cette séparation explique pourquoi `pb_data` est sauvegardé mais ignoré par Git, tandis que `pb_migrations` est versionné.

## Contenu de pb_data

Le dossier de données conserve la base SQLite, les paramètres et les fichiers téléversés de l'instance. Il peut contenir des comptes, des enregistrements, des journaux et des informations privées. Il ne doit donc jamais être commité dans le dépôt public. Une sauvegarde de ce dossier doit être stockée avec des accès contrôlés et une politique de conservation.

## Contenu de pb_migrations

Les migrations JavaScript décrivent les changements de collections et leur ordre d'application. PocketBase les génère lorsque l'auto-migration est active et les applique sur `serve` ou `migrate up`. Elles peuvent être commitées afin qu'un autre poste recrée les collections sans recevoir les enregistrements privés de l'instance d'origine.

Dans ce projet, les cinq migrations génèrent les collections de laboratoire, appliquent la règle de lecture authentifiée et enregistrent un snapshot du schéma final. Elles ont été rejouées dans un dossier de données temporaire : les trois collections sont apparues avec la règle `equipment.listRule` attendue. Cette vérification reproduit le schéma, pas les données.

## Pourquoi les dossiers restent separes

Versionner `pb_data` publierait inutilement des données, rendrait les changements de base difficiles à relire et risquerait d'exposer des informations sensibles. Ne pas versionner les migrations obligerait chaque membre de l'équipe à recréer le schéma à la main, avec un risque de divergence. La procédure de [sauvegarde et restauration](Guide-sauvegarder-et-restaurer) protège les données; le guide [Rendre le projet reproductible](Guide-rendre-le-projet-reproductible) vérifie le schéma.
