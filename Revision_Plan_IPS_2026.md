# Introduction to Proof Systems — Two-Week Revision Plan (Full Version, 11 Lectures)

> **Exam Date**: Around June 8, 2026 (Monday)
> **Plan Interval**: May 25 (Monday) – June 7 (Sunday), 14 days total
> **Daily Time Commitment**: ~1 hour
> **Exam Scope**: Entire lecture slides `ips-2026(4).pdf`, all **11 Lectures**
> **Focus Areas for Strengthening** (self-reported): Structural induction proofs, semantics and satisfiability, Hilbert calculus, equational reasoning
> **Format**: Step-by-step guidance, **final answers not provided**

---

## I. Exam Structure and Revision Focus (Read this first)

Past papers (Daily Problem folder, 2013–2021) consistently consist of two major questions:

- **Question 7 = Propositional Logic**. Focuses heavily on Natural Deduction proofs, covering conjunction, disjunction, implication, negation, and RAA; additionally, core syllabus requirements (CNF/DNF, structural induction, truth tables, substitution) are reinforced through lecture exercises (L1–L4). Corresponds to lectures **L1–L6**.
- **Question 8 = First-Order Logic**. Focuses heavily on Natural Deduction and Sequent Calculus proofs with quantifiers and equality, including precise usage of fresh variable side conditions; additionally, model theory foundations (structures, satisfaction relation, finite/infinite models, Skolemization, Herbrand's Theorem) are targeted through selected lecture exercises (L8–L10). Corresponds to lectures **L8–L11** (partially uses L7 Compactness and L10 Herbrand).

**This means the revision focus should be:**

1. **Natural Deduction and Proof Systems (L6, L11)** — The absolute core of Q7 and Q8; you must practice until you can independently and rigorously write out complete proof trees and derivations.
2. **First-Order Logic Theory and Proofs (L8–L11)** — Covers the entire Q8, has extremely high marks, and requires mastering both quantifier proofs and semantic model concepts through slide examples.
3. **Propositional Logic Foundations (L1–L4)** — All four of your weak areas (structural induction, semantics & satisfiability, Hilbert calculus, equational reasoning) are here, and this plan schedules targeted daily practice from lecture exercises to address them.
4. **Resolution (L5) and Compactness (L7)** — Secondary mainlines; understand the main ideas of resolution refutation, Tseitin encoding, and applications of the Compactness Theorem.

> Covering 11 lectures in 1 hour per day is tight, so this plan **allocates time based on exam weighting**: ample days are given to Natural Deduction and First-Order Logic, while other theoretical topics are efficiently covered via "understanding definitions + core slide exercises".

Standard 60-minute daily breakdown:

| Session | Duration | Content |
|---|---|---|
| Review | 10 min | Without looking at notes, write from memory yesterday's core definitions/rules |
| Core | 30 min | Today's new topic: read + copy key definitions/rules + trace an example |
| Practice | 20 min | Solve today's past paper/lecture exercises, **writing out the full process by hand** |

---

## II. Comprehensive Subject Map (11 Lectures)

```
Propositional Logic — Question 7
│
├── L1 Syntax: inductive definition of formulas, derived connectives, precedence, literals, CNF/DNF, structural induction, syntax trees
├── L2 Semantics: valuation Â, truth tables, satisfiability/model/validity/entailment/equivalence/equisatisfiability, SAT encoding
├── L3 Hilbert Calculus: M0 axioms PL1–10 + MP; underivability h-mappings; J0 (+PL11), K0 (+PL12)
├── L4 Equational Reasoning: substitution G[F/H], substitution theorem (Thm 9), Boolean algebra axioms, soundness and completeness (Thm 11)
├── L5 Resolution: clause set representation, resolvent, refutation □, soundness (Thm 17)/completeness (Thm 18), Tseitin transformation to CNF
├── L6 Natural Deduction + Sequent Calculus: I/E rules, discharging assumptions, ⊥J/⊥K; sequent structural rules + operator rules + cut
└── L7 Compactness Theorem: finitely satisfiable ⟺ satisfiable (Thm 30); Application: graph k-coloring (Thm 31)
        │ (Compactness is the bridge connecting propositional and first-order logic; in the second half of the term, Herbrand reduces first-order to propositional)
        ▼
First-Order Logic — Question 8
│
├── L8 Syntax & Semantics: signature σ, term, ∀/∃, quantifier depth, free/bound, σ-structure, satisfaction A ⊨ F
├── L9 Transformations: FO equivalence (Prop 40), prenex/rectified form, substitution F[t/x], Translation Lemma, variable capture, Skolemization
├── L10 Herbrand: Herbrand structures, Herbrand's Theorem (Thm 53), Herbrand expansion E(F), ground resolution (Thm 56)
└── L11 First-Order Proof Systems: natural deduction rules for ∀/∃ (including fresh variable side conditions), sequent rules for ∀/∃ (∀R/∃L require fresh variables)
```

**Core Themes Throughout the Course:**
- **Semantics vs. Syntax / Truth vs. Derivation**: Tarski semantics (truth values, models) ↔ various proof systems (Hilbert, Resolution, ND, Sequent). Soundness = whatever is provable is true; Completeness = whatever is true is provable.
- **Structural Induction**: A proof tool that runs through the entire course (sub, substitution theorem, Relevance/Translation Lemma, completeness proofs, etc.).
- **CNF + Resolution + Skolemization + Herbrand**: A central pipeline that turns "deciding satisfiability" into a mechanical algorithm (L5 → L9 → L10).

---

## III. 14-Day Day-by-Day Plan

### Week 1: Propositional Logic (Question 7 Territory)

---

#### 📅 Day 1 — Monday 5/25 | L1 Syntax + CNF/DNF ⭐ Weak Point Starting Point

**Goal**: Write the inductive definition of formulas from memory; master CNF/DNF and operator precedence; understand custom connective definitions.

- **Core (30 min)**
  - Copy **Definition 1** (true/false, variables, ¬F, (F ∧ G), (F ∨ G)).
  - Derived connectives: `→ := ¬F ∨ G`, `↔ := (F → G) ∧ (G → F)`, `⊕ := (F ∧ ¬G) ∨ (¬F ∧ G)`.
  - Precedence: `¬` > `∧, ∨` > `→, ↔` > indexed `⋀/⋁`.
  - literal = an atom or its negation; **CNF** = ⋀(⋁ literals); **DNF** = ⋁(⋀ literals); k-CNF/k-DNF.
- **Practice (20 min)**
  - Restore parentheses and identify the main connective: `¬p ∨ q ∧ r`, `p → q → r`, `p ↔ q ∧ ¬r`.
  - Determine if CNF/DNF: `(x ∨ ¬y) ∧ (z ∨ y)`, `(x ∧ y) ∨ (¬x ∧ z)`, `x ∧ (y ∨ z)`.
- **📝 Past Papers (See Section VI Guidance)**
  - **2021 Q7(b)(i)** ⭐: Syntactic definition and properties of custom NOR connective (`b∨`, defined as `¬φ ∧ ¬ψ`).
  - **2018 Q7(d)**: Rules design and properties proof of custom XOR connective `⊕`.
  - **2017 Q7(a)(iv)**: Rules definition in syntax systems for custom bi-implication `↔`.

---

#### 📅 Day 2 — Tuesday 5/26 | L1 Structural Induction + Syntax Trees ⭐ Weak Point Core

**Goal**: Be able to use structural induction to "define functions" and "prove properties" — the most important skill in the entire course.

- **Review (10 min)**: Write Definition 1 + the three derived connectives from memory.
- **Core (30 min)**
  - Template: **Base Case** true/false/variable + **Inductive Step** ¬/∧/∨.
  - Fully master the definition of `sub`; verify that `sub(¬((¬x ∨ y) ∧ z))` yields a 7-element set.
- **Practice (20 min)**
  - **Exercise 1**: Inductively define `length(F)`; **Exercise 2**: Syntax trees (V, E, r); **Exercise 3**: CNF → set of sets of literals.
- **📝 Past Papers & Targeted Practice (Lecture Exercises)**
  - *Note: There are no direct structural induction questions in the 2013–2021 past papers, but structural induction is a key syllabus requirement tested through slide exercises.*
  - **Slide Ex 1** ⭐: Inductively define the `length(F)` function (calculating formula length).
  - **Slide Ex 3**: Inductively define a function to map a formula to a set of sets of literals (representation of CNF).
  - **Core Skill Challenge**: Write down a complete structural induction proof template (Base Case + Inductive Step), referencing L1 slides proofs on subformula set size or complexity.

---

#### 📅 Day 3 — Wednesday 5/27 | L2 Semantics, Truth Tables, Satisfiability ⭐ Weak Point

**Goal**: Mechanically calculate truth values using Definition 2; precisely distinguish the five semantic concepts.

- **Review (10 min)**: Write the five clauses of `sub` from memory.
- **Core (30 min)**
  - Copy **Definition 2** (Valuation A induces Â; three clauses for ¬/∧/∨); recalculate **Example 3** alongside the notes.
  - Update notation `A[y ↦ b]`; draw the four truth tables for ∧/∨/→/⊕ from memory.
  - Copy **Definition 4**: model `A ⊨ F`, satisfiable, valid `⊨ F`, entailment `S ⊨ F`, equivalence `F ≡ G`, equisatisfiable.
  - Key bridge: `F is valid ⟺ ¬F is unsatisfiable`.
- **Practice (20 min)**
  - **Exercise 4**: Find all satisfying assignments for `(x → y) ∧ (y → z) ∧ ¬z`; **Exercise 6**: Express entailment/equivalence in terms of (un)satisfiability; **Exercise 8**: What is the maximum number of pairwise non-equivalent formulas with n variables?
- **📝 Past Papers (See Section VI Guidance)**
  - **2017 Q7(a)(i)-(iii)** ⭐: Prove the semantic equivalence of conjunction and negated implication using truth tables/models, and evaluate semantic entailment validity.
  - **2015 Q7(a)(i)**: Use valuations and truth tables to contrast and determine the validity of inference rules in propositional logic.

---

#### 📅 Day 4 — Thursday 5/28 | L2 SAT Encoding + L3 Hilbert Calculus ⭐ Weak Point

**Goal**: Understand SAT encoding methodologies; master M0/J0/K0 and underivability techniques.

- **Review (10 min)**: Write Definition 4's six concepts + "valid ⟺ negation is unsatisfiable" from memory.
- **Core (30 min)**
  - SAT Encoding: Understand the **meanings** of each constraint in Hamiltonian Path (F1–F4) and Sudoku (F1–F6) (no need to memorize the exact formulas).
  - **L3**: M0 axioms PL1–PL10 + modus ponens; definition of a derivation; derived rules ∧Intro, →Trans.
  - Three layers: M0 → (+PL11 `¬A → (A → B)`) J0 → (+PL12 `¬¬A → A`) K0; **Thm 8**: `⊨ F ⟺ ⊢_K0 F`.
  - Underivability **Prop 7**: Construct an h-mapping that maps axioms to 0, preserves 0 under MP, and maps the target to 1.
- **Practice (20 min)**
  - **Exercise 5**: Use a truth table to prove `(x ⊕ y) ∧ (y ⊕ z) ∧ (x ⊕ z)` is unsatisfiable; **Exercise 7**: n-Queens encoding.
  - Copy the 9-line derivation for ∧Intro, then rewrite it with your eyes closed.
- **📝 Past Papers (See Section VI Guidance)**
  - **2019 Q7(d)-(e)** ⭐: Derive and prove M0 system axioms `→creation` (PL1) and `→distribution` (PL2) in Natural Deduction, establishing connections between deduction systems.

---

#### 📅 Day 5 — Friday 5/29 | L4 Equational Reasoning + Substitution Theorem ⭐ Weak Point

**Goal**: Master the definition of substitution, the substitution theorem, and Boolean axioms to perform equational proofs.

- **Review (10 min)**: Write 5 familiar axioms from PL1–PL10 + the M0/J0/K0 hierarchy from memory.
- **Core (30 min)**
  - Copy the inductive definition of substitution `G[F/H]`; **Thm 9 (Substitution Theorem)**: `G' = G[F/H] ∧ F ≡ H ⟹ G' ≡ G` (itself a prime example of structural induction).
  - Copy the **Boolean Algebra Axiom Table** (see Cheat Sheet), paying attention to dual pairs.
  - **Thm 11**: Equational reasoning is sound and complete for propositional logic.
  - Trace the 7-step lecture example: `(x ∨ (z ∨ y)) ∧ (y ∨ ¬x) ≡ y ∨ (¬x ∧ z)`.
- **Practice (20 min)**
  - **Exercise 9**: `¬true ≡ false`, `¬false ≡ true`; **Exercise 10**: `(x ∧ y) ∨ (x ∧ z) ∨ (y ∧ z) ≡ (x ∨ y) ∧ (x ∨ z) ∧ (y ∨ z)`; **Exercise 11**: De Morgan dual `F̄ ≡ ¬F`.
- **📝 Past Papers & Basic Strengthening (See Section VI Guidance)**
  - **2013 Q7(d) & 2014 Q7(c)(iv)** ⭐: Master the application of De Morgan's laws and their algebraic dual variants to simplify complex negated propositions. This is a critical pre-requisite skill for both equational reasoning and Natural Deduction.

---

#### 📅 Day 6 — Saturday 5/30 | L5 Resolution

**Goal**: Perform resolution refutations; understand the main ideas of soundness/completeness and CNF conversion.

- **Review (10 min)**: Write the Boolean Axiom Table (at least 12 pairs) from memory.
- **Core (30 min)**
  - **Set Representation of CNF**: a formula is a set of clauses, a clause is a set of literals; `□` = empty clause = false; the empty set of clauses = true.
  - Complementary literal `L`; **Def 12 (Resolvent)**: `R = (C1 \ {L}) ∪ (C2 \ {L̄})`; derivation / refutation.
  - Trace the refutation tree in **Example 13**.
  - **Lemma 16** (adding a resolvent preserves equivalence) → **Thm 17 (Soundness)** (deriving □ implies unsatisfiability) and **Thm 18 (Completeness)** (unsatisfiability implies □ can be derived, proved by induction on the number of variables).
  - **Tseitin / Equisatisfiable CNF Conversion**: Introduce a new variable `p_G` for each non-literal subformula, add `p_G ↔ G'`, and convert to CNF (**Example 20**).
- **Practice (20 min)**
  - **Exercise 12**: Refute `{{p, q}, {¬p, q}, {p, ¬q}, {¬p, ¬q}}`; **Exercise 13**: Use resolution to prove `(p ∨ q) ∧ (p → r) ∧ (q → r) ⊨ r`.

---

#### 📅 Day 7 — Sunday 5/31 | L6 Natural Deduction (Propositional) ⭐ Major Exam Focus + Weekly Review

**Goal**: Master Introduction/Elimination (I/E) rules and discharging assumptions; write propositional natural deduction proofs independently.

- **Review (10 min)**: Write the ∨E, →I, ¬I, and ⊥K Natural Deduction rules and their discharging mechanisms from memory.
- **Core (30 min)**
  - **No axioms, start from assumptions**; each connective has an Introduction rule (how to prove it) and an Elimination rule (how to use it).
  - Copy all rules: ∧I/∧E, ∨I/∨E (∨E = proof by cases), →I (assume A, prove B, then discharge A) / →E (= modus ponens), ¬I/¬E, ⊥J (ex falso), and ⊥K (reductio ad absurdum / RAA).
  - **Discharging labels**: Square brackets `[A]ⁿ` are paired with the same label on the corresponding rule; discharging can be empty (zero occurrences).
  - Understand **Example 24** (intuitionistic contraposition) and **Example 25** (proof by cases ∨E).
  - Recall: J0 = Intuitionistic Logic (includes ⊥J, excludes ⊥K); K0 = Classical Logic (adds ⊥K).
- **Practice (20 min)**
  - **Exercise 14**: `(A ∧ B) ∧ C ⊢ A ∧ (B ∧ C)`, `A → (B → A)`, `(A → (B → C)) → ((A → B) → (A → C))`.
  - **Exercise 16**: Derive ⊥J using ⊥K.
- **📝 Past Papers (See Section VI Guidance)**
  - **2015 Q7(b)** ⭐⭐: Classic Currying and Uncurrying Natural Deduction proofs, mastering the disassembly of nested implications and conjunctions.
  - **2014 Q7(c)(i)-(ii)**: Syllogism and implication self-distribution Natural Deduction proofs, practicing the combination of →I and →E rules.
  - **2019 Q7(b)-(c)**: Implication and conjunction proofs under the intuitionistic logic framework.
- **Weekly Review (Interleaved)**: Sketch the L1–L6 subject map on a blank sheet of paper and highlight remaining weak areas.

---

### Week 2: Wrapping Up Proof Systems + First-Order Logic (Question 8 Territory) + Mock Exams

---

#### 📅 Day 8 — Monday 6/1 | L6 Sequent Calculus + L7 Compactness

**Goal**: Read and write sequent proofs (backward construction); understand the Compactness Theorem and its applications.

- **Review (10 min)**: Write the ∨E, →I, ¬I, and ⊥K ND rules and their discharging mechanisms from memory.
- **Core (30 min)**
  - Sequent `A₁, ..., Aₙ ⇒ B₁, ..., Bₘ`; **Def 26 (Validity)**: The conjunction of the antecedents implying the disjunction of the succedents is a tautology.
  - Axiom `A ⇒ A`; structural rules (Weakening, Contraction, Interchange); logical operator rules (∧L/∧R, ∨L/∨R, →L/→R, ¬L/¬R — moving across the arrow negates the formula); the Cut rule and a high-level idea of Cut-Elimination.
  - **Backward construction**: Work upward from the target sequent, eliminating connectives step by step. Trace both proofs in **Example 28**.
  - **L7 Compactness (Thm 30)**: S is satisfiable ⟺ every finite subset of S is satisfiable; Contrapositive = unsatisfiable ⟺ there exists a finite unsatisfiable subset. **Thm 31**: A graph is k-colorable ⟺ every finite subgraph is k-colorable (only need to understand the proof concept).
- **Practice (20 min)**
  - **Exercise 17**: Prove using sequents: `⇒ p ∨ ¬p`, `⇒ ¬¬p → p`, `⇒ (p → q) → ((¬p → q) → q)`.
- **📝 Past Papers (See Section VI Guidance)**
  - **2019 Q7(a)** ⭐⭐⭐: Law of Excluded Middle (LEM `⊢ φ ∨ ¬φ`) Natural Deduction proof, a classic showcase of classical contradiction (⊥K).
  - **2018 Q7(c)** ⭐⭐⭐: Peirce's Law `(P → Q) → P ⊢ P` Natural Deduction proof (demands creative application of ⊥K).
  - **2016 Q7(c) & 2013 Q7(c)**: Inter-derivation of Double Negation Elimination (DNE) and RAA rules in Natural Deduction.
  - **2015 Q7(a)(ii)**: Contrast the representation and connection of the propositional ∨-elim rule between Natural Deduction and Sequent Calculus.
  - **2017 Q7(b)**: Derive the RAA rule using LEM as a given rule in Natural Deduction.

---

#### 📅 Day 9 — Tuesday 6/2 | L8 First-Order Logic Syntax + Semantics ⭐ Q8 Core

**Goal**: Master signatures, terms, structures, and satisfaction; determine the truth value of FO sentences in a given structure.

- **Review (10 min)**: Write the propositional sequent operator rules ∧R, ∨L, →L, and ¬R from memory.
- **Core (30 min)**
  - **Def 32**: σ-term (variables, constants, `f(t₁, ..., tₖ)`); formulas (`P(t₁, ..., tₖ)`, ¬, ∧, ∨, ∀x, ∃x).
  - quantifier depth `qd`; free/bound variables (a single variable can be both free and bound in different parts of a formula); closed formulas/sentences.
  - **Def 36 (σ-structure)**: universe `U_A`, interpretations `P_A / f_A / c_A`; variable assignment update `A[x ↦ a]`.
  - **satisfaction A ⊨ F** seven clauses (∃/∀ use `A[x ↦ a]`; the 7th clause for equality).
  - FO satisfiability/validity/equivalence/equisatisfiability are defined analogously to propositional logic; `F is unsatisfiable ⟺ ¬F is valid`.
- **Practice (20 min)**
  - **Exercises 19/20/21**: Determine if a given structure satisfies a formula / if a formula is satisfiable.
- **📝 Past Papers & Semantics Practice (See Section VI Guidance)**
  - **2013 Q8(b)(iii)** ⭐: Semantic derivation of first-order logic formulas under binary domain constraints.
  - **2015 Q8(c)** ⭐⭐: Equational reasoning and substitution under a double constant domain (size-2 universe).
  - **2019 Q8(d)(ii)**: Disjunctive case analysis under a triple constant domain `(x=c0 ∨ x=c1 ∨ x=c2)`.

---

#### 📅 Day 10 — Wednesday 6/3 | L9 Equivalences + Prenex Form + Substitution ⭐

**Goal**: Master FO equivalences, prenex normal form conversion, substitution `F[t/x]`, variable capture, and being "free for substitution".

- **Review (10 min)**: Write the seven clauses of the satisfaction relation from memory.
- **Core (30 min)**
  - **Prop 40 (Quantifier Equivalences)**: `¬∀ ≡ ∃¬`, `¬∃ ≡ ∀¬`; pushing quantifiers in/out when x is not free in G; `∀x∀y ≡ ∀y∀x`.
  - **Def 41 (Prenex Form)**, rectified form; perform prenex conversion once following **Example 42**.
  - Inductive definition of substitution `F[t/x]` (replaces only **free** occurrences); **Lemma 43 (Translation Lemma)**: When there is no capture, `A ⊨ F[t/x] ⟺ A[x ↦ A(t)] ⊨ F`.
  - **Variable capture** counterexample (substituting y for x in `∀y P(x)`); **Prop 44** (renaming bound variables preserves equivalence).
  - "Free for substitution" (a term t is free for x in F iff no variable in t becomes bound by a quantifier in F when substituted).
- **Practice (20 min)**
  - Convert `¬(∃x P(x,y) ∨ ∀z Q(z)) ∧ ∃w Q(w)` into prenex form by yourself (compare with Example 42).
- **📝 Past Papers & Targeted Practice (See Section VI Guidance)**
  - **2017 Q8(c)** ⭐⭐⭐: Debugging and correcting variable capture and freshness leakage in an invalid first-order proof (freshness variable condition leak x0).
  - **2018 Q8(b)**: Quantifier commutativity, substitution, and scope rules.
  - **2021 Q8(a)**: Equality substitution and dual multi-quantifier conjunction/disjunction reasoning.

---

#### 📅 Day 11 — Thursday 6/4 | L9 Skolemization + L10 Herbrand + Ground Resolution

**Goal**: Perform Skolemization; understand Herbrand's Theorem and ground resolution; determine finite vs. infinite model properties.

- **Review (10 min)**: Write the (A) and (B) quantifier equivalences of Prop 40 from memory.
- **Core (30 min)**
  - **Four-step Skolemization**: NNF → rectify → prenex → eliminate outermost ∃ by introducing Skolem functions; **Prop 47** (preserves equisatisfiability). Trace **Example 48**.
  - **L10**: Herbrand Structures (**Def 49**, universe = ground terms, symbols are interpreted as themselves); **Thm 53 (Herbrand's Theorem)**: a closed formula in Skolem form is satisfiable ⟺ it has a Herbrand model.
  - **Herbrand Expansion E(F)**; **Thm 55**: `F is satisfiable ⟺ E(F) is satisfiable as a propositional set`; **Thm 56 (Ground Resolution)**: `F is unsatisfiable ⟺ □ can be derived from E(F) via propositional resolution`.
  - **Finite/Infinite Models**: No function symbols → finite model property; sentences containing `∀∃` (which introduces Skolem functions) → may only have infinite models. Trace **Example 54** (enumerating Herbrand structures via truth tables) and **Example 57** (complete ground resolution).
- **Practice (20 min)**
  - **Exercise 22**: Use first-order resolution to prove `(∀x∀y(P(x,y) → ¬P(y,x))) → (∀x ¬P(x,x))`.
- **📝 Past Papers & Theoretical Extensions (See Section VI Guidance)**
  - **2016 Q8(b)** ⭐⭐⭐: Russell's/Barber's paradox first-order ND proof and diagonalization, illustrating model non-existence.
  - **2019 Q8(c)** ⭐⭐⭐: Cantor's diagonal paradox first-order Natural Deduction proof, exploring infinite domain mapping.
  - **2015 Q8(b)**: Quantifier negation semantics and its relation to Herbrand expansions.

---

#### 📅 Day 12 — Friday 6/5 | L11 First-Order Natural Deduction & Sequent Calculus ⭐ Q8 Mainstay

**Goal**: Write natural deduction and sequent proofs with quantifiers; master fresh variable side conditions.

- **Review (10 min)**: Write the four steps of Skolemization from memory.
- **Core (30 min)**
  - **ND Quantifier Rules**: ∀E (any term t), ∀I (c does not occur in any undischarged assumption), ∃I (provide witness term t), ∃E (fresh witness c; c must not occur in the conclusion or any undischarged assumptions other than A(c), and A(c) is fully discharged).
  - Why fresh variable side conditions are necessary: Look at the "invalid proof" `A(c) → ∀x A(x)` in the lecture slides. Trace **Example 58**.
  - **Sequent Quantifier Rules**: ∀L (any term), ∀R (fresh a), ∃L (fresh a), ∃R (any term); Duality: ∀R and ∃L require fresh variables. Trace **Examples 59/60**.
- **Practice (20 min)**
  - **Exercise 23**: `(∃y∀x P(x,y)) → (∀x∃y P(x,y))`; **Exercise 25**: Explain why the converse does not hold (give a counterexample); **Exercise 27**: Prove using sequents: `∃x∀y R(x,y) → ∀y∃x R(x,y)`.
- **📝 Past Papers (See Section VI Guidance)**
  - **2018 Q8(b)** ⭐⭐⭐: Three different dual proofs of negation and quantifiers in Natural Deduction, mastering ∃E and ∀I.
  - **2017 Q8(b)** ⭐⭐⭐: Proving quantifier order shifts (`∃y∀x R(x,y) ⊢ ∀x∃y R(x,y)`) and exploring counterexamples for the converse.
  - **2016 Q8(c) & 2014 Q8(c)**: Transitivity and uniqueness of first-order equality proofs (demands precise combination of `=E` and `=I`).
  - **2013 Q8(a)**: Quantifier duality proofs.
  - **2015 Q8(a)**: Proving quantifier properties and verifying freshness side conditions in Sequent Calculus.

---

#### 📅 Day 13 — Saturday 6/6 | Timed Mock Exam (Q7 + Q8)

**Goal**: Run a full exam under simulated conditions to expose genuine weak points.

- **Create a mock paper** (highly recommend using the complete **2019** or **2021** past papers as the most representative full exam papers), closed-book, timed for **~50 min**:
  - **Q7**: Complex Natural Deduction proof + custom connective design and rule derivation (NOR/XOR/bi-implication).
  - **Q8**: First-order quantifier and equality proof (transitivity/uniqueness) + checking side condition soundness and debugging variable capture.
- **Grading & Review (~10 min)**: Self-assess using lecture slides and Section VI guidance; log incorrect answers in your "Common Pitfalls List".

---

#### 📅 Day 14 — Sunday 6/7 | Final Wrap-Up (Lightweight, no new content)

- Read through the Cheat Sheet; verify you recognize every rule, definition, and notation.
- Re-review your "Common Pitfalls List"; rewrite 1–2 problems you got wrong during the mock exam.
- Close your books and write the **6 Key Cards** from memory: ① inductive definition of formulas, ② seven clauses of satisfaction, ③ all ND I/E rules, ④ Boolean axioms, ⑤ four steps of Skolemization, and ⑥ sequent ∀R/∃L fresh variable side conditions.
- Get an early night; on exam day, just scan the subject map.

Good luck with the exam! 💪

---

## IV. Cheat Sheet

### 4.1 Propositional Syntax and Semantics
- **Formula**: true/false, variables, ¬F, (F ∧ G), (F ∨ G); derived connectives `→ := ¬F ∨ G`, `↔`, `⊕`. Precedence: `¬` > `∧, ∨` > `→, ↔`.
- **Literal**: an atom or its negation; **CNF** = ⋀(⋁ lit); **DNF** = ⋁(⋀ lit).
- **Induced Valuation Â**: ¬ negates, ∧ is 1 iff both are 1, ∨ is 1 iff at least one is 1; `A[y ↦ b]`.
- **Semantic Concepts**: model `A ⊨ F` | satisfiable | valid `⊨ F` | entailment `S ⊨ F` | equivalent `F ≡ G` | equisatisfiable. **Bridge**: `⊨ F ⟺ ¬F is unsatisfiable`.

### 4.2 Hilbert Calculus (L3)
- **M0**: PL1–PL10 + MP (A, A → B ⟹ B); derived rules ∧Intro, →Trans.
- **Layers**: M0 → (+PL11 `¬A → (A → B)`) J0 → (+PL12 `¬¬A → A`) K0; `⊨ F ⟺ ⊢_K0 F`.
- **Underivability**: Construct h-mapping such that axioms map to 0, MP preserves 0, and target maps to 1.

### 4.3 Equational Reasoning (L4) — Boolean Axioms (Dual Pairs)
- Idempotent: `A ∧ A ≡ A` / `A ∨ A ≡ A`
- Commutative: `A ∧ B ≡ B ∧ A` / `A ∨ B ≡ B ∨ A`
- Associative: `A ∧ (B ∧ C) ≡ (A ∧ B) ∧ C` / `A ∨ (B ∨ C) ≡ (A ∨ B) ∨ C`
- Absorption: `A ∧ (A ∨ B) ≡ A` / `A ∨ (A ∧ B) ≡ A`
- Distributive: `A ∧ (B ∨ C) ≡ (A ∧ B) ∨ (A ∧ C)` / `A ∨ (B ∧ C) ≡ (A ∨ B) ∧ (A ∨ C)`
- Double Negation: `¬¬A ≡ A`
- De Morgan: `¬(A ∧ B) ≡ ¬A ∨ ¬B` / `¬(A ∨ B) ≡ ¬A ∧ ¬B`
- Complement: `A ∨ ¬A ≡ true` / `A ∧ ¬A ≡ false`
- Zero Law: `A ∨ true ≡ true` / `A ∧ false ≡ false`
- Identity: `A ∨ false ≡ A` / `A ∧ true ≡ A`
- **Substitution Theorem (Thm 9)**: replacing equivalents preserves equivalence (`G' = G[F/H] ∧ F ≡ H ⟹ G' ≡ G`).

### 4.4 Resolution (L5)
- **Clause**: set of literals, **Formula**: set of clauses; `□` = false. Complementary literal `L`.
- **Resolvent**: `R = (C1 \ {L}) ∪ (C2 \ {L̄})`; **Refutation**: derive □.
- **Soundness (Thm 17)**: derive □ ⟹ unsatisfiable; **Completeness (Thm 18)**: unsatisfiable ⟹ □ is derivable. **Tseitin**: introduce variable `p_G ↔ G'` and convert to CNF (equisatisfiable).

### 4.5 Natural Deduction (L6/L11)
| Connective | Introduction (I) Rule | Elimination (E) Rule |
|---|---|---|
| ∧ | A, B ⟹ A ∧ B | A ∧ B ⟹ A / B |
| ∨ | A ⟹ A ∨ B | A ∨ B, [A]...C, [B]...C ⟹ C (cases) |
| → | [A]...B ⟹ A → B | A, A → B ⟹ B (MP) |
| ¬ | [A]...⊥ ⟹ ¬A | ¬A, A ⟹ ⊥ |
| ⊥ | — | ⊥J: ⊥ ⟹ D; ⊥K: [¬A]...⊥ ⟹ A (RAA) |
| ∀ | A(c) ⟹ ∀x A (c not in undischarged assumptions) | ∀x A ⟹ A[t/x] |
| ∃ | A[t/x] ⟹ ∃x A | ∃x A, [A(c)]...C ⟹ C (c fresh, not in C or undischarged assumptions) |

- **Systems**: J0 = Intuitionistic Logic (includes ⊥J), K0 = Classical Logic (adds ⊥K).

### 4.6 Sequent Calculus (L6/L11)
- `Γ ⇒ Θ`; Axiom `A ⇒ A`. **Structural**: Weakening / Contraction / Interchange.
- **Logical**: ∧L/∧R, ∨L/∨R, →L/→R, ¬L/¬R (moving across arrow negates); **Cut**: using a lemma.
- **Quantifiers**: ∀L / ∃R any term (weak); **∀R / ∃L require fresh variables** (strong). Backward construction. `⊨ F ⟺ ⇒ F is provable` (Thm 29).

### 4.7 Compactness (L7)
- **Thm 30**: S is satisfiable ⟺ every finite subset of S is satisfiable. Contrapositive: unsatisfiable ⟹ there exists a finite unsatisfiable subset. Application: graph k-coloring (Thm 31).

### 4.8 First-Order Logic (L8–L10)
- **σ**: constants + functions + predicates (with arity); term; qd (quantifier depth); free/bound variables; closed formulas/sentences.
- **σ-structure**: universe + interpretation of each symbol; `A[x ↦ a]`; seven clauses of satisfaction.
- **Prop 40**: `¬∀ ≡ ∃¬`, `¬∃ ≡ ∀¬`; pushing quantifiers in/out when x is not free in G.
- **Substitution `F[t/x]`**: replaces only free occurrences; **Translation Lemma**: when no capture occurs, `A ⊨ F[t/x] ⟺ A[x ↦ A(t)] ⊨ F`; variable capture; free-for-substitution.
- **Skolemization**: NNF → rectify → prenex → eliminate ∃ by introducing Skolem functions (preserves equisatisfiability).
- **Herbrand**: universe = ground terms; **Thm 53**: satisfiable ⟺ has a Herbrand model; Herbrand Expansion `E(F)`; **Thm 56**: unsatisfiable ⟺ □ can be propositionally resolved from `E(F)`. No function symbols ⟹ finite models are decidable.

---

## V. Lecture Slide Exercises Mapping

| Exercise | Theme (Lecture) | Scheduled Day |
|---|---|---|
| Ex 1–3 | Structural Induction / Syntax Trees (L1) | D2 |
| Ex 4, 6, 8 | Semantics / Satisfiability (L2) | D3 |
| Ex 5, 7 | Truth Tables / SAT Encoding (L2) | D4 |
| Ex 9–11 | Equational Reasoning (L4) | D5 |
| Ex 12–13 | Resolution (L5) | D6 |
| Ex 14–16 | Propositional Natural Deduction (L6) | D7 |
| Ex 17–18 | Sequent Calculus (L6) | D8 |
| Ex 19–21 | FO Semantics (L8) | D9 |
| Ex 22 | First-Order Resolution (L10) | D11 |
| Ex 23–28 | FO Natural Deduction / Sequent (L11) | D12 |

---

## VI. Past Papers: Topic Alignment and Step-by-Step Guidance

> **Full Syllabus Confirmation: All past papers are within the exam scope.** The table below maps each problem to its lecture and revision day, followed by step-by-step guidance for representative problems.
> **How to use**: Cover the guidance and try solving the problem yourself. If stuck, look at Hint 1; if still stuck, look at the next hint. Each hint progresses only one small step, **without giving the final answer**.

### 6.1 Past Paper Topics Quick Overview

| Year-Question | Exam Topic | Lecture | Revision Day |
|---|---|---|---|
| 2021 Q7(b)(i) | NOR custom connective design and derivation | L1 | D1 |
| 2018 Q7(d) | XOR custom connective design and properties | L1 | D1 |
| 2017 Q7(a)(iv) | ↔ custom connective rule design | L1 | D1 |
| 2017 Q7(a)(i)-(iii) | Propositional semantic equivalence and validity | L2 | D3 |
| 2015 Q7(a)(i) | Inference rules validity comparison | L2 | D3 |
| 2019 Q7(d)-(e) | Emulating M0 axiom system in Natural Deduction | L3 | D4 |
| 2013 Q7(d) / 2014 Q7(c)(iv) | De Morgan equivalence and equational simplification | L4 | D5 |
| 2015 Q7(b) | Currying/Uncurrying Natural Deduction proofs | L6 | D7 |
| 2014 Q7(c)(i)-(ii) | Implication distribution & hypothetical syllogism ND proofs | L6 | D7 |
| 2019 Q7(b)-(c) | Syllogism and positive intuitionistic ND proofs | L6 | D7 |
| 2019 Q7(a) | Law of Excluded Middle (LEM) ND proof | L6 | D8 |
| 2018 Q7(c) | Peirce's Law classical ND proof | L6 | D8 |
| 2016 Q7(c) / 2013 Q7(c) | DNE and RAA inter-derivations in ND | L6 | D8 |
| 2015 Q7(a)(ii) | ∨-elim rule representation in ND vs Sequent Calculus | L6 | D8 |
| 2017 Q7(b) | Deriving RAA from LEM in ND | L6 | D8 |
| 2013 Q8(b)(iii) | First-order semantics under binary domain constraints | L8 | D9 |
| 2015 Q8(c) | Equality substitution under a size-2 constant domain | L8 | D9 |
| 2019 Q8(d)(ii) | Disjunctive case analysis under a size-3 domain | L8 | D9 |
| 2017 Q8(c) | Fresh variable side condition leakage debugging | L9 | D10 |
| 2018 Q8(b) | Quantifier commutativity and variable substitution | L9 | D10 |
| 2021 Q8(a) | Equality substitution and quantifier conjunction/disjunction | L9 | D10 |
| 2016 Q8(b) | Barber/Russell's paradox first-order ND proof | L10 | D11 |
| 2019 Q8(c) | Cantor's diagonal paradox first-order ND proof | L10 | D11 |
| 2015 Q8(b) | Quantifier negation semantics and Herbrand structures | L10 | D11 |
| 2018 Q8(b) | Three quantifier negation duals in ND | L11 | D12 |
| 2017 Q8(b) | Quantifier order swap `∃y∀x R(x,y) ⊢ ∀x∃y R(x,y)` & counterexample | L11 | D12 |
| 2016 Q8(c) / 2014 Q8(c) | FO equality transitivity, symmetry, and uniqueness | L11 | D12 |
| 2013 Q8(a) / 2015 Q8(a) | FO quantifier duality and sequent ∀I side condition validation | L11 | D12 |

---

### 6.2 Propositional Logic Past Paper Problems — Step-by-Step Guidance

**Propositional Natural Deduction: 2013–2021 Q7 In-Depth Disassembly & Guidance**】**

To help you systematically master all past papers, we have categorized and disassembled the 2013–2021 Q7 questions by **Core Logical Skills (Themes)**:

##### Theme A: Negation, Excluded Middle, and Proof by Contradiction (RAA vs. DNE)
*Target Questions*: 2013 Q7(c) (RAA justification), 2014 Q7(c)(iii) (`¬P → ⊥ ⊢ P`), 2015 Q7(c)(iii), 2016 Q7(c) (RAA proving DNE), 2018 Q7(a), 2019 Q7(a) (LEM `⊢ φ ∨ ¬φ`), 2018 Q7(c) (Peirce's Law `(P → Q) → P ⊢ P`).
- **2019 Q7(a) Prove LEM `⊢ φ ∨ ¬φ`**
  - *Hint 1*: The goal is `φ ∨ ¬φ`, which has no obvious top-level implication or negation. You must use classical contradiction (⊥K / RAA) as the outermost rule. Step 1: Assume `¬(φ ∨ ¬φ)`, with the goal to derive ⊥.
  - *Hint 2*: In the context of `¬(φ ∨ ¬φ)`, how do we obtain ⊥? We must construct either `φ` or `¬φ` to pair with our assumption. Try proving `φ` in a subproof: assume `¬φ` as a hypothetical assumption. Apply ∨I-R to get `φ ∨ ¬φ`, which contradicts the outermost assumption, yielding ⊥. Thus, using ¬I, we discharge `¬φ` to successfully prove `φ`!
  - *Hint 3*: Once you have `φ`, apply ∨I-L to get `φ ∨ ¬φ`. Pair this with the outermost assumption `¬(φ ∨ ¬φ)` using ¬E to derive ⊥.
  - *Hint 4*: Use ⊥K (RAA) to discharge the outermost assumption `¬(φ ∨ ¬φ)` and conclude `φ ∨ ¬φ`.
- **2018 Q7(c) Peirce's Law `(P → Q) → P ⊢ P`**
  - *Hint 1*: The goal is an atomic formula `P`. Proving an atomic formula in classical ND almost always requires ⊥K. Step 1: Assume `¬P`, with the goal to derive ⊥.
  - *Hint 2*: How do we utilize the sole premise `(P → Q) → P`? If we can prove `P → Q`, we can apply →E to get `P`, which contradicts `¬P`, yielding ⊥.
  - *Hint 3*: How do we prove `P → Q`? Apply →I: assume `P` in a subproof, with the goal to derive `Q`.
  - *Hint 4*: Under the assumptions `P` (subproof) and `¬P` (outer layer), apply ¬E to derive ⊥, then apply ⊥J (ex falso) to derive `Q` from ⊥! Discharge `P` to conclude `P → Q`.

##### Theme B: Implication, Conjunction, and Currying
*Target Questions*: 2014 Q7(c)(i)-(ii) (syllogism & implication self-distribution), 2015 Q7(b)(i)-(ii) (Currying proofs like `E → F → G → H ⊢ ((E ∧ F) ∧ G) → H`).
- **2015 Q7(b)(ii) Currying proof `E → F → G → H ⊢ ((E ∧ F) ∧ G) → H`**
  - *Hint 1*: The goal is an implication; use →I. Assume the antecedent `(E ∧ F) ∧ G`, with the goal to prove the consequent `H`.
  - *Hint 2*: Use ∧E rules to disassemble the assumption into individual components: `G`, `F`, and `E`.
  - *Hint 3*: Perform →E on the premise `E → F → G → H` using `E`, then `F`, then `G` to step-by-step strip away the implications and arrive at `H`.

##### Theme C: Custom Connective Design and Rule Derivations
*Target Questions*: 2017 Q7(a)(iv)-(v) (bi-implication `↔` rules), 2018 Q7(d) (exclusive or `⊕` rules), 2021 Q7(b)(i)-(ii) (NOR `b∨` rules & deriving ∨ from ¬ and ∧).
- **2021 Q7(b)(i) nor Connective Rules Design and Derivation**
  - *Hint 1*: `φ b∨ ψ` is defined as `¬φ ∧ ¬ψ`. Therefore, its **nor-introduction rule** should allow deriving `φ b∨ ψ` from two premises: `¬φ` and `¬ψ`.
  - *Hint 2*: Its **nor-elimination rules** should consist of two separate rules: one allowing us to derive `¬φ` from `φ b∨ ψ`, and another allowing us to derive `¬ψ` from `φ b∨ ψ`.
  - *Hint 3*: To show these rules are derived in ND, substitute `φ b∨ ψ` with `¬φ ∧ ¬ψ`. The introduction rule is directly justified by ∧I, and the elimination rules are directly justified by ∧E-L and ∧E-R.
- **2021 Q7(b)(ii) Derive ∨ Rules from ¬ and ∧ Connective Definitions**
  - *Hint 1*: Let `φ ∨ ψ := ¬(¬φ ∧ ¬ψ)`. We must derive the standard ∨I and ∨E rules of ND using only the remaining rules (without primitive ∨ rules).
  - *Hint 2*: **Derive ∨I-L** (prove `¬(¬φ ∧ ¬ψ)` from premise `φ`): To prove a negated formula, apply ¬I. Assume `¬φ ∧ ¬ψ` in a subproof, with the goal to derive ⊥. Apply ∧E-L to extract `¬φ`, and pair it with the premise `φ` using ¬E to obtain ⊥. Discharge the assumption to complete the proof.
  - *Hint 3*: **Derive ∨E** (given `¬(¬φ ∧ ¬ψ)` and subproofs `[φ]...χ` and `[ψ]...χ`, derive `χ`): This is a difficult derivation. Since we cannot use primitive ∨E, and the goal is `χ`, we must use ⊥K. Assume `¬χ`, with the goal to derive ⊥.
  - *Hint 4*: Under assumption `¬χ`, we can invert our subproofs `φ ⊢ χ` and `ψ ⊢ χ`: if we can prove `¬φ` and `¬ψ`, we can combine them into `¬φ ∧ ¬ψ` to contradict `¬(¬φ ∧ ¬ψ)`.
  - *Hint 5*: How do we prove `¬φ` from `¬χ`? Assume `φ`, use the subproof to derive `χ`, which directly contradicts `¬χ` to yield ⊥. Use ¬I to discharge `φ` and conclude `¬φ`. Repeat the same structure for `¬ψ`. Combine them via ∧I to get `¬φ ∧ ¬ψ`, and obtain ⊥.

##### Theme D: Hilbert Axiom Emulation in ND
*Target Questions*: 2019 Q7(d)-(e).
- **2019 Q7(d) Prove `→creation` (`ψ ⊢ φ → ψ`) and `→distribution` (`φ → (ψ → ρ) ⊢ (φ → ψ) → (φ → ρ)`)**
  - *Hint 1*: These two rules correspond directly to axioms PL1 and PL2 in the Hilbert proof system M0!
  - *Hint 2*: Proving `→creation`: The goal is `φ → ψ`. Apply →I: assume `φ` in a subproof, with the goal to prove `ψ`. Since `ψ` is already a given premise, simply write `ψ` as the conclusion of the subproof, and discharge `φ` (this is a valid "zero-use" discharge) to obtain `φ → ψ`.

---

### 6.3 First-Order Logic Past Paper Problems — Step-by-Step Guidance

##### Theme E: Quantifier Negation and Duality
*Target Questions*: 2013 Q8(a)(i)-(ii), 2015 Q8(a)(ii)-(iii) (`¬∃x R(x) ⊢ ∀y ¬R(y)` etc.), 2015 Q8(b), 2018 Q8(b).
- **2018 Q8(b)(ii) Prove `¬∃x. R(x) ⊢ ∀y. ¬R(y)`**
  - *Hint 1*: The goal is `∀y. ¬R(y)`. Apply ∀I: transform the goal into proving `¬R(c)` for a fresh variable `c`.
  - *Hint 2*: How do we prove `¬R(c)`? Apply ¬I: assume `R(c)` in a subproof, with the goal to derive ⊥.
  - *Hint 3*: With assumption `R(c)`, apply ∃I to derive `∃x. R(x)`.
  - *Hint 4*: This directly contradicts our sole premise `¬∃x. R(x)`. Use ¬E to derive ⊥. Now apply ¬I to discharge assumption `R(c)` and obtain `¬R(c)`. Finally, apply ∀I (since `c` is a fresh variable that does not occur in any undischarged assumptions) to conclude `∀y. ¬R(y)`.
- **2018 Q8(b)(iii) Prove `¬∃x. ¬R(x) ⊢ ∀y. R(y)`**
  - *Hint 1*: The goal is `∀y. R(y)`. Apply ∀I: transform into proving `R(c)` for a fresh variable `c`. Since the goal is atomic, we must use ⊥K (RAA).
  - *Hint 2*: Assume `¬R(c)`, with the goal to derive ⊥. From `¬R(c)`, apply ∃I to obtain `∃x. ¬R(x)`.
  - *Hint 3*: This contradicts the premise `¬∃x. ¬R(x)`. Apply ¬E to derive ⊥, then use ⊥K to discharge `¬R(c)` and conclude `R(c)`.

##### Theme F: Equality Axioms and Properties in ND
*Target Questions*: 2013 Q8(b)(i)-(ii), 2014 Q8(c)(i) (symmetry), 2016 Q8(c)(i)-(iii) (transitivity & symmetry, and replacing properties `⊢ ∀x∀y. x=y → (P(x)→P(y) ∧ P(y)→P(x))`).
- **2016 Q8(c)(ii) Prove Equality Transitivity `T1 = T2, T2 = T3 ⊢ T1 = T3`**
  - *Hint 1*: This is a classic application of the equality elimination rule `=E`. The rule states: from `t1 = t2` and `φ(t1)`, we can derive `φ(t2)`.
  - *Hint 2*: To derive `T1 = T3`, we view it as a formula `φ(T2)` where the variable `T2` is replaced by `T3`. That is, we define `φ(x) := (T1 = x)`.
  - *Hint 3*: Clearly `φ(T2)` represents `T1 = T2`, which is a given premise. Using the other premise `T2 = T3`, we apply `=E` to replace `T2` with `T3` inside `φ(T2)` to directly obtain `φ(T3)`, which is `T1 = T3`!

##### Theme G: Finite Domain Constraints and Case Analysis
*Target Questions*: 2013 Q8(b)(iii), 2014 Q8(c)(ii) (uniqueness equivalent), 2015 Q8(c) (domain size 2), 2019 Q8(d)(ii) (domain size 3), 2021 Q8(a)(i)-(ii).
- **2015 Q8(c) Prove size-2 domain reasoning `∀x. (x = c0 ∨ x = c1) ⊢ ¬R(c1) → (∃x. R(x)) → R(c0)`**
  - *Hint 1*: The goal contains implications; apply →I twice to assume `¬R(c1)` and `∃x. R(x)`, with the goal to prove `R(c0)`.
  - *Hint 2*: How do we use the assumption `∃x. R(x)`? We must apply ∃E. Set up a subproof: assume `R(a)` (where `a` is a fresh variable), with the goal to derive `R(c0)`.
  - *Hint 3*: How do we use the premise `∀x. (x = c0 ∨ x = c1)`? Apply ∀E to instantiate it with `a`, obtaining `a = c0 ∨ a = c1`.
  - *Hint 4*: Perform ∨E (proof by cases) on `a = c0 ∨ a = c1`:
    - *Case 1*: Assume `a = c0`. We have the subproof assumption `R(a)`. Since `a = c0`, apply `=E` to replace `a` with `c0`, giving `R(c0)`.
    - *Case 2*: Assume `a = c1`. Apply `=E` to rewrite `R(a)` as `R(c1)`. This directly contradicts our outer assumption `¬R(c1)`. Apply ¬E to derive ⊥, then use ⊥J to derive our target `R(c0)` from ⊥!
  - *Hint 5*: Since both cases yield `R(c0)`, the ∨E completes, giving `R(c0)`. The fresh variable `a` does not leak (as the conclusion `R(c0)` does not contain `a`, and `a` only appears inside the subproof assumptions). This satisfies the ∃E side conditions, allowing us to discharge `R(a)` and conclude `R(c0)`.

##### Theme H: First-Order Diagonalization and Paradoxes
*Target Questions*: 2016 Q8(b) (Russell's/Barber's paradox ND proof), 2019 Q8(c).
- **2016 Q8(b) Prove Barber's Paradox `∀x. ∀y. (S(x,y) ∨ ¬S(x,y)) ⊢ ¬∃b. ∀p. ((S(b,p) → ¬S(p,p)) ∧ (¬S(p,p) → S(b,p)))`**
  - *Hint 1*: The goal is a negation; apply ¬I. Assume `∃b. ∀p. ((S(b,p) → ¬S(p,p)) ∧ (¬S(p,p) → S(b,p)))`, with the goal to derive ⊥.
  - *Hint 2*: Set up ∃E. Assume `∀p. ((S(w,p) → ¬S(p,p)) ∧ (¬S(p,p) → S(w,p)))` (where `w` is a fresh variable), with the goal to derive ⊥.
  - *Hint 3*: Instantiate `p` with `w` itself (this is the diagonalization step!). This yields `(S(w,w) → ¬S(w,w)) ∧ (¬S(w,w) → S(w,w))`. Use ∧E to separate both implications.
  - *Hint 4*: To derive ⊥, we must perform a case analysis. Instantiate the premise `∀x. ∀y. (S(x,y) ∨ ¬S(x,y))` to obtain `S(w,w) ∨ ¬S(w,w)`.
  - *Hint 5*: Apply ∨E to `S(w,w) ∨ ¬S(w,w)`:
    - *Case 1*: Assume `S(w,w)`. Use the implication `S(w,w) → ¬S(w,w)` with →E to derive `¬S(w,w)`. Combine them using ¬E to obtain ⊥.
    - *Case 2*: Assume `¬S(w,w)`. Use `¬S(w,w) → S(w,w)` to derive `S(w,w)`. Combine them to obtain ⊥.
  - *Hint 6*: Both cases yield ⊥, completing the ∨E and deriving ⊥.

##### Theme I: Fresh Variable Constraints and Proof Debugging
*Target Questions*: 2014 Q8(a), 2017 Q8(a) (∃E semantics), 2017 Q8(c) (debugging invalid proofs).
- **2017 Q8(c) Proof Debugging: Identify why the given proof is invalid and write a correct one**
  - *Hint 1*: Carefully look at step 6: `Q(x0)` is derived via ∃E from step 2 `∃x. P(x)` and the subproof in steps 3–5.
  - *Hint 2*: **Side Condition Violation!** The ∃E rule strictly requires that the witness variable `x0` must not occur in the ∃E conclusion. However, the conclusion at step 6 is `Q(x0)`, which explicitly contains the witness variable `x0`! This represents an illegal leak of the local variable.
  - *Hint 3*: Correct Proof: Apply ∃I *inside* the subproof! That is, immediately after deriving `Q(x0)` at step 5, apply ∃I to obtain `∃x. Q(x)`. Now perform ∃E; the conclusion `∃x. Q(x)` does not contain `x0`, satisfying the fresh variable condition.

---

### 6.4 Note: Minor Differences Between Older Papers and Current Slides

Natural deduction in 2013–2021 used a "box + linear/tree" format and included equality rules (`=`-intro / `=`-elim). The current slides (L6/L11) use Gentzen-style tree representations with discharging labels and ⊥J/⊥K, and explicitly state that first-order resolution "does not contain equality". **The problem types and core skills are identical**; only the notation differs. It is highly recommended to prioritize the **2019 and 2021** papers for mock exams as they represent the most comprehensive and challenging questions of the 2013–2021 era. If equality rules remain on the syllabus this year, revise `=`-intro and `=`-elim as listed in Cheat Sheet section 4.5.

---

## VII. Reminders to Self

- **10-minute daily review** is far better than rush-learning new content — logic courses are highly sensitive to notation rustiness.
- **Write proofs by hand**: Every line in natural deduction, sequent, and quantifier proofs must be written out completely, explicitly labeling the rules and discharging actions.
- **Semantics vs. Syntax first**: Determine whether a problem asks for "truth value/model/satisfiability" or "derivation/proof". This dictates whether you use truth tables/structures or a formal proof system.
- **Fresh variable side conditions** (∀I, ∃E, ∀R, ∃L) are the biggest source of lost marks in Q8; double-check them step-by-step.
- **h-mappings ≠ truth tables** (L3 underivability); **Skolemization preserves equisatisfiability, not equivalence** — do not confuse them.
- If stuck for more than 5 minutes, mark the problem and move on; come back to it later.

Good luck with the exam! 💪
