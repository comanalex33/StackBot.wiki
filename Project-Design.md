```mermaid
---
title: StackBot diagram
---
classDiagram
    class User {
        +String email
        +String firstName
        +String lastName
        +String password
    }

    class Type {
        +String name
    }

    class Storage {
        +String name
        +String location
    }

    class Item {
        +String name
        +int count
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
    Storage "1" -- "many" Item : contains
    Item "1" -- "1" FridgeItem : contains
    Item "1" -- "1" DepositItem : contains
    Storage "1" -- "1" Type : has
```

Maybe:

- User Picture