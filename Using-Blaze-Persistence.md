# Introduction

# Setup
## Maven

# Usage Example
## Pagination and count in one query

## Fetching a collection with pagination and also fetch child collections in 1 query
Given the following Database relationship
```mermaid
---
title: Customer - Orders
---
erDiagram
    CUSTOMER ||--o{ ORDER : has
    CUSTOMER {
      string name
      string id
    }

    ORDER {
      string id
      string customer_id
      int price
    }
```

- The customer has one-to-many relationship to orders
### Define Entities
```java
@Entity
class CustomerEntity {
  @Id
  String id;
  String name;
}

@Entity
class OrderEntity {
  @Id
  String id;
  @ManyToOne(fetch = LAZY)
  String customerId;
  Integer price;
}
````

### Define EntityView
- `EntityView`: read-only projections of entity
- 