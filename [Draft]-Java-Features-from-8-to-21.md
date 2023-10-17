## Java 8

### Streams
![image](https://github.com/sonyynosification/bkit-kb/assets/10216111/761792a0-d487-48db-9c90-7dcc803f839e)

### Optional


### Lambda expressions
- Functional Interfaces: 

### Method references


### new Date / Time API
- Before

- After

### Misc
- `default` method


## Java 9
### Module System

### JShell

### Misc
- private interface method
- Improved `Stream` and `Optional`

## Java 11
### var

### HttpClient

## Java 12-17
### Switch expressions
- Before
```java
switch (day) {
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:
        dayType = "Weekday";
        break;
    case 6:
    case 7:
        dayType = "Weekend";
        break;
    default:
        dayType = "Invalid day";
}
```
- After
```java
String dayType = switch (day) {
    case 1, 2, 3, 4, 5 -> "Weekday";
    case 6, 7 -> "Weekend";
    default -> "Invalid day";
};
```

### Records (16)
```java
record Person(String name, int age) {
  isAdult() { return age > 18; } 
}

Person p = new Person("John", 20);
System.out.println("Person: " + p.name() + ", age: " + p.age();
```

### Pattern matching
- instanceof - Before
```java
if (obj instanceof String) {
    String s = (String) obj; // Unnecessary explicit cast
    // Use s as a String
}
```

- instanceof - After
```java
if (obj instanceof String s) {
    // Use s as a String (no explicit cast needed)
  System.out.print(s);
}
```


### Sealed classes

## Java 18
### JEP-400: UTF-8 by default

### JEP-408: jwebserver

## Java 19
### New Methods to Create Preallocated HashMaps and HashSets
- HashMap.newHashMap
- LinkedHashMap.newLinkedHashMap
- WeakHashMap.newWeakHashMap
- HashSet.newHashSet
- LinkedHashSet.newLinkedHashSet

## Java 20
- Throws `UnsupportedOperationException` for Thread's `stop`, `suspend`, and `resume`

## Java 21
### Virtual Threads

### Sequenced Collections
![image](https://github.com/sonyynosification/bkit-kb/assets/10216111/e2e97649-924d-4892-8dd0-d8a30e36d149)
 
- Operations:
  - getFirst
  - getLast
  - reversed
  - removeFirst
  - removeLast


### JEP-441 switch pattern matching
```java
static String formatterPatternSwitch(Object obj) {
    return switch (obj) {
        case Integer i -> String.format("int %d", i);
        case Long l    -> String.format("long %d", l);
        case Double d  -> String.format("double %f", d);
        case String s  -> String.format("String %s", s);
        default        -> obj.toString();
    };
}
```

- null for switch: now will not throw NPE for switch with null value
```java
static void testFooBarNew(String s) {
    switch (s) {
        case null         -> System.out.println("Oops");
        case "Foo", "Bar" -> System.out.println("Great");
        default           -> System.out.println("Ok");
    }
}
```

### JEP-440 Records Pattern
```java
// As of Java 21
static void printColorOfUpperLeftPoint(Rectangle r) {
    if (r instanceof Rectangle(ColoredPoint(Point p, Color c),
                               ColoredPoint lr)) {
        System.out.println(c);
    }
}
```

### JEP-439 Generational ZGC 
Applications running with Generational ZGC should enjoy:

- Lower risks of allocations stalls,
- Lower required heap memory overhead, and
- Lower garbage collection CPU overhead.

Enable Generational ZGC with command line options -XX:+UseZGC -XX:+ZGenerational