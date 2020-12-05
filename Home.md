Welcome to the CTCI wiki (a work in progress)!

**abstract data type:** describes the properties and functionality of some concept (e.g., stack or queue) without describing the implementation.

**abstract class:** an abstract class is a generalization concept. It is a class you invent to only use as a base class for inheritance but not to instantiate objects from.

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

Polymorphism

Aggregation vs Composition and when to use which

SOLID principles

interface vs abstract class and when to use which

SQL basic commands, types of joins

Kafka

Spring Boot

Dependency Injection

REST and RESTful APIs (Representational State Transfer)

NoSQL vs SQL and when to use which

Docker (what is it, image vs container, etc..)

session vs cookies (https://stackoverflow.com/questions/6253633/cookies-vs-sessions)

local storage vs cookies (https://stackoverflow.com/questions/3220660/local-storage-vs-cookies)

mutex, barrier, semaphore, etc...

Microservices

Angular main concepts (Components, Templates, Directives, Dependency Injection)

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