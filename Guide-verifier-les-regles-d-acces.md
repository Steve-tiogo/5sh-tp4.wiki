Ce guide pratique vérifie A7 : les règles de `equipment` et `loans` avec un accès anonyme et deux comptes ordinaires. Les adresses et mots de passe ci-dessous sont des valeurs de remplacement; n'utilisez jamais un secret réel dans un fichier ou une issue.

## Distinguer les trois valeurs d'une règle

Dans le tableau de bord, ouvrez **Collections → equipment → Collection settings → API Rules**. Pour `listRule`, testez les états dans cet ordre, puis restaurez la règle d'accès authentifié :

| Valeur de `listRule` | Requête anonyme attendue | Interprétation |
|---|---|---|
| Verrouillée (`null`) | HTTP `403` | Seul un superutilisateur effectue l'action |
| Vide (`""`) | HTTP `200`, enregistrements visibles | L'action est ouverte à tout le monde |
| `@request.auth.id != ""` | HTTP `200`, liste vide pour l'anonyme; équipement visible pour un compte | L'expression exige une authentification et filtre la liste |

Une règle vide n'est pas un refus. Après le test, gardez la règle `@request.auth.id != ""` pour limiter l'inventaire aux comptes authentifiés.

## Comparer les deux comptes

La règle finale de `loans.listRule` et de `loans.viewRule` est :

```text
@request.auth.id != "" && borrower = @request.auth.id
```

Créez un prêt pour chacun des comptes dans la console. Dans PowerShell, authentifiez les deux comptes séparément; la saisie du mot de passe reste interactive :

```powershell
$base = 'http://127.0.0.1:8090'
$passwordA = Read-Host 'Mot de passe du compte A'
$authA = Invoke-RestMethod -UseBasicParsing -Method Post `
  -Uri "$base/api/collections/lab_users/auth-with-password" `
  -ContentType 'application/json' `
  -Body (@{ identity = 'alex@tp4.invalid'; password = $passwordA } | ConvertTo-Json -Compress)
$headersA = @{ Authorization = $authA.token }
Invoke-RestMethod -UseBasicParsing -Uri "$base/api/collections/loans/records" -Headers $headersA
```

Répétez avec l'identité du compte B et le mot de passe saisi à l'invite. Ne copiez pas les jetons de réponse dans la documentation. Le compte A et le compte B doivent chacun voir un prêt si chacun possède un enregistrement; une tentative d'afficher directement le prêt de l'autre compte ne doit pas révéler l'enregistrement.

## Résultats vérifiés

Sur l'instance de test, Alex a reçu une liste avec `1` prêt et Camille une liste avec `1` prêt. Une requête d'Alex vers l'identifiant du prêt de Camille a retourné `404`. Le superutilisateur pouvait toujours administrer les deux enregistrements : ce comportement est attendu et démontre pourquoi il faut tester avec des comptes ordinaires.

La page de [référence des règles](Reference-regles-acces) consigne les valeurs finales; l'[explication](Explication-regles-acces#trois-etats-de-regle) distingue refus HTTP et filtrage des résultats.
