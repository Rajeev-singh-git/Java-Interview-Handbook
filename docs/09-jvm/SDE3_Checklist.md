# ✅ JVM Internals — SDE-3 Checklist

**Purpose:** defines what a senior (SDE-3) candidate must be able to do on the JVM. The JVM chapters are written *from* this list.

**How to use:** tick an item only when you can **explain it out loud in about 2 minutes without notes**, or **diagnose it from a log / dump**.

**Priority:** **P0** = asked in most senior loops · **P1** = frequently asked · **P2** = good to know.

**Status:** this topic has no chapters yet (⏳ planned). Nothing here is written.

> **Version awareness:** answers differ across JDK 8 / 11 / 17 / 21. For each item, know the *version-specific* detail (for example default GC, Metaspace vs PermGen, generational ZGC). Verify exact versions against current JDK documentation when writing chapters.

---

## A. Runtime memory areas — P0

- [ ] Heap (young: eden + survivors; old), **Metaspace** (replaced PermGen in Java 8), thread stacks, PC register, native stacks, **code cache**, **direct memory**
- [ ] Where objects, static fields, the string pool and class metadata live
- [ ] Stack frames: locals, operand stack; what `StackOverflowError` means
- [ ] Object layout at a conceptual level: header, alignment, compressed oops and the heap-size threshold
- [ ] **JVM memory areas vs the Java Memory Model** — they are different things (cross-link to [Multithreading Ch 05](../08-multithreading/concepts/05_Atomicity_and_Java_Memory_Model.md))

## B. Class loading — P1

- [ ] Loading → linking (verify, prepare, resolve) → initialization
- [ ] Class-loader hierarchy and **parent delegation**; how and why it is broken (containers, plugins)
- [ ] `ClassNotFoundException` vs `NoClassDefFoundError`
- [ ] Static initialization order and class-init deadlocks
- [ ] Class-loader leaks and Metaspace growth; class unloading conditions
- [ ] Modules (JPMS) at awareness level

## C. Garbage collection — P0

- [ ] Reachability, GC roots; **reference types**: strong, soft, weak, phantom — a use case for each
- [ ] Generational hypothesis; mark-sweep, mark-compact, copying; **stop-the-world** and **safepoints**
- [ ] **G1**: regions, young/mixed collections, pause-time goal, humongous objects
- [ ] **ZGC** (concurrent, load barriers; generational mode in newer JDKs) and Shenandoah at awareness level
- [ ] Parallel / Serial / Epsilon — when each is appropriate
- [ ] Choosing a collector: **latency vs throughput vs footprint**
- [ ] Read a GC log (`-Xlog:gc*`): allocation rate, promotion, premature promotion, to-space exhaustion, causes of a full GC
- [ ] Finalization is deprecated: why; `Cleaner` and try-with-resources as replacements
- [ ] Key flags: `-Xms/-Xmx`, `-XX:MaxGCPauseMillis`, `-XX:MaxMetaspaceSize`, `-XX:MaxRAMPercentage`

## D. JIT and performance — P1

- [ ] Interpreter → **C1 → C2** tiered compilation; hot-spot detection
- [ ] Inlining, **escape analysis** (scalar replacement), loop optimizations, **deoptimization**
- [ ] Warm-up effects, and why naive microbenchmarks lie; **JMH** basics
- [ ] AOT, GraalVM native image, CRaC / CDS at awareness level (startup vs peak performance)

## E. Troubleshooting — P0

- [ ] The OOM family: heap space, **Metaspace**, GC overhead limit, **unable to create native thread**, direct buffer memory — cause and first action for each
- [ ] Take and analyze a **heap dump** (dominator tree, leak suspects, retained size)
- [ ] The usual leak sources: static collections, listeners, `ThreadLocal` in pools, class loaders, unclosed resources
- [ ] Tools and what each answers: `jps`, `jcmd`, `jstat`, `jmap`, `jstack`, `jinfo`, **JFR**, a sampling profiler (async-profiler), VisualVM
- [ ] **Containers:** how the JVM sees cgroup limits; OOM-killed vs Java `OutOfMemoryError`
- [ ] High CPU, rising memory and long-pause playbooks (below)

## F. Tuning heuristics — P1

- [ ] Sizing the heap and young generation; why more heap is not always better
- [ ] Reducing allocation rate; object pooling and when it backfires
- [ ] Interpreting GC-pause trends vs service latency (p99)

## G. Scenarios you must be able to reason through — P0

- "Latency spikes every few minutes" → GC pauses? safepoints? JIT deopt? lock contention?
- "Memory grows until OOM over days" → leak vs fragmentation vs unbounded cache
- "OOM only in Kubernetes" → container limits, direct memory, native memory
- "Slow right after deploy" → warm-up, class loading, JIT
- "p99 got worse after switching collector" → pause vs throughput trade-off

## H. Hands-on you must have done at least once — P0

- [ ] Trigger and capture each OOM type with a small program
- [ ] Print GC logs and interpret a young and a mixed collection
- [ ] Take a heap dump of a leaking program and find the leak
- [ ] Write a tiny custom class loader
- [ ] Demonstrate soft/weak references and `WeakHashMap`
- [ ] Write one JMH benchmark and explain its result

---

## Calibration for target companies *(my general judgement — verify with recent interview reports)*

- **Google / Meta:** Java-specific JVM questions are unlikely in coding rounds. JVM knowledge matters most as **systems reasoning** (memory, latency, GC pauses) inside design discussions and for demonstrating senior depth. Prioritize **A, C, G**.
- **US remote product companies with Java stacks:** commonly ask GC choice, tuning and **production debugging**. Prioritize **C, E, G, H**.

## Planned chapter split *(for review — proposed, not written)*
1. Memory areas and object model · 2. Class loading · 3. Garbage collection fundamentals · 4. Collectors (G1, ZGC) and GC logs · 5. JIT and performance · 6. Troubleshooting playbook · 7. Interview questions with answers
