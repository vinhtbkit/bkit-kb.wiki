## GC introduction
### What is Garbage Collector (GC) in Java?
Garbage collection (or GC) is an automated way to reclaim for reuse memory that is no longer in use.
### Why do we need it
* Frees developers from having to manually release memory.
* Allocates objects on the managed heap efficiently.
* Reclaims objects that are no longer being used, clears their memory, and keeps the memory available for future allocations. Managed objects automatically get clean content to start with, so their constructors don't have to initialize every data field.
* Provides memory safety by making sure that an object cannot use for itself the memory allocated for another object. 

### Does other language need GC?
* .NET
* C
* Rust

## How GC works
### Java system architecture
### Stack and heap
### GC process


## Types of GC
### Serial
### Parallel
### G1

## GC configurations


## Common questions
1. Can we (developer) trigger GC manually?
2. 