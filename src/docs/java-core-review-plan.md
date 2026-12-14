# Java core interview review plan

Dec 13, 2026 · @Ruben Stoll

This is a 14-day plan at about 2 hours a day, aimed at a mid-level Java role. Each day: 50 minutes of reading, 40 of coding, 30 of answering questions aloud without notes.

Use Java 21 or 25 (both long-term support releases) and know what changed since Java 8. If you have only one week, do days 2–5, 7–10 and 14.

## Schedule

| Day | Topic | Focus | Practice |
| --- | --- | --- | --- |
| 1 | Language basics | Primitives and wrappers, pass-by-value, `static`, `final`, initialization order | Predict-the-output snippets |
| 2 | OOP | Polymorphism, overloading vs overriding, interface vs abstract class, composition | Design a parking lot |
| 3 | Object contracts and strings | `equals`/`hashCode`, immutability, string pool, `StringBuilder` | Write an immutable class |
| 4 | Collections: List and Map | `ArrayList` vs `LinkedList`, `HashMap` internals, `TreeMap`, `LinkedHashMap` | LRU cache |
| 5 | Collections: the rest | Sets, queues, `PriorityQueue`, fail-fast iterators, `Comparable` vs `Comparator` | Top K frequent words |
| 6 | Generics and exceptions | Type erasure, wildcards, checked vs unchecked, try-with-resources | Generic bounded stack |
| 7 | Concurrency 1 | Thread lifecycle, `synchronized`, `volatile`, happens-before, deadlock | Producer and consumer |
| 8 | Concurrency 2 | Executors, `CompletableFuture`, locks, atomics, `ConcurrentHashMap` | Parallel calls with timeout |
| 9 | JVM memory and GC | Heap, stack, metaspace, class loading, G1 and ZGC, memory leaks | Read a heap dump and GC log |
| 10 | Java 8 | Lambdas, functional interfaces, streams, `Optional`, `java.time` | 10 stream exercises |
| 11 | Java 9–25 | `var`, records, sealed types, pattern matching, virtual threads | Refactor old code with records and `switch` |
| 12 | Design | SOLID, singleton, factory, builder, strategy, observer | Thread-safe singleton, 3 ways |
| 13 | I/O and weak spots | NIO basics, serialization, reflection, annotations; redo missed questions | Timed coding, 2 problems |
| 14 | Mock interview | 60-minute mock, then fix gaps | Explain 3 past projects |

## Must-answer questions

You are ready when you can answer each in under two minutes, with an example.

| Question | Points to hit |
| --- | --- |
| How does `HashMap` work? | Hash to bucket index; collisions chain; a chain becomes a tree at 8 entries if the table has at least 64 slots; resize at load factor 0.75 |
| Why override `hashCode` with `equals`? | Equal objects must have equal hashes, or hash collections lose them |
| Why is `String` immutable? | String pool, safe sharing across threads, cached hash, security |
| `volatile` vs `synchronized`? | Visibility and ordering only, vs mutual exclusion plus visibility; `count++` is not atomic with `volatile` |
| How does `ConcurrentHashMap` stay thread-safe? | CAS for empty bins, per-bin locking, mostly lock-free reads, no null keys or values |
| How do you size a thread pool? | CPU-bound: about core count; I/O-bound: depends on wait-to-compute ratio; bound the queue |
| When do virtual threads help? | Many blocking I/O tasks; not CPU-bound work; do not pool them |
| How does garbage collection decide what to free? | Reachability from GC roots; generational collection; G1 is the usual default |
| What is type erasure? | Generic types are removed at runtime; no `new T()` or `instanceof List<String>` |
| `map` vs `flatMap`? | One-to-one transform vs flattening nested streams or `Optional`s |
| Checked vs unchecked exceptions? | Compiler-enforced recovery cases vs programming errors |

## Coding exercises to finish

Write these from a blank file, then explain the thread safety and complexity of each.

- [ ] LRU cache, first with `LinkedHashMap`, then with a map and a linked list
- [ ] Bounded blocking queue using `wait`/`notifyAll`, then `ReentrantLock`
- [ ] Print odd and even numbers alternately with two threads
- [ ] Thread-safe singleton: enum, holder class, double-checked locking
- [ ] Immutable class with a mutable field, such as a list
- [ ] Group and count words with streams
- [ ] Cause a deadlock, find it with `jstack`, then fix it

## Before the interview

- [ ] Redo every question you missed
- [ ] Prepare 3 project stories: the problem, your decision, the result with a number
- [ ] Prepare one story about a production bug, such as a leak, deadlock or slow query
- [ ] Check the job ad for Spring, SQL or microservices, which this core Java plan does not cover
- [ ] Prepare 2 or 3 questions for the interviewer
