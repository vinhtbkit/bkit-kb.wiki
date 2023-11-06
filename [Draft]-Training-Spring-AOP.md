# Spring AOP
Aspect-oriented Programming (AOP) complements Object-oriented Programming (OOP) by providing another way of thinking about program structure. The key unit of modularity in OOP is the class, whereas in AOP the unit of modularity is the aspect.
  
Spring AOP is a feature of the Spring Framework that allows developers to define certain behaviors (i.e., “aspects”) that cut across multiple classes, such as logging or transaction management. These behaviors, which are called “advices,” can be applied to specific “join points” (i.e., points in the execution of a program) in the application, using “pointcuts” to determine where the advices should be applied.

Requirement in this training:
- AOP concepts
- Know how to use the Spring AOP in @AspectJ annotation style
- How does the Spring AOP work
- Difference between Spring AOP and AspectJ
  
[**AOP Concepts**](https://docs.spring.io/spring-framework/reference/core/aop/introduction-defn.html) **`REQUIRED`**
- What do these terms indicate?: Aspect, Joinpoint, Advice, Pointcut, Target object(Advised Object)
- How many advice types that the Spring AOP have and their responsibilities?

[**Apply the Spring AOP by using @Aspect**J annotation style](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj.html) **`REQUIRED`**

[**Pointcut Designators**](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/pointcuts.html#aop-pointcuts-designators)
  
- At least understand how to use: `execution`, `args`, `@annotation` **`REQUIRED`**
  
[**Using the Spring AOP by using Schema-based AOP Support**](https://docs.spring.io/spring-framework/reference/core/aop/schema.html) `OPTIONAL`
  
[**Proxying Mechanisms**](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html) **`REQUIRED`**
  
[**Programmatic Creation of @AspectJ Proxies**](https://docs.spring.io/spring-framework/reference/core/aop/aspectj-programmatic.html) `OPTIONAL`
  
[**Using AspectJ with Spring Applications**](https://docs.spring.io/spring-framework/reference/core/aop/using-aspectj.html) `OPTIONAL`
   
**Drawbacks of the Spring AOP** **`REQUIRED`**
  
**General knowledge about AspectJ to distinguish with Spring AOP** **`REQUIRED`**

# Quizzes
- Can I advise a final, private, protected, or static method by Spring AOP? Why? How?
- Can I advise an object that is outside the Spring IoC? Why? How?
- Does Spring AOP work when the method is invoked by another method in the same class? (internal calling) Explain.

# Assignments
- Using Spring AOP to write a cut-crossing concern to calculate the executed time of all functions in a specific package.
- Using Spring AOP to re-try a method when an exception is thrown in 3 times, if the exception still is thrown in the 4th time, return a default value instead.

# Related docs
- JDK proxy: https://docs.oracle.com/javase/8/docs/technotes/guides/reflection/proxy.html 

# Duration
- 2~4 days


