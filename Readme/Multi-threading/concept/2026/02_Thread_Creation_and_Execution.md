# 🧵 Thread Creation & Execution

This chapter explains **how Java creates a thread and how the work assigned to that thread actually begins execution**.

The goal is to build a clear understanding of:

- How a thread is created
- Why `start()` is different from `run()`
- How `Runnable` separates a task from the thread that executes it
- Common creation-related pitfalls and interview questions

> **Scope:** Thread lifecycle states and control mechanisms such as `sleep()`, `join()`, `yield()`, and `interrupt()` are covered in **03. Thread Lifecycle & Control**.

---

## Table of Contents

1. [Ways to Create a Thread](#1-ways-to-create-a-thread)
2. [Extending the `Thread` Class](#2-extending-the-thread-class)
   - [2.1 Basic Example](#21-basic-example)
   - [2.2 How `start()` and `run()` Work](#22-how-start-and-run-work)
   - [2.3 Case: `start()` vs `run()`](#23-case-start-vs-run)
   - [2.4 Case: Thread Scheduler and Execution Order](#24-case-thread-scheduler-and-execution-order)
   - [2.5 Case: `run()` Is Not Overridden](#25-case-run-is-not-overridden)
   - [2.6 Case: Overloading `run()`](#26-case-overloading-run)
   - [2.7 Case: Overriding `start()`](#27-case-overriding-start)
   - [2.8 Case: Starting the Same Thread Twice](#28-case-starting-the-same-thread-twice)
3. [Implementing `Runnable`](#3-implementing-runnable)
   - [3.1 Why `Runnable` Exists](#31-why-runnable-exists)
   - [3.2 Basic Example](#32-basic-example)
   - [3.3 How `Runnable` Starts a New Thread](#33-how-runnable-starts-a-new-thread)
   - [3.4 How Does `Thread` Connect to `Runnable`?](#34-how-does-thread-connect-to-runnable)
   - [3.5 `Runnable` vs `Thread`](#35-runnable-vs-thread)
   - [3.6 Common `Runnable` Cases](#36-common-runnable-cases)
4. [Thread Constructors](#4-thread-constructors)
5. [Thread Naming](#5-thread-naming)
6. [Modern Java Note](#6-modern-java-note)
7. [Unified Mental Model](#7-unified-mental-model)
8. [Key Takeaways](#8-key-takeaways)

---

## 🧵1. Ways to Create a Thread

Java traditionally provides two primary ways to define the work that a thread should execute:

1. **Extend the `Thread` class**
2. **Implement the `Runnable` interface**

These approaches look different, but both ultimately involve a `Thread` whose `start()` method begins a new execution path.

**Modern Java also provides higher-level mechanisms such as executors and thread builders, but those are covered in their dedicated chapters.**

---

## 2. Extending the `Thread` Class

Create a subclass of `Thread` and override its `run()` method.

The `run()` method defines the work that should be performed when the thread executes.

### 2.1 Basic Example

---

```java
class MyThread extends Thread {

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(
                Thread.currentThread().getName() + " : " + i
            );
        }
    }
}

public class ThreadDemo {

    public static void main(String[] args) {

        MyThread t = new MyThread();
        t.setName("worker");

        t.start(); // Starts a new thread and invokes the run() method in that thread

        System.out.println(
            "Main thread: " +
            Thread.currentThread().getName()
        );
    }
}
```

### Expected Output

One possible output is:

```java
Main thread: main
worker : 1
worker : 2
worker : 3
worker : 4
worker : 5
```

However, the exact order is **not guaranteed** because `main` and `worker` are executing concurrently.

Another valid output could be:

```java
worker : 1
Main thread: main
worker : 2
worker : 3
worker : 4
worker : 5
```

> **Do not assume a particular execution order between concurrent threads unless the program explicitly establishes that ordering.**

---

### 2.2 How `start()` and `run()` Work

After creating the `Thread` object and defining its `run()` method, the important question is:

> **How does the code inside `run()` actually start executing?**

The answer is:

```java
t.start();
```

Calling `start()` starts the thread's execution. The new thread then executes its `run()` method.

Conceptually:

```java
Thread object
     │
     │ start()
     ▼
New execution path
     │
     ▼
   run()
     │
     ▼
Task executes
```

So:

```java
t.start();   // Starts a new thread and invokes the run() method in that thread
```

The important distinction is:

```java
start()
→ starts the thread

run()
→ contains the work performed by the thread
```

`start()` is therefore not simply an ordinary method call to `run()`.

Its purpose is to start the thread; the new thread's execution then proceeds through `run()`.

---

### 2.3 Case: `start()` vs `run()`

This is one of the most important interview concepts in Java multithreading.

#### `t.start()`

```java
t.start();
```

`start()`:

- Starts a new thread of execution.
- Causes that thread to execute `run()`.
- Allows the calling thread to continue independently.
- Can be called only once for a particular `Thread` object.

Conceptually:

```java
Calling Thread
      │
    start()
      │
      ▼
  New Thread
      │
      ▼
    run()
```

#### `t.run()`

Calling `run()` directly:

- Does **not** start a new thread.
- Executes `run()` like an ordinary method call.
- Runs on the thread that called it.
- Can be called multiple times because it is simply a method invocation.

Conceptually:

```java
Calling Thread
      │
     run()
      │
      ▼
  Same Thread
```

#### Example

```java
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println(
            "Executing on: " +
            Thread.currentThread().getName()
        );
    }
}

public class StartVsRunDemo {

    public static void main(String[] args) {

        MyThread t = new MyThread();
        t.setName("worker");

        t.run();

        System.out.println(
            "Main: " +
            Thread.currentThread().getName()
        );
    }
}
```

### Expected Output

```java
Executing on: main
Main: main
```

Although `t` is a `Thread` object, calling `run()` directly does not start it.

Now replace:

```java
t.run();
```

with:

```java
t.start();
```

### Possible Output

```java
Executing on: worker
Main: main
```

The order of the two lines is not guaranteed.

#### Quick Comparison

| Feature                        | `t.start()`                   | `t.run()`                |
| ------------------------------ | ----------------------------- | ------------------------ |
| Starts a new thread?           | Yes                           | No                       |
| Where does `run()` execute?    | New thread                    | Calling thread           |
| Concurrent execution possible? | Yes                           | No                       |
| Can be called multiple times?  | No                            | Yes                      |
| Second call                    | `IllegalThreadStateException` | Normal method call       |
| Purpose                        | Start thread execution        | Direct method invocation |

> **Remember:** `start()` starts the thread; `run()` defines the work performed by that thread.

---

### 2.4 Case: Thread Scheduler and Execution Order

Once multiple threads are started, their exact execution order is not guaranteed.

Consider:

```java
class MyThread extends Thread {

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println("Worker Thread");
        }
    }
}

public class SchedulerDemo {

    public static void main(String[] args) {

        MyThread t = new MyThread();
        t.setName("worker");

        t.start();

        for (int i = 1; i <= 5; i++) {
            System.out.println("Main Thread");
        }
    }
}
```

### Possible Output

```java
Main Thread
Main Thread
Worker Thread
Main Thread
Worker Thread
Worker Thread
Main Thread
Worker Thread
Main Thread
Worker Thread
```

Another execution can produce a different order.

For example:

```java
Worker Thread
Worker Thread
Main Thread
Main Thread
Main Thread
Worker Thread
Worker Thread
Main Thread
Worker Thread
Main Thread
```

The exact scheduling behavior is determined by the runtime environment and underlying operating system.

For application correctness, the important rule is:

> **Never rely on a particular execution order between concurrent threads unless you explicitly establish that ordering.**

For example, do not assume:

```java
Thread A will always execute first.
Thread B will always finish before Thread A.
start() means the new thread runs immediately.
```

### Important Scheduling Points

- **Execution order is not guaranteed.**
- A newly started thread does **not** necessarily execute immediately.
- The calling thread continues executing after `start()` unless some explicit coordination mechanism makes it wait.
- Thread priority may influence scheduling, but it is **not a correctness mechanism** and should not be relied upon for predictable ordering.
- Threads that are not runnable because they are blocked or waiting are not competing for CPU execution at that moment. The exact thread states and transitions are covered in **03. Thread Lifecycle & Control**.

> **Interview rule:** Never write concurrent code that depends on "Thread A will run before Thread B" unless the program explicitly establishes that ordering.

If a specific ordering is required, a coordination mechanism must establish it. Thread coordination is covered later.

> **Note:** Thread states, including `RUNNABLE`, `BLOCKED`, `WAITING`, and `TIMED_WAITING`, are covered in **03. Thread Lifecycle & Control**.

---

### 2.5 Case: `run()` Is Not Overridden

Consider:

```java
class MyThread extends Thread {
}

public class ThreadDemo {

    public static void main(String[] args) {

        MyThread t = new MyThread();
        t.setName("worker");

        t.start();
    }
}
```

`MyThread` does not override `run()`.

Therefore, it inherits `Thread`'s implementation of `run()`.

The thread can still be started, but there is no custom task defined by `MyThread`.

Conceptually:

```java
MyThread
   │
   │ inherits
   ▼
Thread.run()
   │
   ▼
No custom task
```

> **Starting a thread does not automatically give it application work to perform. The work must be defined by the `run()` implementation or by a task such as `Runnable`.**

---

### 2.6 Case: Overloading `run()`

Java allows `run()` to be overloaded.

```java
class MyThread extends Thread {

    @Override
    public void run() {
        System.out.println("run()");
    }

    public void run(int value) {
        System.out.println("run(int): " + value);
    }
}
```

When:

```java
t.start();
```

is called, the thread executes the no-argument `run()` method.

It does not automatically execute:

```java
run(int value)
```

The overloaded method must be invoked explicitly:

```java
t.run(10);
```

But that is simply a normal method call.

The important distinction is:

```java
start()
   ↓
run()
```

not:

```java
start()
   ↓
run(int)
```

> **Overloading `run()` does not change which `run()` method is used when the thread is started.**

---

### 2.7 Case: Overriding `start()`

`start()` can technically be overridden because it is an instance method of `Thread`.

For example:

```java
class MyThread extends Thread {

    @Override
    public void start() {
        System.out.println("start method");
    }

    @Override
    public void run() {
        System.out.println("run method");
    }
}

public class ThreadDemo {

    public static void main(String[] args) {

        MyThread t = new MyThread();

        t.start();

        System.out.println("main method");
    }
}
```

### Output

```java
start method
main method
```

Why is `run()` not executed?

Because the subclass's `start()` method overrides the inherited `Thread.start()` implementation. The overridden method behaves like a normal method and does not start the thread.

If `start()` is intentionally overridden, it must delegate to the superclass to actually start the thread:

```java
@Override
public void start() {

    System.out.println("Starting thread");

    super.start();
}
```

However:

> **Overriding `start()` is generally unnecessary and should be avoided unless there is a specific reason to customize thread startup.**

---

### 2.8 Case: Starting the Same Thread Twice

A particular `Thread` object can be started only once.

```java
MyThread t = new MyThread();

t.start();   // Valid
t.start();   // Invalid
```

The second call throws:

```java
java.lang.IllegalThreadStateException
```

A thread object cannot be restarted after it has already been started.

If another independent execution is required, create another `Thread` object:

```java
MyThread t1 = new MyThread();
MyThread t2 = new MyThread();

t1.start();
t2.start();
```

The detailed lifecycle of a thread is covered in:

> **03. Thread Lifecycle & Control**

---

## 3. Implementing `Runnable`

This approach separates the **task** from the **thread that executes it**.

Extending `Thread` combines the task definition with the thread object:

```java
Thread subclass
     │
     ├── represents the thread
     └── defines the task
```

Java also provides `Runnable`, which separates these responsibilities.

---

### 3.1 Why `Runnable` Exists

`Runnable` represents a **task to be executed**.

```java
public interface Runnable {
    void run();
}
```

A `Runnable` represents a task; implementing `Runnable` does not create a thread.

A new thread is created only when a `Thread` object is created for that task, and its execution begins when `start()` is called.

Instead:

```java
Runnable
   ↓
Defines the task

Thread
   ↓
Represents the thread that executes the task
```

This separation is useful because the task does not need to inherit from `Thread`.

It also avoids Java's single-class-inheritance limitation: a class that extends `Thread` cannot extend another class, whereas a class implementing `Runnable` can still extend another class.

**`Runnable` provides better separation and reusability.**

---

### 3.2 Basic Example

```java
class PrintTask implements Runnable {

    @Override
    public void run() {
        for (int i = 1; i <= 5; i++) {
            System.out.println(
                Thread.currentThread().getName() + " : " + i
            );
        }
    }
}

public class RunnableDemo {

    public static void main(String[] args) {

        Runnable task = new PrintTask();

        Thread t = new Thread(task, "worker");

        t.start();
    }
}
```

### Expected Output

```java
worker : 1
worker : 2
worker : 3
worker : 4
worker : 5
```

---

### 3.3 How `Runnable` Starts a New Thread

> **Implementing `Runnable` does not create a thread. It only defines the task.**

For example:

```java
class MyTask implements Runnable {

    @Override
    public void run() {
        System.out.println(
            Thread.currentThread().getName()
        );
    }
}
```

At this point:

```java
Runnable task = new MyTask();
```

**No new thread has been created.** You have only created a task object.

The `Thread` object is created when you do:

```java
Thread t = new Thread(task, "worker");
```

The thread's execution begins only when:

```java
t.start();
```

So the flow is:

```java
implements Runnable
        ↓
Defines the task
        ↓
No new thread yet
        ↓
new Thread(task)
        ↓
Thread object created
        ↓
t.start()
        ↓
New thread starts
        ↓
run() executes on that new thread
```

### What happens if you only call `task.run()`?

```java
Runnable task = new MyTask();

task.run();
```

Then the **calling thread** executes it.

For example, if `main` calls it:

```java
main thread
    │
    │ task.run()
    ▼
MyTask.run()
```

So there are two completely different situations:

| Code                       | New thread? | `run()` executes on    |
| -------------------------- | -----------:| ---------------------- |
| `task.run()`               | ❌           | Current/calling thread |
| `new Thread(task).start()` | ✅           | Newly started thread   |

> **A `Runnable` represents a task; implementing `Runnable` does not create a thread. A new thread is created only when a `Thread` object is created for that task, and execution begins when `start()` is called.**

### The Core Distinction

```java
Runnable
   ↓
What work should be performed?

Thread
   ↓
Which thread executes that work?

start()
   ↓
Begin execution on the new thread
```

This distinction becomes extremely important when we later move from manually creating threads to the **Executor Framework**.

---

### 3.4 How Does `Thread` Connect to `Runnable`?

Consider the example:

```java
Runnable task = new MyTask();

Thread t = new Thread(task);

t.start();
```

We know that `task` is a `Runnable` object and `t` is a `Thread` object.

But how does `Thread` know that it should execute `MyTask.run()`?

When the `Runnable` object is passed to the `Thread` constructor, the `Thread` keeps a reference to that object. This reference is commonly called the **target**.

So conceptually:

```java
Runnable task = new MyTask();

Thread t = new Thread(task);
             │
             │ target
             ▼
         MyTask object
```

The `Thread` therefore knows:

```java
"My target is this Runnable object."
```

When `t.start()` is called, the new thread eventually executes the `Thread`'s `run()` method.

Conceptually, the relationship is:

```java
t.start()
    ↓
New thread starts
    ↓
Thread.run()
    ↓
target Runnable exists?
    │
    ├── No
    │    ↓
    │  No Runnable task to execute
    │
    └── Yes
         ↓
    target.run()
         ↓
    MyTask.run()
```

So the connection is:

```java
Thread
   │
   │ has a target
   ▼
MyTask
   │
   └── run()
```

### Important Distinction

`MyTask.run()` does **not** override `Thread.run()`.

Instead, `Thread` **delegates** the task execution to the `Runnable` object supplied as its target.

Therefore:

```java
Runnable
   ↓
Defines the task

Thread
   ↓
Holds the Runnable as its target
   ↓
Starts the new thread
   ↓
Delegates to target.run()
```

> **The `Runnable` object is the target of the `Thread`, and the `Thread` delegates execution to that target's `run()` method.**

---

### 3.5 `Runnable` vs `Thread`

| Aspect                              | Extending `Thread`                             | Implementing `Runnable`                                                                           |
| ----------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Represents                          | Thread + task                                  | Task                                                                                              |
| Creates a new thread by itself?     | No                                             | No                                                                                                |
| Thread object                       | The subclass itself is a `Thread`              | A separate `Thread` object is required                                                            |
| Defines the task                    | Override `run()`                               | Implement `run()`                                                                                 |
| Starts execution                    | Call `start()` on the `Thread` subclass object | Pass the `Runnable` object to a `Thread` constructor, then call `start()` on that `Thread` object |
| Can the class extend another class? | No                                             | Yes                                                                                               |
| Separation of task and execution    | Lower                                          | Better                                                                                            |
| Reusability                         | More tightly coupled                           | Better separation                                                                                 |
| Typical choice for defining a task  | Less preferred                                 | Preferred                                                                                         |

### Recommended Design

Prefer separating:

```java
Runnable
   ↓
  Task
```

from:

```java
Thread
   ↓
Thread that executes the task
```

This is not because extending `Thread` is invalid. It is because separating **what to execute** from **which thread executes it** gives the application more flexibility.

That distinction becomes even more important with executors, where application code submits tasks without directly managing individual threads.

---

### 3.6 Common `Runnable` Cases

Consider:

```java
Runnable r = new PrintTask();

Thread t1 = new Thread();
Thread t2 = new Thread(r);
```

These two `Thread` objects are configured differently.

#### Case 1 — `t1.start()`

```java
t1.start();
```

A new thread is started.

However, no custom `Runnable` task is associated with `t1`, so there is no custom task to execute.

#### Case 2 — `t1.run()`

```java
t1.run();
```

No new thread is created.

`run()` executes as a normal method call on the current thread.

#### Case 3 — `t2.start()`

```java
t2.start();
```

A new thread is started and executes the associated `Runnable` task.

Conceptually:

```java
t2.start()
    ↓
New thread
    ↓
r.run()
```

#### Case 4 — `t2.run()`

```java
t2.run();
```

No new thread is created.

The associated `Runnable` task executes on the current thread.

#### Case 5 — `r.start()`

```java
r.start();
```

This does not compile because `Runnable` does not define a `start()` method.

`Runnable` represents the task, not the thread.

#### Case 6 — `r.run()`

```java
'r.run();
```

This is a normal method call.

No new thread is created.

### Quick Summary

| Code         | New Thread?        | Where does `run()` execute? |
| ------------ | ------------------:| --------------------------- |
| `t1.start()` | Yes                | New thread                  |
| `t1.run()`   | No                 | Calling thread              |
| `t2.start()` | Yes                | New thread                  |
| `t2.run()`   | No                 | Calling thread              |
| `r.start()`  | Compile-time error | —                           |
| `r.run()`    | No                 | Calling thread              |

These cases reinforce the fundamental rule:

> **Only starting a `Thread` with `start()` creates the new execution path. Calling `run()` directly is simply a method invocation.**

---

## 4. Thread Constructors

The `Thread` class provides constructors for different thread-creation scenarios.

Some commonly relevant constructors are:

| Constructor                          | Purpose                                                |
| ------------------------------------ | ------------------------------------------------------ |
| `Thread()`                           | Creates a `Thread` object with no explicit task        |
| `Thread(Runnable task)`              | Creates a `Thread` object associated with a task       |
| `Thread(String name)`                | Creates a named `Thread` object                        |
| `Thread(Runnable task, String name)` | Creates a named `Thread` object associated with a task |

The following form is especially useful:

```java
Runnable task = new PrintTask();

Thread t = new Thread(task, "worker");

t.start();
```

It makes the two responsibilities explicit:

```java
Runnable
   ↓
Task

Thread
   ↓
Thread that executes the task
```

> **`new Thread(...)` creates the `Thread` object; `start()` begins its execution.**

---

## 5. Thread Naming

Every thread in Java has a **name**.

A thread can have:

- An automatically assigned name when no name is explicitly provided
- A name explicitly assigned by the programmer

A thread can be named when it is created:

```java
Thread t = new Thread(task, "worker");
```

or renamed later:

```java
t.setName("worker");
```

The currently executing thread can be obtained using:

```java
Thread.currentThread();
```

For example:

```java
class MyThread extends Thread {
}

public class ThreadDemo {

    public static void main(String[] args) {

        System.out.println(
            Thread.currentThread().getName()
        ); // main

        MyThread t = new MyThread();

        System.out.println(
            t.getName()
        ); // Thread-0

        Thread.currentThread().setName("My Thread");

        System.out.println(
            Thread.currentThread().getName()
        ); // My Thread
    }
}
```

### Expected Output

```java
main
Thread-0
My Thread
```

Here the purpose is simply to demonstrate:

```java
getName()
    ↓
Read thread name

setName()
    ↓
Change thread name
```

The variable name `t` has no relationship with the thread's name.

Likewise, `"Thread-0"` is not derived from the class name `MyThread`; it is an automatically assigned thread name.

### Why Thread Naming Matters

Meaningful thread names are useful for:

- Debugging
- Reading application logs
- Diagnosing concurrent execution
- Reading thread dumps
- Production observability

> If no explicit name is supplied, Java assigns a default name. Application logic should not depend on the exact generated name.

---

## 6. Modern Java Note

The traditional `Thread` and `Runnable` APIs are important because they establish the fundamental Java thread model.

Modern Java also provides higher-level mechanisms such as **executors** and **thread builders** for creating and managing threads.

These are intentionally not explored in detail here because they represent higher-level execution models and are covered in their dedicated chapters.

- **Executor Framework & Thread Pools** → task execution and thread management
- **Modern Java Concurrency** → thread builders, virtual threads, and modern concurrency features

The conceptual progression is:

```java
Manual Thread
     ↓
Runnable Task
     ↓
Executor
     ↓
Managed Thread Execution
     ↓
Modern Concurrency Models
```

The important point for this chapter is simply:

> **Java provides low-level thread creation APIs, but real applications often move toward higher-level task-execution mechanisms as concurrency requirements grow.**

---

## 7. Unified Mental Model

The entire chapter can be reduced to this relationship:

```java
Task
  │
  │ can be represented by
  ▼
Runnable
  │
  │ passed to
  ▼
Thread
  │
  │ start()
  ▼
New execution path
  │
  ▼
run()
  │
  ▼
Task executes
```

The two traditional approaches can therefore be understood as:

### Extending `Thread`

```java
Thread subclass
     │
     └── run() defines the work
              │
            start()
              │
              ▼
        New thread executes it
```

### Implementing `Runnable`

```java
Runnable
     │
     └── defines the task
              │
              ▼
         Thread(task)
              │
            start()
              │
              ▼
        New thread executes it
```

The most important distinction is:

```java
start()
→ starts the thread

run()
→ defines the work performed by the thread
```

And:

```java
Runnable
→ Task

Thread
→ Thread that executes the task
```

This separation is the conceptual foundation for the Executor Framework and higher-level Java concurrency.

---

## 8. Key Takeaways

- Java provides traditional thread creation through `Thread` and `Runnable`.
- Extending `Thread` allows the subclass to define its work by overriding `run()`.
- Calling `start()` starts a new thread of execution.
- The new thread then executes the `run()` method.
- Calling `run()` directly does **not** start a new thread.
- `start()` and `run()` therefore have fundamentally different roles.
- A particular `Thread` object can be started only once.
- Starting the same `Thread` object twice throws `IllegalThreadStateException`.
- Overloading `run()` does not change which `run()` method is executed when the thread is started.
- Overriding `start()` can prevent the thread from actually starting unless `super.start()` is invoked.
- `Runnable` represents a task; it does not represent or create a thread by itself.
- A `Thread` can hold a `Runnable` as its target and delegate task execution to the target's `run()` method.
- `new Thread(task)` creates the `Thread` object; `start()` begins its execution.
- Calling `Runnable.run()` directly is just a normal method invocation on the calling thread.
- Separating the task from the thread that executes it makes `Runnable` more flexible and prepares the way for executors.
- Thread names are useful for debugging and production observability.
- Thread scheduling does not guarantee a particular execution order.
- Modern Java provides higher-level mechanisms such as executors and thread builders; those are covered in their dedicated chapters.
- Thread lifecycle states and control mechanisms are intentionally deferred to **03. Thread Lifecycle & Control**.

## The One Rule to Remember

```java
start() → starts the thread
run()   → defines the work

Runnable = Task
Thread   = Thread that executes the task
```
