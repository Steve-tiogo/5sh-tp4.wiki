Le modèle représente un prêt d'équipement du laboratoire. Les noms et enregistrements utilisés pour les essais sont fictifs.

## Diagramme des collections

```mermaid
erDiagram
    LAB_USERS ||--o{ LOANS : emprunte
    EQUIPMENT ||--o{ LOANS : concerne

    LAB_USERS {
        string id PK
        string email
        string display_name
        string role
    }
    EQUIPMENT {
        string id PK
        string name
        string asset_tag UK
        string category
        boolean available
    }
    LOANS {
        string id PK
        string equipment FK
        string borrower FK
        datetime borrowed_at
        datetime returned_at
    }
```

## Champs principaux

| Collection | Champ | Type | Usage |
|---|---|---|---|
| `equipment` | `name` | text, requis | Nom lisible du matériel |
| `equipment` | `asset_tag` | text, requis | Étiquette d'inventaire |
| `equipment` | `category` | select, requis | `computer`, `audio`, `network` ou `other` |
| `equipment` | `available` | bool | Disponibilité pour un prêt |
| `lab_users` | `email` | email système | Identifiant de connexion |
| `lab_users` | `display_name` | text, requis | Nom d'affichage de l'emprunteur |
| `lab_users` | `role` | select, requis | `borrower` ou `technician` |
| `loans` | `equipment` | relation, requis | Référence vers `equipment` |
| `loans` | `borrower` | relation, requis | Référence vers `lab_users` |
| `loans` | `borrowed_at` | date, requis | Date de début du prêt |
| `loans` | `returned_at` | date | Vide tant que le matériel n'est pas rendu |

Les dates PocketBase sont stockées en UTC. Les règles d'accès de chaque collection sont définies dans [Règles des collections](Reference-regles-acces). La relation obligatoire explique pourquoi il faut supprimer un prêt avant de supprimer l'équipement qui lui est associé.
