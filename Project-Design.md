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

    class Storage {
        +String name
        +String location
        Storage[] containedStorages
        Item[] items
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

    class Type {
        +String name
    }

    User "many" -- "many" Storage : contains
    Storage "1" -- "many" Storage : contains
    Storage "1" -- "1" Type : has
    Storage "1" -- "many" FridgeItem : contains
    Storage "1" -- "many" DepositItem : contains
```