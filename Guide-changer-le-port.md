Ce guide pratique couvre A3 : changer le port HTTP local lorsque `8090` est déjà utilisé. Il ne modifie ni les règles d'accès ni le port d'une instance hébergée.

## Démarrer sur un autre port

Arrêtez le serveur existant dans son terminal avec `Ctrl+C`. Depuis le dossier où se trouve `pocketbase.exe`, choisissez un autre port local, par exemple `8091` :

```powershell
.\pocketbase.exe serve --http=127.0.0.1:8091
```

Ouvrez ensuite <http://127.0.0.1:8091/_/> pour la console, ou <http://127.0.0.1:8091/api/health> pour vérifier l'API. La réponse de santé devrait contenir `"code":200`.

## Vérifier le port choisi

Si le démarrage signale encore une adresse occupée, sélectionnez un autre port, puis vérifiez que l'URL du navigateur correspond au port fourni dans `--http`. L'option `--http` prend une adresse TCP; `127.0.0.1` limite l'écoute à la machine locale pendant l'essai.

Consultez la [référence des commandes](Reference-commandes) pour les options de `serve` et [le dépannage](Depannage) pour l'erreur de port.
