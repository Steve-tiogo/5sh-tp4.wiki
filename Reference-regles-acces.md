Cette page décrit les règles finales appliquées au schéma de démonstration PocketBase `0.40.6`. `null` signifie verrouillé; une chaîne vide signifie ouvert; une expression filtre ou autorise selon le compte et l'enregistrement.

## Matrice des règles

| Collection et action | Valeur | Sens |
|---|---|---|
| `equipment.listRule` | `@request.auth.id != ""` | Seuls les comptes authentifiés listent l'inventaire |
| `equipment.viewRule` | `null` | Seul un superutilisateur affiche un enregistrement directement |
| `equipment.createRule` | `null` | Création réservée au superutilisateur |
| `equipment.updateRule` | `null` | Modification réservée au superutilisateur |
| `equipment.deleteRule` | `null` | Suppression réservée au superutilisateur |
| `lab_users.listRule` | `null` | Liste des comptes réservée au superutilisateur |
| `lab_users.viewRule` | `null` | Affichage d'un compte réservé au superutilisateur |
| `lab_users.createRule` | `null` | Création de comptes réservée au superutilisateur |
| `lab_users.updateRule` | `null` | Modification de comptes réservée au superutilisateur |
| `lab_users.deleteRule` | `null` | Suppression de comptes réservée au superutilisateur |
| `loans.listRule` | `@request.auth.id != "" && borrower = @request.auth.id` | Chaque compte ne liste que ses prêts |
| `loans.viewRule` | `@request.auth.id != "" && borrower = @request.auth.id` | Chaque compte ne consulte que son prêt |
| `loans.createRule` | `null` | Création réservée au superutilisateur |
| `loans.updateRule` | `null` | Modification réservée au superutilisateur |
| `loans.deleteRule` | `null` | Suppression réservée au superutilisateur |

Les comptes de démonstration ont été créés par le superutilisateur. Cette matrice limite volontairement leurs opérations pour garder le test de lecture simple; elle ne constitue pas un modèle complet de gestion de prêts.

## Vérifications observées

- Règle de liste verrouillée : requête anonyme `403`.
- Règle de liste vide : requête anonyme `200` avec l'équipement visible.
- Expression d'authentification : anonyme `200` avec zéro item; compte authentifié avec un item.
- Règle de propriété sur `loans` : Alex voit un prêt, Camille voit un prêt; Alex obtient `404` en demandant directement le prêt de Camille.

La [page d'explication des règles](Explication-regles-acces) décrit pourquoi ces codes ne signifient pas tous la même chose.
