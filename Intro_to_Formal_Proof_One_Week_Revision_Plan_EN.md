# 🎓 Oxford CS4: Introduction to Formal Proof (IPS) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS4 Proof Systems past papers from 2013 to 2023 (Questions 7, 8)**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Formal Proof Systems & Rules** | Hilbert systems, Natural Deduction, **Sequent Calculus** proof tree derivations | 2023 Q7, 2021 Q7, 2018 Q7, 2014 Q7 |
| **Day 2** | **Logic Syntax & Soundness** | Inductive formulas, proof height, **Soundness ($\vdash \implies \models$) proof** by induction | 2023 Q8, 2022 Q7, 2021 Q8, 2019 Q7, 2016 Q7 |
| **Day 3** | **Completeness & Henkin Construction** | **Completeness ($\models \implies \vdash$)** proof outline, Lindenbaum's lemma, MCS properties | 2022 Q8, 2020 Q2, 2018 Q8, 2015 Q7 |
| **Day 4** | **First-Order Logic & Substitutions** | Free/bound variables, **Substitution Lemma** proof, quantifier ND rules | 2023 Q7, 2021 Q7, 2019 Q7, 2017 Q7 |
| **Day 5** | **Compactness & Non-Standard Models** | **Compactness Theorem** statements and proofs, non-standard models of arithmetic | 2022 Q7, 2021 Q8, 2019 Q8, 2016 Q8 |
| **Day 6** | **Hoare Logic & Program Verification** | Hoare triples $\{P\} C \{Q\}$, assignment rule, **While loop invariants**, partial correctness | 2023 Q8, 2022 Q8, 2020 Q3, 2018 Q8 |
| **Day 7** | **Resolution & Gödel's Incompleteness** | CNF clauses, **Resolution refutation**, MGU algorithm, Gödel's Incompleteness | 2021 Q8, 2019 Q8, 2017 Q8, 2013 Q8 |

---

## 📅 Detailed Daily Guide

### Day 1: Formal Proof Systems & Rules

#### 📝 Core Knowledge
1. **Three Main Deduction Systems**:
   - **Hilbert System**: Large set of axioms, few inference rules (usually just Modus Ponens). Computer-friendly, human-unfriendly.
   - **Natural Deduction (ND)**: Intro and Elim rules. Tree-like proofs where leaves are assumptions and the root is the conclusion.
   - **Sequent Calculus**: Derives sequents of the form $\Gamma \vdash \Delta$. Uses Left and Right rules (e.g. $\wedge L, \wedge R$). Excellent for backward proof search.
2. **Proof Trees**:
   - Syntactic validity is determined purely by the formal rules, independent of semantics.

#### 🧬 Exam DNA Mapping
* **[2023 Q7](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2023_Intro_to_Formal_Proof_Q7_question.pdf)**: Given a novel proof calculus, construct a formal proof tree to derive a specific sequent.
* **[2018 Q7](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2018_Intro_to_Formal_Proof_Q7_question.pdf)**: Sequent Calculus derivation of Excluded Middle $\vdash A \vee \neg A$ without using the Cut rule.

---

### Day 2: Logic Syntax & Soundness

#### 📝 Core Knowledge
1. **Soundness**:
   - If a formula can be proved, it is semantically true: $\Gamma \vdash \phi \implies \Gamma \models \phi$.
2. **Induction on Proof Height**:
   - Standard proof for soundness:
     - **Base Case**: Height 0 (Axioms are valid).
     - **Inductive Step**: Assume soundness holds for height $<h$. A proof of height $h$ is formed by applying an inference rule to subproofs of height $<h$. Show that the rule preserves truth under all interpretations.

#### 🧬 Exam DNA Mapping
* **[2023 Q8](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2023_Intro_to_Formal_Proof_Q8_question.pdf)**: Given a novel logical calculus, prove its Soundness by induction on proof tree height.

---

### Day 3: Completeness & Henkin Construction

#### 📝 Core Knowledge
1. **Completeness**:
   - If a formula is semantically true, it can be proved: $\Gamma \models \phi \implies \Gamma \vdash \phi$.
   - Equivalent formulation (Model existence): If a set $\Gamma$ is consistent ($\Gamma \not\vdash \bot$), it has a satisfying model.
2. **Henkin Construction Steps**:
   - **Lindenbaum's Lemma**: Extend consistent $\Gamma$ to a **Maximal Consistent Set (MCS)** $\Gamma^*$.
   - **Canonical Model ($\mathcal{M}$)**: Construct a model whose domain elements are terms or equivalence classes of terms.
   - **Truth Lemma**: Show $\mathcal{M} \models \psi \iff \psi \in \Gamma^*$ for all formulas $\psi$ by structural induction.

#### 🧬 Exam DNA Mapping
* **[2022 Q8](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2022_Intro_to_Formal_Proof_Q8_question.pdf)**: Prove **Lindenbaum's Lemma**: any consistent set $\Gamma$ can be extended to an MCS $\Gamma^*$.
* **[2018 Q8](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2018_Intro_to_Formal_Proof_Q8_question.pdf)**: State MCS properties and use them to prove the Truth Lemma.

#### ⚠️ Pitfalls & High-Score Tips
> [!IMPORTANT]
> - Master the four core properties of an MCS $\Gamma^*$:
>   1. Either $\phi \in \Gamma^*$ or $\neg\phi \in \Gamma^*$, but not both.
>   2. $\Gamma^* \vdash \phi \iff \phi \in \Gamma^*$.
>   3. $\phi \wedge \psi \in \Gamma^* \iff \phi \in \Gamma^*$ and $\psi \in \Gamma^*$.
>   4. $\phi \vee \psi \in \Gamma^* \iff \phi \in \Gamma^*$ or $\psi \in \Gamma^*$.

---

### Day 4: First-Order Logic & Substitutions

#### 📝 Core Knowledge
1. **Quantifier Substitution Safety**:
   - $\forall E$ allows deriving $\phi[t/x]$ from $\forall x.\phi$, provided $t$ is **free for $x$** in $\phi$ (i.e. no free variables in $t$ become bound by quantifiers inside $\phi$).
2. **Substitution Lemma**:
   - Model evaluation of a substituted term matches evaluation under a shifted assignment: $v(\phi[t/x]) = v_{x \leftarrow v(t)}(\phi)$. Essential for proving quantifier rule soundness.

#### 🧬 Exam DNA Mapping
* **[2023 Q7](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2023_Intro_to_Formal_Proof_Q7_question.pdf)**: Provide a concrete first-order logic counterexample where unsafe variable substitution leads to invalid semantic claims.

---

### Day 5: Compactness & Non-Standard Models

#### 📝 Core Knowledge
1. **Compactness Theorem**:
   - A set $\Gamma$ has a model $\iff$ every finite subset $\Gamma_0 \subseteq_f \Gamma$ has a model.
   - **Proof via Completeness**: If $\Gamma$ has no model $\implies \Gamma \models \bot \implies \Gamma \vdash \bot$ (by completeness). Since a proof is finite, the derivation of $\bot$ uses only a finite subset $\Gamma_0 \subseteq_f \Gamma \implies \Gamma_0 \vdash \bot \implies \Gamma_0$ has no model (by soundness). Q.E.D.
2. **Non-Standard Models**:
   - Show there exist non-standard models of arithmetic containing "infinite integers" by constructing $\Gamma = \text{Th}(\mathbb{N}) \cup \{c > 0, c > 1, c > 2, \dots \}$ and using Compactness.

#### 🧬 Exam DNA Mapping
* **[2022 Q7](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2022_Intro_to_Formal_Proof_Q7_question.pdf)**: Write the 4-line Compactness proof utilizing Soundness, Completeness, and proof tree finiteness.
* **[2021 Q8](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2021_Intro_to_Formal_Proof_Q8_question.pdf)**: Construct non-standard models of graphs containing infinite-length paths.

---

### Day 6: Hoare Logic & Program Verification

#### 📝 Core Knowledge
1. **Hoare Triples `{P} C {Q}`**:
   - Denotes **partial correctness**: If precondition $P$ holds before executing $C$, and $C$ terminates, then postcondition $Q$ holds after execution.
2. **Invariance in While Loops**:
   - Loop Rule: If $\{I \wedge b\} C \{I\}$, then $\{I\} \text{while}\ b\ \text{do}\ C \{I \wedge \neg b\}$, where **$I$ is the Loop Invariant**.

#### 🧬 Exam DNA Mapping
* **[2023 Q8](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2023_Intro_to_Formal_Proof_Q8_question.pdf)**: Find the correct loop invariant $I$ and sketch a Hoare logic proof tree for a division/multiplication program.

---

### Day 7: Resolution & Gödel's Incompleteness

#### 📝 Core Knowledge
1. **Resolution Refutation**:
   - Convert formulas to Conjunctive Normal Form (CNF) clauses.
   - Resolve clauses $C_1 \cup \{l\}$ and $C_2 \cup \{\bar{l}\}$ to produce resolvent $C_1 \cup C_2$. Deriving the empty clause $\emptyset$ proves unsatisfiability (refutation).
   - First-order resolution requires computing the **Most General Unifier (MGU)**.
2. **Gödel's Incompleteness**:
   - Any consistent formal system capable of doing basic arithmetic is incomplete (i.e. contains true but unprovable sentences).

#### 🧬 Exam DNA Mapping
* **[2021 Q8](file:///g:/牛津大一课程/每日一题/cs4/Intro_to_Formal_Proof/2021_Intro_to_Formal_Proof_Q8_question.pdf)**: Apply the MGU algorithm on first-order clauses containing function terms and perform resolution.

---

Good luck with Introduction to Formal Proof! 🛡️
