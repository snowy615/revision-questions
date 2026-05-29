# 🎓 Oxford CS1: Functional Programming (FP) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford FP past papers from 2010 to 2024**. Through a systematic review of the past 15 years of exams, the core syllabus is structured into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Foundations & Higher-Order Functions** | Currying, map/filter list comprehensions, `foldr` vs `foldl` lazy evaluation | 2024 Q2, 2024 Q3(a,b), 2023 Q3(a,b,c), 2019 Q2, 2012 Q1 |
| **Day 2** | **Recursive ADTs & Folds on Trees** | `data` / `newtype` / `type` difference, Rose Tree fold, DFS/BFS traversals on trees | 2024 Q4, 2023 Q4, 2022 Q3, 2018 Q3 |
| **Day 3** | **Streams, Infinite Lists & Unfold** | `unfold` definition, **Unfold Fusion Law** proofs, **Take Lemma** infinite equality proofs | 2024 Q1, 2023 Q1, 2022 Q2, 2021 Q1, 2017 Q1 |
| **Day 4** | **Type Classes, Functors & Applicatives** | Instances of `Eq`/`Ord`/`Show`, Functor laws and proofs, Applicative `<*>` | 2023 Q2, 2022 Q1, 2021 Q2, 2019 Q3, 2016 Q2 |
| **Day 5** | **Monads & State Machine Simulation** | Monad laws, Maybe and List Monads, **State Monad** `get`/`put` operations | 2022 Q4, 2020 Q4, 2018 Q4, 2017 Q4, 2015 Q4 |
| **Day 6** | **Combinator Parsing & ASTs** | `Parser a` type, `<|>` alternative parsing, eliminating left-recursion, arithmetic ASTs | 2022 Q4, 2021 Q4, 2019 Q4, 2018 Q2, 2015 Q3 |
| **Day 7** | **Program Derivation & Formal Proofs** | List/tree **structural induction**, **Fold Fusion Law**, tail recursion optimization | 2024 Q1(a), 2023 Q1(a), 2021 Q3, 2019 Q1, 2017 Q3 |

---

## 📅 Detailed Daily Guide

### Day 1: Foundations & Higher-Order Functions (Currying, Map & Fold)

#### 📝 Core Knowledge
1. **Currying & Partial Application**:
   - `f :: a -> b -> c` is parsed as `f :: a -> (b -> c)`. Currying translates a function of multiple arguments into a chain of single-argument functions.
2. **List Comprehensions**:
   - Translate expressions like `[f x | x <- xs, p x]` into equivalent combinations of high-order functions: `map f (filter p xs)`.
3. **Folds (`foldr` vs `foldl`)**:
   - `foldr :: (a -> b -> b) -> b -> [a] -> b` is right-associative and lazy. It can terminate on infinite lists (e.g. `foldr (&&) True (repeat False)` terminates).
   - `foldl :: (b -> a -> b) -> b -> [a] -> b` is left-associative and builds up thunks on large lists, leading to stack overflows. Use `foldl'` for strict tail-recursive folding.

#### 🧬 Exam DNA Mapping
* **[2024 Q2](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2024_Q2_题目.pdf)**: Election system Borda count. Define list validation `consistent`, aggregate scores `ranking` (using `sortBy` with complex tie-breaking), and format output `prepare` with alignment.
* **[2024 Q3(a,b)](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2024_Q3_题目.pdf)**: Extract diagonal from matrix `diag :: Matrix a -> [a]` without `!!`. Explain how to write it as a list fold by storing the index or tail-slices in the fold accumulator state.
* **[2023 Q3(a,b,c)](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2023_Q3_题目.pdf)**: Bulls and Cows / Wordle scorer logic. Implement `overlap` counting and use partial application to construct a generalized `makeScorer`.

---

### Day 2: Recursive ADTs & Folds on Trees

#### 📝 Core Knowledge
1. **Type Definitions**:
   - `type`: Simple type alias. Checked at compile time, completely erased at runtime, no runtime overhead, but no type safety.
   - `newtype`: Creates a distinct type wrapping exactly one constructor and field. Zero runtime cost because the constructor is erased in compilation.
   - `data`: Creates a true algebraic data type (ADT). Supports multiple constructors and fields, but has runtime boxing overhead.
2. **Tree Folding**:
   - **Rose Tree**: `data Rose a = Node a [Rose a]`
   - Fold definition: `foldRose :: (a -> [b] -> b) -> Rose a -> b`.
3. **DFS vs BFS Folds**:
   - DFS is easily expressed as `foldRose` because `foldRose` processes tree structures in a bottom-up depth-first traversal.
   - BFS **cannot** be expressed as `foldRose` directly because BFS requires interleaving different subtrees, which is fundamentally incompatible with the depth-first recursion structure of `foldRose`.

#### 🧬 Exam DNA Mapping
* **[2024 Q4](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2024_Q4_题目.pdf)**: Define `foldRose` and use it to implement `dfs`. Prove why `bfs` cannot be expressed as a `foldRose`. Implement Rose tree level traversal `levels :: Rose a -> [[a]]` and analyze its $O(n)$ time and $O(w)$ space complexities.
* **[2023 Q4](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2023_Q4_题目.pdf)**: AVL Tree balance rotations. Write `rotateLeft` and `rotateRight` pattern matching formulas in Haskell.

---

### Day 3: Streams, Infinite Lists & Unfold (Anamorphisms & Fusion)

#### 📝 Core Knowledge
1. **Unfold (Anamorphism)**:
   - `unfold :: (a -> Bool) -> (a -> b) -> (a -> a) -> a -> [b]`
   - `unfold p f g x = if p x then [] else f x : unfold p f g (g x)`
2. **Unfold Fusion Law**:
   - Theorem: If $p \cdot h = p'$, $f \cdot h = f'$, and $g \cdot h = h \cdot g'$,
   - Then: $\text{unfold}\ p\ f\ g \cdot h = \text{unfold}\ p'\ f'\ g'$ (crucial for combining map/filters).
3. **Take Lemma**:
   - Theorem: Two lists `xs` and `ys` are equal $\iff \forall n \in \mathbb{N},\ \text{take}\ n\ xs = \text{take}\ n\ ys$.
   - This is the standard method for proving equality of infinite streams.

#### 🧬 Exam DNA Mapping
* **[2024 Q1](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2024_Q1_题目.pdf)**: Prove the **Unfold Fusion Law** using the **Take Lemma and Induction**. Express `filter r` as an `unfold` using `dropWhile`. Argue why `singleton` cannot be expressed as `unfold` polymorphically. Write Sieve of Eratosthenes as `unfold`.

---

### Day 4: Type Classes, Functors & Applicatives

#### 📝 Core Knowledge
1. **Type Classes**:
   - Manually define instances for custom datatypes for `Eq` (equality), `Ord` (comparison), and `Show` (formatting).
2. **Functor**:
   - `class Functor f where fmap :: (a -> b) -> f a -> f b`
   - Laws: `fmap id = id` and `fmap (f . g) = fmap f . fmap g`.
3. **Applicative Functor**:
   - `class Functor f => Applicative f where pure :: a -> f a; (<*>) :: f (a -> b) -> f a -> f b`.

#### 🧬 Exam DNA Mapping
* **[2023 Q2](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2023_Q2_题目.pdf)**: Custom non-zero rational numbers datatype with `Eq`, `Show` instances. Prove that a custom binary tree Functor satisfies the **composition law** `fmap (f . g) = fmap f . fmap g`.

---

### Day 5: Monads & State Machine Simulation

#### 📝 Core Knowledge
1. **Monad Laws**:
   - Left Identity: `return x >>= f = f x`
   - Right Identity: `m >>= return = m`
   - Associativity: `(m >>= f) >>= g = m >>= (\x -> f x >>= g)`
2. **State Monad**:
   - `newtype State s a = State { runState :: s -> (a, s) }`
   - Allows us to pass and mutate state `s` implicitly. Uses `get` to fetch the state and `put` to overwrite it.

#### 🧬 Exam DNA Mapping
* **[2022 Q4(a,b)](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2022_Q4_题目.pdf)**: Model a CPU architecture with registers and program counter using the `State` monad, writing instruction sets in `do` blocks.

---

### Day 6: Combinator Parsing & ASTs

#### 📝 Core Knowledge
1. **Parser representation**:
   - `newtype Parser a = Parser { parse :: String -> [(a, String)] }`
2. **Parser Combinators**:
   - Implement `Monad` and `Alternative` (supporting `<|>` for branching).
3. **Left Recursion Elimination**:
   - Left-recursive grammar (e.g. `expr = expr - term`) leads to infinite loops in monadic parsers. Use tail-recursive structures or helper combinators like `chainl1` to ensure left-associative AST parsing without infinite recursion.

#### 🧬 Exam DNA Mapping
* **[2022 Q4(c,d)](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2022_Q4_题目.pdf)**: Design a monadic parser for arithmetic and logical expressions, building an AST and evaluating it under a register environment state.

---

### Day 7: Program Derivation & Formal Proofs

#### 📝 Core Knowledge
1. **Structural Induction**:
   - List induction: base case `[]` and inductive step `(x:xs)`.
   - Tree induction: base case `Leaf` and inductive step `Node l r`.
2. **Fold Fusion**:
   - Theorem: If $h$ is strict (i.e. $h\ \bot = \bot$), $h\ e = d$, and $h\ (f\ x\ y) = g\ x\ (h\ y)$,
   - Then: $h \cdot \text{foldr}\ f\ e = \text{foldr}\ g\ d$.

#### 🧬 Exam DNA Mapping
* **[2019 Q1](file:///g:/牛津大一课程/每日一题/CS1/FP/CS1_FP_2019_Q1_题目.pdf)**: State Fold Fusion law and prove `map f . map g = map (f . g)` using lists induction.

---

## 💡 Oxford Exam Tips
1. **Induction Formatting**: Always label each steps of your inductive proofs with `[by definition of ...]` or `[by Inductive Hypothesis]`. Leaving these out will lead to a significant loss of points.
2. **Setup Safety for Unfolds**: When defining `filter` as an `unfold`, always utilize `dropWhile` in the state transition function $g$ to bypass non-matching elements in the first step.
3. **Monad Expansion**: Master the translation of `do` block syntax into standard `>>=` monadic chains for proof questions.

Good luck! Let me know if you need any solution step breakdowns! 🌟
