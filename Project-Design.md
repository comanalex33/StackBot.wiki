```mermaid
---
title: StackBot diagram
---
classDiagram
    class User {
        +String username
        +String firstName
        +String lastName
        +String email
    }

    class Type {
        +String name
    }

    class Storage {
        +String name
        +String location
    }

    class FridgeItem {
        +String name
        +int count
        +Date expirationDate
        +String description
    }

    class DepositItem {
        +String name
        +int count
        +Date warrantyDate
        +String description
    }

    User "many" -- "many" Storage : contains
    Storage "1" -- "many" Storage : contains
    Storage "1" -- "many" FridgeItem : contains
    Storage "1" -- "many" DepositItem : contains
    Storage "1" -- "1" Type : has
```

```json
{
   "test": "value"
}
```