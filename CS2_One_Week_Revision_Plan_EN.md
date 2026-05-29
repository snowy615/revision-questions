# 🎓 Oxford CS2: Imperative Programming (IP) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS2 (Imperative Programming) past papers from 2010 to 2024**. In the Oxford大一 Prelims, IP is taught in **Scala**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Procedural Basics & Loop Invariants** | Scala variables, **Loop Invariants** and **Loop Variants** for termination proofs | 2022 Q1, 2021 Q1, 2019 Q1, 2017 Q1 |
| **Day 2** | **Sorting Algorithms & Dual-Pivot Quicksort** | Dual-pivot partition details, fast power, recurrence complexity trees, induction | 2022 Q2, 2021 Q5, 2018 Q1, 2016 Q5 |
| **Day 3** | **ADT Specifications & Verification** | Abstract vs concrete states, **Type Invariant (I)**, **Abstraction Function (AF)** specs, list stack/queue | 2022 Q3, 2021 Q6, 2019 Q5, 2017 Q5 |
| **Day 4** | **Tree Structures & Lazy Cursor Traversals** | AVL tree rotations, **Stack-based Lazy Cursor traversals (DFS/BFS)** for $O(h)$ space bounds | 2022 Q5, 2022 Q6, 2021 Q7, 2019 Q6, 2016 Q7 |
| **Day 5** | **Shared-Memory Concurrency & Locks** | Threads, race conditions, `synchronized` monitor blocks, **fine-grained locking & deadlocks** | 2022 Q7, 2021 Q8, 2019 Q7, 2018 Q7 |
| **Day 6** | **Message Passing & Concurrent Queues** | **SyncChannel** vs **AsyncChannel**, producer-consumer, wait/notifyAll, Bounded Queue | 2022 Q8, 2021 Q8, 2019 Q8, 2018 Q8, 2016 Q8 |
| **Day 7** | **OO Designs & Comprehensive Sprint** | Traits and companion objects, pattern matching, CPU state step simulation, exam review | 2022 Q4, 2021 Q2, 2020 Q1, 2018 Q3 |

---

## 📅 Detailed Daily Guide

### Day 1: Procedural Basics & Loop Invariants

#### 📝 Core Knowledge
1. **Loop Invariants**:
   - A mathematical assertion that must hold:
     1. **Initialization**: True before entering the loop.
     2. **Maintenance**: If true before a loop iteration, it remains true after the iteration.
     3. **Termination**: Upon loop termination, the invariant + termination condition implies the postcondition.
2. **Loop Variants**:
   - An integer expression that is:
     1. Strictly bounded from below (usually $\geq 0$).
     2. Strictly decreasing in each loop iteration.
     - Used to prove loop **termination**.

#### 🧬 Exam DNA Mapping
* **[2022 Q1](file:///g:/牛津大一课程/每日一题/CS2/CS2_2022_Q1.pdf)**: Narcissistic numbers, fast power $x^n$, and counting digits. Provide loop invariants and variants for each `while` loop.
* **[2021 Q1](file:///g:/牛津大一课程/每日一题/CS2/CS2_2021_Q1.pdf)**: Integer Square Root calculation. Design a $\Theta(\log n)$ binary search and write the strict invariants.

#### ⚠️ Pitfalls & High-Score Tips
> [!IMPORTANT]
> - When writing **Loop Invariants**, **always explicitly state constraints on all variables**. For example: do not just write `result * base^exp = x^n`, you **must** also include `exp >= 0`. Omitting variable bounds is a major pitfall in Oxford grading rubrics!

---

### Day 2: Sorting Algorithms & Dual-Pivot Quicksort

#### 📝 Core Knowledge
1. **Dual-Pivot Quicksort Partitioning**:
   - Select left and right elements as pivot $x$ and $y$, ensuring $x \leq y$.
   - Maintain 3 pointers (e.g. $i, j, k$) scanning the array to partition it into: elements $< x$, elements in $[x, y]$, and elements $> y$.
2. **Sorting Recurrences**:
   - Balanced 3-way partition: $T(n) = 3T(n/3) + O(n) \implies O(n \log n)$.
   - Worst case (already sorted array): $T(n) = T(n-1) + O(n) \implies O(n^2)$.

#### 🧬 Exam DNA Mapping
* **[2022 Q2](file:///g:/牛津大一课程/每日一题/CS2/CS2_2022_Q2.pdf)**: Implement `swap`, `partitionDual`, and `sortDual`. Write the mathematical induction proof of correctness, and analyze recurrence equations.

---

### Day 3: ADT Specifications & Verification

#### 📝 Core Knowledge
1. **Abstract vs Concrete States**:
   - Abstract: Logical space (e.g., list sequence).
   - Concrete: Implementation variables (e.g., pointer nodes).
2. **Type Invariant (I)**:
   - Constrains concrete variables to legal states (e.g., `count >= 0`, `count == 0` iff `top == null`, and **no cycles** in the list).
3. **Abstraction Function (AF)**:
   - Maps concrete structures to logical abstract states: $AF : C \to A$.

#### 🧬 Exam DNA Mapping
* **[2022 Q3](file:///g:/牛津大一课程/每日一题/CS2/CS2_2022_Q3.pdf)**: Implement `Stack` ADT using a singly-linked list. Write abstract specifications (pre/post-conditions), define concrete states, **Type Invariant ($I$)**, and **Abstraction Function ($AF$)**.

---

### Day 4: Tree Structures & Lazy Cursor Traversals

#### 📝 Core Knowledge
1. **Cursor / Iterator Pattern**:
   - `Cursor[T]` interface: `hasCurrent: Boolean`, `current: T`, `next(): Unit`.
2. **Lazy Stack-Based Tree Traversals**:
   - Pre-order traversal with lists takes $O(n)$ space.
   - **Lazy Stack-based Cursor**: Manages an explicit auxiliary LIFO stack of nodes. Evaluates on-demand and uses only **$O(h)$** space (tree height), supporting efficient early termination.

#### 🧬 Exam DNA Mapping
* **[2022 Q6](file:///g:/牛津大一课程/每日一题/CS2/CS2_2022_Q6.pdf)**: Implement binary tree pre-order lazy traversal `preOrderCursor` using an auxiliary stack (giving $O(h)$ space bounds), and write assertions.

---

### Day 5: Shared-Memory Concurrency & Locks

#### 📝 Core Knowledge
1. **Race Conditions**:
   - Concurrent reads/writes on shared variables where the final outcome depends on thread scheduling.
2. **Locks & Monitor Synchronization**:
   - `synchronized` monitor blocks ensure mutual exclusion.
3. **Fine-Grained Locking & Deadlock**:
   - Locking two resources concurrently can lead to deadlocks.
   - **Deadlock Avoidance**: Lock resources in a strict, globally sorted order (e.g., by sorting object IDs).

#### 🧬 Exam DNA Mapping
* **[2022 Q7](file:///g:/牛津大一课程/每日一题/CS2/CS2_2022_Q7.pdf)**: Reconstruct a thread-unsafe map using `synchronized` monitor blocks. Analyze a double-locking `transfer` deadlock and write a sorted-ID deadlock-free solution.

---

### Day 6: Message Passing & Concurrent Queues

#### 📝 Core Knowledge
1. **SyncChannel vs AsyncChannel**:
   - **SyncChannel**: Rendezvous point (blocking sender and receiver until meet).
   - **AsyncChannel**: Unbounded/bounded buffer. Bounded buffers block senders when full and receivers when empty.
2. **Wait/NotifyAll Pattern**:
   - **Spurious Wakeups**: Threads must always check wait conditions in a **`while` loop**, **never** an `if` block (i.e. `while (isFull) wait()`).

#### 🧬 Exam DNA Mapping
* **[2022 Q8](file:///g:/牛津大一课程/每日一题/CS2/CS2_2022_Q8.pdf)**: Implement a thread-safe `BoundedChannel` using `wait` / `notifyAll` in Scala.

---

## 💡 Oxford IP Exam Tips
1. **While-Wait Rule**: Always write `while(cond) wait()` instead of `if(cond) wait()`. Doing the latter is a very common way to lose 3 points in concurrency!
2. **No-Cycles Invariant**: Singly linked list type invariants **must** state that the list contains **no cycles**, or you will lose points for incompleteness.
3. **Lock Ordering**: Deadlock resolution requires sorting locks globally. Always explain this mechanism!

Good luck with Imperative Programming! 🚀
