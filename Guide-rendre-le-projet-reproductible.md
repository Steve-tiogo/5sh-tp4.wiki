Ce guide pratique traite A9 : retrouver le schéma PocketBase à partir des fichiers versionnés, sans inclure les enregistrements locaux.

## Vérifier les fichiers conservés

Dans un clone du dépôt, vérifiez que `pocketbase/pb_migrations/` contient des migrations JavaScript. Elles ont été générées par PocketBase après la création et la mise à jour des collections. `pocketbase/pb_data/` et l'exécutable restent ignorés par Git.

```powershell
git status --short
Get-ChildItem .\pocketbase\pb_migrations\*.js
```

Le résultat attendu est une liste de migrations et aucun fichier sous `pocketbase/pb_data/` dans `git status`.

## Rejouer les migrations dans un dossier neuf

Depuis le dossier du binaire `pocketbase`, créez une base temporaire et indiquez explicitement le dossier des migrations :

```powershell
.\pocketbase.exe migrate up `
  --dir='C:\TEMP\pb-migration-test' `
  --migrationsDir='C:\CHEMIN\VERS\5sh-tp4\pocketbase\pb_migrations'
```

Remplacez les deux chemins par des chemins locaux. Cette vérification ne copie pas les comptes ou les prêts d'essai : elle recrée les collections et les règles de schéma. La première exécution du serveur sur un dossier vide créera les migrations internes nécessaires; les collections du projet sont appliquées à partir de `pb_migrations`.

## Résultat de vérification

J'ai appliqué les cinq migrations du projet dans un nouveau dossier temporaire. Les collections `equipment`, `lab_users` et `loans` y existaient ensuite, et la règle de `equipment.listRule` était bien `@request.auth.id != ""`. Cela vérifie la reproductibilité du schéma, pas celle des données : celles-ci doivent provenir d'une sauvegarde protégée, pas de Git.

Les valeurs finales de règle sont répertoriées dans [Règles des collections](Reference-regles-acces); la distinction entre migrations et données est expliquée dans [Données et migrations](Explication-donnees-et-migrations).
