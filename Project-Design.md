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
        +String type
        Storage[] containedStorages
        Item[] items
    }

    class Item {
        +String name
        +int count
        +Date expirationDate
        +Date warrantyDate
        +String description
    }

    User "0..*" -- "1..*" Storage : partOf
    Storage "1" -- "0..*" Storage : contains
    Storage "1" -- "0..*" Item : contains
```