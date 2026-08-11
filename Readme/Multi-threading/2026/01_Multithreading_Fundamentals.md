# 🧵 Multithreading Fundamentals

---

## Table of Contents

1. [Why Do We Need Multithreading?](#1-why-do-we-need-multithreading)
2. [Multitasking](#2-multitasking)
   - [Process-Based Multitasking](#21-process-based-multitasking)
   - [Thread-Based Multitasking](#22-thread-based-multitasking)
3. [Process](#3-process)
4. [Thread](#4-thread)
5. [Process vs Thread](#5-process-vs-thread)
6. [Multithreading](#6-multithreading)
7. [Concurrency](#7-concurrency)
8. [Parallelism](#8-parallelism)
9. [Concurrency vs Parallelism](#9-concurrency-vs-parallelism)
10. [Context Switching](#10-context-switching)
11. [Why Context Switching Matters](#11-why-context-switching-matters)
12. [CPU Cores, Logical Processors and Threads](#12-cpu-cores-logical-processors-and-threads)
13. [Thread Scheduling](#13-thread-scheduling)
14. [When Does Multithreading Help?](#14-when-does-multithreading-help)
15. [CPU-Bound vs I/O-Bound](#15-cpu-bound-vs-io-bound)
16. [Shared Memory: The Major Benefit of Threads](#16-shared-memory-the-major-benefit-of-threads)
17. [Shared Memory: The Major Cost](#17-shared-memory-the-major-cost)
18. [First Concurrency Bug: Race Condition](#18-first-concurrency-bug-race-condition)
19. [Atomicity](#19-atomicity)
20. [Visibility](#20-visibility)
21. [Ordering](#21-ordering)
22. [The Three Fundamental Concurrency Questions](#22-the-three-fundamental-concurrency-questions)
23. [Task vs Thread](#23-task-vs-thread)
24. [Multithreading vs Multiprocessing](#24-multithreading-vs-multiprocessing)
25. [Why This Matters for Distributed Systems](#25-why-this-matters-for-distributed-systems)
26. [Common Misconceptions](#26-common-misconceptions)
27. [A Unified Mental Model](#27-a-unified-mental-model)
28. [What We Have Not Covered Yet](#28-what-we-have-not-covered-yet)
29. [Interview Perspective](#29-interview-perspective)
30. [Key Takeaways](#30-key-takeaways)

---

## 🎯 Goal of This Chapter

Build a clear foundation of **Process, Thread, Multithreading, Concurrency, and Parallelism**, while getting a high-level map of the concepts we will explore later.

> **Don't worry about mastering every concept introduced here — this chapter is the map, not the entire journey.**

---

## 1. Why Do We Need Multithreading?

...

Multithreading is the ability of a program to have **multiple execution flows** that can make progress concurrently within a process.

Before learning Java's threading APIs, we first need to understand the foundation:

```java
Process
   ↓
Thread
   ↓
Shared Memory
   ↓
Concurrency
   ↓
Parallelism
   ↓
Concurrency Problems
```

The goal of this chapter is to build this foundation from the beginner level and gradually introduce the reasoning required at an SDE-2+ level.

> **The difficult part of multithreading is not creating threads. It is reasoning about how multiple execution flows interact.**

---

# 1. Why Do We Need Multithreading?

A single-threaded application has one primary execution flow:

```java
Task A
   ↓
Task B
   ↓
Task C
   ↓
Task D
```

Suppose Task A performs a network call:

```java
Thread
  ↓
Send HTTP request
  ↓
Wait for response
  ↓
Process response
```

During the waiting period, the thread may not be doing useful CPU work.

With multiple execution flows, other independent work can make progress:

```java
Thread 1 → HTTP Request A ───────────────→
Thread 2 → CPU Work ─────────────────────→
Thread 3 → HTTP Request B ───────────────→
```

This can improve:

- Responsiveness
- Throughput
- Resource utilization
- Ability to handle independent tasks concurrently

However, multithreading introduces its own complexity:

- Shared mutable state
- Race conditions
- Visibility problems
- Ordering problems
- Synchronization
- Deadlocks
- Resource contention
- Coordination complexity

Therefore:

> **Multithreading is a trade-off: more concurrency can improve performance, but it also increases the complexity of maintaining correctness.**

---

# 2. Multitasking

**Multitasking** means allowing multiple tasks to make progress during the same period of time.

At a high level, multitasking can be divided into:

```java
Multitasking
├── Process-based
└── Thread-based
```

---

## 2.1 Process-Based Multitasking

The operating system can run multiple independent processes.

For example:

```java
Browser Process
Music Player Process
IDE Process
Database Process
```

Each process has its own execution environment and memory space.

```java
┌───────────────────────┐
│ Browser Process       │
│ Own Memory            │
└───────────────────────┘

┌───────────────────────┐
│ IDE Process           │
│ Own Memory            │
└───────────────────────┘

┌───────────────────────┐
│ Database Process      │
│ Own Memory            │
└───────────────────────┘
```

Because processes have separate memory spaces, communication between them requires **Inter-Process Communication (IPC)** mechanisms such as:

- Pipes
- Sockets
- Files
- Shared-memory IPC
- Other OS-level mechanisms

### Java Example

The JVM itself runs as a process.

Java can also create operating-system processes using mechanisms such as `ProcessBuilder`.

---

## 2.2 Thread-Based Multitasking

A single process can contain multiple threads:

```java
Java Application / JVM Process
│
├── Thread 1
├── Thread 2
├── Thread 3
└── Thread 4
```

Threads belonging to the same process share many process resources, including application memory.

This makes communication easier:

```java
Thread A
   ↓
Shared Object
   ↑
Thread B
```

But this convenience introduces a major challenge:

> **Multiple threads can access the same mutable state at the same time.**

That is the foundation of many concurrency bugs.

---

# 3. Process

A **process** is an independent execution environment managed by the operating system.

A process has its own:

- Address space
- Memory
- Resources
- Execution environment
- OS-level identity

Conceptually:

```java
┌───────────────────────────────┐
│ Java Application Process      │
│                               │
│   Heap                        │
│   JVM resources               │
│   Loaded classes              │
│   Threads                     │
│   Other process resources     │
└───────────────────────────────┘
```

A process provides a relatively strong isolation boundary.

For example:

```java
Application A
     │
     │ own memory
     ▼

Application B
     │
     │ own memory
     ▼

Application C
```

A failure in one process is generally isolated from the memory of another process.

---

# 4. Thread

A **thread** is an execution path within a process.

A process can contain one or many threads:

```java
Process
│
├── Thread 1
├── Thread 2
├── Thread 3
└── Thread 4
```

Threads belonging to the same process share process resources and memory.

Conceptually:

```java
             Process
                │
       ┌────────┼────────┐
       ↓        ↓        ↓
   Thread 1  Thread 2  Thread 3
       │        │        │
       └────────┼────────┘
                ↓
          Shared Memory
```

At the same time, each thread has its own execution-related state, such as:

- Program counter
- Stack
- Registers / execution context

A useful mental model is:

> **Process = resource and isolation boundary**
> 
> **Thread = execution path inside that boundary**

---

# 5. Process vs Thread

| Feature             | Process                           | Thread                                |
| ------------------- | --------------------------------- | ------------------------------------- |
| Meaning             | Independent execution environment | Execution path inside a process       |
| Memory              | Separate address space            | Shares process memory                 |
| Resources           | Own process resources             | Shares many process resources         |
| Communication       | Usually requires IPC              | Can communicate through shared memory |
| Isolation           | Stronger                          | Weaker                                |
| Management overhead | Generally higher                  | Generally lower                       |
| Failure isolation   | Better                            | Failure can affect the process        |

### Interview Perspective

If asked:

> **Why are threads considered lightweight compared with processes?**

The important reason is that threads within the same process share many resources and the same address space, whereas processes have separate address spaces and stronger isolation.

Do not reduce the answer to:

> "Threads are lightweight processes."

That phrase is commonly used, but the more useful explanation is **what they share and what they do not**.

---

# 6. Multithreading

**Multithreading** means using multiple threads within a process so that multiple execution flows can make progress concurrently.

For example, a server application may handle multiple requests:

```java
Server Process
│
├── Thread 1 → Request A
├── Thread 2 → Request B
├── Thread 3 → Request C
└── Thread 4 → Request D
```

This does not necessarily mean all four threads execute at exactly the same moment.

That distinction leads to two important concepts:

```java
Concurrency
    vs
Parallelism
```

---

# 7. Concurrency

**Concurrency** means multiple tasks are in progress during overlapping periods of time.

Concurrency does **not** require multiple CPU cores.

For example, on a single CPU core:

```java
Time →

Thread A: ███       ███       ███
Thread B:    ███       ███       ███
```

The CPU switches between runnable execution flows.

Both tasks make progress over the same period.

Therefore:

> **Concurrency is about managing multiple tasks that are in progress during overlapping periods.**

***Concurrency means switching between tasks rapidly enough that multiple tasks appear to make progress at the same time. Technically, on a single CPU core, the tasks are interleaved rather than executed simultaneously.***

---

# 8. Parallelism

**Parallelism** means multiple tasks are executing simultaneously.

Multiple CPU cores can provide multiple execution resources:

```java
CPU Core 1 → Task A █████████████
CPU Core 2 → Task B █████████████
CPU Core 3 → Task C █████████████
```

Here, Task A, Task B, and Task C can genuinely execute at the same time.

---

# 9. Concurrency vs Parallelism

|                              | Concurrency                                             | Parallelism                               |
| ---------------------------- | ------------------------------------------------------- | ----------------------------------------- |
| Core idea                    | Multiple tasks make progress during overlapping periods | Multiple tasks execute simultaneously     |
| Multiple CPU cores required? | No                                                      | Typically yes                             |
| Possible on one CPU core?    | Yes                                                     | No true simultaneous execution            |
| Primary benefit              | Managing multiple activities                            | Executing independent work simultaneously |
| Typical example              | I/O-heavy application                                   | CPU-heavy computation                     |

### Mental Model

```java
Concurrency
= Multiple things are in progress.

Parallelism
= Multiple things are happening at the same time.
```

Therefore:

```java
Concurrency ≠ Parallelism
```

But a system can be both:

```java
Concurrent
   +
Parallel
```

For example, a server can concurrently manage thousands of requests while multiple CPU cores execute different runnable tasks in parallel.

---

# 10. Context Switching

When multiple runnable threads compete for CPU execution, the operating system scheduler may switch the CPU from one execution context to another.

This is called **context switching**.

Conceptually:

```java
Thread A
   ↓
Save execution state
   ↓
Select Thread B
   ↓
Restore Thread B state
   ↓
Thread B executes
   ↓
Save Thread B state
   ↓
Restore Thread A state
   ↓
Thread A continues
```

The saved state can include information such as:

- CPU registers
- Program counter
- Stack-related state
- Other execution context required to resume the thread

---

# 11. Why Context Switching Matters

Context switching makes concurrency possible even when the number of runnable threads is greater than the available CPU execution resources.

But switching itself has overhead.

```java
More Runnable Threads
        ↓
More Scheduling Decisions
        ↓
Potentially More Context Switching
        ↓
More Overhead
```

This leads to an important engineering principle:

> **More threads do not automatically mean better performance.**

Too many threads can increase:

- Context-switching overhead
- Memory consumption
- Scheduling overhead
- CPU contention
- Lock contention
- Application complexity

The objective is not to create as many threads as possible.

The objective is to choose an appropriate execution strategy for the workload.

---

# 12. CPU Cores, Logical Processors and Threads

Suppose a machine exposes:

```java
8 logical processors
```

and an application has:

```java
100 application threads
```

This does **not** mean all 100 threads execute simultaneously.

Instead:

```java
100 Runnable Threads
        ↓
Operating System Scheduler
        ↓
Available CPU Execution Resources
```

The scheduler decides which runnable threads get CPU time.

Therefore:

> **Number of application threads ≠ number of simultaneously executing threads.**

Modern CPUs can expose multiple logical processors per physical core through technologies such as simultaneous multithreading, so "number of cores" and "number of logical processors" are also not always identical.

For Java concurrency, the important lesson is:

> **Concurrency level should be reasoned about using the workload and available execution resources, not simply by choosing an arbitrary number of threads.**

---

# 13. Thread Scheduling

When multiple threads are runnable, the operating system scheduler determines which thread gets CPU time.

Conceptually:

```java
  Runnable Threads
        ↓
Operating System Scheduler
        ↓
   CPU Execution
```

The exact scheduling behavior depends on the operating system, JVM, hardware, and runtime conditions.

Therefore, application correctness should **never depend on a particular thread executing first**.

For example, this is unsafe reasoning:

```java
Thread A will probably execute first.
      ↓
Therefore Thread B will probably see A's update.
```

Instead, correctness must come from explicit concurrency guarantees such as:

- Synchronization
- `volatile`
- Atomic operations
- Locks
- Higher-level concurrency utilities

These will be covered in later chapters.

---

# 14. When Does Multithreading Help?

Multithreading is most useful when work can make progress independently.

Two broad workload categories are especially important.

---

## 14.1 I/O-Bound Work

An I/O-bound task spends a significant amount of time waiting for external resources.

Examples:

- Database calls
- HTTP requests
- Network communication
- File operations

Conceptually:

```java
Thread
  ↓
CPU work
  ↓
I/O request
  ↓
Waiting
  ↓
Response
  ↓
CPU work
```

During the waiting period, another execution flow can potentially make progress.

For example:

```java
Thread 1 → Database call → Waiting
Thread 2 → Process request
Thread 3 → Database call → Waiting
Thread 4 → Process request
```

This is one reason concurrency is valuable in server applications.

---

## 14.2 CPU-Bound Work

A CPU-bound task spends most of its time performing computation.

Examples:

- Compression
- Image processing
- Mathematical calculations
- CPU-intensive transformations

Conceptually:

```java
Task
  ↓
CPU
  ↓
CPU
  ↓
CPU
```

If there are multiple independent CPU-bound tasks and multiple CPU execution resources, parallel execution can improve throughput.

However, adding more application threads than the available CPU execution capacity does not automatically make the workload faster.

---

# 15. CPU-Bound vs I/O-Bound

|                            | CPU-Bound                               | I/O-Bound                  |
| -------------------------- | --------------------------------------- | -------------------------- |
| Main bottleneck            | CPU                                     | External resource / I/O    |
| Thread spends most time    | Computing                               | Waiting                    |
| More concurrency can help? | Sometimes, up to available CPU capacity | Often useful               |
| Typical examples           | Compression, calculations               | DB, HTTP, file I/O         |
| Important concern          | CPU saturation                          | Waiting / resource latency |

This distinction becomes important later when discussing:

- Thread pools
- Executor configuration
- Asynchronous programming
- Virtual threads

---

# 16. Shared Memory: The Major Benefit of Threads

Threads in the same process can access shared objects.

For example:

```java
class Account {
    int balance;
}
```

Suppose multiple threads access the same object:

```java
             Account
                │
          balance = 1000
                │
       ┌────────┴────────┐
       ↓                 ↓
   Thread A           Thread B
       │                 │
       └────────┬────────┘
                ↓
          Shared State
```

This makes communication between threads convenient.

Thread A can update an object and Thread B can potentially access the same object.

Unlike communication between separate processes, the application does not need to serialize the object into a network message just to share it between threads.

But this benefit creates a major challenge.

---

# 17. Shared Memory: The Major Cost

Suppose two threads modify the same mutable state:

```java
Thread A ──┐
           ├── Shared Object
Thread B ──┘
```

Now we must answer:

- Who can access the state?
- Who can modify it?
- Can operations overlap?
- Is an operation atomic?
- Will another thread see the update?
- In what order can operations become visible?
- How should access be coordinated?

This leads to the three fundamental concurrency concerns:

```java
Atomicity
Visibility
Ordering
```

These concepts will later lead us into the **Java Memory Model**.

---

# 18. First Concurrency Bug: Race Condition

Consider:

```java
class Counter {
    int count = 0;

    void increment() {
        count++;
    }
}
```

At first glance:

```java
count++;
```

looks like one operation.

Conceptually, however:

```java
Read count
     ↓
Add 1
     ↓
Write count
```

Now suppose two threads execute it concurrently.

Initial value:

```java
count = 0
```

Possible interleaving:

```java
Thread A → Read 0
Thread B → Read 0
Thread A → Write 1
Thread B → Write 1
```

Final result:

```java
count = 1
```

But logically, two increments should produce:

```java
count = 2
```

This is a **race condition**.

The important lesson is:

> **A single line of Java code is not necessarily a single atomic operation.**

We will study race conditions and thread safety properly in the next chapter.

---

# 19. Atomicity

**Atomicity** means an operation behaves as one indivisible unit from the perspective of other threads.

Consider:

```java
count++;
```

Conceptually:

```java
Read
  ↓
Modify
  ↓
Write
```

Another thread may interleave between these steps.

Therefore:

```java
count++;
```

is not automatically an atomic increment merely because it is one line of source code.

This is one of the most important ideas in Java concurrency.

---

# 20. Visibility

Suppose:

```java
Thread A
   ↓
Updates shared state
```

and:

```java
Thread B
   ↓
Reads shared state
```

A common beginner assumption is:

> "Thread B will obviously see the latest value."

That assumption is not sufficient for concurrent programming.

The Java Memory Model defines the visibility and ordering guarantees between threads.

Later we will study mechanisms such as:

- `volatile`
- `synchronized`
- Locks
- Atomic variables

and the **happens-before relationship**.

For now, remember:

> **Writing a shared variable and guaranteeing that another thread observes that write are related but distinct concerns.**

---

# 21. Ordering

Concurrent programs also need to reason about **ordering**.

Suppose:

```java
Operation A
    ↓
Operation B
```

A programmer may expect:

```java
A happens before B
```

But concurrent execution, compiler optimizations, CPU behavior, and memory visibility rules mean that we cannot simply assume every observed operation follows the source-code order we have in mind.

The Java Memory Model provides rules for when ordering is guaranteed.

This is why concurrency correctness cannot be based only on reading source code from top to bottom.

---

# 22. The Three Fundamental Concurrency Questions

Whenever multiple threads interact, ask:

### 1. Atomicity

> Can this operation be observed or interleaved halfway through?

### 2. Visibility

> When one thread updates state, when is that update guaranteed to be visible to another thread?

### 3. Ordering

> What ordering between operations is guaranteed across threads?

Therefore:

```java
Concurrent Program
      ↓
┌─────┼─────┐
↓     ↓     ↓
```

Atomicity Visibility Ordering

These three concepts form the conceptual bridge to the **Java Memory Model**.

---

# 23. Task vs Thread

One of the most important design distinctions in modern Java concurrency is:

```java
Task = What needs to be done
```

versus:

```java
Thread
=
Execution mechanism
```

For example:

```java
100 Tasks
     ↓
Execution Mechanism
     ↓
10 Threads
```

An application does not necessarily need one thread for every task.

This distinction eventually leads to:

```java
  Task
   ↓
Executor
   ↓
Thread Pool
   ↓
 Thread
```

This is why the Executor Framework becomes a major improvement over manually creating threads for every piece of work.

---

# 24. Multithreading vs Multiprocessing

These concepts are related but fundamentally different.

### Multithreading

```java
One Process
    │
  ┌─┼─┐
  ↓ ↓ ↓
 T1 T2 T3
    │
    ↓
Shared Memory
```

### Multiprocessing

```java
Process A             Process B
    │                     │
Own Memory            Own Memory
```

The core distinction is:

> **Threads within a process can share memory. Processes have separate address spaces.**

This distinction becomes extremely important when moving from Java concurrency to Distributed Systems.

---

# 25. Why This Matters for Distributed Systems

Java concurrency starts with an assumption:

```java
ONE PROCESS / JVM
        │
┌───────┼───────┐
↓       ↓       ↓
```

Thread 1 Thread 2 Thread 3
│                    │                   │
└───────┼───────┘
                      ↓
           Shared Memory

Distributed Systems removes that shared-memory assumption.

Instead:

```java
MACHINE A                    MACHINE B
┌──────────────┐             ┌──────────────┐
│   Process    │             │   Process    │
│   Thread(s)  │             │   Thread(s)  │
└──────────────┘             └──────────────┘
       │                            │
       └────────── Network ─────────┘
```

Now coordination happens through mechanisms such as:

- Network messages
- HTTP / RPC
- Queues
- Events
- Distributed locks
- Consensus mechanisms

And new problems appear:

- Network latency
- Network failure
- Message loss
- Message duplication
- Partial failure
- Distributed state
- Ordering across machines
- Distributed coordination

This gives us an important learning progression:

```java
Java Concurrency
      ↓
Multiple Threads
      ↓
Shared Memory
      ↓
Race Conditions
      ↓
Atomicity / Visibility / Ordering
      ↓
Synchronization
      ↓
Coordination
      ↓
Distributed Systems
      ↓
Multiple Processes / Machines
      ↓
No Shared Memory
      ↓
Network-Based Coordination
```

Understanding concurrency inside one JVM therefore gives us a useful foundation for reasoning about concurrency across machines.

---

# 26. Common Misconceptions

## Misconception 1: More threads always mean better performance

False.

More threads can increase:

- Context switching
- Memory usage
- Scheduling overhead
- Contention

The correct question is:

> **How much concurrency does this workload actually benefit from?**

---

## Misconception 2: Concurrency means parallel execution

False.

Concurrency can exist on a single CPU core.

```java
Concurrency
    ≠
Parallelism
```

---

## Misconception 3: Multiple threads automatically make an application faster

False.

If threads compete for the same lock, resource, CPU, or database connection, additional threads may make performance worse.

---

## Misconception 4: `count++` is atomic

False.

It involves a read-modify-write sequence.

---

## Misconception 5: Shared memory is always an advantage

It is both an advantage and a source of complexity.

```java
Shared Memory
    ↓
Easy Communication
    +
Shared Mutable State
    ↓
Concurrency Problems
```

---

## Misconception 6: Thread scheduling can be predicted

Application correctness should not depend on which thread the scheduler chooses first.

---

## 27. A Unified Mental Model

All the fundamentals fit together:

```java
```
Operating System
       │
       ▼
    Process
       │
   ┌───┼───┐
   ▼   ▼   ▼
  T1  T2  T3
   │   │   │
   └───┼───┘
       ▼
  Shared Memory
       │
       ▼
  Concurrent Work
       │
       ├───────────────────────┐
       ▼                       ▼
   Single Core            Multiple Cores
       │                       │
       ▼                       ▼
Context Switching          Parallel
  / Interleaving           Execution
       │                       │
       └───────────┬───────────┘
                   ▼
          Shared Mutable State
                   │
                   ▼
       Potential Concurrency
             Problems
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
      Atomicity Visibility Ordering
          │        │        │
          └────────┼────────┘
                   ▼
          Java Memory Model
                   │
                   ▼
            Synchronization
                   │
                   ▼
             Coordination
```

---

# 28. What We Have Not Covered Yet

This chapter deliberately focuses on **fundamentals**.

The following topics belong to later chapters and are intentionally not explained here in depth:

- Thread creation
- `Thread`
- `Runnable`
- `Callable`
- `start()`
- `run()`
- Thread lifecycle
- `sleep()`
- `join()`
- `interrupt()`
- `synchronized`
- `Lock`
- `wait()` / `notify()`
- `volatile`
- Atomic classes
- Executor Framework
- Thread pools
- `CompletableFuture`
- Virtual Threads

This separation keeps the learning progression clean:

```java
Fundamentals
     ↓
Thread Mechanics
     ↓
Shared State & Thread Safety
     ↓
Java Memory Model
     ↓
Synchronization
     ↓
Advanced Concurrency
```

---

# 🎯 Interview Perspective

For an SDE-2+ interview, you should be able to explain these concepts without relying on memorized definitions.

You should be able to answer questions such as:

### Basic

- What is a process?
- What is a thread?
- Why are threads lighter than processes?
- What is multitasking?
- What is multithreading?
- What is concurrency?
- What is parallelism?

### Intermediate

- Can concurrency exist on a single CPU core?
- Why does context switching have overhead?
- Why don't more threads always improve performance?
- What is the difference between CPU-bound and I/O-bound workloads?
- Why is shared memory both useful and dangerous?

### Advanced

- Why is `count++` not necessarily safe with multiple threads?
- What are atomicity, visibility, and ordering?
- Why can source-code order alone be insufficient to reason about concurrent execution?
- Why does the Java Memory Model matter?
- How does the shared-memory model of Java concurrency differ from Distributed Systems?

If you can reason through these rather than merely define them, the fundamentals are in place.

---

# 🎯 Key Takeaways

- A **process** is an independent execution environment with its own address space and resources.
- A **thread** is an execution path within a process.
- Threads within the same process can **share memory and resources**.
- **Multitasking** means multiple tasks can make progress during the same period.
- **Multithreading** uses multiple threads within a process.
- **Concurrency** means multiple tasks can make progress during overlapping periods.
- **Parallelism** means multiple tasks execute simultaneously.
- Concurrency can exist on a single CPU core through scheduling and context switching.
- Context switching enables concurrency but introduces overhead.
- More threads do **not** automatically mean better performance.
- I/O-bound and CPU-bound workloads have different concurrency characteristics.
- A thread is an **execution mechanism**; a task is the **work to be performed**.
- Shared memory makes communication between threads convenient.
- Shared mutable state introduces correctness problems.
- `count++` demonstrates why a single source-code statement is not necessarily an atomic operation.
- The three foundational concurrency concerns are **atomicity, visibility, and ordering**.
- These concepts lead directly to the **Java Memory Model**.
- Java concurrency primarily deals with multiple execution flows within a shared-memory process.
- Distributed Systems extends the problem to multiple processes and machines without shared memory.

> **The fundamental challenge of concurrency is not creating multiple threads. It is making multiple independent execution flows interact correctly.**

---

## The actual purpose of Multithreading Fundamentals

```java
            Multithreading Fundamentals
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
   Process         Thread      Multithreading
      │              │              │
      └──────────────┼──────────────┘
                     ▼
             Why do we need it?
                     │
                     ▼
                Concurrency
                     │
                     ▼
                Parallelism
                     │
                     ▼
               Shared Memory
                     │
                     ▼
             "What can go wrong?"
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
  Atomicity      Visibility      Ordering
                     │
                     ▼
             Java Memory Model
                     │
                     ▼
              Synchronization
                     │
                     ▼
               Coordination
                     │
                     ▼
           Advanced Concurrency
```