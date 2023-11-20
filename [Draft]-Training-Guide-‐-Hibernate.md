
1. What is JPA? What is Hibernate?
2. Getting Started with Hibernate > https://docs.jboss.org/hibernate/orm/6.3/quickstart/html_single/
3. Mapping type in Hibernate? 



## Quizzes 
1. Can you distinguish Hibernate and JPA?

1. What are the differences between hibernate `Session` and JPA `EntityManager`?



1. What's happened with this code: 
```java
Session session = sessionFactory.openSession();
session.beginTransaction();
session.save( new Event( "Hello, this is an event!", new Date() ) );
session.flush();
session.getTransaction().rollback();
session.close();		
```