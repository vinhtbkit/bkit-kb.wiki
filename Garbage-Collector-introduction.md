# Java Garbage Collector basics

## Java system architecture
### Overview
![java-overview](https://raw.githubusercontent.com/sonyynosification/bkit-kb/main/resources/images/javaoverview.png)
### Hotspot JVM
![hotspot-jvm](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/hotspot-jvm.PNG)

## GC introduction
### What is Garbage Collector (GC) in Java?
Garbage collection (or GC) is an **automated** way to reclaim for reuse memory that is no longer in use.
### Why do we need it
* Frees developers from having to manually release memory.
* Allocates objects on the managed heap efficiently.
* Reclaims objects that are no longer being used, clears their memory, and keeps the memory available for future allocations.
* Provides memory safety by making sure that an object cannot use for itself the memory allocated for another object. 

### Do other languages have GC?
* .NET: Yes.
* C: No. Developers have to manually allocate / deallocate memory. Forget to do so will result in memory leak.
* Rust: No. It uses ownership mechanism.

## Problem with GC
* Affect application performance during execution
* Can cause "stop the world" event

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
* It's accessed via complex memory management techniques that include the
  * Young Generation,
  * Old or Tenured Generation,
  * and Permanent Generation (or Metagen later)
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

**However, this is not supposed to be always correct. It depends on the JVM implementation.**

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

### Challenge #2
Where is a primitive array stored? E.g:
```java
int[] a =  new int[100]{};
```

## How GC works
### Marking
- Objects are eligible for GC when **there are no more references to that object**
  - Reference variable goes out of scope
  - Reference variable is set to `null`
- Mark referenced objects, decide which objects are still "living".
![mark](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/gc-marking.PNG)
### Normal deletion
- Remove unreferenced objects, provide free space.
![delete](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/gc-deletion.PNG)
### Delete with compacting
- Compact memory for easier allocation.
- During GC, the memory address of objects would be adjusted accordingly 
![delete-compact](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/gc-compact.PNG)

### Challenge #3
```java
public class GCDemo {
    public static ArrayList<Object> l = new ArrayList<>();    
    public void doIt() {
        HashMap<String, Object> m = new HashMap<>();     
        Object o1 = new Object(); // line n1
        Object o2 = new Object();
        m.put("o1", o1);
        o1 = o2; // line n2
        o1 = null; // line n3
        l.add(m);
        m = null; // line n4
        System.gc();// line n5
    }
}

GCDemo demo = new GCDemo();
demo.doIt();
demo = null;  // line n6
```

When does the object created at line n1 become eligible for garbage collection?

### Generational Garbage Collection
- Having to mark and compact all the objects in a JVM is inefficient.
- More objects lead to longer GC time
- Analysis of applications has shown that most objects are short lived.

![jvm-generational](https://github.com/sonyynosification/bkit-kb/raw/main/resources/images/jvm-generation.PNG)


## Types of GC
### GC Performance factors
- Total heap size
- Young to old ratio
- Hardware
### Performance goals
- Pause time
- Throughput
### Serial
- Use a single thread to perform GC
- No threads communication overhead
- Good when we have limited hardware and no Pause time requirements. Or small application, with small dataset.
### Parallel
- Use multiple threads to perform GC
- Better for multi processors/threads 
- Good when we need best performance and no Pause time requirements (batch applications, backend services...) 
### G1
- Work concurrently with application
- Use lots of hardware resources
- Best when we need quick response time application (web applications, time sensitive services...)

## GC configurations
### GC parameters
| value | descriptions | example |
|-------|--------------|---------|
|-Xms    | Starting heap size | -Xms1G, -Xms1m|
|-Xmx    | Maximum heap size | -Xmx1G, -Xmx1m|
|-XX:+UseXXXGC | Use specified GC | -XX:+UseSerialGC |
|-XX:+HeapDumpOnOutOfMemoryError | Create heap dump on OOM error| |
|-XX:NewRatio | Set Old:New ratio | -XX:NewRatio=2 (1x old = 2x new)|
|-XX:SurvivorRatio | Each survivor:eden ratio | -XX:SurvivorRatio=8 (1x eden = 8x survivor)|
|-XX:NewSize | Size of young generation area | -XX:NewSize=10m |
|-XX:MaxNewSize | Max size of young generation area | -XX:MaxNewSize=10m |


HotSpot JVM defaults:
| Option | Default Value|
|-|-|
|-XX:NewRatio | 2|
|-XX:NewSize | 1310 MB |
|-XX:MaxNewSize | unlimited |
|-XX:SurvivorRatio | 8 |

### General memory allocation guidelines:
- Try granting as much memory as possible to the virtual machine.
  - The default size is often too small.
  - Leave some spaces for other programs.
  - Should double check pause issues.
- Setting -Xms and -Xmx to the same value
  - Increases predictability by removing the most important sizing decision from the virtual machine.
  - However, the virtual machine is then unable to compensate if you make a poor choice.
- Increase the memory as you increase the number of processors, because allocation can be made parallel.

### General tuning strategy:
- First decide max amount of memories can be allocated. Then test performance with young generation sizes, to find best settings.
- Keep old generation size large enough to hold all application data and provide some additional space (10% ~ 20%)
  - Avoid OOM error
  - Better avoid Major GC

## Best practices
### Use primitives when possible
- Don't
```java
Integer sum = 0;
```
- Do
```java
int sum = 1;
```

### Avoid creating unnecessary objects
- Don't
```java
int s = square(new Rectangle(10, 20));
```
- Do
```java
int s = square(10, 20);
```
### Use predefined instances or cached instances
- Don't
```java
public List<String> getItems() {
  if (someCondition) {
    return new ArrayList();
  }
}
```

- Do
```java
return Collections.emptyList();
```

***

- Don't
```java
Integer x = new Integer(i);
```

- Do 
```java
Integer x = Integer.valueOf(i); // Some commonly used Integers are cached. 
```

### Stream and Optional
- Use "primitive" Stream and Optional whenever possible
- Think of using for-each or using Stream

### Use third party libs:
- Chronicle software: https://github.com/OpenHFT

## Common questions
1. Can we (developers) trigger GC manually?
2. Avoid garbage collection?

## More readings
- [Inside Java](https://inside.java/) - A good site for reading Java and GC related articles
- [ZGC](https://docs.oracle.com/en/java/javase/14/gctuning/z-garbage-collector1.html#GUID-9957D441-A99A-4CF5-9522-393E6DE7D898) - A new GC since Java 15
- [Soft, Weak and Phantom Reference](https://docs.oracle.com/en/java/javase/14/gctuning/other-considerations.html#GUID-A7B0991C-661F-47BE-AEDB-74C6BDBDE181) - Some other considerations on GC
- [Project Vahalla](https://openjdk.org/projects/valhalla/) - Improving performance of memory management
- [Compact Strings](https://www.baeldung.com/java-9-compact-string)

## References
1. https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html
2. https://www.freecodecamp.org/news/garbage-collection-in-java-what-is-gc-and-how-it-works-in-the-jvm/
