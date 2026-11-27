Les commandes ci-dessous ont été vérifiées avec PocketBase `0.40.6` sous Windows. Exécutez-les depuis le dossier de l'exécutable ou fournissez les chemins avec `--dir` et `--migrationsDir`.

## Commandes utilisées

| Commande | Rôle | Options ou résultat |
|---|---|---|
| `pocketbase.exe --version` | Afficher la version | Résultat du test : `pocketbase.exe version 0.40.6` |
| `pocketbase.exe --help` | Lister les commandes | `migrate`, `serve`, `superuser`, `update` |
| `pocketbase.exe serve` | Démarrer le serveur | Par défaut, écoute sur `127.0.0.1:8090` sans domaine |
| `pocketbase.exe serve --http=127.0.0.1:8091` | Choisir le port et l'adresse HTTP | Utiliser `--http=ADRESSE:PORT` |
| `pocketbase.exe superuser create EMAIL MOT_DE_PASSE` | Créer un superutilisateur | Ne pas versionner ni réutiliser le mot de passe |
| `pocketbase.exe migrate up` | Appliquer les migrations en attente | Exécuter sur une copie ou un dossier de test |
| `pocketbase.exe migrate down 1` | Annuler la dernière migration | Peut modifier le schéma; vérifier une sauvegarde avant |
| `pocketbase.exe migrate collections` | Générer une migration de snapshot des collections | Inclut la configuration de schéma courante |
| `pocketbase.exe migrate history-sync` | Synchroniser l'historique de migrations | À utiliser après avoir nettoyé des fichiers de migration |

## Options globales importantes

| Option | Effet |
|---|---|
| `--dir=CHEMIN` | Choisir le dossier de données `pb_data` |
| `--migrationsDir=CHEMIN` | Choisir où lire et écrire les migrations |
| `--automigrate=false` | Désactiver la génération automatique lors des changements de collection |
| `--dev` | Activer les journaux de développement et les requêtes SQL |
| `--http=ADRESSE:PORT` | Définir l'adresse du serveur HTTP |

La liste exhaustive dépend de la commande; exécutez `pocketbase.exe COMMAND --help` avant de recopier une option. Le [guide pour changer le port](Guide-changer-le-port) donne un exemple sûr.
