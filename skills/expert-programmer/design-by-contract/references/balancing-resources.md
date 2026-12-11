# How to Balance Resources

We all manage resources whenever we code: memory, transactions, threads, files, timers — all kinds of things with limited availability. Most of the time, resource usage follows a predictable pattern: allocate, use, deallocate.

**Finish What You Start** (Tip 35). The routine or object that allocates a resource should be responsible for deallocating it.

## The failure mode: a hidden global owns half the lifecycle

An application opens a file, reads customer information, updates a field, and writes the result back. Error handling removed for clarity:

```c
void readCustomer(const char *fName, Customer *cRec) {
    cFile = fopen(fName, "r+");
    fread(cRec, sizeof(*cRec), 1, cFile);
}

void writeCustomer(Customer *cRec) {
    rewind(cFile);
    fwrite(cRec, sizeof(*cRec), 1, cFile);
    fclose(cFile);
}

void updateCustomer(const char *fName, double newBalance) {
    Customer cRec;
    readCustomer(fName, &cRec);
    cRec.balance = newBalance;
    writeCustomer(&cRec);
}
```

`updateCustomer` looks tidy, but `readCustomer` and `writeCustomer` are tightly coupled — they share the global `cFile`. `readCustomer` opens the file and stores the pointer; `writeCustomer` uses that stored pointer to close it. That global doesn't even appear in `updateCustomer`.

Now the specification changes: the balance should be updated only if the new value is not negative.

```c
void updateCustomer(const char *fName, double newBalance) {
    Customer cRec;
    readCustomer(fName, &cRec);
    if (newBalance >= 0.0) {
        cRec.balance = newBalance;
        writeCustomer(&cRec);
    }
}
```

All seems fine during testing. In production, it collapses after several hours, complaining of too many open files — because `writeCustomer` is not getting called, the file is not getting closed.

**A very bad fix** is to handle the special case in `updateCustomer`:

```c
    else
        fclose(cFile);
```

This fixes the leak, but now three routines are coupled through the global `cFile`. You are falling into a trap, and things go downhill rapidly from here.

## The fix: balance in one place

```c
void readCustomer(FILE *cFile, Customer *cRec) {
    fread(cRec, sizeof(*cRec), 1, cFile);
}

void writeCustomer(FILE *cFile, Customer *cRec) {
    rewind(cFile);
    fwrite(cRec, sizeof(*cRec), 1, cFile);
}

void updateCustomer(const char *fName, double newBalance) {
    FILE *cFile;
    Customer cRec;

    cFile = fopen(fName, "r+");          // >---
    readCustomer(cFile, &cRec);          //       /
    if (newBalance >= 0.0) {             //       /
        cRec.balance = newBalance;       //       /
        writeCustomer(cFile, &cRec);     //       /
    }                                    //       /
    fclose(cFile);                       //       /
}                                       // <------
```

Now all the responsibility for the file is in `updateCustomer`. It opens the file and — finishing what it starts — closes it before exiting. The routine balances the use of the file: the open and close are in the same place, and it is apparent that for every open there will be a corresponding close. The refactoring also removes an ugly global variable.

**Test:** in any routine that acquires a resource, can you point at the line that releases it, in the same routine? If the release lives in a different function or hangs off a global, you have this bug waiting to happen.

## Nest allocations

For routines that need more than one resource at a time:

1. **Deallocate resources in the opposite order to that in which you allocate them.** That way you won't orphan resources if one resource contains references to another.
2. **When allocating the same set of resources in different places in your code, always allocate them in the same order.** This will reduce the possibility of deadlock. (If process A claims resource1 and is about to claim resource2, while process B has claimed resource2 and is trying to get resource1, the two processes will wait forever.)

It doesn't matter what kind of resources we are using — transactions, memory, files, threads, windows — the basic pattern applies: whoever allocates a resource should be responsible for deallocating it.

## Objects and exceptions

The equilibrium between allocations and deallocations is reminiscent of a class's constructor and destructor. The class represents a resource, the constructor gives you a particular object of that resource type, and the destructor removes it from your scope.

Encapsulate resources in classes. Each time you need a particular resource type, instantiate an object of that class; when the object goes out of scope, or is reclaimed, the destructor deallocates the wrapped resource. This has particular benefits where exceptions can interfere with resource deallocation.

### The DRY violation in hand-written cleanup

```cpp
void doSomething(void) {
    Node *n = new Node;
    try {
        // do something
    } catch (...) {
        delete n;
        throw;
    }
    delete n;
}
```

The node is freed in two places — once on the normal exit path and once in the exception handler. This is an obvious violation of the DRY principle and a maintenance problem waiting to happen.

### Two ways out

**Option 1 — put the resource on the stack** and rely on the language to destroy local objects when the enclosing block exits, whether an exception is thrown or not:

```cpp
void doSomething1(void) {
    Node n;
    try {
        // do something
    } catch (...) {
        throw;
    }
}
```

**Option 2 — wrap the resource in another class** whose destructor releases it:

```cpp
// Wrapper class for Node resources
class NodeResource {
    Node *n;
public:
    NodeResource() { n = new Node; }
    ~NodeResource() { delete n; }
    Node *operator->() { return n; }
};

void doSomething2(void) {
    NodeResource n;
    try {
        // do something
    } catch (...) {
        throw;
    }
}
```

The wrapper provides a dereferencing operator so users can access the contained object's fields directly. Modern equivalents of `auto_ptr` are `std::unique_ptr` in C++, context managers in Python, `defer`/`try-with-resources` in Go and Java, `using` in C#.

### Languages with lazy destruction

Where objects are garbage collected rather than destroyed deterministically, you cannot use the destructor scheme. Use the language's guaranteed-cleanup construct instead — `finally`, `defer`, `with`, `using`. Code in such a clause is guaranteed to run if any statement in the block is executed; it does not matter whether an exception is thrown, or even whether the block executes a `return`.

```java
public void doSomething() throws IOException {
    File tmpFile = new File(tmpFileName);
    FileWriter tmp = new FileWriter(tmpFile);
    try {
        // do some work
    } finally {
        tmpFile.delete();
    }
}
```

## When you can't balance resources

There are times when the basic resource allocation pattern just isn't appropriate — commonly in programs that use dynamic data structures. One routine allocates an area of memory and links it into some larger structure, where it may stay for some time.

The trick is to establish a **semantic invariant for memory allocation**. Decide who is responsible for data in an aggregate data structure. What happens when you deallocate the top-level structure? Three main options:

1. **The top-level structure is also responsible for freeing any substructures that it contains.** These structures then recursively delete data they contain, and so on.
2. **The top-level structure is simply deallocated.** Any structures that it pointed to — that are not referenced elsewhere — are orphaned.
3. **The top-level structure refuses to deallocate itself if it contains any substructures.**

The choice depends on the circumstances of each individual data structure. Make it explicit for each, and implement your decision consistently.

Where data structures are not active — as in procedural languages — write a module for each major structure that provides standard allocation and deallocation facilities for that structure. That module can also provide debug printing, serialization, deserialization and traversal hooks.

If keeping track of resources gets tricky, you can write your own form of limited automatic garbage collection by implementing a reference-counting scheme on your dynamically allocated objects.

## Checking the balance

Because Pragmatic Programmers trust no one — including themselves — build code that actually checks that resources are indeed freed appropriately.

- **Produce wrappers for each type of resource** and use these wrappers to keep track of all allocations and deallocations.
- **At certain points in your code, the program logic will dictate that the resources will be in a certain state: use the wrappers to check this.** A long-running program that services requests will probably have a single point at the top of its main processing loop where it waits for the next request to arrive. That is a good place to ensure that resource usage has not increased since the last execution of the loop.
- **At a lower level, use leak-detection and memory-analysis tooling** in development and CI.

## Source

- How to Balance Resources; Finish What You Start — Ch4 §How to Balance Resources; Tip 35
- Nest Allocations — Ch4 §How to Balance Resources; Tip 35
- Objects and Exceptions; Balancing and Exceptions — Ch4 §How to Balance Resources
- When You Can't Balance Resources — Ch4 §How to Balance Resources
- Checking the Balance — Ch4 §How to Balance Resources
