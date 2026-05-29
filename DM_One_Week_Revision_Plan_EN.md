# 🎓 Oxford CS3: Discrete Mathematics (DM) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS3 Discrete Mathematics past papers from 2013 to 2023 (Questions 1, 2, 3)**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Sets, Relations & Functions** | Equivalence relations, partial orders (posets), bijections, Cantor's diagonal proof | 2023 Q1, 2021 Q1, 2018 Q1, 2015 Q1 |
| **Day 2** | **Mathematical Logic & ND** | Propositional/FOL syntax, **Natural Deduction (ND)** rules, soundness/completeness | 2023 Q2, 2022 Q2, 2021 Q2, 2019 Q2, 2016 Q2 |
| **Day 3** | **Induction & Well-Founded Relations** | **Well-founded relations**, strong induction, structural induction on recursive sets | 2022 Q1, 2021 Q3, 2019 Q1, 2017 Q2 |
| **Day 4** | **Combinatorics & Counting** | Permutations & combinations, Pigeonhole Principle, **Inclusion-Exclusion (PIE)** | 2023 Q3, 2022 Q3, 2018 Q2, 2014 Q2 |
| **Day 5** | **Basic Graph Theory & Trees** | Isomorphism, Handshaking Lemma, Eulerian & Hamiltonian paths, tree properties | 2022 Q3, 2021 Q3, 2019 Q3, 2017 Q3 |
| **Day 6** | **Planar Graphs, Coloring & Matching** | Planarity, **Euler's Formula ($V-E+F=2$)**, five-color theorem, Hall's Marriage Theorem | 2023 Q3, 2018 Q3, 2016 Q3, 2015 Q3 |
| **Day 7** | **Groups & Abstract Algebra** | Group axioms, cosets, **Lagrange's Theorem**, cyclic groups, homomorphisms | 2021 Q2, 2019 Q2, 2016 Q2, 2013 Q2 |

---

## 📅 Detailed Daily Guide

### Day 1: Sets, Relations & Functions

#### 📝 Core Knowledge
1. **Equivalence Relations**:
   - Reflexive, symmetric, and transitive. Generates a partition of the domain into equivalence classes.
2. **Partial Orders (Posets)**:
   - Reflexive, antisymmetric, and transitive. Drawing Hasse diagrams, finding maximal/minimal, greatest/least elements, upper/lower bounds, and LUB/GLB.
3. **Bijections & Cardinality**:
   - Injections, surjections, and bijections. Prove two sets have equal cardinality by constructing a bijective mapping. Cantor's diagonal argument.

#### 🧬 Exam DNA Mapping
* **[2023 Q1](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2023-q1.pdf)**: LUB/GLB existence in posets, cardinality of quotient sets.
* **[2021 Q1](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2021-q1.pdf)**: Bijective proofs on infinite sets, Cantor-Bernstein-Schroeder theorem.
* **[2018 Q1](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2018-q1.pdf)**: Define equivalence relations and solve partition bounds.

---

### Day 2: Mathematical Logic & Natural Deduction

#### 📝 Core Knowledge
1. **Natural Deduction (ND)**:
   - Rules for propositional logic: $\wedge I, \wedge E, \vee I, \vee E, \to I, \to E$, and double negation elimination $\neg\neg E$.
   - Quantifier rules: $\forall I, \forall E, \exists I, \exists E$.
2. **Semantics vs Syntax**:
   - Semantic entailment ($\models$) and syntactic derivability ($\vdash$).
   - Soundness ($\Gamma \vdash \phi \implies \Gamma \models \phi$) and Completeness ($\Gamma \models \phi \implies \Gamma \vdash \phi$).

#### 🧬 Exam DNA Mapping
* **[2023 Q2](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2023-q2.pdf)**: First-order logic Natural Deduction tree derivations.
* **[2022 Q2](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2022-q2.pdf)**: Truth tables, proving Law of Excluded Middle using ND rules.

#### ⚠️ Pitfalls & High-Score Tips
> [!IMPORTANT]
> - In $\forall I$ and $\exists E$, **always verify variable assumptions**. The dummy variable $y$ must not appear in any active assumptions. Failure to check this will result in loss of marks!

---

### Day 3: Induction & Well-Founded Relations

#### 📝 Core Knowledge
1. **Well-founded Relations**:
   - A relation $\prec$ on $A$ is well-founded iff every non-empty subset $S \subseteq A$ has a minimal element with respect to $\prec$ (i.e. no infinite descending chain).
2. **Well-founded Induction**:
   - The general induction scheme: to prove $P(x)$ for all $x \in A$, show that if $P(y)$ holds for all $y \prec x$, then $P(x)$ holds.

#### 🧬 Exam DNA Mapping
* **[2022 Q1](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2022-q1.pdf)**: Prove a relation is well-founded and use induction to prove algorithm termination.
* **[2021 Q3](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2021-q3.pdf)**: Structural induction on recursive trees to prove counting equations.

---

### Day 4: Combinatorics & Counting

#### 📝 Core Knowledge
1. **Pigeonhole Principle (PHP)**:
   - If $n$ items are put into $m$ containers where $n > m$, at least one container has $>1$ items.
2. **Inclusion-Exclusion Principle (PIE)**:
   - $|A_1 \cup \dots \cup A_n| = \sum (-1)^{k-1} \sum |A_{i_1} \cap \dots \cap A_{i_k}|$. Apply to derangements $D_n$.

#### 🧬 Exam DNA Mapping
* **[2023 Q3](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2023-q3.pdf)**: Multi-digit combination permutations using PIE.
* **[2018 Q2](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2018-q2.pdf)**: Derive derangement formula $D_n$ using Inclusion-Exclusion.

---

### Day 5: Basic Graph Theory & Trees

#### 📝 Core Knowledge
1. **Handshaking Lemma**:
   - $\sum \deg(v) = 2|E|$. Sum of degrees is even; number of odd-degree nodes is even.
2. **Isomorphism**:
   - Map $f : V_G \to V_H$ preserving edges. Disprove by showing different **isomorphic invariants** (e.g. cycles, degree sequences).

#### 🧬 Exam DNA Mapping
* **[2021 Q3](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2021-q3.pdf)**: Prove $|E| = |V| - 1$ for trees using induction.
* **[2019 Q3](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2019-q3.pdf)**: Classify and prove graph isomorphism or find invariants.

---

### Day 6: Planar Graphs, Coloring & Matching

#### 📝 Core Knowledge
1. **Euler's Formula**:
   - For connected planar graphs: $V - E + F = 2$.
   - Corollary bounds: $E \leq 3V - 6$ (no triangles $\implies E \leq 2V - 4$).
2. **Hall's Marriage Theorem**:
   - Bipartite graph $G=(X \cup Y, E)$ has a perfect match covering $X \iff \forall S \subseteq X,\ |N(S)| \geq |S|$.

#### 🧬 Exam DNA Mapping
* **[2018 Q3](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2018-q3.pdf)**: Prove $E \leq 3V - 6$ and show $K_5$ is non-planar.
* **[2016 Q3](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2016-q3.pdf)**: Prove planar five-color theorem $\chi(G) \leq 5$ using induction.

---

### Day 7: Groups & Abstract Algebra

#### 📝 Core Knowledge
1. **Group Axioms**:
   - Closure, Associativity, Identity, and Inverse.
2. **Lagrange's Theorem**:
   - If $H$ is a subgroup of finite $G$, then $|H|$ divides $|G|$ (i.e. $|G| = [G:H] \cdot |H|$).

#### 🧬 Exam DNA Mapping
* **[2016 Q2](file:///g:/牛津大一课程/每日一题/CS3/DM/DM-2016-q2.pdf)**: State Lagrange's theorem. Prove that any group of prime order is cyclic.

---

Best of luck! Let's conquer Discrete Mathematics! 🎓
