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
        +Int id
        +String name
        +String type
        +String description
        +Int storageId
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

Storage types:

- House
- Room
- Fridge
- Deposit

Endpoints:

- Auth
  - Login
  - Register
  - VerifyEmail
- User
  - GetUserById
  - GetUserByStorageId
  - UpdateUserById
  - DeleteUserById ?
- Storage
  - CreateStorage(string name, string type, string description, int storageId)
  - GetHousesByUserId -> List<Storage>
  - GetStorageByParentId (House, Room) -> List<Storage>
  - UpdateStorageById (name and description)
  - DeleteStorageById (cascade?)
- Item
  - CreateItem(string name, ... , int storageId) (storage - Deposit or Fridge)
  - GetItemsByStorageId (Fridge, Deposit) -> List<Item>
  - GetItemsByName (string name - as substring!) -> List<Item>
  - UpdateItemById
  - DeleteItemById