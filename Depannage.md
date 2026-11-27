Les erreurs ci-dessous ont été rencontrées pendant les essais sur Windows 11, PowerShell `5.1` et PocketBase `0.40.6`. Les messages sont reproduits en entier; les mots de passe et jetons n'y figurent pas.

## Le binaire est introuvable

**Symptôme :** PowerShell ne trouve pas la commande PocketBase.

```text
.\pocketbase\pocketbase.exe : Le terme «.\pocketbase\pocketbase.exe» n'est pas reconnu comme nom d'applet de commande,
fonction, fichier de script ou programme exécutable. Vérifiez l'orthographe du nom, ou si un chemin d'accès existe,
vérifiez que le chemin d'accès est correct et réessayez.
Au caractère Ligne:1 : 1
+ .\pocketbase\pocketbase.exe superuser --help
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (.\pocketbase\pocketbase.exe:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException
```

**Cause :** la commande a été exécutée depuis le dossier parent; le chemin relatif ne correspondait pas au répertoire courant.

**Solution :** depuis la racine du TP, entrer dans `5sh-tp4\pocketbase`, puis relancer la commande avec `.\pocketbase.exe`. Confirmer le chemin avec `Get-Location` et `Get-ChildItem`.

## Impossible de supprimer l'équipement

**Symptôme :** une suppression d'équipement échoue alors qu'un prêt le référence.

```text
{"data":{},"message":"Failed to delete record. Make sure that the record is not part of a required relation reference.","status":400}
```

**Cause :** le champ `loans.equipment` est une relation obligatoire; le prêt pointe toujours vers l'équipement.

**Solution :** supprimer d'abord le prêt de démonstration, ou conserver l'équipement et le marquer indisponible. Ne pas activer une suppression en cascade sans décider de ce qu'il advient de l'historique.

## Le champ `name` manque

**Symptôme :** la création d'un équipement échoue lorsque le nom requis est absent.

```text
{"data":{"name":{"code":"validation_required","message":"Cannot be blank."}},"message":"Failed to create record.","status":400}
```

**Cause :** `equipment.name` est requis et aucun nom n'a été transmis à l'API.

**Solution :** renseigner le nom dans le formulaire de création, ou ajouter `name` à la charge JSON avant de retenter la requête.

## L'API répond 403 à une lecture anonyme

**Symptôme :** un client anonyme tente une action dont la règle est verrouillée.

```text
{"data":{},"message":"Only superusers can perform this action.","status":403}
```

**Cause :** `null` signifie que l'action est réservée à un superutilisateur; le compte d'application n'a pas de jeton administrateur.

**Solution :** pour une lecture ordinaire, configurer une expression d'accès appropriée, puis vérifier la requête avec un compte non privilégié. Ne rendez pas la règle vide sans vouloir rendre les données publiques.
