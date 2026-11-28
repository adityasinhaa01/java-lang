<div align="center">
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020504,30:052516,65:0B4025,100:020504&height=180&section=header&text=CORE%20TO%20ADVANCED%20JAVA&fontSize=44&fontColor=FFFFFF&fontAlignY=38&animation=twinkling&desc=JVM%20INTERNALS%20%C2%B7%20COLLECTIONS%20%C2%B7%20STREAMS%20%C2%B7%20CONCURRENCY&descSize=14&descAlignY=62&descColor=A7F3D0" />

<a href="https://github.com/adityasinhaa01"><img src="https://img.shields.io/badge/Author-Aditya_Sinha-14532D?style=for-the-badge&logo=github&logoColor=white" /></a>&nbsp;&nbsp;
<img src="https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />&nbsp;&nbsp;
<img src="https://img.shields.io/badge/Modules-57_Lessons-0D1117?style=for-the-badge&labelColor=16A34A" />
</div>

---

## `01 / OVERVIEW`

This repository documents my structured journey through **Core & Advanced Java** — moving beyond basic syntax into **JVM architecture, memory management, functional programming, and high-concurrency internals**.

Each module contains clean, well-commented code implementations, internal workings, and practical edge cases.

---

## `02 / REPOSITORY STRUCTURE`

```text
java-mastery/
├── 01-fundamentals/          # JVM, Data Types, Bitwise, Control Flow, Arrays
├── 02-oop-architecture/      # Classes, Memory Copy, Inheritance, Polymorphism, Nested Classes
├── 03-core-apis-strings/     # I/O, Immutability, Object Class, Enums, String Pool
├── 04-generics-collections/  # Wildcards, Internal Working of Map/Set/Queue, Comparators
├── 05-functional-streams/    # Lambdas, Method References, Streams, Optional, Parallel Streams
├── 06-exceptions-jvm-memory/ # Exception Hierarchy, Stack/Heap/Method Area, GC Algorithms
└── 07-concurrency-threads/   # Locks, CAS & ABA Problem, ThreadPools, Virtual Threads
```

---

## `03 / CURRICULUM & PROGRESS TRACKER`

### Module 01 — Java Fundamentals & Memory Basics
- [ ] **#01** — Introduction to Java & Ecosystem Overview
- [ ] **#02** — First Java Program | JVM, JDK & JRE Explained | JSE vs JEE vs JME
- [ ] **#03** — Variables & Data Types | Identifiers, Literals, Keywords
- [ ] **#04** — How Java Stores Negative & Floating Point Numbers (IEEE 754 & 2's Complement)
- [ ] **#05** — Type Conversions & Type Promotions | Explicit & Implicit Casting
- [ ] **#06** — Operators | Arithmetic, Unary, Logical, Bitwise & Assignment
- [ ] **#07** — Conditional Statements | `if`, `if-else`, `if-else-if` Ladder & `switch`
- [ ] **#08** — Loops & Jump Statements | `for`, `while`, `do-while`, `break`, `continue`
- [ ] **#09** — Introduction to Arrays | Declaration, Initialization, Traversal & String Intro
- [ ] **#10** — How Arrays Work in Java | Heap, Contiguous Storage & Random Access
- [ ] **#11** — Functions Deep Dive | Recursion & Method Overloading

### Module 02 — Object-Oriented Programming & Design
- [ ] **#12** — Object-Oriented Programming | Classes, Objects & `new` Keyword
- [ ] **#13** — Constructors | Constructor Chaining, Overloading & `this` Keyword
- [ ] **#14** — Objects Deep Dive | Object Size, Call by Value vs Reference, Shallow vs Deep Copy
- [ ] **#15** — `static` & `final` Keywords | Static Methods, Blocks & `String[] args`
- [ ] **#16** — Encapsulation & Inheritance | Packages & `super` Keyword
- [ ] **#17** — Abstraction & Polymorphism in Depth | Abstract Classes vs Interfaces
- [ ] **#18** — AutoBoxing, Abstract Classes & POJOs | Why Only One Public Class Per File
- [ ] **#19** — Nested Classes | Static Nested, Inner, Local & Anonymous Classes

### Module 03 — Core Java APIs, Strings & Internals
- [ ] **#20** — Java I/O Deep Dive | `InputStream`, `System.in`, `Scanner` vs `BufferedReader`
- [ ] **#21** — Immutable Classes in Java | Designing Custom Immutable Objects
- [ ] **#22** — The `Object` Class | `equals()`, `hashCode()` Contract & `toString()`
- [ ] **#23** — Java Enums | Internals & Why Not Use `int`/`String` Constants
- [ ] **#24** — Interfaces Deep Dive | Default Methods, Functional & Marker Interfaces
- [ ] **#25** — Java Strings | String Constant Pool, Immutability & Internals
- [ ] **#26** — Strings Part 2 | String Methods, `StringBuilder` vs `StringBuffer`

### Module 04 — Generics & Collections Framework
- [ ] **#27** — Generics Deep Dive | Type Erasure & Bounded Types (`extends`)
- [ ] **#28** — Wildcards in Generics | Unbounded (`?`), Upper (`? extends`) & Lower (`? super`) Bounds
- [ ] **#29** — Collection Framework Overview | Data Structures & Complete Hierarchy
- [ ] **#30** — `Iterable` Interface | Why `Iterator` Exists & Enhanced For-Each Loop
- [ ] **#31** — `Collection` Interface Deep Dive | Core Methods & Internals
- [ ] **#32** — `List` Interface | `ArrayList`, `LinkedList`, `Vector` & `Stack` Internals
- [ ] **#33** — `Set` & `Map` Internals | Internal Working of `HashMap`, `HashSet` & `TreeMap`
- [ ] **#34** — Specialized Maps & Sets | `EnumMap`, `IdentityHashMap`, `WeakHashMap` & Methods
- [ ] **#35** — `Queue` & `Deque` Deep Dive | `PriorityQueue` & Binary Heap Internals
- [ ] **#36** — `Comparable` Interface & `Collections` Utility Class | Natural Ordering

### Module 05 — Functional Programming & Streams API
- [ ] **#37** — Lambdas & Functional Interfaces | Custom Ordering with `Comparator`
- [ ] **#38** — Functional Interfaces Deep Dive | Method References & Function Composition
- [ ] **#39** — Introduction to Java Streams | Creation & Lazy Pipeline Architecture
- [ ] **#40** — Stream Operations Deep Dive | Intermediate & Terminal Operations
- [ ] **#41** — `Optional` Class from Scratch | Null-Safety & Streams Integration
- [ ] **#42** — Parallel Streams & ForkJoin | Primitive `Optional` Classes (`OptionalInt`, etc.)

### Module 06 — Exception Handling & JVM Memory Architecture
- [ ] **#43** — Exception Handling from Scratch | Checked vs Unchecked Exceptions & Errors
- [ ] **#44** — Exception Hierarchy Deep Dive | `throw` vs `throws` & Custom Exceptions
- [ ] **#45** — JVM Memory Management | Stack, Heap, Method Area (Metaspace) & PC Register
- [ ] **#46** — Heap Memory & Garbage Collection | GC Roots, Mark-Sweep, G1 & ZGC Algorithms

### Module 07 — Multithreading & Modern Concurrency
- [ ] **#47** — Introduction to Multithreading | Process vs Thread & Context Switching
- [ ] **#48** — Thread Creation & Lifecycle | `Thread`, `Runnable` & Thread States
- [ ] **#49** — Thread Control Methods | `sleep()`, `join()`, `yield()`, `interrupt()` & Priorities
- [ ] **#50** — Concurrency Hazards | Race Conditions, Memory Visibility (`volatile`) & Reordering
- [ ] **#51** — Monitor Locks | `synchronized` Blocks, Object vs Class-Level Locks
- [ ] **#52** — Inter-Thread Communication | `wait()`, `notify()` & `notifyAll()` Deep Dive
- [ ] **#53** — `java.util.concurrent.locks` | `ReentrantLock`, `ReadWriteLock`, `StampedLock` & `Semaphore`
- [ ] **#54** — Lock-Free Concurrency Part 1 | `AtomicVariables` & Compare-And-Swap (CAS)
- [ ] **#55** — Lock-Free Concurrency Part 2 | CAS Retry Loops & The ABA Problem (`AtomicStampedReference`)
- [ ] **#56** — Executor Framework | `ThreadPoolExecutor`, `Future` & `Callable`
- [ ] **#57** — Modern Async & Concurrency | `CompletableFuture`, Fork-Join Pool, `ThreadLocal` & Virtual Threads (Project Loom)

---

## `04 / TECH STACK & ENVIRONMENT`

<div align="center">
<img src="https://img.shields.io/badge/Java_21+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
</div>

---

<div align="center">
<sub>"Think deeply. Build relentlessly." — Aditya Sinha</sub>
</div>
