# ✅ Collections — SDE-3 Checklist

**Purpose:** defines what a senior (SDE-3) candidate must know about Java collections — mainly **internals, trade-offs and implementing them**. The collections chapters are rewritten *from* this list.

**How to use:** tick an item only when you can **explain it out loud in about 2 minutes without notes**, or **write it on a blank editor**.

**Priority:** **P0** = asked in most senior loops · **P1** = frequently asked · **P2** = good to know.

**Where today's notes stand:** [`concepts/`](concepts/) covers APIs, constructors and comparisons well, but **internals are thin** (for example, treeification is not covered at all). Those are the P0 items below.

---

## A. HashMap internals — P0

- [ ] Bucket array, node, `hash()` **spreading** (`h ^ (h >>> 16)`), index = `(n - 1) & hash`, why capacity is a power of two
- [ ] Load factor 0.75, **resize** (doubling, how entries split between the two halves), cost of resize
- [ ] **Treeification:** when a bucket becomes a red-black tree (length threshold **and** minimum table size), when it reverts, why it exists
- [ ] `equals`/`hashCode` contract; why **mutable keys** break lookups
- [ ] Null key and null values; `put` semantics, `putIfAbsent`, `compute`, `merge`
- [ ] **Not thread-safe:** what actually goes wrong (lost updates; the historical resize-loop bug in old JDKs)
- [ ] Fail-fast iteration via `modCount`
- [ ] Sizing a map up front to avoid resize spikes
- [ ] Degenerate `hashCode` and **hash-flooding**: complexity impact

## B. Ordered and special maps — P1

- [ ] `LinkedHashMap`: insertion vs **access order**; build an **LRU** with `removeEldestEntry`
- [ ] `TreeMap`: red-black tree, `O(log n)`, `floor`/`ceiling`/`subMap`, why the comparator must be consistent with `equals`
- [ ] `EnumMap`/`EnumSet` (bit-vector speed), `IdentityHashMap`, `WeakHashMap` (use case and pitfall)

## C. Concurrent collections — P0

- [ ] `ConcurrentHashMap` **Java 7 (segments) vs Java 8+ (CAS plus per-bin `synchronized`)**
- [ ] Why **no null keys or values**; atomic `compute`/`merge`; **weakly consistent** iterators
- [ ] How `size()` is computed without a global lock; cooperative resize at a conceptual level
- [ ] `ConcurrentHashMap` vs `synchronizedMap` vs `Hashtable`
- [ ] `ConcurrentSkipListMap` (ordered, lock-free reads), `ConcurrentLinkedQueue`
- [ ] `CopyOnWriteArrayList`: snapshot iterators, write cost, when it is the right choice
- [ ] Blocking queues overview (details in [Multithreading Ch 09](../08-multithreading/concepts/09_Java_Concurrency_Utilities.md))

## D. Lists, queues, deques — P1

- [ ] `ArrayList`: growth policy, amortized `O(1)` add, cost of `remove`, `subList` views, `Arrays.asList` is fixed-size
- [ ] `LinkedList` in practice: why it is rarely the best choice (cache locality, node overhead)
- [ ] **`ArrayDeque`**: circular array, why it beats `Stack` and `LinkedList` for stack/queue use, no nulls
- [ ] **`PriorityQueue`**: binary heap, sift-up/down, `O(n)` heapify, iteration is **not** sorted, not thread-safe (`PriorityBlockingQueue`)
- [ ] Legacy: `Vector`, `Stack`, `Hashtable` — why avoid

## E. Iteration, ordering and contracts — P0

- [ ] **Fail-fast vs weakly consistent** iterators; causes of `ConcurrentModificationException` and the correct fixes
- [ ] `Comparable` vs `Comparator`; comparator pitfalls (overflow in subtraction, inconsistency with `equals` in `TreeSet`/`TreeMap`)
- [ ] Immutable collections: `List.of`/`Map.of` vs `Collections.unmodifiableX` vs copying; defensive copies
- [ ] `HashSet` is a `HashMap` underneath; consequences for key mutation

## F. Complexity and choosing — P0

- [ ] Big-O for common operations across `ArrayList`, `LinkedList`, `ArrayDeque`, `HashMap`, `TreeMap`, `PriorityQueue`, `HashSet`
- [ ] Memory overhead: node objects, **boxed** `Integer`/`Long` in collections; when primitive-specialized libraries make sense
- [ ] Pick the right structure for a described workload and justify it in one sentence

## G. Must be able to **code** from scratch — P0

- [ ] **HashMap** with chaining and resize
- [ ] **LRU cache** — with `LinkedHashMap`, and manually with a doubly linked list + `HashMap`
- [ ] **LFU cache**
- [ ] **Thread-safe LRU cache** (see [Multithreading checklist](../08-multithreading/SDE3_Checklist.md))
- [ ] Dynamic array; a binary min-heap; a ring buffer
- [ ] Your own `Iterator`
- [ ] Heap patterns: top-K, merge K sorted lists, running median
- [ ] `TreeMap` navigation methods for interval / scheduling problems
- [ ] Multi-key sorting with a correct `Comparator`

## H. Must be able to **diagnose** — P1

- [ ] A latency spike caused by a large map resizing under load
- [ ] A slow lookup caused by a bad `hashCode`
- [ ] A memory blow-up from boxed keys, or from an unbounded cache
- [ ] A production `ConcurrentModificationException`

## I. Trade-off questions you must answer crisply — P0

- `HashMap` vs `LinkedHashMap` vs `TreeMap`
- `ConcurrentHashMap` vs `synchronizedMap`
- `ArrayList` vs `LinkedList` vs `ArrayDeque`
- Why `ArrayDeque` instead of `Stack`
- Why `ConcurrentHashMap` forbids nulls

---

## Calibration for target companies *(my general judgement — verify with recent interview reports)*

- **Google / Meta:** collections appear as **data-structure design** inside coding rounds (LRU/LFU, heap patterns, `TreeMap` navigation) and as "how does a hash map work" follow-ups. Weight **A, F, G** highest.
- **US remote product companies with Java stacks:** also ask **internals and concurrency** (`HashMap` resize, `ConcurrentHashMap`, fail-fast behaviour) and trade-offs. Weight **A, C, E, I** highest.

## Gaps against what exists today
Existing notes cover constructors, methods and comparisons. **Missing or thin:** treeification and resize details (A), `ConcurrentHashMap` internals (C), `ArrayDeque` (D), complexity table (F), the "code from scratch" set (G).
