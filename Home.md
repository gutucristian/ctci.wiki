Welcome to the CTCI wiki (a work in progress)!

**abstract data type:** describes the properties and functionality of some concept (e.g., stack or queue) without describing the implementation.

**abstract class:** an abstract class is a generalization concept. It is a class you invent to only use as a base class for inheritance but not to instantiate objects from

A subclass can be an instance of any parent class but its type is always whatever class it was declared as. 

**Amortized analysis:** the average performance of each operation in the worst case.

What would you do differently?
What was a technical challenge and how did you overcome it? (challenges, architecture, mistakes, successes, motivations, teamwork, leadership)

data structures such as arrays, linkedlists, hash maps, sets, trees, heaps, stacks, and queues

## Algorithms
- sorting (mergesort, quicksort, heapsort, radix sort)

## Data Structures
- heap (min heap, max heap)
- queue (using array, using linked list)
- stack (using array, using linked list)
- hashtable (a.k.a., map or dictionary)
- array
- trees
- linked list
- set
- tree

Linear vs non linear data structures

what is OOP?
what is inheritance?
what is a data structure?

session vs cookies (https://stackoverflow.com/questions/6253633/cookies-vs-sessions)

local storage vs cookies (https://stackoverflow.com/questions/3220660/local-storage-vs-cookies)

mutex, barrier, semaphore, etc...

# Aggregation vs Composition and when to use which

Simple rules:

A “owns” B = Composition : B has no meaning or purpose in the system without A
A “uses” B = Aggregation : B exists independently (conceptually) from A
Example:

A Text Editor owns a Buffer (composition). A Text Editor uses a File (aggregation). When the Text Editor is closed, the Buffer is destroyed but the File itself is not destroyed.

Composition is an Association

Aggregation is an Association

Composition is a strong Association (If the life of contained object totally depends on the container object, it is called strong association)

Aggregation is a weak Association (If the life of contained object doesn’t depends on the container object, it is called weak association)

We call association those relationships whose objects have an independent life cycle where there is __no ownership__ of the objects. Let's take a look at an example of a teacher and a student. Multiple students can be associated with a single teacher, and a single student can be associated with multiple teachers, but both have independent life cycles

https://stackoverflow.com/questions/885937/what-is-the-difference-between-association-aggregation-and-composition

# Kafka

Kafka is a highly scalable fault tolerant and distributed event streaming platform (see more on my Kafka post).

# Spring Boot

# Dependency Injection

# REST and RESTful APIs (Representational State Transfer)

# NoSQL vs SQL and when to use which

# Microservices

# SQL basic commands, types of joins

Microservices architecture refers to a technique that yields highly scalable, flexible applications by decomposing the application into discrete services that implement specific business functions. Unlike monolithic services which are interlinked and need to be scaled together, microservives are designed to be small and specialized (e.g., what previously used to be a functional call can now be a microservice). The benefit is that these services are "loosely coupled" and can be built, deployed, and scaled independently.

Benefits of microservices:
- Application components can be built in different programming languages
- Use of cloud-native function-as-a-service deployment options is possible
- Isolation, separation of concerns, and loose-coupling enables compartmentalized upgrades and enhancements

# Angular main concepts 

- Components, Templates, Directives, Dependency Injection

MVVM (https://stackoverflow.com/questions/36950582/angular-design-pattern-mvc-mvvm-or-mv?rq=1)

# Docker

- Docker is a platform to deploy apps
- Apps are packaged in __containers__ that can be run on any OS
- Apps run the same regardless of where they're run
- Docker images are stored in Docker Repositories (e.g., Docker Hub, Amazon ECR)
- A __Dockerfile__ tells docker how to __build__ a __Docker image__. When a Docker image is run it starts up a Docker __container__ which hosts our application

## Docker vs Virtual Machine

- Virtual machines use "Hypervisor"
- With Docker resources are shared with the host => we can have many containers on one server
- Docker uses "Docker Daemon"

## Runtime vs Compile time

Runtime is when the code is actually running. Compile time is the time when the source code is being converted to executable code.

## SQL joins

- inner join
- left join
- right join

## Race condition

A race condition happens when two or more processes are competing for a resource and depending on which process gets access & holds it first the outcome will be different.

A race condition is a situation on concurrent programming where two concurrent threads or processes compete for a resource and the resulting final state depends on who gets the resource first.

## Deadlock

Deadlock happens when two or more processes are holding some resources and trying to acquire some more resources which other processes already hold but are not willing to release until the other process also releases the resources it holds. Thus no progress is made: deadlock.

E.g., consider two processes A and B. A holds a lock on resource X and B holds a lock on resource Y. A needs Y to finish and B needs X to finish, so neither is willing to let go and we are in a deadlock.

In order for deadlock to occur, four conditions must be true:

1. Mutual exclusion - Each resource is either currently allocated to exactly one process or it is available. (Two processes cannot simultaneously control the same resource or be in their critical section).
2. Hold and Wait - processes currently holding resources can request new resources.
3. No preemption - Once a process holds a resource, it cannot be taken away by another process or the kernel.
4. Circular wait - Each process is waiting to obtain a resource which is held by another process.

## What is a database index?

A database index is a data structure that improves the speed of data retrieval operations on a database table at the cost of additional writes and storage space to maintain the index data structure. 

Indexes are used to quickly locate data without having to search every row in a database table every time a database table is accessed. Indexes can be created using one or more columns of a database table, providing the basis for both rapid random lookups and efficient access of ordered records.

## Set vs List vs Map

Set: data structure that guarantees no duplicates
List: linear block in memory, can store primitive types, fixed in size
Map: key value based data structure, guarantees O(1) look up (average case) can be O(n) in worst case (due to collisions -- when multiple keys may to same "bucket")
ArrayList: can store non primitive types, fast lookup if you know index, expensive insertion / deletion O(n) because we may have to allocate / deallocate memory and move data around, resizes and shrink automatically for us
LinkedList: O(1) insert and removal however O(n) lookup

## What is abstraction?

In programming, **abstraction** is the concept of hiding away unnecessary implementation details from the user. The goal is for users to only see the required information -- thereby reducing complexity on their end.

In Java, we can use abstraction by leveraging **interfaces** or **abstract** classes.

## What is an interface

In Java, an interface is a construct that allows us to define some contract. Every entity that implements this interface is guaranteed to abide to this contract.

One benefit of interfaces is that it allows us to follow the practice of **programming to an interface**. Programming to interfaces makes the code more robust, generic, and easier to maintain.

For example: assume we have a method that as an argument takes an instance of a database to perform some work. Instead of making the argument type be of a specific database instance (e.g., S3 vs MySQL vs PostgreSQL) we can have the argument type be of type Database which is an **interface**. The database interface defines all the functionality that we would expect from any interface and the S3, MySQL, and PostgreSQL types would **implement** this interface. Since they all **implement** the `Database` interface (i.e., **contract**), they are all guaranteed to **support the same functionality** and thus allows us to swap them out at any point if, for example, we decided to pass an S3 instance instead of a MySQL instance.

# Interface vs Abstract and when to use which

- A class `implements` an interface
- A class `extends` an abstract class
- A class can `extend` only one class but can `implement` any number of interfaces
- Interface defines a **contract** that all implementors must follow
- **Abstract classes and interfaces cannot be instantiated**
- An interface can `extend` another interface
- An **abstract** class **can extend another abstract class** and **implement one or more interface**
- All variables in an interface are public and final by default
- Abstract class may or may not provide an implementation to methods

When to use abstract class:
- Use an abstract class when you want to share code among several closely related classes 
- You expect that classes that extend your abstract class have many common methods or fields

When to use interface:
- You expect that unrelated classes would implement your interface
- You want to specify the behavior of a particular data type, but not concerned about who implements its behavior (e.g., we can have a method that requires an argument of type Database which is an interface that specifies all functionalities of a database instance.. for example, we don't care if instance is MySQL or PostgreSQL all we want to do is call db.close() and the connection should close).

## Pass by value vs pass by reference

With **pass by value**, the compiler makes a **copy** of the variable you are passing and sends that copy to the caller. To be clear, because we are making a COPY of the variable, the variable's value is COPIED to the new one. Thus, the caller and callee have **two independent variables with the same value**. **IMPORTANT:** if the callee modifies the parameter variable, the effect is not visible to the caller.

With pass by reference, the compiler literally takes the variable from the caller and passes it forward to the callee. Thus, the caller and the callee use the **same variable** for the parameter. **IMPORTANT:** if the callee modifies the parameter variable, the effect is visible to the caller's variable.

Java is pass by value. 

This means that the compiler WILL make a COPY of the variable we are passing.

If the variable is a primitive type (a.k.a. "value types") (e.g., `int`, `char`, etc..) then the copy of the value **is the actual data itself**. Why you ask? Because, by definition, **a primitive data type holds the data within its own memory allocation**. So, when the compiler makes a copy of the variable, the result is a new variable with the same data as the old one.

In the case the variable is a reference type (e.g., any `Object`) the compiler also makes a copy of the variable. HOWEVER, since reference type variables stores a **reference** to its data (vs the actual data itself -- as is the case with a primitive type) the value of the new variable is a COPY of the address to whatever the caller's variable was pointing to. Thus, the callers variable and the callees variable are both pointing to the SAME address in the heap. The implication here is that when the callee makes changes to that object at that address (that is pointed to by our variable) the caller WILL also see it. HOWEVER, since the callee does in the end have a different variable, if we change what the value of this variable is, the caller WILL NOT be affected. The callers variable will still point to the memory address it was pointing to before. 

If the language was pass by reference, then the caller and callee would be working with the SAME VARIABLE, so if the callee reassigned the variable value then that would also be visible to the caller. C++ and C# support this type of functionality. Java, Python, and most other languages do not. 

https://www.educative.io/edpresso/pass-by-value-vs-pass-by-reference

# Polymorphism

- From Greek, "polymorphism" means "many forms"
- Any Java object that can pass more than one IS-A test is considered to be polymorphic
- Exposes a behavior enabling **runtime choice of method to be invoked**, allowing our code to be more generic
- Polymorphism is based on inheritance
- Two types of polymorphism in Java: __static polymorphism__ and __dynamic polymorphism__
- __Static polymorphism__ happens at compile time an example is method overloading
- __Dynamic polymorphism__ happens at runtime an example is method overriding

Example:

We are building an animation effect in which we want to have an explosion on the screen. The explosion should be made up of different shapes. We can support this using polymorphism by having a Shape class which has a `draw` method. We will also need a `Square` and `Circle` class that `extend Shape`. Both the `Circle` and `Square` class will override the `draw` implementation from `Shape`. Next we can initialize an `ArrayList` of `Shape` objects and populate it with instances of both `Squares` and `Circles`. This is possible because `Square` and `Circle` are both instances of Shape (`IS A` relationship test). In the rendering section of our code, we can loop through these Shape objects and call the `draw()` method. Due to the power of polymorphism, the correct draw() method will be determined and called at runtime for each instance in our Array (whether it is a `Circle` or `Square`). This is polymorphism and it is powerful because it allows to make our code more generic.

## Primitive type vs Reference type

A data type is a value type (a.k.a., primitive type) if it holds the data within its own memory allocation.

A data type is a reference type if it stores a **reference** (i.e., **memory address**) to its data.

Reference:

- https://docs.microsoft.com/en-us/dotnet/visual-basic/programming-guide/language-features/data-types/value-types-and-reference-types
- https://stackoverflow.com/questions/8790809/whats-the-difference-between-primitive-and-reference-types

## Process vs Thread

**Both** processes and threads **are independent sequences of execution.**

The typical difference is that **threads (of the same process) run in a shared memory space**, while **processes run in separate memory spaces.**

Reference:

- https://stackoverflow.com/questions/200469/what-is-the-difference-between-a-process-and-a-thread

## What is more efficient 100 processes to do some work or 100 threads?

Vague question, I agree. “Better” must be better defined: is it better **robustness** or **better performance** ?

### Better robustness ?

The answer should be **100 processes**: if any of the process would fail, the others would continue to work.

If you’d go for the threads, a bug on a single thread could corrupt the memory and cause the whole system to fail.

### Better performance ?

It depends on the processing capacity, and more precisely the number of CPUs and cores:

In most of the cases the **100 threads** will outperform 100 processes, if there are not enough processors.

(Remember number of processes we can have == number of cores we have available. Also (side note) 1 CPU may have more than 1 core available to it)

Why? Because the threads as well as the processes would have to do context switches to share the processor:

- For threads context switching is light. For processes context switching involves more overhead

Of course, if you have enough processors to compensate this overhead, the 1000 processes could be a choice... unless
they are not completely independent, and need to communicate, which could create a bottleneck in the system, for example due to IPC.

Reference:

- https://softwareengineering.stackexchange.com/questions/401752/multiprocessing-vs-multithreading

## What is Closure in JavaScript?

A closure gives you access to an outer function’s scope from an inner function

```
function init() {
  var name = 'Mozilla'; // name is a local variable created by init
  function displayName() { // displayName() is the inner function, a closure
    alert(name); // use variable declared in the parent function
  }
  displayName();
}

init();
```

In above code, the function call successfully displays the value of the name variable, which is declared in its parent function.