# Java

### Java Core

### Logging

### Unit tests

# Maven

# Database

### Transactions
- ACID and database transactions: https://vladmihalcea.com/a-beginners-guide-to-acid-and-database-transactions/
- Database Locking and Lost Update: https://vladmihalcea.com/a-beginners-guide-to-database-locking-and-the-lost-update-phenomena/


### Hibernate

# Spring

### Spring Security

### Unit tests

### Integration tests

# Training assignments
### Money transferring system
- Required knowledge: Java, Spring, Database, JPA
- Overview: Setup Spring Boot (without security) + JPA + Postgres DB to build RESTFul API to transfer money from account A to account B.
- Acceptance Criteria:
  - The program must expose an API to allow a user to transfer money to another user
  - The program must allow users to transfer money within accounts correctly when execute requests concurrently using pessimistic locks
  - Must include ab script for testing multiple concurrent requests https://httpd.apache.org/docs/2.4/programs/ab.htmlMust include ab script for testing multiple concurrent requests https://httpd.apache.org/docs/2.4/programs/ab.html
