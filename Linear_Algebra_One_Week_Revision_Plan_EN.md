# 🎓 Oxford CS4: Linear Algebra (LA) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS4 Linear Algebra past papers from 2013 to 2023 (Questions 4, 5, 6)**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Vector Spaces & Subspaces** | Vector space axioms, subspaces, intersection and sum, **Direct Sum ($U \oplus W$)** | 2023 Q4, 2021 Q4, 2018 Q4, 2014 Q4 |
| **Day 2** | **Linear Transformations & Matrix Forms** | Linear maps, **Kernel & Image spaces**, **Rank-Nullity Theorem** proof and change of basis | 2023 Q5, 2022 Q5, 2021 Q5, 2019 Q5, 2017 Q5 |
| **Day 3** | **Elementary Row Operations & Linear Systems** | Row/column spaces, Gaussian elimination, RREF solution sets, determinants | 2022 Q4, 2020 Q4, 2017 Q4, 2013 Q4 |
| **Day 4** | **Inner Product Spaces & Orthogonality** | Cauchy-Schwarz proof, **Gram-Schmidt orthonormalization**, projections & adjoint maps | 2023 Q6, 2021 Q6, 2019 Q6, 2016 Q6 |
| **Day 5** | **Eigenvalues & Diagonalization** | Characteristic equation, AM vs GM multiplicities, **Cayley-Hamilton Theorem** | 2022 Q6, 2020 Q5, 2018 Q5, 2015 Q5 |
| **Day 6** | **Spectral Theorems & Quadratic Forms** | Real symmetric matrices positive definiteness, **Spectral Decomposition** | 2023 Q5, 2021 Q5, 2019 Q5, 2017 Q5 |
| **Day 7** | **Jordan Form & Singular Value Decomposition (SVD)** | Generalized eigenvectors, Jordan blocks, **SVD theorem and calculation** | 2021 Q4, 2018 Q6, 2015 Q6, 2013 Q6 |

---

## 📅 Detailed Daily Guide

### Day 1: Vector Spaces & Subspaces

#### 📝 Core Knowledge
1. **Subspaces**:
   - Prove a subset $U \subseteq V$ is a subspace: check non-emptiness ($\mathbf{0} \in U$), closure under addition, and closure under scalar multiplication.
2. **Intersection and Sum**:
   - If $U, W$ are subspaces, then $U \cap W$ and $U+W$ are subspaces.
   - **Dimension Formula**: $\text{dim}(U+W) = \text{dim}(U) + \text{dim}(W) - \text{dim}(U \cap W)$.
3. **Direct Sum ($U \oplus W$)**:
   - $V = U \oplus W \iff V = U + W$ and $U \cap W = \{\mathbf{0}\}$.
   - Proving uniqueness: Every vector $\mathbf{v} \in V$ can be uniquely expressed as $\mathbf{u} + \mathbf{w}$ where $\mathbf{u} \in U, \mathbf{w} \in W$.

#### 🧬 Exam DNA Mapping
* **[2023 Q4](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2023_Linear_Algebra_Q4_question.pdf)**: Subspaces intersections, utilizing dimension formula.
* **[2021 Q4](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2021_Linear_Algebra_Q4_question.pdf)**: Show equivalence of direct sum definitions, and decompose vectors.

---

### Day 2: Linear Transformations & Matrix Representations

#### 📝 Core Knowledge
1. **Kernel and Image**:
   - $\text{Ker}(T) = \{\mathbf{v} \in V \mid T(\mathbf{v}) = \mathbf{0}\}$.
   - $\text{Im}(T) = \{T(\mathbf{v}) \mid \mathbf{v} \in V\}$.
2. **Rank-Nullity Theorem**:
   - $\text{dim}(\text{Ker}(T)) + \text{dim}(\text{Im}(T)) = \text{dim}(V)$ (requires understanding basis expansion proofs).

#### 🧬 Exam DNA Mapping
* **[2023 Q5](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2023_Linear_Algebra_Q5_question.pdf)**: Solve Kernel/Image bases for a linear map and verify the Rank-Nullity theorem.
* **[2019 Q5](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2019_Linear_Algebra_Q5_question.pdf)**: Change of basis transition matrix $P$ satisfying $A' = P^{-1}AP$.

---

### Day 3: Systems of Linear Equations & Determinants

#### 📝 Core Knowledge
1. **Solvability Analysis**:
   - Gaussian elimination to RREF. Pivot columns correspond to Rank; free variables correspond to Nullity.
2. **Cramer's Rule & Inverses**:
   - $A A^* = \text{det}(A) I \implies A^{-1} = \frac{1}{\text{det}(A)}A^*$.

#### 🧬 Exam DNA Mapping
* **[2022 Q4](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2022_Linear_Algebra_Q4_question.pdf)**: Compute $4 \times 4$ determinants using cofactor expansion.

---

### Day 4: Inner Product Spaces & Orthogonality

#### 📝 Core Knowledge
1. **Cauchy-Schwarz Inequality**:
   - $|\langle \mathbf{u}, \mathbf{v} \rangle| \leq \|\mathbf{u}\| \|\mathbf{v}\|$.
   - **Proof**: Construct $p(t) = \langle \mathbf{u} - t\mathbf{v}, \mathbf{u} - t\mathbf{v} \rangle \geq 0$. Expand to $a t^2 - 2b t + c \geq 0$ and show discriminant $\Delta = 4b^2 - 4ac \leq 0 \implies b^2 \leq ac$.
2. **Gram-Schmidt Orthonormalization**:
   - $\mathbf{u}_k = \mathbf{v}_k - \sum_{i=1}^{k-1} \frac{\langle \mathbf{v}_k, \mathbf{u}_i \rangle}{\langle \mathbf{u}_i, \mathbf{u}_i \rangle} \mathbf{u}_i$. Normalize the resulting vectors.

#### 🧬 Exam DNA Mapping
* **[2023 Q6](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2023_Linear_Algebra_Q6_question.pdf)**: Given inner product $\langle f, g \rangle = \int_0^1 f(x)g(x)dx$ on $P_2(\mathbb{R})$, apply Gram-Schmidt on $\{1, x, x^2\}$ to get orthonormal Legendre polynomials.

---

### Day 5: Eigenvalues & Diagonalization

#### 📝 Core Knowledge
1. **AM and GM**:
   - Proving $\text{GM}(\lambda) \leq \text{AM}(\lambda)$.
   - $A$ is diagonalizable iff $\text{GM}(\lambda) = \text{AM}(\lambda)$ for all eigenvalues.
2. **Cayley-Hamilton Theorem**:
   - If characteristic polynomial is $p(\lambda) = \text{det}(A-\lambda I)$, then $p(A) = \mathbf{0}$. Uses to express $A^{-1}$ as a combination of lower-power matrices.

#### 🧬 Exam DNA Mapping
* **[2020 Q5](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2020_Linear_Algebra_Q5_question.pdf)**: Prove $\text{GM}(\lambda) \leq \text{AM}(\lambda)$.
* **[2018 Q5](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2018_Linear_Algebra_Q5_question.pdf)**: Express $A^{-1}$ using Cayley-Hamilton for a $3 \times 3$ matrix.

---

### Day 6: Spectral Theorems & Quadratic Forms

#### 📝 Core Knowledge
1. **Real Symmetric Matrices**:
   - Eigenvalues are real; eigenvectors belonging to distinct eigenvalues are orthogonal.
2. **Spectral Decomposition**:
   - Express symmetric matrix as projections: $A = \sum \lambda_i \mathbf{q}_i \mathbf{q}_i^T$ where $\|\mathbf{q}_i\|=1$.

#### 🧬 Exam DNA Mapping
* **[2023 Q5](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2023_Linear_Algebra_Q5_question.pdf)**: Write the spectral decomposition for a symmetric matrix.

---

### Day 7: Jordan Form & Singular Value Decomposition (SVD)

#### 📝 Core Knowledge
1. **Jordan Canonical Form**:
   - Using generalized eigenvectors to form Jordan blocks for non-diagonalizable matrices.
2. **Singular Value Decomposition (SVD)**:
   - For any real matrix $A_{m \times n}$, $A = U \Sigma V^T$.
   - $V$ contains orthonormal eigenvectors of $A^T A$; $U$ contains orthonormal eigenvectors of $A A^T$; diagonal entries of $\Sigma$ are singular values $\sigma_i = \sqrt{\lambda_i}$.

#### 🧬 Exam DNA Mapping
* **[2018 Q6](file:///g:/牛津大一课程/每日一题/cs4/Linear_Algebra/2018_Linear_Algebra_Q6_question.pdf)**: Perform SVD decomposition for a $2 \times 3$ real matrix.

---

Good luck with Linear Algebra! 📐
