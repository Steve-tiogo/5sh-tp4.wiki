Ce guide pratique traite A8 : créer une sauvegarde puis vérifier qu'elle contient un état récupérable. Une archive peut contenir la base et des fichiers téléversés; elle doit rester privée et ne jamais être commitée.

## Créer une sauvegarde

Dans la console PocketBase, ouvrez **Settings → Backups** et lancez une sauvegarde, ou utilisez le point d'API réservé au superutilisateur. Attendez que l'archive soit visible dans la liste des sauvegardes avant de la copier ou de la tester. Choisissez un nom simple, par exemple `tp4-test-backup.zip`.

La sauvegarde PocketBase contient une archive de `pb_data`. Elle est différente du dossier `pb_migrations/`, qui décrit le schéma sans conserver les enregistrements. Ne déposez jamais une sauvegarde dans le dépôt Git public.

## Tester la restauration sans écraser l'instance active

Pour une vérification, extrayez l'archive dans un dossier temporaire neuf, puis démarrez un second serveur sur un port différent. Exemple depuis le dossier qui contient `pocketbase.exe` :

```powershell
Expand-Archive -Path '.\pb_data\backups\tp4-test-backup.zip' `
  -DestinationPath '.\restore-test' -Force
.\pocketbase.exe serve --dir='.\restore-test' --http=127.0.0.1:8091
```

Ouvrez <http://127.0.0.1:8091/_/> et vérifiez les collections et quelques enregistrements. Dans le test de ce TP, la restauration isolée a remis en place `1` équipement et `1` prêt. L'instance originale restait distincte.

Pour remplacer réellement une instance, arrêtez le serveur avant de remplacer son dossier de données, faites une copie de l'état actuel et validez ensuite la restauration. Ne testez pas une restauration destructive sur la seule copie de production.

## Vérifier la sauvegarde

- Confirmez que le fichier zip apparaît et que sa taille est non nulle.
- Vérifiez que l'archive contient `data.db`, `auxiliary.db` et les fichiers attendus.
- Testez sa lecture sur une instance isolée et un port distinct.
- Documentez la date, l'emplacement privé et le résultat de la restauration.

La procédure de sauvegarde n'est complète que lorsqu'une restauration a été vérifiée. Pour comprendre pourquoi la base locale et les migrations sont séparées, lire [Données et migrations](Explication-donnees-et-migrations#pourquoi-les-dossiers-restent-separes).
