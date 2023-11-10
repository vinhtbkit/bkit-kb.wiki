When executing a Java program an unwanted or unexpected event will occur.
  
**Target**: the trainee will know how to handle, and the mechanism of exception in Java.  
**Expected Duration**: maximum 24 hours of training and working on exercises.

### Qualification criteria:
- Exception Hierarchy.
- Types of exceptions in Java.
- Difference between Error and Exception.
- Difference between Checked and Unchecked exceptions.
- Know how to handle an exception.

------


What are Java Exceptions **`REQUIRED`**:
  
**References**:
- https://www.geeksforgeeks.org/exceptions-in-java/?ref=lbp
- General: https://www.baeldung.com/java-exceptions
  

Types of Exception **`REQUIRED`**:
  
**References**:
- https://www.geeksforgeeks.org/types-of-exception-in-java-with-examples/?ref=lbp
- https://www.geeksforgeeks.org/checked-vs-unchecked-exceptions-in-java/?ref=lbp
  
  
Hanlde exception in Java **`REQUIRED`**:
  
**References**:
- https://www.geeksforgeeks.org/try-catch-throw-and-throws-in-java/?ref=lbp
- https://www.geeksforgeeks.org/flow-control-in-try-catch-finally-in-java/?ref=lbp
- https://www.baeldung.com/java-try-with-resources
- https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html
- https://www.geeksforgeeks.org/throw-throws-java/?ref=lbp
- https://www.geeksforgeeks.org/exception-handling-with-method-overriding-in-java/?ref=lbp
   

Custom an exception **`REQUIRED`**:
  
**References**:
- https://www.geeksforgeeks.org/try-catch-throw-and-throws-in-java/?ref=lbp
- https://www.geeksforgeeks.org/flow-control-in-try-catch-finally-in-java/?ref=lbp
- https://www.geeksforgeeks.org/throw-throws-java/?ref=lbp
  
Chained Exceptions in Java **`REQUIRED`**:
  
**References**:
- https://www.geeksforgeeks.org/chained-exceptions-java/?ref=lbp


## Quizzes:
1. What is an exception in Java? How many exception types are in Java? What do you understand about throwables in Java?
2. What are the differences between checked and unchecked exceptions? Pros and Cons of checked and unchecked exceptions?
3. What are the differences between error and exception?
4. What are StackOverflowError and OutOfMemoryError?
5. What is exception propagation in Java?
6. What are chained exceptions in Java?
7. What is the difference between the `throw` and `throws` keywords?
8. How to handle exceptions in Java? Can you catch and handle Multiple Exceptions in Java?
9. What do you understand about unreachable catch block errors?
10. Explain the `try catch finally` block and `try with resource`. When do we use it?
11. Can the `catch` block be empty?
12. Is it OK to write? What happens if the error occurs in `try` block?
```java
try {
   ...
} finally {
   ...
}
``` 
13. Give the custom closeable class below: 
```java
public class CustomCloseable implements AutoCloseable {

  @Override
  public void close() throws IOException {
    throw new IOException("Exception from closeable");
  }
  
}
```
- What exception will be thrown in the following code?
```java
  public static void main(String[] args) throws Exception {

    CustomCloseable customCloseable = new CustomCloseable();
    try {
      System.out.println(customCloseable);
      throw new IllegalArgumentException("exception in try block");
    } catch (IllegalArgumentException e) {
      throw new IllegalArgumentException("exception in catch block");
    } finally {
      customCloseable.close();
    }
```
- What exception will be thrown in the following code? How can we retrieve an IOException that is thrown by customCloseable.close()? What exception type of it this case?
```java
public static void main(String[] args) throws Exception {

    try (CustomCloseable customCloseable = new CustomCloseable()) {
      System.out.println(customCloseable);
      throw new IllegalArgumentException("exception in try block");
    } catch (IllegalArgumentException exception) {
      throw new IllegalArgumentException("exception in catch bock", exception);
    }
}
```

  
 
## Assignments:
**Requires**:
> Java 11+, using the command line to compile and execute.
   
**Exercise**:  
1. Write a Java program that throws a checked exception and catches it using a try-catch block.
2. Write a Java program that throws an unchecked exception and catches it using a try-catch block.
3. Write a small program to calculate the sum of array integer numbers inputted from the command line. Ex: input: 1,2,3,4,5 
> - You need to split the string by `,` to get an array integer number. The input may include strings, Ex: 1, two, three,4,5 
> - You should try to parse a string to an integer and handle the exception thrown, catch the exception, and display an error message to the user.   
4. Write a program using the `try with resource` to open, read, and close a file.







