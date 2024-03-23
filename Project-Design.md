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

    class Storage {
        +String name
        +String type
        +String location
    }

    class Item {
        +String name
        +int count
        +Date warrantyDate
        +Date expirationDate
        +String description
    }

    User "many" -- "many" Storage : contains
    Storage "1" -- "many" Storage : contains
    Storage "1" -- "many" Item : contains
```

Maybe:

Storage types:

- House
- Room
- Fridge
- Deposit
