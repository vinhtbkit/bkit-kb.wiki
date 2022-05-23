## GC introduction
### What is Garbage Collector (GC) in Java?
Garbage collection (or GC) is an automated way to reclaim for reuse memory that is no longer in use.
### Why do we need it
* Frees developers from having to manually release memory.
* Allocates objects on the managed heap efficiently.
* Reclaims objects that are no longer being used, clears their memory, and keeps the memory available for future allocations.
* Provides memory safety by making sure that an object cannot use for itself the memory allocated for another object. 

### Do other languages have GC?
* .NET: Yes.
* C: No. Developers have to manually allocate / deallocate memory. Forget to do so will result in memory leak.
* Rust: No. It uses ownership mechanism.

## Stack and heap
![heapnstack](https://raw.githubusercontent.com/sonyynosification/bkit-kb/0b84a67df2be9b16ac606880eb017ef2990c43b2/heapnstack.jpeg)
### Stack
* It grows and shrinks as new methods are called and returned, respectively.
* Variables inside the stack exist only as long as the method that created them is running.
* It's automatically allocated and deallocated when the method finishes execution.
* If this memory is full, Java throws java.lang.StackOverFlowError.
* Access to this memory is fast when compared to heap memory.
* This memory is threadsafe, as each thread operates in its own stack.

### Heap
* It's accessed via complex memory management techniques that include the Young Generation, Old or Tenured Generation, and Permanent Generation.
* If heap space is full, Java throws java.lang.OutOfMemoryError.
* Access to this memory is comparatively slower than stack memory
* This memory, in contrast to stack, isn't automatically deallocated. It needs Garbage Collector to free up unused objects so as to keep the efficiency of the memory usage.
* Unlike stack, a heap isn't threadsafe and needs to be guarded by properly synchronizing the code.

### Allocation
- Stack:  
  - Local method primitive variables
  - Reference to object instance in method
  - Function calls
- Heap
  - Static variables
  - Object 
  - Classes footprints

### Challenge #1:
From the following program, which are stored on heap and which are stored on stack?
```java
// Application.java

class Application {
  private int counter = 0;'

  public static void main(String args) {
    Application app = new Application();
    app.increase(3);
  }

  public void increase(int i) {
    int total = count + i;
    this.counter = total;
  }
}

```

## Java system architecture
![java-overview](https://raw.githubusercontent.com/sonyynosification/bkit-kb/main/resources/images/javaoverview.png)

## How GC works
### Marking
Mark referenced objects
![mark](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/gc-marking.PNG)
### Normal deletion
- Remove unreferenced objects, provide free space.
![delete](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/gc-deletion.PNG)
### Delete with compacting
- Compact memory for easier allocation.
![delete-compact](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/gc-compact.PNG)
### Generational Garbage Collection

### JVM Generational
![jvm-generational](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/jvm-generation.PNG)

## Types of GC
### Serial
### Parallel
### G1

## GC configurations


## Common questions
1. Can we (developer) trigger GC manually?
2. 

## References
1. https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html
