Ce tutoriel mène de l'archive PocketBase au premier équipement visible dans la console. Il suit le parcours A1 à A6 du TP. Les commandes sont prévues pour PowerShell sous Windows 11.

## A1 — Télécharger PocketBase

Dans un terminal, créez un dossier de travail séparé du dépôt, puis téléchargez la version testée :

```powershell
git clone https://github.com/Steve-tiogo/5sh-tp4.git
Set-Location .\5sh-tp4\pocketbase
Invoke-WebRequest -UseBasicParsing `
  -Uri 'https://github.com/pocketbase/pocketbase/releases/download/v0.40.6/pocketbase_0.40.6_windows_amd64.zip' `
  -OutFile '.\pocketbase_0.40.6_windows_amd64.zip'
Expand-Archive -Path '.\pocketbase_0.40.6_windows_amd64.zip' -DestinationPath '.'
```

La version est importante : les migrations du dépôt ont été générées avec `0.40.6`. Gardez l'exécutable et les données hors d'un dépôt public.

## A2 — Vérifier la version et démarrer le serveur

Toujours depuis le dossier qui contient `pocketbase.exe`, vérifiez le binaire et lancez le serveur local :

```powershell
.\pocketbase.exe --version
.\pocketbase.exe serve --http=127.0.0.1:8090
```

Le résultat attendu pour la première commande est `pocketbase.exe version 0.40.6`. La seconde reste au premier plan : ne fermez pas cette fenêtre tant que vous utilisez l'application.

## A3 — Changer le port d'écoute

Arrêtez le serveur lancé sur `8090` avec `Ctrl+C`. Relancez-le sur `8091`, puis utilisez la nouvelle adresse :

```powershell
.\pocketbase.exe serve --http=127.0.0.1:8091
```

La console doit maintenant répondre à <http://127.0.0.1:8091/_/>. Le [guide A3 — Changer le port](Guide-changer-le-port) explique le cas où le port choisi est déjà occupé.

## A4 — Créer le compte d'administration

Ouvrez <http://127.0.0.1:8091/_/>. Au premier lancement, PocketBase propose de créer le premier superutilisateur. Choisissez un courriel de test et un mot de passe qui ne sert pas ailleurs. Ces identifiants ne vont ni dans Git ni dans une capture publique.

Le compte superutilisateur administre l'instance et contourne les règles API. Ne l'utilisez pas pour prétendre qu'un compte ordinaire est bien protégé.

## A5 — Vérifier les collections

Dans le menu **Collections**, confirmez la présence des trois collections :

| Collection | Type | Rôle |
|---|---|---|
| `equipment` | Base | Inventaire du matériel |
| `lab_users` | Auth | Comptes des emprunteurs et rôle |
| `loans` | Base | Relation entre équipement et emprunteur |

Dans le clone du dépôt, PocketBase applique les migrations de `pocketbase/pb_migrations/` au démarrage. Consultez [le guide de reproductibilité](Guide-rendre-le-projet-reproductible) si une collection manque, puis [comparez les deux comptes](Guide-verifier-les-regles-d-acces#comparer-les-deux-comptes).

## A6 — Créer un équipement et un prêt

Dans la collection `equipment`, cliquez sur **New record**. Saisissez un nom, une étiquette d'inventaire unique, une catégorie parmi `computer`, `audio`, `network` ou `other`, puis choisissez l'état de disponibilité. Pour un essai reproductible, utilisez des valeurs fictives telles que `Microphone USB`, `A-001` et `audio`.

Enregistrez, puis vérifiez que la ligne apparaît dans la liste. Une capture réelle de la console est disponible dans le wiki : ![La console PocketBase affiche un équipement de démonstration et les champs de la collection](images/pocketbase-console.png).

Créez deux comptes fictifs dans `lab_users` à partir de la console, avec des adresses réservées aux essais et des mots de passe différents. Dans `loans`, créez un prêt en choisissant l'équipement, l'emprunteur et une date d'emprunt. Le champ `returned_at` peut rester vide tant que l'équipement n'est pas rendu.

Vérifiez que l'équipement et le prêt sont visibles dans la console. Les règles de liste de `loans` n'affichent ensuite les prêts qu'au compte propriétaire; le superutilisateur, lui, peut toujours les administrer. Le guide [Vérifier les règles avec deux comptes](Guide-verifier-les-regles-d-acces) décrit le test A7.

## Résultat attendu

À la fin, l'instance locale répond à <http://127.0.0.1:8091>, la console s'ouvre, les trois collections sont visibles et au moins un équipement et un prêt de démonstration existent. Les étapes pour sauvegarder, restaurer et reproduire le schéma sont séparées dans les guides pratiques.
