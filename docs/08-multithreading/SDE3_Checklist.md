# ✅ Multithreading & Concurrency — SDE-3 Checklist

**Purpose:** defines exactly what you must be able to do for a senior (SDE-3) loop. Chapters are written *from* this list, so nothing is written without a purpose.

**How to use:** tick an item only when you can do it **out loud, without notes, in about 2 minutes** (explain), or **on a blank editor** (code), or **from a thread dump / log** (diagnose).

**Priority:** **P0** = asked in most senior loops · **P1** = frequently asked · **P2** = good to know.

**Chapter column:** the planned chapter in [`concepts/`](concepts/). ✍️ = already written, 🚧 = empty placeholder file.

---

## A. Thread basics and lifecycle — P1 · Ch 01–03

- [ ] Thread states and transitions; `BLOCKED` vs `WAITING` vs `TIMED_WAITING`; why `RUNNABLE` also covers "ready" and "running" *(02 ✍️ / 03 🚧)*
- [ ] `start()` vs `run()`; why `Runnable`/`Callable` over extending `Thread` *(02 ✍️)*
- [ ] `sleep` vs `wait` vs `yield` vs `join` — which release the monitor, which throw `InterruptedException` *(03 🚧)*
- [ ] Interruption is **cooperative**: flag semantics, when it is cleared, why you **restore** the flag after catching `InterruptedException` *(03 🚧)*
- [ ] Daemon threads and when the JVM exits *(03 🚧)*

## B. Shared state and the Java Memory Model — P0 · Ch 04–05

- [ ] Show a concrete bug for each of **atomicity, visibility, ordering** *(01 ✍️ intro / 04–05 🚧)*
- [ ] List the **happens-before** rules (program order, monitor, `volatile`, `start`/`join`, final fields, transitivity) and apply them to a snippet *(05 🚧)*
- [ ] What `volatile` guarantees and what it does **not** (why `volatile int count; count++` is broken) *(05 🚧)*
- [ ] Double-checked locking: why it needs `volatile`; safe publication; `final` field semantics *(05 🚧)*
- [ ] Why reordering happens (compiler, CPU, caches) at a conceptual level *(05 🚧)*
- [ ] CAS, the ABA problem, `AtomicInteger` vs `LongAdder` (contention, cell striping), `VarHandle` awareness *(05 / 09 🚧)*
- [ ] Making state safe without locks: immutability, thread confinement, stateless design *(04 🚧)*
- [ ] `ThreadLocal` and its leak in thread pools *(12 🚧)*

## C. Locks and synchronization — P0 · Ch 06–07

- [ ] `synchronized`: what exactly is locked (object vs class), reentrancy, scope of a block vs a method *(06 🚧)*
- [ ] `wait`/`notify` protocol: must hold the monitor, **always loop on the condition**, spurious wakeups, `notify` vs `notifyAll` *(07 🚧)*
- [ ] `ReentrantLock` vs `synchronized`: `tryLock`, `lockInterruptibly`, fairness, `Condition` *(06 🚧)*
- [ ] `ReadWriteLock` and `StampedLock` (optimistic read; **not reentrant**) — when each helps *(06 🚧)*
- [ ] Lock granularity, lock striping, contention; lock-free vs lock-based trade-offs *(06 🚧)*

## D. Concurrency problems — P0 · Ch 08

- [ ] Race condition vs data race *(08 🚧)*
- [ ] Deadlock: four necessary conditions, prevention by **lock ordering**, `tryLock` with timeout *(08 🚧)*
- [ ] Livelock, starvation, priority inversion — one example each *(08 🚧)*
- [ ] Detect a deadlock from a **thread dump** (`jstack`, `jcmd Thread.print`, `ThreadMXBean`) *(08 🚧)*

## E. Utilities and concurrent data structures — P0/P1 · Ch 09

- [ ] `CountDownLatch` vs `CyclicBarrier` vs `Semaphore` vs `Phaser` — reuse and typical use of each *(09 🚧)*
- [ ] `BlockingQueue` family (`Array`, `Linked`, `Priority`, `Synchronous`, `Delay`) and backpressure *(09 🚧)*
- [ ] `ConcurrentHashMap` guarantees and atomic `compute`/`merge`; `CopyOnWriteArrayList` trade-off *(09 🚧; internals in [Collections checklist](../06-collections/SDE3_Checklist.md))*

## F. Executors and asynchronous programming — P0 · Ch 10–11

- [ ] `ThreadPoolExecutor` parameters and the **real task order: core → queue → max → reject** *(10 🚧)*
- [ ] Pitfalls: unbounded queues, `Executors.newFixedThreadPool`/`newCachedThreadPool`, rejection policies *(10 🚧)*
- [ ] Pool sizing: CPU-bound vs I/O-bound reasoning (`N+1`, `N × (1 + wait/compute)`) *(10 🚧)*
- [ ] `shutdown` vs `shutdownNow` vs `awaitTermination`; exceptions in `submit` vs `execute` *(10 🚧)*
- [ ] `ForkJoinPool`, work stealing, the common pool and why parallel streams can starve it *(10 🚧)*
- [ ] `CompletableFuture`: `thenApply` vs `thenCompose` vs `thenCombine`, `allOf`/`anyOf`, error handling (`handle`, `exceptionally`), which executor runs callbacks, timeouts (`orTimeout`) *(11 🚧)*

## G. Modern concurrency — P1 (P0 for modern-Java remote teams) · Ch 12–13

- [ ] **Virtual threads** (JDK 21): what they are, why they help I/O-bound work, **pinning** (`synchronized`, native calls), why not to pool them, `ThreadLocal` caveats *(13 🚧)*
- [ ] Structured concurrency and scoped values — purpose and **current status** *(13 🚧 — verify against the current JDK before writing)*
- [ ] Virtual threads vs reactive vs thread pools — when you would pick each *(13 🚧)*
- [ ] Context propagation across threads (MDC, security context, tracing) *(12 🚧)*

## H. Must be able to **code** from scratch — P0 · Ch 08 / 15 (problems)

- [ ] Thread-safe singleton (and why it is correct)
- [ ] **Bounded blocking queue** with `Lock`/`Condition`, then with `wait`/`notify`
- [ ] Producer–consumer three ways: `wait`/`notify`, `BlockingQueue`, `Lock`/`Condition`
- [ ] Alternate printing (odd/even, A-B-C ping-pong) with two or three threads
- [ ] **Thread-safe LRU cache**
- [ ] **Rate limiter** (token bucket and sliding window), thread-safe
- [ ] A **simple custom thread pool**
- [ ] A deadlock, then its fix
- [ ] A concurrent counter with `LongAdder` and a justification
- [ ] A small async pipeline with `CompletableFuture`, timeouts and error handling
- [ ] Dining philosophers; a concurrent web-crawler skeleton

## I. Must be able to **diagnose** — P0 · Ch 08 / 10

- [ ] Read a thread dump: states, "waiting to lock", "locked", which thread blocks which
- [ ] High CPU: find the hot thread (`top -H` → thread id in hex → `jstack`)
- [ ] Thread-pool starvation / thread-starvation deadlock (tasks waiting on tasks in the same pool)
- [ ] Thread leaks and unbounded queues showing up as memory growth

## J. Trade-off questions you must answer crisply — P0 · Ch 15

- `synchronized` vs `ReentrantLock` vs `volatile` vs atomics — which, and why
- Fixed vs cached vs virtual-thread executor
- Queue choice for a worker pool (bounded vs unbounded, backpressure)
- `CompletableFuture` vs virtual threads vs reactive streams
- Optimistic (CAS, `StampedLock`) vs pessimistic locking

---

## Calibration for target companies *(my general judgement — verify with recent interview reports)*

- **Google / Meta:** language-agnostic coding rounds dominate. Concurrency shows up as "**implement a thread-safe X**" (sections **H**, **B**, **C**, **D**) and in system-design reasoning. Deep JMM trivia and `ThreadPoolExecutor` internals are less likely than correct reasoning about races and deadlocks. Weight **H** highest.
- **US remote product companies with Java stacks:** expect Java-depth rounds — pools, `CompletableFuture`, virtual threads, and **diagnosing** problems (**F, G, I**). Weight these highest.

## Gaps against what exists today
Written: 01 (fundamentals), 02 (creation). **Net-new (no old material to restructure): 04, 05, 09, 11, 12, 13, and most of 10.** Partly seeded from old notes: 03, 06, 07, 08 (see `old/`).
