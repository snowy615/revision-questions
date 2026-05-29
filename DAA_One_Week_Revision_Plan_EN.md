# 🎓 Oxford CS1: Design and Analysis of Algorithms (DAA) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford DAA past papers from 2010 to 2024**. Through a systematic review of the past 15 years of exams, the core syllabus is structured into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Divide-and-Conquer & Recurrences** | Master Theorem conditions, Recursion Trees/Substitution, Karatsuba & Strassen | 2024 Q7(a), 2024 Q8(a), 2023 Q8(a,b), 2022 Q5(a), 2021 Q5(a) |
| **Day 2** | **Searching, Heaps & Lower Bounds** | Exponential search, Binary heaps & Priority Queues, Decision trees & reduction proofs | 2024 Q8(b,c,d), 2023 Q8(c,d), 2021 Q5(b,c), 2019 Q6, 2016 Q8(c) |
| **Day 3** | **Graph Basics & DFS** | DFS edge classification, discovery/finish timestamps, Strongly Connected Components (SCC) | 2024 Q7(b), 2023 Q6(a), 2021 Q7, 2017 Q6 |
| **Day 4** | **Single-Source Shortest Paths (SSSP)** | Dijkstra & Bellman-Ford simulation, negative-weight failure cases, Dial's algorithm | 2024 Q6(a), 2023 Q5, 2019 Q8 |
| **Day 5** | **Minimum Spanning Trees (MST)** | Kruskal & Prim simulation, Cut Lemma proof and applications, MST stability | 2024 Q5, 2023 Q7(a,b), 2022 Q8, 2018 Q8 |
| **Day 6** | **Greedy Strategies & Correctness** | Edge cover on trees, sequence partitions, counterexamples, exchange arguments | 2024 Q7(c), 2023 Q7(c), 2019 Q7(b), 2018 Q7 |
| **Day 7** | **Dynamic Programming (DP)** | State definitions, DP vs D&C, transition equations, state-space expansion | 2024 Q6(b,c,d), 2023 Q6(c), 2022 Q7(c), 2018 Q6(a,b) |

---

## 📅 Detailed Daily Guide

### Day 1: Divide-and-Conquer & Recurrences

#### 📝 Core Knowledge
1. **Master Theorem**:
   - $T(n) = aT(n/b) + f(n)$. Understand the three cases, especially the regularity condition for Case 3 ($a f(n/b) \leq c f(n)$ for $c < 1$).
2. **Non-Standard Recurrences**:
   - Expansion method (e.g., $T(n) = T(n-1) + 2^{n-1}$).
   - Substitution and Variable Transformation (e.g., handling $\sqrt{n}$ or $n^{1/3}$ recurrences by setting $m = \log n$).
3. **Classical Divide-and-Conquer**:
   - **Karatsuba Integer Multiplication**: Breaks multiplication into 3 subproblems of size $n/2$, giving $T(n) = 3T(n/2) + \Theta(n)$ which solves to $\Theta(n^{\log_2 3}) \approx \Theta(n^{1.58})$.
   - **Strassen's Matrix Multiplication**: Breaks matrix multiplication into 7 subproblems of size $n/2$, giving $T(n) = 7T(n/2) + \Theta(n^2)$ which solves to $\Theta(n^{\log_2 7}) \approx \Theta(n^{2.81})$.

#### 🧬 Exam DNA Mapping
* **[2024 Q8(a)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q8_题目.pdf)**: Solve $T(n) = T(n/3) + n$, $T(n) = 2T(n/2) + 1$, and $T(n) = T(n/2) + T(n/4) + 1$.
* **[2023 Q8(a)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2023_Q8_题目.pdf)**: Solve $T(n) = 6T(n/3) + n^2$ (Case 3 requiring regularity proof), $T(n) = T(n-1) + 2^{n-1}$, and $T(n) = 3T(n/2 + 1) + n$.
* **[2024 Q7(a)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q7_题目.pdf)**: Describe and analyze the **Karatsuba** algorithm step-by-step.
* **[2022 Q5/Q6(a)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2022_Q5_题目.pdf)**: Solve $T(n) = 3T(n^{1/3}) + \log n$.

#### ⚠️ Pitfalls & High-Score Tips
> [!IMPORTANT]
> - When applying Master Theorem Case 3, **you must explicitly write and prove the regularity condition** $a f(n/b) \leq c f(n)$ for some $c < 1$. Leaving this out is a very common way to lose points in Oxford exams!
> - For asymmetric recurrences like $T(n) = T(n/2) + T(n/4) + 1$, the Master Theorem is invalid. **You must draw a Recursion Tree** to sum the work at each level, or use the **Substitution Method** to guess and prove the upper bound.

---

### Day 2: Searching, Heaps & Lower Bounds

#### 📝 Core Knowledge
1. **Selection (Median-of-Medians)**:
   - **QuickSelect**: Average time $\Theta(n)$, worst-case $\Theta(n^2)$.
   - **Median-of-Medians (Worst-case linear selection)**: Divide array into groups of 5, find the median of each group, and recursively select the median of medians as pivot. Recurrence: $T(n) \leq T(n/5) + T(7n/10) + \Theta(n) \implies O(n)$.
2. **Binary Heaps & Priority Queues**:
   - Representation in a 1-indexed array: `parent(i) = floor(i/2)`, `left(i) = 2i`, `right(i) = 2i+1`.
   - **Max-Heapify**: Restores heap property. Time complexity $O(\log n)$.
   - **Make-Max-Heap**: Bottom-up construction. Time complexity is **$O(n)$** (proven using the summation $\sum_{h=0}^{\lfloor\log n\rfloor} \frac{n}{2^{h+1}} O(h) = O(n)$).
   - **$d$-ary Heaps**: Node has $d$ children. `Insert`/`Decrease-Key` takes $O(\log_d n)$, whereas `Extract-Min` takes $O(d \log_d n)$ because it must search among $d$ children.
3. **Sorting Lower Bounds & Reductions**:
   - Comparison-based sorting is modeled as a **Decision Tree**.
   - Number of leaves must be $\geq n!$.
   - Max height $h \geq \log_2(n!) = \Omega(n \log n)$ via Stirling's approximation.
   - Prove an $\Omega(n \log n)$ lower bound for a new problem by **reduction** from **Element Uniqueness**.

#### 🧬 Exam DNA Mapping
* **[2019 Q6(a,b,c)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2019_Q6_题目.pdf)**: Standard heap question. Show heap array representation, prove $O(n)$ build heap time, and design an $O(\log n)$ algorithm to **delete an arbitrary element** from the heap.
* **[2021 Q5(b)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2021_Q5_题目.pdf)**: Modify a heap to support `EXTRACT-2MAX` in $O(\log n)$ time.
* **[2024 Q8(b,c,d)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q8_题目.pdf)**: Exponential search in infinite array ($\Theta(\log k)$), sorting arrays where elements repeat at least $k$ times ($O(n \log (n/k))$), and its comparison lower bound $\Omega(n \log (n/k))$.

---

### Day 3: Graph Basics & DFS (DFS & Strongly Connected Components)

#### 📝 Core Knowledge
1. **DFS Traversal & Timestamps**:
   - Track discovery time $d[u]$ and finishing time $f[u]$ for each vertex $u$.
   - **Parenthesis Theorem**: $u$ is a descendant of $v \iff [d[u], f[u]] \subseteq [d[v], f[v]]$.
2. **DFS Edge Classification**:
   - **Tree Edge**: Edges in the DFS forest.
   - **Back Edge**: Points to an ancestor in the DFS tree (back edge $\iff$ graph has cycle).
   - **Forward Edge**: Non-tree edge pointing to a descendant.
   - **Cross Edge**: Points to a different branch or fully processed vertex.
3. **Strongly Connected Components (SCC)**:
   - Directed Metagraph (condensation graph) is always a DAG.
   - **Kosaraju's Algorithm**:
     1. Run DFS on $G$ to compute finish times $f[u]$.
     2. Compute transpose $G^T$.
     3. Run DFS on $G^T$, processing vertices in decreasing order of $f[u]$ computed in step 1. Each resulting tree is an SCC.

#### 🧬 Exam DNA Mapping
* **[2024 Q7(b)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q7_题目.pdf)**: Simulate DFS on a 6-vertex directed graph in alphabetical/lexicographical order, recording $d[u]$ and $f[u]$, and identifying the SCCs.
* **[2023 Q6(a)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2023_Q6_题目.pdf)**: DFS simulation and analyzing the range of possible finish times $f[v]$ if DFS is executed in an "arbitrary order".
* **[2017 Q6](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2017_Q6_题目.pdf)**: Define SCC and Metagraph. Construct a 7-node counterexample graph with exactly 3 SCCs.

---

### Day 4: Single-Source Shortest Paths (SSSP)

#### 📝 Core Knowledge
1. **Dijkstra's Algorithm**:
   - Works only for **non-negative edge weights**.
   - Complexity: $O((V+E) \log V)$ with binary heap; $O(E + V \log V)$ with Fibonacci heap.
   - Failure with negative weights: A node added to the settled set $S$ might be relaxed further by a later negative edge, violating the greedy invariant.
2. **Bellman-Ford Algorithm**:
   - Works for graphs with negative weights but **no negative cycles**.
   - Relaxes all edges $V-1$ times. If a further relaxation succeeds on the $V$-th pass, a negative cycle exists. Complexity: $O(VE)$.
3. **Dial's Algorithm (Bucket-optimized Dijkstra)**:
   - For graphs with integer weights in $[0, C]$. Uses a bucket array of size $V \cdot C$ instead of a heap, giving $O(VC + E)$ time.

#### 🧬 Exam DNA Mapping
* **[2023 Q5](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2023_Q5_题目.pdf)**: Simulate Bellman-Ford (edges sorted lexicographically) and Dijkstra. Construct a 3-node graph with negative edge weights where Dijkstra fails. Design a variant of **Dial's algorithm** running in $O(V+E)$ when edge weights $w(e) \in [1, 1+1/n]$.
* **[2019 Q8](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2019_Q8_题目.pdf)**: Describe Bellman-Ford and prove its $O(VE)$ complexity. Design an algorithm to find the shortest positive cycle in a graph.

---

### Day 5: Minimum Spanning Trees (MST)

#### 📝 Core Knowledge
1. **MST Algorithms**:
   - **Kruskal's**: Sort edges and add them one by one using Union-Find to prevent cycles. Complexity $O(E \log E)$.
   - **Prim's**: Expand tree from a source, greedily picking the lightest edge crossing the cut $(S, V \setminus S)$. Complexity $O(E \log V)$ with binary heap.
2. **The Cut Lemma**:
   - **Statement**: Let $G=(V,E)$ be a connected weighted graph and $S \subset V$ a non-empty subset. If $e=(u,v)$ is the unique minimum-weight edge crossing the cut $(S, V \setminus S)$, then $e$ must belong to every MST of $G$.
   - **Proof (Exchange Argument)**: Suppose an MST $T$ does not contain $e$. Adding $e$ to $T$ creates a unique cycle containing some other edge $e'$ crossing the cut. Since $w(e) < w(e')$, replacing $e'$ with $e$ yields a new tree $T' = T \cup \{e\} \setminus \{e'\}$ with $w(T') < w(T)$, contradicting the minimality of $T$.

#### 🧬 Exam DNA Mapping
* **[2024 Q5](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q5_题目.pdf)**: MST definition, applicability of Kruskal's to negative weight graphs (it is correct!), finding Maximum Spanning Tree, and proving Kruskal's algorithm is stable under single-edge weight modifications.
* **[2018 Q8](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2018_Q8_题目.pdf)**: Define Cut, respect, light edge, and write a detailed proof of the **Cut Lemma**.

---

### Day 6: Greedy Strategies & Correctness

#### 📝 Core Knowledge
1. **Greedy Correctness Proofs**:
   - **Exchange Argument**: Assume an optimal solution $O$ differs from greedy solution $A$. Identify the first point of divergence and show that swapping the element to align with greedy does not worsen the solution. By induction, $A$ is optimal.
2. **Counterexamples**:
   - Coin change: Greedy fails for denominations like $[1, 3, 4]$ when making change for $6$ (greedy gives 4+1+1=3, optimal is 3+3=2).
   - Tree coverage: Greedy decisions on trees usually start at **leaves (nodes of degree 1)** because covering a leaf forces the selection of its unique parent edge.

#### 🧬 Exam DNA Mapping
* **[2024 Q7(c)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q7_题目.pdf)**: Design and analyze a greedy algorithm for the **Minimum Edge Cover on Trees** problem.
* **[2023 Q7(c,d)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2023_Q7_题目.pdf)**: Show that greedily removing the longest increasing subsequence (LIS) fails to partition a sequence into the minimum number of increasing subsequences. Design an $O(V+E)$ greedy deletion algorithm to find the maximum subgraph with minimum degree $\geq k$.

---

### Day 7: Dynamic Programming (DP)

#### 📝 Core Knowledge
1. **Classic DP Framework**:
   - Define state (e.g., $dp[i]$ or $dp[i][j]$).
   - Write state transition equation and identify subproblem dependencies.
   - Establish base cases and optimal path reconstruction.
2. **Dimension Elevation**:
   - If validity depends on multiple prior choices (e.g., $s[n] \geq s[n-1] + s[n-2]$), the state space must be expanded (e.g., $dp[i][j]$ tracking the last two selected elements).

#### 🧬 Exam DNA Mapping
* **[2024 Q6(b,c,d)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2024_Q6_题目.pdf)**: GCD-adjacent mutual prime subsequence ($O(n^2)$ DP). State transition when condition changes to "adjacent sum is odd" (solvable in $O(n)$ using an even/odd 2-state machine).
* **[2023 Q6(c)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2023_Q6_题目.pdf)**: Subsequence string partitioning using word dictionary ($O(|s|^2)$ DP with matching index precomputation).
* **[2022 Q7(c)](file:///g:/牛津大一课程/每日一题/CS1/DAA/CS1_DAA_2022_Q7_题目.pdf)**: Super-Fibonacci subsequence ($dp[i][j]$ state space).

---

## 💡 Oxford Exam Tips
1. **Marks Breakdown**: An algorithm design question typically distributes marks across: Algorithm Description (3), Pseudocode (2), Correctness Sketch (2), Complexity Analysis (1). Structure your answers clearly!
2. **Lexicographical Tie-Breaking**: Watch out for "lexicographical order" in graph traversals and Kruskal's tie-breaking (e.g., edge (1,2) is processed before (2,3)).
3. **MST on Negative Weights**: Both Kruskal's and Prim's are **100% correct** on graphs with negative weights (unlike Dijkstra).

Good luck with your revision! If you get stuck on any questions, feel free to send me the year and question number! 💪
